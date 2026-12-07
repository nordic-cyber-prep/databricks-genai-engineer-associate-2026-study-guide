# Databricks Certified Generative AI Engineer Associate (2026 Exam Blueprint & Study Guide)

*Independent MIT study notes by Nordic Cyber Compliance Press (not affiliated with, endorsed by, or sponsored by Databricks, Inc.; includes an author-disclosed Udemy practice link below).*

A compact exam blueprint, three architecture comparison tables, and three verified scenario questions (with distractor rationales) for the **Databricks Certified Generative AI Engineer Associate** exam.

---

## 1. Exam Blueprint at a Glance (2026)

| Exam Parameter | Official Value |
| :--- | :--- |
| Scored Questions | 45 multiple-choice questions |
| Time Limit | 90 minutes |
| Registration Fee | $200 USD |

### Domain Weight Breakdown

| Domain | Weight |
| :--- | :--- |
| Application Development | 30% |
| Assembling and Deploying Applications | 22% |
| Design Applications | 14% |
| Data Preparation | 14% |
| Evaluation and Monitoring | 12% |
| Governance | 8% |

### Key 2026 Exam Topics Checklist

- **Agentic & Protocol Stack:** Databricks-provided, external, and custom **MCP (Model Context Protocol)** servers, `ResponsesAgent`, **Agent Bricks** (`Information Extraction`, `DurableAgentServer` on Databricks Apps), Genie Agents, and **Lakebase** checkpoints.
- **Data, Retrieval & Serving:** `ai_parse_document()`, `ai_extract`, AI Search (Standard vs. Storage-Optimized, Hybrid ANN + BM25 + Reranker), Unity Gateway vs. legacy AI Gateway, and Priority Pay-per-Token vs. Provisioned Throughput.
- **Evaluation & Question Style:** MLflow Prompt Registry, MLflow 3 `@scorer` decorators and built-in LLM judges, Review App, plus multi-select **"Choose TWO"** scenario items.

---

## 2. Core Architecture Decision Tables

### A. Foundation Model API Serving Modes

| Serving Mode | Supported Weights | Best Fit Workload | Key Constraint |
| :--- | :--- | :--- | :--- |
| Pay-per-Token | Shared Databricks base models | Dev, prototyping, low/intermittent prod traffic | Does not serve custom fine-tuned UC weights |
| Priority Pay-per-Token | Shared base models (`service_tier="priority"`) | Queue-priority traffic on shared base models | Shared base models only (no custom weights) |
| Provisioned Throughput | Fine-tuned UC weights & dedicated base models | Predictable peak shifts sized via load testing | Billed per model unit; size capacity, no hard latency SLA |
| External Model | Third-party SaaS model endpoints | Vendor models routed behind AI Gateway | Leaves Databricks-hosted GPU capacity |

### B. Databricks AI Search (Vector Search): Standard vs. Storage-Optimized

| Capability | Standard Endpoint | Storage-Optimized Endpoint |
| :--- | :--- | :--- |
| Capacity (768 dim) | Under 320M vectors (1 VSU = up to 2M vectors) | Over 1B vectors (1 VSU = up to 64M vectors) |
| Query Latency | Low latency (~20 to 50 ms) | Higher latency (~250 ms) with faster indexing |
| High QPS Tuning | Supports `target_qps` configuration | `target_qps` unsupported |
| Index Support | Direct Vector Access (manual REST API updates) | Dedicated Full-Text BM25 Search (Beta) |
| Filters & Metrics | Dictionary filters; ingestion metrics supported | SQL-like filter strings; ingestion metrics unsupported |

### C. MLflow 3 Evaluation: LLM Judges vs. `@scorer` Code-Based Scorers

| Dimension | Built-in or Custom LLM Judges | `@scorer` Decorators (`mlflow.genai.scorer`) |
| :--- | :--- | :--- |
| Role | Semantic grading (`Correctness`, `RelevanceToQuery`, `Safety`, `RetrievalGroundedness`) | Deterministic checks (schema, regex, exact IDs) or custom LLM Python wrappers |
| Input Scope | Inputs, outputs, contexts, ground truth | Full MLflow `Trace` (spans, tool calls, latency) plus inputs/outputs |
| Prod Monitoring | Managed execution on live traffic | Register from Databricks notebook with local imports (class-based scorers unsupported in prod) |

---

## 3. Sample Scenario Questions (From Verified Exam Objectives)

### Question 1 (Design Applications: Structured Outputs)

**Scenario:** A freight brokerage calls a supported non-streaming Databricks Chat Completions endpoint to parse customs manifests. Downstream Delta ingestion requires a strict nested JSON object with `manifest_id`, `duty_code`, and numeric `weight_kg`. Which design constrains token generation to the target schema and protects ingestion?

- **A.** Pass `response_format` with type `json_object` and treat valid JSON syntax parsing as sufficient before writing rows to Delta.
- **B.** Supply `response_format` type `json_schema` while validating model refusals against business rules prior to Delta ingestion.
- **C.** Set `temperature` to `0.0` with a few-shot prompt example and accept HTTP 200 JSON responses directly into Delta.
- **D.** Enable AI Gateway safety guardrails on the endpoint so invalid keys are repaired into JSON.

<details>
<summary>Show Verified Answer & Distractor Breakdown</summary>

