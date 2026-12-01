=======================
Zhipu AI (Z.ai)
=======================

Open-weight models from Z.ai (formerly Zhipu AI, ``zai-org``, with legacy ``THUDM`` repos now under the same organization), listed newest first. Proprietary API-only models such as ``GLM-5-Turbo``, ``GLM-5V-Turbo``, the ``GLM-5.4`` API tier, ``GLM-4-Plus``, ``GLM-4-Air``, ``GLM-4-Flash``, and ``CogVideoX-3`` are excluded.

- Hugging Face organization: https://huggingface.co/zai-org
- Hugging Face collections: https://huggingface.co/zai-org/collections
- GitHub organization: https://github.com/zai-org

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
     - GLM-5
     - Feb - Aug 2026
     - Frontier agentic and coding MoE models
   * - 2
     - GLM-4.5, 4.6 & 4.7
     - 2025 - Jan 2026
     - Deep-expert agentic MoE and Flash models
   * - 3
     - GLM-4, ChatGLM & GLM-130B
     - 2022 - 2025
     - Dense bilingual language models
   * - 4
     - Multimodal, GUI Agent & OCR
     - 2023 - 2026
     - GLM-V, CogVLM, AutoGLM, GLM-OCR
   * - 5
     - Image, Video, Audio & Code
     - 2021 - 2026
     - CogView, CogVideoX, GLM-ASR, CodeGeeX


1. GLM-5 Frontier Agentic & Reasoning MoE Series
------------------------------------------------

**Released:** February - August 2026 |
`GitHub <https://github.com/zai-org/GLM-5>`__ |
`Technical report <https://arxiv.org/abs/2602.15763>`__

Open-weight Mixture-of-Experts (MoE) reasoning, coding, and long-horizon agentic models with Multi-head Latent Attention (MLA) and DeepSeek Sparse Attention (DSA), and up to ``1M``-token context.

- **GLM-5.3** and **GLM-5.3-Flash** (August 2026): ``GLM-5.3`` is ``744B`` total / ``40B`` active, uses the same base as GLM-5.2, and improves complex coding and long-horizon tasks through post-training. It supports a ``reasoning_effort`` setting (``low``, ``high``, ``max``, default ``max``). ``GLM-5.3-Flash`` is a natively multimodal ``320B`` total / ``18B`` active MoE built for lower serving cost, with a ``1M`` context.
  `Collection <https://huggingface.co/collections/zai-org/glm-53>`__ |
  `GLM-5.3 <https://huggingface.co/zai-org/GLM-5.3>`__ |
  `BF16 <https://huggingface.co/zai-org/GLM-5.3-BF16>`__ |
  `Flash <https://huggingface.co/zai-org/GLM-5.3-Flash>`__ |
  `Flash-BF16 <https://huggingface.co/zai-org/GLM-5.3-Flash-BF16>`__
- **GLM-5.2** (June 2026, MIT): ``744B`` total / ``40B`` active MoE with lossless context up to ``1M`` tokens, for long-horizon software engineering and agent workflows.
  `GLM-5.2 <https://huggingface.co/zai-org/GLM-5.2>`__ |
  `FP8 <https://huggingface.co/zai-org/GLM-5.2-FP8>`__
- **GLM-5.1** (April 2026, MIT): ``744B`` total / ``40B`` active reasoning and coding upgrade with a ``200K`` context.
  `GLM-5.1 <https://huggingface.co/zai-org/GLM-5.1>`__ |
  `FP8 <https://huggingface.co/zai-org/GLM-5.1-FP8>`__
- **GLM-5** (February 2026, MIT): Flagship ``744B`` total / ``40B`` active open-weight MoE foundation model with a ``200K`` context, interleaved thinking, and native tool calling.
  `GLM-5 <https://huggingface.co/zai-org/GLM-5>`__ |
  `FP8 <https://huggingface.co/zai-org/GLM-5-FP8>`__


2. GLM-4.5, GLM-4.6 & GLM-4.7 Agentic MoE & Flash Models
--------------------------------------------------------

**Released:** July 2025 - January 2026 | **License:** MIT

Open-weight deep-expert MoE models with switchable reasoning and non-reasoning modes, Preserved Thinking, and Turn-level Thinking.

- **GLM-4.7 & GLM-4.7-Flash** (December 2025 - January 2026): ``355B`` total / ``32B`` active flagship coding and reasoning MoE, plus a lightweight ``30B`` total / ``3B`` active ``Flash`` checkpoint, both with ``200K`` context.
  `Collection <https://huggingface.co/collections/zai-org/glm-47>`__ |
  `GLM-4.7 <https://huggingface.co/zai-org/GLM-4.7>`__ |
  `Flash <https://huggingface.co/zai-org/GLM-4.7-Flash>`__
- **GLM-4.6** (September 2025): ``355B`` total / ``32B`` active MoE with ``200K`` context and native ``FP8`` / ``INT4`` support.
  `Hugging Face <https://huggingface.co/zai-org/GLM-4.6>`__
