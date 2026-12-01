==================
LG AI Research
==================

Open-weight EXAONE and K-EXAONE models from LG AI Research, listed by model family.

- Hugging Face organization: https://huggingface.co/LGAI-EXAONE
- GitHub organization: https://github.com/LG-AI-EXAONE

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
     - K-EXAONE, EXAONE 4.0 & Deep
     - Mar 2025 - Jul 2026
     - Frontier MoE, hybrid reasoning, and reasoning-specialized models
   * - 2
     - EXAONE 4.5
     - April 2026
     - First open-weight vision-language model
   * - 3
     - EXAONE 3.5 & 3.0
     - Aug - Dec 2024
     - Bilingual Korean-English enterprise models
   * - 4
     - Domain-Specific & Scientific
     - Various
     - Financial forecasting and pathology


1. Frontier & Hybrid Reasoning LLMs (K-EXAONE, EXAONE 4.0, EXAONE Deep)
-----------------------------------------------------------------------

**Released:** March 2025 - July 2026

Frontier-scale agentic workflows, step-by-step logical, mathematical, and coding reasoning, tool calling, and hybrid reasoning/non-reasoning execution across Korean, English, and multilingual tasks.

- **K-EXAONE 2.0** (July 31, 2026, Apache 2.0): ``750B-A37B`` MoE (``37B`` active per token) with a ``262K`` context window, thinking mode, long-context retrieval, and agentic tool use. Includes ``FP8`` and ``NVFP4`` variants.
  `GitHub <https://github.com/LG-AI-EXAONE/K-EXAONE-2.0>`__ |
  `Collection <https://huggingface.co/collections/LGAI-EXAONE/k-exaone-20>`__ |
  `750B-A37B <https://huggingface.co/LGAI-EXAONE/K-EXAONE-2.0-750B-A37B>`__ |
  `FP8 <https://huggingface.co/LGAI-EXAONE/K-EXAONE-2.0-750B-A37B-FP8>`__ |
  `NVFP4 <https://huggingface.co/LGAI-EXAONE/K-EXAONE-2.0-750B-A37B-NVFP4>`__
- **K-EXAONE 2.5** (``524,288``-token context): Agentic reasoning and coding model highlighted for SaaS tool automation, workplace agents, web search, and software engineering tasks.
  `Hugging Face organization <https://huggingface.co/LGAI-EXAONE>`__
- **K-EXAONE** (December 31, 2025): ``236B-A23B`` MoE (``23B`` active), plus ``NVFP4A16`` quantized variants.
  `Collection <https://huggingface.co/collections/LGAI-EXAONE/k-exaone>`__
- **EXAONE 4.0 & 4.0.1** (July 15, 2025): ``1.2B`` and ``32B`` dense models with ``131K`` context. Unified hybrid models that combine non-reasoning and reasoning modes with agentic tool calling across Korean, English, and Spanish. ``4.0.1`` addresses response safety.
  `Collection <https://huggingface.co/collections/LGAI-EXAONE/exaone-40>`__
- **EXAONE Deep** (March 18, 2025): ``2.4B``, ``7.8B``, and ``32B`` reasoning-specialized checkpoints for mathematics, science, and coding, including ``GGUF`` variants.
  `Collection <https://huggingface.co/collections/LGAI-EXAONE/exaone-deep>`__


2. Vision-Language Models (EXAONE 4.5)
--------------------------------------

**Released:** April 9, 2026 |
`GitHub <https://github.com/LG-AI-EXAONE/EXAONE-4.5>`__ |
`Collection <https://huggingface.co/collections/LGAI-EXAONE/exaone-45>`__

Multimodal image and text understanding for industrial intelligence, visual inspection, technical diagrams, and engineering/operational diagnostics.

- **EXAONE-4.5-33B**: LG AI Research's first open-weight vision-language model (``31.7B`` language model + ``1.29B`` vision encoder) for image-text-to-text workflows. ``FP8``, ``AWQ``, and ``GGUF`` variants are available.
  `33B <https://huggingface.co/LGAI-EXAONE/EXAONE-4.5-33B>`__ |
  `FP8 <https://huggingface.co/LGAI-EXAONE/EXAONE-4.5-33B-FP8>`__ |
  `AWQ <https://huggingface.co/LGAI-EXAONE/EXAONE-4.5-33B-AWQ>`__ |
  `GGUF <https://huggingface.co/LGAI-EXAONE/EXAONE-4.5-33B-GGUF>`__


3. Enterprise & Bilingual Foundation LLMs (EXAONE 3.5 & EXAONE 3.0)
-------------------------------------------------------------------

**Released:** August - December 2024

Bilingual (Korean and English) instruction following, enterprise productivity, RAG, and long-context text generation (``32K`` tokens on EXAONE 3.5).

- **EXAONE 3.5** (December 9, 2024): ``2.4B`` (ultra-lightweight edge), ``7.8B`` (mid-size), and ``32B`` (flagship) instruction-tuned models.
  `Collection <https://huggingface.co/collections/LGAI-EXAONE/exaone-35>`__
- **EXAONE 3.0** (August 7, 2024): ``7.8B`` instruction-tuned bilingual language model.
  `Collection <https://huggingface.co/collections/LGAI-EXAONE/exaone-30>`__


4. Domain-Specific & Scientific Models
--------------------------------------

Specialized forecasting and biomedical/pathology research.

- **EXAONE Forecast for Finance** (``EXAONE-Forecast-for-Finance-1.0``, ``202M`` parameters): Attention-free convolutional time-series foundation model (``512`` context, up to ``2048`` horizon, 21 quantile outputs) pretrained on financial data for point, IC, and portfolio forecasting.
  `Hugging Face organization <https://huggingface.co/LGAI-EXAONE>`__
- **EXAONE-Path** (``EXAONE-Path-2.0-rev-EGFR`` and the ``EXAONE-Path`` series): Pathology and biomedical model family.
  `Hugging Face organization <https://huggingface.co/LGAI-EXAONE>`__

------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   