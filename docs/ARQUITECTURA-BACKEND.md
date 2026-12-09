# Arquitectura del backend – Ausendo API

Este documento explica qué arquitectura elegimos para el backend, por qué la elegimos, qué alternativas descartamos y cómo puede evolucionar.

## 1. Contexto

| Factor | Situación |
|---|---|
| Producto | Gestión de vacaciones y permisos con aprobación (Ausendo) |
| Stack definido por el curso | NestJS, TypeScript, PostgreSQL, despliegue en Vercel |
| Equipo | 2 personas de nivel junior (2 full stack): Full stack 1 (`auth`, `users`, `departments`, `balances` y el panel de RR. HH.) y Full stack 2 (`requests`, `notifications` (opcional) y sus pantallas) |
| Plazo | 2 semanas |
| Exigencias del curso | TDD con test primero y un commit por unidad de trabajo; specs con criterios de aceptación; defensa oral **sin IA** |
| Dominio | 8 reglas de negocio (RN-01 a RN-08), datos muy relacionados y una operación crítica: aprobar y descontar el saldo |
| Dónde está la complejidad | Casi toda en las **solicitudes**: RN-01 a RN-06, el cálculo de días y una máquina de estados. El resto (empleados, áreas, saldos, notificaciones) es principalmente CRUD |

## 2. Decisión

**Monolito modular en NestJS, con arquitectura hexagonal (puertos y adaptadores) en el módulo `requests` y capas simples (controlador → servicio → repositorio) en los demás módulos. API REST, autenticación con JWT y PostgreSQL con Prisma.**

La idea es aplicar a cada parte la arquitectura que su complejidad justifica:

- **Monolito modular** para dividir el sistema por dominios de negocio, con un dueño por módulo y un solo despliegue.
- **Hexagonal en `requests`**, donde están las reglas y los estados, para que el dominio no dependa de NestJS ni de Prisma y se pueda probar con tests unitarios puros.
- **Capas simples en el resto**, porque son módulos CRUD y los puertos y adaptadores solo agregarían archivos sin aportar nada.

