# Account Recovery 7.0 — Multiple Device Management
> Documento de contexto completo para retomar la sesión de desarrollo en cualquier momento o herramienta.
> **Última actualización:** 2026-05-24

---

## Tabla de Contenidos
1. [User Story & Contexto de Negocio](#1-user-story--contexto-de-negocio)
2. [Flujos de Recovery (Documento Original)](#2-flujos-de-recovery-documento-original)
3. [Decisiones Técnicas Acordadas](#3-decisiones-técnicas-acordadas)
4. [Arquitectura — 4 Proyectos](#4-arquitectura--4-proyectos)
5. [Plan de Cambios Detallado por Proyecto](#5-plan-de-cambios-detallado-por-proyecto)
6. [Tabla Resumen de Cambios](#6-tabla-resumen-de-cambios)
7. [Restricciones y Consideraciones](#7-restricciones-y-consideraciones)

---

## 1. User Story & Contexto de Negocio

### User Story
**[ Account Recovery 7.0 ]**
> *"As a Lynk DEV, I want to optimize the Lynk Account Recovery New Device flow so that customers can have a better experience."*

### Oportunidad / Problema Actual
- Lynk almacena y asigna un **device ID verificado** a cada cuenta durante el registro.
- Si un usuario existente intenta iniciar sesión desde un **segundo device**, debe completar una validación NEW_DEVICE.
- Una vez verificado, el device **inicial** queda marcado como `"untrusted"` en la base de datos.
- Si el usuario regresa al device inicial, debe **re-verificarlo**.
- Esta experiencia genera fricción innecesaria al usuario.

### Acceptance Criteria
- Almacenar, registrar y confiar en **todos los devices verificados** por cuenta.
- Máximo de **2 devices trusted** activos por usuario.
- Lynk seguirá almacenando todos los devices verificados, pero **solo los últimos 2** serán marcados como trusted.
- El usuario puede hacer **login en cualquiera de los 2 trusted devices sin re-verificar**.
- El usuario puede **gestionar todos los devices verificados** desde su perfil de usuario.

---

## 2. Flujos de Recovery (Documento Original)

### Recovery Cases
| Caso | Descripción |
|------|-------------|
| **PIN Reset** | El usuario olvidó su PIN de autenticación |
| **New Device Login** | Login desde un device nuevo — se debe verificar identidad |
| **Reset PIN from New Device** | Combinación de los dos anteriores |

### Consideraciones de Seguridad
- Usuarios que ingresan teléfono/email que **no existen** en la plataforma **nunca** deben recibir feedback de que no existen.
- Una sesión se establece **solo** al hacer click en el link de verificación y ser redirigido a la app Lynk via deep link.
- Todos los endpoints del Recovery BFF son **NO autenticados** → deben estar **rate limited**.
- El link público tiene una vida útil limitada (**recomendado: 10 minutos**).
- Se debe indicar al usuario que realice la recuperación en el **device donde usará la app Lynk**.
- Usuarios sin la app Lynk serán redirigidos al **Play Store / App Store**.

### TRIGGER (sin credenciales válidas)
- El usuario selecciona el modo de recovery.
- **No se revela** ningún hint del email o teléfono de recovery (usuario no pudo proveer credenciales válidas).

### TRIGGER (con credenciales válidas — MASKED INFO)
- El usuario proveyó credenciales válidas pero no tiene el device esperado.
- Se puede mostrar un **hint** de los detalles de recovery (email/teléfono parcialmente oculto) **solo si** las credenciales son autenticadas por Auth0.

### Known Faces Exception — Unhappy Path
- **Primera vez**: Si el rostro está asociado a solo otra cuenta Lynk y el `applicant_id` no existe en la tabla de excepciones → el equipo tech puede hacer bypass.
- **Segunda vez / múltiples cuentas**: Escalar a fraude para revisión y aprobación antes de agregar a la tabla de excepciones.
- Todas las solicitudes deben ser enviadas por Customer Care vía Zendesk ticket.

### Phone Number Recycled
- Existe un flujo especial para manejar números de teléfono reciclados (reasignados a otro usuario por el operador).

### Tabla de Excepciones (Known Faces)
| Campo | Detalle | Ejemplo |
|-------|---------|---------|
| `id` | exemption_id | 1 |
| `primary_applicant_id` | Applicant ID del usuario que intenta recuperar su cuenta | — |
| `secondary_applicant_id` | Applicant ID del usuario cuya cuenta fue intentada incorrectamente | — |
| `created_on` | Fecha de creación del registro | — |
| `created_by` | Quién agregó la excepción | — |
| `note` | Comentarios sobre la decisión | — |

> **Nota:** `primary_applicant_id` + `secondary_applicant_id` se tratan como **clave compuesta**. Si el usuario A intentó recuperar la cuenta del usuario B, solo se permite que A recupere SU propia cuenta. Cualquier otro caso va a fraude.

### Backwards Compatibility
- **No se deben modificar los endpoints existentes.**
- Esta feature se implementa en paralelo y no debe interferir con la funcionalidad de recovery existente.
- Con el tiempo, los endpoints de recovery antiguos pueden ser deprecados.

### KrakenD (DevOps Tasks)
- La **IP del cliente** debe ser forwarded al Recovery BFF en el request header (nombre del header a definir).
- Los endpoints deben estar **rate limited** para prevenir ataques automatizados y brute-force.

---

## 3. Decisiones Técnicas Acordadas

| # | Decisión | Detalle |
|---|----------|---------|
| 1 | **JWT claim `active_device_id`** | Almacenar el device activo como claim en el JWT token |
| 2 | **Interceptor de validación de device** | Ajustar el filtro HTTP para validar el `active_device_id` del JWT en cada request |
| 3 | **Redis para devices activos** | Almacenar todos los devices activos en Redis para operaciones rápidas de inserción, edición y eliminación |
| 4 | **Máximo 2 devices activos (configurable)** | El límite se configura vía variable de ambiente — no hardcoded — para facilitar cambios futuros |
| 5 | **ENUM `session_status`** | Cada device tiene sesiones; solo una sesión activa. Valores: `ACTIVE`, `INACTIVE`. Se agrega en `core-user-profiles-api` |
| 6 | **Columna `metadata` (JSON)** | Nueva columna en tabla `devices` para almacenar nombre, alias, modelo, versión de OS, etc. Tipo `JSONB` |
| 7 | **Sign-in multi-device** | Ajustar el flujo de sign-in en `bff-consumer-auth` para considerar múltiples devices y sesiones activas |
| 8 | **Flag `newDeviceRecoveryCompleted`** | Si un device completa un recovery NEW_DEVICE, no debe solicitárselo de nuevo. Se crea un indicador booleano en la tabla de devices |

---

## 4. Arquitectura — 4 Proyectos

**Ruta base local:** `/Users/anuarcortazar/Documents/Work/Lynk/Source/MultipleDevices/`

| Proyecto | Tecnología | Rol |
|----------|-----------|-----|
| `bff-consumer-auth` | Spring Boot 2.4.0, Java 11, Maven | BFF de autenticación — sign-in, PIN, JWT, Auth0, interceptor |
| `core-user-profiles-api` | Spring Boot 3.4.1, Java 17, Maven | Microservicio de perfiles y devices — DB PostgreSQL, Redis |
| `bff-accounts-recovery` | Spring Boot 3.3.5, Java 17, Maven | BFF de recovery — orquesta flujos de recuperación de cuenta |
| `core-accounts-recovery-api` | Spring Boot 3.4.1, Java 17, Maven | API core de recovery — persiste journeys, publica eventos Kafka |

### Integración entre servicios
```
Consumer App (Mobile)
        │
        ▼
   bff-consumer-auth  ──────────────────────────────────────────┐
        │                                                         │
        │  Feign                                                  │
        ▼                                                         │
 core-user-profiles-api  ←──── Redis (devices activos)           │
        │                       PostgreSQL (tabla devices)        │
        │                                                         │
        └──── Auth0 (PIN, tokens)                                 │
                                                                  │
   bff-accounts-recovery ─────────────────────────────────────────┘
        │
        │  Feign
        ▼
 core-accounts-recovery-api
        │
        ├── PostgreSQL (tabla recoveries, exemption)
        ├── Kafka (eventos de recovery)
        └── Onfido (KYC / biometrics)
```

---

## 5. Plan de Cambios Detallado por Proyecto

---

### 5.1 `core-user-profiles-api`

**Ruta:** `/Users/anuarcortazar/Documents/Work/Lynk/Source/MultipleDevices/core-user-profiles-api`

#### Estructura de paquetes relevante
```
src/main/java/com/nautilus/
├── application/
│   ├── controller/
│   │   ├── DevicesController.java           ← V1 endpoints
│   │   └── v2/DevicesControllerV2.java      ← V2 endpoints (aquí van los nuevos)
│   ├── dto/
│   │   ├── request/DeviceRequest.java
│   │   ├── request/DeviceWithKey.java
│   │   ├── request/DeviceAuthorizationRequest.java
│   │   ├── response/DeviceUpdateResponse.java
│   │   └── response/DeviceAuthorizationResponse.java
│   └── mapper/
├── service/
│   ├── DeviceService.java                   ← interfaz
│   ├── impl/DeviceServiceImpl.java          ← lógica de negocio
│   ├── domain/DeviceStatus.java             ← ENUM existente
│   ├── domain/SessionStatus.java            ← NUEVO ENUM
│   ├── domain/DeviceEntity.java
│   └── redis/
│       ├── UserRedisService.java
│       └── impl/UserRedisServiceImpl.java   ← agregar métodos de devices activos
├── persistence/
│   ├── entity/DeviceJpaEntity.java          ← agregar nuevas columnas
│   └── repository/DeviceRepository.java     ← nuevas queries
└── infrastructure/
    └── config/application.yml               ← nueva variable device.max-trusted
```

#### 5.1.1 Base de datos — Tabla `devices`

**Schema actual:**
```sql
CREATE TABLE devices (
    id           SERIAL PRIMARY KEY,
    user_id      VARCHAR NOT NULL,
    phone_number VARCHAR NOT NULL,
    status       INTEGER NOT NULL,        -- DeviceStatus: ACTIVE(1), REMOVED(2), LOCKED(3), RECYCLED(4), INACTIVE(0)
    device_uuid  VARCHAR,
    biom_public_key VARCHAR(512),
    device_label VARCHAR,
    timestamp    TIMESTAMP NOT NULL,
    update_date  TIMESTAMP,
    fk_user      BIGINT NOT NULL REFERENCES user_profile(id),
    platform     VARCHAR(250)
);
```

**Migración SQL — Nuevas columnas:**
```sql
ALTER TABLE devices
    ADD COLUMN session_status VARCHAR(10) DEFAULT 'INACTIVE',
    ADD COLUMN metadata JSONB,
    ADD COLUMN new_device_recovery_completed BOOLEAN DEFAULT false;

-- Índice para búsquedas frecuentes por session_status
CREATE INDEX idx_devices_user_session ON devices(user_id, session_status);
```

#### 5.1.2 `DeviceStatus.java` — ENUM existente (sin cambios)
```java
// Ubicación: service/domain/DeviceStatus.java
public enum DeviceStatus {
    ACTIVE(1),
    REMOVED(2),
    LOCKED(3),
    RECYCLED(4),
    INACTIVE(0);

    private final int code;
    public int getValue() { return code; }
    public static DeviceStatus from(int code) { /* ... */ }
}
```

#### 5.1.3 `SessionStatus.java` — NUEVO ENUM
```java
// Ubicación: service/domain/SessionStatus.java  ← CREAR ESTE ARCHIVO
public enum SessionStatus {
    ACTIVE,
    INACTIVE
}
```
> **Importante:** Este ENUM es independiente de `DeviceStatus`. `DeviceStatus` maneja el ciclo de vida del device (si fue removido, reciclado, etc.). `SessionStatus` maneja si ese device tiene una sesión activa actualmente.

#### 5.1.4 `DeviceJpaEntity.java` — Cambios
```java
// Agregar los siguientes campos a la entidad:

@Enumerated(EnumType.STRING)
@Column(name = "session_status")
private SessionStatus sessionStatus;

@Type(JsonBinaryType.class)   // usando Hypersistence (ya está en pom.xml)
@Column(name = "metadata", columnDefinition = "jsonb")
private Map<String, Object> metadata;

@Column(name = "new_device_recovery_completed")
private boolean newDeviceRecoveryCompleted = false;
```

#### 5.1.5 `DeviceRepository.java` — Nuevas queries
```java
// Agregar a la interfaz:
List<DeviceJpaEntity> findByUserIdAndSessionStatus(String userId, SessionStatus status);
List<DeviceJpaEntity> findByUserIdOrderByUpdateDateAsc(String userId); // Para least-active
long countByUserIdAndSessionStatus(String userId, SessionStatus status);
Optional<DeviceJpaEntity> findByDeviceUUIDAndSessionStatus(String deviceUuid, SessionStatus status);
```

#### 5.1.6 `DeviceServiceImpl.java` — Nueva lógica de negocio

**Regla de límite de 2 devices activos:**
```
Al activar un device (session_status = ACTIVE):
  1. Contar devices con session_status = ACTIVE para ese userId
  2. Si count >= max-trusted (env var):
     → Obtener el device con update_date más antigua (least-active)
     → Marcarlo como session_status = INACTIVE
     → Invalidar en Redis
  3. Activar el nuevo device: session_status = ACTIVE
  4. Actualizar Redis con la nueva lista de devices activos
```

**Método para marcar recovery completado:**
```
markNewDeviceRecoveryCompleted(String deviceUuid):
  1. Buscar device por deviceUuid
  2. Setear newDeviceRecoveryCompleted = true
  3. Guardar en DB
```

#### 5.1.7 `UserRedisServiceImpl.java` — Nuevos métodos
```java
// Nuevos métodos a agregar:
List<String> getActiveDevices(String userId);
void addActiveDevice(String userId, String deviceUuid);
void removeActiveDevice(String userId, String deviceUuid);
void setActiveDevices(String userId, List<String> deviceUuids);
void invalidateActiveDevices(String userId);

// Redis key pattern: "active_devices:{userId}"
// Serialización: Kryo (ya configurado)
```

#### 5.1.8 `DevicesControllerV2.java` — Nuevos endpoints
```
PUT   /v2/devices/{deviceId}/session
      Body: { "session_status": "ACTIVE" | "INACTIVE" }
      Descripción: Actualizar session_status de un device

GET   /v2/devices/{userId}/active
      Descripción: Obtener lista de devices activos del usuario

PATCH /v2/devices/{deviceId}/recovery-completed
      Descripción: Marcar el device como newDeviceRecoveryCompleted = true

GET   /v2/devices/authorize  ← YA EXISTE — sin cambios
      Query: ?device_id={uuid}
      Descripción: Validar si el device pertenece al usuario
```

#### 5.1.9 `application.yml` — Nueva variable
```yaml
device:
  max-trusted: 2   # Configurable por ambiente — no hardcoded
```

---

### 5.2 `bff-consumer-auth`

**Ruta:** `/Users/anuarcortazar/Documents/Work/Lynk/Source/MultipleDevices/bff-consumer-auth`

#### Estructura de paquetes relevante
```
src/main/java/com/nautilus/appconsumerauthbff/
├── interceptor/
│   └── AppConsumerAuthBffFilter.java        ← ajustar validación de device activo
├── model/
│   ├── AppConsumerAuthBffContext.java        ← agregar campo activeDeviceId
│   ├── jwt/SessionStatus.java               ← modelo de session status en JWT
│   └── core/users/
│       ├── Device.java                      ← modelo existente
│       ├── response/UserDeviceStatus.java   ← ENUM existente: ACTIVE, REMOVED, LOCKED, RECYCLED, INACTIVE, UNDEFINED
│       ├── DeviceSessionRequest.java        ← NUEVO
│       └── response/ActiveDevicesResponse.java  ← NUEVO
├── service/
│   ├── jwt/JwtServiceImpl.java              ← agregar claim active_device_id
│   ├── auth/AuthServiceImpl.java            ← flujo sign-in multi-device
│   └── user/UserServiceImpl.java            ← validate_pin check adicional
├── client/
│   └── UserClient.java                      ← nuevas llamadas Feign
├── controller/
│   └── user/UserController.java             ← /user/validate_pin check adicional
└── configuration/
    └── JwtConfiguration.java                ← RSA512, ya configurado
```

#### 5.2.1 `JwtServiceImpl.java` — Agregar claim `active_device_id`
```java
// Al construir el JWT, incluir:
.withClaim("active_device_id", deviceId)

// Al decodificar, extraer:
String activeDeviceId = decodedJWT.getClaim("active_device_id").asString();
```

#### 5.2.2 `AppConsumerAuthBffContext.java` — Agregar campo
```java
// Agregar campo:
private String activeDeviceId;

// En decodeToken(), extraer el claim:
this.activeDeviceId = decodedJWT.getClaim("active_device_id").asString();
```

#### 5.2.3 `AppConsumerAuthBffFilter.java` — Validación de device activo
```
Flujo actual:
  1. Decodificar Bearer token
  2. Validar JWT
  3. Almacenar en contexto
  4. Continuar request

Flujo nuevo (agregar paso 3.5):
  1. Decodificar Bearer token
  2. Validar JWT
  3. Almacenar en contexto (incluyendo activeDeviceId)
  3.5. [NUEVO] Validar device activo:
       - Extraer activeDeviceId del contexto
       - Consultar Redis: getActiveDevices(userId)
       - Si el deviceId NO está en la lista de activos:
         → Retornar 401 con body: { "code": "SESSION_TERMINATED", "message": "..." }
  4. Continuar request

Endpoints excluidos de esta validación (ya excluidos de auth):
  /sendotp, /auth-bff/token, /verifyotp, /user/validate_pin, /status/supported, etc.
```

#### 5.2.4 `AuthServiceImpl.java` — Flujo sign-in multi-device
```
Sign-in con múltiples devices:

CASO 1 — Device ya registrado y activo (session_status = ACTIVE):
  → Continuar flujo normal de sign-in
  → Actualizar update_date del device en DB

CASO 2 — Device registrado pero inactivo (session_status = INACTIVE):
  → Verificar si newDeviceRecoveryCompleted = true
    → SI: Activar device (session_status = ACTIVE), desactivar el least-active si aplica
    → NO: Iniciar flujo NEW_DEVICE recovery

CASO 3 — Device nuevo (no registrado):
  → Iniciar flujo NEW_DEVICE recovery

CASO 4 — Device activo, pero hay 2 activos y este es diferente:
  → Retornar response especial para que el frontend muestre modal:
    {
      "code": "ACTIVE_SESSION_EXISTS",
      "active_device": { "device_label": "...", "platform": "...", "last_active": "..." },
      "options": ["TERMINATE_OTHER", "ABORT"]
    }
  → Si el usuario elige TERMINATE_OTHER:
    → Desactivar el device más antiguo
    → Activar el nuevo
    → Continuar sign-in
```

#### 5.2.5 `UserController.java` — `/user/validate_pin` check adicional
```
Flujo actual:
  1. Validar formato del PIN
  2. Autenticar con Auth0

Flujo nuevo (agregar antes de Auth0):
  0. [NUEVO] Verificar session_status del device en Redis:
     - Si INACTIVE o no encontrado:
       → Retornar response especial:
         {
           "code": "SESSION_TERMINATED",
           "message": "Tu sesión fue terminada en este dispositivo"
         }
     - Si ACTIVE: continuar flujo normal
```

#### 5.2.6 `UserClient.java` — Nuevas llamadas Feign
```java
// Agregar a la interfaz Feign:

@PutMapping("/v2/devices/{deviceId}/session")
ResponseEntity<Void> updateDeviceSession(
    @PathVariable("deviceId") String deviceId,
    @RequestBody DeviceSessionRequest request
);

@GetMapping("/v2/devices/{userId}/active")
ResponseEntity<ActiveDevicesResponse> getActiveDevices(
    @PathVariable("userId") String userId
);

@PatchMapping("/v2/devices/{deviceId}/recovery-completed")
ResponseEntity<Void> markDeviceRecoveryCompleted(
    @PathVariable("deviceId") String deviceId
);
```

#### 5.2.7 Nuevos modelos
```java
// DeviceSessionRequest.java
public class DeviceSessionRequest {
    private String sessionStatus;  // "ACTIVE" | "INACTIVE"
}

// ActiveDevicesResponse.java
public class ActiveDevicesResponse {
    private List<Device> activeDevices;
}
```

---

### 5.3 `bff-accounts-recovery`

**Ruta:** `/Users/anuarcortazar/Documents/Work/Lynk/Source/MultipleDevices/bff-accounts-recovery`

#### Estructura de paquetes relevante
```
src/main/java/com/lynk/bff/accounts/recovery/
├── application/
│   ├── controller/delegates/
│   │   ├── RecoveryApiControllerDelegate.java   ← V1: newRecoveryJourney, getRecoveryById, sendResetPinLink
│   │   ├── V2ApiControllerDelegate.java         ← V2: newRecoveryJourneyV2, setSessionCompletedV2
│   │   └── OnfidoSessionsApiControllerDelegate.java
│   ├── facade/
│   │   ├── RecoveryFacade.java                  ← CAMBIOS AQUÍ
│   │   └── OnfidoSessionsFacade.java
│   └── mapper/RecoveryMapper.java
├── service/
│   ├── UserProfileService.java
│   └── impl/UserProfileServiceImpl.java
└── provider/
    └── profile/UserProfileClient.java           ← agregar nuevo endpoint Feign
```

#### 5.3.1 `RecoveryFacade.java` — Al completar NEW_DEVICE recovery
```
Flujo actual de sendResetPinLink():
  1. Validar recovery existe y public link es válido
  2. Verificar device_uuid coincide con el del recovery
  3. Actualizar PIN en Auth0
  4. Marcar recovery como COMPLETED

Flujo nuevo (agregar paso 4.5):
  4.5. [NUEVO] Si recoveryType == NEW_DEVICE:
       → Llamar userProfileClient.markDeviceRecoveryCompleted(deviceUuid)
       → Esto marca el device en core-user-profiles-api con newDeviceRecoveryCompleted = true
       → A partir de este punto, el device puede hacer sign-in sin re-verificación
```

**Verificación de device existente (sin cambios):**
```java
// Ya existe esta lógica — no modificar:
userProfileService.isDeviceAuthorize(deviceUuid)
// Llama a: GET /v2/devices/authorize?device_id={uuid}
```

#### 5.3.2 `UserProfileClient.java` — Nuevo endpoint Feign
```java
// Agregar:
@PatchMapping("/v2/devices/{deviceId}/recovery-completed")
ResponseEntity<Void> markDeviceRecoveryCompleted(
    @PathVariable("deviceId") String deviceId
);
```

#### 5.3.3 Excepciones existentes (sin cambios)
```java
DeviceNotValidException      // device UUID no autorizado → 400
DeviceBindException          // error de binding → 400
DevicesNotMatchedException   // device no coincide con el del recovery → 400
```

#### 5.3.4 ENUMs de Recovery (sin cambios)
```java
// RecoveryStatus:
NOTIFIED, STARTED, ONFIDO_TOKEN_READY, COMPLETED, FAILED

// RecoveryType:
NEW_DEVICE("NEW_DEVICE"), PIN_RESET("FORGET_PIN")
```

---

### 5.4 `core-accounts-recovery-api`

**Ruta:** `/Users/anuarcortazar/Documents/Work/Lynk/Source/MultipleDevices/core-accounts-recovery-api`

#### Estructura de paquetes relevante
```
src/main/java/com/lynk/consumer/accounts/recovery/
├── application/
│   ├── controller/delegates/RecoveriesApiControllerDelegate.java
│   ├── facade/RecoveryFacade.java
│   ├── dto/enums/
│   │   ├── RecoveryStatus.java    ← ENUM existente
│   │   ├── RecoveryType.java      ← ENUM existente
│   │   └── NotificationMethod.java
│   └── mapper/RecoveryMapper.java
├── persistence/
│   └── entity/EntityRecoveries.java
├── provider/
│   ├── kafka/
│   │   ├── event/RecoveryRequestDeviceVerifiedEvent.java  ← verificar campos
│   │   └── impl/ProducerServiceImpl.java                 ← VERIFICAR aquí
│   └── onfido/
└── service/
    └── impl/
        ├── RecoveryServiceImpl.java
        └── ProducerServiceImpl.java
```

#### 5.4.1 ENUMs existentes (sin cambios)
```java
// RecoveryStatus.java
STARTED, BIOMETRICS_STARTED, CHECK_CREATED, VERIFIED,
COMPLETED, FAILED, NOTIFIED, PENDING

// RecoveryType.java
PIN_RESET("FORGET_PIN"), NEW_DEVICE("NEW_DEVICE")

// FeatureUsageTypes.java
ACCOUNT_RECOVERY_NEW_DEVICE_SUCCESSFUL("ACCOUNT_RECOVERY", "NEW_DEVICE_SUCCESSFUL")
ACCOUNT_RECOVERY_FORGET_PIN_SUCCESSFUL("ACCOUNT_RECOVERY", "FORGET_PIN_SUCCESSFUL")
ACCOUNT_RECOVERY_NEW_DEVICE_FAILED("ACCOUNT_RECOVERY", "NEW_DEVICE_FAILED")
ACCOUNT_RECOVERY_FORGET_PIN_FAILED("ACCOUNT_RECOVERY", "FORGET_PIN_FAILED")
```

#### 5.4.2 `EntityRecoveries.java` — Tabla `recoveries` (sin cambios en esta etapa)
```java
// Campos relevantes ya existentes:
private String deviceUuid;         // non-null
private String deviceLabel;
private String platform;
private String model;
private String biomPublicKey;
private String userId;
private String userPhone;
private String userEmail;
private String recoveryType;
private String status;
private String applicantId;
private String checkId;
// Audit: creationAt, modifiedAt (auto-managed)
```

#### 5.4.3 `ProducerServiceImpl.java` — Verificar evento `RecoveryRequestDeviceVerifiedEvent`
```
VERIFICAR que al publicar el evento cuando recoveryType = NEW_DEVICE y status = COMPLETED:
  → El campo deviceDetails.deviceUuid esté incluido en el evento
  → Esto permite que el consumidor del evento (listener en core-user-profiles-api o bff-consumer-auth)
    ejecute el markDeviceRecoveryCompleted para ese device

Evento Kafka actual — RecoveryRequestDeviceVerifiedEvent:
  Fields: userId, phoneNumber, deviceDetails, locationDetails,
          verifiedDate, notificationMethod, recoveryType, version

Si deviceUuid ya está dentro de deviceDetails → sin cambios
Si no → agregar al payload del evento
```

#### 5.4.4 Tabla `exemption` (sin cambios)
```sql
CREATE TABLE exemption (
    id                     BIGSERIAL PRIMARY KEY,
    primary_applicant_id   VARCHAR NOT NULL,
    secondary_applicant_id VARCHAR NOT NULL,
    created_on             TIMESTAMP,
    created_by             VARCHAR,
    note                   VARCHAR
);
-- primary_applicant_id + secondary_applicant_id = clave compuesta lógica
```

---

## 6. Tabla Resumen de Cambios

| Decisión | Proyecto(s) afectado(s) | Archivos clave | Tipo de cambio |
|----------|------------------------|----------------|----------------|
| JWT claim `active_device_id` | `bff-consumer-auth` | `JwtServiceImpl`, `AppConsumerAuthBffContext` | Modificar |
| Interceptor valida device activo | `bff-consumer-auth` | `AppConsumerAuthBffFilter` | Modificar |
| Redis para devices activos | `core-user-profiles-api` | `UserRedisServiceImpl`, `UserRedisService` | Modificar |
| Máx 2 devices configurable | `core-user-profiles-api` | `DeviceServiceImpl`, `application.yml` | Modificar |
| ENUM `session_status` | `core-user-profiles-api` | `SessionStatus.java` | **CREAR** |
| Columna `session_status` en DB | `core-user-profiles-api` | `DeviceJpaEntity`, migración SQL | Modificar + Migración |
| Columna `metadata` JSON en DB | `core-user-profiles-api` | `DeviceJpaEntity`, migración SQL | Modificar + Migración |
| Flag `newDeviceRecoveryCompleted` | `core-user-profiles-api` | `DeviceJpaEntity`, migración SQL | Modificar + Migración |
| Nuevas queries de device | `core-user-profiles-api` | `DeviceRepository` | Modificar |
| Nuevos endpoints de device | `core-user-profiles-api` | `DevicesControllerV2` | Modificar |
| Flujo sign-in multi-device | `bff-consumer-auth` | `AuthServiceImpl` | Modificar |
| Check de sesión en validate_pin | `bff-consumer-auth` | `UserController`, `UserServiceImpl` | Modificar |
| Nuevas llamadas Feign | `bff-consumer-auth` | `UserClient` | Modificar |
| Nuevos modelos de device | `bff-consumer-auth` | `DeviceSessionRequest`, `ActiveDevicesResponse` | **CREAR** |
| Marcar recovery completado en facade | `bff-accounts-recovery` | `RecoveryFacade` | Modificar |
| Nuevo endpoint Feign recovery-completed | `bff-accounts-recovery` | `UserProfileClient` | Modificar |
| Verificar evento Kafka con deviceUuid | `core-accounts-recovery-api` | `ProducerServiceImpl`, `RecoveryRequestDeviceVerifiedEvent` | Verificar / Modificar |

---

## 7. Restricciones y Consideraciones

### Backwards Compatibility
- ✅ **No modificar endpoints existentes** — todos los cambios son aditivos
- Los nuevos endpoints van en `/v2/` en `core-user-profiles-api`
- Los endpoints de recovery existentes se mantienen intactos

### Seguridad
- El límite de 2 devices debe ser **configurable por variable de ambiente** (`device.max-trusted`)
- Redis es la **fuente primaria de verdad** para devices activos (performance)
- PostgreSQL es la **fuente de verdad persistente** para todos los estados
- En caso de cache miss en Redis → consultar DB y repoblar Redis

### Performance
- Los devices activos se almacenan en Redis con key `active_devices:{userId}`
- Operaciones de Redis: inserción, edición y eliminación en O(1)
- El interceptor consulta Redis (no DB) para validar el device en cada request

### Gestión de sesiones concurrentes
- Solo 1 sesión activa por device a la vez
- Si un device inicia sesión y ya hay 2 activos → el **least-active** (por `update_date`) se desactiva automáticamente
- El device desactivado recibirá la notificación de "sesión terminada" en el próximo `validate_pin` o swipe de transacción

### Flag `newDeviceRecoveryCompleted`
- Una vez seteado a `true`, ese device **no debe pasar por NEW_DEVICE recovery** de nuevo
- Este flag persiste en DB y no se resetea al desactivar la sesión
- Se setea via `PATCH /v2/devices/{deviceId}/recovery-completed`

### Consideraciones de migración
- Se requiere migración SQL explícita para ambientes alpha/beta/prod (no depender de `ddl-auto: update`)
- Las nuevas columnas deben tener valores por defecto para no romper registros existentes:
  - `session_status DEFAULT 'INACTIVE'`
  - `metadata DEFAULT NULL`
  - `new_device_recovery_completed DEFAULT false`

---

*Documento generado el 2026-05-24. Para retomar: compartir este archivo al inicio de una nueva sesión de Claude.*
