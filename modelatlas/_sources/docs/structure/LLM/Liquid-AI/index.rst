===========
Liquid AI
===========

Open-weight Liquid Foundation Models for edge and server deployment, listed newest first.

- Hugging Face organization: https://huggingface.co/LiquidAI
- GitHub organization: https://github.com/Liquid4All
- Documentation: https://docs.liquid.ai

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
     - LFM3
     - October 2026
     - Six 2B-class text, vision, audio, omni, and decision models
   * - 2
     - LFM2.5 Text, Reasoning & MoE
     - 2026
     - On-device dense and MoE models
   * - 3
     - LFM2.5 Multimodal & Decision
     - 2026
     - Vision-language, speech-to-speech, and d1 decision models
   * - 4
     - LFM2
     - 2025
     - Original hybrid models and retrieval/audio companions
   * - 5
     - Inference & Deployment Tooling
     - Various
     - Open-source libraries and runtimes


1. LFM3 Multimodal, Audio & Foundation Series
---------------------------------------------

**Released:** October 2026 | **License:** LFM Open License v1.0 |
`Hugging Face collection <https://huggingface.co/collections/LiquidAI/lfm3>`__

Third-generation Liquid Foundation Models on a shared hybrid backbone, branched from ``LFM3-1.7B-Base`` (22T tokens), with unified text, vision, audio, omni, and decision models for edge and server deployment. The first release is six models around 2B parameters. Commercial use by companies with annual revenue of ``$10M`` or more falls outside the license grant.

- **LFM3 Text Foundation** (``LFM3-1.7B`` and ``LFM3-1.7B-Base``): ``1.7B`` hybrid language model with a ``256K`` context window, thinking/non-thinking support, tool calling, and base checkpoints for customization.
  `LFM3-1.7B <https://huggingface.co/LiquidAI/LFM3-1.7B>`__ |
  `GGUF <https://huggingface.co/LiquidAI/LFM3-1.7B-GGUF>`__
- **LFM3 Vision-Language** (``LFM3-VL-2B``): ``2B`` multimodal model for image and video understanding, OCR with layout bounding boxes, point-coordinate grounding, and Quantization-Aware Distillation (``QAD``) checkpoints.
  `Hugging Face <https://huggingface.co/LiquidAI/LFM3-VL-2B>`__
- **LFM3 Audio & Omni-Modal** (``LFM3-Audio`` and ``LFM3-Omni-2B``): ``2B`` native any-to-any speech-text and unified text-image-video-audio models, with GGUF and ``llama.cpp`` support.
  `Hugging Face collection <https://huggingface.co/collections/LiquidAI/lfm3>`__


2. LFM2.5 On-Device Text, Reasoning & MoE Series
------------------------------------------------

**Released:** 2026

Second-point-five generation hybrid models (double-gated convolution blocks + Grouped-Query Attention) optimized for fast CPU, GPU, and NPU inference across ``GGUF``, ``MLX``, ``ONNX``, and ``Q4_0`` QAD formats.

- **LFM2.5 dense & reasoning checkpoints**: ``LFM2.5-230M`` (plus ``-Base``), ``LFM2.5-350M``, ``LFM2.5-1.2B-Instruct``, ``LFM2.5-1.2B-Thinking``, ``LFM2.5-1.2B-JP`` (Japanese-tuned, including ``202606``), and ``LFM2.5-2.6B``, with a ``32,768``-token context.
  `Hugging Face models <https://huggingface.co/models?search=LiquidAI/LFM2.5>`__
- **LFM2.5 Mixture-of-Experts (MoE)**: Sparse high-throughput edge and server models.
  ``LFM2.5-8B-A1B`` (``8B`` total / ``1B`` active) and
  `LFM2.5-24B-A2B <https://huggingface.co/LiquidAI/LFM2.5-24B-A2B>`__ (``24B`` total / ``2.45B`` active, October 13, 2026). The ``24B`` model is a pure reasoning model with a ``131K`` context window and is the largest and final model in the LFM2.5 family. FP8, GGUF, ONNX, and MLX-4bit variants and a Base checkpoint are available.
  `Blog <https://www.liquid.ai/en/blog/lfm2-5-24b-a2b>`__


