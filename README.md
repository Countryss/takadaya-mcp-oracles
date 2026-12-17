# Takadaya Remote MCP Oracles (Apify Standby + Pay-per-Event)

Deterministic, zero-BYOK **Remote Model Context Protocol (MCP)** servers powered by official government APIs, regulatory open data, and pre-joined SQLite databases — hosted on [Apify Store](https://apify.com/takadaya) with **Pay-per-event** pricing (no monthly subscription required; invalid or zero-match queries are billed `$0`).

All servers expose **stateless Streamable HTTP (`/mcp`)** endpoints ready for **Claude Desktop, Cursor, Windsurf, n8n, Make, and custom AI agents**.

> Last synced: `2026-12-17` | Total published remote MCP servers: **5**

---

## Available Remote MCP Servers

| Server (Apify Store) | Streamable HTTP Endpoint (`/mcp`) | Starting Price | Manifest |
| :--- | :--- | :--- | :--- |
| **[Japan Gov Procurement Oracle: KKJ Tenders & Winning Bids MCP](https://apify.com/takadaya/japan-gov-procurement-oracle)** | `https://takadaya--japan-gov-procurement-oracle.apify.actor/mcp` | `$0.005` / primary event | [server.json](./servers/japan-gov-procurement-oracle/server.json) |
| **[FATCA GIIN, LEI & US Tax Treaty Withholding Oracle (MCP)](https://apify.com/takadaya/fatca-giin-treaty-withholding-oracle)** | `https://takadaya--fatca-giin-treaty-withholding-oracle.apify.actor/mcp` | `$0.015` / primary event | [server.json](./servers/fatca-giin-treaty-withholding-oracle/server.json) |
| **[US/EU Export Control & ECCN License Oracle (MCP)](https://apify.com/takadaya/export-control-eccn-oracle)** | `https://takadaya--export-control-eccn-oracle.apify.actor/mcp` | `$0.012` / primary event | [server.json](./servers/export-control-eccn-oracle/server.json) |
| **[US Mortgage Reg Z (APOR/HPML/HOEPA/QM) & Loan Limits Oracle](https://apify.com/takadaya/us-mortgage-regz-apor-limits-oracle)** | `https://takadaya--us-mortgage-regz-apor-limits-oracle.apify.actor/mcp` | `$0.015` / primary event | [server.json](./servers/us-mortgage-regz-apor-limits-oracle/server.json) |
| **[US Chemical Multi-Statute & Prop 65 Compliance Oracle (MCP)](https://apify.com/takadaya/us-chemical-multi-statute-compliance-oracle)** | `https://takadaya--us-chemical-multi-statute-compliance-oracle.apify.actor/mcp` | `$0.012` / primary event | [server.json](./servers/us-chemical-multi-statute-compliance-oracle/server.json) |

---

## Quick Setup (Works with Any Streamable HTTP MCP Client)

1. Get a free [Apify API Token](https://console.apify.com/settings/integrations) (Apify Free plan includes `$5/month` in free platform credit).
2. Add the server URL and `Authorization: Bearer YOUR_APIFY_TOKEN` header to your MCP client (`Claude Desktop`, `Cursor`, `n8n MCP Client`, etc.).
3. Call any tool directly — zero API keys to third-party data providers required.

---

## Server Details & Copy-Paste Configs

### Japan Gov Procurement Oracle: KKJ Tenders & Winning Bids MCP
- **Apify Store**: https://apify.com/takadaya/japan-gov-procurement-oracle
- **Remote MCP Endpoint (Streamable HTTP)**: `https://takadaya--japan-gov-procurement-oracle.apify.actor/mcp`
- **Official MCP Registry ID**: `io.github.Countryss/japan-gov-procurement-oracle`
- **Overview**: Live Japanese government tenders (KKJ) auto-enriched with historical winning-bid price benchmarks and incumbent vendors (p-portal 13-digit corporate numbers). Dual-mode Batch + MCP Server Actor.
- **Pay-per-event Pricing**:
- `open-tender-enriched`: **$0.005**
- `actor-start`: **$0.0005**
- `award-search-query`: **$0.003**
- `award-benchmark-report`: **$0.01**
- `vendor-gov-profile`: **$0.008**
- `award-delta-hit`: **$0.003**

```json
{
  "mcpServers": {
    "japan-gov-procurement-oracle": {
      "url": "https://takadaya--japan-gov-procurement-oracle.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

### FATCA GIIN, LEI & US Tax Treaty Withholding Oracle (MCP)
- **Apify Store**: https://apify.com/takadaya/fatca-giin-treaty-withholding-oracle
- **Remote MCP Endpoint (Streamable HTTP)**: `https://takadaya--fatca-giin-treaty-withholding-oracle.apify.actor/mcp`
- **Official MCP Registry ID**: `io.github.Countryss/fatca-giin-treaty-withholding-oracle`
- **Overview**: Verify IRS FATCA GIINs (529K+ FFIs), track monthly revocations, resolve GLEIF LEI parents, and compute Pub 515-corrected US tax treaty withholding rates & EU tax/AML flags via Batch or Standby MCP.
- **Pay-per-event Pricing**:
- `w8bene-full-dossier`: **$0.015**
- `giin-verify`: **$0.006**
- `monthly-revocation-delta`: **$0.025**
- `treaty-rate-lookup`: **$0.005**
- `actor-start`: **$0.0005**

```json
{
  "mcpServers": {
    "fatca-giin-treaty-withholding-oracle": {
      "url": "https://takadaya--fatca-giin-treaty-withholding-oracle.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

### US/EU Export Control & ECCN License Oracle (MCP)
- **Apify Store**: https://apify.com/takadaya/export-control-eccn-oracle
- **Remote MCP Endpoint (Streamable HTTP)**: `https://takadaya--export-control-eccn-oracle.apify.actor/mcp`
- **Official MCP Registry ID**: `io.github.Countryss/export-control-eccn-oracle`
- **Overview**: Deterministic US EAR (15 CFR 774/738/740/746), EU Dual-Use (2021/821 & 2026/2288) CN mapping, BIS CSL entity screening, and Federal Register delta alerts via Batch or Standby MCP.
- **Pay-per-event Pricing**:
- `license-determination`: **$0.012**
- `hs-to-eccn-screen`: **$0.02**
- `eccn-delta-alert`: **$0.04**
- `batch-bom-export-audit`: **$0.008**
- `actor-start`: **$0.0005**

```json
{
  "mcpServers": {
    "export-control-eccn-oracle": {
      "url": "https://takadaya--export-control-eccn-oracle.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

### US Mortgage Reg Z (APOR/HPML/HOEPA/QM) & Loan Limits Oracle
- **Apify Store**: https://apify.com/takadaya/us-mortgage-regz-apor-limits-oracle
- **Remote MCP Endpoint (Streamable HTTP)**: `https://takadaya--us-mortgage-regz-apor-limits-oracle.apify.actor/mcp`
- **Official MCP Registry ID**: `io.github.Countryss/us-mortgage-regz-apor-limits-oracle`
- **Overview**: Deterministic US mortgage compliance oracle combining 2026/2027 FHFA Conforming Loan Limits, HUD/FHA Forward Limits, weekly FFIEC/CFPB APOR (2017-present), Regulation Z (HPML, HOEPA, General QM), CFPB Rural/Underserved Counties, and U.S. Census Geocoder. Standby MCP + Pay-per-event.
- **Pay-per-event Pricing**:
- `mortgage-compliance-verdict`: **$0.015**
- `county-limits-lookup`: **$0.005**
- `weekly-apor-delta`: **$0.025**
- `batch-pipeline-audit`: **$0.01**
- `actor-start`: **$0.0005**

```json
{
  "mcpServers": {
    "us-mortgage-regz-apor-limits-oracle": {
      "url": "https://takadaya--us-mortgage-regz-apor-limits-oracle.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

---

### US Chemical Multi-Statute & Prop 65 Compliance Oracle (MCP)
- **Apify Store**: https://apify.com/takadaya/us-chemical-multi-statute-compliance-oracle
- **Remote MCP Endpoint (Streamable HTTP)**: `https://takadaya--us-chemical-multi-statute-compliance-oracle.apify.actor/mcp`
- **Official MCP Registry ID**: `io.github.Countryss/us-chemical-multi-statute-compliance-oracle`
- **Overview**: Deterministic US chemical (CASRN) compliance oracle combining EPA List of Lists (EPCRA/CERCLA/RMP/TRI), Non-CBI TSCA Inventory (70k+ CASRNs), TRI PFAS, OSHA PEL mixture calculator (29 CFR 1910.1000), TSCA Sec. 6 status deltas, and opt-in CA Prop 65. Standby MCP + Pay-per-event.
- **Pay-per-event Pricing**:
- `chemical-compliance-verdict`: **$0.012**
- `osha-mixture-exposure`: **$0.015**
- `regulatory-watchlist-delta`: **$0.02**
- `batch-sds-audit`: **$0.008**
- `actor-start`: **$0.0005**

```json
{
  "mcpServers": {
    "us-chemical-multi-statute-compliance-oracle": {
      "url": "https://takadaya--us-chemical-multi-statute-compliance-oracle.apify.actor/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```


---

## Architecture & Principles
- **Official Primary Sources Only**: Built exclusively on official government APIs, statutory open data, and international standards (zero unauthorized HTML scraping).
- **Deterministic & Hallucination-Free**: Pre-joined authoritative datasets with automated scheduled rebuilds.
- **Fair Pay-per-Event Billing**: No idle server fees and `$0` charge on invalid inputs or zero-match delta checks.
