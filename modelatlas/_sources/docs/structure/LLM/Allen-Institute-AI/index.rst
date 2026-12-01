======================
Allen Institute for AI
======================

Fully open models, data, and code from Ai2, listed chronologically.

- Hugging Face organization: https://huggingface.co/allenai
- Hugging Face collections: https://huggingface.co/allenai/collections
- GitHub organization: https://github.com/allenai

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
     - OLMo & OLMoE
     - 2024 - early 2025
     - Fully open language models with open data and checkpoints
   * - 2
     - Tulu Post-Training
     - 2024 - 2025
     - Open post-training recipes, RL, deep research
   * - 3
     - OLMo 3 & Variants
     - Late 2025 - 2026
     - Next-generation dense, byte-level, and hybrid models
   * - 4
     - Molmo
     - 2024 - 2026
     - Vision-language and robotics action models
   * - 5
     - Specialized Models & Tooling
     - 2025 - Oct 2026
     - OCR, coding agents, Earth observation, data and eval tools


1. OLMo & OLMoE Language Models
-------------------------------

**Released:** 2024 - early 2025

Open language models built from the ground up with open training data, code, and intermediate checkpoints.

- **OLMo 1** (February 2024): Early fully open language models, including ``1B`` and ``7B`` variants.
  `GitHub <https://github.com/allenai/OLMo>`__ |
  `Hugging Face collection <https://huggingface.co/collections/allenai/olmo-suite>`__
- **OLMoE** (September 2024): First open Mixture-of-Experts model in the OLMo family. ``OLMoE-1B-7B-0924`` has ``7B`` total / ~``1.3B`` active parameters (Apache 2.0).
  `GitHub <https://github.com/allenai/OLMoE>`__ |
  `Hugging Face <https://huggingface.co/allenai/OLMoE-1B-7B-0924>`__
- **OLMo 2** (late 2024 - early 2025): Dense autoregressive models at ``1B``, ``7B``, ``13B``, and ``32B`` (trained up to 6T tokens, post-trained with Tulu 3 / 3.1).
  `GitHub (OLMo-core) <https://github.com/allenai/olmo-core>`__ |
  `Hugging Face <https://huggingface.co/models?search=allenai/OLMo-2>`__


2. Tulu Post-Training & Reasoning Lineup
----------------------------------------

Open post-training models, datasets, and recipes for instruction following, reinforcement learning, and deep research.
`GitHub (open-instruct) <https://github.com/allenai/open-instruct>`__

- **Tulu 3 & Tulu 3.1**: Open instruction-following and post-training model family and recipe.
  `Hugging Face models <https://huggingface.co/models?search=allenai/Llama-3.1-Tulu-3>`__
- **DR Tulu** (November 2025): Open end-to-end training recipe and framework for long-form deep research agents.
  `Hugging Face organization <https://huggingface.co/allenai>`__
- **BAR** (July 2025): Modular post-training framework using Mixture-of-Experts (the Hugging Face collection is named "Branch-Adapt-Route").
  `Hugging Face collections <https://huggingface.co/allenai/collections>`__


3. OLMo 3, OLMo 3.1 & Architectural Variants
--------------------------------------------

**Released:** late 2025 - 2026 | `GitHub (OLMo-core) <https://github.com/allenai/olmo-core>`__

- **OLMo 3 & OLMo 3.1** (November - December 2025): Flagship open models at ``7B`` and ``32B`` under Apache 2.0, with multi-stage pipelines and long-context support.
  `Olmo 3 collection <https://huggingface.co/collections/allenai/olmo-3>`__

  - **Base**:
    `7B <https://huggingface.co/allenai/Olmo-3-1025-7B>`__ |
    `32B <https://huggingface.co/allenai/Olmo-3-1125-32B>`__
  - **Instruct**:
    `7B <https://huggingface.co/allenai/olmo-3-7b-instruct>`__ |
    `3.1 32B <https://huggingface.co/allenai/olmo-3.1-32B-Instruct>`__
  - **Think**:
    `7B <https://huggingface.co/allenai/Olmo-3-7B-Think>`__ |
    `32B <https://huggingface.co/allenai/Olmo-3-32B-Think>`__ |
    `3.1 32B <https://huggingface.co/allenai/Olmo-3.1-32B-Think>`__
  - **RL Zero**:
    `Math <https://huggingface.co/allenai/Olmo-3-7B-RL-Zero-Math>`__ |
    `Code <https://huggingface.co/allenai/Olmo-3-7B-RL-Zero-Code>`__

