============
Mistral AI
============

Open-weight models from Mistral AI, listed by model family. Proprietary API-only models such as ``Mistral Medium 3`` / ``3.1``, ``Codestral 25.01`` / ``25.08``, ``Magistral Medium``, ``Devstral Medium 1.0``, ``Ministral 3B 24.10``, and ``Voxtral Mini Transcribe V2`` / ``3`` are excluded.

- Hugging Face organization: https://huggingface.co/mistralai
- Hugging Face (experimental checkpoints): https://huggingface.co/mistral-labs
- GitHub organization: https://github.com/mistralai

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
     - Large, Medium, Small & NeMo
     - 2023 - Oct 2026
     - Frontier and generalist foundation models
   * - 2
     - Mixtral
     - 2023 - 2024
     - Sparse Mixture-of-Experts models
   * - 3
     - Ministral
     - 2024 - 2025
     - Edge and compact multimodal models
   * - 4
     - Magistral & Leanstral
     - 2025 - 2026
     - Reasoning and formal theorem proving
   * - 5
     - Devstral, Codestral & Mathstral
     - 2024 - 2025
     - Coding agents and STEM reasoning
   * - 6
     - Pixtral & Voxtral
     - 2024 - 2026
     - Vision, speech, and text-to-speech


1. Frontier & Generalist Foundation Models
------------------------------------------

**Released:** 2023 - October 2026

Open-weight general-purpose, reasoning, and natively multimodal MoE and dense models spanning frontier to mid-tier deployments.

- **Mistral Large 4** (October 29, 2026): ``1T`` total / ``49B`` active (``52B`` counting embeddings) granular MoE with 128 routed experts (4 active) plus 1 shared expert and a ``1M`` context window. Unifies instruction, reasoning, coding, and vision input across 160+ languages. License: Mistral Ecosystem Open-Weight License, a modified MIT license that requires a separate commercial license to run a model-as-a-service business.
  `FP8 <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B>`__ |
  `NVFP4 <https://huggingface.co/mistralai/Mistral-Large-4-1T-A52B-NVFP4>`__ |
  `Hugging Face blog <https://huggingface.co/blog/mistral-large4>`__
- **Mistral Large 3** (December 2025, Apache 2.0): ``675B`` total / ``41B`` active sparse multimodal MoE with a ``256K`` context window, including ``NVFP4`` and ``Eagle`` variants.
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Mistral-Large-3>`__
- **Mistral Large 2 & 2.1** (``24.07`` and ``24.11``, Mistral Research License): ``123B`` dense multilingual and coding models with a ``128K`` context.
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Mistral-Large-Instruct>`__
- **Mistral Medium 3.5** (April 29, 2026, modified MIT): ``128B`` merged dense multimodal model unifying instruction, reasoning, and coding, with a ``256K`` context.
  `128B <https://huggingface.co/mistralai/Mistral-Medium-3.5-128B>`__ |
  `EAGLE <https://huggingface.co/mistralai/Mistral-Medium-3.5-128B-EAGLE>`__
- **Mistral Small 4** (March 2026, Apache 2.0): ``119B`` total / ``6.5B`` active multimodal MoE (128 experts, 4 active, ``256K`` context) unifying Instruct, Magistral, and Devstral capabilities.
  `119B-2603 <https://huggingface.co/mistralai/Mistral-Small-4-119B-2603>`__ |
  `NVFP4 <https://huggingface.co/mistralai/Mistral-Small-4-119B-2603-NVFP4>`__ |
  `eagle <https://huggingface.co/mistralai/Mistral-Small-4-119B-2603-eagle>`__
- **Mistral Small 3.1 & 3** (March and January 2025, Apache 2.0): Dense ``24B`` models, with vision on ``3.1``.
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Mistral-Small-3>`__
- **Mistral Small, NeMo & 7B** (``24.09`` ``22B``, ``24.02``; NeMo ``12B`` ``24.07``; Mistral 7B ``v0.1`` to ``v0.3``): Dense Apache 2.0 foundation and instruct models.
  `Hugging Face models <https://huggingface.co/mistralai>`__


