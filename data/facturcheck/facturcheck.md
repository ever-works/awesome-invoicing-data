## Overview

FacturCheck reads UBL 2.1 and UN/CEFACT CII invoice XML and checks 36 rules, covering mandatory fields, totals, VAT breakdown and German XRechnung fields. A separate preview shows which Peppol BIS 3.0 invoices would fail under version 3.1.0, mandatory from 22 February 2027.

## Pricing

Freemium. The browser checker and the local MCP server and CLI are free. The hosted API and MCP server are free for files up to 32 KB; larger files need a one-time 30-day pass for $14, Pro at $29 a month or Team at $49 a month.

## Notes

It is a quick check before sending and does not replace full validation with the official KoSIT validator. It works on XML and does not extract the invoice from a ZUGFeRD PDF. The hosted service is closed source.

## Links

- Website: <https://lightkittools.site/facturcheck/>
- Pricing: <https://lightkittools.site/facturcheck/buy.html>
- MCP server and CLI: <https://github.com/Zhangxiancheng63/facturcheck-mcp>
