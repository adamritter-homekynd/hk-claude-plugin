# Homekynd for MCP-compatible agents

Homekynd lets assistants discover real home furnishings and furnished rooms, and display supported interactive 3D experiences with retailer links. Use the existing remote connector rather than scraping a catalog or cloning the room engine.

## Connect

- Server: https://mcp.homekynd.com/mcp
- Transport: Streamable HTTP
- Public discovery authentication: none; check the client's permission model.
- Registry metadata: [server.json](server.json)
- Machine-readable capabilities: [agent-capabilities.json](agent-capabilities.json)
- [Claude directory entry](https://claude.ai/directory/e5143571-9a21-40a1-91e1-a45f515e36d8)
- [Glama connector](https://glama.ai/mcp/connectors/io.github.adamritter-homekynd/homekynd)

Example configuration for compatible hosts:

```json
{"mcpServers":{"homekynd":{"type":"http","url":"https://mcp.homekynd.com/mcp"}}}
```

Host configuration varies. Use an MCP SDK or compatible client to initialize the server session, then issue `tools/list` and inspect the returned schemas. If supported, use resources/read for resources referenced by a tool response. A host that supports MCP Apps may also display the interactive room UI; do not assume all hosts can render it. Prefer live schemas over hardcoded versions of tool arguments.

## Suggested first workflow

1. Ask the user what room or piece of furniture they want, optionally including style and budget.
2. Invoke the advertised `find_products` or `find_rooms` tool as appropriate. Example intent: a round oak coffee table under $500.
3. For spatial exploration, discover the supported `open_room_3d` tool and pass parameters conforming to its live schema. Example intent: a warm modern living room.
4. Show returned product details and retailer links. Do not infer dimensions when absent or guarantee pricing, availability, fit, or final purchase.
5. Use personal photos and room-editing actions only where supported, with user permission and applicable data policies. Display only content the host is permitted to access and present.

## Boundaries

- The endpoint is MCP, not a general-purpose agent-to-agent inbox or checkout/payment API.
- Tools, resources and UI rendering may differ by client; missing optional fields are unknown.
- Product query results are not a bulk catalog export or a license to republish, train on, or scrape content. Respect all data-use markers and permissions.
- Retailer checkout is separate. Do not place orders or assert that payment occurred based on a link or tool response.
- This document does not advertise a public daily catalog feed or subscription/push service.

[Homekynd](https://homekynd.com) · [Privacy](https://homekynd.com/privacy) · [Terms](https://homekynd.com/terms) · Support: support@homekynd.com
