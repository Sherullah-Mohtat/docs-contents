=============
Together AI
=============

Open-weight models and research from Together AI (``togethercomputer``), listed newest first. Proprietary routing endpoints such as ``SmartRouter`` without public weights are excluded.

- Hugging Face organization: https://huggingface.co/togethercomputer
- GitHub organization: https://github.com/togethercomputer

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
     - HybridAgent, Tev1 & Aurora-Spec
     - Feb - Oct 2026
     - Agentic reasoning, decision models, speculative decoding
   * - 2
     - Mamba-3, M1, StripedHyena & Evo
     - 2023 - 2025
     - Sub-quadratic and biological foundation models
   * - 3
     - MoAA, Dragonfly & Llama-2-32K
     - 2023 - 2025
     - Alignment, multimodal, long-context models
   * - 4
     - RedPajama-INCITE, OpenChatKit & M2-BERT
     - 2022 - 2024
     - Open language models and retrieval encoders


1. HybridAgent, Tev1 & Aurora Speculative Decoding Models
---------------------------------------------------------

**Released:** February - October 2026

Open-weight agentic reasoning models, experimental decision models, and speculative decoding draft models.

- **HybridAgent series** (October 2026): ``14B`` and ``8B`` agents (built on ``Qwen3-14B-Base`` and ``Qwen3-8B-Base``) trained with HybridSFT then HybridRL. They switch between latent reasoning and text interaction within one generation, with a Python interpreter and a web search tool. Latent thoughts can be read out as pseudo-text. Full hybrid generation needs the HybridAgent code, since loading the backbone alone gives a text-only model.
  `GitHub <https://github.com/togethercomputer/HybridAgent>`__ |
  `14B <https://huggingface.co/togethercomputer/HybridAgent-14B-Agentic>`__ |
  `8B <https://huggingface.co/togethercomputer/HybridAgent-8B-Agentic>`__
- **Tev1 experimental decision series** (September 2026): ``Tev1-4B-experimental`` is a supervised fine-tune of ``Qwen3.5-4B`` trained to choose one option from a structured state, a question, and a list of choices. ``Tev1-0.8B-experimental`` is the smaller companion.
  `Tev1-4B-experimental <https://huggingface.co/togethercomputer/Tev1-4B-experimental>`__
- **Aurora-Spec speculative decoding draft models** (February - March 2026): ``0.5B`` to ``0.9B`` draft models for ``Minimax-M2.5``, ``Minimax-M2.1``, and ``Qwen3-Coder-Next-FP8``.
  `Hugging Face organization <https://huggingface.co/togethercomputer>`__


2. StripedHyena, Mamba-3, M1 & Evo Sub-Quadratic / Biological Foundation Models
-------------------------------------------------------------------------------

**Released:** 2023 - 2025

Open-source state-space, Hyena-operator, hybrid attention-SSM, and long-context genomic foundation models from Together Research.

- **Mamba-3 series** (September 2025): ``1.5B``, ``880M``, ``440M``, and ``180M`` State Space Models.
  `Hugging Face organization <https://huggingface.co/togethercomputer>`__
- **M1-3B** (April - August 2025): ``3B`` hybrid Mamba reasoning model for scalable test-time compute on math and logic benchmarks.
  `Hugging Face <https://huggingface.co/togethercomputer/M1-3B>`__
- **StripedHyena & Evo** (December 2023 - 2024): ``7B`` to ``8B`` hybrid attention + gated convolution (Hyena) models and ``6.5B`` long-context DNA / genomic foundation models (``131K`` and ``8K`` context).
  `StripedHyena-Nous-7B <https://huggingface.co/togethercomputer/StripedHyena-Nous-7B>`__ |
  `StripedHyena-Hessian-7B <https://huggingface.co/togethercomputer/StripedHyena-Hessian-7B>`__ |
  `evo-1-131k-base <https://huggingface.co/togethercomputer/evo-1-131k-base>`__ |
  `evo-1-8k-base <https://huggingface.co/togethercomputer/evo-1-8k-base>`__


