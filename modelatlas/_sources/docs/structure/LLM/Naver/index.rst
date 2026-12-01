=======
Naver
=======

Open-weight models and research code from NAVER Cloud and NAVER Clova, listed by model family. Closed commercial CLOVA Studio and Naver Search models such as ``HyperCLOVA X 82B``, ``HCX-003``, ``HCX-DASH-001``, and ``HyperCLOVA X-Vision`` are excluded.

- Hugging Face (HyperCLOVA X): https://huggingface.co/naver-hyperclovax
- Hugging Face (Clova research): https://huggingface.co/naver-clova-ix
- GitHub (Clova AI): https://github.com/clovaai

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
     - HyperCLOVA X SEED Reasoning & Omni
     - 2025 - 2026
     - Korean-first reasoning and omni-modal models
   * - 2
     - HyperCLOVA X SEED Lightweight
     - April 2025
     - Compact text and vision-instruct models
   * - 3
     - Donut & BROS
     - 2021 - 2022
     - OCR-free document understanding and layout models
   * - 4
     - Clova AI Research
     - 2019 - 2021
     - Scene text, OCR, and audio anti-spoofing


1. HyperCLOVA X SEED Reasoning & Omni-Modal Models
--------------------------------------------------

**Released:** 2025 - 2026 | **License:** custom HyperCLOVA X SEED licenses that permit commercial use

Flagship Korean-first open-weight reasoning and native omni-modal foundation models.

- **HyperCLOVAX-SEED-Think-32B** (December 29, 2025): ``32B`` (``33.3B`` total with vision encoder) dense multimodal vision-language reasoning model with a ``128K`` context window. It pairs HyperCLOVA X with a ``Qwen2.5-VL`` vision encoder, accepts text, image, and video, and supports tool calling and controllable thinking budgets. The ``model_type`` was renamed to ``hyperclovax_vision_v2`` for native Transformers support.
  `Hugging Face <https://huggingface.co/naver-hyperclovax/HyperCLOVAX-SEED-Think-32B>`__ |
  `Technical report <https://arxiv.org/abs/2601.03286>`__
- **HyperCLOVAX-SEED-Think-14B** (2025): ``14B`` (``15B``) reasoning-focused language model with explicit ``force_reasoning`` and ``skip_reasoning`` chat template controls.
  `Hugging Face <https://huggingface.co/naver-hyperclovax/HyperCLOVAX-SEED-Think-14B>`__
- **HyperCLOVAX-SEED-Omni-8B** (December 2025): ``8B`` (``11B`` total) native any-to-any omni-modal model with text, audio, and vision as both inputs and outputs, including image generation and editing. Its vision encoder is the ``Qwen2.5-VL`` ViT, as in Think-32B. ``GGUF`` builds are also published.
  `Hugging Face <https://huggingface.co/naver-hyperclovax/HyperCLOVAX-SEED-Omni-8B>`__ |
  `Technical report <https://arxiv.org/abs/2601.01792>`__ |
  `GGUF <https://huggingface.co/naver-ellm/HyperCLOVAX-SEED-Omni-8B-GGUF>`__


2. HyperCLOVA X SEED Lightweight Text & Vision-Instruct Models
--------------------------------------------------------------

**Released:** April 2025

Lightweight open-weight checkpoints for Korean language understanding, edge deployment, and visual instruction following.

- **HyperCLOVAX-SEED-Vision-Instruct-3B**: ``3B`` (``4B`` total) compact multimodal model for Korean and English visual QA and document understanding.
  `Hugging Face <https://huggingface.co/naver-hyperclovax/HyperCLOVAX-SEED-Vision-Instruct-3B>`__
- **HyperCLOVAX-SEED-Text-Instruct-1.5B**: ``1.5B`` (``2B``) dense instruction-tuned model (``16K`` context) for low-latency text generation.
  `Hugging Face <https://huggingface.co/naver-hyperclovax/HyperCLOVAX-SEED-Text-Instruct-1.5B>`__
- **HyperCLOVAX-SEED-Text-Instruct-0.5B**: ``0.5B`` (``0.6B``) ultra-compact on-device Korean/English text model.
  `Hugging Face <https://huggingface.co/naver-hyperclovax/HyperCLOVAX-SEED-Text-Instruct-0.5B>`__


3. Document Understanding & Layout AI Models (Donut & BROS)
-----------------------------------------------------------

**License:** MIT / Apache 2.0

Open-source OCR-free document transformers and layout-aware information extraction models from NAVER CLOVA Information Extraction and Clova AI Research.

- **Donut**: OCR-free Document Understanding Transformer combining a Swin Transformer vision encoder with a BART text decoder. Fine-tuned checkpoints for ``DocVQA``, ``CORD`` (``v1``, ``v2``, ``v1-2560``), ``RVL-CDIP``, ``Kuzushiji``, and ``Chinese Train Tickets``, plus ``SynthDoG`` synthetic document generators.
  `GitHub <https://github.com/clovaai/donut>`__ |
  `donut-base <https://huggingface.co/naver-clova-ix/donut-base>`__ |
  `donut-proto <https://huggingface.co/naver-clova-ix/donut-proto>`__
- **BROS layout language models**: Pre-trained layout-aware BERT-style transformers encoding 2D bounding-box coordinates for key information extraction from receipts and forms.
  `GitHub <https://github.com/clovaai/bros>`__ |
  `bros-base-uncased <https://huggingface.co/naver-clova-ocr/bros-base-uncased>`__ |
  `bros-large-uncased <https://huggingface.co/naver-clova-ocr/bros-large-uncased>`__


4. Scene Text Detection, OCR & Audio/Vision Research Models (Clova AI)
----------------------------------------------------------------------

**License:** MIT | `GitHub organization <https://github.com/clovaai>`__

Open-source computer vision, optical character recognition, and anti-spoofing audio models released on GitHub under ``clovaai``.

- **CRAFT & Deep-Text-Recognition-Benchmark**: Character Region Awareness for Text Detection (``CRAFT``) and modular 4-stage scene text recognition models (``TPS-ResNet-BiLSTM-Attn``), plus the ``SynthTIGER`` text image generator.
  `CRAFT-pytorch <https://github.com/clovaai/CRAFT-pytorch>`__ |
  `deep-text-recognition-benchmark <https://github.com/clovaai/deep-text-recognition-benchmark>`__ |
  `SynthTIGER <https://github.com/clovaai/synthtiger>`__
- **AASIST audio anti-spoofing**: Integrated Spectro-Temporal Graph Attention Networks for speech deepfake detection.
  `GitHub <https://github.com/clovaai/aasist>`__
- **StarGAN v2 & vision backbones** (``ECLIPSE``, ``ReBias``): Multi-domain image-to-image synthesis and visual prompt tuning models.
  `stargan-v2 <https://github.com/clovaai/stargan-v2>`__ |
  `rebias <https://github.com/clovaai/rebias>`__
   
   