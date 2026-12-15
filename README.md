# Aleksi Koivu

**AI & Data Engineer:** Applied ML systems, web data pipelines, and quantized CPU/GPU inference.

[Website](https://koivualeksi.github.io) · [Hugging Face](https://huggingface.co/koivualeksi) · [LinkedIn](https://www.linkedin.com/in/aleksikoivu/) · [X](https://x.com/koivualeksi)

---

### Featured Project: [`htmlsift`](https://github.com/koivualeksi/htmlsift)

A **43 MB Apache-2.0 CPU ONNX ML HTML main-content extractor** (`lxml`-only, zero GPL deps, ~33 ms/page on 1 CPU thread): a fast drop-in upgrade over heuristic extractors (Trafilatura, Readability, Resiliparse) for general web extraction, RAG, and LLM pre-training pipelines.

- **Zero-shot public extraction benchmarks (`mini`, CPU):** `0.8680` WCXB Test Word-F1 (vs Trafilatura `0.833`) · `0.8461` WebMainBench 7,809 ROUGE-5 (vs Trafilatura `0.6402`) · `0.6322` WebMainBench 545 (vs Trafilatura `0.4013`).
- **Pre-training pipelines (30k Common Crawl pages, 8k-capped, WARC-clustered 95% CIs):**
  - **Hugging Face `datatrove` (FineWeb / FineWeb-2):** **1.95× faster** than Trafilatura (`65.8` vs `128.0 ms/doc`), **+20.3%** English deduped tokens, **+20.1%** FineWeb-2 tokens, **+6.2%** DCLM, **+9.4%** FineWeb-Edu ≥ 3.
  - **NVIDIA NeMo Curator 1.4.0 (4-way vs `trafilatura`, `resiliparse`, `justext`):** **1.55× faster** than Trafilatura while beating all three built-ins on English `DCLM` (`+15.6%*`), `Edu ≥ 3` (`+15.1%*`), and `DCLM + Edu ≥ 3` (`+13.1%*`).

| Resource | Link |
|---|---|
| Interactive Demo (HF Space) | [huggingface.co/spaces/koivualeksi/htmlsift](https://huggingface.co/spaces/koivualeksi/htmlsift) |
| Technical Writeup (FineWeb & NeMo Curator) | [koivualeksi.github.io/blog/htmlsift-pipelines](https://koivualeksi.github.io/blog/htmlsift-pipelines/) |
| Pip Package (`pip install htmlsift`) | [koivualeksi/htmlsift](https://github.com/koivualeksi/htmlsift) |
| FineWeb & NeMo Curator Repros (Colab) | [koivualeksi/htmlsift-pipelines](https://github.com/koivualeksi/htmlsift-pipelines) |
| Training, Distillation & Benchmarks | [koivualeksi/htmlsift-research](https://github.com/koivualeksi/htmlsift-research) |

---

### Other Public Work
- **[`finextract`](https://github.com/koivualeksi/finextract):** Multilingual RAG-grounded IFRS metric extraction from EU annual-report PDFs (4 languages, ESEF iXBRL ground truth, `pgvector` + `bge-m3` + DSPy), hitting 98.3% cell-accuracy at \$0.003/doc (~280× cheaper than full-PDF flagship calls).
- **[`classification-comparison`](https://github.com/koivualeksi/classification-comparison):** 10-method benchmark on 114k labelled Finnish URLs (business-level splits), where fine-tuned `XLM-R-base` (`0.9848` macro-F1) and QLoRA `Qwen 2.5-1.5B` (`0.37 → 0.98` in 1 epoch) outperformed frontier LLMs (`0.85–0.86`).

---

### Focus & Stack
- **ML & Data:** PyTorch, Hugging Face Transformers, PEFT (QLoRA), ONNX Runtime & int8 quantization (PTQ/QAT), Common Crawl ingestion/filtering/dedup, RAG (`pgvector`, `bge-m3`), DSPy, evaluation harnesses.
- **Systems:** Python, SQL, FastAPI, SQLAlchemy, Pydantic, Playwright, PostgreSQL, Docker, Linux, GitHub Actions.

*Open to ML, AI & Data Engineering roles (Switzerland / EU / Remote), especially pre-training, data pipelines, applied ML systems, and research collaborations.*
