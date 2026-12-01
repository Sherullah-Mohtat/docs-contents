=================================
Technology Innovation Institute
=================================

Open-weight Falcon models and datasets from the Technology Innovation Institute (TII, Abu Dhabi), listed by model family.

- Hugging Face organization: https://huggingface.co/tiiuae
- GitHub organization: https://github.com/tiiuae
- Falcon site: https://falconllm.tii.ae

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
     - Falcon-H1, H1R & H1-Tiny
     - 2025 - 2026
     - Hybrid Transformer-Mamba2 language and reasoning models
   * - 2
     - Falcon 3, Falcon-E & Falcon Mamba
     - 2024 - 2025
     - Small dense models, 1.58-bit edge models, pure SSMs
   * - 3
     - Multimodal Vision, OCR & Speech
     - 2024 - 2026
     - Perception, OCR, vision encoders, ASR
   * - 4
     - Falcon Arabic & Dialectal
     - 2025 - 2026
     - Arabic and Emirati language models
   * - 5
     - Falcon 180B, 40B, 7B & 1.3B
     - 2023
     - First-generation foundation models


1. Falcon-H1, Falcon-H1R & Falcon-H1-Tiny Hybrid Architecture Series
--------------------------------------------------------------------

**Released:** 2025 - 2026 | **License:** Falcon-LLM License / Apache 2.0

Open-weight hybrid-head language models combining Transformer attention with Mamba2 state-space layers for long-context efficiency up to ``256K`` tokens. TII releases its Falcon foundation models openly and does not maintain closed LLM tiers.

- **Falcon-H1 Base & Instruct series** (May - July 2025): ``34B``, ``7B``, ``3B``, ``1.5B-Deep``, ``1.5B``, and ``0.5B``, each in Base and Instruct, with ``256K`` context.
  `Collection <https://huggingface.co/collections/tiiuae/falcon-h1>`__ |
  `GitHub <https://github.com/tiiuae/Falcon-H1>`__
- **Falcon-H1R-7B** (January 2026): ``7B`` (``8B`` in the file listing) reasoning model built on ``Falcon-H1-7B-Base`` through cold-start supervised fine-tuning on long reasoning traces and RL with GRPO, for math, coding, logic, and instruction following.
  `Collection <https://huggingface.co/collections/tiiuae/falcon-h1r>`__ |
  `Falcon-H1R-7B <https://huggingface.co/tiiuae/Falcon-H1R-7B>`__ |
  `GGUF <https://huggingface.co/tiiuae/Falcon-H1R-7B-GGUF>`__ |
  `Paper <https://huggingface.co/papers/2601.02346>`__
- **Falcon-H1-Tiny & Falcon-H1-Tiny-R series** (January - February 2026): ``90M`` to ``0.6B`` hybrid reasoning, coding, tool-calling, and multilingual checkpoints (``Falcon-H1-Tiny-R-0.6B``, ``Falcon-H1-Tiny-R-90M``, ``-90M-Base`` / ``Instruct``, ``-Multilingual-100M``, ``-Coder-90M``, ``-Tool-Calling-90M``).
  `Collection <https://huggingface.co/collections/tiiuae/falcon-h1-tiny>`__


2. Falcon 3, Falcon-E (1.58-bit Edge) & Falcon Mamba Series
-----------------------------------------------------------

**Released:** 2024 - 2025

Small-to-medium language models, native 1.58-bit ternary edge models, and pure State Space Language Models (SSLMs).

- **Falcon 3 family** (December 2024): ``10B``, ``7B``, ``3B``, and ``1B`` in Base, Instruct, GGUF, GPTQ, AWQ, and 1.58-bit variants. Science-, math-, and code-focused dense transformers (``32K`` context for ``3B`` to ``10B``, ``8K`` for ``1B``).
  `Collection <https://huggingface.co/collections/tiiuae/falcon3>`__
- **Falcon3-Mamba-7B & Falcon Mamba 7B** (August - December 2024): Pure attention-free Mamba SSMs with linear-time long-context inference.
  `FalconMamba collection <https://huggingface.co/collections/tiiuae/falconmamba-7b>`__
- **Falcon-E 1.58-bit Edge series** (May 2025): Native 1.58-bit ternary-weight models for fast CPU and edge deployment.
  `Collection <https://huggingface.co/collections/tiiuae/falcon-edge-series>`__ |
  `E-3B-Base <https://huggingface.co/tiiuae/Falcon-E-3B-Base>`__ |
  `E-3B-Instruct <https://huggingface.co/tiiuae/Falcon-E-3B-Instruct>`__ |
  `E-1B-Base <https://huggingface.co/tiiuae/Falcon-E-1B-Base>`__ |
  `E-1B-Instruct <https://huggingface.co/tiiuae/Falcon-E-1B-Instruct>`__


