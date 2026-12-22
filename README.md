# Lumavo

[![CI](https://github.com/tek0t0/lumavo/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/tek0t0/lumavo/actions/workflows/ci.yml)
[![Deploy](https://github.com/tek0t0/lumavo/actions/workflows/deploy.yml/badge.svg?branch=main)](https://github.com/tek0t0/lumavo/actions/workflows/deploy.yml)

Lumavo is a digital signage CMS: a cloud-hosted, multi-tenant platform for managing what plays on many screens from one place: upload media, build playlists with start and end dates, and assign them to screens running a lightweight browser player.

Status: early development. See [docs/project-overview.md](docs/project-overview.md) for the full design and [docs/adr/](docs/adr/README.md) for the architecture decisions.

## Live demo

**https://admin.lumavo.app**: every merge to `main` is deployed there automatically. Self-registration is off until the public launch, so access is personal: demo accounts are created on request (open an issue or contact the maintainer). Each account gets its own organization, the same experience a real customer has.

How the demo server is built and run: [docs/runbooks/server-operations.md](docs/runbooks/server-operations.md).

## Repository layout

| Folder       | Contents                                         |
| ------------ | ------------------------------------------------ |
| `api/`       | Spring Boot 4.2 backend (Java 25, Maven)         |
| `admin-ui/`  | React + TypeScript admin app (Vite, Tailwind, shadcn/ui) |
| `player-ui/` | Lightweight React + TypeScript player (planned)  |
| `contracts/` | Hand-written OpenAPI 3.0.3 contract, source of truth for the API |
| `infra/`     | Docker Compose for local services (PostgreSQL, SeaweedFS, Keycloak, Mailpit); `infra/prod/` production stack and server scripts; Caddy and Keycloak images |
| `docs/`      | Project overview, specifications, ADRs           |

## Running the backend

Requires a Java 25 JDK (`JAVA_HOME`); the Maven wrapper downloads Maven itself.

```bash
cd api
./mvnw spring-boot:run      # http://localhost:8080, health at /actuator/health
./mvnw test                 # unit tests
./mvnw verify               # unit + integration tests, formatting check
./mvnw spotless:apply       # format the code
```

## Running the admin UI

Requires Node.js 26 (`admin-ui/.nvmrc`), the local services from `infra/` (`docker compose up -d --wait`) and the backend.

```bash
cd admin-ui
npm install
npm run dev                 # http://localhost:5173, log in or register through Keycloak
npm test                    # component and unit tests
npm run build               # type check + production bundle
```

Verification emails from a local registration land in Mailpit at http://localhost:8025.
