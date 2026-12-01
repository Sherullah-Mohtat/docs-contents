=========================
ServiceNow / BigCode
=========================

Open-weight models from ServiceNow's Language Models Lab (SLAM) and the BigCode collaboration, listed by model family. Proprietary platform-only Now Assist and Raptor models are excluded.

- Hugging Face (ServiceNow): https://huggingface.co/ServiceNow-AI
- Hugging Face (BigCode): https://huggingface.co/bigcode
- GitHub (BigCode): https://github.com/bigcode-project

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
     - Apriel
     - 2025 - Oct 2026
     - Enterprise reasoning, multimodal, hybrid, and voice models
   * - 2
     - StarCoder2
     - 2024
     - Second-generation open code models
   * - 3
     - StarCoder, StarCoderBase & StarCoderPlus
     - 2023
     - First-generation open code models
   * - 4
     - SantaCoder, OctoPack & StarPII
     - 2023
     - Compact code models, instruction tuning, PII detection


1. Apriel Multimodal, Reasoning & Hybrid Enterprise Models
----------------------------------------------------------

**Released:** 2025 - October 2026 | **License:** MIT / Apache 2.0

Open-weight enterprise reasoning, multimodal vision-language, voice, and hybrid Transformer-SSM models from ServiceNow's SLAM lab.

- **Apriel-1.6-15b-Thinker & Apriel-1.5-15b-Thinker** (October - December 2025): ``15B`` multimodal image-text-to-text reasoning models for enterprise logic, math, coding, and function calling. Apriel-1.6 (December 9, 2025) cuts reasoning token usage by more than 30% against 1.5.
  `1.6 <https://huggingface.co/ServiceNow-AI/Apriel-1.6-15b-Thinker>`__ |
  `1.6 GGUF <https://huggingface.co/ServiceNow-AI/Apriel-1.6-15b-Thinker-GGUF>`__ |
  `1.5 <https://huggingface.co/ServiceNow-AI/Apriel-1.5-15b-Thinker>`__ |
  `1.6 blog <https://huggingface.co/blog/ServiceNow-AI/apriel-1p6-15b-thinker>`__
- **SuperApriel-15B-Instruct & SuperApriel-15B-Base** (April 2026): ``15B`` 48-layer token-mixer supernet combining Full Attention, Sliding Window Attention, Gated DeltaNet, and Kimi Delta Attention, with 8 Pareto-optimal runtime presets (up to ``10.7x`` decode throughput at ``32K`` context, ``262K`` max context).
  `Hugging Face organization <https://huggingface.co/ServiceNow-AI>`__
- **Apriel-H1 hybrid Attention-Mamba series** (November 2025): ``15B`` hybrid Transformer-Mamba reasoning models distilled from ``Apriel-Nemotron-15b-Thinker`` by replacing less critical attention layers with Mamba blocks. Over ``2x`` throughput in vLLM, with ``H-30`` and ``H-40`` variants.
  `H1-15b-Thinker-SFT <https://huggingface.co/ServiceNow-AI/Apriel-H1-15b-Thinker-SFT>`__
- **Apriel-Voice-27B-preview** (October 2026): ``27B`` audio-text-to-text speech understanding and spoken dialogue model.
  `Hugging Face organization <https://huggingface.co/ServiceNow-AI>`__
- **Apriel-Nemotron-15b-Thinker & Apriel-5B series** (2025): Foundational ``5B`` decoder-only transformers (``4.5T`` tokens) and ``15B`` RL-enhanced text reasoning checkpoints.
  `Apriel-Nemotron-15b-Thinker <https://huggingface.co/ServiceNow-AI/Apriel-Nemotron-15b-Thinker>`__ |
  `Apriel-5B-Base <https://huggingface.co/ServiceNow-AI/Apriel-5B-Base>`__ |
  `Apriel-5B-Instruct <https://huggingface.co/ServiceNow-AI/Apriel-5B-Instruct>`__


