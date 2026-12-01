=======
Genmo
=======

Open-weight video generation from Genmo, built around the Mochi 1 model.

- Hugging Face organization: https://huggingface.co/genmo
- GitHub organization: https://github.com/genmoai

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
     - Mochi 1 Preview
     - October 2024
     - Open-weight text-to-video diffusion model
   * - 2
     - AsymmVAE
     - October 2024
     - Causal video autoencoder bundled with Mochi 1
   * - 3
     - Codebase & Tooling
     - Various
     - Inference, fine-tuning, and ecosystem integrations


1. Open-Weight Video Diffusion Model
------------------------------------

**Released:** October 2024 | **License:** Apache 2.0

High-fidelity motion text-to-video generation (``480p`` preview output) with strong prompt adherence, trained from scratch on an Asymmetric Diffusion Transformer (**AsymmDiT**) architecture with a single ``T5-XXL`` text encoder.

- **Mochi 1 Preview**: ``10B``-parameter open-weight text-to-video diffusion model supporting ``bf16`` inference, CPU offloading, and LoRA fine-tuning.
  `Hugging Face <https://huggingface.co/genmo/mochi-1-preview>`__ |
  `GitHub <https://github.com/genmoai/mochi>`__


2. Open-Weight Video Autoencoder (AsymmVAE)
-------------------------------------------

**Released:** October 2024 | **License:** Apache 2.0

Asymmetric encoder-decoder video compression model that causally compresses video frames into a compact 12-channel latent space for efficient video generation and reconstruction.

- **AsymmVAE**: Open-weight causal video VAE (``362M`` parameters, ``8x8`` spatial and ``6x`` temporal compression, ``128x`` smaller overall), bundled with Mochi 1.
  `Weights (with Mochi 1) <https://huggingface.co/genmo/mochi-1-preview>`__


3. Open-Source Codebase, Inference & Fine-Tuning Tooling
--------------------------------------------------------

**License:** Apache 2.0

Local CLI and Gradio interfaces, composable Python pipelines, context-parallel inference, LoRA fine-tuning trainers, and third-party ecosystem integrations.

- **genmoai/mochi**: Official repository providing ``demos/cli.py``, ``demos/gradio_ui.py``, ``scripts/download_weights.py``, ``MochiSingleGPUPipeline``, and LoRA fine-tuning scripts.
  `GitHub <https://github.com/genmoai/mochi>`__
- **Diffusers & ComfyUI support**: Native integration through ``MochiPipeline`` / ``DiffusionPipeline`` in Hugging Face ``diffusers``, and consumer-GPU workflows in ``ComfyUI``.
  `Diffusers docs <https://huggingface.co/docs/diffusers/main/en/api/pipelines/mochi>`__ |
  `ComfyUI-MochiWrapper <https://github.com/kijai/ComfyUI-MochiWrapper>`__

-----------------------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   