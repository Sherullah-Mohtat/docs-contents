=====================
Cohere / Cohere Labs
=====================

Open-weight models and datasets from Cohere and Cohere Labs, listed by category. Older ``CohereForAI`` links redirect to the current ``CohereLabs`` organization.

- Hugging Face organization: https://huggingface.co/CohereLabs
- Hugging Face collections: https://huggingface.co/CohereLabs/collections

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
     - Command & Reasoning Models
     - 2024 - 2026
     - Command A, Command A+, Command A Vision, Command A Reasoning, Command R
   * - 2
     - Aya & Tiny Aya
     - 2024 - 2026
     - Multilingual research models for edge deployment
   * - 3
     - Datasets & Community Resources
     - Various
     - Aya Dataset, Aya Collection, Spaces


1. Open-Weight Command & Reasoning Models
-----------------------------------------

Open-weight checkpoints for RAG, tool use, multilingual generation, and reasoning.
`Command Models collection <https://huggingface.co/collections/CohereLabs/command-models>`__

- **Command A** (March 2025): ``256K`` context for tool use, agents, RAG, and multilingual tasks.
  `c4ai-command-a-03-2025 <https://huggingface.co/CohereLabs/c4ai-command-a-03-2025>`__
- **Command A+** (May 2026): ``218B`` total / ``25B`` active sparse MoE under Apache 2.0, with a ``128K`` context window, text and image input, reasoning, agentic workflows, and translation. Cohere's first MoE model.
  `Collection <https://huggingface.co/collections/CohereLabs/command-a-plus>`__ |
  `command-a-plus-05-2026 <https://huggingface.co/CohereLabs/command-a-plus-05-2026>`__ |
  `bf16 <https://huggingface.co/CohereLabs/command-a-plus-05-2026-bf16>`__ |
  `w4a4 <https://huggingface.co/CohereLabs/command-a-plus-05-2026-w4a4>`__
- **Command A Vision** (July 2025): Open-weight multimodal model with a ``128K`` context window for charts, tables, OCR, and document Q&A.
  `command-a-vision-07-2025 <https://huggingface.co/CohereLabs/command-a-vision-07-2025>`__
- **Command A Reasoning** (August 2025): Open-weight reasoning model with a ``256K`` context window across 23 languages.
  `command-a-reasoning-08-2025 <https://huggingface.co/CohereLabs/command-a-reasoning-08-2025>`__
- **Command R & Command R7B** (2024): Open-weight RAG and tool-use models under CC-BY-NC with the Cohere Labs Acceptable Use Policy (AUP).
  `c4ai-command-r-v01 <https://huggingface.co/CohereLabs/c4ai-command-r-v01>`__ (``35B``, ``128K``) |
  `command-r-08-2024 <https://huggingface.co/CohereLabs/c4ai-command-r-08-2024>`__ |
  `command-r7b-12-2024 <https://huggingface.co/CohereLabs/c4ai-command-r7b-12-2024>`__ (``128K``)


2. Aya & Tiny Aya Multilingual Open Research Models
---------------------------------------------------

Multilingual open research checkpoints from **Cohere Labs**, designed for broad language coverage and local/edge deployment.

- **Tiny Aya Family** (February - March 2026): ``3B`` / ``3.35B`` multilingual models trained on 70+ languages, under CC-BY-NC with the Cohere Labs AUP. A ``Base`` model plus ``Global`` (balanced across regions) and three regional chat variants: ``Earth`` (West Asian and African languages), ``Fire`` (South Asian), and ``Water`` (European and Asia-Pacific).
  `Collection <https://huggingface.co/collections/CohereLabs/tiny-aya>`__ |
  `Space <https://huggingface.co/spaces/CohereLabs/tiny-aya>`__ |
  `base <https://huggingface.co/CohereLabs/tiny-aya-base>`__ |
  `global <https://huggingface.co/CohereLabs/tiny-aya-global>`__ |
  `earth <https://huggingface.co/CohereLabs/tiny-aya-earth>`__ |
  `fire <https://huggingface.co/CohereLabs/tiny-aya-fire>`__ |
  `water <https://huggingface.co/CohereLabs/tiny-aya-water>`__
- **Tiny Aya GGUF quantizations**:
  `global <https://huggingface.co/CohereLabs/tiny-aya-global-GGUF>`__ |
  `earth <https://huggingface.co/CohereLabs/tiny-aya-earth-GGUF>`__ |
  `fire <https://huggingface.co/CohereLabs/tiny-aya-fire-GGUF>`__ |
  `water <https://huggingface.co/CohereLabs/tiny-aya-water-GGUF>`__
- **Tiny Aya L2-Thinker**: ``3.35B`` reasoning model across 60 languages.
  `Hugging Face organization <https://huggingface.co/CohereLabs>`__
- **Aya 23 / Aya Expanse lineage**: Multilingual open-weight models (``Aya 23`` ``8B`` and ``Aya Expanse``, which covers 23 languages).
  `Aya Expanse collection <https://huggingface.co/collections/CohereLabs/cohere-labs-aya-expanse>`__ |
  `aya-23-8B <https://huggingface.co/CohereLabs/aya-23-8B>`__


3. Open Datasets & Community Resources
--------------------------------------

Open multilingual datasets and spaces published for fine-tuning and alignment research.

- **Aya Dataset & Aya Collection**: Human-annotated multilingual prompt-completion datasets, used for multilingual instruction tuning and DPO/ORPO preference dataset creation.
  `Aya Datasets collection <https://huggingface.co/collections/CohereLabs/aya-datasets>`__ |
  `aya_dataset <https://huggingface.co/datasets/CohereLabs/aya_dataset>`__ (71 languages) |
  `aya_collection <https://huggingface.co/datasets/CohereLabs/aya_collection>`__
- **Cohere Labs Hugging Face Spaces & Collections**: Interactive demos and model collections.
  `tiny-aya Space <https://huggingface.co/spaces/CohereLabs/tiny-aya>`__ |
  `All collections <https://huggingface.co/CohereLabs/collections>`__

----------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   