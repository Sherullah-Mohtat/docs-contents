==========
Arcee AI
==========

Open-weight models and tooling from Arcee AI, listed chronologically.

- Hugging Face organization: https://huggingface.co/arcee-ai
- Hugging Face collections: https://huggingface.co/arcee-ai/collections
- GitHub organization: https://github.com/arcee-ai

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
     - Early Merged & Distilled Models
     - 2024 - early 2025
     - Merging, distillation, and post-training on Llama and Qwen
   * - 2
     - AFM-4.5B
     - 2025
     - First from-scratch dense foundation model
   * - 3
     - Trinity
     - Dec 2025 - Apr 2026
     - From-scratch sparse MoE models for agentic use
   * - 4
     - Science, Toolkits & Datasets
     - 2024 - Aug 2026
     - Genesis-Science-1, MergeKit, distillation data


1. Early Merged & Distilled Open-Weight Models
----------------------------------------------

**Released:** 2024 - early 2025

Compact, mid-size, and large open-weight checkpoints produced via model merging, distillation, and post-training on Llama and Qwen backbones.

- **Arcee-Nova** (July 2024): ``73B`` general-purpose merged model.
  `Hugging Face <https://huggingface.co/arcee-ai/Arcee-Nova>`__
- **Llama-Spark & SuperNova Series** (2024): ``Llama-Spark`` (``8B``), ``Llama-3.1-SuperNova-Lite`` (``8B``), and ``SuperNova-Medius`` (``15B``, with GGUF quantizations).
  `Llama-Spark <https://huggingface.co/arcee-ai/Llama-Spark>`__ |
  `SuperNova-Lite <https://huggingface.co/arcee-ai/Llama-3.1-SuperNova-Lite>`__ |
  `SuperNova-Medius <https://huggingface.co/arcee-ai/SuperNova-Medius>`__
- **Virtuoso-Small & Arcee-Scribe** (late 2024 - January 2025): ``15B`` ``Virtuoso-Small`` (with GGUF) and the writing and summarization checkpoints ``Arcee-Scribe`` and ``Arcee-Spark``.
  `Virtuoso-Small <https://huggingface.co/arcee-ai/Virtuoso-Small>`__ |
  `Arcee-Scribe <https://huggingface.co/arcee-ai/Arcee-Scribe>`__ |
  `Arcee-Spark <https://huggingface.co/arcee-ai/Arcee-Spark>`__
- **Domain, Tool-Calling & Vision Checkpoints**:
  ``Arcee-Blitz`` (``24B``), ``Arcee-Maestro-7B-Preview`` (GGUF), ``raspberry-3b``, ``Caller Large`` (function-calling and tool-orchestration SLM), and ``Spotlight`` (``7B`` vision-language model derived from Qwen 2.5-VL).
  `Arcee-Blitz <https://huggingface.co/arcee-ai/Arcee-Blitz>`__ |
  `Maestro-7B-Preview <https://huggingface.co/arcee-ai/Arcee-Maestro-7B-Preview>`__ |
  `raspberry-3b <https://huggingface.co/arcee-ai/raspberry-3B>`__ |
  `Hugging Face organization <https://huggingface.co/arcee-ai>`__


2. AFM-4.5B Foundation Model Family
-----------------------------------

**Released:** 2025 | **License:** Apache 2.0 |
`Hugging Face collection <https://huggingface.co/collections/arcee-ai/afm-45b>`__

Arcee AI's first from-scratch dense foundation model family, built for enterprise and edge efficiency.

- **AFM-4.5B**: ``4.5B`` (~``5B``) dense open-weight model family.
  `Instruct <https://huggingface.co/arcee-ai/AFM-4.5B>`__ |
  `Base <https://huggingface.co/arcee-ai/AFM-4.5B-Base>`__ |
  `Preview <https://huggingface.co/arcee-ai/AFM-4.5B-Preview>`__ |
  `GGUF <https://huggingface.co/arcee-ai/AFM-4.5B-GGUF>`__
- **Architectural research variants**: ``AFM-4.5B-Base-KDA-Only`` and ``AFM-4.5B-Base-KDA-NoPE``.
  `AFM KDA collection <https://huggingface.co/arcee-ai/collections>`__


3. Trinity Sparse MoE Model Family
----------------------------------

