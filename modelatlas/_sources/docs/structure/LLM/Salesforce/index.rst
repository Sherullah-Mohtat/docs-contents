============
Salesforce
============

Open-weight models and tooling from Salesforce AI Research, listed by model family. Proprietary Agentforce models such as ``xGen-Sales``, ``xGen-Code``, and commercial ``xLAM`` endpoints are excluded.

- Hugging Face organization: https://huggingface.co/Salesforce
- Hugging Face collections: https://huggingface.co/Salesforce/collections
- GitHub organization: https://github.com/SalesforceAIResearch (and https://github.com/salesforce)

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
     - xLAM
     - 2024 - 2025
     - Large Action Models for tool calling and agents
   * - 2
     - GUI, Localization & Reasoning
     - 2025
     - GUI grounding, issue localization, elastic reasoning
   * - 3
     - BLIP Family
     - 2022 - 2025
     - Vision-language understanding and unified generation
   * - 4
     - Moirai
     - 2024 - 2026
     - Time-series foundation models
   * - 5
     - XGen, CoDA, CodeGen & SFR
     - 2022 - 2025
     - Language, diffusion, code, and embedding models


1. xLAM Large Action & Agentic Tool-Calling Models
--------------------------------------------------

**Released:** 2024 - 2025 | **License:** CC BY-NC 4.0 |
`Hugging Face collection <https://huggingface.co/collections/Salesforce/xlam-models>`__ |
`GitHub <https://github.com/SalesforceAIResearch/xLAM>`__

Open-weight Large Action Models (LAMs) for multi-turn agentic conversations, JSON function calling, and API execution.

- **xLAM-2 multi-turn function calling series** (2025): ``Llama-xLAM-2-70b-fc-r``, ``xLAM-2-32b-fc-r``, ``Llama-xLAM-2-8b-fc-r``, ``xLAM-2-3b-fc-r``, and ``xLAM-2-1b-fc-r``, each with ``GGUF`` builds for the smaller sizes.
  `Hugging Face models <https://huggingface.co/models?search=Salesforce/xLAM-2>`__
- **xLAM v1 & v0.1 series** (2024): ``xLAM-8x22b-r`` (``141B`` MoE), ``xLAM-8x7b-r`` / ``xLAM-v0.1-r`` (``47B`` MoE), ``xLAM-7b-r`` and ``xLAM-7b-fc-r``, and ``xLAM-1b-fc-r``, with ``GGUF`` builds.
  `Hugging Face models <https://huggingface.co/models?search=Salesforce/xLAM>`__


2. GUI Grounding, Software Localization & Agentic Reasoning Models
------------------------------------------------------------------

**Released:** 2025

Open-weight models for visual GUI element grounding, test-time scaling agents, software issue localization, and budget-controlled reasoning.

- **GTA1** (``GTA1-32B``, ``GTA1-7B``, ``GTA1-7B-2507``): Vision-language GUI grounding and action agents trained with GRPO for OS and web navigation.
  `Hugging Face collections <https://huggingface.co/Salesforce/collections>`__
- **SweRank** (``SweRankEmbed-Small`` ``0.1B``, ``SweRankEmbed-Large`` ``7B``, ``SweRankLLM-Small`` ``8B``, ``SweRankLLM-Large`` ``33B``): Embedding retriever and LLM reranker framework for repository-level issue localization.
  `Hugging Face collections <https://huggingface.co/Salesforce/collections>`__
- **Elastic-Reasoning & FARE evaluators**: Chain-of-thought reasoning models with separate thinking and solution token budgets, and open multi-task LLM-as-a-judge evaluators.
  `Elastic-Reasoning collection <https://huggingface.co/collections/Salesforce/elastic-reasoning>`__ |
  `E1-Code-14B <https://huggingface.co/Salesforce/E1-Code-14B>`__ |
  `E1-AceReason-14B <https://huggingface.co/Salesforce/E1-AceReason-14B>`__ |
  `E1-Math-7B <https://huggingface.co/Salesforce/E1-Math-7B>`__ |
  `E1-Math-1.5B <https://huggingface.co/Salesforce/E1-Math-1.5B>`__


3. BLIP, BLIP-2, InstructBLIP & xGen-MM (BLIP-3) Multimodal Foundation Series
-----------------------------------------------------------------------------

**Released:** 2022 - 2025 | `GitHub (BLIP) <https://github.com/salesforce/BLIP>`__

Open-source vision-language understanding, image captioning, visual QA, and unified image-text generation models.

- **BLIP-3o-NEXT & BLIP-3o** (``BLIP3o-NEXT-GRPO-Geneval-3B``, ``BLIP3o-NEXT-GRPO-TexT-3B``, ``BLIP3o-NEXT-edit-VAE``): Unified multimodal generation and image-editing models.
  `Hugging Face collections <https://huggingface.co/Salesforce/collections>`__
