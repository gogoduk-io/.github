# GoGoDuk

**Free Vietnam Map APIs for developers** — Address Autocomplete, Place Resolve, Reverse Geocoding, Routing, 2-tier Admin Lookup, and an AI-ready MCP Server.

[Website](https://gogoduk.com) · [Live Map](https://map.gogoduk.com) · [Documentation](https://gogoduk.com/docs) · [Uptime Status](https://gogoduk.com/status) · [npm](https://www.npmjs.com/package/@gogoduk/sdk) · [Facebook](https://www.facebook.com/gogoduk/) · [Telegram](https://t.me/gogoduk)

---

## Free Forever

Built for developers, startups, and students shipping location features in Vietnam — **no credit card required**:

- **500 Live requests/day** + **200 Sandbox requests/day** (reset daily at 00:00 UTC+7)
- Up to **180 requests/minute**
- Supports **post-2025 34 merged provinces** as well as **legacy Vietnamese administrative addresses**
- Get your API key in 30 seconds at [app.gogoduk.com](https://app.gogoduk.com)

---

## Repositories

| Repository | Description |
| --- | --- |
| [`gogoduk-io/sdk-ts`](https://github.com/gogoduk-io/sdk-ts) | Official TypeScript/JavaScript SDK ([`@gogoduk/sdk`](https://www.npmjs.com/package/@gogoduk/sdk)) — ESM, CJS, and `.d.ts` declarations for Node, Bun, Deno, browsers, and edge runtimes. |
| [`gogoduk-io/vietnam-address-picker`](https://github.com/gogoduk-io/vietnam-address-picker) | Open-source Next.js + MapLibre GL JS starter featuring Vietnam address autocomplete, draggable pin picker, reverse geocoding, and a secure server-side API proxy. |
| [`gogoduk-io/mcp-quickstart`](https://github.com/gogoduk-io/mcp-quickstart) | Copy-paste configs & live smoke tests for the hosted GoGoDuk Remote MCP Server (Cursor, Claude Code, Windsurf, VS Code Copilot). |

---

## Core APIs & AI Integration

| Endpoint | Purpose |
| --- | --- |
| `GET /v1/suggest` | Fast Vietnamese & SEA address autocomplete (supports old & new admin units) |
| `GET /v1/place/resolve` | Resolve a `placeId` to coordinates and structured address details |
| `GET /v1/reverse` | Proximity-based reverse geocoding from `lat`/`lon` |
| `GET /v1/reverse-geocode` | 2-tier Vietnam administrative lookup (Province/City & Ward/Commune) |
| `GET /v1/directions` | Routing distance, duration, and polyline geometry |
| **MCP Server** | Connect GoGoDuk directly to Cursor, Claude Code, and AI agents — see [MCP Docs](https://gogoduk.com/docs/mcp) |

---

## Community & Support

- Technical support & feedback: [support@gogoduk.com](mailto:support@gogoduk.com)
- Telegram: [@gogoduk](https://t.me/gogoduk)
- Facebook: [facebook.com/gogoduk](https://www.facebook.com/gogoduk/)
