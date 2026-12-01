=============
EleutherAI
=============

Open-weight models, datasets, and tooling from EleutherAI, listed in the order below.

- Hugging Face organization: https://huggingface.co/EleutherAI
- GitHub organization: https://github.com/EleutherAI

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
     - Pythia
     - 2023
     - Scaling and interpretability suite with open checkpoints
   * - 2
     - GPT-NeoX
     - 2022
     - 20B dense language model
   * - 3
     - GPT-J
     - 2021
     - 6B open GPT-3 alternative
   * - 4
     - GPT-Neo
     - 2021
     - Early GPT-3-style replications
   * - 5
     - SAEs & Deep Ignorance
     - 2024 - 2025
     - Sparse autoencoders and safety-filtering research
   * - 6
     - Specialized Research Models
     - 2022 - 2023
     - Math, Korean, finance, and prototypes
   * - 7
     - Datasets & Infrastructure
     - Various
     - The Pile, training and evaluation tooling


1. Pythia Scaling & Interpretability Suite
------------------------------------------

**Released:** 2023 | **License:** Apache 2.0 | `GitHub <https://github.com/EleutherAI/pythia>`__

Controlled interpretability, training-dynamics, memorization, and scaling research across models trained on the same data in the same order (``300B`` tokens on the Pile and the deduplicated Pile, with ``154`` intermediate checkpoints per run).

- **Core parameter scales**: ``14M``, ``31M``, ``70M``, ``160M``, ``410M``, ``1B``, ``1.4B``, ``2.8B``, ``6.9B``, and ``12B`` (including ``v0`` runs and multi-seed runs for smaller scales).
  `70M <https://huggingface.co/EleutherAI/pythia-70m>`__ |
  `410M <https://huggingface.co/EleutherAI/pythia-410m>`__ |
  `1B <https://huggingface.co/EleutherAI/pythia-1b>`__ |
  `1.4B <https://huggingface.co/EleutherAI/pythia-1.4b>`__ |
  `2.8B <https://huggingface.co/EleutherAI/pythia-2.8b>`__ |
  `6.9B <https://huggingface.co/EleutherAI/pythia-6.9b>`__ |
  `12B <https://huggingface.co/EleutherAI/pythia-12b>`__
- **Training corpus variants**: Released for both the standard Pile (``pythia-*``) and the deduplicated Pile (``pythia-*-deduped``).
  `All Pythia models <https://huggingface.co/models?search=EleutherAI/pythia>`__


2. GPT-NeoX Family
------------------

**Released:** 2022 | **License:** Apache 2.0 | `GitHub (gpt-neox) <https://github.com/EleutherAI/gpt-neox>`__

Large-scale autoregressive language modeling trained with the open-source ``GPT-NeoX`` distributed training framework.

- **GPT-NeoX-20B**: ``20B`` dense causal language model trained on the Pile, with untied LayerNorm and an updated BPE tokenizer.
  `Hugging Face <https://huggingface.co/EleutherAI/gpt-neox-20b>`__


3. GPT-J Family
---------------

**Released:** 2021 | **License:** Apache 2.0 | `GitHub (Mesh Transformer JAX) <https://github.com/kingoflolz/mesh-transformer-jax>`__

Open-source alternative to GPT-3 for general text generation, zero-shot evaluation, and early community fine-tuning.

- **GPT-J-6B**: ``6B`` dense transformer trained on the Pile with Mesh Transformer JAX.
  `Hugging Face <https://huggingface.co/EleutherAI/gpt-j-6b>`__


4. GPT-Neo Family
-----------------

**Released:** 2021 | `GitHub <https://github.com/EleutherAI/gpt-neo>`__

Early open-source replications of the GPT-3 architecture for local experimentation, research, and text generation.

- **GPT-Neo checkpoints**:
  `125M <https://huggingface.co/EleutherAI/gpt-neo-125m>`__ |
  `1.3B <https://huggingface.co/EleutherAI/gpt-neo-1.3B>`__ |
  `2.7B <https://huggingface.co/EleutherAI/gpt-neo-2.7B>`__