- **GLM-4.5 & GLM-4.5-Air** (July 2025): ``355B`` / ``32B`` active and ``106B`` / ``12B`` active deep-expert MoE models with ``128K`` context.
  `GLM-4.5 <https://huggingface.co/zai-org/GLM-4.5>`__ |
  `Air <https://huggingface.co/zai-org/GLM-4.5-Air>`__


3. GLM-4, ChatGLM & Foundation Bilingual Language Models
---------------------------------------------------------

**Released:** 2022 - 2025

Earlier open-weight dense conversational and foundation language models from Zhipu AI and Tsinghua KEG.

- **GLM-4-9B & GLM-Z1 series** (``glm-4-9b-chat``, ``glm-4-9b-chat-1m``, ``GLM-4-32B-0414``, ``GLM-Z1-32B-0414``, ``GLM-Z1-9B-0414``, ``GLM-Z1-Rumination-32B-0414``): Dense foundation, ``1M``-context chat, and RL-trained reasoning models.
  `GLM-4 collection <https://huggingface.co/collections/zai-org/glm-4>`__ |
  `GLM-4-0414 collection <https://huggingface.co/collections/zai-org/glm-4-0414>`__
- **ChatGLM3, ChatGLM2 & ChatGLM-6B**: Foundational ``6.2B`` bilingual English-Chinese conversational models (``chatglm3-6b``, ``chatglm3-6b-32k`` / ``128k``, ``chatglm2-6b``, ``chatglm-6b``).
  `Hugging Face models <https://huggingface.co/models?search=THUDM/chatglm>`__
- **GLM-130B & WebGLM**: ``130B`` bilingual General Language Model and web-augmented question-answering models (``WebGLM-2B`` / ``10B``).
  `GitHub <https://github.com/zai-org/GLM-130B>`__


4. Multimodal Vision-Language, GUI Agent & OCR Models
-----------------------------------------------------

**License:** MIT / Apache 2.0

Open-weight multimodal vision-language models, document OCR parsers, and autonomous GUI and phone agents.

- **GLM-4.6V, GLM-4.5V & GLM-4.1V-Thinking** (``GLM-4.6V`` ``106B``, ``GLM-4.6V-Flash`` ``9B``, ``GLM-4.5V`` ``106B``, ``GLM-4.1V-9B-Thinking``): Vision-language models for image, video, GUI grounding, and long-horizon visual reasoning.
  `GLM-4.6V <https://huggingface.co/collections/zai-org/glm-46v>`__ |
  `GLM-4.5V <https://huggingface.co/collections/zai-org/glm-45v>`__ |
  `GLM-4.1V-Thinking <https://huggingface.co/collections/zai-org/glm-41v-thinking>`__
- **GLM-OCR** (February 2026, MIT): Compact ``0.9B`` multimodal document parsing, table extraction, and OCR model.
  `Hugging Face <https://huggingface.co/zai-org/GLM-OCR>`__
- **AutoGLM & CogAgent / AutoWebGLM** (``AutoGLM-Phone-9B``, ``cogagent-chat-hf``, ``cogagent-9b-20241220``, ``AutoWebGLM``): Autonomous smartphone and web GUI navigation agents.
  `AutoGLM-Phone-9B <https://huggingface.co/zai-org/AutoGLM-Phone-9B>`__
- **CogVLM, CogVLM2 & VisualGLM**: High-resolution visual grounding and video-understanding VLMs.
  `CogVLM2 collection <https://huggingface.co/collections/zai-org/cogvlm2>`__


5. Image, Video, Audio & Code Generation Models
-----------------------------------------------

Open-weight generative models for text-to-image, text-to-video, speech recognition, speech synthesis, and multilingual code generation.

- **GLM-Image & CogView series** (``GLM-Image``, ``CogView4-6B``, ``CogView3-Plus-3B``, ``CogView2``, ``CogView``): Text-to-image models (MIT / Apache 2.0).
  `CogView collection <https://huggingface.co/collections/zai-org/cogview>`__
- **CogVideoX & CogVideo series** (``CogVideoX-5B``, ``CogVideoX-2B``, ``CogVideoX1.5-5B``, ``CogVideoX1.5-5B-I2V``, ``CogVideo``): Text-to-video and image-to-video diffusion transformers (Apache 2.0).
  `CogVideo collection <https://huggingface.co/collections/zai-org/cogvideo>`__
- **GLM-ASR & GLM-TTS** (December 2025): Open-weight ASR (``GLM-ASR-2512``, ``Nano-1.5B`` under MIT) and text-to-speech synthesis.
  `Hugging Face organization <https://huggingface.co/zai-org>`__
- **CodeGeeX series** (``codegeex4-all-9b``, ``codegeex2-6b``, ``codegeex-13b``): Multilingual code generation, repository completion, and programming assistant models.
  `CodeGeeX4 collection <https://huggingface.co/collections/zai-org/codegeex4>`__
