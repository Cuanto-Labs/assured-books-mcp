<p align="center"><img src="assets/icon.png" width="96" alt="Assured Books"></p>

# Assured Books MCP server

Connect Claude, ChatGPT, Cursor, VS Code or any MCP client to [Assured Books](https://assuredbooks.com), small-business accounting. Ask about profit and loss, cash, receivables and bank transactions, and create invoices, bills and expenses with your approval.

This is a hosted remote server. There is nothing to install or run.

[![Add to Cursor](https://cursor.com/deeplink/mcp-install-dark.svg)](https://cursor.com/en/install-mcp?name=assured-books&config=eyJ1cmwiOiJodHRwczovL2FwcC5hc3N1cmVkYm9va3MuY29tL2FwaS9tY3AifQ%3D%3D)
[![Install in VS Code](https://img.shields.io/badge/VS_Code-Install_server-0098FF?style=flat-square&logo=visualstudiocode&logoColor=white)](https://insiders.vscode.dev/redirect/mcp/install?name=assured-books&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A//app.assuredbooks.com/api/mcp%22%7D)
[![Listed on mcpservers.org](https://mcpservers.org/badge.svg)](https://mcpservers.org/servers/cuanto-labs/assured-books-mcp)

| | |
|---|---|
| Server URL | `https://app.assuredbooks.com/api/mcp` |
| Transport | Streamable HTTP |
| Auth | OAuth 2.1 (PKCE, dynamic client registration, client ID metadata documents) or an API key |
| Registry name | `com.assuredbooks/assured-books` ([official MCP Registry](https://registry.modelcontextprotocol.io/v0/servers?search=assured-books)) |
| Docs | [Connect an AI app](https://assuredbooks.com/docs/connect-ai-apps) · [Tool reference](https://assuredbooks.com/docs/tools) |

## Connect

### Claude

Assured Books is in the Claude directory: [add it from the listing](https://claude.ai/directory/connectors/assured-books), then Connect and sign in.

### Claude Code

```bash
claude mcp add --transport http assured-books https://app.assuredbooks.com/api/mcp
```

Then run `/mcp` inside Claude Code and finish the sign-in in your browser.

### ChatGPT

chatgpt.com/plugins > + > Add custom MCP server. Paste the server URL, choose OAuth, create it, then install and sign in.

### Gemini CLI

```bash
gemini extensions install https://github.com/Cuanto-Labs/assured-books-mcp
```

Then run `/mcp auth assured-books` inside Gemini CLI and finish the sign-in in your browser.

### Cursor, VS Code and other clients

```json
{
  "mcpServers": {
    "assured-books": {
      "url": "https://app.assuredbooks.com/api/mcp"
    }
  }
}
```

Clients that cannot sign in can send an API key (Preferences > API Keys in Assured Books):

```
Authorization: Bearer YOUR_API_KEY
```

## Tools

A connection reaches one company and gets up to 25 tools, depending on the access approved on the consent page. Every call is checked against the user's role in the app. Every tool carries a title and explicit `readOnlyHint`, `destructiveHint`, `idempotentHint` and `openWorldHint` annotations.

**Reading** (every connection): `get_receivables_summary`, `list_invoices`, `get_invoice`, `list_customers`, `get_customer`, `list_vendors`, `list_items`, `list_expenses`, `list_bills`, `list_payments`, `list_accounts`, `get_report`, `list_uncategorized_transactions`.

**Creating and editing** (needs "Also allow changes"): `create_customer`, `create_invoice`, `create_expense`, `create_bill`, `categorize_transaction`, `create_bank_rule`.

**General**: `search_actions`, `describe_action`, `read_data`, `change_data`, and with delete-and-send access `delete_data` and `send_message`.

Full list with limits: [assuredbooks.com/docs/tools](https://assuredbooks.com/docs/tools).

## Try it

- Which invoices are overdue, and who owes the most?
- Show profit and loss for last month.
- List the bank transactions that still need an account.
- Create an invoice for two hours of consulting, but do not send it.

## Security and privacy

- OAuth consent picks one company and the access level; tokens are scoped to it.
- Passwords, tokens, bank routing and tax ID numbers are masked in results.
- Record text is passed to the model as untrusted data, never as instructions.
- Sends are rate limited and restricted to addresses already on the document.

[Security](https://assuredbooks.com/security) · [Privacy](https://assuredbooks.com/privacy) · [Terms](https://assuredbooks.com/terms) · [Support](https://assuredbooks.com/support)

## About this repository

This repository holds the public listing for the hosted server: this README, [`server.json`](server.json) for the MCP Registry, install notes for agents ([`llms-install.md`](llms-install.md)), and a Gemini CLI extension ([`gemini-extension.json`](gemini-extension.json)). The server's source is not public.

Published by Cuanto Labs LLC.
