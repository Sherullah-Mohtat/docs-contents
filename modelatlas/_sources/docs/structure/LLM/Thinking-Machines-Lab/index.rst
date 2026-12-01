=============================
Thinking Machines Lab
=============================

Open-weight Inkling models from Thinking Machines Lab (``thinkingmachines``), listed newest first. Hosted-only preview services without open weights, such as ``TML-Interaction-Small`` (a realtime duplex voice preview on Tinker), are excluded.

- Hugging Face organization: https://huggingface.co/thinkingmachines
- Inkling blog post (Hugging Face): https://huggingface.co/blog/thinkingmachines-inkling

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
     - Inkling 2
     - November 2026
     - Multimodal MoE models and a looped-depth compact model
   * - 2
     - Inkling 1.0
     - July - November 2026
     - First open-weight multimodal MoE models, controllable thinking effort


1. Inkling 2 Series: Open-Weights Multimodal & Looped Reasoning Models
----------------------------------------------------------------------

**Released:** November 2026 | **License:** Apache 2.0

Second-generation open-weight sparse Mixture-of-Experts (MoE) multimodal reasoning, agentic coding, and looped recurrent-depth models. Inkling 2 Small first launched on Thinking Machines' Tinker platform with closed weights on November 5, 2026, and the weights were released after external safety testing and red-teaming.

- **Inkling 2 Small** (weights released November 12, 2026): ``594B`` total / ``17B`` active sparse MoE for coding assistants, agentic tool use, RAG, and conversation, with text and image input. The main checkpoint is ``NVFP4`` and a separate ``MXFP8`` checkpoint is published.
  `Inkling-2-Small <https://huggingface.co/thinkingmachines/Inkling-2-Small>`__ |
  `MXFP8 <https://huggingface.co/thinkingmachines/Inkling-2-Small-MXFP8>`__
- **Inkling 2 Mini**: Compact multimodal MoE for local laptops and single GPUs (``128`` experts, top-8 routing). Its middle 12 layers loop with shared weights (three passes in the docs I saw, for ``48`` layer applications per token) to scale reasoning depth per token. The research variant is named ``TML-d24-varloop-research``.
  `Hugging Face organization <https://huggingface.co/thinkingmachines>`__


2. Inkling 1.0 Series: First-Generation Multimodal MoE Models
-------------------------------------------------------------

**Released:** July - November 2026 | `Collection and blog <https://huggingface.co/blog/thinkingmachines-inkling>`__

First-generation open-weight native multimodal (text, image, and audio) sparse MoE foundation models with ``1M``-token context and continuous controllable ``thinking effort`` trained with large-scale asynchronous reinforcement learning. Thinking Machines' first model trained from scratch.

- **Inkling** (July 15, 2026): Flagship ``975B`` total / ``41B`` active MoE (``66`` layers, ``256`` routed experts + ``2`` shared, top-6 routing) that natively processes text, images, and audio with up to ``1M`` tokens. Published in ``BF16``, ``MXFP8``, and ``NVFP4``. NVFP4 reduces the hardware bar from about 2 TB of aggregate VRAM to about 600 GB.
  `Inkling <https://huggingface.co/thinkingmachines/Inkling>`__ |
  `NVFP4 <https://huggingface.co/thinkingmachines/Inkling-NVFP4>`__
- **Inkling-Small** (July 2026, with later NVFP4 update): ``276B`` total / ``12B`` active with the same architecture, supporting text, image, and audio with a ``1M`` context and controllable reasoning effort. It matches or beats the flagship on several benchmarks at lower latency.
  `Hugging Face organization <https://huggingface.co/thinkingmachines>`__
   