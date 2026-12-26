<!-- generated: DO NOT EDIT BY HAND — produced by apps/web/scripts/export-github-repos.ts from lib/agent/skills.ts (the MCP skill) + registry manifests. Edit the config + re-run. -->

# StayingAPI — Hotel & Accommodation MCP

StayingAPI is a hotel and vacation rental data API for apps and AI agents.

A native **Model Context Protocol** server so an AI agent can query accommodation data across **Airbnb, Booking.com, Vrbo, Google Hotels and Expedia** as first-class tools: one unified schema, no API key pasted into the agent. search_stays only includes Expedia when platforms names it.

- **Server URL:** `https://mcp.stayingapi.com/mcp` (Streamable HTTP transport)
- **Auth:** OAuth 2.1 + PKCE (S256) with Dynamic Client Registration — you authorize once in a browser popup; the connector is linked to your StayingAPI account and its credit balance.
- **[Get a free key — no card →](https://stayingapi.com/signup)**

## Connect

### Claude (claude.ai or Claude Desktop)

1. Open connector settings and **add a custom connector** (MCP server).
2. Use the URL `https://mcp.stayingapi.com/mcp`.
3. Complete the **OAuth** prompt in the browser popup — this links the connector to your StayingAPI account. (First-time users: create an account and verify your email; the free signup credits cover evaluation.)
4. The tools below become available to the agent.

### Claude Code

`claude mcp add --transport http stayingapi https://mcp.stayingapi.com/mcp`, then `/mcp` to sign in.

### Cursor / other MCP clients

Cursor: `~/.cursor/mcp.json` with `{"mcpServers":{"stayingapi":{"url":"https://mcp.stayingapi.com/mcp"}}}`.

Other clients: add `https://mcp.stayingapi.com/mcp` as a Streamable-HTTP MCP server. Authentication is **OAuth 2.1 + PKCE** with Dynamic Client Registration: the client opens a browser sign-in once. The MCP server does not accept API keys; `stay_live_` / `stay_test_` keys are for the REST API.

## The seven read-only tools

- `search_stays` — search stays across platforms by location, dates, occupancy and filters.
- `check_availability` — day-by-day availability for a known listing over a date window.
- `get_listing` — full detail for one listing (amenities, photos, host, ratings).
- `get_price` — a real price quote for one listing for specific dates and occupancy.
- `compare_prices` — compare one property across OTAs with a computed min and median.
- `get_reviews` — normalized reviews for one listing on one platform (one page).
- `get_job` — poll status and fetch the result of an async scrape job (costs 0).

All tools are read-only and draw from the same single credit balance as your REST keys. Full guide: [https://stayingapi.com/docs/mcp](https://stayingapi.com/docs/mcp).

## Registry manifests

- [`server.json`](server.json) — MCP registry manifest (schema 2025-09-29).
- [`smithery.yaml`](smithery.yaml) — Smithery remote-server config.
- [`glama.json`](glama.json) — Glama maintainer manifest.

## Credits

Number-free by design — costs live on the [pricing page](https://stayingapi.com/pricing). Failed/empty calls are free; sandbox calls cost 0.

---

## Related repositories

Part of the StayingAPI open resource set: one accommodation-data API across Airbnb, Booking.com, Vrbo, Google Hotels and Expedia (a search only includes Expedia when platforms names it), with a REST API, a native MCP server and importable workflows.

- [airbnb-api](https://github.com/stayingapi/airbnb-api)
- [booking-com-api](https://github.com/stayingapi/booking-com-api)
- [vrbo-api](https://github.com/stayingapi/vrbo-api)
- [google-hotels-api](https://github.com/stayingapi/google-hotels-api)
- [hotel-api](https://github.com/stayingapi/hotel-api)
- [travel-api](https://github.com/stayingapi/travel-api)
- [travel-skills](https://github.com/stayingapi/travel-skills)
- [travel-workflows](https://github.com/stayingapi/travel-workflows)
- [airbnb-skills](https://github.com/stayingapi/airbnb-skills)
- [booking-com-skills](https://github.com/stayingapi/booking-com-skills)
- [vrbo-skills](https://github.com/stayingapi/vrbo-skills)
- [google-hotels-skills](https://github.com/stayingapi/google-hotels-skills)

- Website: <https://stayingapi.com> · Docs: <https://stayingapi.com/docs> · Status: <https://status.stayingapi.com>

---

**Get your free key — no card → <https://stayingapi.com/signup>** · [Docs](https://stayingapi.com/docs) · [Pricing](https://stayingapi.com/pricing) · [Status](https://status.stayingapi.com)

Built with [StayingAPI](https://stayingapi.com): live accommodation data across Airbnb, Booking.com, Vrbo, Google Hotels and Expedia, normalized to one schema. REST + a native MCP server.
> StayingAPI is an independent service, not affiliated with any booking platform.
