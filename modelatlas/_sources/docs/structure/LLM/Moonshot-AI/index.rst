=============
Moonshot AI
=============

Open-weight Kimi models from Moonshot AI, listed newest first.

- Hugging Face organization: https://huggingface.co/moonshotai
- GitHub organization: https://github.com/MoonshotAI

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
     - Kimi K3 & K3.1
     - Jul - Nov 2026
     - 2.8T multimodal agentic MoE models
   * - 2
     - Kimi K2
     - 2025 - Jun 2026
     - 1T-class MoE language and multimodal models
   * - 3
     - Kimi-Dev
     - 2025
     - Software engineering and issue resolution
   * - 4
     - Kimi-Linear & Moonlight
     - 2025
     - Efficient MoE architectures
   * - 5
     - Kimi-VL, MoonViT & Kimi-Audio
     - 2025
     - Vision-language, vision encoders, audio


1. Kimi K3 & K3.1 Frontier Multimodal MoE Models
------------------------------------------------

**Released:** July - November 2026

Open-weight 3-trillion-parameter-class natively multimodal agentic MoE models built on Kimi Delta Attention (``KDA``), Attention Residuals (``AttnRes``), and Stable LatentMoE (``2.8T`` total / ``104B`` active, 896 experts with top-16 routing plus 2 shared, ``1M`` context, ``MoonViT-V2`` vision encoder, ``MXFP4`` weights with ``MXFP8`` activations). Closed API-only models such as ``Kimi K2.8 Preview``, the ``Kimi K3.1 Pro Highspeed`` API tier, ``Kimi-k1.5``, and ``Kimi-Researcher`` are excluded.

- **Kimi K3.1 Pro** (announced October 2026, weights released early November 2026): ``2.8T`` total / ``104B`` active multimodal agentic MoE. It adds a learned indexer (``Gated DSA``) to its 24 gated MLA layers and is post-trained with large-scale joint RL across coding, 3D creation, and financial research. Context is ``1,048,576`` tokens.
  `Hugging Face <https://huggingface.co/moonshotai/Kimi-K3.1-Pro>`__
- **Kimi K3** (announced July 16, 2026, weights released by July 27, 2026): Flagship open-weight multimodal MoE combining ``69`` ``KDA`` and ``24`` Gated MLA layers (a 3:1 cycle), under the Kimi K3 License.
  `Hugging Face <https://huggingface.co/moonshotai/Kimi-K3>`__


2. Kimi K2 Trillion-Parameter MoE Series
----------------------------------------

**Released:** 2025 - June 2026 | **License:** Modified MIT |
`GitHub <https://github.com/MoonshotAI/Kimi-K2>`__

Open-weight 1-trillion-parameter-class MoE language and multimodal models (``1T`` to ``1.04T`` total / ``32B`` active, 384 experts with 8 routed + 1 shared per token, ``256K`` context via YaRN) trained with the MuonClip optimizer.

- **Kimi K2.7 Code** (June 2026): ``1T`` open-weight coding and software engineering model for multi-step tool invocation and agentic workflows.
  `Hugging Face <https://huggingface.co/moonshotai/Kimi-K2.7-Code>`__
- **Kimi K2.6** (April 2026): ``1.04T`` natively multimodal MoE with Thinking and Instant modes and a ``MoonViT-3D`` (``~400M``) vision-video encoder.
  `Hugging Face <https://huggingface.co/moonshotai/Kimi-K2.6>`__
- **Kimi K2.5** (January 2026): ``1T`` natively multimodal vision-language MoE with Thinking and Instant modes across text, image, and video.
  `Hugging Face <https://huggingface.co/moonshotai/Kimi-K2.5>`__
- **Kimi K2 Thinking** (November 2025): ``1T`` reasoning checkpoint with native ``INT4`` Quantization-Aware Training (``QAT``) for 200 to 300 consecutive tool calls.
  `Hugging Face <https://huggingface.co/moonshotai/Kimi-K2-Thinking>`__
