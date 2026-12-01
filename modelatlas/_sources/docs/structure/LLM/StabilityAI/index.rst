==============
Stability AI
==============

Open-weight models from Stability AI, listed by model family. Proprietary API-only models such as ``Stable Image Ultra``, ``Stable Image Core``, API-only ``Stable Diffusion 3 Large``, ``Stable Audio 2.0`` / ``2.5`` endpoints, and ``Stable Audio 3.0 Large`` are excluded.

- Hugging Face organization: https://huggingface.co/stabilityai
- GitHub organization: https://github.com/Stability-AI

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
     - Stable Diffusion
     - 2022 - 2025
     - Image generation, editing, upscaling
   * - 2
     - Stable Video & 3D / 4D
     - 2023 - 2025
     - Video, novel-view, and 3D asset generation
   * - 3
     - Stable Audio
     - 2024 - May 2026
     - Music and sound generation
   * - 4
     - Stable LM, Code & Multimodal LMs
     - 2023 - 2024
     - Small language, code, and Japanese models


1. Stable Diffusion Image Generation & Editing Models
-----------------------------------------------------

**Released:** 2022 - 2025 | **License:** Stability AI Community License and CreativeML Open RAIL++-M

Open-weight latent diffusion and Multimodal Diffusion Transformer (MMDiT) models for image generation, inpainting, upscaling, and depth-conditioned generation.

- **Stable Diffusion 3.5 series** (October 2024): ``8.1B`` (``Large``, ``Large Turbo``) and ``2.5B`` (``Medium``) MMDiT models with Query-Key Normalization, multi-resolution generation, and TensorRT/FP8 optimizations.
  `Large <https://huggingface.co/stabilityai/stable-diffusion-3.5-large>`__ |
  `Large Turbo <https://huggingface.co/stabilityai/stable-diffusion-3.5-large-turbo>`__ |
  `Medium <https://huggingface.co/stabilityai/stable-diffusion-3.5-medium>`__ |
  `GitHub <https://github.com/Stability-AI/sd3.5>`__
- **Stable Diffusion 3 Medium** (June 2024): ``2B`` MMDiT text-to-image model with three fixed text encoders (CLIP-G, CLIP-L, T5-XXL).
  `Hugging Face <https://huggingface.co/stabilityai/stable-diffusion-3-medium>`__
- **SDXL & SDXL Turbo series**: ``3.5B`` base + ``6.6B`` refiner two-stage ``1024x1024`` latent diffusion models, single-step Adversarial Diffusion Distillation (``SDXL Turbo``), and regional checkpoints.
  `SDXL base <https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0>`__ |
  `refiner <https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0>`__ |
  `sdxl-turbo <https://huggingface.co/stabilityai/sdxl-turbo>`__ |
  `japanese-stable-diffusion-xl <https://huggingface.co/stabilityai/japanese-stable-diffusion-xl>`__
- **Stable Cascade** (February 2024): Three-stage Wuerstchen-architecture latent diffusion in a ``42x`` compressed spatial latent space.
  `stable-cascade <https://huggingface.co/stabilityai/stable-cascade>`__ |
  `prior <https://huggingface.co/stabilityai/stable-cascade-prior>`__
- **Stable Diffusion 2.x & 1.x legacy models**: ``865M`` to ``890M`` U-Net latent diffusion, depth-to-image, super-resolution, and inpainting checkpoints (``stable-diffusion-2-1``, ``2-base``, ``2-inpainting``, ``2-depth``, ``x4-upscaler``, ``sd-turbo``, ``v1-5``, ``sd-v1-4``).
  `Hugging Face models <https://huggingface.co/models?search=stabilityai/stable-diffusion-2>`__


2. Stable Video & 3D / 4D Asset Generation Models
-------------------------------------------------

**Released:** 2023 - 2025 | `GitHub (generative-models) <https://github.com/Stability-AI/generative-models>`__

Open-weight image-to-video, multi-view 3D reconstruction, camera-controlled video, and dynamic 4D generation models.

- **Stable Virtual Camera** (2025): Multi-view diffusion model generating novel-view camera trajectories and videos from arbitrary input views.
  `Hugging Face <https://huggingface.co/stabilityai/stable-virtual-camera>`__
- **Stable Video 4D & 4D 2.0** (2024 - May 2025): Multi-view video diffusion for dynamic novel-view 4D assets from a single object-centric video.
  `sv4d <https://huggingface.co/stabilityai/sv4d>`__ |
  `sv4d-2.0 <https://huggingface.co/stabilityai/sv4d2.0>`__
