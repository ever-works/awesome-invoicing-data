## Overview

REST API and hosted MCP server for checking a customer's VAT number before issuing a reverse-charge or intra-EU invoice. It validates format and checksum (FR, GB, XI, NO, CH, AU) and queries the live EU VIES registry, returning the registered company name and address when the member state provides them.

## Features

- Live VIES lookup for the 27 EU member states and Northern Ireland (XI)
- Checksum checks for GB, CH, NO and AU numbers, which VIES does not cover
- VIES outages reported separately from invalid numbers, so a temporary failure is not stored as "invalid"
- MCP server (Streamable HTTP) with a read-only `check_vat` tool for AI assistants

## Pricing

Free tier of 20 checks per day. Pro plan at 9 EUR per month for higher volume.

## Links

- Website: <https://vatnumberapi.com/>
- MCP endpoint: <https://vatnumberapi.com/mcp>
- Client repository: <https://github.com/ricco020/vat-number-mcp>
