# Architecture Decision Records (ADRs) — FlowSync

Decisiones arquitectónicas del proyecto FlowSync basadas en las specs de autenticación (`authentication spec.md`) y directorio de usuarios (`users spec.md`).

Formato: [MADR 3.0.0](https://adr.github.io/madr/)

---

## ADR-001: Usar Access Tokens sin estado (Stateless) para autenticación

**Status:** ✅ Accepted
**Date:** 2026-07-13

### Context

El sistema necesita autenticar usuarios en una API REST. Se requiere que cada petición sea independiente y autónoma, sin necesidad de mantener sesiones en el servidor.

**Spec relevante:** `authentication spec.md` § Requirement: Registro de cuenta
> La sesión se sostiene con access tokens (prefijo `oat_`, guard `api` de `@adonisjs/auth`).

### Decision

Implementar autenticación basada en **access tokens con prefijo `oat_`** (One-time Access Token) en lugar de sesiones serverside tradicionales o JWT. Los tokens son:
- **Generados** por el servidor al registrarse/loguerse
- **Almacenados** en la tabla `api_tokens` de SQLite
- **Validados** mediante el middleware `auth()` del guard `api` de AdonisJS
- **Revocados** explícitamente en logout
- **Transmitidos** en el header `Authorization: Bearer oat_*`

### Consequences

✅ **Ventajas:**
- Stateless: cada petición contiene toda la información necesaria
- Escalable: sin necesidad de compartir estado entre servidores
- Revocable: logout es instantáneo, no hay caché de sesiones
- Simple de auditar: cada request queda registrado con el token usado

❌ **Desventajas:**
- Requiere base de datos para validar token en cada petición (vs JWT auto-verificable)
- Sin refresh tokens: si el token expira, usuario debe loguerse de nuevo
- No es estándar OAuth2 puro (aunque es compatible con arquitecturas REST)

### Rationale

AdonisJS proporciona el guard `api` con soporte nativo para access tokens. Usar el driver built-in es más simple que implementar JWT custom. La revocación explícita es crítica para logout seguro (requisito en `authentication spec.md` § Cierre de sesión).

### Notes

- Implementación: `@adonisjs/auth` guard `api`
- Almacenamiento: tabla `api_tokens` con referencia a `users.id`
- Validación: `middleware.auth()` en rutas protegidas
- Expiración: no mencionada en specs (posible futura mejora)

---

## ADR-002: VineJS para validación de input en lugar de librerías externas

**Status:** ✅ Accepted
**Date:** 2026-07-13

### Context

El sistema debe validar email, password, fullName en registro/login. Las validaciones deben ser consistentes, reutilizables y retornar errores de formato `422 Unprocessable Entity`.

**Spec relevante:** `authentication spec.md` § Requirement: Registro de cuenta
> validando la entrada con VineJS

### Decision

Usar **VineJS** (schema validator nativo de AdonisJS) para todas las validaciones de input:

```typescript
// app/validators/auth.ts
const registerValidator = vine.object({
  email: vine.string().email().normalizeEmail(),
  password: vine.string().minLength(8).maxLength(180),
  fullName: vine.string().minLength(2).maxLength(100).optional(),
})
```

Ventajas de esta elección:
- Integración nativa con AdonisJS
- Schema-first (declarativo, no imperativo)
- Auto-retorna `422` si falla
- Reutilizable en múltiples controllers/validators

### Consequences

✅ **Ventajas:**
- Coherencia: toda validación en un único sitio (`app/validators/`)
- Mantenible: cambios de reglas se hacen una sola vez
- Type-safe: TypeScript infiere tipos desde el schema
- Automático: AdonisJS maneja respuesta 422

❌ **Desventajas:**
- Vinculado a AdonisJS (no portabilidad a otros frameworks)
- Curva de aprendizaje si el equipo no conoce VineJS

### Rationale

Las specs exigen validación de email único (`email` SHALL ser único, normalizado), password con rango (`password` SHALL tener entre 8 y 180 caracteres), fullName opcional. VineJS permite expresar esto declarativamente en un schema, reduciendo lógica imperativa en controllers.

### Notes

- Ruta: `app/validators/auth.ts`
- Email: normalización automática (ej: `John@Gmail.com` → `john@gmail.com`)
- Password: sin reglas de complejidad mencionadas en specs (validación futura)
- fullName: opcional, sin mínimo mencionado (specs: 2-100 caracteres)

---

## ADR-003: UserTransformer para serialización centralizada (nunca exponer password)

**Status:** ✅ Accepted
**Date:** 2026-07-13

### Context

Las respuestas API deben serializar usuarios **sin exponer el password hasheado**. Múltiples endpoints devuelven usuarios (register, login, profile, users list, users/:id, users/active).

**Spec relevante:** `authentication spec.md` § Requirement: Registro de cuenta
> `user` se serializa sin `password`

`users spec.md` § Requirement: Listado de usuarios
> cada usuario se serializa sin `password`

### Decision

Implementar un **`UserTransformer`** centralizado que:
- Convierte instancias de modelo `User` a JSON serializable
- Excluye siempre el campo `password`
- Incluye solo campos públicos: `id`, `email`, `fullName`, `created_at`, `last_seen_at`
- Se reutiliza en todos los controllers

```typescript
// app/transformers/UserTransformer.ts
export class UserTransformer {
  toJSON(user: User) {
    return {
      id: user.id,
      email: user.email,
      fullName: user.fullName,
      created_at: user.createdAt,
      last_seen_at: user.lastSeenAt,
    }
  }
}
```

### Consequences

✅ **Ventajas:**
- **Seguridad:** password nunca expuesto por accidente
- **Consistencia:** mismo formato en todos los endpoints
- **Mantenibilidad:** cambios de contrato en un único sitio
- **DRY:** no duplicar lógica de serialización

❌ **Desventajas:**
- Indirección: requiere conocer la existencia del transformer
- Rendimiento: extra de transformación (negligible en producción)

### Rationale

Centralizar serialización previene vulnerabilidades de información disclosure. Que cada controller conozca qué campos exportar es frágil (especialmente si se agregan campos sensibles después).

### Notes

- Ubicación: `app/transformers/UserTransformer.ts`
- Aplicación: todos los controllers que devuelven `User` o array de `User`
- Futuro: podría ser un recurso (JSON:API) o GraphQL type

---

## ADR-004: SQLite con mejor-sqlite3 para persistencia

**Status:** ✅ Accepted
**Date:** 2026-07-13

### Context

El sistema necesita almacenar usuarios, tokens, y rastrear `last_seen_at` (spec: usuarios activos en 24h). Se requiere una BD relacional, simple de operacionalizar.

**Spec relevante:** `users spec.md` § Requirement: Listado de usuarios activos
> calculado a partir del campo `last_seen_at` (que el login actualiza)

### Decision

Usar **SQLite** con driver síncrono **`better-sqlite3`**:

Tablas:
- `users` (id, email, password_hash, full_name, created_at, last_seen_at)
- `api_tokens` (id, user_id, token, created_at, expires_at?)

Características:
- BD embebida (sin servidor externo)
- Transacciones ACID
- Queries sencillas para usuario activos: `WHERE last_seen_at > NOW() - INTERVAL '24 hours'`
- Driver síncrono (simple, sin promesas en queries básicas)

### Consequences

✅ **Ventajas:**
- **Simplicidad:** zero DevOps, una sola archivo SQLite (o en memoria para tests)
- **Escalabilidad limitada:** suficiente para MVP/POC, no para millones de usuarios
- **Transacciones:** ACID, seguro para operaciones críticas (auth, revocación)
- **Herramientas:** SQLite es ubicua, fácil de debuggear

❌ **Desventajas:**
- **Concurrencia:** mejor-sqlite3 es síncrono (bloquea event loop si queries lentas)
- **Escalabilidad:** una sola instancia, no clusterizable
- **No ideal para:** sistemas con alta concurrencia o múltiples zonas

### Rationale

El starter kit de AdonisJS incluye SQLite + Lucid (ORM). Para una app con requisitos de autenticación básicos y directorio de usuarios, es suficiente y la mejor opción para inicios rápidos.

### Notes

- ORM: AdonisJS Lucid
- Archivo: `tmp/db.sqlite3` (gitignored)
- Migrations: `database/migrations/`
- Futuro: migrar a PostgreSQL si escala

---

## ADR-005: Guard `api` (AdonisJS Auth) para middleware de autenticación

**Status:** ✅ Accepted
**Date:** 2026-07-13

### Context

Todos los endpoints de usuarios y muchos endpoints públicos deben validar que el usuario esté autenticado con un token válido.

**Spec relevante:** `authentication spec.md` § Requirement: Perfil del usuario autenticado
> Este endpoint SHALL requerir un Bearer token válido.

`users spec.md` § Requirement: Listado de usuarios
> requieren un Bearer token válido (guard `api`)

### Decision

Usar el **guard `api`** de `@adonisjs/auth` de AdonisJS para:
- Validar token en header `Authorization: Bearer oat_*`
- Inyectar usuario en `ctx.auth.user`
- Retornar `401 E_UNAUTHORIZED_ACCESS` si falta token o es inválido

```typescript
// start/routes.ts
route.get('/api/v1/users', '#controllers/UsersController.index').middleware('auth')
```

En controller:
```typescript
export default class UsersController {
  index({ auth }: HttpContext) {
    const user = auth.user!  // Type-safe
    const allUsers = await User.all()
    return { users: allUsers.map(u => transform(u)) }
  }
}
```

### Consequences

✅ **Ventajas:**
- **Integrado:** parte nativa de AdonisJS, no dependency externo
- **Type-safe:** `auth.user` está inferido de model `User`
- **Consistente:** mismo middleware en todas las rutas protegidas
- **Auditable:** tokens revocables en logout

❌ **Desventajas:**
- **Vinculado a AdonisJS:** no portabilidad a otro framework
- **Query por token:** cada petición valida token en BD (overhead)

### Rationale

AdonisJS proporciona este guard out-of-box. Usarlo reduce código custom y sigue la arquitectura del framework.

### Notes

- Middleware: `middleware.auth()` (aplicado a rutas)
- Guard: definido en `config/auth.ts` con driver `api`
- Tokens: invalidados inmediatamente en logout (tabla `api_tokens` marca como revocado)

---

## ADR-006: Endpoints bajo prefijo `/api/v1` para versionado

**Status:** ✅ Accepted
**Date:** 2026-07-13

### Context

La API debe soportar versionado desde el inicio para permitir cambios breaking sin romper clientes existentes.

**Spec relevante:** `authentication spec.md`
> bajo el prefijo `/api/v1`

### Decision

Todos los endpoints cuelgan de `/api/v1`:

- `POST /api/v1/account/register`
- `POST /api/v1/account/login`
- `POST /api/v1/account/logout`
- `GET /api/v1/account/profile`
- `GET /api/v1/users`
- `GET /api/v1/users/:id`
- `GET /api/v1/users/active`

En AdonisJS:
```typescript
route.group(() => {
  // todas las rutas aquí
}, '/api/v1')
```

### Consequences

✅ **Ventajas:**
- **Versionado:** permite `/api/v2` en paralelo sin migración forzada
- **Claridad:** clientes saben qué versión usan
- **Compatibilidad:** cambios futuros no rompen integraciones

❌ **Desventajas:**
- **Duplicación:** si varias versiones, código duplicado (mitigable con factories)
- **URLs largas:** `/api/v1` es prefijo verbose (minor)

### Rationale

RESTful best practice. Semver-inspired: breaking changes (major) merecen nueva versión.

### Notes

- Ruta: `start/routes.ts` con `route.group()`
- No hay `/api/v0` (started at v1)
- Futuro: deprecate `/api/v1` y promocionar `/api/v2` si hay cambios breaking

---

## ADR-007: last_seen_at actualizado en login para tracking de usuarios activos

**Status:** ✅ Accepted
**Date:** 2026-07-13

### Context

El sistema debe soportar listar usuarios activos en las últimas 24 horas. Se requiere una columna que registre la última actividad.

**Spec relevante:** `users spec.md` § Requirement: Listado de usuarios activos
> calculado a partir del campo `last_seen_at` (que el login actualiza)

### Decision

Cada vez que un usuario inicia sesión exitosamente (`POST /api/v1/account/login`), actualizar su `last_seen_at` a NOW:

```typescript
// AccessTokensController.store() (login)
user.lastSeenAt = DateTime.now()
await user.save()
```

Query para activos en 24h:
```sql
SELECT * FROM users
WHERE last_seen_at > datetime('now', '-24 hours')
ORDER BY last_seen_at DESC
```

### Consequences

✅ **Ventajas:**
- **Simple:** un campo, una query
- **Escalable:** sin tabla de auditoría (no logs de cada acción)
- **Precisión:** timestamp granular de última actividad real

❌ **Desventajas:**
- **Write overhead:** cada login es un UPDATE (mitigable con batch)
- **Impreciso:** no distingue entre "activo" (haciendo requests) y "visto hace poco"
- **Privacidad:** puede exponerse información sobre actividad de usuarios

### Rationale

La spec requiere explícitamente un campo `last_seen_at` actualizado en login. Es el requisito mínimo para implementar "usuarios activos en 24h".

### Notes

- Columna: `users.last_seen_at` (nullable, puede ser NULL si nunca se loguea)
- Actualización: solo en login exitoso
- Consulta: `GET /api/v1/users/active` filtra por `last_seen_at > now - 24h`
- Futura mejora: campo `last_activity_at` actualizado en toda request (no en login solamente)

---

## ADR-008: Respuesta normalizada: `{ user }` o `{ users }` en lugar de arrays directos

**Status:** ✅ Accepted
**Date:** 2026-07-13

### Context

Las APIs deben retornar respuestas estructuradas, no arrays o objetos sueltos. Permite agregar metadata, paginación, etc. sin romper el contrato.

**Spec relevante:** `authentication spec.md`
> La respuesta SHALL tener la forma `{ user, token }`

`users spec.md`
> SHALL envolver el resultado en `{ users }`

### Decision

Todos los endpoints retornan un objeto con claves descriptivas:

- Registro/Login: `{ user: {...}, token: "oat_..." }`
- Perfil: `{ user: {...} }`
- Listado usuarios: `{ users: [{...}, {...}] }`
- Usuario por ID: `{ user: {...} }`
- Usuarios activos: `{ users: [{...}, {...}] }`
- Logout: `{ revoked: true }`

No retornar arrays directos ni propiedades sueltas.

### Consequences

✅ **Ventajas:**
- **Extensible:** espacio para agregar `meta`, `pagination`, `errors`
- **Consistente:** mismo patrón en todos los endpoints
- **Type-safe:** TypeScript infiere estructura esperada

❌ **Desventajas:**
- **Verbosidad:** JSON un poco más grande (negligible)
- **Redundancia:** `{ users: [...] }` parece redundante

### Rationale

JSON:API y GraphQL usan envoltorios. Permite crecer sin breaking changes. Ej: futuro agregar `{ users: [...], pagination: { ... }, total: 123 }`.

### Notes

- Implementación: en cada controller, return explícitamente `{ user: ... }`
- Serialización: via `UserTransformer`
- Caso especial: error responses retornan `{ message: ..., code: ... }` (AdonisJS default)

---

## ADR-009: Email normalización pero sin confirmación (out-of-scope)

**Status:** ✅ Accepted (pero Incomplete)
**Date:** 2026-07-13

### Context

Registro acepta email, debe validarse formato y normalizar (e.g., `John@Gmail.com` → `john@gmail.com`). No se menciona confirmación de email en specs.

**Spec relevante:** `authentication spec.md`
> El `email` SHALL ser único, normalizado (`normalizeEmail`)

### Decision

- **Normalización:** sí, VineJS `.normalizeEmail()`
- **Validación de formato:** sí, VineJS `.email()`
- **Confirmación por email:** no, out-of-scope en specs actuales

```typescript
const registerValidator = vine.object({
  email: vine.string().email().normalizeEmail(), // ← solo normalizacion, no confirmacion
})
```

### Consequences

✅ **Ventajas:**
- **Simplicidad:** registro instantáneo sin esperar confirmación
- **Cumple spec:** spec no menciona confirmación

❌ **Desventajas:**
- **Seguridad:** usuarios pueden registrar emails ajenos (spam/takeover)
- **Operacional:** sin validación real de email, lista de usuarios sucia
- **Privacidad:** sin double-opt-in

### Rationale

Las specs de autenticación no mencionan email confirmation. Es un feature separado, probablemente en roadmap futuro.

### Notes

- Confirmación: requeriría tabla `email_confirmations`, token, email temporizador
- Futura ADR: "Email confirmation workflow"
- Riesgo mitigado: email es único, usuario control acceso via password

---

## ADR-010: Password hasheado con scrypt (nativo AdonisJS)

**Status:** ✅ Accepted
**Date:** 2026-07-13

### Context

Passwords deben almacenarse de forma segura, hasheadas e irreversibles. El proyecto es full-stack AdonisJS, que incluye soporte para scrypt.

**Spec relevante:** `authentication spec.md`
> El `password` SHALL [...] almacenarse hasheado (scrypt)

### Decision

Usar el hash nativo de AdonisJS basado en **scrypt**:

```typescript
// NewAccountsController.store() (register)
const user = await User.create({
  email: payload.email,
  password: payload.password, // ← AdonisJS auto-hashea en beforeCreate hook
  fullName: payload.fullName,
})
```

El modelo `User` tiene:
```typescript
@beforeCreate()
async hashPassword(user: User) {
  if (user.$dirty.password) {
    user.password = await hash.make(user.password)
  }
}
```

### Consequences

✅ **Ventajas:**
- **Seguro:** scrypt es resistente a ataques por fuerza bruta
- **Integrado:** AdonisJS lo proporciona, no custom
- **Irreversible:** no hay forma de recuperar password original
- **Lento:** scrypt es intencionalmente lento (defensa contra brute-force)

❌ **Desventajas:**
- **Performance:** hash/verificación es lenta (~100ms por operación, esto es intencional)
- **No portabilidad:** scrypt si cambias framework

### Rationale

La spec exige scrypt explícitamente. Es standard de facto en password hashing modernos (junto con argon2, bcrypt).

### Notes

- Librería: `@adonisjs/core/services/hash` (scrypt por default)
- Configuración: `config/hash.ts`
- Verificación: `hash.verify(stored_hash, plaintext_password)` en login
- No salt manual: scrypt ya incluye salt

---

## ADR-011: Sin rate limiting en endpoints públicos (Futura mejora)

**Status:** ⚠️ Deferred
**Date:** 2026-07-13

### Context

Endpoints públicos como `POST /api/v1/account/register` y `POST /api/v1/account/login` son vulnerables a ataques de fuerza bruta y spam.

### Decision

**NO implementar rate limiting en esta versión** (v1). Razones:
1. No mencionado en specs
2. Complejidad extra (Redis, middleware custom)
3. Scope limitado (dev/MVP)

Rate limiting futuro podría usar:
- Redis + `@adonisjs/rate-limit` package
- IP-based: 10 registros/hora por IP
- Email-based: 5 intentos/login fallidos antes de lockout

### Consequences

⚠️ **Vulnerabilidad:**
- Registro: posible spam de emails falsos
- Login: posible brute-force si contraseña débil
- Mitigación actual: solo validación de formato

❌ **Riesgo:**
- Bot spam podría crear miles de cuentas
- Credential stuffing sin límite de intentos

✅ **Beneficio:**
- Desarrollo más rápido (sin Redis)
- Testing simplificado

### Rationale

Starter kit MVP. Rate limiting es característica de madurez (también mencionada en CLAUDE.md como "futura mejora").

### Notes

- Referencia: [OWASP Credential Stuffing](https://owasp.org/www-community/attacks/Credential_stuffing)
- Futuro: ADR-011-rate-limiting cuando sea prioritario

---

## ADR-012: No hay refresh tokens (Solo access tokens)

**Status:** ⚠️ Accepted (pero Incomplete)
**Date:** 2026-07-13

### Context

Tokens de larga duración son menos seguros. Refresh tokens permitirían access tokens cortos y renovación transparente.

### Decision

**NO implementar refresh tokens en v1**. Solo access tokens sin expiración explícita.

Consecuencias:
- Login = acceso indefinido hasta logout
- Logout = revocación inmediata (stored en `api_tokens`)
- Sin "expiraste tu sesión automáticamente"

Futuro (v2):
```
POST /api/v1/account/refresh
{ refreshToken }
→ { accessToken, refreshToken }
```

### Consequences

⚠️ **Seguridad mediocre:**
- Tokens indefinidos = mayor riesgo si se roban
- Sin auto-expiración

✅ **Simplicidad:**
- Sin lógica de refresh
- Cliente no maneja expiración

### Rationale

Specs no mencionan expiración de tokens. MVP completo sin complejidad de refresh.

### Notes

- Futuro: agregar `expires_at` a `api_tokens`
- Futuro: implementar refresh token flow

---

## Matriz de Decisiones

| ADR | Decisión | Implementado | Riesgo | Futuro |
|-----|----------|--------------|--------|--------|
| **ADR-001** | Access Tokens `oat_*` stateless | ✅ | Bajo | Refresh tokens (v2) |
| **ADR-002** | VineJS para validación | ✅ | Bajo | Custom validators (advanced) |
| **ADR-003** | UserTransformer centralizado | ✅ | Bajo | JSON:API/GraphQL |
| **ADR-004** | SQLite + better-sqlite3 | ✅ | Medio | PostgreSQL (escala) |
| **ADR-005** | Guard `api` (AdonisJS Auth) | ✅ | Bajo | OAuth2/SAML |
| **ADR-006** | Prefijo `/api/v1` para versionado | ✅ | Bajo | `/api/v2` si breaking changes |
| **ADR-007** | `last_seen_at` en login | ✅ | Bajo | Event sourcing (auditoría) |
| **ADR-008** | Respuestas normalizadas `{ user }` | ✅ | Bajo | Paginación (v2) |
| **ADR-009** | Email normalización SIN confirmación | ✅ | **Alto** | Email confirmation (v2) |
| **ADR-010** | Password scrypt (AdonisJS) | ✅ | Bajo | MFA/2FA (v2) |
| **ADR-011** | Sin rate limiting | ⚠️ | **Alto** | Rate limiting (v1.1) |
| **ADR-012** | Sin refresh tokens | ⚠️ | **Medio** | Refresh token flow (v2) |

---

## Dependencias entre ADRs

```
ADR-001 (Tokens)
  ├─ ADR-005 (Guard `api`)
  └─ ADR-012 (Sin refresh tokens) → Futura: refresh token flow

ADR-002 (VineJS)
  └─ ADR-003 (UserTransformer) ← Serializar validados

ADR-004 (SQLite)
  └─ ADR-007 (`last_seen_at`)

ADR-006 (Versionado `/api/v1`)
  └─ ADR-008 (Respuestas normalizadas)

ADR-009 (Email sin confirmación)
  └─ Futura: Email confirmation (impacto en ADR-001, ADR-008)

ADR-010 (Password scrypt)
  └─ ADR-011 (Sin rate limiting) ← Complementarios
  └─ ADR-012 (Sin MFA/2FA) ← Futuro
```

---

## Roadmap de Mejoras (Future ADRs)

1. **ADR-013:** Email confirmation workflow
2. **ADR-014:** Rate limiting (IP + email-based)
3. **ADR-015:** Refresh tokens + short-lived access tokens
4. **ADR-016:** Two-factor authentication (TOTP/SMS)
5. **ADR-017:** OAuth2 / SAML integrations
6. **ADR-018:** Pagination en `/api/v1/users`
7. **ADR-019:** Audit logging (quién hizo qué, cuándo)
8. **ADR-020:** Database migration a PostgreSQL