**Correct Answer:** **B** (`Supply response_format type json_schema while validating model refusals against business rules prior to Delta ingestion.`)

- **Why B is right:** Supported non-streaming Chat Completions endpoints constrain output structure via `response_format` type `json_schema`, while application code must still verify finish status, refusals, and domain business rules before Delta writes.
- **Why A is wrong:** `json_object` guarantees valid JSON syntax but does not enforce required keys, nesting, numeric types, or business rules.
- **Why C is wrong:** Low temperature reduces variance but never enforces JSON grammar or checks refusals, truncation, or business rules.
- **Why D is wrong:** AI Gateway guardrails inspect safety and PII policies instead of enforcing or repairing JSON schemas.
- **Rule of Thumb:** Use `response_format` `json_schema` on supported non-streaming Chat Completions endpoints and still validate finish status, refusals, and business rules.
- **Reference:** Databricks Docs: Structured Outputs on Databricks: Use Structured Outputs

</details>

---

### Question 2 (Design Applications: Serving Mode Selection)

**Scenario:** A clinical analytics team has an eligible fine-tuned Llama 3.3 model registered in Unity Catalog for discharge note drafting. Production traffic runs at 400 requests per minute during clinic shifts and requires dedicated capacity sized for peak shifts. Which Foundation Model API serving mode fits this workload?

- **A.** Deploy the fine-tuned weights onto a standard Pay-per-Token endpoint to avoid hourly model-unit billing.
- **B.** Enable Priority Pay-per-Token with `service_tier='priority'` on the fine-tuned Unity Catalog model version.
- **C.** Deploy the eligible fine-tuned model on a Provisioned Throughput endpoint with load-tested capacity sizing.
- **D.** Wrap the fine-tuned Unity Catalog model as an External Model endpoint behind legacy AI Gateway.

<details>
<summary>Show Verified Answer & Distractor Breakdown</summary>

**Correct Answer:** **C** (`Deploy the eligible fine-tuned model on a Provisioned Throughput endpoint with load-tested capacity sizing.`)

- **Why C is right:** Serving eligible fine-tuned model weights with dedicated throughput capacity requires Provisioned Throughput sized through load testing against peak token demand (without promising a hard latency SLA).
- **Why A is wrong:** Pay-per-Token endpoints operate on shared capacity for Databricks-hosted base models and do not serve custom fine-tuned weights.
- **Why B is wrong:** Priority Pay-per-Token improves queue admission on supported shared base models, not custom fine-tuned model weights.
- **Why D is wrong:** External Model endpoints proxy traffic to third-party SaaS model providers outside Databricks.
- **Rule of Thumb:** Eligible fine-tuned weights and dedicated peak capacity require Provisioned Throughput with load-tested sizing.
- **Reference:** Databricks Docs: Foundation Model APIs: Provisioned Throughput

</details>

---

### Question 3 (Data Preparation: Document Parsing)

**Scenario:** Maintenance technicians upload multi-column PDF service bulletins with dense torque tables to a Unity Catalog Volume.

```sql
SELECT path, ai_parse_document(content) AS parsed
FROM READ_FILES('/Volumes/main/docs/manuals', format => 'binaryFile')
```

Why is `ai_parse_document()` preferred over naive text extraction here?

- **A.** It generates 1024-dimension embeddings and writes them directly into a Vector Search endpoint.
- **B.** It overrides Unity Catalog Volume privileges and AI Function enablement so jobs run with no `READ VOLUME` grant.
- **C.** It compresses PDFs into fixed 512-token strings by dropping embedded tables and numeric cell values.
- **D.** It preserves layout elements such as reading order and tables for downstream validation and chunking.

<details>
<summary>Show Verified Answer & Distractor Breakdown</summary>

**Correct Answer:** **D** (`It preserves layout elements such as reading order and tables for downstream validation and chunking.`)

- **Why D is right:** `ai_parse_document` extracts structured layout elements (multi-column reading order and tables) for downstream validation and chunking, executing under Unity Catalog Volume grants and applicable AI Function enablement.
- **Why A is wrong:** `ai_parse_document` extracts structured document elements; validation, chunking, and embedding happen in subsequent pipeline steps.
- **Why B is wrong:** `ai_parse_document` requires `READ VOLUME` privileges on the Volume plus applicable AI Function enablement and `EXECUTE` permissions.
- **Why C is wrong:** Dropping tables and numeric values would destroy the exact torque specifications technicians need to retrieve.
- **Rule of Thumb:** Use `ai_parse_document()` with proper Volume grants and AI Function enablement to preserve layout elements for downstream validation.
- **Reference:** Databricks SQL Reference: `ai_parse_document` function: Arguments and Returns

</details>

---

## 4. Next Steps & Full Practice Bank

1. **Free Databricks Domain Diagnostic:** [Run the Free Databricks GenAI Readiness Check](https://exams.nordiccyberpress.workers.dev/databricks-genai-engineer-2026.html) to spot weak domains in minutes.
2. **Full 290-Question Udemy Practice Bank (Author Referral Link):** [Open 6 Databricks GenAI Practice Tests (2 Timed 45Q Mocks + 4 Domain Drills + 29 Choose TWO Items)](https://www.udemy.com/course/databricks-generative-ai-engineer-practice-exams-2026/?referralCode=FBDB53CE23522142E502) *(recommended in a desktop browser for standard checkout pricing; author referral disclosure applies).*