3. Falcon Multimodal Vision, OCR & Speech Models
------------------------------------------------

**Released:** 2024 - 2026

Early-fusion multimodal transformers, perception and segmentation models, document OCR models, vision encoders, and speech recognition.

- **Falcon Perception & Falcon-OCR** (March - October 2026): Early-fusion dense autoregressive models for prompt-driven object detection and segmentation (``Falcon-Perception`` ``0.6B`` and ``Falcon-Perception-300M``) and OCR (``Falcon-OCR`` ``0.3B``).
  `Collection <https://huggingface.co/collections/tiiuae/falcon-perception>`__ |
  `Falcon-Perception <https://huggingface.co/tiiuae/Falcon-Perception>`__ |
  `300M <https://huggingface.co/tiiuae/Falcon-Perception-300M>`__ |
  `Falcon-OCR <https://huggingface.co/tiiuae/Falcon-OCR>`__ |
  `Paper <https://huggingface.co/papers/2603.27365>`__
- **SigLino vision encoders** (April 2026): Dense and MoE vision foundation encoders distilled from SigLIP2 and DINOv3 (``siglino-0.6B``, ``-70M``, ``-30M``, ``-moe-0.3-0.6B``, ``-moe-0.15-0.6B``).
  `Collection <https://huggingface.co/collections/tiiuae/siglino>`__
- **Falcon 2 11B & Falcon 2 11B VLM** (May 2024): Multilingual ``11B`` dense language model and multimodal vision-to-language checkpoint.
  `Collection <https://huggingface.co/collections/tiiuae/falcon2>`__ |
  `falcon-11B <https://huggingface.co/tiiuae/falcon-11B>`__ |
  `falcon-11B-vlm <https://huggingface.co/tiiuae/falcon-11B-vlm>`__
- **Falcon ASR** (2026): Open-weight speech recognition model for Emirati and Arabic and multilingual voice services.
  `Falcon site <https://falconllm.tii.ae>`__


4. Falcon Arabic & Dialectal Language Models
--------------------------------------------

**Released:** 2025 - 2026 | `Falcon-Arabic collection <https://huggingface.co/collections/tiiuae/falcon-arabic>`__

Open-weight Arabic foundation and regional dialect models for Modern Standard Arabic and Gulf / Emirati dialects.

- **Falcon-H1-Arabic & Falcon-Emirati** (January - October 2026): Hybrid-architecture Arabic foundation models and ``Falcon-Emirati`` (``7B``), built for Emirati vocabulary, expressions, and cultural context.
  `Falcon site <https://falconllm.tii.ae>`__
- **Falcon-Arabic** (``7B``, May 2025): Modern Standard Arabic and multi-dialect model built on ``Falcon3-7B``.
  `Collection <https://huggingface.co/collections/tiiuae/falcon-arabic>`__


5. Falcon 180B, 40B, 7B & 1.3B Foundational Models
--------------------------------------------------

**Released:** 2023 | `Falcon collection <https://huggingface.co/collections/tiiuae/falcon>`__ |
`RefinedWeb <https://huggingface.co/collections/tiiuae/refinedweb>`__

First-generation decoder-only causal language models trained on the ``RefinedWeb`` corpus with Multi-Query Attention. ``40B``, ``7B``, and ``1B`` are Apache 2.0, and ``180B`` is under the TII Falcon License.

- **Falcon-180B & Falcon-180B-Chat** (September 2023): Flagship ``180B`` dense model trained on ``3.5T`` tokens of ``RefinedWeb``.
  `falcon-180B <https://huggingface.co/tiiuae/falcon-180B>`__ |
  `chat <https://huggingface.co/tiiuae/falcon-180B-chat>`__
- **Falcon-40B, Falcon-7B & Falcon-1B** (March - May 2023): Pioneering base and instruction-tuned checkpoints, plus ``falcon-rw-7b`` and ``falcon-rw-1b``.
  `falcon-40b <https://huggingface.co/tiiuae/falcon-40b>`__ |
  `falcon-7b <https://huggingface.co/tiiuae/falcon-7b>`__ |
  `falcon-rw-1b <https://huggingface.co/tiiuae/falcon-rw-1b>`__
   