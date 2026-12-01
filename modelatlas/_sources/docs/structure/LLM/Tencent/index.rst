==========
Tencent
==========

Open-weight models from Tencent Hy (formerly Hunyuan), listed by model family. Proprietary API-only models such as ``Hunyuan-TurboS``, ``Hunyuan-T1`` (API tier), ``Hunyuan-Pro``, ``Hunyuan-Standard``, ``Hunyuan-Lite``, ``Hy4-Flash``, and ``Hy-Image-v3.5-preview`` are excluded.

- Hugging Face organization: https://huggingface.co/tencent
- GitHub organization: https://github.com/Tencent-Hunyuan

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
     - Hy4, Hy3 & Hunyuan Language Models
     - 2024 - Nov 2026
     - Frontier MoE reasoning, coding, and agentic models
   * - 2
     - Hy-MT2, Hy-SimulMT & Hy-Memory
     - 2025 - 2026
     - Translation, simultaneous interpretation, agent memory
   * - 3
     - Multimodal VLM & OCR
     - 2024 - 2026
     - Vision-language and document OCR
   * - 4
     - HunyuanImage & HunyuanDiT
     - 2024 - 2026
     - Image generation and editing
   * - 5
     - HunyuanVideo & Foley
     - 2024 - 2025
     - Video and audio generation
   * - 6
     - Hunyuan3D & HunyuanWorld
     - 2024 - 2025
     - 3D asset and world generation


1. Hy4, Hy3 & Hunyuan Frontier MoE & Reasoning Language Models
--------------------------------------------------------------

**Released:** 2024 - November 2026

Flagship open-weight Mixture-of-Experts (MoE) reasoning, coding, and long-horizon agentic language models, with up to ``1M``-token context.

- **Hy4-Preview** (August 2026): ``770B`` total / ``49B`` active MoE reasoning and agentic model with a ``1M``-token context, scaled up in model size, context length, and data over Hy3. Co-designed with Tencent's CodeBuddy and WorkBuddy products. Instruct and ``FP8`` checkpoints.
  `Collection <https://huggingface.co/collections/tencent/hy4-preview>`__ |
  `GitHub <https://github.com/Tencent-Hunyuan/Hy4-preview>`__ |
  `Hy4-preview <https://huggingface.co/tencent/Hy4-preview>`__ |
  `FP8 <https://huggingface.co/tencent/Hy4-preview-FP8>`__
- **Hy3 & Hy3-preview** (April - July 2026): ``295B`` to ``299B`` total / ``21B`` active MoE coding, reasoning, and agentic model with ``256K`` context, plus ``FP8`` and GGUF builds.
  `Hy3 collection <https://huggingface.co/collections/tencent/hy3>`__ |
  `Hy3-preview collection <https://huggingface.co/collections/tencent/hy3-preview>`__ |
  `Hy3-preview <https://huggingface.co/tencent/Hy3-preview>`__ |
  `Base <https://huggingface.co/tencent/Hy3-preview-Base>`__
- **Hunyuan-A13B & compact dense series** (2025, Tencent Hunyuan Community License): ``80B`` total / ``13B`` active MoE and dense ``0.5B`` to ``7B`` hybrid-thinking checkpoints (``Hunyuan-7B-Instruct``, ``4B``, ``1.8B``, ``0.5B``).
  `A13B collection <https://huggingface.co/collections/tencent/hunyuan-a13b>`__ |
  `Dense collection <https://huggingface.co/collections/tencent/hunyuan-dense-model>`__
- **Hunyuan-Large** (November 2024): ``389B`` total / ``52B`` active open-weight Transformer MoE with up to ``256K`` tokens.
  `Hugging Face <https://huggingface.co/tencent/Hunyuan-Large>`__


2. Hy-MT2, Hunyuan-MT, Hy-SimulMT & Hy-Memory Specialized Language Models
-------------------------------------------------------------------------

**Released:** 2025 - 2026 | **License:** Apache 2.0 / Tencent Hunyuan Community License

Open-weight multilingual machine translation, simultaneous interpretation, and agentic memory models.

- **Hy-MT2 series** (2026): ``30B`` (``3B`` active MoE), ``7B``, and ``1.8B`` translation models supporting 33+ languages, with ``FP8`` and ``GGUF`` builds, plus 2-bit and 1.25-bit GGUF versions of the 1.8B model. Includes the ``IFMTBench`` benchmark.
  `Collection <https://huggingface.co/collections/tencent/hy-mt2>`__ |
  `30B-A3B <https://huggingface.co/tencent/Hy-MT2-30B-A3B>`__ |
  `7B <https://huggingface.co/tencent/Hy-MT2-7B>`__ |
  `1.8B <https://huggingface.co/tencent/Hy-MT2-1.8B>`__
- **Hy-SimulMT & Hy-Memory** (``30B`` / ``3B`` active, 2026): Live simultaneous speech and text interpretation, and long-term agent memory models.
  `Hy-SimulMT <https://huggingface.co/collections/tencent/hy-simulmt>`__ |
  `Hy-SimulMT-30B-A3B <https://huggingface.co/tencent/Hy-SimulMT-30B-A3B>`__ |
  `Hy-Memory <https://huggingface.co/collections/tencent/hy-memory>`__
