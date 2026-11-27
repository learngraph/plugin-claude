# LearnGraph for Claude

This plugin connects Claude to LearnGraph. The default door is production:

`https://app.learngraph.org/service-mcp/v1/public/mcp`

Install the plugin and sign in with your LearnGraph account. Claude opens Keycloak. The connector uses the public client `learngraph-mcp` and does not use a client secret. Leave dynamic client registration off: the public door accepts only tokens from that client.

A developer can point Claude Code at staging to test a change before it is released. Run `/plugin configure learngraph` and pick the staging door. Everyone else stays on production, which is the default when the setting is left alone.

On claude.ai, Claude Desktop, and Cowork, add a custom connector with the production URL, choose "Use your own OAuth client", and enter client id `learngraph-mcp` with no secret. To test staging there, paste `https://stg.learngraph.org/service-mcp/v1/public/mcp` instead. Claude Code loads this plugin and signs in through a loopback callback.

The plugin sends your requests to your LearnGraph account. It stores nothing itself.

## License

MIT
