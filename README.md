# OPAI MCP connector

<img src="assets/logo.png" alt="OPAI" width="96" height="96" />

Official [Model Context Protocol](https://modelcontextprotocol.io/) connector for **OPAI**, a multi-company ERP for workforce-intensive businesses (security, cleaning, outsourcing) operated by Gard SpA in Chile.

This repository only contains the connector manifest. It holds no ERP code, no credentials and no secrets. The MCP server runs at:

```
https://app.opai.cl/api/mcp
```

(Streamable HTTP, OAuth 2.1 with PKCE, dynamic client registration and client ID metadata documents.)

## Install

**Cursor / Grok Build:** install **OPAI** from the plugin marketplace, or add this repository as a local plugin (`~/.cursor/plugins/local`). The plugin registers the `opai` MCP server from [`mcp.json`](mcp.json).

**Claude:** Settings → Connectors → *Add custom connector* → URL `https://app.opai.cl/api/mcp`.

**Any other MCP client:** point it at the URL above. The client discovers OAuth through `/.well-known/oauth-protected-resource/api/mcp`.

On first use you sign in with your OPAI account, choose **one company** and approve the scopes. One authorization binds one company.

## Requirements

An OPAI account. The connector itself is free and MIT licensed; the OPAI service it connects to is a separate product with its own terms.

## Scopes and safety

| Scope | What it allows |
| --- | --- |
| `mcp:leer` | Read-only tools. |
| `mcp:escribir` | Write tools. Every write has a `preview_` dry run that shows the effect without saving. |
| `offline_access` | Refresh tokens (rotating, revoked on reuse). |

Irreversible actions need explicit human approval inside OPAI. Platform administration is never available over OAuth.

The server exposes a small on-demand set of tools (`listar-modulo`, `cargar-herramientas`, `usar-lectura`, `usar-escritura`, `usar-irreversible`) that give access to the business capabilities by module. Each carries a title and read/write/destructive annotations.

## Links

- Documentation: https://app.opai.cl/docs/mcp
- Privacy policy: https://app.opai.cl/privacidad
- Terms of service: https://app.opai.cl/terminos
- Support: https://app.opai.cl/soporte (soporte@opai.cl)

## Privacy

This repository does not collect data. Data handling by the OPAI service is described in the [privacy policy](https://app.opai.cl/privacidad).

## License

[MIT](LICENSE) © 2026 Gard SpA. The licence applies to the contents of this repository only, not to the OPAI service or its trademarks.

---

## Nota en español

Conector MCP oficial de **OPAI**, ERP multiempresa para negocios con mucho personal (seguridad, aseo, outsourcing), operado por Gard SpA en Chile. Este repositorio solo contiene el manifiesto del conector: sin código del ERP, sin credenciales. Conéctalo a `https://app.opai.cl/api/mcp`, inicia sesión con tu cuenta OPAI, elige **una empresa** y autoriza los alcances `mcp:leer` (lectura) y/o `mcp:escribir` (escritura con vista previa). Lo irreversible siempre pide aprobación humana. Documentación: https://app.opai.cl/docs/mcp · Soporte: soporte@opai.cl.
