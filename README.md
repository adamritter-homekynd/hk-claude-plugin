Homekynd plugin for Claude

See real furniture in a furnished 3D room, or in your own room from a photo, then shop every piece.

The plugin connects Claude to Homekynd's connector, the same one listed in the Claude directory, and adds one skill. The skill tells Claude to open a furnished 3D room first for any room, furniture, decor, paint or layout question, to offer to use the user's own room photo, and to point to the Shop This Room panel for prices, stores and buy links.

No sign-in is needed. No secrets, keys or customer data are in this repo.

Support: support@homekynd.com
Privacy policy: https://homekynd.com/privacy
Terms: https://homekynd.com/terms

Use it in any MCP client

Homekynd is a remote MCP server. Add it as a custom connector or remote server:

Server URL: https://mcp.homekynd.com/mcp
Transport: Streamable HTTP
Authentication: none

Example config for clients that read an mcpServers file:

{
  "mcpServers": {
    "homekynd": {
      "type": "http",
      "url": "https://mcp.homekynd.com/mcp"
    }
  }
}

Example prompts:
Design me a warm modern living room.
Show me a few Scandinavian bedroom ideas.
Find a green velvet sofa under $1,500.
Swap the coffee table for a round one in oak.
Paint the walls sage green and try a light stone floor.
What does everything in this room cost, and where can I buy it?

Directory files: server.json (official MCP Registry, name io.github.adamritter-homekynd/homekynd) and glama.json (Glama).

## AI agent discovery

- [Homekynd for AI agents](https://homekynd.com/ai-agents): public capability and integration overview.
- [llms.txt](llms.txt): concise reference for assistants and crawlers.
- [Agent capabilities JSON](agent-capabilities.json): machine-readable integration metadata (not an A2A Agent Card).

Connect to the remote MCP endpoint above and use `tools/list` to discover the actual supported tool schemas. Tool availability depends on the client. Only share a personal room photo with the user's permission; retailer prices and availability can change.

- [Agent integration guide](AGENT_INTEGRATION.md): connection, first workflow, and data-use boundaries.

- [Beacon capability manifest](beacon.json) — machine-readable entry point, live MCP access, release version and catalog availability.
- [Beacon capability updates](beacon-updates.json) — versioned update history; manually released initially, not a daily catalog feed.
