# Ausendo API

API REST de **Ausendo**, un sistema para gestionar solicitudes de vacaciones y permisos con flujo de aprobación.
El empleado solicita, el jefe de su área aprueba o rechaza (las solicitudes de los jefes las decide RR. HH.) y el sistema valida las reglas y descuenta el saldo automáticamente.

Proyecto final del Programa de formación en IA para desarrolladores de MyApps.

> Repositorio del frontend: `https://github.com/Geffrerson7/ausendo-frontend`
> API desplegada: `<URL de Vercel>`

## Stack

- **NestJS** + **TypeScript**
- **PostgreSQL** (Neon) con **Prisma**
- **JWT** para autenticación y guards por rol: access token de 15 minutos y refresh token en una cookie `HttpOnly` (`cookie-parser`)
- **Jest** + **supertest** para los tests
- **GitHub Actions** para correr los tests en cada pull request
- Despliegue en **Vercel**

## Requisitos

- Node.js 20 o superior
- pnpm (se activa con `corepack enable`, incluido en Node.js)
- Una base de datos PostgreSQL (Neon o local) para desarrollo y otra para tests

## Instalación

```bash
git clone https://github.com/Geffrerson7/ausendo-backend
cd ausendo-backend
pnpm install
cp .env.example .env          # completa los valores
cp .env.example .env.test     # usa una base de datos distinta para tests
pnpm prisma migrate dev
pnpm prisma db seed           # opcional: datos de ejemplo
pnpm start:dev
```

La API queda disponible en `http://localhost:3000`.

### Variables de entorno

| Variable | Descripción |
|---|---|
| `DATABASE_URL` | Cadena de conexión de PostgreSQL |
| `JWT_SECRET` | Clave para firmar el access token |
| `JWT_EXPIRES_IN` | Duración del access token: `15m` |
| `JWT_REFRESH_SECRET` | Clave para firmar el refresh token (distinta de `JWT_SECRET`) |
| `JWT_REFRESH_EXPIRES_IN` | Duración del refresh token, por ejemplo `7d` |
| `CORS_ORIGIN` | URL del frontend permitida |
| `PORT` | Puerto local (por defecto `3000`) |

Nunca subas `.env` ni `.env.test` al repositorio. En producción, las variables se configuran en Vercel.

## Scripts

| Comando | Para qué sirve |
|---|---|
| `pnpm start:dev` | Levantar la API en modo desarrollo |
| `pnpm test` | Tests unitarios |
| `pnpm test:e2e` | Tests de endpoints |
| `pnpm lint` | Revisar el estilo del código |
| `pnpm build` | Compilar para producción |
| `pnpm prisma migrate dev --name <nombre>` | Crear y aplicar una migración |
| `pnpm prisma db seed` | Cargar datos de ejemplo (roles, áreas, usuarios de prueba) |
| `pnpm prisma studio` | Ver los datos en el navegador |

## Arquitectura

**Monolito modular en NestJS**: una sola aplicación dividida en módulos por dominio. Cada módulo usa la arquitectura que su complejidad justifica:

- **`requests` (solicitudes): arquitectura hexagonal.** Concentra las reglas RN-01 a RN-06 y los estados, así que el dominio se aísla de NestJS y de Prisma.
- **Resto de módulos: tres capas.** Son principalmente CRUD.

```
Módulos por capas (auth, users, departments, balances, notifications):

Controller  →  Service  →  Repository  →  PrismaService  →  PostgreSQL
(entrada y     (reglas de   (consultas      (conexión)
 validación)    negocio)     a la base)

Módulo requests (puertos y adaptadores):

infrastructure/http  →  application  →  domain
(controller, DTOs)      (casos de uso)   (entidad, estados y reglas puras)
                             │
                             ▼
                          ports/  ←  infrastructure/ (Prisma, BalancesService, reloj…)
```

```
src/
├── main.ts
├── app.module.ts
├── modules/
│   ├── auth/ users/ departments/ balances/ notifications/
│   │   └── module, controller, service, dto/, entities/, repositories/
│   └── requests/
│       ├── domain/           # entidad, estados, reglas y errores (TypeScript puro)
│       ├── application/      # casos de uso: crear, aprobar, rechazar, cancelar y consultas
│       ├── ports/            # interfaces: repositorio, saldo, organización, notificaciones, transacción, reloj
│       └── infrastructure/   # http/ (controller, DTOs, filtro de errores), persistence/ (Prisma), adapters/
├── common/           # guards, decoradores, filtros, pipes e interceptores compartidos
├── config/           # configuración por entorno
└── database/         # PrismaService
prisma/               # schema.prisma, migraciones y seed
test/                 # tests de endpoints (e2e)
```

