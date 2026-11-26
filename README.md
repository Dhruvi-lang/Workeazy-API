# Workeazy API Docs (Swagger UI, free & open source)

**Live docs:** https://dhruvi-lang.github.io/Workeazy-API/

This repository has everything needed for interactive API docs. There is no SwaggerHub account or cost.
The live docs update automatically a minute or two after a change to `openapi.yaml` is pushed to `main`.

## For developers: adding APIs on GitHub
- Small change: open `openapi.yaml` on GitHub → pencil icon → edit → **Commit changes**.
- Larger change: clone the repo, edit locally, check it (see step 7 below), then push or open a pull request.

| File | What it is |
|---|---|
| `openapi.yaml` | The API definition (OpenAPI 3.0). **Developers add APIs here.** |
| `index.html` | Swagger UI page that displays `openapi.yaml` |

## View the docs locally
From this folder, run any static server, then open http://localhost:8080:

```bash
npx serve -l 8080 .
# or
python3 -m http.server 8080
```
(Opening `index.html` by double-clicking won't work. Browsers block loading the YAML from `file://`.)

## How to add a new API
1. Open `openapi.yaml` and find the `/items` block marked **TEMPLATE**.
2. Copy it, rename the path (e.g. `/products`) and the tag, and change the summary and `operationId`.
3. Add the request/response models under `components/schemas` (copy `Item` / `ItemInput`).
4. Reuse the shared pieces: `Page`, `Limit`, `Id` parameters and the
   `BadRequest`, `Unauthorized`, `NotFound` responses.
5. Update `servers` with the real local/staging/production URLs.
6. When real endpoints exist, delete the `/items` template and the `Example` tag.
7. Check for errors before committing: paste the file into https://editor.swagger.io,
   or run `npx @redocly/cli lint openapi.yaml`.

## Conventions
- JSON in and out. Errors always use the `Error` schema.
- Every endpoint needs `Authorization: Bearer <token>` unless it sets `security: []` (like `/health`).
- List endpoints use `page` and `limit` and return `{ data, pagination }`.

## Serving it from the backend (optional)
Developers can host these docs inside the app instead:
- **Node/Express:** `swagger-ui-express` + `yamljs` → `app.use('/api-docs', swaggerUi.serve, swaggerUi.setup(YAML.load('./openapi.yaml')))`
- **FastAPI:** built-in at `/docs`. **Spring Boot:** `springdoc-openapi`. **.NET:** Swashbuckle.

In production, put the docs behind a login or turn them off.
