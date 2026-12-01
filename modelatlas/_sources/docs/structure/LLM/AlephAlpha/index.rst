===========
Aleph Alpha
===========

Open-weight model families and tooling released by Aleph Alpha, listed chronologically.

- Hugging Face organization: https://huggingface.co/Aleph-Alpha
- GitHub organization: https://github.com/Aleph-Alpha

Overview
--------

.. list-table::
   :header-rows: 1
   :widths: 5 30 20 45

   * - #
     - Series
     - Released
     - Focus
   * - 1
     - Pharia-1-LLM
     - August 2024
     - Multilingual 7B foundation models
   * - 2
     - Pharia-1-Embedding
     - 2024
     - Multilingual embeddings for retrieval and search
   * - 3
     - T-Free Research Models
     - 2025
     - Tokenizer-free architecture research
   * - 4
     - Kolibri
     - October-November 2026
     - Sovereign MoE reasoning models (Apache 2.0)
   * - 5
     - Open-Source Tooling & SDKs
     - Various
     - Inference, data processing, client libraries


1. Pharia-1-LLM Series
----------------------

**Released:** August 2024 | **License:** Open Aleph License (non-commercial research and education) | **Context:** 8,192 tokens |
`GitHub (Scaling library) <https://github.com/Aleph-Alpha/scaling>`__

Multilingual 7B foundation models released with open training code, trained across seven European languages (English, German, French, Spanish, Italian, Portuguese, and Dutch).

- **Pharia-1-LLM-7B-control**: Unaligned 7B instruction/steerability model for flexible adaptation and domain control.
  `Hugging Face <https://huggingface.co/Aleph-Alpha/Pharia-1-LLM-7B-control>`__ |
  `safetensors <https://huggingface.co/Aleph-Alpha/Pharia-1-LLM-7B-control-hf>`__
- **Pharia-1-LLM-7B-control-aligned**: Safety-aligned variant of the 7B model with additional alignment guardrails.
  `Hugging Face <https://huggingface.co/Aleph-Alpha/Pharia-1-LLM-7B-control-aligned>`__ |
  `safetensors <https://huggingface.co/Aleph-Alpha/Pharia-1-LLM-7B-control-aligned-hf>`__


2. Pharia-1-Embedding Series
----------------------------

**Released:** 2024 | **License:** Open Aleph License (non-commercial research and education)

Open-weight multilingual embedding models for cross-lingual retrieval, semantic search, clustering, and reranking across German, French, Spanish, and English.

- **Pharia-1-Embedding-4608-control**: 4608-dimensional multilingual embedding model, built on Pharia-1-LLM-7B-control.
  `Hugging Face <https://huggingface.co/Aleph-Alpha/Pharia-1-Embedding-4608-control>`__ |
  `safetensors <https://huggingface.co/Aleph-Alpha/Pharia-1-Embedding-4608-control-hf>`__


3. T-Free Research Models
-------------------------

**Released:** 2025 | **License:** Open Aleph License (non-commercial)

Tokenizer-free research models built on Llama backbones.

- **T-Free HAT (Llama 3.1 8B / 70B)**: Tokenizer-free architecture variants for research exploration.
  `Hugging Face organization <https://huggingface.co/Aleph-Alpha>`__


4. Kolibri Series
-----------------

**Released:** October-November 2026 | **License:** Apache 2.0 | **Context:** up to 1,048,576 tokens (262,144 recommended for complex tasks) |
`GitHub (inference plugin) <https://github.com/Aleph-Alpha/aleph-alpha-inference>`__

Sovereign open-weight Mixture-of-Experts (MoE) reasoning models focused on German and English, with explicit reasoning modes and tool calling.

- **Kolibri-1** (October 2026): 78.1B total / 3.46B active parameters, trained from scratch in Germany.
  `Hugging Face (FP8) <https://huggingface.co/Aleph-Alpha/Kolibri-1>`__ |
  `BF16 <https://huggingface.co/Aleph-Alpha/Kolibri-1-BF16>`__
- **Kolibri-1.1** (November 2026): 75.1B total / 3.44B active parameters. Adds 4:1 sliding-window to sparse attention for lower long-context serving cost. Also distributed in GGUF quantizations.
  `Hugging Face organization <https://huggingface.co/Aleph-Alpha>`__


5. Open-Source Tooling & SDKs
-----------------------------

Public repositories and developer tools maintained by Aleph Alpha for inference, data processing, and client integration.

- **aleph-alpha-inference**: Inference runtime and vLLM plugin required to serve Kolibri.
  `GitHub <https://github.com/Aleph-Alpha/aleph-alpha-inference>`__
- **pharia_data_sdk** and **responses.js**: Data-processing and client libraries.
  `GitHub organization <https://github.com/Aleph-Alpha>`__
  
------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   