**Released:** December 2025 - April 2026 | **License:** Apache 2.0 and ``OpenMDW-1.1`` |
`Hugging Face collection <https://huggingface.co/collections/arcee-ai/trinity>`__

From-scratch sparse Mixture-of-Experts (MoE) models built for multi-turn tool use, structured outputs, and long-horizon agentic reasoning.

- **Trinity Nano** (``6B`` total / ``1B`` active): Edge and on-device MoE model with a ``128K`` context window.
  `Nano-Preview <https://huggingface.co/arcee-ai/Trinity-Nano-Preview>`__ |
  `Base <https://huggingface.co/arcee-ai/Trinity-Nano-Base>`__ |
  `GGUF <https://huggingface.co/arcee-ai/Trinity-Nano-Preview-GGUF>`__
- **Trinity Mini** (``26B`` total / ``3B`` active): Cloud and on-prem MoE model (128 experts, 8 active per token) with a ``128K`` context window.
  `Mini <https://huggingface.co/arcee-ai/Trinity-Mini>`__ |
  `Base <https://huggingface.co/arcee-ai/Trinity-Mini-Base>`__ |
  `GGUF <https://huggingface.co/arcee-ai/Trinity-Mini-GGUF>`__
- **Trinity Large** (``~400B`` total / ``13B`` active): Frontier sparse MoE with 256 experts and 4 active per token.
  `Preview <https://huggingface.co/arcee-ai/Trinity-Large-Preview>`__ |
  `Base <https://huggingface.co/arcee-ai/Trinity-Large-Base>`__ |
  `TrueBase <https://huggingface.co/arcee-ai/Trinity-Large-TrueBase>`__
- **Trinity Large Thinking** (April 1, 2026): Reasoning-tuned version, optimized for agentic workflows, with a ``262K`` context window.
  `Thinking <https://huggingface.co/arcee-ai/Trinity-Large-Thinking>`__ |
  `FP8 <https://huggingface.co/arcee-ai/Trinity-Large-Thinking-FP8-Block>`__ |
  `GGUF <https://huggingface.co/arcee-ai/Trinity-Large-Thinking-GGUF>`__ |
  `W4A16 <https://huggingface.co/arcee-ai/Trinity-Large-Thinking-W4A16>`__


4. Scientific Models, Open-Source Toolkits & Datasets
-----------------------------------------------------

Open-weight scientific collaborations, model-merging frameworks, agent harnesses, and distillation datasets.

- **Genesis-Science-1 / GS1** (announced July 22, 2026): American open-weight AI model and governed research system developed with the U.S. Department of Energy (DOE) for HPC code modernization, simulation campaigns, materials science, and energy systems. Weights are not yet released.
  `Arcee page <https://www.arcee.ai/science-1>`__ |
  `DOE Genesis Open Models <https://genesisopenmodels.anl.gov/>`__
- **MergeKit & DistillKit**: Flagship open-source model merging toolkit and knowledge distillation tooling.
  `MergeKit <https://github.com/arcee-ai/mergekit>`__ |
  `DistillKit <https://github.com/arcee-ai/DistillKit>`__
- **Nac** (August 2026): Open-source agent harness for long-running agentic workflows.
  `GitHub organization <https://github.com/arcee-ai>`__
- **Additional open-source repositories**:
  `FastMLX <https://github.com/arcee-ai/fastmlx>`__ (high-performance API for hosting MLX models) |
  `DALM <https://github.com/arcee-ai/DALM>`__ (domain-adapted RAG toolkit) |
  `PruneMe <https://github.com/arcee-ai/PruneMe>`__ (layer-block pruning) |
  `EvolKit <https://github.com/arcee-ai/EvolKit>`__ (instruction complexity evolution)
- **Open logits & distillation datasets**: Packed teacher-logits datasets including ``DeepSeek-MixedModeReasoning-Logits-Packed-16384``, ``Qwen3-235B-Logits-Packed-8192``, and ``DeepSeek-DCLM-Logits-Packed-8192``.
  `Teacher Logits collection <https://huggingface.co/arcee-ai/collections>`__ |
  `EvolKit-20k <https://huggingface.co/datasets/arcee-ai/EvolKit-20k>`__ |
  `The-Tome <https://huggingface.co/datasets/arcee-ai/The-Tome>`__
  
------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   