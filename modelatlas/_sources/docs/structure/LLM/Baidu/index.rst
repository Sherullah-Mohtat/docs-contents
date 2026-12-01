=====
Baidu
=====

Open-weight models and frameworks from Baidu, listed chronologically.

- Hugging Face organization: https://huggingface.co/baidu
- PaddlePaddle organization (Hugging Face): https://huggingface.co/PaddlePaddle
- GitHub organization: https://github.com/PaddlePaddle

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
     - ERNIE 4.5
     - June - November 2025
     - Open MoE language and vision-language models
   * - 2
     - ERNIE 5.5 Flash
     - November 2026
     - Next-generation 1M-context MoE
   * - 3
     - Image, OCR & Audio-Video
     - 2025 - 2026
     - Generation and document-parsing models
   * - 4
     - Tooling & Frameworks
     - Various
     - PaddlePaddle ecosystem


1. ERNIE 4.5, Reasoning & Vision-Language Series
------------------------------------------------

**Released:** June - November 2025 | **License:** Apache 2.0 | **Context:** up to 131,072 tokens |
`Hugging Face collection <https://huggingface.co/collections/baidu/ernie-45>`__ |
`GitHub <https://github.com/PaddlePaddle/ERNIE>`__

Open-weight Mixture-of-Experts (MoE) language and vision-language models, available on Hugging Face and AI Studio with ``-Paddle`` and ``-PT`` (PyTorch) variants.

- **ERNIE 4.5 Text & MoE Models**: ``ERNIE-4.5-300B-A47B`` (``300B`` total / ``47B`` active), ``ERNIE-4.5-21B-A3B`` (``21B`` / ``3B``), and compact ``ERNIE-4.5-0.3B``, across ``BF16``, ``FP8``, and quantized ``WxAxCx`` formats (10 open variants from ``3B`` to ``424B``).
  `300B-A47B <https://huggingface.co/baidu/ERNIE-4.5-300B-A47B-PT>`__ |
  `21B-A3B <https://huggingface.co/baidu/ERNIE-4.5-21B-A3B-PT>`__ |
  `0.3B <https://huggingface.co/baidu/ERNIE-4.5-0.3B-PT>`__
- **ERNIE 4.5 Vision-Language (VL)**: Multimodal MoE checkpoints with separate vision experts and thinking / non-thinking modes, plus ``Qianfan-VL`` (September 2025).
  `VL-424B-A47B <https://huggingface.co/baidu/ERNIE-4.5-VL-424B-A47B-PT>`__ |
  `VL-28B-A3B <https://huggingface.co/baidu/ERNIE-4.5-VL-28B-A3B-PT>`__ |
  `Qianfan-VL collection <https://huggingface.co/collections/baidu/qianfan-vl>`__
- **ERNIE 4.5 Thinking Variants**: Reasoning-oriented follow-ups.
  `21B-A3B-Thinking <https://huggingface.co/baidu/ERNIE-4.5-21B-A3B-Thinking>`__ (September 2025) |
  `VL-28B-A3B-Thinking <https://huggingface.co/baidu/ERNIE-4.5-VL-28B-A3B-Thinking>`__ (November 2025)


2. ERNIE 5.5 Flash Checkpoints
------------------------------

**Released:** November 2026 | **Context:** 1M tokens |
`Hugging Face collection <https://huggingface.co/collections/baidu/ernie-55-flash>`__

Next-generation ``280B`` total / ``14B`` active parameter MoE models. The flagship ``ERNIE 5.0`` and ``ERNIE 5.1`` tiers remain API-only on **Qianfan**. This is Baidu's first major open-weight release since ERNIE 4.5.

- **ERNIE-5.5-Flash-Base & BF16** (November 5, 2026): Pretrained base MoE checkpoint (43 layers, 512 routed experts per MoE layer), released under Baidu's license. Text only.
  `Base <https://huggingface.co/baidu/ERNIE-5.5-Flash-Base>`__ |
  `Base-BF16 <https://huggingface.co/baidu/ERNIE-5.5-Flash-Base-BF16>`__
- **ERNIE-5.5-Flash-Preview, BF16 & FP8** (November 2026): Post-trained preview checkpoints.
  `Hugging Face collection <https://huggingface.co/collections/baidu/ernie-55-flash>`__


3. Image, Audio-Video & OCR Models
----------------------------------

Specialized open-weight visual, multimodal, and document-parsing releases.

- **ERNIE-Image** (April 2026): Open ``8B`` text-to-image generation model.
  `Hugging Face collection <https://huggingface.co/collections/baidu/ernie-image>`__
- **Unlimited-OCR & Unlimited-OCR-2** (June - October 2026): Document and long-horizon multi-page parsing models. ``Unlimited-OCR-2`` (October 27, 2026) is the ``3.34B`` MoE release.
  `Collection <https://huggingface.co/collections/baidu/unlimited-ocr>`__ |
  `Unlimited-OCR <https://huggingface.co/baidu/Unlimited-OCR>`__
- **PaddleOCR & PP-OCR Lineup**: Open document OCR and vision-language extraction models, including ``PP-OCRv5``, ``PP-ChatOCRv4``, ``PaddleOCR-VL-0.9B`` (built on ERNIE-4.5-0.3B), and ``PaddleOCR-VL-1.6`` (May 2026).
  `GitHub <https://github.com/PaddlePaddle/PaddleOCR>`__ |
  `PaddleOCR-VL <https://huggingface.co/PaddlePaddle/PaddleOCR-VL>`__
- **Audio-Video Generation**: Open multimodal generation models, including ``NAVA Audio-Video Generator``.
  `Hugging Face organization <https://huggingface.co/baidu>`__


4. Open-Source Tooling & Frameworks
-----------------------------------

Training, post-training, compression, and multi-hardware deployment frameworks maintained on GitHub and Hugging Face.

- **ERNIEKit**: Open-source training and compression toolkit supporting SFT, LoRA, DPO/UPO, and QAT/PTQ across multi-hardware targets.
  `GitHub <https://github.com/PaddlePaddle/ERNIE>`__
- **FastDeploy & PaddlePaddle**: High-performance multi-hardware inference and deployment engine, built around Baidu's ``PaddlePaddle`` deep learning framework.
  `FastDeploy <https://github.com/PaddlePaddle/FastDeploy>`__ |
  `PaddlePaddle <https://github.com/PaddlePaddle/Paddle>`__
  
--------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   