Reglas principales:
- Un módulo usa a otro solo a través de su servicio exportado; nunca toca sus tablas.
- En los módulos por capas, las reglas van en los servicios; en `requests`, van en `domain/`.
- `requests/domain` y `requests/application` no importan NestJS ni Prisma; todo lo externo entra por un puerto.
- Solo los repositorios (y en `requests`, solo `infrastructure/`) usan Prisma.
- Aprobar una solicitud y descontar el saldo ocurre en una sola transacción.

El sustento completo (por qué esta arquitectura, alternativas descartadas y cómo puede evolucionar) está en [`docs/ARQUITECTURA-BACKEND.md`](./docs/ARQUITECTURA-BACKEND.md).

## Roles

| Rol | Puede |
|---|---|
| `EMPLEADO` | Crear, ver y cancelar sus solicitudes; ver su saldo |
| `JEFE` | Todo lo del empleado; aprobar o rechazar las solicitudes de su área; ver el calendario del equipo (opcional, HU-08) |
| `ADMIN` (RR. HH.) | Registrar empleados y áreas, asignar jefes y saldos; ver todas las solicitudes; aprobar o rechazar las solicitudes de los jefes |

## Reglas de negocio

| Regla | Descripción | Dónde vive |
|---|---|---|
| RN-01 | No se pueden pedir más días de los disponibles en el saldo. | `requests/domain` |
| RN-02 | La fecha de inicio no puede estar en el pasado ni ser posterior a la de fin. | `requests/domain` |
| RN-03 | No se permiten solicitudes que se crucen con otra propia aprobada o pendiente. | `requests/domain` |
| RN-04 | Las solicitudes de un JEFE las aprueba o rechaza un ADMIN; las de cualquier otro usuario, el jefe de su área. Nadie decide sobre su propia solicitud. | `requests/domain` |
| RN-05 | Al aprobar se descuentan los días del saldo; al rechazar o cancelar, no. | `requests/domain` + `balances` |
| RN-06 | Solo se puede cancelar una solicitud en estado pendiente. | `requests/domain` |
| RN-07 | Las vacaciones se cuentan en días calendario, incluidos fines de semana y feriados (D. S. 002-2019-TR). Saldo anual: 30 días. | Conteo de días en `requests/domain`; saldo anual en `balances` |
| RN-08 | Solo RR. HH. (`ADMIN`) puede crear empleados, asignar jefes y modificar saldos. | Guards por rol + `balances` |

Además, toda área tiene un jefe y un usuario solo puede ser jefe de un área (409 "El usuario ya es jefe de otra área").

El detalle de cada regla, con sus criterios de aceptación, está en la sección `## Specs` de `odd/tasks/ausendo.md`.

## Endpoints principales

| Método | Ruta | Rol | Descripción |
|---|---|---|---|
| POST | `/auth/login` | Público | Iniciar sesión: devuelve `{ accessToken, user }` y crea la cookie del refresh token |
| POST | `/auth/refresh` | Público (con cookie) | Lee la cookie y devuelve un nuevo access token |
| POST | `/auth/logout` | Público (con cookie) | Borra la cookie del refresh token |
| GET | `/auth/me` | Todos | Datos del usuario actual |
| GET | `/balances/me` | Todos | Saldo de días del usuario |
| POST | `/requests` | Todos | Crear una solicitud |
| GET | `/requests/me` | Todos | Mis solicitudes |
| PATCH | `/requests/:id/cancel` | Dueño | Cancelar una solicitud pendiente |
| GET | `/requests/pending` | JEFE, ADMIN | Solicitudes pendientes que me toca decidir (JEFE: las de los empleados de su área; ADMIN: las de los jefes) |
| PATCH | `/requests/:id/approve` | JEFE, ADMIN | Aprobar (RN-04) |
| PATCH | `/requests/:id/reject` | JEFE, ADMIN | Rechazar con comentario (RN-04) |
| GET | `/requests/calendar` | JEFE | Ausencias del equipo por rango de fechas (opcional, HU-08) |
| GET | `/requests` | ADMIN | Todas las solicitudes, con filtros por área y estado |
| POST | `/users` | ADMIN | Registrar un empleado |
| GET | `/users` | ADMIN | Listar empleados |
| POST | `/departments` | ADMIN | Crear un área con su jefe (obligatorio) |
| PATCH | `/departments/:id` | ADMIN | Cambiar el jefe de un área |
| GET | `/departments` | ADMIN | Listar áreas con su jefe |
| PATCH | `/balances/:userId` | ADMIN | Asignar o modificar el saldo |
| GET | `/notifications` | Todos | Mis notificaciones (opcional, HU-10) |

Esta tabla se actualiza a medida que se completan las tasks.

## Forma de trabajo

### Mini-ODD

