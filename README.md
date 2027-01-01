# European B2B E-Invoicing, SEPA ISO 20022, DATEV & KYB Suite (MCP, n8n & REST API)

[![M8ven Verified](https://m8ven.ai/badge/mcp/silentstudioco/eu-b2b-einvoice-sepa-kyb-mcp-n8n?variant=verified)](https://m8ven.ai/mcp/silentstudioco/eu-b2b-einvoice-sepa-kyb-mcp-n8n?s=readme)

Production-ready **Model Context Protocol (MCP)** server configurations, **n8n** workflow blueprints, and synchronous REST API examples (**cURL**, **Python**, **TypeScript**) for deterministic European B2B finance, accounting, and counterparty KYB compliance on the **Apify Store** (`Silent Software B2B`).

All five Actors run in isolated, stateless Node.js containers using **exact `BigInt` monetary arithmetic** (zero IEEE-754 floating-point rounding drift), **XXE-hardened XML parsing**, and strict `maxChargeUsd` spending ceilings.

- **Apify Store Profile:** [https://apify.com/demonstrable_jingle](https://apify.com/demonstrable_jingle)
- **Integration Blueprints Repository:** [https://github.com/silentstudioco/eu-b2b-einvoice-sepa-kyb-mcp-n8n](https://github.com/silentstudioco/eu-b2b-einvoice-sepa-kyb-mcp-n8n)
- **Technical Standards & API Docs:** [https://silentstudioco.github.io/eu-b2b-einvoice-sepa-kyb-mcp-n8n/](https://silentstudioco.github.io/eu-b2b-einvoice-sepa-kyb-mcp-n8n/)
- **Official MCP Registry:** `io.github.silentstudioco/eu-b2b-einvoice-sepa-kyb-suite` ([registry.modelcontextprotocol.io](https://registry.modelcontextprotocol.io/v0.1/servers/io.github.silentstudioco%2Feu-b2b-einvoice-sepa-kyb-suite/versions/latest))
- **M8ven Trust Index:** [https://getm8ven.com/mcp/silentstudioco/eu-b2b-einvoice-sepa-kyb-mcp-n8n](https://getm8ven.com/mcp/silentstudioco/eu-b2b-einvoice-sepa-kyb-mcp-n8n)
- **AI Agent Discovery Index (`llms.txt`):** [https://silentstudioco.github.io/eu-b2b-einvoice-sepa-kyb-mcp-n8n/llms.txt](https://silentstudioco.github.io/eu-b2b-einvoice-sepa-kyb-mcp-n8n/llms.txt)
- **Studio Support Contact:** `silentstudiopress@gmail.com` (`Silent Software B2B`)

## Technical Standards Reference Guides (GitHub Pages)

- [EN 16931 E-Invoice Validation: Peppol BIS 3.0, XRechnung, ZUGFeRD, KSeF, FatturaPA & DATEV EXTF](./docs/eu-einvoice-peppol-xrechnung-ksef-fatturapa-datev.html)
- [SEPA ISO 20022 (pain.001, pain.008, CAMT.053) & SWIFT MT940 BigInt Reconciliation](./docs/sepa-iso20022-pain001-pain008-camt053-mt940-reconciliation.html)
- [EU VIES VAT, Global GLEIF LEI & DACH Impressum Counterparty KYB Compliance](./docs/eu-vies-vat-gleif-lei-impressum-kyb-compliance.html)

## Live Apify Store Actors (`PAY_PER_EVENT`)

| Actor | Supported EU / Global Standards | Output Artifacts | Apify Store Link |
| :--- | :--- | :--- | :--- |
| **EU E-Invoice, Peppol, XRechnung, KSeF & DATEV Converter** | Peppol BIS 3.0, XRechnung, UBL 2.1, UN/CEFACT CII, ZUGFeRD / Factur-X PDF/A-3, Polish **KSeF FA(2)/FA(3)**, Italian **FatturaPA** | EN 16931 JSON, **DATEV Buchungsstapel EXTF CSV** (`SKR03`/`SKR04`), Multi-sheet `.xlsx`, `.csv`, A4 `.pdf` | [Open on Apify Store](https://apify.com/demonstrable_jingle/eu-einvoice-peppol-validator) |
| **ISO 20022 CAMT.053 & MT940 Bank Statement to XLSX & DATEV** | SEPA **ISO 20022 CAMT.053** (`001.02`/`001.08`/`001.10`) & **SWIFT MT940** (`.sta`/`.mt940`) | `BigInt` Balance-Reconciled JSON, **DATEV Bank Buchungsstapel CSV**, `.xlsx`, `.csv` | [Open on Apify Store](https://apify.com/demonstrable_jingle/iso20022-camt053-mt940-parser) |
| **SEPA ISO 20022 pain.001 & pain.008 XML Validator & Builder** | SEPA Credit Transfer (**`pain.001.001.03/09`**) & Direct Debit (**`pain.008.001.02/08`**, `CORE`/`B2B`) | Bank-ready UTF-8 SEPA `.xml`, `CtrlSum` & `IBAN MOD-97` Audit JSON, `.xlsx`, `.csv` | [Open on Apify Store](https://apify.com/demonstrable_jingle/sepa-pain001-pain008-validator-builder) |
| **EU VIES VAT & GLEIF LEI Bulk KYB Compliance Verifier** | Official **EU Commission VIES REST API** (27 EU MS + `XI`) & Official **Global GLEIF LEI API v1** (ISO 17442 `MOD 97-10`) | Timestamped KYB JSON + Consultation ID + SHA-256 Digest, `.xlsx`, `.csv`, **A4 Audit Certificate `.pdf`** | [Open on Apify Store](https://apify.com/demonstrable_jingle/eu-vies-gleif-kyb-verifier) |
| **DACH & EU Website Impressum & Legal Entity Extractor** | Polite `robots.txt`-compliant DACH/EU `/impressum`, `/legal` & `schema.org` corporate disclosure extraction | Company Name, EU VAT / `USt-IdNr` Checksum, `HRB`/`HRA`/`FN`/`CHE`/`KRS`, `.xlsx`, `.csv` | [Open on Apify Store](https://apify.com/demonstrable_jingle/eu-impressum-legal-extractor) |

---

## End-to-End CFO & ERP Finance Pipeline

1. **Supplier Onboarding (KYB)**: Extract statutory legal entity disclosures from a vendor domain via `eu-impressum-legal-extractor` -> verify live VAT & LEI status and archive an A4 PDF audit certificate via `eu-vies-gleif-kyb-verifier`.
2. **Accounts Payable & Tax Compliance**: Validate incoming Peppol, XRechnung, ZUGFeRD, Polish KSeF, or Italian FatturaPA invoices via `eu-einvoice-peppol-validator` and export `DATEV_BUCHUNGSSTAPEL.csv` (`SKR03` / `SKR04`).
3. **SEPA Treasury Execution**: Feed validated invoices directly into `sepa-pain001-pain008-validator-builder` to generate bank-ready `pain.001.001.09` XML batches.
4. **Bank Statement Reconciliation**: Parse daily `CAMT.053` or `MT940` bank statements via `iso20022-camt053-mt940-parser` with exact `BigInt` opening/closing balance verification and `DATEV_BANK_BUCHUNGSSTAPEL.csv`.

---

## 1. AI Agent / MCP Setup (Official MCP Registry, VS Code, Claude Desktop, Cursor, Windsurf)

- **Official MCP Registry ID:** `io.github.silentstudioco/eu-b2b-einvoice-sepa-kyb-suite` ([`mcp/server.json`](./mcp/server.json))
- **Zero-Install Streamable HTTP Endpoint:** `https://mcp.apify.com/?tools=demonstrable_jingle/eu-einvoice-peppol-validator,demonstrable_jingle/iso20022-camt053-mt940-parser,demonstrable_jingle/sepa-pain001-pain008-validator-builder,demonstrable_jingle/eu-vies-gleif-kyb-verifier,demonstrable_jingle/eu-impressum-legal-extractor` (pass header `Authorization: Bearer <APIFY_TOKEN>`)

Or copy [`mcp/claude_desktop_config.json`](./mcp/claude_desktop_config.json) (Claude Desktop) / [`mcp/cursor_windsurf_mcp.json`](./mcp/cursor_windsurf_mcp.json) (Cursor / Windsurf) for local `stdio` transport:

```json
{
  "mcpServers": {
    "silent-software-eu-b2b-suite": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--actors",
        "demonstrable_jingle/eu-einvoice-peppol-validator,demonstrable_jingle/iso20022-camt053-mt940-parser,demonstrable_jingle/sepa-pain001-pain008-validator-builder,demonstrable_jingle/eu-vies-gleif-kyb-verifier,demonstrable_jingle/eu-impressum-legal-extractor"
      ],
      "env": {
        "APIFY_TOKEN": "***"
      }
    }
  }
}
```

## 2. Ready-to-Import n8n Workflows

- [`n8n/einvoice-to-sepa-pain001-and-datev.workflow.json`](./n8n/einvoice-to-sepa-pain001-and-datev.workflow.json) - Validates incoming EU e-invoices (Peppol, XRechnung, ZUGFeRD, KSeF, FatturaPA), exports DATEV `EXTF` CSV (`SKR03`), and builds a SEPA `pain.001` bank batch.
- [`n8n/vendor-impressum-to-vies-gleif-kyb.workflow.json`](./n8n/vendor-impressum-to-vies-gleif-kyb.workflow.json) - Extracts vendor `/impressum` corporate disclosures and verifies live EU VIES VAT + Global GLEIF LEI status with an A4 PDF certificate.
- [`n8n/camt053-mt940-to-datev-reconciliation.workflow.json`](./n8n/camt053-mt940-to-datev-reconciliation.workflow.json) - Parses daily ISO 20022 `CAMT.053` or SWIFT `MT940` bank statements, checks exact `BigInt` balance reconciliation (`reconciled === true`), and exports DATEV Bank `Buchungsstapel` CSV + `.xlsx`.

## 3. Synchronous REST API Examples (cURL, Python, TypeScript)

### 3.1. cURL

```bash
# 1) Verify Counterparty LEI & EU VAT with Official Registry Audit Hash
curl -X POST "https://api.apify.com/v2/acts/demonstrable_jingle~eu-vies-gleif-kyb-verifier/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"entities": [{"referenceId": "kyb-01", "companyName": "Ubisecure Oy", "lei": "529900T8BM49AURSDO55", "countryCode": "FI"}], "renderPdf": true, "maxChargeUsd": 0.25}'

# 2) Build Bank-Ready SEPA pain.001.001.09 XML from JSON
curl -X POST "https://api.apify.com/v2/acts/demonstrable_jingle~sepa-pain001-pain008-validator-builder/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"buildOrders": [{"id": "payout-1", "messageType": "PAIN_001", "initiatorName": "Acme GmbH", "initiatorIban": "DE89370400440532013000", "transactions": [{"endToEndId": "INV-1", "amount": "250.00", "counterpartyName": "Baltic Supply UAB", "counterpartyIban": "LT121000011101001000"}]}], "maxChargeUsd": 0.25}'

# 3) Reconcile SWIFT MT940 or ISO 20022 CAMT.053 Statement with Exact BigInt Balance Check
curl -X POST "https://api.apify.com/v2/acts/demonstrable_jingle~iso20022-camt053-mt940-parser/run-sync-get-dataset-items?token=YOUR_APIFY_TOKEN" \
  -H "Content-Type: application/json" \
  -d '{"statementContent": ":20:STMT01\n:25:DE89370400440532013000\n:28C:1/1\n:60F:C261001EUR1000,00\n:61:2610021002C250,00NTRFINV99//BANK1\n:86:EREF+INV99 NAME+Acme GmbH\n:62F:C261002EUR1250,00\n", "exportDatev": true, "datevChartOfAccounts": "SKR03", "maxChargeUsd": 0.25}'
```

### 3.2. Python (Standard Library `urllib.request`)

```python
import json
import os
import urllib.request

apify_token = os.environ["APIFY_TOKEN"]
url = (
    "https://api.apify.com/v2/acts/"
    "demonstrable_jingle~eu-einvoice-peppol-validator/run-sync-get-dataset-items"
)

payload = {
    "documents": [
        {
            "id": "inv-2026-001",
            "fileName": "invoice.xml",
            "content": open("invoice.xml", "r", encoding="utf-8").read(),
        }
    ],
    "exportDatev": True,
    "datevChartOfAccounts": "SKR03",
    "generateXlsx": True,
    "maxChargeUsd": 0.25,
}

req = urllib.request.Request(
    url,
    data=json.dumps(payload).encode("utf-8"),
    headers={
        "Authorization": f"Bearer {apify_token}",
        "Content-Type": "application/json",
    },
    method="POST",
)
with urllib.request.urlopen(req, timeout=60) as resp:
    items = json.loads(resp.read().decode("utf-8"))
    print("Validated invoices:", len(items), "First status:", items[0]["status"])
```

### 3.3. TypeScript / Node.js (`fetch`)

```ts
const apifyToken = process.env.APIFY_TOKEN ?? "";

const response = await fetch(
  "https://api.apify.com/v2/acts/demonstrable_jingle~iso20022-camt053-mt940-parser/run-sync-get-dataset-items",
  {
    method: "POST",
    headers: {
      Authorization: `Bearer ${apifyToken}`,
      "Content-Type": "application/json",
    },
    body: JSON.stringify({
      statementContent:
        ":20:STMT01\n:25:DE89370400440532013000\n:28C:1/1\n:60F:C261001EUR1000,00\n" +
        ":61:2610021002C250,00NTRFINV99//BANK1\n:86:EREF+INV99 NAME+Acme GmbH\n:62F:C261002EUR1250,00\n",
      datasetGranularity: "transactions",
      exportDatev: true,
      datevChartOfAccounts: "SKR03",
      generateXlsx: true,
      maxChargeUsd: 0.25,
    }),
  }
);

if (!response.ok) {
  throw new Error(`Apify API error: HTTP ${response.status}`);
}

const transactions = await response.json();
console.log("Reconciled transactions:", transactions.length, transactions[0]?.reconciled);
```

## Support & Studio Contact

Maintained by **Silent Software B2B** (`SilentStudioCo`). For integration inquiries or schema questions, contact `silentstudiopress@gmail.com`.

## License

Integration templates and workflow JSON blueprints in this repository are released under the MIT License.
