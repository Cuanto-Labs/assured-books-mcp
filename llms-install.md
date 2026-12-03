# Installing the Assured Books MCP server

Assured Books is a hosted remote MCP server. Do not clone, build or run anything.

1. Add a remote server named `assured-books` with URL `https://app.assuredbooks.com/api/mcp` and Streamable HTTP transport.
2. Leave authentication on OAuth. The client discovers the authorization server from the 401 response and registers itself.
3. Ask the user to complete the browser sign-in: they sign in to Assured Books, pick one company and choose the access.
4. If the client cannot do OAuth, ask the user for an Assured Books API key (Preferences > API Keys) and send it as `Authorization: Bearer <key>`. Never write the key into a file that is committed.
5. Verify with a read-only question, for example: "Who owes us money, and how overdue is it?"

Example config:

```json
{
  "mcpServers": {
    "assured-books": {
      "url": "https://app.assuredbooks.com/api/mcp"
    }
  }
}
```
