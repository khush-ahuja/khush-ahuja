## Hi, I'm Khush

I build LLM systems end to end: retrieval-augmented generation, agentic workflows in LangGraph, LoRA fine-tuning, and the evaluations that show whether any of it works. Currently at Sony; previously AI/ML intern at WNS (OCR extraction and evaluation, DSPy prompt optimisation) and Damco Solutions.

### Selected work

| Project | What it does | Result |
|---|---|---|
| [Text2SQL-LoRA](https://github.com/khush-ahuja/Text2SQL-LoRA) | LoRA fine-tune of Qwen2.5-0.5B for text-to-SQL on a single T4 · **[Live demo](https://huggingface.co/spaces/khush-ahuja/text2sql-lora)** · **[Model](https://huggingface.co/khush-ahuja/qwen2.5-0.5b-text2sql-lora)** | Execution accuracy 50.7% → 86.5%, beating zero-shot Qwen2.5-3B (57.3%) |
| [DocPilot](https://github.com/khush-ahuja/DocPilot) | Agentic corrective RAG (LangGraph, Qdrant, FastAPI) that grades, rewrites, cites and self-checks · **[Live demo](https://docpilot-khush.streamlit.app)** · **[Hosted MCP server](https://huggingface.co/spaces/khush-ahuja/docpilot-mcp)** | Benchmarked against plain RAG on SQuAD 2.0, with error analysis |
| [ResearchCrew](https://github.com/khush-ahuja/ResearchCrew) | Multi-agent research assistant: planner, parallel web researchers, writer and critic · **[Live demo](https://researchcrew-khush.streamlit.app)** | Produces cited reports; offline test suite for the citation checks |
| [JobFit](https://github.com/khush-ahuja/JobFit) | Resume vs job-description matcher with evidence-backed scoring · **[Live demo](https://jobfit-khush.streamlit.app)** | Fabrication guard keeps every rewrite grounded in the original resume |
| [VisionScribe-AI](https://github.com/khush-ahuja/VisionScribe-AI) | Image captioning: CNN encoder + LSTM decoder with beam search | BLEU-4 0.207 on Flickr8k (ResNet-50) |

### Stack

Python · PyTorch · Hugging Face (Transformers, PEFT) · LangChain · LangGraph · DSPy · MCP · Qdrant · FastAPI · SQL · Docker · AWS · Azure

### Get in touch

Open to roles building LLM products. Reach me on [LinkedIn](https://www.linkedin.com/in/khush-ahuja).
