=====
Apple
=====

Open-weight models, frameworks, and datasets from Apple, listed chronologically.

- Hugging Face organization: https://huggingface.co/apple
- GitHub organizations: https://github.com/apple (older projects) and https://github.com/apple-aiml-research (2026 releases)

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
     - OpenELM
     - April 2024
     - Compact on-device language models
   * - 2
     - Code & Retrieval Models
     - 2025 - 2026
     - Diffusion code models, latent retrieval, self-distillation
   * - 3
     - Vision-Language & Encoders
     - 2024 - 2026
     - Low-latency multimodal models and image encoders
   * - 4
     - 3D, Depth, Video & Flow
     - 2024 - Nov 2026
     - Depth estimation, 3D, video, normalizing flows
   * - 5
     - Frameworks, Core ML & Datasets
     - Various
     - MLX, CoreNet, Core ML models, open datasets


1. OpenELM Language Model Family
--------------------------------

**Released:** April 2024 | `GitHub (CoreNet) <https://github.com/apple/corenet>`__

Compact, efficient open-weight language models trained with Apple's ``CoreNet`` library for on-device execution, with MLX conversion scripts.

- **OpenELM Pretrained & Instruct**: Eight open checkpoints at ``270M``, ``450M``, ``1.1B``, and ``3B``, each with an ``-Instruct`` counterpart.
  `Hugging Face <https://huggingface.co/models?search=apple/OpenELM>`__


2. Code & Retrieval-Augmented Language Models
---------------------------------------------

**Released:** 2025 - 2026

Specialized open-weight research models for code generation, self-distillation, and latent retrieval reasoning.

- **DiffuCoder** (2025): ``7B`` masked-diffusion language models for code generation.
  `Instruct <https://huggingface.co/apple/DiffuCoder-7B-Instruct>`__ |
  `cpGRPO <https://huggingface.co/apple/DiffuCoder-7B-cpGRPO>`__ |
  `Base <https://huggingface.co/apple/DiffuCoder-7B-Base>`__
- **CLaRa** (late 2025): Retrieval and generation family joining document compression and reasoning in continuous latent space.
  `Base <https://huggingface.co/apple/CLaRa-7B-Base>`__ |
  `Base-16 <https://huggingface.co/apple/CLaRa-7B-Base-16>`__ |
  `Instruct <https://huggingface.co/apple/CLaRa-7B-Instruct>`__ |
  `E2E <https://huggingface.co/apple/CLaRa-7B-E2E>`__
- **SimpleSD** (2026): Self-distillation models and recipe for more efficient code generation (``SimpleSD-4B-instruct``, ``SimpleSD-4B-thinking``, ``SimpleSD-30B-instruct``).
  `Hugging Face organization <https://huggingface.co/apple>`__


3. Vision-Language & Vision Encoders
------------------------------------

**Released:** 2024 - 2026

Low-latency multimodal models and image encoders built for mobile and Apple Silicon inference.

- **FastVLM** (2025): Efficient vision-language models using a ``FastViTHD`` hybrid vision encoder, with PyTorch, MLX, and Core ML exports.
  `GitHub <https://github.com/apple/ml-fastvlm>`__ |
  `Collection <https://huggingface.co/collections/apple/fastvlm>`__ |
  `0.5B <https://huggingface.co/apple/FastVLM-0.5B>`__ |
  `1.5B <https://huggingface.co/apple/FastVLM-1.5B>`__ |
  `7B <https://huggingface.co/apple/FastVLM-7B>`__
- **LensVLM** (September 2026): ``9B`` vision-language model that reads long documents as compressed page images and zooms in on demand (research-only license).
  `GitHub <https://github.com/apple-aiml-research/ml-lensvlm>`__ |
  `Hugging Face <https://huggingface.co/apple/LensVLM-9B>`__
