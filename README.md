# Ausendo API

API REST de **Ausendo**, un sistema para gestionar solicitudes de vacaciones y permisos con flujo de aprobación.
El empleado solicita, el jefe de área aprueba o rechaza y el sistema valida las reglas y descuenta el saldo automáticamente.

Proyecto final del Programa de formación en IA para desarrolladores de MyApps.

> Repositorio del frontend: `<URL del repo del frontend>`
> API desplegada: `<URL de Vercel>`

## Stack

- **NestJS** + **TypeScript**
- **PostgreSQL** (Neon) con **Prisma**
- **JWT** para autenticación y guards por rol
- **Jest** + **supertest** para los tests
- **GitHub Actions** para correr los tests en cada pull request
- Despliegue en **Vercel**

## Requisitos

- Node.js 20 o superior
- npm
- Una base de datos PostgreSQL (Neon o local) para desarrollo y otra para tests

## Instalación

```bash
git clone <URL de este repositorio>
cd ausendo-api
npm install
cp .env.example .env          # completa los valores
cp .env.example .env.test     # usa una base de datos distinta para tests
npx prisma migrate dev
npm run start:dev
```

La API queda disponible en `http://localhost:3000`.

### Variables de entorno

| Variable | Descripción |
|---|---|
| `DATABASE_URL` | Cadena de conexión de PostgreSQL |
| `JWT_SECRET` | Clave para firmar los tokens |
| `JWT_EXPIRES_IN` | Duración del token, por ejemplo `1d` |
| `CORS_ORIGIN` | URL del frontend permitida |
| `PORT` | Puerto local (por defecto `3000`) |

Nunca subas `.env` ni `.env.test` al repositorio. En producción, las variables se configuran en Vercel.

## Scripts

| Comando | Para qué sirve |
|---|---|
| `npm run start:dev` | Levantar la API en modo desarrollo |
| `npm run test` | Tests unitarios |
| `npm run test:e2e` | Tests de endpoints |
| `npm run lint` | Revisar el estilo del código |
| `npm run build` | Compilar para producción |
| `npx prisma migrate dev --name <nombre>` | Crear y aplicar una migración |
| `npx prisma studio` | Ver los datos en el navegador |

## Roles

| Rol | Puede |
|---|---|
| `EMPLEADO` | Crear, ver y cancelar sus solicitudes; ver su saldo |
| `JEFE` | Todo lo del empleado; aprobar o rechazar las solicitudes de su área; ver el calendario del equipo |
| `ADMIN` (RR. HH.) | Registrar empleados y áreas, asignar jefes y saldos; ver todas las solicitudes |

## Reglas de negocio

| Regla | Descripción |
|---|---|
| RN-01 | No se pueden pedir más días de los disponibles en el saldo. |
| RN-02 | La fecha de inicio no puede estar en el pasado ni ser posterior a la de fin. |
| RN-03 | No se permiten solicitudes que se crucen con otra propia aprobada o pendiente. |
| RN-04 | Solo el jefe del área del solicitante aprueba o rechaza, nunca su propia solicitud. |
| RN-05 | Al aprobar se descuentan los días del saldo; al rechazar o cancelar, no. |
| RN-06 | Solo se puede cancelar una solicitud en estado pendiente. |
| RN-07 | Las vacaciones se cuentan en días calendario, incluidos fines de semana y feriados (D. S. 002-2019-TR). Saldo anual: 30 días. |
| RN-08 | Solo RR. HH. (`ADMIN`) puede crear empleados, asignar jefes y modificar saldos. |

El detalle de cada regla, con sus criterios de aceptación, está en `odd/tasks/`.

## Endpoints principales

