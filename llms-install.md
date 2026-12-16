# Installing the ProductGuru MCP server (notes for AI agents such as Cline)

ProductGuru is a **remote** MCP server. There is nothing to clone, build or install, and no API key,
account or environment variable is needed.

- Endpoint: `https://myproduct.guru/mcp`
- Transport: Streamable HTTP
- Authentication: none

## Cline

Add this entry to `cline_mcp_settings.json` (MCP Servers → Configure), keeping any existing servers:

```json
{
  "mcpServers": {
    "productguru": {
      "type": "streamableHttp",
      "url": "https://myproduct.guru/mcp",
      "disabled": false,
      "autoApprove": []
    }
  }
}
```

`"type": "streamableHttp"` must be set explicitly; without it Cline falls back to the legacy SSE transport.

Or, in the Cline panel: MCP Servers → Remote Servers → name `productguru`, URL `https://myproduct.guru/mcp`,
transport Streamable HTTP → Add Server.

## Check that it works

The server exposes eight read-only tools: `product_lookup`, `where_to_buy`, `search`, `fetch`, `recall_search`,
`repair_help`, `repair_nearby` and `car_code`. Call `product_lookup` with `ean` `5908274117071`: the answer names a two-arm steering wheel
puller by ENERGY. Call it with `3000121297768`: the answer lists two official recall notices from RappelConso
(France). Call `repair_help` with brand `Bosch` and error_code `E15`: the answer explains the dishwasher's flood
protection code. Call `where_to_buy` with `ean` `0818290018311`: the answer gives the recall check and lists
Allegro (Poland) with a search link and the date it was checked; no prices.

Fair use: 20 calls per minute and 200 per day per client.
