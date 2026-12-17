# Leonardo Suganuma — Senior Analytics, BI & Data Engineering Leader

**20+ years in Data, BI & Retail Analytics** | **Principal Analytics & BI Specialist · Analytics Engineering · Applied Data & AI Architecture**

Building auditable data platforms, executive semantic layers, data reliability gates, and grounded AI copilots that bridge engineering rigor and P&L / margin decisions.

🌐 Consulting & Architecture: **[lsanalytics.ia.br/en](https://lsanalytics.ia.br/en)** · 💼 LinkedIn: **[/in/suganuma](https://www.linkedin.com/in/suganuma/)** · 🐙 GitHub: **[leosuga](https://github.com/leosuga)**

---

## Featured Ecosystem: End-to-End Retail Data, Observability & AI Platform

Four interconnected, CI-verified public repositories forming a cohesive production-grade retail analytics ecosystem — from omnichannel Star Schema modeling to Write-Audit-Publish governance and hallucination-free AI diagnostics:

```text
[P0.1 Retail Modern Data Platform] ──► [P1.1 Retail Data Observability (WAP & Z-Score Gate)]
        │ (8 Gold tables, 22,952 rows)                 │ (Trust Score Gate: 93.2/100 PASS | 18.4/100 BLOCKED)
        ▼                                              ▼
[P0.2 Retail Executive BI & Fabric] ◄──► [P1.2 AI Retail Margin Copilot (Grounded Semantic SQL + 15 Evals)]
  (Fabric Delta V-Order + .pbip/TMDL)        (100% Numeric Faithfulness · 100% Adversarial Block)
```

| Layer | Repository | Architecture & Stack | Verified Engineering & Business Proof | CI |
| :--- | :--- | :--- | :--- | :--- |
| **P0.1 · Data & Analytics Engineering** | **[retail-modern-data-platform](https://github.com/leosuga/retail-modern-data-platform)**<br/>[Case Study](https://lsanalytics.ia.br/en/portfolio/03-modern-retail-data-platform) | Star Schema (`3` Facts, `5` Conformed Dims), SCD Type 2, Dataform `.sqlx`, dbt Core `.sql`, BigQuery FinOps | `R$ 3,008,741.70` gross → `R$ 2,048,995.60` net P&L reconciliation (**`R$ 0.00` gap**); SCD2 avoids **`R$ 101,631.75`** margin distortion; `65.00%` OTIF / `96.59%` Fill Rate; `13/13` DQ checks pass | [![CI](https://github.com/leosuga/retail-modern-data-platform/actions/workflows/ci.yml/badge.svg)](https://github.com/leosuga/retail-modern-data-platform/actions/workflows/ci.yml) |
| **P0.2 · Executive BI & Semantic Layer** | **[retail-executive-bi-fabric](https://github.com/leosuga/retail-executive-bi-fabric)**<br/>[Live Demo ↗](https://lsanalytics.ia.br/demos/retail-executive-bi/) · [Case Study](https://lsanalytics.ia.br/en/portfolio/01-executive-retail-intelligence) | Microsoft Fabric PySpark (Delta V-Order), Power BI Git `.pbip`/TMDL, RLS, Python PVM engine | `22.28%` gross margin, `0.21x` annualized GMROI, `+5.6d` Cash Cycle spread; exact additive PVM Bridge (`-R$ 66,967.38`, **`R$ 0.00` residual**); `9` Curve A stockout SKUs (`R$ 117,019.62` risk) | [![CI](https://github.com/leosuga/retail-executive-bi-fabric/actions/workflows/ci.yml/badge.svg)](https://github.com/leosuga/retail-executive-bi-fabric/actions/workflows/ci.yml) |
| **P1.1 · Data Quality & Observability** | **[retail-data-observability](https://github.com/leosuga/retail-data-observability)**<br/>[Live Demo ↗](https://lsanalytics.ia.br/demos/retail-data-observability/) · [Case Study](https://lsanalytics.ia.br/en/portfolio/02-data-quality-command-center) | Declarative YAML Contracts, Write-Audit-Publish (WAP) Quarantine, Z-Score & Phantom Inventory, Streamlit Trust Center | Baseline `93.2/100` (`PUBLISHED`, `34` Curve A/B phantom alerts); Chaos batch `18.4/100` (`BLOCKED_QUARANTINED` — Gold preserved at `8,063` rows, `25` bad rows quarantined, POS Z-Score `-3.34σ`) | [![CI](https://github.com/leosuga/retail-data-observability/actions/workflows/ci.yml/badge.svg)](https://github.com/leosuga/retail-data-observability/actions/workflows/ci.yml) |
| **P1.2 · Applied AI for Analytics** | **[ai-retail-margin-copilot](https://github.com/leosuga/ai-retail-margin-copilot)**<br/>[Live Demo ↗](https://lsanalytics.ia.br/demos/ai-retail-margin-copilot/) · [Case Study](https://lsanalytics.ia.br/en/portfolio/04-ai-analyst-retail) | `4` Certified Semantic Views, `4` Deterministic Tools + Whitelisted Read-Only SQL, Pydantic v2 Structured Outputs, Guardrails & Evals | **`15/15` golden evals pass** (`100.0%` tool routing, `100.0%` numeric faithfulness, `100.0%` adversarial block rate, `2.30ms` avg grounded latency; zero-hallucination citations) | [![CI](https://github.com/leosuga/ai-retail-margin-copilot/actions/workflows/ci.yml/badge.svg)](https://github.com/leosuga/ai-retail-margin-copilot/actions/workflows/ci.yml) |

> 🌐 **English Portfolio & Architecture Case Studies:** [lsanalytics.ia.br/en/portfolio](https://lsanalytics.ia.br/en/portfolio)

---

## Core Capabilities

- **BI, Semantic Modeling & Decision Support:** Power BI (`.pbip`/TMDL, DAX, Time Intelligence, RLS), Tableau, Looker, executive P&L/PVM/GMROI frameworks, retail sell-in/sell-out, stockout, and working capital diagnostics.
- **Data & Analytics Engineering:** SQL (Oracle SQL, BigQuery, Postgres), Python, PySpark / Apache Spark, Talend, Dataform, dbt Core, Star Schema & SCD Type 2 modeling, incremental pipelines, Data Quality & Write-Audit-Publish patterns.
- **Cloud & Modern Platforms:** Google Cloud Platform (BigQuery, Dataform), Microsoft Fabric / Azure, Docker, GitHub Actions CI/CD (`ruff` + `pytest`).
- **Applied AI for Data & Business:** Grounded analytics copilots, semantic-layer RAG/Text-to-SQL, Pydantic v2 Structured Outputs, OpenRouter & local LLMs (Ollama), deterministic numeric guardrails, and automated AI eval suites.

---

## 🇧🇷 Resumo em Português

Sou **Leonardo Suganuma**, profissional com **mais de 20 anos de experiência em Dados, BI, Analytics e Tecnologia**, com histórico como Coordenador de Analytics, especialista técnico de referência, braço direito da liderança de Dados e consultor focado em problemas reais de negócio — especialmente no varejo omnicanal (vendas, sell-in, sell-out, estoque, ruptura, capital de giro e margem).

Os 4 repositórios acima formam uma vitrine integrada de engenharia ponta a ponta: **modelagem dimensional auditável → camada semântica Microsoft Fabric / `.pbip` → portão de confiabilidade Write-Audit-Publish → copiloto de IA com zero alucinação numérica e 15 testes automatizados**.

- 🌐 **Consultoria & Cases em Português:** [lsanalytics.ia.br/cases](https://lsanalytics.ia.br/cases)
- 💼 **LinkedIn:** [linkedin.com/in/suganuma](https://www.linkedin.com/in/suganuma/)