- **xGen-MM / BLIP-3** (``xgen-mm-phi3-mini-instruct-r-v1.5`` ``4B``, ``-interleave-r-v1.5``, ``-dpo-r-v1.5``, ``-base-r-v1.5``): Open-weight large multimodal models for single-image, multi-image interleaved, and DPO safety-aligned workflows.
  `Hugging Face models <https://huggingface.co/models?search=Salesforce/xgen-mm>`__
- **BLIP, BLIP-2 & InstructBLIP families**: ``blip2-opt-2.7b``, ``blip2-opt-6.7b`` (plus ``coco``), ``blip2-flan-t5-xl`` and ``xxl`` (``Q-Former`` architecture), ``InstructBLIP`` checkpoints, and original ``BLIP`` captioning, ITM, and VQA models.
  `BLIP2 collection <https://huggingface.co/collections/Salesforce/blip2-models>`__ |
  `BLIP collection <https://huggingface.co/collections/Salesforce/blip-models>`__ |
  `InstructBLIP collection <https://huggingface.co/collections/Salesforce/instructblip-models>`__


4. Moirai Time-Series Foundation Models
---------------------------------------

**Released:** 2024 - 2026 | **License:** Apache 2.0 code (``uni2ts``), with model weights under CC BY-NC 4.0 for earlier versions |
`Collection <https://huggingface.co/collections/Salesforce/moirai-r-models>`__ |
`GitHub (uni2ts) <https://github.com/SalesforceAIResearch/uni2ts>`__

Open-source universal zero-shot time-series forecasting transformers.

- **Moirai 2.0 & Moirai-Agent**: Decoder-only universal time-series forecasting transformer with missing-value patch embeddings, and a ``3B`` agentic forecasting model. Both were updated in January 2026. Moirai 2.0 ranks first by MASE on the GIFT-Eval leaderboard among models without test-data leakage.
  `moirai-2.0-R-small <https://huggingface.co/Salesforce/moirai-2.0-R-small>`__ |
  `moirai-agent <https://huggingface.co/Salesforce/moirai-agent>`__
- **Moirai-MoE & Moirai 1.0 / 1.1 series**: Masked-encoder universal time-series transformers supporting arbitrary frequencies and variates (Moirai-MoE ``small`` ``0.1B`` and ``base`` ``0.9B``; Moirai 1.x ``small`` ``13.8M``, ``base`` ``91.4M``, ``large`` ``0.3B``).
  `moirai-moe-1.0-R-small <https://huggingface.co/Salesforce/moirai-moe-1.0-R-small>`__ |
  `moirai-moe-1.0-R-base <https://huggingface.co/Salesforce/moirai-moe-1.0-R-base>`__ |
  `moirai-1.1-R-large <https://huggingface.co/Salesforce/moirai-1.1-R-large>`__


5. XGen, CoDA Diffusion, CodeGen & SFR Retrieval/RAG Language Models
--------------------------------------------------------------------

Open-source foundation language models, diffusion text models, code generation checkpoints, and dense text embeddings.

- **CoDA diffusion language models** (``CoDA-v0-Base`` and ``CoDA-v0-Instruct``, ``2B``): Lightweight discrete diffusion-based language models.
  `Hugging Face collections <https://huggingface.co/Salesforce/collections>`__
- **XGen, SFR-RAG & FinDAP**: Long-context ``7B`` foundation models (``xgen-7b-8k-base``, ``xgen-7b-8k-inst``, ``xgen-7b-4k-base``), the contextually faithful ``SFR-RAG-9B``, and finance-adapted models.
  `FinDAP collection <https://huggingface.co/collections/Salesforce/findap>`__ |
  `Llama-Fin-8b <https://huggingface.co/Salesforce/Llama-Fin-8b>`__
- **SFR-Embedding series**: High-ranking MTEB and code-retrieval dense embedding models.
  `Collection <https://huggingface.co/collections/Salesforce/sfr-embedding-models>`__ |
  `SFR-Embedding-Mistral <https://huggingface.co/Salesforce/SFR-Embedding-Mistral>`__ |
  `SFR-Embedding-2_R <https://huggingface.co/Salesforce/SFR-Embedding-2_R>`__ |
  `Code-400M_R <https://huggingface.co/Salesforce/SFR-Embedding-Code-400M_R>`__ |
  `Code-2B_R <https://huggingface.co/Salesforce/SFR-Embedding-Code-2B_R>`__
- **CodeGen, CodeGen2 & CodeGen2.5** (``350M``, ``1B``, ``2B``, ``3.7B``, ``6B``, ``7B``, ``16B``; ``mono``, ``multi``, ``nl``, ``P``): Autoregressive code synthesis models (Apache 2.0 / BSD-3).
  `GitHub <https://github.com/salesforce/CodeGen>`__ |
  `Hugging Face models <https://huggingface.co/models?search=Salesforce/codegen>`__
   