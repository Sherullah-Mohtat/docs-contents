================
Nous Research
================

Open-weight models and tooling from Nous Research, listed by model family.

- Hugging Face organization: https://huggingface.co/NousResearch
- GitHub organization: https://github.com/NousResearch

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
     - Hermes 4 & 4.3
     - Aug - Dec 2025
     - Frontier hybrid reasoning models
   * - 2
     - Specialized Reasoning & Coding
     - Dec 2025 - Nov 2026
     - Olympiad coding, formal math, value alignment
   * - 3
     - DeepHermes 3 & Atropos
     - Feb - May 2025
     - Dual-mode reasoning and RL specialists
   * - 4
     - Hermes 3, 2 & Nous-Hermes
     - 2023 - 2024
     - Instruction, function-calling, and roleplay models
   * - 5
     - Long-Context & Research Models
     - 2023 - 2024
     - YaRN, Capybara, Genstruct, Minos


1. Hermes 4 & Hermes 4.3 Frontier Reasoning Series
--------------------------------------------------

**Released:** August - December 2025 |
`Hermes 4 collection <https://huggingface.co/collections/NousResearch/hermes-4-collection-68a731bfd452e20816725728>`__ |
`Hermes 4 technical report <https://arxiv.org/abs/2508.18255>`__

Neutrally aligned, steerable reasoning and instruction-following models combining structured multi-turn chain-of-thought (``<think>`` tags) with standard response modes.

- **Hermes 4 405B** (August 2025): ``405B`` hybrid reasoning and generalist model built on ``Llama-3.1-405B`` (``128K`` context).
  `405B <https://huggingface.co/NousResearch/Hermes-4-405B>`__ |
  `FP8 <https://huggingface.co/NousResearch/Hermes-4-405B-FP8>`__
- **Hermes 4 70B** (August 2025): ``70B`` hybrid reasoning and tool-use model built on ``Llama-3.1-70B`` (``128K`` context).
  `70B <https://huggingface.co/NousResearch/Hermes-4-70B>`__ |
  `FP8 <https://huggingface.co/NousResearch/Hermes-4-70B-FP8>`__
- **Hermes 4.3 36B** (December 2025): ``36B`` reasoning and generalist model post-trained on ``Seed-OSS-36B-Base``, trained with extended context (up to ``512K``). It is Nous's first Hermes model trained over the decentralized Psyche network, and a centralized training run was also made for comparison.
  `Hermes-4.3-36B <https://huggingface.co/NousResearch/Hermes-4.3-36B>`__ |
  `GGUF <https://huggingface.co/NousResearch/Hermes-4.3-36B-GGUF>`__ |
  `Release post <https://nousresearch.com/introducing-hermes-4-3/>`__
- **Hermes 4 14B** (August 2025): ``14B`` compact hybrid reasoning model built on ``Qwen3-14B``.
  `14B <https://huggingface.co/NousResearch/Hermes-4-14B>`__ |
  `FP8 <https://huggingface.co/NousResearch/Hermes-4-14B-FP8>`__


2. Specialized Reasoning, Coding, Math & Value-Aligned Models
-------------------------------------------------------------

**Released:** December 2025 - November 2026

Domain-specialized post-trained checkpoints for Olympiad coding, formal mathematical reasoning, and value alignment.

- **Arete-27B** (November 2026, Apache 2.0): ``27B`` supervised fine-tune of ``Qwen3.8-27B`` (``64K`` training context) engineered to reinforce open-society values and factual recall without capability regression.
  `Hugging Face <https://huggingface.co/NousResearch/Arete-27B>`__
- **NousCoder-14B** (December 2025 - January 2026): ``14B`` competitive Olympiad programming model trained via DAPO reinforcement learning on ``Qwen3-14B`` across 24,000 verifiable coding problems.
  `Hugging Face <https://huggingface.co/NousResearch/NousCoder-14B>`__
- **Nomos-1** (December 2025 - January 2026): ``31B`` open-weight mathematical and formal reasoning language model.
  `Hugging Face <https://huggingface.co/NousResearch/nomos-1>`__


3. DeepHermes 3 Dual-Mode & Atropos RL Models
---------------------------------------------

**Released:** February - May 2025 | `Atropos GitHub <https://github.com/NousResearch/atropos>`__

Open-weight models unifying long chain-of-thought reasoning and standard chat via system-prompt toggles, alongside Atropos RLAIF/RLVR specialist checkpoints.