2. Sparse Mixture-of-Experts Pioneers (Mixtral)
-----------------------------------------------

**License:** Apache 2.0

- **Mixtral 8x22B** (Base & Instruct, April 2024): ``141B`` total / ``39B`` active sparse MoE with a ``64K`` context.
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Mixtral-8x22B>`__
- **Mixtral 8x7B** (Base & Instruct, December 2023): ``46.7B`` total / ``12.9B`` active sparse MoE with a ``32K`` context.
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Mixtral-8x7B>`__


3. Edge & Compact Multimodal Models (Ministral)
-----------------------------------------------

Compact edge models for local workstations, on-device deployment, and constrained compute.

- **Ministral 3** (``3B``, ``8B``, ``14B``; Base, Instruct, and Reasoning; December 2025, Apache 2.0): Nine cascade-distilled models with native image understanding.
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Ministral-3>`__
- **Ministral 8B Instruct** (``24.10``, October 2024, Mistral Research License): ``8B`` interleaved sliding-window attention model with a ``128K`` context.
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Ministral-8B>`__


4. Reasoning & Formal Theorem-Proving Models (Magistral & Leanstral)
--------------------------------------------------------------------

- **Magistral Small 1.2 & Magistral Small** (``24B``, ``25.09`` and ``25.06``, Apache 2.0): Reinforcement-learning reasoning models.
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Magistral-Small>`__
- **Leanstral 1.5 & Leanstral** (``26.03``): ``119B`` total / ``6B`` active MoE for Lean 4 formal proof engineering and automated theorem proving.
  `Leanstral-2603 <https://huggingface.co/mistralai/Leanstral-2603>`__


5. Coding & Software Engineering Agent Models (Devstral, Codestral & Mathstral)
-------------------------------------------------------------------------------

- **Devstral 2 & Devstral Small 2** (December 2025): Agentic software engineering models under Modified MIT (``123B``) and Apache 2.0 (``24B``).
  `Devstral-2-123B-Instruct-2512 <https://huggingface.co/mistralai/Devstral-2-123B-Instruct-2512>`__ |
  `Devstral-Small-2-24B-Instruct-2512 <https://huggingface.co/mistralai/Devstral-Small-2-24B-Instruct-2512>`__
- **Devstral Small 1.1 & Devstral Small** (``25.07`` and ``25.05``, ``24B``, Apache 2.0): Earlier agentic coding models.
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Devstral-Small>`__
- **Codestral 22B & Codestral Mamba 7B** (``24.05``, ``24.07``): Code generation transformer (``22B``, MNPL) and linear-time Mamba2 code model (``7B``, Apache 2.0).
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Codestral>`__
- **Mathstral 7B** (``24.07``, Apache 2.0): STEM and mathematical reasoning model with a ``32K`` context.
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Mathstral>`__


6. Multimodal Vision & Audio Models (Pixtral & Voxtral)
-------------------------------------------------------

- **Pixtral Large & Pixtral 12B** (``124B`` ``24.11`` under MRL; ``12B`` ``24.09`` native-resolution VLM under Apache 2.0).
  `Hugging Face models <https://huggingface.co/models?search=mistralai/Pixtral>`__
- **Voxtral TTS** (``4B``, March 2026, ``CC BY-NC 4.0``): Expressive multilingual text-to-speech.
  `Voxtral-4B-TTS-2603 <https://huggingface.co/mistralai/Voxtral-4B-TTS-2603>`__
- **Voxtral Realtime** (``4B``, February 2026, Apache 2.0): Sub-second streaming speech recognition.
  `Voxtral-Mini-4B-Realtime-2602 <https://huggingface.co/mistralai/Voxtral-Mini-4B-Realtime-2602>`__
- **Voxtral Small & Voxtral Mini** (``24B`` and ``3B``, July 2025, Apache 2.0): Speech understanding and audio-text models.
  `Small <https://huggingface.co/mistralai/Voxtral-Small-24B-2507>`__ |
  `Mini <https://huggingface.co/mistralai/Voxtral-Mini-3B-2507>`__
   