2. StarCoder2 Open Code Foundation & Self-Aligned Models (BigCode)
------------------------------------------------------------------

**Released:** 2024 | **License:** BigCode OpenRAIL-M v1 |
`GitHub <https://github.com/bigcode-project/starcoder2>`__

Second-generation open code LLMs trained on ``The Stack v2`` with full Software Heritage lineage, co-led by ServiceNow Research, Hugging Face, and NVIDIA.

- **StarCoder2 base series** (February 2024): ``3B`` (ServiceNow, 17 languages, ``3T+`` tokens), ``7B`` (Hugging Face, 17 languages, ``3.5T+`` tokens), and ``15B`` (NVIDIA, ``619`` programming languages, ``4T+`` tokens), with ``16K`` context and Fill-in-the-Middle (FIM).
  `3b <https://huggingface.co/bigcode/starcoder2-3b>`__ |
  `7b <https://huggingface.co/bigcode/starcoder2-7b>`__ |
  `15b <https://huggingface.co/bigcode/starcoder2-15b>`__
- **StarCoder2-15B-Instruct-v0.1**: ``16B`` instruction-tuned code LLM trained with a transparent permissive self-alignment pipeline, without distillation from closed models.
  `Hugging Face <https://huggingface.co/bigcode/starcoder2-15b-instruct-v0.1>`__


3. StarCoder, StarCoderBase & StarCoderPlus Code Models (BigCode)
-----------------------------------------------------------------

**Released:** 2023 | **License:** BigCode OpenRAIL-M v1 |
`GitHub <https://github.com/bigcode-project/starcoder>`__

First-generation open code generation models trained on permissively licensed source code from ``The Stack``.

- **StarCoder & StarCoderPlus** (May - August 2023): ``15.5B`` Python-specialized code model (``StarCoder``) and ``15.5B`` extended code and English web text checkpoint (``StarCoderPlus``), with ``8K`` context and Multi-Query Attention.
  `StarCoder <https://huggingface.co/bigcode/starcoder>`__ |
  `StarCoderPlus <https://huggingface.co/bigcode/starcoderplus>`__
- **StarCoderBase family** (``starcoderbase`` ``15.5B``, ``7b``, ``3b``, ``1b``, ``tiny_starcoder_py`` ``164M``): Multi-scale base code models trained across 80+ programming languages, plus ``Astraios`` parameter-efficient fine-tuned variants (``astraios-1b-fft`` and LoRA / IA3 checkpoints).
  `starcoderbase <https://huggingface.co/bigcode/starcoderbase>`__ |
  `Astraios models <https://huggingface.co/models?search=bigcode/astraios>`__


4. SantaCoder, OctoCoder, OctoGeeX & PII Detection Models (BigCode)
-------------------------------------------------------------------

**Released:** 2023

Specialized code models, commit-instruction tuned checkpoints, and training-data governance classifiers.

- **SantaCoder series** (``santacoder`` ``1.1B``, ``santacoderpack``, ``santacoder-ldf``, ``santacoder-cf``, ``gpt_bigcode-santacoder``): Compact ``1.1B`` multi-query attention code models trained on Python, Java, and JavaScript.
  `santacoder <https://huggingface.co/bigcode/santacoder>`__
- **OctoPack instruction-tuned models** (August 2023): ``octocoder`` (``16B``, from ``StarCoder``) and ``octogeex`` (``6B``, from ``CodeGeeX2``), tuned on ``CommitPackFT`` and ``OASST`` for code editing, explanation, and synthesis.
  `octocoder <https://huggingface.co/bigcode/octocoder>`__ |
  `octogeex <https://huggingface.co/bigcode/octogeex>`__ |
  `GitHub <https://github.com/bigcode-project/octopack>`__
- **StarPII** (July 2023): Token-classification PII detection model used to redact credentials and personal data across ``The Stack``.
  `Hugging Face <https://huggingface.co/bigcode/starpii>`__
   