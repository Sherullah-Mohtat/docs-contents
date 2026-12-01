=====
IBM
=====

Open-weight Granite models from IBM, listed by model family.

- Hugging Face organization: https://huggingface.co/ibm-granite
- Hugging Face collections: https://huggingface.co/ibm-granite/collections
- GitHub organization: https://github.com/ibm-granite
- Granite site: https://www.ibm.com/granite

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
     - Granite Language & Reasoning
     - 2024 - 2026
     - Enterprise text, reasoning, coding, tool calling, RAG
   * - 2
     - Granite Switch
     - October 2026
     - Single-checkpoint modular models with switchable adapters
   * - 3
     - Granite Vision & Document AI
     - 2024 - 2026
     - Documents, charts, and visual inputs
   * - 4
     - Granite Speech
     - 2026
     - Transcription, translation, edge speech
   * - 5
     - Granite Guardian
     - 2024 - 2026
     - Safety and guardrail models
   * - 6
     - Embedding & Time Series
     - 2024 - 2026
     - Semantic embeddings and forecasting


1. Granite Language & Reasoning Models
--------------------------------------

**License:** primarily Apache 2.0

Enterprise text generation, step-by-step reasoning, coding, tool calling, RAG, and multilingual workflows across edge, hybrid, and server scales.

- **Granite 4.2** (2026): Dense reasoning models in ``3B``, ``8B``, and ``30B`` with flexible thinking modes (full thinking, low-effort, non-thinking), reasoning-augmented tool calling, and ``128K`` to ``512K`` context windows. FP8 variants are also available.
  `Announcement <https://research.ibm.com/blog/introducing-granite-4-2>`__ |
  `granite-4.2-3b <https://huggingface.co/ibm-granite/granite-4.2-3b>`__ |
  `8b <https://huggingface.co/ibm-granite/granite-4.2-8b>`__ |
  `30b <https://huggingface.co/ibm-granite/granite-4.2-30b>`__
- **Granite 4.1**: ``3B``, ``8B``, and ``30B`` enterprise language models (``128K`` native context, extendable to ``512K``) for governed extraction, private RAG, and bounded tool workflows. Base and GGUF variants.
  `granite-4.1-3b <https://huggingface.co/ibm-granite/granite-4.1-3b>`__ |
  `8b <https://huggingface.co/ibm-granite/granite-4.1-8b>`__ |
  `30b <https://huggingface.co/ibm-granite/granite-4.1-30b>`__
- **Granite 4.0 & Hybrid**: Compact, micro, and hybrid-architecture checkpoints (``Granite-4.0-H-Small``, ``H-Tiny``, ``H-Micro``, ``granite-4.0-micro``, ``granite-4.0-1b``, ``granite-4.0-350m``, ``4.0-h-350m``, ``4.0-h-1b``) for low-latency and resource-constrained deployments.
  `Hugging Face collections <https://huggingface.co/ibm-granite/collections>`__
- **Granite 3.x** (``3.0``, ``3.1``, ``3.2``, ``3.3``): Dense (``2B``, ``8B``) and MoE (``3b-a800m``, ``1b-a400m``) base and instruct checkpoints.
  `Hugging Face models <https://huggingface.co/models?search=ibm-granite/granite-3>`__
- **Granite 2.0, 1.x & Granite Code**: Earlier enterprise language checkpoints (Granite 2.0 added broader multilingual support and RAG readiness) alongside code models such as ``granite-3b-code-base-2k`` and ``granite-8b-code-instruct-4k``.
  `Granite Code <https://huggingface.co/models?search=ibm-granite/granite-code>`__


2. Granite Switch Modular Models
--------------------------------

**Released:** October 2026 (4.1 on October 14, 4.1.1 on October 27) | **License:** Apache 2.0

Single-checkpoint modular enterprise models with built-in adapters that can be switched on per request, such as chat, ``guardian-core`` safety checks, and ``decision`` routing.

- **Granite Switch 4.1 / 4.1.1**: Built on Granite 4.1 (``128K`` context).
  `8B <https://huggingface.co/ibm-granite/granite-switch-4.1-8b>`__ |
  `30B <https://huggingface.co/ibm-granite/granite-switch-4.1-30b>`__ |
  `30B GGUF <https://huggingface.co/ibm-granite/granite-switch-4.1-30b-GGUF>`__


3. Granite Vision & Document AI Models
--------------------------------------

Understanding enterprise documents, tables, charts, forms, scanned pages, and visual inputs, plus structured document conversion.

- **Granite Vision**: Vision-language models for document, chart, and image analysis (``granite-vision-4.1-4b``, ``granite-4.0-3b-vision``, ``Granite Vision 3.2 2B``, ``granite-vision-3.1-2b-preview``).
  `Hugging Face models <https://huggingface.co/models?search=ibm-granite/granite-vision>`__
- **Granite Docling & SmolDocling**: Compact document conversion and multimodal document parsing.
  `granite-docling-258M <https://huggingface.co/ibm-granite/granite-docling-258M>`__


4. Granite Speech Models
------------------------

Low-latency speech transcription, translation, and edge speech processing across accents and noisy environments.

- **Granite Speech 5.0** (``Turbo CTC`` and ``Turbo CTC NC``, released with Granite 4.2): Non-autoregressive ASR models that trade some accuracy for throughput.
  `470m-turboctc <https://huggingface.co/ibm-granite/granite-speech-5.0-470m-turboctc>`__ |
  `470m-turboctc-nc <https://huggingface.co/ibm-granite/granite-speech-5.0-470m-turboctc-nc>`__
- **Granite Speech 4.1 & 4.0**: Compact edge and enterprise speech models (``granite-speech-4.1-2b-nar``, ``Granite 4.0 1B Speech``).
  `Hugging Face models <https://huggingface.co/models?search=ibm-granite/granite-speech>`__


5. Granite Guardian Safety & Guardrail Models
---------------------------------------------

Harm detection, content moderation, risk filtering, and compliance guardrails for enterprise inputs and outputs.

- **Granite Guardian**: Safety classification checkpoints across scales (``granite-guardian-4.1-8b``, ``granite-guardian-3.3-8b``, ``granite-guardian-3.2-5b``, ``granite-guardian-3.2-3b-a800m``).
  `Hugging Face models <https://huggingface.co/models?search=ibm-granite/granite-guardian>`__


6. Granite Embedding & Time Series Models
-----------------------------------------

Dense semantic embeddings for search, retrieval, and classification, and compact forecasting for enterprise numerical sequences.

- **Granite Embedding**: English and multilingual embedding models (``granite-embedding-311m-multilingual-r2``, ``granite-embedding-97m-multilingual-r2``, ``granite-embedding-english-r2``, ``granite-embedding-small-english-r2``), with ``32K`` context on multilingual R2.
  `Hugging Face models <https://huggingface.co/models?search=ibm-granite/granite-embedding>`__
- **Granite Time Series**: Compact multivariate and timescale-flexible forecasting models that run efficiently even on laptops.
  `GitHub (granite-tsfm) <https://github.com/ibm-granite/granite-tsfm>`__

-------------------------------------------------------------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   