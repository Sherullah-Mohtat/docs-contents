=========
Alibaba
=========

Open-weight model families and tooling from Alibaba's Qwen team and open AI ecosystem, listed chronologically.

- Hugging Face organization: https://huggingface.co/Qwen
- ModelScope organization: https://www.modelscope.cn/organization/Qwen
- GitHub organization: https://github.com/QwenLM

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
     - Qwen & Qwen1.5
     - Sep 2023 - Feb 2024
     - Early foundation and chat models
   * - 2
     - Qwen2 & Qwen2.5
     - Jun 2024 - Mar 2025
     - General, coding, math, and reasoning models
   * - 3
     - Qwen3 to Qwen3.8
     - Apr 2025 - Aug 2026
     - Next-generation dense and MoE models
   * - 4
     - Multimodal, Audio & Image
     - 2023 - Sep 2026
     - Vision-language, audio, omnimodal, image generation
   * - 5
     - Embeddings, Speech & Tooling
     - Various
     - Retrieval models, speech frameworks, training tools


1. Qwen & Qwen1.5 Series
------------------------

**Released:** September 2023 - February 2024

Early foundation and chat releases establishing the Tongyi Qianwen lineup.

- **Qwen** (September 2023): Base and chat checkpoints at ``72B``, ``14B``, ``7B``, and ``1.8B``. The ``72B``, ``14B``, and ``7B`` are under Tongyi Qianwen, and ``1.8B`` is under Tongyi Qianwen Research.
  `GitHub <https://github.com/QwenLM/Qwen>`__ |
  `72B <https://huggingface.co/Qwen/Qwen-72B>`__ |
  `14B <https://huggingface.co/Qwen/Qwen-14B>`__ |
  `7B <https://huggingface.co/Qwen/Qwen-7B>`__ |
  `1.8B <https://huggingface.co/Qwen/Qwen-1_8B>`__
- **Qwen1.5** (February 2024): Dense and Mixture-of-Experts (MoE) sizes from ``0.5B`` to ``110B`` with a ``32K`` context window.
  `GitHub <https://github.com/QwenLM/Qwen1.5>`__ |
  `Hugging Face <https://huggingface.co/models?search=Qwen/Qwen1.5>`__


2. Qwen2 & Qwen2.5 Series
-------------------------

**Released:** June 2024 - March 2025

Broad open-weight releases across general text, math, coding, and reasoning.

- **Qwen2** (June 2024): ``0.5B``, ``1.5B``, ``7B``, ``72B``, and MoE ``57B-A14B``. Many are under Apache 2.0.
  `GitHub <https://github.com/QwenLM/Qwen2>`__ |
  `Hugging Face <https://huggingface.co/models?search=Qwen/Qwen2->`__
- **Qwen2.5** (September 2024): ``0.5B``, ``1.5B``, ``3B``, ``7B``, ``14B``, ``32B``, and ``72B``. Most are under Apache 2.0, and ``3B`` is under Qwen Research.
  `GitHub <https://github.com/QwenLM/Qwen2.5>`__ |
  `Hugging Face <https://huggingface.co/models?search=Qwen/Qwen2.5>`__
- **Qwen2.5-Coder & Qwen2.5-Math** (late 2024): Specialized code (``0.5B`` to ``32B``) and math lineups.
  `Coder GitHub <https://github.com/QwenLM/Qwen2.5-Coder>`__ |
  `Math GitHub <https://github.com/QwenLM/Qwen2.5-Math>`__
- **QvQ & QwQ-32B** (December 2024 - March 2025): Visual reasoning (``QvQ``) and reasoning-focused ``QwQ-32B`` (Apache 2.0).
  `QVQ-72B-Preview <https://huggingface.co/Qwen/QVQ-72B-Preview>`__ |
  `QwQ-32B <https://huggingface.co/Qwen/QwQ-32B>`__


3. Qwen3 to Qwen3.8 Open Releases
---------------------------------

**Released:** April 2025 - August 2026

Next-generation open-weight releases. The ``Max`` and ``Plus`` tiers are mostly API-only, with one exception: ``Qwen3.8-2.4T-A95B`` is the open release of Qwen3.8-Max.

- **Qwen3 & Qwen3-Next** (April - September 2025): Apache 2.0, spanning dense (``0.6B`` to ``32B``) and MoE (``30B-A3B``, ``235B-A22B``) models, plus coding/agentic releases such as ``Qwen3-Coder`` and ``Qwen3-Coder-Next``.
  `Qwen3 GitHub <https://github.com/QwenLM/Qwen3>`__ |
  `Qwen3-Coder GitHub <https://github.com/QwenLM/Qwen3-Coder>`__ |
  `Qwen3-Coder-Next <https://huggingface.co/Qwen/Qwen3-Coder-Next>`__
