# <span style="color:hsl(256,80%,58%)">OAuth 2.1 Setup for `llm-mcp-gateway` via Keycloak</span>

This gateway is both an **OAuth2 resource server** (it validates tokens from callers like
`llm-mcp-client`) and an **OAuth2 client** (it authenticates itself to `mcp-server-deployment-service`,
the one backend that's already migrated to OAuth2.1 — see `../llm-mcp/KEYCLOAK_OAUTH2.md`).

```
llm-mcp-client  --(client_credentials, scope=gateway-invoke)-->  Keycloak
llm-mcp-client  --(Bearer <JWT>)-->  llm-mcp-gateway                         [resource server]
llm-mcp-gateway --(client_credentials, scope=deployment-invoke)-->  Keycloak [client]
llm-mcp-gateway --(Bearer <JWT>)-->  mcp-server-deployment-service           [resource server]
```

**Important:** this gateway must point at the *same* Keycloak instance and realm
(`org-mcp`) that the rest of the `llm-mcp` fleet uses — tokens are only valid against the
issuer that signed them. Do not stand up a second Keycloak for this repo; reuse the one
started by `../llm-mcp` (`docker compose up -d keycloak`).

<a id="1-add-a-gateway-invoke-client-scope-to-the-shared-org-mcp-realm"></a>
## <span style="color:hsl(34,80%,58%)">1. <a name="h-01-add-a-gateway-invoke-client-scope-to-the-shared-org-mcp-realm"><img src="images/icons/heading/KEYCLOAK_SETUP/01-add-a-gateway-invoke-client-scope-to-the-shared-org-mcp-realm.svg" height="36" align="middle" alt="Add a gateway-invoke client scope to the shared org-mcp realm"></a></span>

In the Keycloak admin console (http://localhost:8180, `admin`/`admin`):

1. **Client scopes** → **Create client scope**. Name: `gateway-invoke`. Type: **Default**.
   Protocol: `openid-connect`. Include In Token Scope: **On**. → **Save**.
2. Open the new scope → **Mappers** → **Add mapper** → **By configuration** → **Audience**.
   Name: `gateway-audience`. Included Custom Audience: `mcp-gateway`. Add to access token:
   **On**. → **Save**.

<a id="2-give-callers-the-gateway-invoke-scope"></a>
## <span style="color:hsl(171,80%,58%)">2. <a name="h-02-give-callers-the-gateway-invoke-scope"><img src="images/icons/heading/KEYCLOAK_SETUP/02-give-callers-the-gateway-invoke-scope.svg" height="36" align="middle" alt="Give callers the gateway-invoke scope"></a></span>

Any client that needs to call this gateway (e.g. `llm-mcp-client`) must have `gateway-invoke`
added as a **Default** (or at least optional, requested explicitly) client scope:

**Clients** → `llm-mcp-client` → **Client scopes** tab → **Add client scope** → select
`gateway-invoke` → **Add** as **Default**.

Verify:

```bash
curl -s http://localhost:8180/realms/org-mcp/protocol/openid-connect/token \
  -d grant_type=client_credentials \
  -d client_id=llm-mcp-client \
  -d client_secret=llm-mcp-client-secret | jq -r .access_token | cut -d. -f2 | base64 -d | jq .
```

Confirm `scope` contains `gateway-invoke` and `aud` contains `mcp-gateway`.

<a id="3-create-a-service-account-client-for-the-gateway-itself"></a>
## <span style="color:hsl(309,80%,58%)">3. <a name="h-03-create-a-service-account-client-for-the-gateway-itself"><img src="images/icons/heading/KEYCLOAK_SETUP/03-create-a-service-account-client-for-the-gateway-itself.svg" height="36" align="middle" alt="Create a service-account client for the gateway itself"></a></span>

The gateway needs its own client identity to call `deployment-service` on its own behalf:

1. **Clients** → **Create client**. Client ID: `llm-mcp-gateway`. Client authentication: **On**.
   Enable only **Service accounts roles**. → **Save**.
2. **Credentials** tab → copy the client secret (or set it to `llm-mcp-gateway-secret` for local
   dev, matching the default in `application.yaml`).
3. **Client scopes** tab → add `deployment-invoke` (created in `../llm-mcp/KEYCLOAK_OAUTH2.md`)
   as a **Default** scope, so tokens minted for `llm-mcp-gateway` carry `aud: deployment-service`.

<a id="4-wire-the-urls"></a>
## <span style="color:hsl(86,80%,58%)">4. <a name="h-04-wire-the-urls"><img src="images/icons/heading/KEYCLOAK_SETUP/04-wire-the-urls.svg" height="36" align="middle" alt="Wire the URLs"></a></span>

<img src="images/tables/KEYCLOAK_SETUP/wire-the-urls.webp" width="700" alt="Table: Wire the URLs (Issuer URI, Token URI)">

<details><summary>Table as text (to search, copy and use the links)</summary>

<!-- title: Wire the URLs -->
| URL        | Used by                                                  | Property                                               | Points at                                          |
|------------|----------------------------------------------------------|--------------------------------------------------------|----------------------------------------------------|
| Issuer URI | This gateway (resource server)                           | `spring.security.oauth2.resourceserver.jwt.issuer-uri` | `.../realms/org-mcp`                               |
| Token URI  | This gateway (OAuth2 client, calling deployment-service) | `gateway.oauth2.token-uri`                             | `.../realms/org-mcp/protocol/openid-connect/token` |

</details>

```yaml
# application.yaml (defaults shown; override via env vars in docker-compose.yml)
spring:
  security:
    oauth2:
      resourceserver:
        jwt:
          issuer-uri: ${MCP_OAUTH2_ISSUER_URI:http://localhost:8180/realms/org-mcp}
gateway:
  oauth2:
    token-uri: ${MCP_OAUTH2_TOKEN_URI:http://localhost:8180/realms/org-mcp/protocol/openid-connect/token}
    client-id: ${MCP_OAUTH2_CLIENT_ID:llm-mcp-gateway}
    client-secret: ${MCP_OAUTH2_CLIENT_SECRET:llm-mcp-gateway-secret}
```

<a id="5-local-dev-without-keycloak"></a>
## <span style="color:hsl(224,80%,58%)">5. <a name="h-05-local-dev-without-keycloak"><img src="images/icons/heading/KEYCLOAK_SETUP/05-local-dev-without-keycloak.svg" height="36" align="middle" alt="Local dev without Keycloak"></a></span>

Set `GATEWAY_OAUTH2_ENABLED=false` (`gateway.security.oauth2.enabled=false`) to drop the inbound
resource-server filter chain entirely — a permissive chain takes its place so the app still
starts. Outbound calls to `deployment-service` will then need `deployment` removed from
`gateway.oauth2-backends`, or `deployment-service` itself run with its own OAuth2 disabled.
This is also the test-profile default (`src/test/resources/application.yaml`).

<a id="rolling-this-out-as-more-backends-adopt-oauth2"></a>
## <span style="color:hsl(1,80%,58%)"><a name="h-00-rolling-this-out-as-more-backends-adopt-oauth2"><img src="images/icons/heading/KEYCLOAK_SETUP/00-rolling-this-out-as-more-backends-adopt-oauth2.svg" height="36" align="middle" alt="Rolling this out as more backends adopt OAuth2"></a></span>

Today only `deployment-service` is an OAuth2 resource server; every other backend
(`ticket`, `notification`, `hr`, `github`, `gmail`, `travel`) still uses the legacy shared
bearer token (`MCP_AUTH_TOKEN`), which this gateway forwards automatically to any connection
name not listed in `gateway.oauth2-backends`. To migrate another backend:

1. Keycloak: add a `<name>-invoke` scope with an `aud: <name>-service` mapper, add it as a
   Default scope on the `llm-mcp-gateway` client.
2. That backend: copy `OAuth2ResourceServerConfig` from `mcp-server-deployment-service`.
3. This gateway: add `<name>` to `gateway.oauth2-backends` in `application.yaml`.
