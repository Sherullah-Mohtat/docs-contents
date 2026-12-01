==========
DeepSeek
==========

Open-weight models from DeepSeek, listed by model family.

- Hugging Face organization: https://huggingface.co/deepseek-ai
- GitHub organization: https://github.com/deepseek-ai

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
     - DeepSeek-V
     - 2024 - Oct 2026
     - Flagship general-purpose and agentic MoE models
   * - 2
     - DeepSeek-R1
     - 2025
     - Reasoning models and distilled checkpoints
   * - 3
     - DeepSeek-Coder
     - 2023 - 2024
     - Code generation and completion
   * - 4
     - Math & Prover
     - 2024 - 2025
     - Competition math and Lean 4 theorem proving
   * - 5
     - VL, Janus & OCR
     - 2024 - 2025
     - Vision-language, unified multimodal, document parsing
   * - 6
     - DeepSeek-LLM
     - 2023
     - Early dense bilingual models


1. Flagship General & Frontier MoE Models (DeepSeek-V Series)
-------------------------------------------------------------

**Released:** 2024 - October 2026

Frontier general-purpose text generation, long-context processing (``128K`` to ``1M`` tokens), complex coding, and multi-step agentic tool use.

- **DeepSeek-V4.1-Flash** (September 10, 2026; refreshed October 2026): ``552B`` multimodal MoE using a Causal Encoder-Decoder architecture (``8B`` active during prefill / ``16B`` during decode), with native visual understanding and a ``1M`` context window. DeepSeek says it outperforms V4-Pro and is phasing out V4-Pro on the API.
  `Hugging Face <https://huggingface.co/deepseek-ai/DeepSeek-V4.1-Flash>`__
- **DeepSeek-V4** (April 24, 2026): ``1M``-context MoE models using DeepSeek Sparse Attention (DSA), with three reasoning-effort modes.
  `Collection <https://huggingface.co/collections/deepseek-ai/deepseek-v4>`__ |
  `V4-Pro <https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro>`__ (``1.6T`` total / ``49B`` active) |
  `V4-Pro-Base <https://huggingface.co/deepseek-ai/DeepSeek-V4-Pro-Base>`__ |
  `V4-Flash <https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash>`__ (``284B`` total / ``13B`` active) |
  `V4-Flash-Base <https://huggingface.co/deepseek-ai/DeepSeek-V4-Flash-Base>`__
- **DeepSeek-V3.2 & V3.2-Speciale** (December 2025): Efficient reasoning and agentic MoE models, with ``V3.2-Exp`` as the earlier experimental release and high-compute ``Speciale`` for deep reasoning.
  `GitHub <https://github.com/deepseek-ai/DeepSeek-V3.2-Exp>`__ |
  `V3.2 <https://huggingface.co/deepseek-ai/DeepSeek-V3.2>`__ |
  `V3.2-Exp <https://huggingface.co/deepseek-ai/DeepSeek-V3.2-Exp>`__ |
  `V3.2-Speciale <https://huggingface.co/deepseek-ai/DeepSeek-V3.2-Speciale>`__
- **DeepSeek-V3, V3-0324 & V3.1** (December 2024 - August 2025): ``671B`` to ``685B`` total / ``37B`` active MoE foundation and chat checkpoints with Multi-Head Latent Attention (MLA) and auxiliary-loss-free load balancing.
  `GitHub <https://github.com/deepseek-ai/DeepSeek-V3>`__ |
  `V3-Base <https://huggingface.co/deepseek-ai/DeepSeek-V3-Base>`__ |
  `V3 <https://huggingface.co/deepseek-ai/DeepSeek-V3>`__ |
  `V3-0324 <https://huggingface.co/deepseek-ai/DeepSeek-V3-0324>`__ |
  `V3.1 <https://huggingface.co/deepseek-ai/DeepSeek-V3.1>`__
- **DeepSeek-V2 & V2.5** (2024): Earlier ``236B`` total / ``21B`` active MoE models, plus ``V2-Lite`` (``16B``).
  `GitHub <https://github.com/deepseek-ai/DeepSeek-V2>`__ |
  `V2 <https://huggingface.co/deepseek-ai/DeepSeek-V2>`__ |
  `V2-Lite <https://huggingface.co/deepseek-ai/DeepSeek-V2-Lite>`__ |
  `V2.5 <https://huggingface.co/deepseek-ai/DeepSeek-V2.5>`__


2. Dedicated Reasoning & Distilled Models (DeepSeek-R1 Series)
--------------------------------------------------------------

**Released:** 2025 | **License:** MIT | `GitHub <https://github.com/deepseek-ai/DeepSeek-R1>`__

Chain-of-thought reasoning, mathematical problem-solving, competitive programming, and verifiable step-by-step inference.

