# GetNameDot MCP server: domain search and registration for AI agents

Remote [Model Context Protocol](https://modelcontextprotocol.io) server from [GetNameDot](https://getnamedot.com), a domain registrar storefront. It lets Claude, ChatGPT, Cursor and any MCP client:

- check if domain names are available, from the registries' own data (RDAP, with a DNS fallback);
- suggest brandable names for a business or keyword and check them at once;
- show first-year, renewal and transfer prices for 600+ extensions;
- make a cart link the person opens to pay (crypto: USDT, USDC, BTC, ETH, TON and more);
- with the owner's key: buy domains from a prepaid balance, renew them, and manage nameservers, DNS records, auto-renew and WHOIS privacy.

**Endpoint:** `https://getnamedot.com/mcp`
**Transport:** Streamable HTTP (JSON-RPC 2.0 over POST). Nothing to install.
**Auth:** none for search and prices. Optional key in `X-API-Key` or `Authorization: Bearer`.

Full documentation: https://getnamedot.com/mcp-server

## Connect

### Claude (claude.ai, Claude Desktop)

Settings → Connectors → Add custom connector. Name: `GetNameDot`, URL: `https://getnamedot.com/mcp`.

### Claude Code

```bash
claude mcp add --transport http getnamedot https://getnamedot.com/mcp
```

With a key:

```bash
claude mcp add --transport http getnamedot https://getnamedot.com/mcp \
  --header "X-API-Key: YOUR_KEY"
```

### ChatGPT

On chatgpt.com open Plugins, press + and choose Add custom MCP server. Paste `https://getnamedot.com/mcp` and choose No authentication. Custom MCP servers depend on your ChatGPT plan.

### Cursor

`~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "getnamedot": {
      "url": "https://getnamedot.com/mcp"
    }
  }
}
```

Add `"headers": { "X-API-Key": "YOUR_KEY" }` if you have a key.

### Any other client

Any client that speaks Streamable HTTP can use the URL directly. Quick test with curl:

```bash
curl -s https://getnamedot.com/mcp \
  -H "Content-Type: application/json" \
  -H "Accept: application/json, text/event-stream" \
  -d '{"jsonrpc":"2.0","id":1,"method":"tools/list"}'
```

## Tools

### Open to everyone (no key)

| Tool | What it does |
|---|---|
| `check_domains` | Availability of up to 20 names per call: available, registered, auction or unknown, premium flag, prices in USD and a buy link. |
| `suggest_domains` | Brandable name ideas for a business, product or keyword, checked against registry data, with prices. |
| `get_tld_prices` | First-year, renewal and transfer prices for the extensions on sale, or the cheapest ones. |
| `create_cart_link` | A link the person opens to see the names with live prices and pay in crypto. Nothing is reserved or charged by the agent. |

### With a purchase key (agent purchases, opt-in)

The account owner switches on AI agent purchases and creates the key in the client area (Account → Fast checkout balance). A normal API key can search but never buy.

| Tool | What it does |
|---|---|
| `get_account` | Prepaid balance, whether agent purchases are on, domains left today, accepted coins. |
| `top_up_balance` | Creates a crypto payment that adds money to the prepaid balance (from $13). |
| `create_order` | Registers up to 5 domains a day for the key owner, paid from the balance or with a crypto payment. An e-mail goes to the owner for every order. |
| `get_order_status` | Payment and per-domain status of an order. |

### With an account API key (manage your domains)

Keys are made at Account → API keys, need two-factor authentication on the account, and carry only the permissions you tick.

| Tool | Permission | What it does |
|---|---|---|
| `get_my_account` | read | E-mail, balance, 2FA state and the key's permissions. |
| `list_my_domains` | domains:read | Domains with status, expiry, auto-renew, privacy, lock, nameservers. |
| `get_my_domain` | domains:read | One domain in detail, with its renewal price. |
| `set_nameservers` | domains:write | Point a domain to other nameservers, or back to GetNameDot DNS. |
| `set_auto_renew` | domains:write | Automatic renewal on or off. |
| `set_privacy` | domains:write | WHOIS privacy on or off, where the registry allows it. |
| `get_dns_records` | dns | DNS records of a domain on GetNameDot DNS. |
| `add_dns_record` | dns | Add A, AAAA, CNAME, MX, TXT, NS, SRV or CAA. |
| `update_dns_record` | dns | Replace one record. |
| `delete_dns_record` | dns | Delete one record. |
| `renew_domain` | purchase | Renew for 1-10 years from the prepaid balance. |

What an agent can never do here: transfer a domain away, read an auth code, unlock a domain, delete a domain or change the registrant. Those stay in the client area.

## Limits

- Without a key: 200 availability checks a day per network, 10 name-idea requests an hour.
- With a free key: 1,000 checks a month, shared with the [domain availability API](https://getnamedot.com/domain-availability-api).
- Agent purchases: at most 5 domains a day per account; the owner can switch them off at any time.

## Example prompts

- "Is brightfox.com free? If not, check .io, .co and .ai."
- "Suggest 10 short names for a coffee subscription and show only the ones I can register."
- "What do .com, .io and .dev cost to register and to renew?"
- "Make me a cart link for the three cheapest available names."
- "Point example.com to Cloudflare nameservers." (account key)

## Related

- REST API reference: https://getnamedot.com/api-docs
- OpenAPI 3.1 spec: https://getnamedot.com/api/v1/openapi.json
- Free domain availability API: https://getnamedot.com/domain-availability-api
- For LLMs: https://getnamedot.com/llms.txt

## Support

E-mail info@getnamedot.com or the chat on https://getnamedot.com.

This repository holds documentation and client configs only. The server itself runs at getnamedot.com.