- **MobileCLIP & MobileCLIP2** (2024 - 2025): Fast dual-encoder image-text models for zero-shot classification and retrieval.
  `GitHub <https://github.com/apple/ml-mobileclip>`__ |
  `Hugging Face <https://huggingface.co/models?search=apple/mobileclip>`__
- **AIM & AIMv2** (2024): Autoregressive vision encoders (``0.3B`` to ``7B``) with PyTorch, JAX, and MLX backends.
  `GitHub <https://github.com/apple/ml-aim>`__ |
  `Hugging Face <https://huggingface.co/models?search=apple/aimv2>`__


4. 3D, Depth Estimation, Video & Generative Flow Models
-------------------------------------------------------

**Released:** 2024 - November 2026

Open-weight vision and generative models for metric depth, 3D reconstruction, video synthesis, and normalizing-flow generation.

- **Depth Pro** (2024): Zero-shot metric monocular depth and focal-length estimation.
  `GitHub <https://github.com/apple/ml-depth-pro>`__ |
  `Collection <https://huggingface.co/collections/apple/depthpro-models>`__ |
  `DepthPro <https://huggingface.co/apple/DepthPro>`__ |
  `DepthPro-hf <https://huggingface.co/apple/DepthPro-hf>`__
- **Depth Pro 2** (November 2026): Adds temporal consistency for video, in four sizes (research-only license).
  `GitHub <https://github.com/apple-aiml-research/ml-depth-pro-2>`__ |
  `DepthPro2 <https://huggingface.co/apple/DepthPro2>`__ |
  `B <https://huggingface.co/apple/DepthPro2-B>`__ |
  `H <https://huggingface.co/apple/DepthPro2-H>`__ |
  `Core ML <https://huggingface.co/apple/DepthPro2-coreml>`__
- **SHARP** (2025): Single-image 3D Gaussian splatting view synthesis.
  `Hugging Face <https://huggingface.co/apple/Sharp>`__
- **Luce** (2026): Relightable PBR 3D asset generation.
  `GitHub organization <https://github.com/apple-aiml-research>`__
- **FastFrames** (November 2026): Interactive-latency text-to-video generation, ``S`` (1.3B) and ``L`` (14B).
  `GitHub <https://github.com/apple-aiml-research/ml-fastframes>`__ |
  `S <https://huggingface.co/apple/FastFrames-S>`__ |
  `L <https://huggingface.co/apple/FastFrames-L>`__
- **STARFlow, STARFlow-V & STARFlow2** (2025 - 2026): Scalable normalizing-flow models for image, video, and unified multimodal generation.
  `STARFlow <https://huggingface.co/apple/starflow>`__


5. Open-Source Frameworks, Core ML & Open Datasets
--------------------------------------------------

Apple's core open-source ML frameworks, Core ML packages, and open curation datasets and benchmarks.

- **MLX & MLX-LM**: Array and model framework for unified-memory training and inference on Apple Silicon.
  `MLX <https://github.com/ml-explore/mlx>`__ |
  `MLX-LM <https://github.com/ml-explore/mlx-lm>`__
- **CoreNet**: Deep neural network training library used to train OpenELM and vision models.
  `GitHub <https://github.com/apple/corenet>`__
- **Core ML Gallery Models**: Official Core ML conversions, including ``coreml-stable-diffusion``, ``coreml-mobileclip``, and ``coreml-depth-anything-v2``.
  `Hugging Face organization <https://huggingface.co/apple>`__
- **Open Datasets & Benchmarks**:
  `GSM-Symbolic <https://huggingface.co/datasets/apple/GSM-Symbolic>`__ |
  `FLAIR <https://huggingface.co/datasets/apple/flair>`__ |
  `TiC-DataComp <https://huggingface.co/datasets/apple/TiC-DataComp>`__ |
  ``DCLM``, ``DFN`` / ``DFNDR``, ``DataComp`` / ``DataCompDR``, and ``TiC-CLIP`` (see the org's
  `Hugging Face collections <https://huggingface.co/apple/collections>`__)
  
--------------------------------------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3