5. Mechanistic Interpretability & Safety Research Models
--------------------------------------------------------

**Released:** 2024 - 2025

Sparse feature extraction, circuit discovery, and safety/filtering research (pretraining and annealing filtering, circuit-breaking experiments).

- **Sparse Autoencoders (SAEs)** (MIT): Open-weight SAE checkpoints trained on Llama 3 / 3.1 ``8B`` activations, organized by layer or hookpoint, and also SAEs trained on Pythia models. Load them with the EleutherAI ``sae`` library.
  `sae-llama-3-8b-32x-v2 <https://huggingface.co/EleutherAI/sae-llama-3-8b-32x-v2>`__ |
  `sae-llama-3-8b-32x <https://huggingface.co/EleutherAI/sae-llama-3-8b-32x>`__ |
  `sae-llama-3.1-8b-32x <https://huggingface.co/EleutherAI/sae-llama-3.1-8b-32x>`__ |
  `sae-llama-3-8b-64x <https://huggingface.co/EleutherAI/sae-llama-3-8b-64x>`__
- **Deep Ignorance research checkpoints**: ``deep-ignorance-unfiltered`` alongside pretraining-filtered, annealing-filtered, and circuit-broken variants.
  `deep-ignorance-unfiltered <https://huggingface.co/EleutherAI/deep-ignorance-unfiltered>`__


6. Specialized & Early Research Models
--------------------------------------

**Released:** 2022 - 2023

Additional open research models and domain-specific checkpoints.

- **Llemma** (``7B``, ``34B``): Mathematical reasoning models continued-pretrained on Proof-Pile-2 from Code Llama.
  `GitHub <https://github.com/EleutherAI/math-lm>`__ |
  `Llemma-7B <https://huggingface.co/EleutherAI/llemma_7b>`__ |
  `Llemma-34B <https://huggingface.co/EleutherAI/llemma_34b>`__
- **Polyglot-Ko** (``1.3B``, ``3.8B``, ``5.8B``, ``12.8B``): Korean autoregressive language models from EleutherAI's Korean research group.
  `GitHub <https://github.com/EleutherAI/polyglot>`__ |
  `1.3B <https://huggingface.co/EleutherAI/polyglot-ko-1.3b>`__ |
  `3.8B <https://huggingface.co/EleutherAI/polyglot-ko-3.8b>`__ |
  `5.8B <https://huggingface.co/EleutherAI/polyglot-ko-5.8b>`__ |
  `12.8B <https://huggingface.co/EleutherAI/polyglot-ko-12.8b>`__
- **FinPythia** (``1B``, ``6.9B``): Financial-domain continued-pretrained checkpoints built on Pythia.
  `Hugging Face organization <https://huggingface.co/EleutherAI>`__
- **CodeParrot & early prototypes**: Early code generation and architectural exploration checkpoints.
  `Hugging Face organization <https://huggingface.co/EleutherAI>`__


7. Open Datasets, Training & Evaluation Infrastructure
------------------------------------------------------

Foundational open datasets, distributed training frameworks, and interpretability/evaluation toolkits.

- **The Pile**: ``~800GB`` to ``825GB`` diverse open pretraining corpus spanning 22 academic, code, and web subsets.
  `Project page <https://pile.eleuther.ai/>`__
- **GPT-NeoX & Megatron-DeepSpeed**: Distributed large-scale language model training libraries.
  `gpt-neox <https://github.com/EleutherAI/gpt-neox>`__
- **lm-evaluation-harness**: Standard open-source framework for reproducible few-shot and zero-shot LLM benchmarking.
  `GitHub <https://github.com/EleutherAI/lm-evaluation-harness>`__
- **sparsify**: Open-source toolkit for training Sparse Autoencoders (SAEs) on neural network activations.
  `GitHub <https://github.com/EleutherAI/sparsify>`__ |
  `sae (earlier repo) <https://github.com/EleutherAI/sae>`__

------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   