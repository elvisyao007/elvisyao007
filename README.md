### AI implementation engineer — eval-driven, secure on-prem LLM systems

I build LLM systems **eval-first**: the evaluation methodology is the backbone,
the RAG/agent payload is swappable. The bar I optimize for is an objective,
repeatable definition of "good enough to ship" — not a demo that runs once.

**Currently building in public:** [`eval-driven-llm`](https://github.com/elvisyao007/eval-driven-llm) —
an on-prem Japanese RAG system whose core is a reproducible eval harness
(frozen golden sets, deterministic retrieval metrics, pinned-judge faithfulness
read against ground-truth context recall). Data never leaves the customer.

**Focus**
- Eval / acceptance methodology — framework- and model-agnostic
- Secure on-prem / private deployment — data stays with the customer
- Two-stage retrieval that survives real data (ruri-v3 → BGE rerank)
- Production reliability — measured, not asserted

**Stack** vLLM · LiteLLM · Docker · ruri-v3 / BGE-reranker · Faiss / Qdrant ·
Gemma 4 / Swallow / ELYZA-JP · Next.js + Supabase · RTX 5090 (Ubuntu)

**Writing & building**
- Blog (JP): [zenn.dev/elvisyao](https://zenn.dev/elvisyao)
- Blog (EN): [dev.to/elvisyao007](https://dev.to/elvisyao007)
