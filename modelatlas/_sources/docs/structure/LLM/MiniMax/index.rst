=========
MiniMax
=========

Open-weight models from MiniMax, listed newest first. Closed API-only products such as ``Speech-02``, ``Hailuo-02`` / ``Video-01``, and ``Music-01`` are excluded.

- Hugging Face organization: https://huggingface.co/MiniMaxAI
- GitHub organization: https://github.com/MiniMax-AI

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
     - MiniMax-M3
     - June 2026
     - Natively multimodal 428B MoE with 1M context
   * - 2
     - MiniMax-M2
     - Oct 2025 - Apr 2026
     - Agentic and coding MoE models
   * - 3
     - MiniMax-M1
     - June 2025
     - Hybrid-attention reasoning models
   * - 4
     - MiniMax-01
     - January 2025
     - Lightning Attention foundation and vision-language models
   * - 5
     - Vision Models
     - Various
     - Visual representation backbones
   * - 6
     - Repositories & Tooling
     - Various
     - Deployment code, benchmarks, and agent environments


1. MiniMax-M3 Open Multimodal Frontier Model
--------------------------------------------

**Released:** June 2026

- **MiniMax-M3**: Natively multimodal sparse MoE vision-language model (``~428B`` total / ``~23B`` active) accepting text, image, and video input, with a ``1M``-token context window. The language backbone derives from MiniMax-M2.7 (60 layers, 128 experts) and uses MiniMax Sparse Attention (MSA). Targeted at coding, long-horizon agentic work, and desktop use. A ``MXFP8`` variant is also published.
  `Hugging Face <https://huggingface.co/MiniMaxAI/MiniMax-M3>`__ |
  `MXFP8 <https://huggingface.co/MiniMaxAI/MiniMax-M3-MXFP8>`__


2. MiniMax-M2 Agentic & Coding MoE Series
-----------------------------------------

**Released:** October 2025 - April 2026

Compact, high-throughput MoE language models (``229B`` to ``230B`` total / ``10B`` active per token) for end-to-end software engineering, multi-step tool calling, and autonomous agent harnesses.

- **MiniMax-M2.7** (announced March 18, 2026; weights released April 12, 2026): Self-evolving ``229B`` total / ``10B`` active MoE for building and optimizing complex agent harnesses, Agent Teams, complex Skills, and multi-round Office Suite editing. Weights are in ``F32``, ``BF16``, and ``F8_E4M3`` formats, under the MiniMax-M2.7 License (non-commercial per press coverage, so commercial use needs permission from MiniMax).
  `Hugging Face <https://huggingface.co/MiniMaxAI/MiniMax-M2.7>`__ |
  `GitHub <https://github.com/MiniMax-AI/MiniMax-M2.7>`__
- **MiniMax-M2.5** (February 2026): High-speed ``229B`` total / ``10B`` active MoE with architect-level spec planning, full-stack development across 10+ languages, and deep-search reasoning.
  `Hugging Face <https://huggingface.co/MiniMaxAI/MiniMax-M2.5>`__
- **MiniMax-M2.1** (2025): Upgraded ``229B`` / ``10B`` checkpoint for multilingual software engineering, VIBE full-stack benchmarks, and multi-step office workflows.
  `Hugging Face <https://huggingface.co/MiniMaxAI/MiniMax-M2.1>`__
- **MiniMax-M2** (2025): Initial ``229B`` to ``230B`` / ``10B`` active MoE for coding-run-fix loops, terminal and IDE agents, and low-latency local deployment.
  `Hugging Face <https://huggingface.co/MiniMaxAI/MiniMax-M2>`__ |
  `GitHub <https://github.com/MiniMax-AI/MiniMax-M2>`__


3. MiniMax-M1 Hybrid-Attention Reasoning Models
-----------------------------------------------

**Released:** June 2025 | `GitHub <https://github.com/MiniMax-AI/MiniMax-M1>`__

Large-scale open-weight hybrid MoE reasoning models (``456B`` total / ``45.9B`` active) combining Lightning Attention with softmax attention and Reinforcement Learning (CISPO) for long-horizon test-time compute.

- **MiniMax-M1-80k**: Extended thinking checkpoint with an ``80K``-token thinking budget and up to ``1M``-token input context.
  `Hugging Face <https://huggingface.co/MiniMaxAI/MiniMax-M1-80k>`__ |
  `-hf <https://huggingface.co/MiniMaxAI/MiniMax-M1-80k-hf>`__
- **MiniMax-M1-40k**: Checkpoint tuned for a ``40K``-token thinking budget and ``1M``-token context.
  `Hugging Face <https://huggingface.co/MiniMaxAI/MiniMax-M1-40k>`__ |
  `-hf <https://huggingface.co/MiniMaxAI/MiniMax-M1-40k-hf>`__


4. MiniMax-01 Foundation & Vision-Language Models
-------------------------------------------------

**Released:** January 2025 | `GitHub <https://github.com/MiniMax-AI/MiniMax-01>`__

First-generation Lightning Attention MoE foundation models (``456B`` total / ``45.9B`` active, 32 experts with top-2 routing) scaling natively up to a ``4M``-token context window.

- **MiniMax-Text-01**: ``456B`` MoE language model using hybrid Lightning Attention (7 Lightning Attention layers per softmax attention layer) for ultra-long-context agentic tasks.
  `Hugging Face <https://huggingface.co/MiniMaxAI/MiniMax-Text-01>`__ |
  `-hf <https://huggingface.co/MiniMaxAI/MiniMax-Text-01-hf>`__
- **MiniMax-VL-01**: ``456B`` multimodal model pairing a ``303M`` Vision Transformer (ViT) encoder with ``MiniMax-Text-01`` for high-resolution visual understanding and long-context multimodal reasoning.
  `Hugging Face <https://huggingface.co/MiniMaxAI/MiniMax-VL-01>`__


5. Visual Representation & Vision Foundation Models
---------------------------------------------------

- **VTP-Large-f16d64**: ``0.7B`` (``731.6M``) image feature extraction and visual representation backbone.
  `Hugging Face <https://huggingface.co/MiniMaxAI/VTP-Large-f16d64>`__


6. Open-Source Repositories, Benchmarks & Deployment Tooling
------------------------------------------------------------

Official open-source codebases, long-context evaluation suites, and interactive web environments.

- **MiniMax-AI/MiniMax-M2, MiniMax-M1 & MiniMax-01**: Deployment recipes for ``SGLang``, ``vLLM``, ``Transformers``, ``llama.cpp``, and tool-calling integrations.
  `MiniMax-M2 <https://github.com/MiniMax-AI/MiniMax-M2>`__ |
  `MiniMax-M1 <https://github.com/MiniMax-AI/MiniMax-M1>`__ |
  `MiniMax-01 <https://github.com/MiniMax-AI/MiniMax-01>`__
- **OpenRoom & MR-NIAH**: Open-source interactive Web GUI agent environment (``OpenRoom``, released with M2.7) and a multi-round needle-in-a-haystack long-context benchmark.
  `OpenRoom <https://openroom.ai>`__ |
  `MR-NIAH <https://huggingface.co/datasets/MiniMaxAI/MR-NIAH>`__