| Método | Ruta | Rol | Descripción |
|---|---|---|---|
| POST | `/auth/login` | Público | Iniciar sesión |
| GET | `/auth/me` | Todos | Datos del usuario actual |
| GET | `/balances/me` | Todos | Saldo de días del usuario |
| POST | `/requests` | Todos | Crear una solicitud |
| GET | `/requests/me` | Todos | Mis solicitudes |
| PATCH | `/requests/:id/cancel` | Dueño | Cancelar una solicitud pendiente |
| GET | `/requests/pending` | JEFE | Solicitudes pendientes de mi área |
| PATCH | `/requests/:id/approve` | JEFE | Aprobar |
| PATCH | `/requests/:id/reject` | JEFE | Rechazar con comentario |
| GET | `/requests/calendar` | JEFE | Ausencias del equipo por rango de fechas |
| GET | `/requests` | ADMIN | Todas las solicitudes, con filtros por área y estado |
| POST | `/users` | ADMIN | Registrar un empleado |
| POST | `/departments` | ADMIN | Crear un área y asignar su jefe |
| PATCH | `/balances/:userId` | ADMIN | Asignar o modificar el saldo |
| GET | `/notifications` | Todos | Mis notificaciones |

Esta tabla se actualiza a medida que se completan las tasks.

## Forma de trabajo

### Mini-ODD

Cada funcionalidad tiene una **spec** con criterios de aceptación y se divide en **tasks** de 1 a 2 horas. Todo vive en `odd/tasks/`:

```
odd/tasks/
├── specs/   # una spec por historia de usuario
├── tasks/   # una task por unidad de trabajo, con responsable
└── log/     # qué se hizo y cómo se verificó en cada task
```

Las reglas que siguen los agentes de IA están en [`AGENTS.md`](./AGENTS.md).

### TDD

Cada task sigue el ciclo RED → GREEN → refactor, y cada paso queda en su propio commit:

```
test(AUS-12): RN-01 saldo insuficiente (RED)
feat(AUS-12): validar saldo al crear solicitud (GREEN)
```

### Jira, ramas y pull requests

1. Cada task es una subtarea en Jira con su clave (`AUS-12`).
2. Se trabaja en una rama `feature/AUS-12-descripcion-corta`.
3. Se abre un pull request hacia `main` con la plantilla del repositorio.
4. GitHub Actions corre los tests; si fallan, no se puede hacer merge.
5. Otro integrante revisa (con ayuda de su agente) y aprueba.
6. Merge con **merge commit**, sin squash, para conservar el historial RED/GREEN.

Estados del tablero: Backlog → Listo → En curso → En revisión → Hecho.

## Despliegue

La API se despliega en Vercel desde la rama `main`. Las variables de entorno se configuran en el panel del proyecto en Vercel, nunca en el código.

## Equipo

| Integrante | Rol | Módulo | Agente de IA |
|---|---|---|---|
| `<Nombre>` | Full stack | Auth, roles, empleados y saldos (panel de RR. HH.) | Claude Code (Claude Pro) |
| `<Nombre>` | Full stack | Solicitudes y flujo de aprobación | Opencode / Codex (ChatGPT Plus) |
| `<Nombre>` | Frontend | Dashboard, calendario y notificaciones | Google Antigravity (Google AI Plus) |

## Declaración de uso de IA

Usamos agentes de IA para planificar, escribir tests, implementar y revisar código. Todas las reglas que siguen están en `AGENTS.md`, y cada interacción relevante (prompt literal, propuesta, decisión y verificación) está registrada en `ai-log.md`.

Ningún cambio se integra sin que una persona lo revise: cada pull request lo aprueba un integrante distinto al autor, después de correr los tests y leer el diff.

| Integrante | Herramienta y modelo | Qué hizo la IA | Qué hicimos nosotros |
|---|---|---|---|
| `<Nombre>` | Claude Code – `<modelo>` | `<completar al final>` | `<completar al final>` |
| `<Nombre>` | Opencode / Codex – `<modelo>` | `<completar al final>` | `<completar al final>` |
| `<Nombre>` | Google Antigravity – `<modelo>` | `<completar al final>` | `<completar al final>` |