- **Stable Point Aware 3D & Stable Fast 3D** (2024 - 2025): Sub-second single-image-to-3D textured mesh models, with point-cloud conditioning (``SPAR3D``) and UV unwrapping / illumination disentanglement (``SF3D``).
  `SPAR3D <https://huggingface.co/stabilityai/stable-point-aware-3d>`__ |
  `SF3D <https://huggingface.co/stabilityai/stable-fast-3d>`__
- **Stable Zero123 & Stable Video 3D**: Novel-view synthesis and orbital 3D video generation (``stable-zero123``, ``zero123-xl``, ``sv3d_u``, ``sv3d_p``).
  `Hugging Face models <https://huggingface.co/models?search=stabilityai/sv3d>`__
- **Stable Video Diffusion**: ``1.5B`` latent video diffusion models generating 14- and 25-frame sequences at ``576x1024``.
  `img2vid <https://huggingface.co/stabilityai/stable-video-diffusion-img2vid>`__ |
  `img2vid-xt <https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt>`__ |
  `xt-1-1 <https://huggingface.co/stabilityai/stable-video-diffusion-img2vid-xt-1-1>`__


3. Stable Audio Open-Weight Music & Sound Generation Models
-----------------------------------------------------------

**Released:** 2024 - May 2026 | `GitHub (stable-audio-tools) <https://github.com/Stability-AI/stable-audio-tools>`__

Open-weight diffusion models for stereo music, sound effects, and on-device audio generation.

- **Stable Audio 3.0** (May 20, 2026): Family of fast latent diffusion models with variable-length audio generation and editing, built on a semantic-acoustic autoencoder and trained on fully licensed data. Three of the four models have open weights, with LoRA training documentation; ``Large`` (``2.7B``) is API and enterprise only.
  `Collection <https://huggingface.co/collections/stabilityai/stable-audio-3>`__ |
  `Paper <https://arxiv.org/abs/2605.17991>`__

  - ``Small`` (``459M``): Full music composition on-device, up to 2 minutes.
    `Hugging Face <https://huggingface.co/stabilityai/stable-audio-3-small-music>`__
  - ``Small SFX`` (``459M``): On-device sound-effects generation, up to 2 minutes.
    `Hugging Face <https://huggingface.co/stabilityai/stable-audio-3-small-sfx>`__
  - ``Medium`` (``1.4B``): Higher musicality and longer tracks, up to 6:20.
    `Hugging Face <https://huggingface.co/stabilityai/stable-audio-3-medium>`__

- **Stable Audio Open Small** (May 2025): ``341M`` fast text-to-audio model co-developed with Arm for sub-second on-device smartphone CPU inference.
  `Hugging Face <https://huggingface.co/stabilityai/stable-audio-open-small>`__
- **Stable Audio Open 1.0** (June - July 2024): ``1.06B`` DiT model generating up to 47 seconds of ``44.1 kHz`` stereo audio and sound effects from text.
  `Hugging Face <https://huggingface.co/stabilityai/stable-audio-open-1.0>`__


4. Stable LM, Stable Code & Multimodal Language Models
------------------------------------------------------

**Released:** 2023 - 2024 | `GitHub (StableLM) <https://github.com/Stability-AI/StableLM>`__

Open-weight small language models, code completion checkpoints, Japanese-language models, and vision-language models.

- **Stable LM 2 & Zephyr series**: ``1.6B`` and ``12B`` multilingual dense models across 7 European languages (``stablelm-2-12b``, ``-chat``, ``stablelm-2-1_6b``, ``-chat``, ``stablelm-2-zephyr-1_6b``, ``stablelm-zephyr-3b``).
  `Hugging Face models <https://huggingface.co/models?search=stabilityai/stablelm-2>`__
- **Stable Code series**: ``3B`` Fill-in-the-Middle (FIM) code completion and instruction-tuned models (``16K`` context).
  `stable-code-3b <https://huggingface.co/stabilityai/stable-code-3b>`__ |
  `instruct-3b <https://huggingface.co/stabilityai/stable-code-instruct-3b>`__
- **Japanese Stable LM, VLM & CLIP series**: Japanese foundation, instruction, and vision-language checkpoints (``japanese-stablelm-2-instruct-1_6b``, ``japanese-stablelm-base-gamma-7b``, ``japanese-stablelm-instruct-gamma-7b``, ``japanese-stable-vlm``, ``japanese-stable-clip-vit-l-16``).
  `Hugging Face models <https://huggingface.co/models?search=stabilityai/japanese>`__
- **Stable Beluga, FreeWilly & StableLM-Alpha**: Early open-weight instruction-tuned and from-scratch language checkpoints (``StableBeluga2`` ``70B``, ``StableBeluga-13B``, ``StableBeluga-7B``, ``stablelm-tuned-alpha-7b`` / ``3b``, ``stablelm-base-alpha-7b`` / ``3b``).
  `Hugging Face models <https://huggingface.co/models?search=stabilityai/stablebeluga>`__
   