- **Kimi K2 Base & Instruct** (2025): Initial ``1T`` base and post-trained instruct checkpoints.
  `Base <https://huggingface.co/moonshotai/Kimi-K2-Base>`__ |
  `Instruct <https://huggingface.co/moonshotai/Kimi-K2-Instruct>`__ |
  `Instruct-0905 <https://huggingface.co/moonshotai/Kimi-K2-Instruct-0905>`__


3. Kimi-Dev Software Engineering & Issue Resolution Models
----------------------------------------------------------

**Released:** 2025 | **License:** MIT | `GitHub <https://github.com/MoonshotAI/Kimi-Dev>`__

Open-source software engineering LLMs optimized via large-scale reinforcement learning in Docker environments for repository localization, bug repair, and test generation.

- **Kimi-Dev-72B**: ``72B`` coding model built on ``Qwen2.5-72B`` for repository-level issue resolution on SWE-bench.
  `Hugging Face <https://huggingface.co/moonshotai/Kimi-Dev-72B>`__


4. Kimi-Linear & Moonlight Efficient MoE Architectures
------------------------------------------------------

**Released:** 2025

Compute-efficient MoE models demonstrating hybrid linear attention (``Kimi Delta Attention``) and scaled ``Muon`` optimizer training.

- **Kimi-Linear-48B-A3B**: ``48B`` total / ``3B`` active hybrid linear-attention MoE supporting ``1M``-token contexts with up to 75% KV-cache reduction.
  `GitHub <https://github.com/MoonshotAI/Kimi-Linear>`__ |
  `Instruct <https://huggingface.co/moonshotai/Kimi-Linear-48B-A3B-Instruct>`__ |
  `Base <https://huggingface.co/moonshotai/Kimi-Linear-48B-A3B-Base>`__
- **Moonlight-16B-A3B**: ``16B`` total / ``3B`` active MoE trained on ``5.7T`` tokens, demonstrating scalable Muon optimization.
  `GitHub <https://github.com/MoonshotAI/Moonlight>`__ |
  `Moonlight-16B-A3B <https://huggingface.co/moonshotai/Moonlight-16B-A3B>`__ |
  `Instruct <https://huggingface.co/moonshotai/Moonlight-16B-A3B-Instruct>`__


5. Kimi-VL, MoonViT & Kimi-Audio Multimodal Models
--------------------------------------------------

**Released:** 2025

Compact vision-language models, native-resolution vision encoders, and unified speech-audio foundation models.

- **Kimi-VL-A3B series**: ``16B`` total / ``2.8B`` active MoE vision-language models with native-resolution visual perception and long-horizon multimodal thinking.
  `GitHub <https://github.com/MoonshotAI/Kimi-VL>`__ |
  `Instruct <https://huggingface.co/moonshotai/Kimi-VL-A3B-Instruct>`__ |
  `Thinking <https://huggingface.co/moonshotai/Kimi-VL-A3B-Thinking>`__ |
  `Thinking-2506 <https://huggingface.co/moonshotai/Kimi-VL-A3B-Thinking-2506>`__
- **MoonViT-SO-400M**: ``400M`` native-resolution Vision Transformer feature extraction backbone.
  `Hugging Face <https://huggingface.co/moonshotai/MoonViT-SO-400M>`__
- **Kimi-Audio-7B series**: Universal ``7B`` (``10B`` total with detokenizer) audio foundation models for ASR, audio QA, emotion and sound classification, and low-latency end-to-end speech conversation, alongside ``Kimi-Audio-Evalkit``.
  `GitHub <https://github.com/MoonshotAI/Kimi-Audio>`__ |
  `Kimi-Audio-7B <https://huggingface.co/moonshotai/Kimi-Audio-7B>`__ |
  `Instruct <https://huggingface.co/moonshotai/Kimi-Audio-7B-Instruct>`__
   