# Rafael Carvalho-Alves

Brazilian lawyer practicing before the **Superior Courts** (appeals and procedural remedies), based in Feira de Santana/BA and Brasília/DF. I build **open-source legal & financial tools with Grok (xAI)**: the boring, high-stakes parts of a law practice turned into tested code.

| Project | What it does | Grok / xAI API |
|---|---|---|
| **[prazos-cpc](https://github.com/carvalhoalves-commits/prazos-cpc)** · [**live web app**](https://carvalhoalves-commits.github.io/prazos-cpc/) | Civil-procedure deadline calculator (CPC/2015): business days, forensic recess, national/state/municipal holidays. Python + JS, 400+ automated checks. | Built with Grok; deadline engine for the tools below |
| **[intimacoes-grok](https://github.com/carvalhoalves-commits/intimacoes-grok)** | Reads court notices (DJEN/PJe), extracts parties, order, deadline and legal basis as JSON, validates the CNJ number and computes the due date. | `grok-4.7`, JSON mode |
| **[processo-pdf-grok](https://github.com/carvalhoalves-commits/processo-pdf-grok)** | Audits full case-file PDFs: page/ID gaps, duplicates, OCR, index of pleadings, summary citing ID and page. | `grok-4.7`, Structured Outputs (JSON Schema) |
| **[fatos-relevantes-grok](https://github.com/carvalhoalves-commits/fatos-relevantes-grok)** | Material-fact filings of B3 companies from CVM open data → summary, event type, shareholder impact. | `grok-4.7`, JSON mode |

Every Grok project has an **offline/mock mode** and fictitious examples, so you can run it in 30 seconds without an API key. CI runs on every push.

**Design rule:** the LLM reads and extracts; deterministic, tested code counts deadlines and checks numbers; the lawyer reviews.

---

**PT-BR:** Advogado nos Tribunais Superiores (recursos processuais), em Feira de Santana/BA e Brasília/DF. Ferramentas jurídicas e financeiras de código aberto feitas com o Grok.

X: [@carvalhoalves](https://x.com/carvalhoalves)
