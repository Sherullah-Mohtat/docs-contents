============
Databricks
============

Open-weight models, datasets, and training tooling from Databricks and MosaicML, listed in the order below.

- Hugging Face (Databricks): https://huggingface.co/databricks
- Hugging Face (MosaicML): https://huggingface.co/mosaicml
- GitHub (Databricks): https://github.com/databricks
- GitHub (MosaicML): https://github.com/mosaicml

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
     - DBRX
     - March 2024
     - Enterprise MoE language model
   * - 2
     - MPT
     - May - June 2023
     - Long-context, commercial-ready language models
   * - 3
     - Dolly
     - March - April 2023
     - Early instruction-tuned models
   * - 4
     - Training & Evaluation Infrastructure
     - Various
     - Libraries and datasets for custom LLM training


1. DBRX Family
--------------

**Released:** March 2024 | **License:** Databricks Open Model License | **Context:** 32K |
`GitHub <https://github.com/databricks/dbrx>`__

General-purpose enterprise text generation, code synthesis, mathematical reasoning, and SQL/query optimization using a fine-grained Mixture-of-Experts (MoE) architecture (``132B`` total / ``36B`` active parameters, 16 experts with 4 active per token).

- **dbrx-base**: Pretrained foundation checkpoint for custom domain adaptation and continued pretraining.
  `Hugging Face <https://huggingface.co/databricks/dbrx-base>`__
- **dbrx-instruct**: Instruction- and chat-tuned checkpoint for enterprise Q&A, code generation, reasoning, and SQL workflows.
  `Hugging Face <https://huggingface.co/databricks/dbrx-instruct>`__


2. MPT (Mosaic Pretrained Transformer) Family
---------------------------------------------

**Released:** May - June 2023 | `GitHub (llm-foundry) <https://github.com/mosaicml/llm-foundry>`__

Dense decoder-only language models built for long-context processing (via ALiBi), conversational chat, and instruction following. Licenses vary by variant (``Apache 2.0``, ``CC-BY-SA-3.0``, and non-commercial for the chat models).

- **MPT-7B Series**:
  `mpt-7b <https://huggingface.co/mosaicml/mpt-7b>`__ (pretrained base) |
  `mpt-7b-instruct <https://huggingface.co/mosaicml/mpt-7b-instruct>`__ (short-form instruction following) |
  `mpt-7b-chat <https://huggingface.co/mosaicml/mpt-7b-chat>`__ (multi-turn dialogue) |
  `mpt-7b-storywriter <https://huggingface.co/mosaicml/mpt-7b-storywriter>`__ (``65K+`` context for long-form generation)
- **MPT-30B Series** (``8K`` context):
  `mpt-30b <https://huggingface.co/mosaicml/mpt-30b>`__ (pretrained base) |
  `mpt-30b-instruct <https://huggingface.co/mosaicml/mpt-30b-instruct>`__ (instruction following) |
  `mpt-30b-chat <https://huggingface.co/mosaicml/mpt-30b-chat>`__ (conversational dialogue)


3. Dolly Family
---------------

**Released:** March - April 2023 | `GitHub <https://github.com/databrickslabs/dolly>`__

Early instruction-following LLMs built on EleutherAI's ``Pythia`` and ``GPT-J`` backbones and fine-tuned on the open human-generated ``databricks-dolly-15k`` dataset.

- **Dolly 2.0** (MIT): Instruction-tuned checkpoints for general Q&A, summarization, brainstorming, and text classification.
  `12B <https://huggingface.co/databricks/dolly-v2-12b>`__ |
  `7B <https://huggingface.co/databricks/dolly-v2-7b>`__ |
  `3B <https://huggingface.co/databricks/dolly-v2-3b>`__
- **Dolly 1.0**: Initial proof-of-concept instruction-tuned model based on ``GPT-J-6B``.
  `dolly-v1-6b <https://huggingface.co/databricks/dolly-v1-6b>`__


4. Open-Source Training & Evaluation Infrastructure
---------------------------------------------------

Tooling and datasets published alongside Databricks' open models to support custom LLM pretraining, fine-tuning, and evaluation.

- **MosaicML & Databricks training libraries**: DBRX code alongside MosaicML's libraries for scalable distributed LLM training and evaluation.
  `dbrx <https://github.com/databricks/dbrx>`__ |
  `llm-foundry <https://github.com/mosaicml/llm-foundry>`__ |
  `composer <https://github.com/mosaicml/composer>`__ |
  `streaming <https://github.com/mosaicml/streaming>`__
- **databricks-dolly-15k**: Open-source (``CC-BY-SA-3.0``) human-authored instruction-tuning dataset covering seven core NLP task categories.
  `Hugging Face <https://huggingface.co/datasets/databricks/databricks-dolly-15k>`__

--------------------------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   
   