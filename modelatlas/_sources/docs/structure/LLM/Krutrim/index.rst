================
Krutrim (Ola)
================

Open-weight Indic-focused models from Ola Krutrim, listed by model family.

- Hugging Face organization: https://huggingface.co/krutrim-ai-labs
- GitHub organization: https://github.com/ola-krutrim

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
     - Krutrim-2
     - Early 2025
     - 12B general-purpose Indic and English language model
   * - 2
     - Chitrarth
     - 2025
     - Vision-language for English and Indian languages
   * - 3
     - Krutrim-Translate
     - 2025
     - Indic translation with a 4096-token context
   * - 4
     - Earlier & Companion Releases
     - Various
     - Krutrim-1 and OCR research assets


1. Krutrim-2 General & Instruction Models
-----------------------------------------

**License:** Krutrim Community License Agreement v1.0 |
`GitHub <https://github.com/ola-krutrim/Krutrim-2-12B>`__

Mid-sized general-purpose text generation, instruction following, coding/math tasks, and Indian language and cultural context understanding (``12B`` dense transformer built on ``Mistral-NeMo 12B``, trained December 2024 to January 2025).

- **Krutrim-2-Base**: Foundation model trained on the ``MN12B`` architecture with enhanced Indic and cultural context coverage.
  `Hugging Face organization <https://huggingface.co/krutrim-ai-labs>`__
- **Krutrim-2-Instruct**: Fine-tuned and aligned instruction and chat checkpoint, evaluated across English, coding/math, Indic benchmarks, and ``BharatBench``.
  `Hugging Face <https://huggingface.co/krutrim-ai-labs/Krutrim-2-instruct>`__


2. Chitrarth Vision-Language Models
-----------------------------------

**License:** Krutrim Community License |
`GitHub <https://github.com/ola-krutrim/Chitrarth>`__

Multimodal visual understanding, image explanation, and visual question answering for English and Indian languages.

- **Chitrarth-1**: Open-weight vision-language model built on ``Krutrim-1`` with a ``SigLIP`` visual encoder and a 2-layer MLP projector. Supports commercial use, fine-tuning, and local inference.
  `Hugging Face <https://huggingface.co/krutrim-ai-labs/chitrarth>`__


3. Krutrim Translate Sequence-to-Sequence Models
------------------------------------------------

**License:** Krutrim Community License |
`GitHub <https://github.com/ola-krutrim/KrutrimTranslate>`__

Multilingual translation across Indian languages (``IN22-gen`` and ``IN22-conv`` benchmarks), with up to a ``4096``-token context window.

- **Krutrim-Translate**: Transformer sequence-to-sequence translation model built on ``IndicTrans2`` with its context extended from ``256`` to ``4096`` tokens, with ``ctranslate2`` inference support. The weights are gated, so you need to accept the terms on Hugging Face.
  `Hugging Face <https://huggingface.co/krutrim-ai-labs/Krutrim-Translate>`__


4. Earlier & Companion Releases
-------------------------------

Earlier Indic language generation experiments and document/OCR research benchmarks.

- **Krutrim-1** (``7B``): Early Indic-focused language model (``7.3B`` parameters, trained on ``2T`` tokens), the base for Chitrarth and a baseline in Krutrim-2 evaluations.
  `Hugging Face organization <https://huggingface.co/krutrim-ai-labs>`__
- **OCR & document research assets**: Document orientation detection and OCR research benchmark resources.
  `ocr_rotation_bench <https://huggingface.co/krutrim-ai-labs>`__

--------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   
   