Cada pedido sigue 7 pasos: autorizar, explorar, resolver dudas, clasificar (pequeño o sustancial), registrar antes de escribir, implementar tarea por tarea y cerrar. El trabajo sustancial se registra en un solo documento, `odd/tasks/ausendo.md`:

```
Feature: ausendo-api · Estado: en curso

## Specs   S1 = pedido del proyecto; S2 a S11 = una por HU, con criterios como casillas - [ ]
## Tasks   - [ ] T1 · S2 · AUS-xx · <qué se hace> · commit: pendiente
## Log     L1 = pedido original literal; luego decisiones y resultados RED/GREEN con su commit
```

Una tarea se marca `[x]` solo cuando sus tests están en verde.

Las reglas que siguen los agentes de IA están en [`AGENTS.md`](./AGENTS.md), y las decisiones de arquitectura en [`docs/`](./docs/).

### TDD

Cada tarea sigue el ciclo RED → GREEN → refactor. El resultado de RED y de GREEN se anota en el Log de `odd/tasks/ausendo.md`, y la tarea queda en **un solo commit, con el test y el código juntos**, en Conventional Commits, en inglés y con la clave de Jira:

```
feat(AUS-22): add login with JWT and bcrypt
```

Qué se prueba y cómo:

| Qué | Tipo de test | Cómo |
|---|---|---|
| Reglas y estados de `requests/domain` | Unitario | Funciones puras, sin mocks ni base de datos |
| Casos de uso de `requests/application` | Unitario | Implementaciones falsas en memoria de los puertos |
| Servicios de los módulos por capas | Unitario | Repositorio simulado |
| Endpoints, guards y transacciones | e2e | supertest contra la base de datos de pruebas |

### Jira, ramas y pull requests

1. Cada task es una subtarea en Jira con su clave (`AUS-12`).
2. Se trabaja en una rama `feature/AUS-12-descripcion-corta`.
3. Se abre un pull request hacia `main` con la plantilla del repositorio.
4. GitHub Actions corre los tests; si fallan, no se puede hacer merge.
5. Otro integrante revisa (con ayuda de su agente) y aprueba.
6. Merge con **merge commit**, sin squash, para conservar el historial de commits por tarea.

Estados del tablero: Backlog → Listo → En curso → En revisión → Hecho.

## Requisitos del curso

| Requisito | Dónde se cumple |
|---|---|
| Harness | [`AGENTS.md`](./AGENTS.md), con el mini-ODD de 7 pasos |
| Specs, Tasks y Log | `odd/tasks/ausendo.md` |
| Commits por unidad de trabajo | Un commit por tarea, con el test y el código juntos (Conventional Commits + clave de Jira) |
| Tests automatizados que pasan | `pnpm test` y `pnpm test:e2e`, también en GitHub Actions en cada PR |
| Extensión propia | Skill `/revisar-spec` |
| Declaración de uso de IA | Sección [Declaración de uso de IA](#declaración-de-uso-de-ia) |

Alcance: HU-08 (calendario del equipo) y HU-10 (notificaciones) son opcionales.

## Despliegue

La API se despliega en Vercel desde la rama `main`. Las variables de entorno se configuran en el panel del proyecto en Vercel, nunca en el código.

## Equipo

| Integrante | Rol | Backend | Frontend | Agente de IA |
|---|---|---|---|---|
| `<Nombre>` | Full stack 1 | Módulo `requests`: solicitudes, aprobación, cancelación e historial (hexagonal) | Pantallas de solicitudes | Opencode / Codex (ChatGPT Plus) |
| `<Nombre>` | Full stack 2 | `auth`, `users`, `departments`, `balances` y `notifications` (opcional) | Login, dashboard y panel de RR. HH. | Claude Code (Claude Pro) |

## Declaración de uso de IA

Usamos agentes de IA para planificar, escribir tests, implementar y revisar código. Todas las reglas que siguen están en `AGENTS.md`. Las decisiones y los resultados de cada tarea (RED/GREEN y su commit) están en el Log de `odd/tasks/ausendo.md`. Además, `ai-log.md` (opcional) registra una entrada por HU y otra cada vez que deshicimos un cambio del agente, con: fecha, integrante y agente, task, prompt clave literal, qué propuso el agente, decisión (aceptado, rechazado o ajustado, y por qué) y cómo se verificó.

Ningún cambio se integra sin que una persona lo revise: cada pull request lo aprueba un integrante distinto al autor, después de correr los tests y leer el diff.

| Integrante | Herramienta y modelo | Qué hizo la IA | Qué hicimos nosotros |
|---|---|---|---|
| `<Nombre>` (Full stack 1) | Opencode / Codex – `<modelo>` | `<completar al final>` | `<completar al final>` |
| `<Nombre>` (Full stack 2) | Claude Code – `<modelo>` | `<completar al final>` | `<completar al final>` |