La organización general del código sigue la estructura de referencia para proyectos NestJS de [filetr.ee/nestjs](https://filetr.ee/nestjs), adaptada a Prisma (la referencia usa TypeORM).

```
Cliente (React)
      │  HTTP + JWT
      ▼
┌──────────────────────── Ausendo API (una sola aplicación) ─────────────────────────┐
│                                                                                    │
│  modules/   auth  users  departments  balances  notifications    → por capas       │
│             requests                                             → hexagonal       │
│                                                                                    │
│  Módulos por capas:                                                                │
│    Controller   →   Service   →   Repository   →   PrismaService                   │
│    (entrada y       (reglas de    (acceso a        (conexión a                     │
│     validación)      negocio)      datos)           la base)                       │
│                                                                                    │
│  Módulo requests (puertos y adaptadores):                                          │
│    infrastructure/http  →  application  →  domain                                  │
│    (controller, DTOs)      (casos de uso)   (entidad y reglas, sin frameworks)     │
│                                 │                                                  │
│                                 ▼                                                  │
│                              ports/  ←  implementados por infrastructure/          │
│                             (interfaces)  (Prisma, BalancesService, reloj, etc.)   │
│                                                                                    │
│  common/   guards, decoradores, filtros, pipes e interceptores compartidos         │
│  config/   configuración por entorno                                               │
└────────────────────────────────────────────────────────────────────────────────────┘
      │
      ▼
PostgreSQL (Neon)  ←  prisma/schema.prisma + migraciones versionadas
```

### Estructura de carpetas

```
ausendo-api/
├── src/
│   ├── main.ts                       # arranque: ValidationPipe global, CORS, filtros, cookie-parser
│   ├── app.module.ts                 # módulo raíz: importa los módulos de dominio
│   ├── modules/                      # un módulo por dominio de negocio
│   │   ├── auth/
│   │   │   ├── auth.module.ts
│   │   │   ├── auth.controller.ts    # POST /auth/login, /auth/refresh, /auth/logout; GET /auth/me
│   │   │   ├── auth.service.ts
│   │   │   ├── dto/                  # LoginDto
│   │   │   ├── strategies/           # jwt.strategy.ts
│   │   │   └── guards/               # jwt-auth.guard.ts
│   │   ├── users/
│   │   │   ├── users.module.ts
│   │   │   ├── users.controller.ts
│   │   │   ├── users.service.ts
│   │   │   ├── dto/                  # CreateUserDto
│   │   │   ├── entities/             # tipos de dominio (User, Role)
│   │   │   └── repositories/         # users.repository.ts
│   │   ├── departments/              # misma estructura que users
│   │   ├── balances/                 # misma estructura (saldo anual de RN-07, RN-08)
│   │   ├── notifications/            # misma estructura (opcional, HU-10)
│   │   └── requests/                 # HEXAGONAL (RN-01 a RN-06, cálculo de días)
│   │       ├── requests.module.ts    # conecta cada puerto con su adaptador (tokens de inyección)
│   │       ├── domain/               # TypeScript puro: no importa NestJS ni Prisma
│   │       │   ├── leave-request.ts          # entidad: estado y transiciones (approve, reject, cancel)
│   │       │   ├── leave-request.rules.ts    # funciones puras: RN-01, RN-02, RN-03, RN-04, conteo de días
│   │       │   ├── request-status.ts         # PENDIENTE | APROBADA | RECHAZADA | CANCELADA
│   │       │   ├── request-type.ts           # VACACIONES | PERMISO
│   │       │   └── errors.ts                 # errores de dominio (InsufficientBalanceError, etc.)
│   │       ├── application/          # casos de uso: orquestan dominio y puertos
│   │       │   ├── create-request.use-case.ts
│   │       │   ├── approve-request.use-case.ts
│   │       │   ├── reject-request.use-case.ts
│   │       │   ├── cancel-request.use-case.ts
│   │       │   └── queries/          # listados y calendario (opcional, HU-08); solo lectura
│   │       ├── ports/                # interfaces que el dominio necesita del exterior
│   │       │   ├── request-repository.port.ts
│   │       │   ├── balance.port.ts
│   │       │   ├── organization.port.ts      # rol del solicitante y jefe de su área (RN-04)
│   │       │   ├── notification.port.ts
│   │       │   ├── transaction.port.ts
│   │       │   └── clock.port.ts             # fecha de hoy (RN-02), reemplazable en tests
│   │       └── infrastructure/       # implementaciones concretas de los puertos
│   │           ├── http/             # requests.controller.ts, dto/, domain-exception.filter.ts
│   │           ├── persistence/      # prisma-request.repository.ts, request.mapper.ts
│   │           └── adapters/         # balance, organization, notification (primero uno que no hace nada), prisma-transaction, system-clock
│   ├── common/                       # piezas transversales, sin lógica de negocio
│   │   ├── decorators/               # @Roles(), @CurrentUser()
│   │   ├── filters/                  # formato único de errores { statusCode, message, error }
│   │   ├── guards/                   # roles.guard.ts
│   │   ├── interceptors/             # ej. logging de peticiones
│   │   ├── pipes/                    # ej. validación de fechas YYYY-MM-DD
│   │   └── middleware/
│   ├── config/
│   │   ├── app.config.ts             # puerto, CORS_ORIGIN, JWT (access y refresh)
│   │   └── database.config.ts        # DATABASE_URL
│   └── database/
│       ├── database.module.ts        # módulo global que expone PrismaService
│       └── prisma.service.ts
├── prisma/
│   ├── schema.prisma                 # modelos: User, Department, LeaveBalance, LeaveRequest, Notification
│   │                                 #   Department.jefeId: String @unique (obligatorio, un jefe por área)
│   ├── migrations/                   # historial versionado del esquema
│   └── seed.ts                       # datos de ejemplo: roles, áreas, usuarios de prueba
├── test/
│   ├── *.e2e-spec.ts                 # tests de endpoints con supertest
│   └── jest-e2e.json
├── odd/tasks/ausendo.md              # índice y tablero del mini-ODD
├── sdd/                              # una carpeta por HU: proposal, spec y tasks
├── docs/                             # este documento
├── .env.example                      # nombres de variables, sin valores reales
├── AGENTS.md
└── README.md
```

Los tests unitarios (`*.spec.ts`) van junto al archivo que prueban, por ejemplo `leave-request.rules.spec.ts` al lado de `leave-request.rules.ts`, o `users.service.spec.ts` al lado de `users.service.ts`. Los archivos `.env` y `.env.test` existen solo en local y están en `.gitignore`.

### Qué va en cada capa

**Módulos por capas** (`auth`, `users`, `departments`, `balances`, `notifications`):

| Capa | Responsabilidad | Ejemplo en Ausendo |
|---|---|---|
| **Controller** | Recibe la petición, valida la entrada con DTOs y devuelve la respuesta. Sin reglas de negocio. | `BalancesController.update()` |
| **DTO** | Define y valida la forma de los datos de entrada con `class-validator`. | `CreateUserDto` |
| **Service** | Aplica las reglas de negocio y coordina repositorios y otros servicios. | `BalancesService.discount()` descuenta días del saldo |
| **Repository** | Encapsula las consultas a la base de datos de su módulo. Es el único que usa Prisma. | `UsersRepository.findByEmail()` |
| **Entities** | Tipos y enums del dominio que usan los servicios. | `Role` |

**Módulo `requests`** (hexagonal):

| Capa | Responsabilidad | Puede importar | Ejemplo en Ausendo |
|---|---|---|---|
| **domain/** | Entidad, estados, transiciones y reglas de negocio como funciones puras. Lanza errores de dominio, no excepciones HTTP. | Nada externo (ni NestJS ni Prisma) | `LeaveRequest.approve()` solo permite pasar desde `PENDIENTE` (RN-06); `assertEnoughBalance()` (RN-01) |
| **application/** | Casos de uso: leen datos a través de los puertos, aplican el dominio y guardan el resultado. | `domain/` y `ports/` | `ApproveRequestUseCase` verifica RN-04 (ADMIN para las de un JEFE; jefe del área para las demás), aprueba y descuenta el saldo (RN-05) |
| **ports/** | Interfaces de lo que el dominio necesita del exterior. | `domain/` (solo tipos) | `BalancePort.discount(userId, days, tx)` |
| **infrastructure/** | Implementa los puertos y conecta con el mundo exterior: HTTP, Prisma y otros módulos. | Todo lo anterior, NestJS, Prisma y servicios exportados de otros módulos | `PrismaRequestRepository`, `BalanceAdapter` (usa `BalancesService`), `RequestsController` |

En NestJS las interfaces de TypeScript no existen en tiempo de ejecución, así que cada puerto se registra con un **token de inyección** (por ejemplo `REQUEST_REPOSITORY`) y `requests.module.ts` indica qué adaptador lo implementa:

```ts
providers: [
  { provide: REQUEST_REPOSITORY, useClass: PrismaRequestRepository },
  { provide: BALANCE_PORT, useClass: BalanceAdapter },
  ...
]
```

**`common/`** (para todos): piezas reutilizables sin lógica de negocio, como `RolesGuard` y `@Roles('JEFE')`.

### Módulos y responsables

| Módulo | Estilo | Responsabilidad | Exporta | Responsable |
|---|---|---|---|---|
| `auth` | Capas | Login, estrategia JWT | `JwtAuthGuard` | Full stack 1 |
| `users` | Capas | Empleados y roles | `UsersService` | Full stack 1 |
| `departments` | Capas | Áreas y jefes: toda área tiene jefe y un usuario es jefe de un solo área (409) | `DepartmentsService` | Full stack 1 |
| `balances` | Capas | Saldo anual de 30 días (RN-07), modificación solo por ADMIN (RN-08) | `BalancesService` | Full stack 1 |
| `requests` | Hexagonal | Solicitudes, aprobación, cancelación, historial, cálculo de días (RN-01 a RN-06) y calendario (opcional, HU-08) | Nada: solo expone su API HTTP | Full stack 2 |
| `notifications` | Capas | Notificaciones dentro de la app (opcional, HU-10) | `NotificationsService` | Full stack 2 |
| `common` (no es módulo de dominio) | — | Guards, decoradores, filtros y pipes compartidos | `RolesGuard`, `@Roles()`, `@CurrentUser()` | Full stack 1 |

### Reglas de los límites entre módulos

1. Un módulo solo usa otro a través de lo que ese módulo **exporta** (su servicio público). Los repositorios **nunca** se exportan.
2. Ningún módulo lee ni escribe en las tablas de otro. Ejemplo: `requests` descuenta el saldo a través de su puerto `BalancePort`, cuyo adaptador llama a `BalancesService`; nunca consulta la tabla de saldos directamente.
3. En los módulos por capas, las reglas de negocio viven en los **servicios**; en `requests`, viven en **`domain/`**. Los controladores solo reciben y responden.
4. Solo los repositorios (y en `requests`, solo `infrastructure/`) usan `PrismaService`.
5. En `requests`, `domain/` y `application/` **no importan** `@nestjs/*` ni `@prisma/client`. Las dependencias apuntan siempre hacia el dominio: `infrastructure → application → domain`.
6. `common/` no depende de ningún módulo de dominio.
7. Las dependencias entre módulos van en una sola dirección; no se permiten dependencias circulares. `requests` depende de `balances`, `departments`, `users` y `notifications` (solo desde sus adaptadores); ninguno de ellos depende de `requests`.
8. **Transacción al aprobar:** `ApproveRequestUseCase` ejecuta el cambio de estado y el descuento del saldo dentro de `TransactionPort.run(tx => ...)`. El adaptador `PrismaTransactionAdapter` abre `prisma.$transaction` y entrega el contexto `tx`, que el caso de uso pasa sin conocer su tipo a `RequestRepositoryPort.save(request, tx)` y a `BalancePort.discount(userId, days, tx)`. El `BalanceAdapter` llama a `BalancesService.discount(userId, days, tx)`. Así, el cambio de estado y el descuento se confirman juntos o no se hace ninguno.
9. **Errores:** el dominio lanza errores propios (`InsufficientBalanceError`, `OverlappingRequestError`, `NotDepartmentHeadError` cuando quien decide no es el jefe del área o, si la solicitud es de un JEFE, no es ADMIN (RN-04), etc.). El filtro `DomainExceptionFilter` de `requests/infrastructure/http/` los traduce a 422 o 403 con el formato estándar `{ statusCode, message, error }` y el mensaje exacto de la spec.

### Autenticación y sesión (JWT con refresh token)

| Pieza | Decisión |
|---|---|
| Access token | JWT firmado con `JWT_SECRET`, dura 15 minutos (`JWT_EXPIRES_IN=15m`). Va en el body del login y el frontend lo envía en `Authorization: Bearer`. |
| Refresh token | JWT firmado con un secreto distinto (`JWT_REFRESH_SECRET`), con duración `JWT_REFRESH_EXPIRES_IN` (por ejemplo `7d`). En el MVP **no se guarda en la base de datos**. |
| `POST /auth/login` | Devuelve `{ accessToken, user }` y crea la cookie del refresh token. |
| `POST /auth/refresh` | Lee la cookie, verifica el refresh token y devuelve un nuevo access token. |
| `POST /auth/logout` | Borra la cookie. |
| Cookie | `HttpOnly`, `Secure`, `SameSite=Strict`, `Path=/api/auth`. Se lee con `cookie-parser` (dependencia aprobada por el equipo), registrado en `main.ts`. |

**Por qué el `Path` de la cookie es `/api/auth` si la ruta de la API es `/auth`:** el frontend siempre llama a `/api/...` en su propio dominio, y la petición se reenvía a esta API sin el prefijo: en producción, con un rewrite del proyecto del frontend en Vercel, y en local, con el proxy de Vite. El navegador solo ve `/api/auth/...`, así que la cookie se limita a ese camino. De esta forma solo viaja en las llamadas de login, refresh y logout, y no en el resto de peticiones. Como para el navegador todo es del mismo origen, `SameSite=Strict` no bloquea la cookie.

**Límite aceptado del MVP:** como el refresh token no se guarda, el logout borra la cookie, pero no puede invalidar un token ya emitido antes de que venza. Si hiciera falta revocar sesiones, se guardaría el refresh token (o su hash) en la base de datos.

## 3. Por qué esta arquitectura

| Razón | Explicación |
|---|---|
| **Encaja con el equipo** | Cada módulo tiene un dueño. Los dos full stack trabajan en paralelo sin pisarse, y cada uno puede defender su parte sin IA. |
| **Hexagonal donde está la complejidad** | Las reglas RN-01 a RN-06 y los estados de la solicitud son el núcleo de Ausendo. Aislarlos del framework y de la base de datos hace que se puedan leer, probar y defender de forma independiente. |
| **Hace viable el TDD** | Las reglas de `requests/domain` se prueban con Jest como funciones puras, sin mocks ni base de datos (por ejemplo: saldo 5, pide 7 → `InsufficientBalanceError`). Los casos de uso se prueban con implementaciones falsas en memoria de los puertos. En los módulos por capas, el repositorio se reemplaza por uno simulado. Los endpoints se prueban aparte con supertest. |
| **Sin sobrediseño** | Los módulos CRUD mantienen controlador → servicio → repositorio. No pagamos el costo de puertos y adaptadores donde no hay reglas que proteger. |
| **Consistencia de datos** | Aprobar una solicitud cambia el estado y descuenta el saldo. Con una sola base de datos, eso cabe en una transacción: pasan las dos cosas o ninguna. |
| **Simplicidad operativa** | Un solo despliegue, un solo log y una sola base de datos. Menos cosas que pueden fallar en la semana de entrega. |
| **Es lo natural en NestJS** | El framework está diseñado alrededor de módulos e inyección de dependencias, que es justo lo que necesitan los puertos (tokens de inyección). La estructura general sigue una referencia conocida (`modules/`, `common/`, `config/`). |
| **Se puede explicar** | Cada estilo tiene una regla simple: en los módulos por capas, "cada capa tiene una sola responsabilidad"; en `requests`, "el dominio no conoce a nadie y todo lo externo entra por un puerto". |
| **JWT sin estado** | El servidor no guarda sesiones: ni el access token (15 min) ni el refresh token (en cookie `HttpOnly`) se guardan en la base de datos. Encaja con Vercel y permite escalar con más instancias (ver "Autenticación y sesión"). |

## 4. Alternativas consideradas

| Alternativa | Por qué la descartamos |
|---|---|
| **Microservicios** | Varios despliegues, comunicación por red y transacciones distribuidas para aprobar y descontar el saldo. Es demasiada complejidad para 2 personas y 2 semanas, sin un beneficio real a esta escala. |
| **Hexagonal en todos los módulos** | En los módulos CRUD (empleados, áreas, saldos, notificaciones) los puertos y adaptadores duplicarían archivos sin proteger ninguna regla importante. Lo aplicamos solo en `requests`. |
| **Solo capas en todos los módulos** | Era la opción inicial. Funciona, pero en `requests` las reglas quedarían mezcladas con el acceso a datos de Prisma dentro del servicio, y los tests necesitarían simular repositorios para probar cada regla. |
| **Monolito sin módulos** | Rápido al inicio, pero mezcla responsabilidades, genera conflictos de merge entre los dos full stack y es difícil de testear. |
| **Funciones serverless sueltas** | Cada endpoint por separado complica compartir los guards, la validación y las transacciones. |
| **GraphQL** | Agrega una curva de aprendizaje que no necesitamos. REST es suficiente para las pantallas de Ausendo y más fácil de probar. |

## 5. Consecuencias

**A favor**
- Desarrollo en paralelo con límites claros.
- Reglas de negocio de solicitudes probadas como funciones puras: tests rápidos, sin base de datos y fáciles de leer.
- El dominio de solicitudes no depende de NestJS ni de Prisma.
- Transacciones simples y datos consistentes.
- Un solo lugar para desplegar y depurar.

**En contra (y cómo lo manejamos)**
- **Dos estilos de módulo en el mismo proyecto.** Puede confundir al principio. Lo manejamos con la tabla de módulos de la sección 2, que indica el estilo de cada uno, y con las reglas en `AGENTS.md`.
- **Más archivos en `requests`** (puertos, adaptadores, mapper, filtro de errores). Es el costo de aislar el dominio; se concentra en un solo módulo con un solo dueño.
- **Tokens de inyección en NestJS.** Como las interfaces no existen en tiempo de ejecución, cada puerto necesita un token y una línea en `requests.module.ts`. Es código repetitivo, pero siempre sigue el mismo patrón.
- **Pasar la transacción a través de los puertos.** El contexto `tx` viaja como un valor opaco por el caso de uso. Lo documentamos en la regla 8 y lo cubrimos con un test e2e que verifica que, si falla el descuento, la solicitud sigue en `PENDIENTE`.
- **Toda la aplicación escala junta.** A esta escala no es un problema. Si crece, se escala horizontalmente porque JWT no guarda estado.
- **Riesgo de que los módulos se mezclen con el tiempo.** Lo evitamos con las reglas de límites de la sección 2, la revisión de cada PR y el `AGENTS.md`. Las importaciones prohibidas en `domain/` y `application/` se pueden verificar con la regla `no-restricted-imports` de ESLint, sin dependencias nuevas.
- **Los repositorios de los módulos por capas dependen de Prisma.** Es una dependencia aceptada y está aislada en una sola capa. Si un módulo se complica, se convierte a hexagonal siguiendo el mismo patrón que `requests` (ver sección 6).
- **NestJS en Vercel.** Vercel está pensado para funciones serverless. Lo probamos en el primer sprint; si da problemas, desplegamos la API en otro servicio.

## 6. Evolución futura

El diseño permite crecer por etapas sin reescribir:

```
Hoy: monolito modular + hexagonal en requests
  → + eventos internos (ej. "SolicitudAprobada" genera la notificación)
  → + hexagonal en otros módulos si sus reglas crecen (ej. balances con fraccionamiento del D. L. 1405)
  → + cola de mensajes y caché (Redis)
  → + multi-empresa (SaaS)
  → solo si hace falta: extraer módulos como microservicios
```

Como `requests` ya se comunica con el exterior solo a través de puertos, cambiar una implementación (por ejemplo, que las notificaciones se envíen por eventos o por correo) solo requiere un adaptador nuevo, sin tocar el dominio. Y como los demás módulos tienen límites claros y el acceso a datos aislado en repositorios, convertirlos a hexagonal o extraerlos más adelante es mucho más sencillo que partir un monolito desordenado.

## 7. Resumen para la defensa

> Elegimos un **monolito modular en NestJS** porque es lo adecuado para el tamaño del equipo y del plazo: cada integrante es dueño de un módulo y todo se despliega junto, con PostgreSQL y transacciones para mantener consistente el saldo de días. Dentro de ese monolito aplicamos la arquitectura que cada parte necesita: en el módulo de **solicitudes**, que concentra las reglas RN-01 a RN-06 y los estados, usamos **arquitectura hexagonal** para que el dominio no dependa de NestJS ni de Prisma y sus reglas se prueben con tests unitarios puros; en los módulos **CRUD** usamos controlador, servicio y repositorio para no sobrediseñar. Descartamos microservicios por su complejidad y la hexagonal en todos los módulos porque no aporta donde no hay reglas que proteger.
