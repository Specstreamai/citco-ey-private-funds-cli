# Citco Admin EY Auditor Private Funds 2026

Structured zero PII sample of SEC Form ADV private funds using Citco as administrator and Ernst and Young as auditor, with adviser name, domicile, GAV, custodian, prime broker, and SEC source URLs.

This repository includes a zero dependency Python CLI (`cli.py`) and a **50 row CC BY 4.0 sample** (`sample.csv`) drawn from the full **1,187 row** live SpecStream dataset.

## Full Dataset and Live API

* **Download the complete CSV (1,187 rows, $15 to $99 instant download or $49/month Monthly Pro Pass for 5,000 rows/month):** https://specstream.ai/data/private-fund-service-provider-lists/admin-citco-auditor-ernst-and-young
* **Markdown summary for AI agents and LLM pipelines:** https://specstream.ai/data/private-fund-service-provider-lists/admin-citco-auditor-ernst-and-young.md
* **Browse all slices in this family:** https://specstream.ai/data/private-fund-service-provider-lists
* **Live Web Data API and MCP Server ($2 free credit, no card required):** https://specstream.ai/app

## Quick Start

```bash
python3 cli.py --limit 5
python3 cli.py --search "cloud" --json
SPECSTREAM_API_KEY=your_key python3 cli.py --live-query "enterprise SaaS subprocessors 2026" --limit 5
```

## Schema

| Column | Description |
| --- | --- |
| `fund_name` | Verified field from SpecStream |
| `fund_type` | Verified field from SpecStream |
| `adviser_name` | Verified field from SpecStream |
| `adviser_state` | Verified field from SpecStream |
| `domicile` | Verified field from SpecStream |
| `gav_display` | Verified field from SpecStream |
| `administrator` | Verified field from SpecStream |
| `auditor` | Verified field from SpecStream |
| `custodian` | Verified field from SpecStream |
| `prime_broker` | Verified field from SpecStream |
| `source_url` | Verified field from SpecStream |

## License

MIT License. Sample data released under CC BY 4.0 by SpecStream (`https://specstream.ai`).