- **Qwen3.5** (February - March 2026): ``397B-A17B``, ``122B-A10B``, ``35B-A3B``, ``27B``, ``9B``, ``4B``, ``2B``, and ``0.8B``.
  `GitHub <https://github.com/QwenLM/Qwen3.5>`__ |
  `Hugging Face collection <https://huggingface.co/collections/Qwen/qwen35>`__ |
  `Qwen3.5-397B-A17B <https://huggingface.co/Qwen/Qwen3.5-397B-A17B>`__
- **Qwen3.6** (April 2026): ``35B-A3B`` and ``27B``, Apache 2.0.
  `GitHub <https://github.com/QwenLM/Qwen3.6>`__ |
  `Hugging Face collection <https://huggingface.co/collections/Qwen/qwen36>`__ |
  `Qwen3.6-35B-A3B <https://huggingface.co/Qwen/Qwen3.6-35B-A3B>`__ |
  `Qwen3.6-27B <https://huggingface.co/Qwen/Qwen3.6-27B>`__

Qwen3.8 open tiers (August 2026), with the
`GitHub repo <https://github.com/QwenLM/Qwen3.8>`__ and
`Hugging Face collection <https://huggingface.co/collections/Qwen/qwen38>`__:

- **Qwen3.8-27B**: Dense, Apache 2.0.
  `Hugging Face <https://huggingface.co/Qwen/Qwen3.8-27B>`__
- **Qwen3.8-Flash-Next**: ``125B`` total / ``6B`` active MoE (+ ``51B`` embeddings), Qwen Community License 1.0.
  `Hugging Face <https://huggingface.co/Qwen/Qwen3.8-Flash-Next>`__
- **Qwen3.8-2.4T-A95B**: ``2.4T`` total / ``95B`` active MoE.
  `Hugging Face <https://huggingface.co/Qwen/Qwen3.8-2.4T-A95B>`__


4. Multimodal, Audio, Omnimodal & Image Models
----------------------------------------------

Specialized visual, speech/audio, and image generation releases in the Qwen family.

- **Vision-Language** (``Qwen-VL``, ``Qwen2-VL``, ``Qwen2.5-VL``, ``Qwen3-VL``): Open-weight dense and MoE checkpoints, including ``2B``, ``7B``, ``32B``, and ``72B`` across earlier generations, plus ``Qwen3-VL`` variants.
  `Qwen2-VL <https://github.com/QwenLM/Qwen2-VL>`__ |
  `Qwen2.5-VL <https://github.com/QwenLM/Qwen2.5-VL>`__ |
  `Qwen3-VL <https://github.com/QwenLM/Qwen3-VL>`__
- **Audio & Omnimodal** (``Qwen2-Audio``, ``Qwen2.5-Omni``, ``Qwen3-Omni``): ``Qwen2-Audio-7B`` / ``7B-Instruct`` are Apache 2.0. ``Qwen2.5-Omni`` ``7B`` is Apache 2.0 and ``3B`` is Qwen Research.
  `Qwen2-Audio <https://github.com/QwenLM/Qwen2-Audio>`__ |
  `Qwen2.5-Omni <https://github.com/QwenLM/Qwen2.5-Omni>`__ |
  `Qwen3-Omni <https://github.com/QwenLM/Qwen3-Omni>`__
- **Image Generation** (``Qwen-Image-2.1``, September 2026): Unified text-to-image and image editing model with a ``7B`` visual generation component, under the Qwen Research License.
  `GitHub <https://github.com/QwenLM/Qwen-Image-2.1>`__ |
  `Hugging Face <https://huggingface.co/Qwen/Qwen-Image-2.1>`__ |
  `Turbo <https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo>`__


5. Embeddings, Speech & Open-Source Tooling
-------------------------------------------

Additional open-weight models and frameworks across Alibaba's open AI ecosystem.

- **Embeddings & Rerankers**: ``gte-Qwen`` and the Qwen embedding/reranker series.
  `Qwen3-Embedding GitHub <https://github.com/QwenLM/Qwen3-Embedding>`__ |
  `gte-Qwen (Alibaba-NLP) <https://huggingface.co/Alibaba-NLP>`__
- **Speech & Audio Tooling**: Open-source speech recognition and synthesis.
  `FunASR <https://github.com/modelscope/FunASR>`__ |
  `CosyVoice <https://github.com/FunAudioLLM/CosyVoice>`__
- **Training & Ecosystem Frameworks**: Fine-tuning, deployment, and model hub tooling.
  `ms-swift <https://github.com/modelscope/ms-swift>`__ |
  `ModelScope <https://github.com/modelscope/modelscope>`__
  
--------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3