# Vercel MCP connection

Connects DeepSeek Harness to the official Vercel MCP server at
`https://mcp.vercel.com` using the stdio `mcp-remote` bridge, which handles
the Vercel OAuth sign-in in the browser on first use.

Once authorized, the agent can call Vercel tools such as
`mcp__vercel__list_teams` and `mcp__vercel__search_vercel_documentation`
in a new session. Keep human confirmation enabled for every MCP mutation:
connecting MCP gives the agent the access of the authorizing Vercel user.

The endpoint is global and shared across projects; it is not scoped to a
single linked Vercel project.
