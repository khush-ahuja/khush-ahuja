## Hi, I'm Khush

I build LLM systems end to end: retrieval-augmented generation, agentic workflows in LangGraph, LoRA fine-tuning, and the evaluations that show whether any of it works. Currently at Sony; previously AI/ML intern at WNS (OCR extraction and evaluation, DSPy prompt optimisation) and Damco Solutions.

### Selected work

| Project | What it does | Result |
|---|---|---|
| [Text2SQL-LoRA](https://github.com/khush-ahuja/Text2SQL-LoRA) | LoRA fine-tune of Qwen2.5-0.5B for text-to-SQL on a single T4 · **[Live demo](https://huggingface.co/spaces/khush-ahuja/text2sql-lora)** · **[Model](https://huggingface.co/khush-ahuja/qwen2.5-0.5b-text2sql-lora)** | Execution accuracy 50.7% → 86.5% on 489 held-out questions; Qwen2.5-3B prompted zero-shot scores 57.3% |
| [DocPilot](https://github.com/khush-ahuja/DocPilot) | Agentic corrective RAG (LangGraph, Qdrant, FastAPI) that grades, rewrites, cites and self-checks · **[Live demo](https://docpilot-khush.streamlit.app)** · **[Hosted MCP server](https://huggingface.co/spaces/khush-ahuja/docpilot-mcp)** | Lost to plain RAG on SQuAD 2.0 (78.3% vs 83.3%); error analysis traced 6 of 7 losses to the router, and the fix brought it level at 83.3%; over 5 repeat runs it still ties (84.0% vs 83.0%), yet EvalGate flags 3 questions it reliably misses |
| [EvalGate](https://github.com/khush-ahuja/EvalGate) | Statistically honest comparisons and CI regression gates for LLM systems: multi-run evals, confidence intervals, sample-size planning, per-question significance tests. CLI, Python API and GitHub Action | In 1,000 simulated comparisons, cut false regression alarms from 83% to 10% while still catching 98% of real regressions; answers INCONCLUSIVE, not PASS, when there are too few runs to tell |
| [EvalGate-MCP](https://github.com/khush-ahuja/EvalGate-MCP) | MCP server that gives coding agents (Claude Code, Cursor) EvalGate's statistics: repeated-run summaries, paired comparisons, a per-question regression gate and append-only result logging, sandboxed to one results folder | On the example data, a change whose average drop isn't significant (-4.0%, CI -10.0% to +0.7%) still fails the gate on 3 broken questions; with too few runs it answers INCONCLUSIVE and tells the agent how many to add |
| [TestGuard](https://github.com/khush-ahuja/TestGuard) | CI check that fails when a change deletes, skips or weakens tests, e.g. an AI coding agent commenting out an assertion to get green · GitHub Action for Python, JS/TS, Go and Java tests, with a mode where only a person can approve | On the last 300 commits each of requests, flask and httpx, flagged 28 of 173 test-touching commits; tests that are only moved are not flagged |
| [LocalDesk](https://github.com/khush-ahuja/LocalDesk) | Self-hosted support-ticket triage: n8n workflow + local models in Ollama, one `docker compose up`, no API keys; the model classifies and drafts, code decides what needs a person | Three local models tied at 75% accuracy, but llama3.2:3b sent all 3 safety tickets out as auto-ready drafts; a code-side safety rule now routes them to a person |
| [RerankBench](https://github.com/khush-ahuja/RerankBench) | Benchmark of BM25, dense and hybrid retrieval with and without cross-encoder rerankers on 1,000 SQuAD 2.0 questions, paired significance tests via EvalGate | A 22M MiniLM reranker lifted top-1 retrieval from 71.3% to 88.3%; the 278M bge-reranker-base cut it to 54.4% |
| [ResearchCrew](https://github.com/khush-ahuja/ResearchCrew) | Multi-agent research assistant: planner, parallel web researchers, writer and critic · **[Live demo](https://researchcrew-khush.streamlit.app)** | 22 of 27 cited sentences (81.5%, 95% CI 63–92%) supported by the facts extracted from their source, checked by a separate judge model |
| [JobFit](https://github.com/khush-ahuja/JobFit) | Resume vs job-description matcher with evidence-backed scoring · **[Live demo](https://jobfit-khush.streamlit.app)** | On 32 held-out rewrites, the guard blocked 14 of 20 fabrications (the first version caught 5) and wrongly blocked 2 of 12 faithful ones |
| [VisionScribe-AI](https://github.com/khush-ahuja/VisionScribe-AI) | Image captioning: CNN encoder + LSTM decoder with beam search | ResNet-50 vs DenseNet-121 encoders compared under identical settings; 18 CPU tests in CI |

### Stack

Python · PyTorch · Hugging Face (Transformers, PEFT) · LangChain · LangGraph · DSPy · MCP · n8n · Ollama · Qdrant · LLM evaluation · FastAPI · SQL · Docker · AWS · Azure

### Get in touch

Happy to talk about LLM systems and evaluation. Reach me on [LinkedIn](https://www.linkedin.com/in/khush-ahuja).
