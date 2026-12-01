========
Pleias
========

Open-weight models from Pleias, a French open-science lab, listed by model family.

- Hugging Face organization: https://huggingface.co/PleIAs
- Hugging Face collections: https://huggingface.co/PleIAs/collections

Overview
--------

.. list-table::
   :header-rows: 1
   :widths: 5 30 25 40

   * - #
     - Series
     - Released
     - Focus
   * - 1
     - Baguettotron & Monad
     - Nov 2025 - Oct 2026
     - Small synthetic-data reasoning models
   * - 2
     - Pleias-RAG & Pleias-SLM-RAG
     - Apr 2025 - Jul 2026
     - Grounded RAG with inline citations
   * - 3
     - Pleias 1.0
     - Dec 2024 - 2025
     - Common Corpus foundation and first-gen RAG models
   * - 4
     - Classifiers & Retrieval
     - 2024 - 2026
     - Language identification, toxicity, ColBERT
   * - 5
     - Bad Data Toolbox
     - 2024 - 2025
     - OCR correction, segmentation, metadata extraction


1. Baguettotron & Monad Synthetic Reasoning Small Language Models
-----------------------------------------------------------------

**Released:** November 2025 - October 2026 | **License:** Apache 2.0 |
`Paper (NeurIPS 2026) <https://neurips.cc/virtual/2026/poster/155341>`__ |
`SYNTH blog <https://huggingface.co/blog/Pclanglais/synth-data-frontier>`__

Ultra-compact open reasoning models trained from scratch exclusively on ``SYNTH``, a fully synthetic corpus amplified from 58,698 Wikipedia vital articles. Pleias follows a fully open-science release policy.

- **Baguettotron-MoE** (2026): ``13B`` total / ``1B`` active Mixture-of-Experts reasoning model trained on ``50B`` tokens of SYNTH. It reaches the final loss of the dense 600M model on about 32% of its tokens.
  `Hugging Face <https://huggingface.co/PleIAs/Baguettotron-MoE>`__
- **Baguettotron-600M** (2026): ``0.6B`` reasoning model trained on ``158B`` tokens of SYNTH. Serve with the ``deepseek_r1`` reasoning parser in vLLM.
  `Hugging Face <https://huggingface.co/PleIAs/baguettotron-600m>`__
- **Baguettotron 321M** (November 2025): ``321M`` decoder with an extreme 80-layer depth, trained on ``200B`` SYNTH tokens, with a Qwen-style chat format and a dense, short reasoning-trace style. GGUF versions are available.
  `Hugging Face <https://huggingface.co/PleIAs/Baguettotron>`__ |
  `GGUF <https://huggingface.co/PleIAs/Baguettotron-GGUF>`__
- **Monad 56.7M** (November 2025): ``56M`` (64-layer) reasoning model trained from scratch on SYNTH with a custom English tokenizer that cuts token embeddings from 20M to under 2M parameters.
  `Hugging Face <https://huggingface.co/PleIAs/Monad>`__


2. Pleias-RAG & Pleias-SLM-RAG Grounded Retrieval Reasoning Models
------------------------------------------------------------------

**Released:** April 2025 - July 2026 |
`Pleias-RAG collection <https://huggingface.co/collections/PleIAs/pleias-rag>`__ |
`Paper <https://arxiv.org/abs/2504.18225>`__

Open-weight small reasoning models for grounded RAG, source criticism, query routing, and verbatim inline citation generation.

- **Pleias-SLM-RAG** (July 2026): Small specialized grounded RAG and citation model with native ``GGUF`` weights and an on-device RAG server for local and edge deployment.
  `Hugging Face <https://huggingface.co/PleIAs/Pleias-SLM-RAG>`__
- **Pleias-RAG-1B** (April 2025): ``1.2B`` Small Reasoning Model for multi-source RAG, search summarization, and literal quote attribution, covering major European languages.
  `Hugging Face <https://huggingface.co/PleIAs/Pleias-RAG-1B>`__ |
  `GGUF <https://huggingface.co/PleIAs/Pleias-RAG-1B-gguf>`__
- **Pleias-RAG-350M** (April 2025): ``350M`` compact RAG reasoning model for constrained CPU and mobile environments.
  `Hugging Face <https://huggingface.co/PleIAs/Pleias-RAG-350M>`__ |
  `GGUF <https://huggingface.co/PleIAs/Pleias-RAG-350M-gguf>`__


3. Pleias 1.0 Common Corpus Foundation & First-Gen RAG Models
-------------------------------------------------------------

**Released:** December 2024 - 2025

First-generation foundation models pre-trained from scratch exclusively on public-domain and permissively licensed text from ``Common Corpus`` (about 2T tokens) across major European languages, designed to be compatible with EU AI Act requirements.

- **Pleias 1.0 base previews** (``Pleias-3b-Preview``, ``Pleias-1.2b-Preview``, ``Pleias-350m-Preview``): ``3B``, ``1.2B``, and ``350M`` multilingual transformer base models.
  `Hugging Face models <https://huggingface.co/models?search=PleIAs/Pleias-3b-Preview>`__
- **Pleias-Nano & Pleias-Pico** (``1.2B`` and ``350M``): First-generation continuous-pretrain RAG models with standardized 16-character source citation hashes.
  `Hugging Face organization <https://huggingface.co/PleIAs>`__


4. Multilingual Identification, Retrieval & Safety Classifiers
--------------------------------------------------------------

**License:** Apache 2.0 |
`CommonLingua collection <https://huggingface.co/PleIAs/collections>`__

Open-source corpus curation, language identification, toxicity filtering, and dense retrieval models.

- **CommonLingua** (April 2026): ``2M``-parameter tokenizer-free byte-level Conv1D + RoPE attention classifier identifying 334 languages across Latin, Arabic, Ethiopic, N'Ko, and Tifinagh scripts.
  `Hugging Face collections <https://huggingface.co/PleIAs/collections>`__
- **Celadon** (2024 - 2025): ``DeBERTa-v3-small`` (``~0.1B``) toxicity and content-safety classifier trained on 2M annotated samples from ``Toxic Commons``.
  `Hugging Face <https://huggingface.co/PleIAs/celadon>`__
- **ksante-colbert-small** (May 2025): ``33.4M`` ColBERT late-interaction retrieval and reranking model.
  `Hugging Face organization <https://huggingface.co/PleIAs>`__


5. Bad Data Toolbox: Document Processing, OCR Correction & Metadata Extraction
------------------------------------------------------------------------------

**Released:** 2024 - 2025 |
`Common Artifacts collection <https://huggingface.co/collections/PleIAs/common-artifacts>`__

Open-source models for repairing, segmenting, and structuring noisy digitized archives and broken PDFs.

- **OCRonos & OCRonos-Vintage** (``OCRonos`` ``8B``, ``OCRonos-Vintage`` ``124M``, ``OCRerrcr`` ``0.4B``): Post-OCR error correction and token-level OCR error detection trained on cultural heritage archives.
  `OCRonos-Vintage <https://huggingface.co/PleIAs/OCRonos-Vintage>`__
- **Segmentext** (``0.3B``): Semantic text-segmentation token classifier for splitting concatenated document scans without visual layout cues.
  `Hugging Face organization <https://huggingface.co/PleIAs>`__
- **BibTexer & Topical** (``0.3B``, ``60.5M``): Bibliographic reference extraction ("reversed-Zotero") and topic classification models.
  `Hugging Face organization <https://huggingface.co/PleIAs>`__
   