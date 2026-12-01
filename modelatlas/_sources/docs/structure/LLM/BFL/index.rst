===================
Black Forest Labs
===================

Open-weight image, editing, and action models from Black Forest Labs, listed chronologically.

- Hugging Face organization: https://huggingface.co/black-forest-labs
- GitHub organization: https://github.com/black-forest-labs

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
     - FLUX.1
     - 2024 - 2025
     - Text-to-image, editing, and conditioning models
   * - 2
     - FLUX.2
     - Nov 2025 - Jan 2026
     - Multi-reference generation and editing, fast klein models
   * - 3
     - FLUX 3
     - Sep - Oct 2026
     - Robotics action model and compact image models
   * - 4
     - Reference Code
     - Various
     - Official inference repositories


1. FLUX.1 Open-Weight, Editing & Conditioning Models
----------------------------------------------------

**Released:** 2024 - 2025 | `GitHub (flux) <https://github.com/black-forest-labs/flux>`__

Rectified-flow image generation, instruction-based editing, and structural conditioning checkpoints. ``FLUX.1 [pro]`` and ``FLUX.1 [ultra]`` remain proprietary API/commercial tiers.

- **FLUX.1 [schnell]** (August 2024): Fast few-step generation under Apache 2.0.
  `Hugging Face <https://huggingface.co/black-forest-labs/FLUX.1-schnell>`__
- **FLUX.1 [dev]** (August 2024): ``12B`` open-weight checkpoint under the FLUX.1-dev Non-Commercial License, with an Apache 2.0 autoencoder.
  `Hugging Face <https://huggingface.co/black-forest-labs/FLUX.1-dev>`__
- **FLUX.1 Kontext [dev] & FLUX.1 Krea-dev** (2025): Open-weight context-aware image editing and specialized Krea checkpoints.
  `Kontext <https://huggingface.co/black-forest-labs/FLUX.1-Kontext-dev>`__ |
  `Krea-dev <https://huggingface.co/black-forest-labs/FLUX.1-Krea-dev>`__
- **FLUX.1 [dev] Conditioning & Inpainting Suite**: Checkpoints and LoRAs for structural control and variations.
  `Fill <https://huggingface.co/black-forest-labs/FLUX.1-Fill-dev>`__ |
  `Canny <https://huggingface.co/black-forest-labs/FLUX.1-Canny-dev>`__ |
  `Canny LoRA <https://huggingface.co/black-forest-labs/FLUX.1-Canny-dev-lora>`__ |
  `Depth <https://huggingface.co/black-forest-labs/FLUX.1-Depth-dev>`__ |
  `Depth LoRA <https://huggingface.co/black-forest-labs/FLUX.1-Depth-dev-lora>`__ |
  `Redux <https://huggingface.co/black-forest-labs/FLUX.1-Redux-dev>`__


2. FLUX.2 Open-Weight & Fast Families
-------------------------------------

**Released:** November 2025 - January 2026 | `GitHub (flux2) <https://github.com/black-forest-labs/flux2>`__

Text-to-image, single-reference, and multi-reference editing models on a latent flow-matching architecture with ``FLUX.2 - VAE`` (Apache 2.0). ``FLUX.2 [pro]``, ``[flex]``, ``[max]``, and ``[turbo]`` remain proprietary API tiers.

- **FLUX.2 [dev]** (November 2025): ``32B`` rectified-flow transformer coupling a Mistral-3 ``24B`` vision-language model with a flow backbone for text-to-image and multi-reference editing (FLUX.2-dev Non-Commercial License).
  `Hugging Face <https://huggingface.co/black-forest-labs/FLUX.2-dev>`__
- **FLUX.2 [klein]** (January 2026): Size-distilled models for sub-second generation and editing on consumer GPUs. The ``4B`` variants are Apache 2.0 and the ``9B`` variants use the FLUX.2-dev Non-Commercial License. FP8 and KV-cached variants such as ``FLUX.2-klein-9b-kv-fp8`` are also available.
  `4B <https://huggingface.co/black-forest-labs/FLUX.2-klein-4B>`__ |
  `9B <https://huggingface.co/black-forest-labs/FLUX.2-klein-9B>`__
- **Lightweight decoder releases**: Compact decoding components such as ``FLUX.2-small-decoder`` (``62.4M``).
  `Hugging Face organization <https://huggingface.co/black-forest-labs>`__


3. FLUX 3 Multimodal & Robotics Releases
----------------------------------------

**Released:** July - October 2026

Next-generation multimodal backbone announced in July 2026, spanning image, video with synchronized audio, and physical world-action models. ``FLUX 3 Video`` is API-only.

- **FLUX 3 Action** (September 23, 2026): Open-weight ``7B`` world action model for robotics control, simulation, and games, under the FLUX Kommunity License v1.0 (code is Apache 2.0). Policies are provided for the DROID and SO-101 setups.
  `GitHub <https://github.com/black-forest-labs/flux-action>`__ |
  `Collection <https://huggingface.co/collections/black-forest-labs/flux-3-action>`__ |
  `base <https://huggingface.co/black-forest-labs/flux-3-action-base>`__ |
  `droid <https://huggingface.co/black-forest-labs/flux-3-action-droid>`__ |
  `so101 <https://huggingface.co/black-forest-labs/flux-3-action-so101>`__
- **FLUX 3 Image Klein** (October 15, 2026): Open-weight ``5.6B`` image generation, multi-reference editing, and bounding-box/layout-controlled model family.
  `GitHub <https://github.com/black-forest-labs/flux-3-image-klein>`__ |
  `Distilled <https://huggingface.co/black-forest-labs/flux-3-image-klein>`__ |
  `Base <https://huggingface.co/black-forest-labs/flux-3-image-klein-base>`__ |
  `Comfy <https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy>`__


4. Reference Code & Ecosystem Repositories
------------------------------------------

Official inference code, CLI tools, and community integrations maintained by Black Forest Labs.

- **black-forest-labs/flux**: FLUX.1 reference inference and commercial usage-tracking helpers.
  `GitHub <https://github.com/black-forest-labs/flux>`__
- **black-forest-labs/flux2**: FLUX.2 CLI and inference scripts, alongside ``diffusers`` and ComfyUI/FP8 community workflows.
  `GitHub <https://github.com/black-forest-labs/flux2>`__
- **Newer FLUX 3 repositories**:
  `flux-action <https://github.com/black-forest-labs/flux-action>`__ |
  `flux-3-image-klein <https://github.com/black-forest-labs/flux-3-image-klein>`__

-------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   