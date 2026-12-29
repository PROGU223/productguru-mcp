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

The server is read-only. Its tools include `product_lookup`, `manual_lookup`, `search`, `fetch`, `recall_search`,
`repair_help`, `repair_nearby`, `car_code`, `energy_label` and `eco_label`. Call `product_lookup` with `ean` `5908274117071`: the answer names a two-arm steering wheel
puller by ENERGY. Call it with `3000121297768`: the answer lists two official recall notices from RappelConso
(France). Call `repair_help` with brand `Bosch` and error_code `E15`: the answer explains the dishwasher's flood
protection code. Call `manual_lookup` with brand `De'Longhi` and model
`ECAM22.110.B`: the answer links the maker's own page.

Fair use: 20 calls per minute and 200 per day per client.
