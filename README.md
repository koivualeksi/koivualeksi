# Aleksi Koivu

**AI & Data Engineer:** Applied ML systems, web data pipelines, and quantized CPU/GPU inference.

[Website](https://koivualeksi.github.io) · [Hugging Face](https://huggingface.co/koivualeksi) · [LinkedIn](https://www.linkedin.com/in/aleksikoivu/) · [X](https://x.com/koivualeksi)

---

### Featured Project: [`htmlsift`](https://github.com/koivualeksi/htmlsift)

A **4.7 MB Apache-2.0 pure-NumPy CPU ML HTML main-content extractor** (`lxml`-only, zero PyTorch/ONNX/GPL deps, ~24 ms/page / ~42 pg/s on 1 CPU thread, ~80 MB RSS): a fast drop-in upgrade over heuristic extractors (Trafilatura, Readability, Resiliparse) for general web extraction, RAG, and LLM pre-training pipelines.

- **Zero-shot public extraction benchmarks (`0.5.0 mini`, CPU):** `0.8903` WCXB Test Word-F1 (`0.8625` Dev, ahead of `rs-trafilatura` `0.859`) · `0.8542` WebMainBench 7,809 ROUGE-5 (vs Trafilatura `0.6402`) · `0.6577` WebMainBench 545 (vs Trafilatura `0.4013`) · `0.8951` DAnIEL 5-lang ROUGE-L (ahead of Readability `0.8904`).
- **Pre-training pipelines (30k Common Crawl pages, 8k-capped, WARC-clustered 95% CIs):**
  - **Hugging Face `datatrove` (FineWeb / FineWeb-2):** **1.60× faster** than Trafilatura (`34.0` vs `54.2 ms/doc`), **+16.0%\*** English deduped tokens (**+10.0%\*** DCLM, `+3.1%` FineWeb-Edu ≥ 3), **+15.0%\*** FineWeb-2 tokens (`hq_plus` `+4.9%`, `medu3` `+1.5%`, `mdclm` **+52.8%\***).
  - **NVIDIA NeMo Curator 1.4.0 (4-way vs `trafilatura`, `resiliparse`, `justext`):** **1.35× faster** than Trafilatura (`173.1s` vs `232.8s`), highest English filter survival (`65.2%`), **+11.9%\*** DCLM, `+8.0%` Edu ≥ 3, `+4.8%` DCLM + Edu ≥ 3, and **+8.1%\*** non-English retained (**+5.5%\*** `medu3`).

| Resource | Link |
|---|---|
| Interactive Demo (HF Space) | [huggingface.co/spaces/koivualeksi/htmlsift](https://huggingface.co/spaces/koivualeksi/htmlsift) |
| Technical Writeup (FineWeb & NeMo Curator) | [koivualeksi.github.io/blog/htmlsift-pipelines](https://koivualeksi.github.io/blog/htmlsift-pipelines/) |
| Research Note (Main Content Is a Policy) | [koivualeksi.github.io/blog/main-content-is-a-policy](https://koivualeksi.github.io/blog/main-content-is-a-policy/) |
| Pip Package (`pip install htmlsift`) | [koivualeksi/htmlsift](https://github.com/koivualeksi/htmlsift) |
| FineWeb & NeMo Curator Repros (Colab) | [koivualeksi/htmlsift-pipelines](https://github.com/koivualeksi/htmlsift-pipelines) |
| Training, Distillation & Benchmarks | [koivualeksi/htmlsift-research](https://github.com/koivualeksi/htmlsift-research) |

---

### Other Public Work
- **[`finextract`](https://github.com/koivualeksi/finextract):** Multilingual RAG-grounded IFRS metric extraction from EU annual-report PDFs (4 languages, ESEF iXBRL ground truth, `pgvector` + `bge-m3` + DSPy), hitting 98.3% cell-accuracy at \$0.003/doc (~280× cheaper than full-PDF flagship calls).
- **[`classification-comparison`](https://github.com/koivualeksi/classification-comparison):** 10-method benchmark on 114k labelled Finnish URLs (business-level splits), where fine-tuned `XLM-R-base` (`0.9848` macro-F1) and QLoRA `Qwen 2.5-1.5B` (`0.37 → 0.98` in 1 epoch) outperformed frontier LLMs (`0.85–0.86`).

---

### Focus & Stack
- **ML & Data:** PyTorch, Hugging Face Transformers, PEFT (QLoRA), int4/int8 quantization (PTQ/QAT) & ONNX Runtime, Common Crawl ingestion/filtering/dedup, RAG (`pgvector`, `bge-m3`), DSPy, evaluation harnesses.
- **Systems:** Python, SQL, FastAPI, SQLAlchemy, Pydantic, Playwright, PostgreSQL, Docker, Linux, GitHub Actions.

*Open to ML, AI & Data Engineering roles (Switzerland / EU / Remote), especially pre-training, data pipelines, applied ML systems, and research collaborations.*
