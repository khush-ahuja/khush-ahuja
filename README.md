## Hi, I'm Khush

I build LLM systems and measure whether they work: retrieval, agents, fine-tuning, serving, and the evaluations behind each. Currently at Sony; previously AI/ML intern at WNS (OCR extraction and evaluation, DSPy prompt optimisation) and Damco Solutions.

### Models and serving

| Project | What it is | What it showed |
|---|---|---|
| [SlotServe](https://github.com/khush-ahuja/SlotServe) | LLM inference server built from PyTorch up: continuous batching, prefix cache, speculative decoding, OpenAI-style API | On a T4, continuous batching gave 1.3–1.4× the throughput of `transformers` batches and cut median time to first token from 1.9 s to 0.05 s; the prefix cache served 90% of prompt tokens but added only 9% |
| [Text2SQL-LoRA](https://github.com/khush-ahuja/Text2SQL-LoRA) | LoRA fine-tune of Qwen2.5-0.5B on a single T4 · **[Demo](https://huggingface.co/spaces/khush-ahuja/text2sql-lora)** · **[Model](https://huggingface.co/khush-ahuja/qwen2.5-0.5b-text2sql-lora)** | Execution accuracy 50.7% → 84.9% on 489 held-out questions (85.3% on schemas never seen in training); Qwen2.5-3B with 8 examples in its prompt reaches 60.9% |
| [VisionScribe-AI](https://github.com/khush-ahuja/VisionScribe-AI) | Image captioning in PyTorch: CNN encoder, LSTM decoder with and without attention, beam search | Attention lifted BLEU-4 from 0.200 to 0.228 (95% CI of the gain 0.017–0.041), about half the gap to pretrained BLIP; the choice of CNN made no difference |

### Retrieval and agents

| Project | What it is | What it showed |
|---|---|---|
| [DocPilot](https://github.com/khush-ahuja/DocPilot) | Agentic corrective RAG (LangGraph, Qdrant, FastAPI) · **[Demo](https://docpilot-khush.streamlit.app)** · **[MCP server](https://huggingface.co/spaces/khush-ahuja/docpilot-mcp)** | Lost to plain RAG (78.3% vs 83.3%). 6 of its 7 losses came from the router; fixing that made it a tie |
| [InjectBench](https://github.com/khush-ahuja/InjectBench) | How often a tool-using agent obeys instructions planted in the emails and pages it reads, and what each defence costs | No prompt defence held across Qwen2.5 1.5B, 3B and 7B; only a code-level check on the action's target stopped every attack (56 → 0 of 180 on 3B) |
| [RerankBench](https://github.com/khush-ahuja/RerankBench) | BM25, dense and hybrid retrieval with and without rerankers, 1,000 questions | A 22M reranker lifted top-1 retrieval from 71.3% to 88.3%; a 278M one cut it to 54.4% |
| [ResearchCrew](https://github.com/khush-ahuja/ResearchCrew) | Multi-agent web research with a critic that checks citations · **[Demo](https://researchcrew-khush.streamlit.app)** | 22 of 27 cited sentences supported by the facts taken from their source (95% CI 63–92%) |
| [LocalDesk](https://github.com/khush-ahuja/LocalDesk) | Self-hosted ticket triage with n8n and Ollama; the model drafts, code decides what a person must see | Three models tied on accuracy, but one marked all 3 safety tickets ready to send; a code rule now routes them to a person |
| [JobFit](https://github.com/khush-ahuja/JobFit) | Resume and job-description matcher that shows the evidence for each score · **[Demo](https://jobfit-khush.streamlit.app)** | Its guard blocked 14 of 20 invented claims it had never seen; the first version caught 5 |

### Evaluation and CI tools

| Project | What it is | What it showed |
|---|---|---|
| [EvalGate](https://github.com/khush-ahuja/EvalGate) | Tells a real LLM regression from run-to-run noise, then explains why it regressed (what changed, grouped failure signatures, every run side by side) and writes a full audit report · CLI, Python API, GitHub Action | False alarms down from 83% to 10% over 1,000 simulated comparisons, still catching 98% of real regressions |
| [EvalGate-MCP](https://github.com/khush-ahuja/EvalGate-MCP) | The same statistics as tools for coding agents (Claude Code, Cursor) | Answers INCONCLUSIVE, and how many runs to add, when there is too little data to pass |
| [HarnessBench](https://github.com/khush-ahuja/HarnessBench) | Measures what each part of a coding-agent harness (plan first, self-review, run and retry) adds in solved tasks and costs in tokens | On Qwen2.5-Coder-1.5B, 257 MBPP tasks × 3 runs: only run-and-retry helped (+2.1 points); planning first lost 16.5 points at 7.5× the tokens per solved task |
| [SkillBench](https://github.com/khush-ahuja/SkillBench) | Checker and benchmark for agent skills (SKILL.md): broken links, oversized skills, look-alike descriptions, and whether a model picks the right skill | 71% of 3,978 skills in the largest public collection never say when to use them; 151 run past ~5,000 tokens |
| [TestGuard](https://github.com/khush-ahuja/TestGuard) | GitHub Action that fails when a change weakens the tests, e.g. an agent commenting out an assertion | Flagged 28 of 173 test-touching commits in requests, flask and httpx |

### Stack

Python · PyTorch · Transformers · PEFT · LangGraph · LangChain · DSPy · MCP · Qdrant · FastAPI · Ollama · n8n · SQL · Docker · AWS · Azure

### Get in touch

Happy to talk about LLM systems and evaluation: [LinkedIn](https://www.linkedin.com/in/khush-ahuja).
