<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from lib/agent/skills.ts (the MCP skill) + registry manifests. Edit the config + re-run. -->

# ScoutingAPI — Hotel & Accommodation MCP

A native **Model Context Protocol** server so an AI agent can query accommodation data across **Airbnb, Booking.com, Vrbo and Google Hotels** as first-class tools — one unified schema, no API key pasted into the agent.

- **Server URL:** `https://mcp.scoutingapi.com/mcp` (Streamable HTTP transport)
- **Auth:** OAuth 2.1 + PKCE (S256) with Dynamic Client Registration — you authorize once in a browser popup; the connector is linked to your ScoutingAPI account and its credit balance.
- **[Get a free key — no card →](https://scoutingapi.com/signup)**

## Connect

### Claude (Desktop / Code / claude.ai)

1. Open connector settings and **add a custom connector** (MCP server).
2. Use the URL `https://mcp.scoutingapi.com/mcp`.
3. Complete the **OAuth** prompt in the browser popup — this links the connector to your ScoutingAPI account. (First-time users: create an account and verify email; a sandbox account works for evaluation.)
4. The tools below become available to the agent.

### Cursor / other MCP clients

Add `https://mcp.scoutingapi.com/mcp` as a Streamable-HTTP MCP server. Clients that support OAuth Dynamic Client Registration authenticate automatically; others can present a `scout_live_` bearer key.

## The seven read-only tools

- `search_stays` — search stays across platforms by location, dates, occupancy and filters.
- `check_availability` — day-by-day availability for a known listing over a date window.
- `get_listing` — full detail for one listing (amenities, photos, host, ratings).
- `get_price` — a real price quote for one listing for specific dates and occupancy.
- `compare_prices` — compare one property across OTAs with a computed min and median.
- `get_reviews` — normalized, paginated reviews for one listing on one platform.
- `get_job` — poll status and fetch the result of an async scrape job (costs 0).

All tools are read-only and draw from the same single credit balance as your REST keys. Full guide: [https://scoutingapi.com/docs/mcp](https://scoutingapi.com/docs/mcp).

## Registry manifests

- [`server.json`](server.json) — MCP registry manifest (schema 2025-09-29).
- [`smithery.yaml`](smithery.yaml) — Smithery remote-server config.
- [`glama.json`](glama.json) — Glama maintainer manifest.

## Credits

Number-free by design — costs live on the [pricing page](https://scoutingapi.com/pricing). Failed/empty calls are free; sandbox calls cost 0.

---

## Related repositories

Part of the ScoutingAPI open resource set — one unified accommodation-data API across Airbnb, Booking.com, Vrbo and Google Hotels, with a REST API, a native MCP server, and importable workflows.

- [airbnb-api](https://github.com/scoutingapi/airbnb-api)
- [booking-com-api](https://github.com/scoutingapi/booking-com-api)
- [vrbo-api](https://github.com/scoutingapi/vrbo-api)
- [google-hotels-api](https://github.com/scoutingapi/google-hotels-api)
- [hotel-api](https://github.com/scoutingapi/hotel-api)
- [travel-api](https://github.com/scoutingapi/travel-api)
- [travel-skills](https://github.com/scoutingapi/travel-skills)
- [travel-workflows](https://github.com/scoutingapi/travel-workflows)
- [airbnb-skills](https://github.com/scoutingapi/airbnb-skills)
- [booking-com-skills](https://github.com/scoutingapi/booking-com-skills)
- [vrbo-skills](https://github.com/scoutingapi/vrbo-skills)
- [google-hotels-skills](https://github.com/scoutingapi/google-hotels-skills)

- Website: <https://scoutingapi.com> · Docs: <https://scoutingapi.com/docs> · Status: <https://status.scoutingapi.com>

---

**Get your free key — no card → <https://scoutingapi.com/signup>** · [Docs](https://scoutingapi.com/docs) · [Pricing](https://scoutingapi.com/pricing) · [Status](https://status.scoutingapi.com)

Built with [ScoutingAPI](https://scoutingapi.com) — trusted, ToS-clean, real-time accommodation data across Airbnb, Booking.com, Vrbo and Google Hotels, normalized to one schema. REST + a native MCP server.
> ScoutingAPI is an independent service, not affiliated with any booking platform.
