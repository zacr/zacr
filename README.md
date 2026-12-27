### Zac Ruiz

Co-founder at **[@cmdrvl](https://github.com/cmdrvl)** ([cmdrvl.com](https://cmdrvl.com)). 25+ years building data and engineering systems, including a decade in securitization and capital markets (former VP, Global Technology at DBRS).

We build verifiable public financial datasets and deterministic Rust/WebAssembly tools so analysts and AI agents can prove which numbers actually match the printed SEC filing.

---

### Live Public Data & Verification Surfaces

- **[Private Credit Watch](https://privatecredit.watch)** — Q3 2026 Schedules of Investments across 178 active BDCs (`$555B+`) reconciled to `$0.00` against printed SEC totals, cross-BDC same-loan mark spreads, and free Excel downloads + **[$39 Evidence Packs](https://cmdrvl.com/evidence-packs/private-credit/)**.
- **[Receipts MCP](https://cmdrvl.com/tools/receipts/)** — Free, no-key remote MCP server (`https://receipts.cmdrvl.com/mcp`) verifying CMBS and BDC claims directly against filed SEC exhibits.
- **[Offline Browser Tools](https://cmdrvl.com/tools/)** — Run our Rust verification tools in any browser tab via WebAssembly with zero install and zero file uploads ([`cmdrvl/web`](https://github.com/cmdrvl/web)).
- **[DealCharts](https://dealcharts.org)** — Public CMBS and structured-finance records linked back to underlying SEC filings.

---

### Open-Source Tools ([@cmdrvl](https://github.com/cmdrvl))

| Repo | What it does |
| --- | --- |
| [`cmdrvl/edgar-change-interpreter`](https://github.com/cmdrvl/edgar-change-interpreter) | Claude skill for catching material changes, silent risks, and interpretation traps in SEC 10-K, 10-Q, and 8-K filings. |
| [`cmdrvl/rvl`](https://github.com/cmdrvl/rvl) | Find the few cells driving 95%+ of the change between two CSVs or Excel files ([run in browser](https://cmdrvl.com/tools/rvl/)). |
| [`cmdrvl/shape`](https://github.com/cmdrvl/shape) | Catch broken columns, duplicate keys, and type shifts between tables before bad math runs ([run in browser](https://cmdrvl.com/tools/shape/)). |
| [`cmdrvl/redline`](https://github.com/cmdrvl/redline) | Diff two SEC filings, contracts, or HTML pages without formatting noise ([run in browser](https://cmdrvl.com/tools/redline/)). |
| [`cmdrvl/verify`](https://github.com/cmdrvl/verify) | Check quotes, numeric scales, and spreadsheet totals against explicit rules offline ([run in browser](https://cmdrvl.com/tools/verify/)). |
| [`cmdrvl/pack`](https://github.com/cmdrvl/pack) | Bundle locks, fingerprints, reports, and tool versions into immutable, content-addressed evidence packs ([run in browser](https://cmdrvl.com/tools/pack/)). |
| [`cmdrvl/twinning`](https://github.com/cmdrvl/twinning) | Runnable offline twins of Postgres, REST, and Snowflake contracts so AI agents and tests never touch production. |

---

### APIs, MCPs & Working Together

- **MCP Servers:** [cmdrvl.com/mcp-servers](https://cmdrvl.com/mcp-servers/) (`Receipts`, `EDGAR`, `Evidence`, `Reveal`, `Data`, `Vigil`)
- **Pay-per-call `x402` APIs:** [cmdrvl.com/x402](https://cmdrvl.com/x402/) (`$0.01` SEC claim grounding, `$5` BDC JSON packs, `$1` KYC screening — no contract or API key)
- **Work with us:** [cmdrvl.com/packages](https://cmdrvl.com/packages/) — start with public proof, self-serve packs/APIs, or a `$500` half-day workshop directly with the founders.

[cmdrvl.com](https://cmdrvl.com) · [github.com/cmdrvl](https://github.com/cmdrvl) · [LinkedIn](https://www.linkedin.com/in/zacharyruiz/) · [X (@cmdrvl)](https://x.com/cmdrvl) · [zac@cmdrvl.com](mailto:zac@cmdrvl.com)
