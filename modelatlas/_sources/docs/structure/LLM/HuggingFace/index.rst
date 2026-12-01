===========================
Hugging Face / BigScience
===========================

Open-weight models from Hugging Face teams and the BigScience workshop, listed by family.

- Hugging Face (SmolLM and SmolVLM): https://huggingface.co/HuggingFaceTB
- Hugging Face (Idefics): https://huggingface.co/HuggingFaceM4
- BigScience: https://huggingface.co/bigscience
- GitHub (SmolLM and SmolVLM): https://github.com/huggingface/smollm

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
     - SmolLM
     - 2024 - 2025
     - Compact language models for edge and on-device use
   * - 2
     - SmolVLM & SmolVLA
     - 2024 - 2025
     - Small vision-language and robotics action models
   * - 3
     - Idefics
     - 2023 - 2024
     - Open vision-language models
   * - 4
     - BLOOM, BLOOMZ & mT0
     - 2022
     - Open multilingual models from the BigScience workshop


1. SmolLM Compact Language Models (HuggingFaceTB)
-------------------------------------------------

**Released:** 2024 - 2025 | **License:** Apache 2.0 |
`GitHub <https://github.com/huggingface/smollm>`__

Lightweight open-weight models for text generation, instruction following, multilingual support, and edge/on-device inference.

- **SmolLM3** (July 2025): Open-weight ``3B`` multilingual language model trained on ``11T`` tokens with dual-mode reasoning (``think`` / ``no_think``), a ``128K`` context window, and full training transparency.
  `Collection <https://huggingface.co/collections/HuggingFaceTB/smollm3-686d33c1fdffe8e635317e23>`__ |
  `SmolLM3-3B <https://huggingface.co/HuggingFaceTB/SmolLM3-3B>`__ |
  `Base <https://huggingface.co/HuggingFaceTB/SmolLM3-3B-Base>`__
- **SmolLM2** (``135M``, ``360M``, ``1.7B``): Compact base and instruct models for fast local and edge execution.
  `Collection <https://huggingface.co/collections/HuggingFaceTB/smollm2-6723884218bcda64b34d7db9>`__ |
  `135M-Instruct <https://huggingface.co/HuggingFaceTB/SmolLM2-135M-Instruct>`__ |
  `360M-Instruct <https://huggingface.co/HuggingFaceTB/SmolLM2-360M-Instruct>`__ |
  `1.7B-Instruct <https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct>`__
- **SmolLM** (``135M``, ``360M``, ``1.7B``): Initial family of small-footprint language models for resource-constrained environments.
  `Hugging Face collections <https://huggingface.co/HuggingFaceTB>`__


2. SmolVLM & SmolVLA Vision-Language / Action Models (HuggingFaceTB)
--------------------------------------------------------------------

**Released:** 2024 - 2025 | **License:** Apache 2.0

Compact multimodal image/video understanding and embodied robotics control with low memory footprints.

- **SmolVLM2** (``256M``, ``500M``, ``2.2B``): Small vision-language models supporting image and video input on edge and mobile hardware.
  `Collection <https://huggingface.co/collections/HuggingFaceTB/smolvlm2>`__
- **SmolVLM** (``2B``, plus ``256M`` / ``500M`` variants): Base, Instruct, Instruct-DPO, and Synthetic checkpoints for visual QA, document/text reading, and multi-image conversations.
  `Collection <https://huggingface.co/collections/HuggingFaceTB/smolvlm>`__ |
  `Instruct <https://huggingface.co/HuggingFaceTB/SmolVLM-Instruct>`__ |
  `Base <https://huggingface.co/HuggingFaceTB/SmolVLM-Base>`__ |
  `Synthetic <https://huggingface.co/HuggingFaceTB/SmolVLM-Synthetic>`__ |
  `Instruct-DPO <https://huggingface.co/HuggingFaceTB/SmolVLM-Instruct-DPO>`__
- **SmolVLA** (``~450M``): Vision-language-action model built on ``SmolVLM2-500M`` for robotics tasks.
  `GitHub (LeRobot) <https://github.com/huggingface/lerobot>`__ |
  `Hugging Face <https://huggingface.co/lerobot/smolvla_base>`__


3. Idefics Vision-Language Models (HuggingFaceM4)
-------------------------------------------------

Open-weight multimodal visual question answering, captioning, and multi-image/document reasoning.

- **Idefics, Idefics2 & Idefics3**: Iterative open vision-language generations trained on open multimodal corpora such as ``the_cauldron`` and ``Docmatix``.
  `Hugging Face models <https://huggingface.co/models?search=HuggingFaceM4/idefics>`__ |
  `the_cauldron <https://huggingface.co/datasets/HuggingFaceM4/the_cauldron>`__ |
  `Docmatix <https://huggingface.co/datasets/HuggingFaceM4/Docmatix>`__


4. BLOOM & BLOOMZ / mT0 Multilingual Models (BigScience)
--------------------------------------------------------

**Released:** 2022 | `GitHub (Megatron-DeepSpeed) <https://github.com/bigscience-workshop/Megatron-DeepSpeed>`__

Large-scale open-science multilingual text generation (``BLOOM``) and cross-lingual multitask prompted instruction following (``BLOOMZ`` and ``mT0``). BLOOM and BLOOMZ use the BigScience Responsible AI License (``RAIL``).

- **BLOOM** (``176B`` flagship plus ``560M``, ``1.1B``, ``3B``, ``7.1B``): Autoregressive multilingual language model developed through the BigScience workshop.
  `176B <https://huggingface.co/bigscience/bloom>`__ |
  `560M <https://huggingface.co/bigscience/bloom-560m>`__ |
  `1.1B <https://huggingface.co/bigscience/bloom-1b1>`__ |
  `3B <https://huggingface.co/bigscience/bloom-3b>`__ |
  `7.1B <https://huggingface.co/bigscience/bloom-7b1>`__
- **BLOOMZ** (``560M``, ``7.1B-mt``, and additional scales): Multitask prompted fine-tuned checkpoints built on BLOOM.
  `Hugging Face models <https://huggingface.co/models?search=bigscience/bloomz>`__
- **mT0** (``mt0-small``, ``mt0-base``, ``mt0-large``, ``mt0-xl``, ``mt0-xxl``): Multilingual encoder-decoder instruction-tuned models for cross-lingual zero-shot and multitask generalization.
  `Hugging Face models <https://huggingface.co/models?search=bigscience/mt0>`__

--------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   
   