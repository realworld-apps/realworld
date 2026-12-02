---
title: README guidelines
---

Visitors often land directly on an implementation repository (for example from GitHub search or [CodebaseShow](https://codebase.show/projects/realworld)) without knowing what **RealWorld** or **Conduit** is. As proposed in [issue #103](https://github.com/realworld-apps/realworld/issues/103), a consistent README gives newcomers immediate context, clear local setup steps, and instructions for pairing a frontend with a backend.

Treat the **Required sections** below as what every implementation README **should** include (matching the requirement in [Expectations](/implementation-creation/expectations/)), and the **Optional sections** as recommended additions where they help explain your stack.

## Required sections

Every implementation README should include the following sections:

1. **Header & "What is RealWorld?"**:
   - Project name and a one-line summary of the framework/stack.
   - Links to the [RealWorld repository](https://github.com/realworld-apps/realworld), [documentation](https://docs.realworld.show/), [live demo](https://demo.realworld.show), and [public API](https://api.realworld.show/api).
   - A short **"What is RealWorld?"** blurb explaining that Conduit is a Medium.com clone built against a shared specification so any frontend can work with any backend.
2. **Prerequisites and dependencies**:
   - Required language/runtime versions, package managers, database engines, or system tools.
   - Platform-specific notes (macOS, Linux, Windows/WSL) where setup differs.
3. **Ports and configuration**:
   - Default port(s) the application listens on and how to change them if there is a conflict.
   - Required and optional environment variables (for example API base URL, database URL, JWT secret, or server port) and where to configure them.
4. **How to run the application**:
   - Step-by-step commands to install dependencies, initialize state (such as database migrations/seeds), and start the app locally.
   - **Backends** should explain how to pair with a frontend (for example, choosing one from [CodebaseShow](https://codebase.show/projects/realworld?category=frontend) or pointing the [Angular example frontend](https://github.com/realworld-apps/angular-realworld-example-app) at the local API URL).
   - **Frontends** should explain how to point at a local backend (such as the official [Nitro + Prisma + Zod backend](https://github.com/realworld-apps/nitro-prisma-zod-realworld-example-app)) or the hosted [public Demo API](https://api.realworld.show/api) (see the [Frontend API guide](/specifications/frontend/api/)).
5. **How to manually test**:
   - **Backends**: how to exercise endpoints manually using the [Bruno collection](/specifications/backend/bruno/), [Hurl](/specifications/backend/hurl/), or `curl` commands.
   - **Frontends**: how to walk through key flows in the browser (signing up, creating/editing articles, commenting, favoriting, following).
6. **How to run automated tests**:
   - How to run the implementation's own unit tests (see [Frontend tests](/specifications/frontend/tests/) and [Backend tests](/specifications/backend/tests/)).
   - **Backends**: how to validate against the [Hurl API suite](/specifications/backend/hurl/) (and generated [Bruno suite](/specifications/backend/bruno/)) in [`specs/api/`](https://github.com/realworld-apps/realworld/tree/main/specs/api).
   - **Frontends**: how to run the shared [Playwright E2E suite](/specifications/frontend/tests/) in [`specs/e2e/`](https://github.com/realworld-apps/realworld/tree/main/specs/e2e).
7. **Links and resources**:
   - Links to official documentation for the language, framework, and major libraries used, plus the [RealWorld specs](https://docs.realworld.show/introduction/).

## Optional sections

These sections are recommended when they add useful context for learners exploring the codebase:

- **Code overview / architecture**: folder layout, key modules, and framework-specific design choices.
- **Deployment instructions**: Docker setup, build commands, or cloud hosting notes.
- **Acknowledgements**: credit for contributors, maintainers, or reference implementations.

## Templates

Copy and adapt the template that matches your repository, replacing the `<placeholder>` values with details for your implementation.

### Frontend README template

````markdown
# <Framework / Stack> RealWorld Example App

> <Framework / Stack> codebase containing real-world examples (CRUD, auth, advanced patterns, etc.) that adheres to the [RealWorld](https://github.com/realworld-apps/realworld) spec and API.

[Live Demo](https://demo.realworld.show) · [RealWorld Docs](https://docs.realworld.show/) · [Public Demo API](https://api.realworld.show/api) · [Explore Other Implementations](https://codebase.show/projects/realworld)

## What is RealWorld?

**Conduit** (the RealWorld demo app) is a social blogging site (a Medium.com clone) built using a shared [frontend specification](https://docs.realworld.show/specifications/frontend/templates/) and [API specification](https://docs.realworld.show/specifications/backend/introduction/). Because every implementation follows the same contract, you can pair this frontend with any RealWorld backend.

## Prerequisites and dependencies

- <Runtime / language and minimum version, e.g. Node.js 20+ or Bun 1.x>
- <Package manager and version>
- <Any platform-specific notes, if applicable>

## Ports and configuration

- **Default port:** `<port, e.g. 3000>` — change it via `<CLI flag or env var, e.g. PORT=4000>`.
- **Environment variables:**
  - `<API_URL_VAR>` — base URL of the RealWorld API (defaults to `<default value, e.g. https://api.realworld.show/api>`).

## How to run the application

1. Install dependencies:

   ```bash
   <install command>
   ```

2. Point the app at a backend:
   - To use the hosted public API, set `<API_URL_VAR>=https://api.realworld.show/api` (note: public API content visibility limitations are described in the [Frontend API docs](https://docs.realworld.show/specifications/frontend/api/)).
   - To run against a local backend (for example, the [Nitro + Prisma + Zod backend](https://github.com/realworld-apps/nitro-prisma-zod-realworld-example-app) or any backend from [CodebaseShow](https://codebase.show/projects/realworld?category=backend)), set `<API_URL_VAR>=http://localhost:<backend-port>/api`.

3. Start the development server:

   ```bash
   <dev server command>
   ```

4. Open `http://localhost:<port>` in your browser.

## How to manually test

1. Open `http://localhost:<port>` in your browser.
2. Register a new user at `/register` (or sign in at `/login`).
3. Create an article at `/editor` (type tags and press `Enter` to add each tag), publish it, edit or delete it, post comments, and favorite/follow other users.

## How to run automated tests

- **Unit tests:**

  ```bash
  <unit test command>
  ```

- **Shared Playwright E2E suite** (from [`specs/e2e/`](https://github.com/realworld-apps/realworld/tree/main/specs/e2e); see [Frontend tests](https://docs.realworld.show/specifications/frontend/tests/)):

  ```bash
  <playwright test command>
  ```

## Links and resources

- [<Framework> documentation](<framework-docs-url>)
- [RealWorld documentation](https://docs.realworld.show/)
- [RealWorld shared CSS theme](https://github.com/realworld-apps/realworld/blob/main/assets/theme/styles.css)
- [RealWorld E2E selectors contract](https://github.com/realworld-apps/realworld/blob/main/specs/e2e/SELECTORS.md)

## Code overview (optional)

> Briefly describe the directory layout, state management, routing, and key architectural choices.

## Deployment (optional)

> Document production build commands, Docker usage, or environment configuration for hosting.

## Acknowledgements (optional)

> Credit contributors or reference implementations that helped shape this repo.
````

### Backend README template

````markdown
# <Framework / Stack> RealWorld Example App

> <Framework / Stack> codebase containing real-world examples (CRUD, auth, advanced patterns, etc.) that adheres to the [RealWorld](https://github.com/realworld-apps/realworld) spec and API.

[Live Demo](https://demo.realworld.show) · [RealWorld Docs](https://docs.realworld.show/) · [API Spec](https://github.com/realworld-apps/realworld/tree/main/specs/api) · [Explore Frontends](https://codebase.show/projects/realworld?category=frontend)

## What is RealWorld?

**Conduit** (the RealWorld demo app) is a social blogging site (a Medium.com clone) built using a shared [API specification](https://docs.realworld.show/specifications/backend/introduction/). Because every implementation follows the same OpenAPI contract, you can pair this backend with any RealWorld frontend.

## Prerequisites and dependencies

- <Language / runtime and minimum version>
- <Package manager / build tool>
- <Database or external service, e.g. PostgreSQL / SQLite>
- <Platform-specific notes, if applicable>

## Ports and configuration

- **Default port:** `<port, e.g. 3000>` — change it via `<env var or config option, e.g. PORT>`.
- **API base path:** `/api` (full base URL: `http://localhost:<port>/api`).
- **Environment variables:**
  - `<PORT_VAR>` — HTTP listen port (default `<port>`).
  - `<DATABASE_URL_VAR>` — database connection string.
  - `<JWT_SECRET_VAR>` — signing secret for JWT authentication.

## How to run the application

1. Install dependencies and configure environment variables:

   ```bash
   <install command>
   ```

2. Run database migrations / setup:

   ```bash
   <migration / seed command>
   ```

3. Start the API server:

   ```bash
   <start command>
   ```

4. Pair with a frontend:
   - Pick any frontend from [CodebaseShow](https://codebase.show/projects/realworld?category=frontend) (for example, the [Angular example app](https://github.com/realworld-apps/angular-realworld-example-app)) and configure its API base URL to `http://localhost:<port>/api`.

## How to manually test

- **Bruno:** Open the [`specs/api/bruno/`](https://github.com/realworld-apps/realworld/tree/main/specs/api/bruno) collection in the [Bruno app](https://www.usebruno.com) and target `http://localhost:<port>/api` (see [Bruno docs](https://docs.realworld.show/specifications/backend/bruno/)).
- **Hurl / `curl`:** Send requests directly against `http://localhost:<port>/api`, for example:

  ```bash
  curl http://localhost:<port>/api/tags
  ```

## How to run automated tests

- **Unit / integration tests:**

  ```bash
  <unit test command>
  ```

- **Shared Hurl API spec suite** (from [`specs/api/`](https://github.com/realworld-apps/realworld/tree/main/specs/api); see [Hurl docs](https://docs.realworld.show/specifications/backend/hurl/)):

  ```bash
  HOST=http://localhost:<port>/api ./run-api-tests-hurl.sh
  ```

- **Generated Bruno CLI check:**

  ```bash
  HOST=http://localhost:<port>/api ./run-api-tests-bruno.sh
  ```

## Links and resources

- [<Framework> documentation](<framework-docs-url>)
- [RealWorld documentation](https://docs.realworld.show/)
- [OpenAPI specification](https://github.com/realworld-apps/realworld/blob/main/specs/api/openapi.yml)
- [Backend specification](https://docs.realworld.show/specifications/backend/introduction/)

## Code overview (optional)

> Briefly describe the project structure, request/auth flow, persistence layer, and key patterns.

## Deployment (optional)

> Document production build commands, Docker setup, or hosting notes.

## Acknowledgements (optional)

> Credit contributors or reference implementations that helped shape this repo.
````