- **Full-scale R1 models**:
  `R1-Zero <https://huggingface.co/deepseek-ai/DeepSeek-R1-Zero>`__ (pure RL-trained reasoning) |
  `R1 <https://huggingface.co/deepseek-ai/DeepSeek-R1>`__ (``671B`` / ``684B`` MoE) |
  `R1-0528 <https://huggingface.co/deepseek-ai/DeepSeek-R1-0528>`__
- **DeepSeek-R1-Distill checkpoints**: Dense distilled reasoning models on Qwen and Llama backbones (``1.5B``, ``7B``, ``8B``, ``14B``, ``32B``, ``70B``).
  `Hugging Face models <https://huggingface.co/models?search=deepseek-ai/DeepSeek-R1-Distill>`__


3. Code Generation & Completion Models (DeepSeek-Coder Series)
--------------------------------------------------------------

**Released:** 2023 - 2024

Software engineering, repository-level code completion, bug fixing, and code instruction following.

- **DeepSeek-Coder-V2**: Open-weight MoE code models (``16B`` Lite and ``236B``) supporting 338 programming languages and ``128K`` context.
  `GitHub <https://github.com/deepseek-ai/DeepSeek-Coder-V2>`__ |
  `Lite-Instruct <https://huggingface.co/deepseek-ai/DeepSeek-Coder-V2-Lite-Instruct>`__ |
  `Instruct <https://huggingface.co/deepseek-ai/DeepSeek-Coder-V2-Instruct>`__
- **DeepSeek-Coder (v1)**: Dense ``Base`` and ``Instruct`` checkpoints at ``1.3B``, ``5.7B``, ``6.7B``, ``7B``, and ``33B``.
  `GitHub <https://github.com/deepseek-ai/DeepSeek-Coder>`__ |
  `Hugging Face models <https://huggingface.co/models?search=deepseek-ai/deepseek-coder>`__


4. Mathematics & Formal Theorem-Proving Models
----------------------------------------------

**Released:** 2024 - 2025

Competition mathematics (``DeepSeek-Math``) and formal proof generation in Lean 4 (``DeepSeek-Prover``).

- **DeepSeek-Math** (``7B``): ``Base``, ``Instruct``, and ``RL`` checkpoints trained with Group Relative Policy Optimization (GRPO).
  `GitHub <https://github.com/deepseek-ai/DeepSeek-Math>`__ |
  `Hugging Face models <https://huggingface.co/models?search=deepseek-ai/deepseek-math>`__
- **DeepSeek-Prover** (``V1``, ``V1.5``, ``V2``): Open-weight models for automated formal theorem proving.
  `Prover-V1.5 <https://github.com/deepseek-ai/DeepSeek-Prover-V1.5>`__ |
  `Prover-V2 <https://github.com/deepseek-ai/DeepSeek-Prover-V2>`__ |
  `Hugging Face models <https://huggingface.co/models?search=deepseek-ai/DeepSeek-Prover>`__


5. Multimodal, Vision-Language & OCR Models
-------------------------------------------

**Released:** 2024 - 2025

Visual question answering, unified multimodal understanding and image generation, and OCR / document parsing.

- **DeepSeek-VL & DeepSeek-VL2**: Vision-language models (``Tiny``, ``Small``, and full ``DeepSeek-VL2`` MoE variants).
  `VL <https://github.com/deepseek-ai/DeepSeek-VL>`__ |
  `VL2 <https://github.com/deepseek-ai/DeepSeek-VL2>`__ |
  `Hugging Face models <https://huggingface.co/models?search=deepseek-ai/deepseek-vl>`__
- **Janus & Janus-Pro** (``1B`` / ``7B``): Unified multimodal understanding and text-to-image generation.
  `GitHub <https://github.com/deepseek-ai/Janus>`__ |
  `Janus-Pro-7B <https://huggingface.co/deepseek-ai/Janus-Pro-7B>`__ |
  `Janus-Pro-1B <https://huggingface.co/deepseek-ai/Janus-Pro-1B>`__
- **DeepSeek-OCR**: Open-weight OCR and visual document text compression/extraction.
  `GitHub <https://github.com/deepseek-ai/DeepSeek-OCR>`__ |
  `Hugging Face <https://huggingface.co/deepseek-ai/DeepSeek-OCR>`__


6. Foundational Dense LLMs (DeepSeek-LLM)
-----------------------------------------

**Released:** 2023 | `GitHub <https://github.com/deepseek-ai/DeepSeek-LLM>`__

Early general-purpose English and Chinese bilingual pretraining and chat alignment.

- **DeepSeek-LLM checkpoints**:
  `7b-base <https://huggingface.co/deepseek-ai/deepseek-llm-7b-base>`__ |
  `7b-chat <https://huggingface.co/deepseek-ai/deepseek-llm-7b-chat>`__ |
  `67b-base <https://huggingface.co/deepseek-ai/deepseek-llm-67b-base>`__ |
  `67b-chat <https://huggingface.co/deepseek-ai/deepseek-llm-67b-chat>`__

---------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3