3. LFM2.5 Multimodal & Decision Models
--------------------------------------

**Released:** 2026

Specialized vision-language, speech-to-speech, and multimodal edge decision models built on the LFM2.5 backbone.

- **LFM2.5 Vision-Language** (``LFM2.5-VL-3B``, ``LFM2.5-VL-1.6B``, ``LFM2.5-VL-450M``): ``SigLIP2`` vision encoders paired with LFM2.5 backbones for screen/UI understanding, object grounding, multi-image reasoning, and WebGPU browser inference.
  `Hugging Face models <https://huggingface.co/models?search=LiquidAI/LFM2.5-VL>`__
- **LFM2.5 Audio** (``LFM2.5-Audio-1.5B`` and ``LFM2.5-Audio-1.5B-JP``): Native speech-to-speech, ASR, and TTS with an LFM-based audio detokenizer (8x faster than Mimi), plus ``ONNX``/WebGPU and ``GGUF`` builds.
  `Hugging Face models <https://huggingface.co/models?search=LiquidAI/LFM2.5-Audio>`__
- **Multimodal edge decision models** (``d1``): Open-weight vision-text and audio-text decision models for edge agentic tasks. ``d1-2B`` is built on ``LFM3-VL-2B`` and decides over text, images, and video, and ``d1-Omni-2B`` adds audio. An earlier ``d1-3B`` and a 600M omni model were released in October 2026.
  `d1-2B <https://huggingface.co/LiquidAI/d1-2B>`__ |
  `d1-Omni-2B <https://huggingface.co/LiquidAI/d1-Omni-2B>`__ |
  `Release blog <https://www.liquid.ai/blog/open-d1>`__


4. LFM2 Foundation, Retrieval & Multimodal Series
-------------------------------------------------

**Released:** 2025

Original second-generation hybrid Liquid Foundation Models (10 double-gated convolution blocks + 6 GQA blocks) and companion retrieval and audio models.

- **LFM2 dense & MoE checkpoints**: ``LFM2-350M``, ``LFM2-700M``, ``LFM2-1.2B``, ``LFM2-2.6B``, ``LFM2-2.6B-Exp``, ``LFM2-8B-A1B``, and ``LFM2-24B-A2B``, in native, ``GGUF``, ``MLX``, and ``ONNX`` formats.
  `Hugging Face models <https://huggingface.co/models?search=LiquidAI/LFM2->`__
- **LFM2-VL, LFM2-Audio & LFM2-ColBERT**: Earlier vision-language (``LFM2-VL-1.6B``), speech-to-speech (``LFM2-Audio-1.5B``, Mimi tokenizer), and late-interaction retrieval (``LFM2-ColBERT``) models, alongside ``LiquidAI/Liquid-Codec`` (``73.6M`` audio codec).
  `Hugging Face organization <https://huggingface.co/LiquidAI>`__


5. Open-Source Inference, Fine-Tuning & Deployment Tooling
----------------------------------------------------------

Official open-source libraries, deployment runtimes, and WebGPU/mobile toolkits.

- **Liquid4All/liquid-audio**: Python package and Gradio demo for interleaved and sequential speech-to-speech generation and fine-tuning.
  `GitHub <https://github.com/Liquid4All/liquid-audio>`__
- **Ecosystem & on-device runtimes**: Day-one support for ``llama.cpp``, Apple ``MLX``, ``vLLM``, ``SGLang``, ``ExecuTorch``, ``ONNX Runtime`` / ``Transformers.js`` (WebGPU), and ``LEAP`` edge deployment.
  `Docs <https://docs.liquid.ai>`__

----------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   
   