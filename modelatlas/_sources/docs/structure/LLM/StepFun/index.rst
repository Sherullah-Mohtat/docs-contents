===========
StepFun
===========

Open-weight models from StepFun (``stepfun-ai``), listed by model family. Proprietary API-only models such as ``Step-1`` / ``1V`` / ``1o``, ``Step-2``, ``Step-1X`` API endpoints, ``Step-2X-Large``, ``StepAudio 3 Realtime`` / ``TTS`` / ``Gen`` / ``Music`` / ``ASR``, and ``StepAudio 2.5`` are excluded.

- Hugging Face organization: https://huggingface.co/stepfun-ai
- GitHub organization: https://github.com/stepfun-ai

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
     - Step 5, 3.7 & 3.5
     - Jan - Oct 2026
     - Frontier sparse MoE reasoning and agentic models
   * - 2
     - Step3, VLM, OCR & Agents
     - 2024 - 2026
     - Vision-language, GUI agents, research, theorem proving
   * - 3
     - Step-Audio
     - 2025 - 2026
     - End-to-end speech and audio reasoning
   * - 4
     - Step-Video, NextStep & Step1X
     - 2025
     - Video, image, and 3D generation


1. Step 5, Step 3.7 & Step 3.5 Frontier Reasoning & Agentic MoE Models
----------------------------------------------------------------------

**Released:** January - October 2026

Sparse Mixture-of-Experts (MoE) reasoning, coding, and long-horizon agentic foundation models with up to ``1M``-token context.

- **Step 5 Preview** (October 14, 2026, StepFun Model License 1.0): ``~600B`` total / ``27B`` active sparse MoE with a ``1M`` context for repository-level software engineering, long-horizon tool use, and professional knowledge work with a focus on finance. Text and image input.
  `Collection <https://huggingface.co/collections/stepfun-ai/step-5-preview>`__ |
  `Step-5-Preview <https://huggingface.co/stepfun-ai/Step-5-Preview>`__ |
  `BF16 <https://huggingface.co/stepfun-ai/Step-5-Preview-BF16>`__ |
  `NVFP4 <https://huggingface.co/stepfun-ai/Step-5-Preview-NVFP4>`__
- **Step 3.7 Flash** (2026): Natively multimodal vision-language MoE derived from Step-3.5-Flash, with a ``256K`` context for agentic developer workflows (45 layers, 288 experts, 8 active per token, and a ``1.8B`` ViT vision encoder for image and video). The model docs I saw list ``198B`` total / ``13B`` active.
  `Collection <https://huggingface.co/collections/stepfun-ai/step-37-flash>`__ |
  `Step-3.7-Flash <https://huggingface.co/stepfun-ai/Step-3.7-Flash>`__
- **Step 3.5 Flash series** (January - March 2026, Apache 2.0): ``196B`` to ``199B`` total / ``11B`` active sparse MoE for reasoning and agentic coding with a ``256K`` context. FP8, Int8, and GGUF variants, plus Base and Base-Midtrain checkpoints.
  `Collection <https://huggingface.co/collections/stepfun-ai/step-35-flash>`__ |
  `Step-3.5-Flash <https://huggingface.co/stepfun-ai/Step-3.5-Flash>`__ |
  `Base <https://huggingface.co/stepfun-ai/Step-3.5-Flash-Base>`__


2. Step3 Multimodal Vision-Language, GUI Agent, Research & Theorem-Proving Models
---------------------------------------------------------------------------------

**Released:** 2024 - 2026 | **License:** Apache 2.0 / MIT

Open-weight multimodal reasoning VLMs, OCR systems, GUI navigation agents, deep-research agents, and formal mathematics provers.

- **Step3 & Step3-VL-10B** (July 2025 - January 2026): ``321B`` total / ``38B`` active MoE vision-language reasoning model with Multi-Matrix Factorization Attention (MFA) and ``65K`` context, plus compact ``10B`` dense multimodal checkpoints.
  `Step3 collection <https://huggingface.co/collections/stepfun-ai/step3>`__ |
  `Step3-VL-10B collection <https://huggingface.co/collections/stepfun-ai/step3-vl-10b>`__ |
  `step3 <https://huggingface.co/stepfun-ai/step3>`__
- **GOT-OCR 2.0** (2024 - 2025): ``580M`` end-to-end General OCR Theory model for plain text, formatted documents, math formulas, charts, and sheet music.
  `GOT-OCR2_0 <https://huggingface.co/stepfun-ai/GOT-OCR2_0>`__ |
  `GOT-OCR-2.0-hf <https://huggingface.co/stepfun-ai/GOT-OCR-2.0-hf>`__