- **Bolmo** (December 2025): Byte-level language models, ``Bolmo-7B`` (from Olmo 3 7B) and ``Bolmo-1B`` (from OLMo 2 1B).
  `Hugging Face collection <https://huggingface.co/collections/allenai/bolmo>`__ |
  `7B <https://huggingface.co/allenai/Bolmo-7B>`__ |
  `1B <https://huggingface.co/allenai/Bolmo-1B>`__
- **OLMo Hybrid & FlexOlmo** (2025 - 2026): Hybrid transformer + linear-RNN model (``OLMo Hybrid`` ``7B``) and modular expert scaling (``FlexOlmo``).
  `Hugging Face collections <https://huggingface.co/allenai/collections>`__


4. Molmo Multimodal, Vision-Language & Action Models
----------------------------------------------------

Open multimodal models with open weights, data, and code for image/video understanding, pointing, tracking, and robotics.

- **Molmo** (2024): Open vision-language family pioneering image pointing and grounding, including ``Molmo-7B-D-0924`` (Apache 2.0).
  `GitHub <https://github.com/allenai/molmo>`__ |
  `Hugging Face <https://huggingface.co/allenai/Molmo-7B-D-0924>`__
- **Molmo 2** (December 2025): Multi-image and video understanding, pointing, and object tracking (``4B``, ``8B``, and ``Molmo 2-O 7B`` built on an OLMo backbone).
  `Hugging Face collections <https://huggingface.co/allenai/collections>`__
- **MolmoPoint & MolmoAct 2** (2026): Token-based visual pointing (``MolmoPoint``) and 3D action-reasoning robotics model (``MolmoAct 2``).
  `MolmoAct2 collection <https://huggingface.co/collections/allenai/molmoact2-models>`__ |
  `MolmoAct2 <https://huggingface.co/allenai/MolmoAct2>`__ |
  `Think <https://huggingface.co/allenai/MolmoAct2-Think>`__ |
  `Pretrain <https://huggingface.co/allenai/MolmoAct2-Pretrain>`__


5. Specialized Open Models, Earth Observation & Tooling
-------------------------------------------------------

Additional domain-specific open models and lifecycle frameworks from Ai2.

- **olmOCR / olmOCR 2**: Open document OCR and parsing models.
  `GitHub <https://github.com/allenai/olmocr>`__
- **SERA** (January 2026): Open coding agent model family, first in the Open Coding Agents series.
  `Hugging Face collections <https://huggingface.co/allenai/collections>`__
- **OlmoEarth** (November 2025 - October 2026): Multimodal Earth-observation foundation model family. ``OlmoEarth v1.3`` (October 22, 2026) generates 128-dimensional embeddings from Sentinel-1, Sentinel-2, and Landsat imagery, with open provenance tables.
  `GitHub <https://github.com/allenai/olmoearth_pretrain>`__ |
  `v1.3 Base <https://huggingface.co/allenai/OlmoEarth-v1_3-Base>`__ |
  `v1 Base <https://huggingface.co/allenai/OlmoEarth-v1-Base>`__

Open data, deduplication, and evaluation toolkits:

- **Dolma** (pretraining corpora): `Dolma 3 recipes <https://github.com/allenai/dolma3>`__
- **Duplodocus** (deduplication): `GitHub <https://github.com/allenai/duplodocus>`__
- **Datamap-rs** (data cleaning): `GitHub <https://github.com/allenai/datamap-rs>`__
- **Decon** (test-set decontamination): `GitHub <https://github.com/allenai/decon>`__
- **OLMES** (evaluation suite): `GitHub <https://github.com/allenai/olmes>`__
- **IFBench** (evaluation benchmark): `GitHub organization <https://github.com/allenai>`__
- **OlmoTrace** (training data attribution): `GitHub organization <https://github.com/allenai>`__

---------------------------------------------------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   