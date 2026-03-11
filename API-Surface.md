# API Surface

> This page documents both the API endpoints the application exposes and the external services it integrates with. Use it as a reference for understanding the system's interfaces.

---

## Internal API Endpoints

These are the backend services the application provides to handle incoming requests.

No API routes were detected in this scan. If your project uses a routing framework (Express, Fastify, NestJS, etc.), ensure the relevant directories are included in your `scan.include` patterns.

---

## External API Integrations

Third-party services the application connects to, grouped by category.

### AI/ML

| Service | Detected In |
|---------|-------------|
| OpenAI API | `src/cli.js` |

### Publishing

| Service | Detected In |
|---------|-------------|
| Notion API | `src/init.js` |

### Package Management

| Service | Detected In |
|---------|-------------|
| npm Registry | `src/migrate.js` |

### Version Control

| Service | Detected In |
|---------|-------------|
| GitHub API | `src/core/scan.js` |

---

*HTTP method reference — GET: retrieve data, POST: create, PUT/PATCH: update, DELETE: remove.*
