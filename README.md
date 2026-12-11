# voilesstay

Hotel-Rooftop Les Voiles, Toulon: hotel facts, availability, prices and rooftop evenings. voilesstay is a local forwarding client for the hosted MCP service at hotels-toulon-mer.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search`** — Cherche une réponse dans ce que l’hôtel dit de lui-même : arrivée et départ, ce qui est compris dans le prix, les chambres, le rooftop, les conditions d’annulation, les animaux, la privatisation. Required: `query`.
- **`fetch`** — Le texte complet d’un résultat de `search`, par son identifiant. Required: `id`.
- **`get_alternative_dates`** — Des séjours de même durée, proches des dates demandées, et réellement disponibles. Required: `start_date`, `end_date`.
- **`get_property_details`** — Tout ce qu’il faut savoir pour DÉCRIRE l’Hôtel-Rooftop Les Voiles à un client : situation, étoiles, horaires d’arrivée et de départ, équipements compris (et ce qui ne l’est pas), petit-déjeuner, rooftop, catégories de chambres, conditions tarifaires et taxe de séjour.
- **`get_rooftop_availability`** — Les soirs où une table est libre au Rooftop des Voiles (Toulon), sur une période donnée. Required: `start_date`, `end_date`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/voilesstay mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "voilesstay": {
      "command": "npx",
      "args": ["-y", "@reneturcios/voilesstay", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/voilesstay
docker run --rm ghcr.io/cloudcorprecords/voilesstay search '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
voilesstay search '{"query":"test query"}'
voilesstay fetch '{"id":"test id"}'
voilesstay --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `UPSTREAM_BASE_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://hotels-toulon-mer.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so voilesstay sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `voilesstay error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The kept captured surface is 5 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