- **Hunyuan-MT-7B & HY-MT1.5** (2025): First-generation ``7B`` and ``1.5``-series multilingual translation checkpoints.
  `Hunyuan-MT <https://huggingface.co/collections/tencent/hunyuan-mt>`__ |
  `Hy-MT1.5 <https://huggingface.co/collections/tencent/hy-mt15>`__


3. Multimodal Vision-Language & Document OCR Models
---------------------------------------------------

Open-weight vision-language understanding, document OCR and parsing, and image captioning models.

- **WeVisOne-VL-4B & WeVisOne-VL-2B** (October 2026): Compact ``4.8B`` and ``2.4B`` multimodal vision-language models.
  `Collection <https://huggingface.co/collections/tencent/wevisone-vl>`__
- **HunyuanOCR & HunyuanOCR 1.5** (November 2025 - 2026): ``1.1B`` end-to-end multimodal OCR, multilingual document parsing, and structured extraction model.
  `HunyuanOCR <https://huggingface.co/tencent/HunyuanOCR>`__
- **HunyuanCaptioner** (``8B``, June 2024): Dense image captioning VLM.
  `Hugging Face organization <https://huggingface.co/Tencent-Hunyuan>`__


4. HunyuanImage & HunyuanDiT Image Generation & Editing Models
--------------------------------------------------------------

**Released:** 2024 - 2026 | `Collection <https://huggingface.co/collections/tencent/hunyuanimage>`__

Open-weight autoregressive multimodal image generation models and bilingual Diffusion Transformers (DiT).

- **HunyuanImage-3.0 series** (September 2025 - February 2026): ``80B`` to ``83B`` total / ``13B`` active unified autoregressive MoE for text-to-image, chain-of-thought reasoning image editing, and distilled checkpoints.
  `HunyuanImage-3.0 <https://huggingface.co/tencent/HunyuanImage-3.0>`__ |
  `Instruct <https://huggingface.co/tencent/HunyuanImage-3.0-Instruct>`__ |
  `Instruct-Distil <https://huggingface.co/tencent/HunyuanImage-3.0-Instruct-Distil>`__
- **HunyuanDiT v1.1 & v1.2 series** (May - July 2024): ``1B`` to ``2B`` bilingual English-Chinese Diffusion Transformers with multi-turn dialogue refinement and ControlNet adapters (Canny, Depth, Pose).
  `GitHub <https://github.com/Tencent-Hunyuan/HunyuanDiT>`__ |
  `Hugging Face <https://huggingface.co/Tencent-Hunyuan/HunyuanDiT>`__


5. HunyuanVideo & HunyuanVideo-Foley Video & Audio Generation Models
--------------------------------------------------------------------

**Released:** 2024 - 2025 | `Collection <https://huggingface.co/collections/tencent/hunyuanvideo>`__

Open-weight text-to-video, image-to-video, and video-to-audio foley generation models.

- **HunyuanVideo 1.5** (November - December 2025): ``8.3B`` T2V and I2V model with Selective and Sliding Tile Attention (``SSTA``), step-distilled checkpoints, and 1080p super-resolution for consumer GPUs.
  `Hugging Face <https://huggingface.co/tencent/HunyuanVideo-1.5>`__
- **HunyuanVideo** (December 2024 - March 2025): ``13B`` dual-stream to single-stream text-to-video and image-to-video model with a 3D causal VAE.
  `Hugging Face <https://huggingface.co/tencent/HunyuanVideo>`__
- **HunyuanVideo-Foley** (September 2025): Text- and video-to-audio foley sound-effects model.
  `Hugging Face <https://huggingface.co/tencent/HunyuanVideo-Foley>`__


6. Hunyuan3D & HunyuanWorld 3D Asset & World Foundation Models
--------------------------------------------------------------

**Released:** 2024 - 2025 | `Hunyuan3D collection <https://huggingface.co/collections/tencent/hunyuan3d>`__

Open-weight single-image, multi-view, and text-to-3D mesh, PBR texture, part segmentation, and interactive 3D world generation models.

- **Hunyuan3D** (``2.1``, ``2.0``, ``2mv``, ``2mini``, ``Omni``, ``Part``, ``1``; 2024 - 2025): High-resolution 3D shape and PBR material synthesis, multi-view reconstruction, controllable 3D generation, and part-level decomposition.
  `Hunyuan3D-2.1 <https://huggingface.co/tencent/Hunyuan3D-2.1>`__ |
  `Hunyuan3D-2 <https://huggingface.co/tencent/Hunyuan3D-2>`__
- **HunyuanWorld-1, Voyager & Mirror** (October 2025): Interactive 3D scene and world generation and camera-controlled video-to-3D world reconstruction (``HunyuanWorld-Mirror`` ``1B``).
  `HunyuanWorld-1 <https://huggingface.co/tencent/HunyuanWorld-1>`__ |
  `Voyager <https://huggingface.co/tencent/HunyuanWorld-Voyager>`__ |
  `Mirror <https://huggingface.co/tencent/HunyuanWorld-Mirror>`__
   