3. MoAA Alignment, Dragonfly Multimodal & Long-Context Llama-2 Models
---------------------------------------------------------------------

**Released:** 2023 - 2025

Open-weight Mixture-of-Agents aligned models, fine-grained multimodal vision-language models, and extended-context foundation checkpoints.

- **Mixture-of-Agents Alignment (MoAA) checkpoints** (May 2025): ``8B`` and ``9B`` SFT and DPO models aligned with collective open-source LLM ensembles (``Llama-3.1-8B-Instruct-MoAA-SFT`` / ``DPO``, ``gemma-2-9b-it-MoAA-SFT`` / ``DPO``).
  `Hugging Face models <https://huggingface.co/models?search=togethercomputer/MoAA>`__
- **Dragonfly multimodal vision-language models** (2024 - 2025): General and biomedical multi-resolution VLMs (``Llama-3.1-8B-Dragonfly-v2``, ``Llama-3.1-8B-Dragonfly-Med-v2``, ``qwen2_vl_7b_instruct-biomedical-stage2``).
  `Dragonfly-v2 <https://huggingface.co/togethercomputer/Llama-3.1-8B-Dragonfly-v2>`__ |
  `Dragonfly-Med-v2 <https://huggingface.co/togethercomputer/Llama-3.1-8B-Dragonfly-Med-v2>`__
- **LLaMA-2-7B-32K series** (July - August 2023): Long-context ``7B`` base and instruction-tuned models extending ``Llama-2`` to ``32,768`` tokens via linear positional interpolation.
  `LLaMA-2-7B-32K <https://huggingface.co/togethercomputer/LLaMA-2-7B-32K>`__ |
  `Instruct <https://huggingface.co/togethercomputer/Llama-2-7B-32K-Instruct>`__


4. RedPajama-INCITE, OpenChatKit & M2-BERT Retrieval Models
-----------------------------------------------------------

**Released:** 2022 - 2024 | **License:** Apache 2.0

Fully open-source language models trained on the transparent ``RedPajama`` corpus, early open conversational checkpoints, and Monarch-Mixer retrieval encoders.

- **RedPajama-INCITE family** (May - June 2023): ``7B`` and ``3B`` fully open base, instruction, and chat models trained on ``RedPajama-v1`` (``1.2T`` tokens).
  `7B-Base <https://huggingface.co/togethercomputer/RedPajama-INCITE-7B-Base>`__ |
  `7B-Instruct <https://huggingface.co/togethercomputer/RedPajama-INCITE-7B-Instruct>`__ |
  `7B-Chat <https://huggingface.co/togethercomputer/RedPajama-INCITE-7B-Chat>`__ |
  `Chat-3B-v1 <https://huggingface.co/togethercomputer/RedPajama-INCITE-Chat-3B-v1>`__ |
  `Base-3B-v1 <https://huggingface.co/togethercomputer/RedPajama-INCITE-Base-3B-v1>`__
- **OpenChatKit & early open models** (November 2022 - March 2023): ``20B``, ``7B``, and ``6B`` chat and decentralized-trained language models.
  `GitHub (OpenChatKit) <https://github.com/togethercomputer/OpenChatKit>`__ |
  `GPT-NeoXT-Chat-Base-20B <https://huggingface.co/togethercomputer/GPT-NeoXT-Chat-Base-20B>`__ |
  `Pythia-Chat-Base-7B <https://huggingface.co/togethercomputer/Pythia-Chat-Base-7B>`__ |
  `GPT-JT-6B-v1 <https://huggingface.co/togethercomputer/GPT-JT-6B-v1>`__
- **M2-BERT long-context retrieval encoders** (January 2024): ``80M`` Monarch-Mixer sub-quadratic bidirectional encoders with ``2K``, ``8K``, and ``32K`` retrieval contexts, plus base masked models.
  `32k <https://huggingface.co/togethercomputer/m2-bert-80M-32k-retrieval>`__ |
  `8k <https://huggingface.co/togethercomputer/m2-bert-80M-8k-retrieval>`__ |
  `2k <https://huggingface.co/togethercomputer/m2-bert-80M-2k-retrieval>`__