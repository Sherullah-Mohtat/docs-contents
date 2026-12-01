==========
Upstage
==========

Open-weight Solar models from Upstage (``upstage``), listed newest first. Proprietary API-only and on-premises commercial models such as ``Solar Pro 4``, ``Solar Pro 3``, ``Solar Pro 2``, ``Solar Mini 4`` / ``4.5 Preview``, ``Solar Decide``, ``Syn Pro``, ``Document Parse``, ``Information Extract``, and ``Solar Embedding`` are excluded.

- Hugging Face organization: https://huggingface.co/upstage
- GitHub organization: https://github.com/UpstageAI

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
     - Solar Open & Solar Open 2
     - Dec 2025 - Jul 2026
     - Sovereign MoE reasoning and agentic models
   * - 2
     - Solar Pro Preview
     - September 2024
     - Single-GPU 22B preview checkpoints
   * - 3
     - SOLAR-10.7B, SOLAR-0 & TinySolar
     - 2023 - 2024
     - Depth Up-Scaled foundation models

1. Solar Open & Solar Open 2 Sovereign MoE Foundation Models
------------------------------------------------------------

**Released:** December 2025 - July 2026

Flagship open-weight Mixture-of-Experts (MoE) reasoning, coding, and agentic language models with Korean, English, and Japanese coverage.

- **Solar Open 2 250B** (July 2026, Upstage Solar License): ``250B`` total / ``15B`` active hybrid-attention MoE with linear attention (Kimi Delta Attention layers mixed with softmax layers, so only ``12`` of ``48`` layers keep a KV cache). Built for tool calling, multi-step reasoning, office productivity, document-intensive work, and coding, in English, Korean, and Japanese. Trained on ``NVIDIA B200`` GPUs (``2M`` GPU hours) and initialized from Solar Open 1 weights. The model card lists a minimum of ``4x`` H200 and a recommended ``8x`` H200.
  `Hugging Face <https://huggingface.co/upstage/Solar-Open2-250B>`__
- **Solar Open 100B** (December 2025 - January 2026): ``102.6B`` total / ``12B`` active MoE (128 routed experts + 1 shared, top-8 routing, ``128K`` context) pre-trained from scratch on ``19.7T`` tokens and post-trained with ``SnapPO`` RL.
  `Hugging Face <https://huggingface.co/upstage/Solar-Open-100B>`__

Quantized variants optimized by Nota AI for Korea's Sovereign AI initiative, as part of the Upstage consortium
(`Efficient Solar Open Family <https://huggingface.co/collections/nota-ai/efficient-solar-open-family>`__):

- **Solar Open 2 250B**:
  `INT4 <https://huggingface.co/nota-ai/Solar-Open2-250B-Nota-INT4>`__ |
  `NVFP4 <https://huggingface.co/nota-ai/Solar-Open2-250B-Nota-NVFP4>`__ |
  `INT4 GlobalPruned <https://huggingface.co/nota-ai/Solar-Open2-250B-Nota-INT4-GlobalPruned>`__ |
  `NVFP4 GlobalPruned <https://huggingface.co/nota-ai/Solar-Open2-250B-Nota-NVFP4-GlobalPruned>`__
- **Solar Open 100B**:
  `Int4 <https://huggingface.co/nota-ai/Solar-Open-100B-NotaMoEQuant-Int4>`__ |
  `NVFP4 <https://huggingface.co/nota-ai/Solar-Open-100B-NotaMoEQuant-NVFP4>`__ |
  `FP8 <https://huggingface.co/nota-ai/Solar-Open-100B-Nota-FP8>`__


2. Solar Pro Preview Open-Weight Checkpoints
--------------------------------------------

**Released:** September 2024

Single-GPU open-weight Depth Up-Scaled ``22B`` preview checkpoints released ahead of the commercial ``Solar Pro`` series.

- **Solar Pro Preview Instruct & Pretrained**: ``22B`` dense language models for single-GPU (``48GB+`` VRAM) deployment with a ``32K`` context.
  `Instruct <https://huggingface.co/upstage/solar-pro-preview-instruct>`__ |
  `Pretrained <https://huggingface.co/upstage/solar-pro-preview-pretrained>`__


3. SOLAR-10.7B, SOLAR-0-70B & TinySolar Depth Up-Scaling Models
---------------------------------------------------------------

**Released:** 2023 - 2024

Foundational Depth Up-Scaled (DUS) dense causal language models and compact experimental checkpoints.

- **SOLAR-10.7B series** (December 2023): ``10.7B`` DUS transformers built by scaling Mistral-7B layers with a ``4K`` context. Base weights are Apache 2.0, and the instruction-tuned variant (SFT + DPO) is ``CC BY-NC 4.0``.
  `SOLAR-10.7B-v1.0 <https://huggingface.co/upstage/SOLAR-10.7B-v1.0>`__ |
  `Instruct-v1.0 <https://huggingface.co/upstage/SOLAR-10.7B-Instruct-v1.0>`__
- **SOLAR-0-70B series** (July - August 2023): Early ``70B`` Llama-2-based fine-tuned checkpoints.
  `16bit <https://huggingface.co/upstage/SOLAR-0-70b-16bit>`__ |
  `8bit <https://huggingface.co/upstage/SOLAR-0-70b-8bit>`__
- **TinySolar compact series**: Lightweight open-source transformer checkpoints with a ``4K`` context (your text lists ``187M`` and ``111M``).
  `Hugging Face organization <https://huggingface.co/upstage>`__
   