# PrivateByte

> **Release candidate.** Public rollout is pending. Do not connect an account until the server lists exactly the 13 tools below and requests read-only access.

Compare VPS plans, check a server’s resource usage or find the latest completed backup from your AI client. The plugin connects to PrivateByte over HTTPS. Version 2 targets 13 read-only tools.

## Connect

Install the plugin from this repository in a supported client or add a remote MCP server with the following settings.

| Setting | Value |
| --- | --- |
| Name | PrivateByte |
| URL | `https://mcp.privatebyte.com/store` |
| Transport | Streamable HTTP |
| Sign-in | OAuth with PKCE for account information |

The server allows public catalog searches without a PrivateByte account. Some clients request OAuth during connection. For account questions, follow the client's sign-in link. Review the permissions before accepting. Only account, server and billing reads are needed. Cancel if asked for write permissions. Do not paste account credentials into a conversation. You can revoke a connection in [Account → API keys](https://my.privatebyte.com/account/api-keys).

## Try it

- Compare PrivateByte VPS plans in the UK and Netherlands. Show stock and monthly prices.
- Which of my servers have a completed backup? Show the newest one for each server.
- Summarize CPU and memory use for my server over the last 24 hours.
- List my unpaid invoices and group the totals by currency.

## Available tools

| Purpose | Tools |
| --- | --- |
| Public catalog | `list_products`, `get_product`, `list_data_apis` |
| Account and server inventory | `whoami`, `list_servers`, `get_server`, `list_ssh_keys` |
| Operations and recovery status | `get_operation`, `server_usage`, `list_backups`, `list_snapshots` |
| Billing | `get_balance`, `list_invoices` |

The plugin cannot buy services, pay invoices, change server state, restore backups, reset passwords or run paid data queries. It is free to use. Account results depend on the services you already have.

## Privacy Policy

PrivateByte processes requests sent to the hosted server. Account results can include server names, IP addresses, usage and billing information. Only connect a trusted client and review its own data handling terms. See [PrivateByte’s privacy policy](https://privatebyte.com/legal/privacy-policy) and [terms of service](https://privatebyte.com/legal/terms-of-service).

[Support](https://privatebyte.com/contact) · [API documentation](https://privatebyte.com/docs/api#mcp) · [MIT license](LICENSE)
