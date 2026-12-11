# Homekynd plugin for Claude Code

See real furniture in a furnished 3D room, or in your own room from a photo, then shop every piece.

This plugin bundles two things:

- **The Homekynd connector** (`.mcp.json`): the same remote MCP server as Homekynd's Claude directory connector, `https://mcp.homekynd.com/mcp`. No sign-in. Tools: `open_room_3d`, `edit_room_3d`, `try_with_my_room`, `clear_room_3d`, `find_rooms`, `get_room`, `find_products`.
- **One skill** (`skills/homekynd/SKILL.md`): tells Claude to open a furnished 3D room first for any room, furniture, decor, paint or layout question, to offer the user's own room photo, to point to the card's Shop This Room panel, and which tool to use when.

The 3D room is an interactive card. It shows in Claude apps that display connector cards; in a plain terminal Claude gives the links instead.

## Install locally (not published anywhere)

```bash
claude plugin marketplace add /path/to/hk-claude-plugin
claude plugin install homekynd@homekynd
```

Or for one session: `claude --plugin-dir /path/to/hk-claude-plugin`.

## Check it

```bash
claude plugin validate .
```

## Layout

```
.claude-plugin/plugin.json        plugin manifest
.claude-plugin/marketplace.json   local marketplace, so it can be installed from this folder
.claude-plugin/icon.png           Homekynd icon (512 x 512)
.mcp.json                         the Homekynd connector (type http)
skills/homekynd/SKILL.md          when and how to use Homekynd
```

No secrets, keys or customer data are in this repo. Server code lives elsewhere and is not changed by this plugin.

Support: support@homekynd.com. Privacy: https://homekynd.com/privacy. Terms: https://homekynd.com/terms.
