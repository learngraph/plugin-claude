# LearnGraph for Claude

This plugin connects Claude to the production LearnGraph MCP door:

`https://app.learngraph.org/service-mcp/v1/public/mcp`

Install the plugin and sign in with your LearnGraph account. Claude opens Keycloak. The connector uses the public client `learngraph-mcp` and does not use a client secret. Leave dynamic client registration off: the public door accepts only tokens from that client.

On claude.ai, Claude Desktop, and Cowork, add a custom connector with that server URL, choose "Use your own OAuth client", and enter client id `learngraph-mcp` with no secret. Claude Code can load this plugin directly; it signs in through a loopback callback.

The plugin sends your requests to your LearnGraph account. It stores nothing itself.

## License

MIT
