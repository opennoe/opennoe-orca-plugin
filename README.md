# OpenNöe for Orca

Connects Orca agents to the hosted [OpenNöe](https://opennoe.com) MCP server (`https://mcp.opennoe.com/mcp`), a project memory your agents can read and write across sessions and tools.

## What this plugin adds

- **MCP server `OpenNoe`**: listed under **Settings → MCP servers → From plugins**. It is on as soon as the plugin is installed. Choose **Sign in** there and use your OpenNöe account. Orca handles the sign-in (OAuth with a loopback callback).
- No API keys, no code, no background process. The plugin only declares the server address.

## Install

- **Orca plugin directory**: search for "OpenNöe".
- **Git URL**: Settings → Plugins → Install from Git → `https://github.com/opennoe/opennoe-orca-plugin.git`

## Links

- Connection guide: https://opennoe.com/connect
- OpenNöe: https://opennoe.com
- Support: support@opennoe.com

## License

MIT. See [LICENSE](LICENSE).
