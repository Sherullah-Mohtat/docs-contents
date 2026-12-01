============
Sarvam AI
============

Open-weight Indic language and speech-text models from Sarvam AI, listed newest first. Proprietary API-only models such as ``Sarvam Prism``, ``Sarvam 105B Conversations``, ``Sarvam Vision`` / ``2.1``, ``Saaras`` v3 / v4, ``Bulbul`` v3 / v4 Flash, and ``Mayura`` are excluded.

- Hugging Face organization: https://huggingface.co/sarvamai
- Sovereign models collection: https://huggingface.co/collections/sarvamai/sovereign-models
- Release blog: https://www.sarvam.ai/blogs/sarvam-30b-105b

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
     - Sarvam-105B & Sarvam-30B
     - March - November 2026
     - Sovereign MoE reasoning models
   * - 2
     - Sarvam-M & Sarvam-Translate
     - 2025
     - Hybrid reasoning and Indic document translation
   * - 3
     - Shuka v1
     - March 2025
     - Audio-text conversational model
   * - 4
     - Sarvam-1, Sarvam-2B & OpenHathi
     - 2023 - 2024
     - Early Indic foundation models


1. Sarvam-105B & Sarvam-30B Sovereign MoE Reasoning Models
----------------------------------------------------------

**Released:** March - November 2026 | **License:** Apache 2.0 |
`Collection <https://huggingface.co/collections/sarvamai/sovereign-models>`__ |
`Blog <https://www.sarvam.ai/blogs/sarvam-30b-105b>`__

Flagship open-source Mixture-of-Experts (MoE) language models trained from scratch in India with Multi-Head Latent Attention (MLA), covering 22 Indian languages and English. Each model has 128 experts with one shared expert and auxiliary-loss-free router balancing.

- **Sarvam-105B-1711** (November 2026): Upgraded ``105B`` MoE checkpoint with single-96GB-GPU offline deployment support and refined reasoning and config updates.
  `Hugging Face organization <https://huggingface.co/sarvamai>`__
- **Sarvam-105B** (March 2026): ``105B`` total / ``10.3B`` active MoE with a ``128K`` context, built for complex reasoning, agentic tasks, math, coding, and enterprise Indic workflows.
  `sarvam-105b <https://huggingface.co/sarvamai/sarvam-105b>`__ |
  `GGUF <https://huggingface.co/sarvamai/sarvam-105b-gguf>`__ |
  `FP8 <https://huggingface.co/sarvamai/sarvam-105b-fp8>`__
- **Sarvam-30B** (March 2026): ``30B`` total / ``2.4B`` active (non-embedding) high-throughput MoE with a ``32K`` context, built for resource-constrained deployment with fewer layers and grouped KV attention. It can handle multilingual voice calls with tool calling.
  `sarvam-30b <https://huggingface.co/sarvamai/sarvam-30b>`__ |
  `GGUF <https://huggingface.co/sarvamai/sarvam-30b-gguf>`__


2. Sarvam-M Hybrid Reasoning & Sarvam-Translate Models
------------------------------------------------------

**Released:** 2025 | `Sarvam-M collection <https://huggingface.co/collections/sarvamai/sarvam-m>`__

Open-weight multilingual post-trained models for toggleable thinking and non-thinking reasoning and for document-level Indic translation.

- **Sarvam-M** (May 2025): ``24B`` multilingual hybrid-reasoning model built on ``Mistral-Small-3.1-24B-Base-2503`` with ``think`` and ``non-think`` modes across Indic scripts and romanized Indian languages.
  `sarvam-m <https://huggingface.co/sarvamai/sarvam-m>`__ |
  `GGUF <https://huggingface.co/sarvamai/sarvam-m-gguf>`__ |
  `Q8 GGUF <https://huggingface.co/sarvamai/sarvam-m-q8-gguf>`__
- **Sarvam-Translate** (2025): ``4B`` document-level translation model built on ``Gemma-3-4B-IT`` with AI4Bharat, supporting bidirectional translation between English and 22 Indian languages.
  `Hugging Face <https://huggingface.co/sarvamai/sarvam-translate>`__


3. Shuka v1 Audio-Text Multimodal Models
----------------------------------------

**Released:** March 2025

Open-weight speech-to-text conversational model combining Sarvam's audio encoder with an open LLM backbone.

- **Shuka v1**: ``9B`` audio-text-to-text model pairing the ``Saaras v1`` Indic audio encoder with ``Meta-Llama-3-8B-Instruct`` for native Indic spoken dialogue.
  `shuka_v1 <https://huggingface.co/sarvamai/shuka_v1>`__ |
  `shuka-1 <https://huggingface.co/sarvamai/shuka-1>`__


4. Sarvam-1, Sarvam-2B & OpenHathi Foundation Base Models
---------------------------------------------------------

**Released:** 2023 - 2024

Early open-source Indic foundation language models, pre-trained from scratch or continually pre-trained, for 10+ Indian languages.

- **Sarvam-1** (October - November 2024): ``2B`` (``2.5B`` to ``3B`` with embeddings) model pre-trained from scratch on 4T tokens (2T Indic, 2T English) with a fertility-optimized 68K Indic vocabulary across 10 Indic languages.
  `sarvam-1 <https://huggingface.co/sarvamai/sarvam-1>`__ |
  `sarvam-1-v0.5 <https://huggingface.co/sarvamai/sarvam-1-v0.5>`__
- **Sarvam-2B-v0.5 & Sarvam-0.5** (August 2024): Early 2T-token pre-training checkpoints of the ``2B`` Indic foundation family.
  `sarvam-2b-v0.5 <https://huggingface.co/sarvamai/sarvam-2b-v0.5>`__ |
  `sarvam-0.5 <https://huggingface.co/sarvamai/sarvam-0.5>`__
- **OpenHathi-7B-Hi-v0.1-Base** (December 2023): First open-weight ``7B`` Hindi-English-Hinglish base model, built on ``Llama-2-7B``.
  `Hugging Face <https://huggingface.co/sarvamai/OpenHathi-7B-Hi-v0.1-Base>`__
   