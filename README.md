# zestify-fee-calc

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-zestifym1771-sketch-zestify-fee-calc-d1518efb/badge.svg)](https://www.tensorblock.co/mcp/servers/github-zestifym1771-sketch-zestify-fee-calc-d1518efb)

Zero-dependency CLI & MCP server for calculating payment processor fees and reverse-charge gross-up amounts (`Stripe`, `PayPal`, `Square`, `Shopify`, `Etsy`, `Upwork`).

Want all **200+ free browser calculators (seller fees, payment gateways, freelance rates, and margin tools)**? Visit **[Zestify Tools](https://zestify7.online/)** or the **[Stripe Fee Calculator](https://zestify7.online/stripe-fee-calculator/)**.

## Quick Start

```bash
npx -y github:zestifym1771-sketch/zestify-fee-calc 100 stripe_us
npx -y github:zestifym1771-sketch/zestify-fee-calc 250 paypal_us --json
npx -y github:zestifym1771-sketch/zestify-fee-calc --list
```

## MCP Server

```json
{
  "mcpServers": {
    "zestify-fee-calc": {
      "command": "npx",
      "args": ["-y", "--package=github:zestifym1771-sketch/zestify-fee-calc", "zestify-fee-mcp"]
    }
  }
}
```

### Exposed Tools
- `calculate_processor_fee` — Calculate net payout, fee breakdown, and reverse-charge gross-up for Stripe, PayPal, Square, Shopify, Etsy, and Upwork.

## License

MIT — Built by [Zestify Tools](https://zestify7.online/).
