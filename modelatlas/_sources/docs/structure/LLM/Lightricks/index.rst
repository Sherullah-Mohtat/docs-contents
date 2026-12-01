============
Lightricks
============

Open-weight video and audio-video models from Lightricks, listed newest first.

- Hugging Face organization: https://huggingface.co/Lightricks
- GitHub organization: https://github.com/Lightricks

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
     - LTX-2.5
     - August 2026
     - 22B audio-video model with native multi-shot generation
   * - 2
     - LTX-2 & LTX-2.3
     - January - March 2026
     - Unified audio-video diffusion for production
   * - 3
     - LTX-Video v0.9.x
     - 2024 - 2025
     - Original real-time video generation family
   * - 4
     - IC-LoRAs & Control Adapters
     - 2025 - 2026
     - Structural conditioning, relighting, restoration
   * - 5
     - Training & Inference Tooling
     - Various
     - Official repositories and trainers


1. LTX-2.5 Flagship Audio-Video & World Foundation Models
---------------------------------------------------------

**Released:** August 11, 2026 | **License:** LTX-2.x Community License

Open-weight ``22B``-parameter multimodal diffusion transformer (DiT) family for synchronized audio-video generation, native multi-shot scene continuity, and world simulation. Commercial and production use is free under the license's revenue limit, measured across the whole entity.

- **LTX-2.5 core transformers**: Released as full trainable (``ltx-2.5-22b-dev-transformer-bf16``) and fast 8-step distilled (``ltx-2.5-22b-distilled-transformer-bf16``) checkpoints, plus ComfyUI ``int8`` (convrot) and ``NVFP4`` quantized formats.
  `LTX-2.5 <https://huggingface.co/Lightricks/LTX-2.5>`__ |
  `LTX-2.5-Diffusers <https://huggingface.co/Lightricks/LTX-2.5-Diffusers>`__
- **LTX-2.5 Pre-Trained foundation**: Unaligned pretrained base checkpoint intended for domain-specific fine-tuning across robotics, physical AI, and creative pipelines.
  `Hugging Face organization <https://huggingface.co/Lightricks>`__
- **Supporting architecture components**: Custom ``Gemma 4 12B`` text encoder with projections, dual video VAEs (``DiffVAE`` for fidelity and ``Conv VAE`` for speed), ``Audio VAE + vocoder``, ``x2`` spatial and temporal latent upscalers, a duration head patch, and distilled LoRA (``ltx-2.5-22b-distilled-lora-450``).
  `Files <https://huggingface.co/Lightricks/LTX-2.5/tree/main>`__


2. LTX-2 & LTX-2.3 Audio-Video Production Models
------------------------------------------------

**Released:** January - March 2026 (LTX-2 in January, LTX-2.3 in March) |
`GitHub <https://github.com/Lightricks/LTX-2>`__

Unified audio-video diffusion models for native 4K resolution, 50-fps cinematic motion, synchronized dialogue and ambience, and HDR/OpenEXR workflows.

- **LTX-2.3 & LTX-2 checkpoints** (``22B`` DiT): Open-weight audio-video models with Fast, Pro, and Ultra operational modes, with PyTorch (``ltx-pipelines``), ComfyUI, and Hugging Face ``diffusers`` integrations.
  `LTX-2.3 <https://huggingface.co/Lightricks/LTX-2.3>`__ |
  `LTX-2 <https://huggingface.co/Lightricks/LTX-2>`__


3. LTX-Video v0.9.x Foundation & Distilled Models
-------------------------------------------------

**Released:** 2024 - 2025 | `GitHub <https://github.com/Lightricks/LTX-Video>`__ |
`Hugging Face <https://huggingface.co/Lightricks/LTX-Video>`__

Original real-time DiT-based video generation family for text-to-video, image-to-video, and long-shot generation up to 60 seconds.

- **LTX-Video 13B series** (``ltxv-13b-0.9.8-dev``, ``ltxv-13b-0.9.8-distilled``, ``ltxv-13b-0.9.7-distilled``): High-detail checkpoints with ``FP8`` variants, ``ltxv-13b-0.9.8-mix`` multi-scale workflows, and distilled LoRA adapters (``ltxv-13b-0.9.7-distilled-lora128``).
- **LTX-Video 2B series** (``ltxv-2b-0.9.8-distilled``, ``ltxv-2b-0.9.6``, ``ltxv-2b-0.9.6-distilled``): Lightweight checkpoints with ``FP8`` variants for consumer GPUs (for example 8GB VRAM).


4. Official IC-LoRA & Task-Specific Control Adapters
----------------------------------------------------

**Released:** 2025 - 2026

Open-weight In-Context LoRAs (IC-LoRAs) and adapters for structural conditioning, relighting, restoration, and video-to-video editing.

- **LTX-2.5 22B IC-LoRAs & adapters**: ``Colorization``, ``SDR-To-HDR``, ``Water-Simulation``, ``Decompression``, ``Deblur``, ``Clean-Plate``, ``Restore``, ``Alpha-Gen``, ``Day-To-Night``, ``Refine-Details``, ``Cinemagraph``, and ``Slow-Motion-Control``.
  `Hugging Face organization <https://huggingface.co/Lightricks>`__
- **LTX-2.3 22B IC-LoRAs & adapters**: ``Relight``, ``Deblur``, ``Clean-Plate``, ``Pixel-Spatial-Upscaler``, ``Water-Simulation``, ``Ingredients``, ``Decompression``, ``Colorization``, ``Day-To-Night``, ``HDR``, ``Cinemagraph``, ``Instant-Shave``, ``Cross-Eyed``, ``In-Outpainting``, ``DubIt`` (any-to-any dubbing), and ``LoRA-Foley-V2A`` (video-to-audio foley).
  `Hugging Face organization <https://huggingface.co/Lightricks>`__
- **LTX-Video 13B control IC-LoRAs** (``v0.9.7``): Structural conditioning adapters.
  `Depth <https://huggingface.co/Lightricks/LTX-Video-ICLoRA-depth-13b-0.9.7>`__ |
  `Pose <https://huggingface.co/Lightricks/LTX-Video-ICLoRA-pose-13b-0.9.7>`__ |
  `Canny <https://huggingface.co/Lightricks/LTX-Video-ICLoRA-canny-13b-0.9.7>`__


5. Open-Source Training, Inference & Ecosystem Tooling
------------------------------------------------------

Official repositories and fine-tuning frameworks released on GitHub.

- **Lightricks/LTX-2**: Primary open-source repository and ``ltx-pipelines`` package for LTX-2.5 and LTX-2.x inference.
  `GitHub <https://github.com/Lightricks/LTX-2>`__
- **Lightricks/LTX-Video & LTX-Video-Trainer**: Inference codebase and full/LoRA fine-tuning trainer for both 2B and 13B LTX-Video checkpoints.
  `LTX-Video <https://github.com/Lightricks/LTX-Video>`__ |
  `LTX-Video-Trainer <https://github.com/Lightricks/LTX-Video-Trainer>`__

--------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   
   