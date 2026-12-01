==========
Reka AI
==========

Open-weight models and tooling from Reka AI, listed newest first. Closed API-only models such as ``Reka Core``, ``Reka Flash`` v1 / v2, ``Reka Spark``, ``Reka Rho-1``, and the ``Reka EdgeQ`` on-device proprietary runtime are excluded.

- Hugging Face organization: https://huggingface.co/RekaAI
- GitHub organization: https://github.com/reka-ai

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
     - Reka Flash 3 & 3.1
     - Mar - Jul 2025
     - 21B open-weight reasoning models
   * - 2
     - Reka Edge
     - March 2026
     - Compact 7B vision-language model
   * - 3
     - Inverse Dynamics Models
     - October 2026
     - Camera-motion prediction for world models
   * - 4
     - Tooling & Evaluation
     - Various
     - Quantization, serving, and benchmarks


1. Reka Flash 3 & 3.1 Open-Weight Reasoning Models
--------------------------------------------------

**Released:** March - July 2025 | **License:** Apache 2.0

Open-weight ``21B`` text reasoning models with Llama-compatible weights, for general reasoning, coding, and configurable test-time compute (budget forcing via ``<reasoning>`` tags).

- **Reka Flash 3.1** (July 10, 2025): Reinforcement-learning-enhanced update of Reka Flash 3 with improved coding (+10 points on LiveCodeBench v5), STEM, and instruction following. Intended as a base model for agentic fine-tuning. A multimodal version powers Reka Research and Reka Vision.
  `Hugging Face <https://huggingface.co/RekaAI/reka-flash-3.1>`__ |
  `Release post <https://reka.ai/news/reka-flash-3-1-and-reka-quant>`__
- **Reka Flash 3.1 RekaQuant** (July 9, 2025): ``3.5-bit`` (``Q3_K_S``, ``GGUF``) quantized checkpoint compressed with RekaQuant calibrated error reduction and online self-distillation for local deployment.
  `Hugging Face <https://huggingface.co/RekaAI/reka-flash-3.1-rekaquant-q3_k_s>`__
- **Reka Flash 3** (March 2025): Foundational ``21B`` reasoning checkpoint with test-time budget forcing and a ``64K`` context.
  `Hugging Face <https://huggingface.co/RekaAI/reka-flash-3>`__


2. Reka Edge Multimodal Vision-Language Models
----------------------------------------------

**Released:** 2026 | **License:** Reka Edge Business Source License (free commercial use under $1M ARR, converting to Apache 2.0)

Open-weight compact multimodal vision-language model pairing a ``657M`` ConvNeXt V2 visual encoder with a ``6.4B`` language transformer (``7.1B`` total, ``16K`` context) for image understanding, video analysis, object grounding, and agentic tool use.

- **Reka Edge** (``reka-edge-2603``, March 2026): ``7B`` model accepting image or video plus text and generating text, optimized for token efficiency, video QA, and RefCOCO grounding. Runs through Hugging Face ``Transformers``, ``llama.cpp``, ``Ollama``, and ``vLLM``.
  `Hugging Face <https://huggingface.co/RekaAI/reka-edge-2603>`__


3. Reka Inverse Dynamics Models for Physical AI & World Models
--------------------------------------------------------------

**Released:** October 2026 | **License:** Apache 2.0

Open-source action and camera-motion prediction models trained on gameplay video renders to label camera trajectories (``W/A/S/D/Shift`` keys, ``yaw``, and ``pitch``) for interactive world models.

- **Reka Inverse Dynamics Model - Flow** (``flow/``): ``1.80M``-parameter ``FlowTransformer`` paired with frozen ``RAFT-small`` optical flow (``2.79M`` total), predicting camera movement across 17-frame windows with strong generalization to real-world walking videos.
  `Hugging Face organization <https://huggingface.co/RekaAI>`__
- **Reka Inverse Dynamics Model - Pixel** (``pixel/``): ``9.84M``-parameter frame-level checkpoint predicting per-frame camera motion directly from raw video.
  `Hugging Face organization <https://huggingface.co/RekaAI>`__


4. Open-Source Quantization, Inference & Evaluation Tooling
-----------------------------------------------------------

Open-source libraries, quantization toolkits, and multimodal evaluation suites maintained on GitHub under ``reka-ai``.

- **RekaQuant**: Quantization library using calibrated error reduction and online self-distillation.
  `GitHub <https://github.com/reka-ai/rekaquant>`__
- **vLLM-Reka & VibeEval**: ``vLLM`` serving plugin for Reka architectures and the ``VibeEval`` multimodal evaluation framework.
  `vllm-reka <https://github.com/reka-ai/vllm-reka>`__ |
  `reka-vibe-eval <https://github.com/reka-ai/reka-vibe-eval>`__ |
  `VibeEval dataset <https://huggingface.co/datasets/RekaAI/VibeEval>`__
   
   