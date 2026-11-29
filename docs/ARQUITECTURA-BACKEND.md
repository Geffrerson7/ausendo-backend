# Arquitectura del backend – Ausendo API

Este documento explica qué arquitectura elegimos para el backend, por qué la elegimos, qué alternativas descartamos y cómo puede evolucionar.

## 1. Contexto

| Factor | Situación |
|---|---|
| Producto | Gestión de vacaciones y permisos con aprobación (Ausendo) |
| Stack definido por el curso | NestJS, TypeScript, PostgreSQL, despliegue en Vercel |
| Equipo | 3 personas de nivel junior (2 full stack, 1 frontend) |
| Plazo | 2 semanas |
| Exigencias del curso | TDD con commits RED/GREEN, specs con criterios de aceptación, defensa oral **sin IA** |
| Dominio | 8 reglas de negocio (RN-01 a RN-08), datos muy relacionados y una operación crítica: aprobar y descontar el saldo |

## 2. Decisión

**Monolito modular en NestJS, con capas dentro de cada módulo (controlador → servicio → repositorio), API REST, autenticación con JWT y PostgreSQL con Prisma.**

La organización del código sigue la estructura de referencia para proyectos NestJS de [filetr.ee/nestjs](https://filetr.ee/nestjs), adaptada a Prisma (la referencia usa TypeORM).

```
Cliente (React)
      │  HTTP + JWT
      ▼
┌──────────────────────── Ausendo API (una sola aplicación) ────────────────────────┐
│                                                                                    │
│  modules/   auth   users   departments   balances   requests   notifications       │
│                                                                                    │
│  Dentro de cada módulo:                                                            │
│    Controller   →   Service   →   Repository   →   PrismaService                   │
│    (entrada y       (reglas de    (acceso a        (conexión a                     │
│     validación)      negocio)      datos)           la base)                       │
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
│   ├── main.ts                       # arranque: ValidationPipe global, CORS, filtros
│   ├── app.module.ts                 # módulo raíz: importa los módulos de dominio
│   ├── modules/                      # un módulo por dominio de negocio
│   │   ├── auth/
│   │   │   ├── auth.module.ts
│   │   │   ├── auth.controller.ts    # POST /auth/login, GET /auth/me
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
│   │   ├── balances/                 # misma estructura (RN-07, RN-08)
│   │   ├── requests/                 # misma estructura (RN-01 a RN-06)
│   │   └── notifications/            # misma estructura
│   ├── common/                       # piezas transversales, sin lógica de negocio
│   │   ├── decorators/               # @Roles(), @CurrentUser()
│   │   ├── filters/                  # formato único de errores { statusCode, message, error }
│   │   ├── guards/                   # roles.guard.ts
│   │   ├── interceptors/             # ej. logging de peticiones
│   │   ├── pipes/                    # ej. validación de fechas YYYY-MM-DD
│   │   └── middleware/
│   ├── config/
│   │   ├── app.config.ts             # puerto, CORS_ORIGIN, JWT
│   │   └── database.config.ts        # DATABASE_URL
│   └── database/
│       ├── database.module.ts        # módulo global que expone PrismaService
│       └── prisma.service.ts
├── prisma/
│   ├── schema.prisma                 # modelos: User, Department, LeaveBalance, LeaveRequest, Notification
│   ├── migrations/                   # historial versionado del esquema
│   └── seed.ts                       # datos de ejemplo: roles, áreas, usuarios de prueba
├── test/
│   ├── *.e2e-spec.ts                 # tests de endpoints con supertest
│   └── jest-e2e.json
├── odd/tasks/                        # specs, tasks y log del mini-ODD
├── docs/                             # este documento
├── .env.example                      # nombres de variables, sin valores reales
├── AGENTS.md
└── README.md
```

Los tests unitarios (`*.spec.ts`) van junto al archivo que prueban, por ejemplo `requests.service.spec.ts` al lado de `requests.service.ts`. Los archivos `.env` y `.env.test` existen solo en local y están en `.gitignore`.

### Qué va en cada capa

| Capa | Responsabilidad | Ejemplo en Ausendo |
|---|---|---|
| **Controller** | Recibe la petición, valida la entrada con DTOs y devuelve la respuesta. Sin reglas de negocio. | `RequestsController.approve()` |
| **DTO** | Define y valida la forma de los datos de entrada con `class-validator`. | `CreateRequestDto` (tipo, fechas, comentario) |
| **Service** | Aplica las reglas de negocio y coordina repositorios y otros servicios. | `RequestsService.approve()` verifica RN-04 y descuenta el saldo (RN-05) |
| **Repository** | Encapsula las consultas a la base de datos de su módulo. Es el único que usa Prisma. | `RequestsRepository.findOverlapping()` para RN-03 |
| **Entities** | Tipos y enums del dominio que usan los servicios. | `RequestStatus`, `Role` |
| **common/** | Piezas reutilizables por todos los módulos, sin lógica de negocio. | `RolesGuard` + `@Roles('JEFE')` |

### Módulos y responsables

| Módulo | Responsabilidad | Exporta | Responsable |
|---|---|---|---|
| `auth` | Login, estrategia JWT | `JwtAuthGuard` | Full stack 2 |
| `users` | Empleados y roles | `UsersService` | Full stack 2 |
| `departments` | Áreas y jefes | `DepartmentsService` | Full stack 2 |
| `balances` | Saldo anual de días (RN-07, RN-08) | `BalancesService` | Full stack 2 |
| `requests` | Solicitudes y aprobación (RN-01 a RN-06) | `RequestsService` | Full stack 1 |
| `notifications` | Notificaciones dentro de la app | `NotificationsService` | Frontend |
| `common` (no es módulo de dominio) | Guards, decoradores, filtros y pipes compartidos | `RolesGuard`, `@Roles()`, `@CurrentUser()` | Full stack 2 |

### Reglas de los límites entre módulos

1. Un módulo solo usa otro a través de lo que ese módulo **exporta** (su servicio público). Los repositorios **nunca** se exportan.
2. Ningún módulo lee ni escribe en las tablas de otro. Ejemplo: `requests` descuenta el saldo llamando a `BalancesService`, no con una consulta propia a la tabla de saldos.
3. Las reglas de negocio viven en los **servicios**; los controladores solo reciben y responden, y los repositorios solo consultan.
4. Solo los repositorios usan `PrismaService`.
5. `common/` no depende de ningún módulo de dominio.
6. Las dependencias van en una sola dirección; no se permiten dependencias circulares.
7. **Transacción al aprobar:** `RequestsService` abre `prisma.$transaction` y pasa el cliente de la transacción a `BalancesService.discount(userId, days, tx)`, para que el cambio de estado y el descuento del saldo se confirmen juntos o no se haga ninguno.

## 3. Por qué esta arquitectura

| Razón | Explicación |
|---|---|
| **Encaja con el equipo** | Cada módulo tiene un dueño. Los dos full stack trabajan en paralelo sin pisarse, y cada uno puede defender su parte sin IA. |
| **Hace viable el TDD** | Las reglas están en los servicios y el acceso a datos en los repositorios. En los tests unitarios se reemplaza el repositorio por uno simulado y las reglas se prueban con Jest sin base de datos. Los endpoints se prueban aparte con supertest. |
| **Consistencia de datos** | Aprobar una solicitud cambia el estado y descuenta el saldo. Con una sola base de datos, eso cabe en una transacción: pasan las dos cosas o ninguna. |
| **Simplicidad operativa** | Un solo despliegue, un solo log y una sola base de datos. Menos cosas que pueden fallar en la semana de entrega. |
| **Es lo natural en NestJS** | El framework está diseñado alrededor de módulos, y la estructura sigue una referencia conocida (`modules/`, `common/`, `config/`). Los agentes de IA la reconocen, lo que reduce el código raro. |
| **Se puede explicar** | Controlador → servicio → repositorio es fácil de explicar y de modificar en la defensa oral: cada capa tiene una sola responsabilidad. |
| **JWT sin estado** | El servidor no guarda sesiones, lo que encaja con Vercel y permite escalar con más instancias. |

## 4. Alternativas consideradas

| Alternativa | Por qué la descartamos |
|---|---|
| **Microservicios** | Varios despliegues, comunicación por red y transacciones distribuidas para aprobar y descontar el saldo. Es demasiada complejidad para 3 personas y 2 semanas, sin un beneficio real a esta escala. |
| **Arquitectura hexagonal completa** | Aísla muy bien las reglas, pero agrega interfaces, adaptadores y carpetas extra que habría que defender sin IA. Es buena opción si el dominio se complica (ver sección 6). |
| **Monolito sin módulos** | Rápido al inicio, pero mezcla responsabilidades, genera conflictos de merge entre los dos full stack y es difícil de testear. |
| **Funciones serverless sueltas** | Cada endpoint por separado complica compartir los guards, la validación y las transacciones. |
| **GraphQL** | Agrega una curva de aprendizaje que no necesitamos. REST es suficiente para las pantallas de Ausendo y más fácil de probar. |

## 5. Consecuencias

**A favor**
- Desarrollo en paralelo con límites claros.
- Tests rápidos y enfocados en las reglas de negocio.
- Transacciones simples y datos consistentes.
- Un solo lugar para desplegar y depurar.

**En contra (y cómo lo manejamos)**
- **Toda la aplicación escala junta.** A esta escala no es un problema. Si crece, se escala horizontalmente porque JWT no guarda estado.
- **Riesgo de que los módulos se mezclen con el tiempo.** Lo evitamos con las reglas de límites de la sección 2, la revisión de cada PR y el `AGENTS.md`.
- **Más archivos por módulo** (DTO, repositorio, entidades). Es el costo de tener capas claras; la estructura es la misma en todos los módulos, así que se aprende una vez.
- **Los repositorios dependen de Prisma.** Es una dependencia aceptada y está aislada en una sola capa. Si hace falta cambiar de base de datos, se convierten los repositorios en puertos con adaptadores (ver sección 6).
- **NestJS en Vercel.** Vercel está pensado para funciones serverless. Lo probamos en el primer sprint; si da problemas, desplegamos la API en otro servicio.

## 6. Evolución futura

El diseño permite crecer por etapas sin reescribir:

```
Hoy: monolito modular
  → + eventos internos (ej. "SolicitudAprobada" genera la notificación)
  → + los repositorios pasan a ser puertos (interfaces) con adaptadores de Prisma (hexagonal)
  → + cola de mensajes y caché (Redis)
  → + multi-empresa (SaaS)
  → solo si hace falta: extraer módulos como microservicios
```

Como los módulos ya tienen límites claros y el acceso a datos está aislado en repositorios, pasar a hexagonal o extraer un módulo más adelante es mucho más sencillo que partir un monolito desordenado.

## 7. Resumen para la defensa

> Elegimos un **monolito modular en NestJS** porque es lo adecuado para el tamaño del equipo y del plazo: cada integrante es dueño de un módulo, cada módulo separa controlador, servicio y repositorio, las reglas de negocio están en los servicios para poder testearlas con TDD, y PostgreSQL con transacciones mantiene consistente el saldo de días. Descartamos microservicios por su complejidad y la arquitectura hexagonal completa por las capas extra, pero diseñamos los límites entre módulos para que el sistema pueda evolucionar hacia eventos, hexagonal o microservicios si crece.
