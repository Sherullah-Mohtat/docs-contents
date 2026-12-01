===========
ByteDance
===========

Open-weight models and tooling from ByteDance Seed and ByteDance Research, listed by category.

- Hugging Face (Seed team): https://huggingface.co/ByteDance-Seed
- Hugging Face (research): https://huggingface.co/bytedance-research
- GitHub (Seed team): https://github.com/ByteDance-Seed
- GitHub (ByteDance): https://github.com/bytedance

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
     - Language, Reasoning & Math
     - 2025
     - Seed-OSS-36B, BFS-Prover, AHN adapters
   * - 2
     - Code Models
     - 2025 - 2026
     - Seed-Coder, Stable-DiffCoder
   * - 3
     - GUI & Computer-Use Agents
     - 2025
     - UI-TARS
   * - 4
     - Multimodal, Vision & 3D
     - 2025 - 2026
     - Lance, BAGEL, MammothModa, Depth-Anything-3
   * - 5
     - Training, Inference & Research Tooling
     - Various
     - VeOmni, Triton-distributed


1. Open-Weight Language, Reasoning & Math Models
------------------------------------------------

Open-weight language, formal reasoning, and architectural adaptation checkpoints from ByteDance Seed.

- **Seed-OSS-36B** (August 2025): ``36B`` dense causal language model under Apache 2.0 (trained on 12T tokens) with up to a ``512K`` native context window, adjustable thinking-budget control, and multilingual/agentic capabilities. ``Base-woSyn`` was trained without synthetic instruction data.
  `GitHub <https://github.com/ByteDance-Seed/seed-oss>`__ |
  `Collection <https://huggingface.co/collections/ByteDance-Seed/seed-oss>`__ |
  `Instruct <https://huggingface.co/ByteDance-Seed/Seed-OSS-36B-Instruct>`__ |
  `Base <https://huggingface.co/ByteDance-Seed/Seed-OSS-36B-Base>`__ |
  `Base-woSyn <https://huggingface.co/ByteDance-Seed/Seed-OSS-36B-Base-woSyn>`__
- **BFS-Prover-V1-7B**: Open-weight formal theorem-proving model (``~7B`` to ``8B`` scale).
  `Collection <https://huggingface.co/collections/ByteDance-Seed/bfs-prover>`__
- **AHN Hybrid Attention Adapters**: Modules for morphing existing instruction models into hybrid attention architectures, including ``AHN-Mamba2``, ``AHN-DN``, and ``AHN-GDN`` checkpoints for ``Qwen-2.5-Instruct`` (``3B``, ``7B``, ``14B``).
  `Collection <https://huggingface.co/collections/ByteDance-Seed/ahn>`__
- **Additional language & research checkpoints**: Includes ``academic-ds-9B``.
  `Hugging Face organization <https://huggingface.co/ByteDance-Seed>`__


2. Open-Source Code Models
--------------------------

Open-source and open-weight models for software engineering and code generation.

- **Seed-Coder** (May 2025): Code LLM family with LLM-curated training pipelines, across ``Base``, ``Instruct`` (``8B``, ``32K`` context), and reasoning checkpoints.
  `GitHub <https://github.com/ByteDance-Seed/Seed-Coder>`__ |
  `Collection <https://huggingface.co/collections/ByteDance-Seed/seed-coder>`__
- **Stable-DiffCoder-8B-Instruct**: Open-weight diffusion-based code generation checkpoint.
  `Collection <https://huggingface.co/collections/ByteDance-Seed/stable-diffcoder>`__


3. Open-Weight GUI & Computer-Use Agents
----------------------------------------

Open-weight models for graphical user interface grounding and computer-use automation.

- **UI-TARS**: GUI grounding and agent checkpoints, including ``UI-TARS-7B``, ``UI-TARS-7B-SFT``, ``UI-TARS-7B-DPO``, and ``UI-TARS-72B-DPO``.
  `GitHub <https://github.com/bytedance/UI-TARS>`__ |
  `7B-DPO <https://huggingface.co/ByteDance-Seed/UI-TARS-7B-DPO>`__ |
  `72B-DPO <https://huggingface.co/ByteDance-Seed/UI-TARS-72B-DPO>`__


4. Open-Weight Multimodal, Vision & 3D Models
---------------------------------------------

Open-source and open-weight models spanning unified multimodal understanding and generation, image editing, video, and depth estimation.

- **Lance** (May 2026): ``3B`` native unified multimodal model trained from scratch for image and video understanding, generation, and editing. A research project, with fine-tuning code released June 2026.
  `GitHub <https://github.com/bytedance/Lance>`__ |
  `Hugging Face <https://huggingface.co/bytedance-research/Lance>`__
- **BAGEL & BAGEL-7B-MoT**: Open-source unified multimodal model and Mixture-of-Transformers checkpoint.
  `GitHub <https://github.com/ByteDance-Seed/Bagel>`__ |
  `BAGEL-7B-MoT <https://huggingface.co/ByteDance-Seed/BAGEL-7B-MoT>`__
- **MammothModa** (``MammothModa2-Preview``, ``MammothModa2-Dev``, ``MammothModa2.5``): Multimodal generation and editing models (built on ``Qwen3VL-8B``) with inference code.
  `GitHub <https://github.com/bytedance/mammothmoda>`__ |
  `Hugging Face <https://huggingface.co/bytedance-research>`__
- **Depth-Anything-3**: Monocular depth estimation repository.
  `GitHub <https://github.com/ByteDance-Seed/Depth-Anything-3>`__
- **Seed1.5-VL**: Vision-language foundation model repository under ByteDance Seed.
  `GitHub <https://github.com/ByteDance-Seed/Seed1.5-VL>`__
- **VINCIE**: Codebase for in-context image editing from video.
  `GitHub <https://github.com/ByteDance-Seed/VINCIE>`__ |
  `Collection <https://huggingface.co/collections/ByteDance-Seed/vincie>`__
- **Additional vision, multimodal & video repositories**: ``TokenFlow-XL``, ``LLaVA-OV`` (``7B`` / ``72B``), ``LLaVA-NeXT-34B``, ``GroundingGPT``, ``Bernini-Diffusers-v2``, ``UniVR-34B-Planning``, and ``Sa2VA-LLaVA-1.5-7B``.
  `Hugging Face (ByteDance) <https://huggingface.co/ByteDance>`__ |
  `Hugging Face (research) <https://huggingface.co/bytedance-research>`__


5. Open-Source Training, Inference & Research Tooling
-----------------------------------------------------

Distributed training frameworks, parallel GPU kernels, and open research toolkits.

- **VeOmni**: Apache 2.0 distributed model-centric training framework for scaling multi-modality models.
  `GitHub <https://github.com/ByteDance-Seed/VeOmni>`__
- **Triton-distributed**: MIT-licensed distributed compiler and parallel kernel toolkit.
  `GitHub <https://github.com/ByteDance-Seed/Triton-distributed>`__
- **Additional open research repos**: ``m3-agent``, ``EdgeBench`` (Apache 2.0), ``SAE-interprets-MoE`` (Apache 2.0), ``Cola2`` (Apache 2.0), ``GenFirst`` (Apache 2.0), ``RLEC`` (Apache 2.0), ``felis``, and ``byteff2`` (Apache 2.0).
  `ByteDance-Seed <https://github.com/ByteDance-Seed>`__ |
  `bytedance <https://github.com/bytedance>`__
  
-------------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   