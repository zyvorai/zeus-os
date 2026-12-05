# Zeus OS REST API reference (OpenAPI)

The API is described by an OpenAPI 3.0.3 document, served live at `GET /api/v1/openapi.json` (Swagger UI at
`/api/v1/docs`) by your own installation. Download the document from the server you run, so that it matches its
version. The spec file and SDKs are not published in this repository.

## How trustworthy is a schema?

Nothing in the spec is hand-typed from memory. The bulk of it is **derived from the server's own code**:

* the route table (`.route("/path", get(h).post(h2))` registrations under `web/src/`),
* each handler's signature: `Path<..>`, `Query<T>`, `Json<T>` request bodies, `Result<Json<T>, _>` / `Json<T>` responses,
* the serde definition of every referenced struct/enum (`rename`, `rename_all`, `default`, `skip_serializing_if`,
  `flatten`, untagged enums, generics such as `PaginatedResponse<T>`).

Every operation says how deep that goes in `x-zeus-schema`:

| `x-zeus-schema` | Meaning |
|---|---|
| `typed` | a request and/or response schema was derived from Rust types |
| `untyped` | the handler was analysed but its body is `serde_json::Value` (free-form JSON) or unknown |
| `none` | the handler could not be resolved (e.g. a closure): method and path only |
| `curated` | hand-written operation (only for routes with no derived operation) |

Other extensions: `x-zeus-role` (minimum role the handler itself enforces: `authenticated`, `editor`, `admin`) and
`x-zeus-source` (handler that produced the operation). Independently of `x-zeus-role`, **viewers are denied every
POST/PUT/PATCH/DELETE**, and namespaced resources are filtered by tenant.

Known limits, so you do not over-trust the spec:

* A success response that a handler builds with `json!({...})` is `untyped`; the field list is not inferred.
* `(StatusCode, Json<T>)` returns are documented as `2XX` (the exact code is not knowable from the type).
* Types that live outside this repository (Kubernetes objects, ...) are free-form JSON with a description saying so.
* An `Option<T>` field is `nullable` and *not* `required` (Rust may emit `null`, or omit it via `skip_serializing_if`).
* Enums with data-carrying variants are free-form; untagged enums of newtype variants become `oneOf`.
* Routes registered per auth mode (`/auth/login`) document the union; see the operation description.
* WebSocket routes (`/ws/...`) are not REST and are not in the spec. `/health` and `/ready` live at the server root
  and carry a path-level `servers` override.

## Authentication in the spec

Three security schemes, all carrying the same token: `bearerAuth` (`Authorization: Bearer <token>`, preferred),
`cookieAuth` (`zeus_os_token` cookie) and `queryToken` (`?zeus_os_token=`, for iframe embeds; URLs get logged).
A token is a session token from login/OIDC/SAML, a per-user API token (`v9s_...`) or the deployment
`ZEUS_OS_API_KEY`. Public endpoints (`/auth/config`, the login endpoints, `/health`, `/ready`) declare `security: []`.
Every other operation lists a `401` response; errors are `{"error": "<message>"}` (`components/schemas/Error`).
