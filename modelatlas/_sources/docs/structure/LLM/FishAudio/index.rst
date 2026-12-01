============
Fish Audio
============

Open-weight speech and voice models from Fish Audio, listed newest first.

- Hugging Face organization: https://huggingface.co/fishaudio
- GitHub organization: https://github.com/fishaudio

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
     - Drama & S2
     - March - October 2026
     - Flagship expressive TTS and voice cloning
   * - 2
     - Earlier Fish Speech & Agent
     - 2024 - 2025
     - Multilingual speech synthesis and audio agent models
   * - 3
     - Codebase & Inference Ecosystem
     - Various
     - Training, fine-tuning, and serving tools


1. Drama & S2 Flagship Open-Weight Voice / TTS Models
-----------------------------------------------------

**Released:** March - October 2026

Expressive text-to-speech, multi-speaker dialogue, rapid voice cloning (``10`` to ``30`` seconds of reference audio), inline emotion and paralinguistic tags (``15,000+``), and low-latency streaming (~``100 ms`` time-to-first-audio on a single H200).

- **Drama 3** (October 2026): ``35B-A3B`` MoE (``3B`` active per token) with hybrid full and linear attention. Flagship open-weight speech generation model for multi-character scenes (up to 16 speakers per text), long-form audio, multi-turn revision, local editing, and plain-language acting direction. License: Fish Audio Community License v1.0.
  `Hugging Face <https://huggingface.co/fishaudio/drama-3>`__ |
  `SGLang-Omni cookbook <https://github.com/sgl-project/sglang-omni>`__ |
  `vLLM-Omni recipe <https://github.com/vllm-project/vllm-omni>`__
- **S2-Pro** (March 2026): ``4B`` Slow AR + ``400M`` Fast AR dual-autoregressive architecture. Multilingual TTS trained on ``10M+`` hours across ``80+`` languages with fine-grained prosody and emotion control. License: Fish Audio Research License.
  `Hugging Face <https://huggingface.co/fishaudio/s2-pro>`__


2. Earlier Fish Speech & Agent Open-Weight Releases
---------------------------------------------------

**Released:** 2024 - 2025 | `GitHub <https://github.com/fishaudio/fish-speech>`__

Foundational open multilingual speech synthesis and audio agent checkpoints from before the S2 and Drama 3 generation.

- **Fish Speech V1** (May 2024): Multilingual TTS trained on ``150k`` hours of English, Chinese, and Japanese audio (``CC-BY-NC-SA-4.0`` weights, ``BSD-3-Clause`` code).
  `fish-speech-1 <https://huggingface.co/fishaudio/fish-speech-1>`__
- **Fish Speech V1.2**: Expanded release trained on ``300k`` hours of English, Chinese, and Japanese audio (``CC-BY-NC-SA-4.0`` weights, ``BSD-3-Clause`` code).
  `fish-speech-1.2 <https://huggingface.co/fishaudio/fish-speech-1.2>`__
- **Legacy & companion checkpoints** (``Fish Speech 1.x`` collection): Earlier checkpoints such as ``s1-mini`` and ``fish-agent``.
  `Hugging Face organization <https://huggingface.co/fishaudio>`__


3. Open-Source Codebase & Inference Ecosystem
---------------------------------------------

Training, fine-tuning, CLI/API serving, WebUI, and high-throughput inference integrations for Fish Audio checkpoints.

- **fishaudio/fish-speech**: Official codebase supporting ``Drama 3`` and ``S2-Pro``. Code and weights are under the Fish Audio Community License, with ``S2-Pro`` weights under the Fish Audio Research License.
  `GitHub <https://github.com/fishaudio/fish-speech>`__
- **Serving & runtime integrations**: Streaming and inference recipes for ``SGLang-Omni`` and ``vLLM-Omni``.
  `SGLang-Omni <https://github.com/sgl-project/sglang-omni>`__ |
  `vLLM-Omni <https://github.com/vllm-project/vllm-omni>`__

----------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   