=====
xAI
=====

Open-weight models and tooling from xAI, listed newest first. Closed models such as ``Grok 4`` / ``Grok 4 Heavy`` / ``Grok 4 Fast``, ``Grok 3`` / ``Grok 3 mini``, and ``Aurora`` are excluded.

- Hugging Face organization: https://huggingface.co/xai-org
- GitHub organization: https://github.com/xai-org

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
     - Grok-2
     - August 2025
     - Post-trained chat model under a community license
   * - 2
     - Grok-1
     - March 2024
     - 314B base MoE model under Apache 2.0
   * - 3
     - PromptIDE & Tooling
     - Various
     - Prompt engineering IDE


1. Grok-2 Open-Weight Language Model
------------------------------------

**Released:** August 2025 | **License:** Grok 2 Community License Agreement

Post-trained model "trained and used at xAI in 2024," released by xAI as "Grok 2.5" (the Hugging Face card calls it Grok 2). Download size is about 500 GB (42 files), and the checkpoint is ``TP=8``, which means 8 GPUs with more than 40GB of memory each. It is served with SGLang ``>= 0.5.1`` and needs the chat template. Press coverage says the license permits research and non-commercial use, requires companies above ``$1M`` annual revenue to negotiate separate terms, and bars using outputs to train other large AI models.

- **Grok-2** (``xai-org/grok-2``): Open-weight post-trained model.
  `Hugging Face <https://huggingface.co/xai-org/grok-2>`__


2. Grok-1 Open-Weight Mixture-of-Experts Language Model
-------------------------------------------------------

**Released:** March 2024 | **License:** Apache 2.0 |
`GitHub <https://github.com/xai-org/grok-1>`__

Open-weight 314B Mixture-of-Experts (MoE) language model with 8 experts and top-2 routing per token (``86B`` active parameters per token).

- **Grok-1** (``xai-org/grok-1``): Raw ``314B`` base MoE checkpoint trained from scratch by xAI, with an ``8,192``-token context in the released weights and a ``JAX`` reference implementation.
  `Hugging Face <https://huggingface.co/xai-org/grok-1>`__


3. PromptIDE & Open-Source Tooling
----------------------------------

Open-source developer tooling published by ``xai-org`` on GitHub.

- **PromptIDE** (``xai-org/promptide``): Web-based prompt engineering, testing, and visualization IDE for inspecting and iterating on LLM prompts.
  `GitHub <https://github.com/xai-org/promptide>`__
   