- **Step-GUI & GELab GUI agents**: Autonomous desktop and smartphone GUI perception and action agents.
  `Step-Agent collection <https://huggingface.co/collections/stepfun-ai/step-agent>`__
- **Step-DeepResearch, StepFun-Formalizer & StepFun-Prover** (2025): Agentic deep-research models, Lean 4 autoformalization models, and formal theorem provers.
  `Formalizer <https://huggingface.co/collections/stepfun-ai/stepfun-formalizer>`__ |
  `Prover Preview <https://huggingface.co/collections/stepfun-ai/stepfun-prover-preview>`__ |
  `PaCoRe <https://huggingface.co/collections/stepfun-ai/pacore>`__


3. Step-Audio End-to-End Speech, Audio Reasoning & Editing Models
-----------------------------------------------------------------

**Released:** 2025 - 2026 | **License:** Apache 2.0 |
`Collection <https://huggingface.co/collections/stepfun-ai/step-audio>`__ |
`GitHub <https://github.com/stepfun-ai/Step-Audio>`__

Open-weight end-to-end audio-language models, test-time compute audio reasoning, speech-to-speech dialogue systems, and expressive audio editors.

- **Step-Audio-R1 & R1.1** (November - December 2025): First open-weight audio reasoning language models, with test-time compute scaling and dual-brain low-latency spoken dialogue.
  `R1 <https://huggingface.co/stepfun-ai/Step-Audio-R1>`__ |
  `R1.1 <https://huggingface.co/stepfun-ai/Step-Audio-R1.1>`__
- **Step-Audio 2 series** (August 2025): ``8B`` end-to-end multimodal audio understanding, reasoning, and speech conversation models.
  `Step-Audio-2-mini <https://huggingface.co/stepfun-ai/Step-Audio-2-mini>`__ |
  `Base <https://huggingface.co/stepfun-ai/Step-Audio-2-mini-Base>`__ |
  `Think <https://huggingface.co/stepfun-ai/Step-Audio-2-mini-Think>`__
- **Step-Audio-EditX** (November 2025): ``3B`` RL-trained LLM audio editor for emotion, speaking style, paralinguistics, and zero-shot voice cloning.
  `EditX <https://huggingface.co/stepfun-ai/Step-Audio-EditX>`__ |
  `AWQ-4bit <https://huggingface.co/stepfun-ai/Step-Audio-EditX-AWQ-4bit>`__
- **Step-Audio 1.0 series** (February - April 2025): ``130B`` spoken dialogue model, the AQAA end-to-end speech model, ``3B`` dual-codebook TTS, and discrete speech tokenizer.
  `Step-Audio-Chat <https://huggingface.co/stepfun-ai/Step-Audio-Chat>`__ |
  `AQAA <https://huggingface.co/stepfun-ai/Step-Audio-AQAA>`__ |
  `TTS-3B <https://huggingface.co/stepfun-ai/Step-Audio-TTS-3B>`__ |
  `Tokenizer <https://huggingface.co/stepfun-ai/Step-Audio-Tokenizer>`__


4. Step-Video & Step1X Image Editing, Autoregressive Image & 3D Generation Models
---------------------------------------------------------------------------------

**Released:** 2025 | **License:** Apache 2.0 / MIT

Open-weight video diffusion transformers, autoregressive image generators, instruction-based image editors, and 3D asset synthesis pipelines.

- **Step-Video-T2V & Step-Video-TI2V** (February - March 2025): ``30B`` text-to-video and text-driven image-to-video diffusion transformers generating up to 204 frames with a 3D-VAE and bilingual text encoders.
  `GitHub <https://github.com/stepfun-ai/Step-Video-T2V>`__ |
  `stepvideo-t2v <https://huggingface.co/stepfun-ai/stepvideo-t2v>`__ |
  `stepvideo-ti2v <https://huggingface.co/stepfun-ai/stepvideo-ti2v>`__
- **NextStep-1 & Step1X-Edit series** (April - August 2025): ``14B`` autoregressive continuous-token image generation and editing (``NextStep-1``) and reasoning-enhanced instruction-based image editors (``Step1X-Edit``).
  `NextStep-1 collection <https://huggingface.co/collections/stepfun-ai/nextstep-1>`__ |
  `GitHub (Step1X-Edit) <https://github.com/stepfun-ai/Step1X-Edit>`__ |
  `Step1X-Edit <https://huggingface.co/stepfun-ai/Step1X-Edit>`__
- **Step1X-3D** (May 2025): Two-stage high-fidelity textured 3D mesh geometry and texture generation model.
  `GitHub <https://github.com/stepfun-ai/Step1X-3D>`__ |
  `Hugging Face <https://huggingface.co/stepfun-ai/Step1X-3D>`__
   