- **DeepHermes 3 Mistral 24B** (March 2025): ``24B`` permissive-license dual-mode reasoning and function-calling model built on Mistral Small.
  `Hugging Face <https://huggingface.co/NousResearch/DeepHermes-3-Mistral-24B-Preview>`__
- **DeepHermes 3 Llama 3.1 8B** (February 2025): ``8B`` dual-mode reasoning and chat model with long CoT (``131K`` context).
  `Hugging Face <https://huggingface.co/NousResearch/DeepHermes-3-Llama-3-8B-Preview>`__
- **DeepHermes Atropos RLAIF specialists** (``8B`` and GGUF, April - May 2025): ``DeepHermes-ToolCalling-Specialist-Atropos``, ``DeepHermes-Financial-Fundamentals-Prediction-Specialist-Atropos``, ``DeepHermes-AscensionMaze-RLAIF-8b-Atropos``, and ``DeepHermes-Egregore-v1/v2-RLAIF-8b-Atropos``.
  `Hugging Face models <https://huggingface.co/models?search=NousResearch/DeepHermes>`__


4. Hermes 3, Hermes 2 & Original Nous-Hermes Families
-----------------------------------------------------

**Released:** 2023 - 2024

Open-weight instruction, function-calling, structured JSON output, and roleplay models across Llama, Mistral, Mixtral, Yi, and SOLAR architectures.

- **Hermes 3 series** (``Hermes-3-Llama-3.1-405B``, ``70B``, ``8B``, and ``Hermes-3-Llama-3.2-3B``, plus ``FP8`` and ``GGUF``): Neutrally aligned agentic and tool-calling models (``128K`` context).
  `Hugging Face models <https://huggingface.co/models?search=NousResearch/Hermes-3>`__
- **Hermes 2 Pro & Hermes 2 Theta** (``Hermes-2-Pro-Llama-3-8B``, ``Hermes-2-Pro-Mistral-7B``, ``Hermes-2-Theta-Llama-3-8B`` and ``70B``): Function-calling, JSON-mode, and merged RLHF/DPO checkpoints.
  `Hugging Face models <https://huggingface.co/models?search=NousResearch/Hermes-2>`__
- **Nous-Hermes 2 series** (``Mixtral-8x7B-DPO`` and ``SFT``, ``Yi-34B``, ``SOLAR-10.7B``, ``Mistral-7B-DPO``, ``Nous-Hermes-2-Vision-Alpha``): Multi-architecture SFT/DPO and early vision-language checkpoints.
  `Hugging Face models <https://huggingface.co/models?search=NousResearch/Nous-Hermes-2>`__
- **Original Nous-Hermes 1 series** (``Nous-Hermes-13b``, ``Nous-Hermes-Llama2-13b``, ``-7b``, ``-70b``): Initial Llama-1 and Llama-2 instruction-tuned checkpoints.
  `Hugging Face models <https://huggingface.co/models?search=NousResearch/Nous-Hermes>`__


5. Long-Context, Architecture & Utility Research Models
-------------------------------------------------------

**Released:** 2023 - 2024

Open-weight context-extension models, novel architectures, synthetic data generators, and classifiers.

- **YaRN long-context models** (``Yarn-Llama-2-7b-64k`` / ``128k``, ``Yarn-Llama-2-13b-64k`` / ``128k``, ``Yarn-Llama-2-70b-32k``, ``Yarn-Mistral-7b-128k``): Context-window extension checkpoints introducing YaRN RoPE scaling up to ``128K`` tokens.
  `Hugging Face models <https://huggingface.co/models?search=NousResearch/Yarn>`__
- **Nous-Capybara & Puffin series** (``Nous-Capybara-34B`` with ``200K`` context, ``Nous-Capybara-7B``, ``Redmond-Puffin-13B``): Multi-turn conversational and long-context fine-tunes.
  `Hugging Face models <https://huggingface.co/models?search=NousResearch/Nous-Capybara>`__
- **Alternative architectures & quantization** (``Obsidian-3B-V0.5``, ``StripedHyena-Hessian-7B``, ``OLMo-Bitnet-1B``, ``moe-10b-a1b-8k-wsd-lr3e4-1t``): Compact multimodal, state-space hybrid, 1-bit ternary, and pre-trained MoE research checkpoints.
  `Hugging Face organization <https://huggingface.co/NousResearch>`__
- **Genstruct-7B & Minos-v1** (``0.4B``): Synthetic instruction-pair generation model and lightweight text classifier.
  `Hugging Face models <https://huggingface.co/models?search=NousResearch/Genstruct>`__
   