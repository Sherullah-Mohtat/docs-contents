==========
AI21 Labs
==========

Open-weight Jamba model families released by AI21 Labs, listed chronologically.

- Hugging Face organization: https://huggingface.co/ai21labs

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
     - Jamba Base & Instruct
     - March 2024
     - First production-scale hybrid SSM-Transformer
   * - 2
     - Jamba 1.5
     - August 2024
     - Instruction-tuned Mini and Large
   * - 3
     - Jamba 1.6 & 1.7
     - March / July 2025
     - Iterative updates to Mini and Large
   * - 4
     - Jamba Reasoning 3B
     - October 2025
     - Compact reasoning model for edge use
   * - 5
     - Jamba2
     - January 2026
     - Enterprise reliability and grounding
   * - 6
     - Quantized, Experimental & Datasets
     - Various
     - FP8/GGUF checkpoints, dev weights, open resources


1. Jamba Base & Instruct
------------------------

**Released:** March 2024 | **License:** Apache 2.0 | **Context:** 256K

First production-scale hybrid SSM-Transformer model with open weights.

- **Jamba**: Hybrid Mamba-Transformer Mixture-of-Experts (MoE), 52B total / 12B active parameters. Designed for high long-context throughput and single-80GB-GPU inference.
  `Hugging Face <https://huggingface.co/ai21labs/Jamba-v0.1>`__


2. Jamba 1.5 Series
-------------------

**Released:** August 2024 | **License:** Jamba Open Model License | **Context:** 256K |
`Hugging Face collection <https://huggingface.co/collections/ai21labs/jamba-15>`__

Upgraded open-weight instruction-tuned hybrid models, released with open-source ``ExpertsInt8`` quantization code.

- **Jamba 1.5 Mini**: 52B total / 12B active, hybrid MoE tuned for high long-context throughput.
  `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba-Mini-1.5>`__
- **Jamba 1.5 Large**: 398B total / 94B active, hybrid MoE flagship for complex reasoning, RAG, and long-document workflows.
  `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba-Large-1.5>`__


3. Jamba 1.6 & 1.7 Iterations
-----------------------------

**Released:** March 2025 (1.6), July 2025 (1.7) | **Context:** 256K

Iterative updates to the Jamba line across the Mini and Large tiers. Both versions keep the same sizes: Mini at 52B total / 12B active and Large at 398B total / 94B active.

Jamba 1.6 (`collection <https://huggingface.co/collections/ai21labs/jamba-16>`__):

- **Jamba 1.6 Mini**: `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba-Mini-1.6>`__
- **Jamba 1.6 Large**: `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba-Large-1.6>`__

Jamba 1.7:

- **Jamba 1.7 Mini**: `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba-Mini-1.7>`__
- **Jamba 1.7 Large**: `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba-Large-1.7>`__


4. Jamba Reasoning 3B
---------------------

**Released:** October 2025 | **Context:** 256K

Compact open-weight reasoning model designed for efficient local and edge deployment.

- **Jamba Reasoning 3B**: 3B-parameter hybrid reasoning model.
  `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba-Reasoning-3B>`__ |
  `GGUF <https://huggingface.co/ai21labs/AI21-Jamba-Reasoning-3B-GGUF>`__


5. Jamba2 Series
----------------

**Released:** January 2026 | **License:** Apache 2.0 | **Context:** 256K

Open-weight hybrid models focused on enterprise reliability, instruction following, and grounding.

- **Jamba2 3B**: Compact 3B model built for on-device execution and agentic workflows.
  `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba2-3B>`__
- **Jamba2 Mini**: 52B total / 12B active hybrid MoE balancing efficiency, steerability, and enterprise QA throughput.
  `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba2-Mini>`__


6. Quantized, Experimental & Open Datasets
------------------------------------------

Additional checkpoints, quantization formats, and open research resources.

**FP8 & GGUF checkpoints**

- **AI21-Jamba2-Mini-FP8**: `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba2-Mini-FP8>`__
- **AI21-Jamba-Mini-1.7-FP8**: `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba-Mini-1.7-FP8>`__
- **AI21-Jamba-Large-1.7-FP8**: `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba-Large-1.7-FP8>`__
- **AI21-Jamba-Reasoning-3B-GGUF**: `Hugging Face <https://huggingface.co/ai21labs/AI21-Jamba-Reasoning-3B-GGUF>`__

**Early & development checkpoints**

- **Jamba-v0.1**: 52B. `Hugging Face <https://huggingface.co/ai21labs/Jamba-v0.1>`__
- **Jamba-tiny-dev**: 0.3B. `Hugging Face <https://huggingface.co/ai21labs/Jamba-tiny-dev>`__
- **Jamba-tiny-reward-dev**: 0.3B. `Hugging Face <https://huggingface.co/ai21labs/Jamba-tiny-reward-dev>`__
- **Jamba-tiny-random**: 0.1B. `Hugging Face <https://huggingface.co/ai21labs/Jamba-tiny-random>`__

**Open datasets & tooling**

- **LIFTBench**, **aggregative_questions**: open evaluation benchmarks. Listed on the
  `organization's Hugging Face page <https://huggingface.co/ai21labs>`__.
- **ExpertsInt8**: quantization code released with Jamba 1.5.

---------------------------------------------------------------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   