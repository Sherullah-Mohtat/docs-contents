======
01.AI
======

Open-weight model families released by 01.AI, listed chronologically.

- Hugging Face organization: https://huggingface.co/01-ai
- GitHub organization: https://github.com/01-ai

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
     - Yi Base & Chat
     - November 2023
     - Bilingual (English/Chinese) foundation and chat models
   * - 2
     - Yi-VL
     - January 2024
     - Vision-language (multimodal)
   * - 3
     - Yi-1.5
     - May 2024
     - Upgraded base and chat models
   * - 4
     - Yi-Coder
     - September 2024
     - Code generation


1. Yi Base & Chat Series
------------------------

**Released:** November 2023 | `GitHub repo <https://github.com/01-ai/Yi>`__

Bilingual (English and Chinese) foundation and instruction-tuned open-weight models, trained from scratch.

- **Yi-6B**: 6B parameters, base. 4K context.
  `Hugging Face <https://huggingface.co/01-ai/Yi-6B>`__
- **Yi-6B-Chat**: 6B parameters, chat. 4K context.
  `Hugging Face <https://huggingface.co/01-ai/Yi-6B-Chat>`__ |
  `4-bit <https://huggingface.co/01-ai/Yi-6B-Chat-4bits>`__ |
  `8-bit <https://huggingface.co/01-ai/Yi-6B-Chat-8bits>`__
- **Yi-9B**: 9B parameters, base only. Trained continuously from Yi-6B on additional tokens.
  `Hugging Face <https://huggingface.co/01-ai/Yi-9B>`__
- **Yi-34B**: 34B parameters, flagship base. 4K context.
  `Hugging Face <https://huggingface.co/01-ai/Yi-34B>`__
- **Yi-34B-Chat**: 34B parameters, flagship chat. 4K context.
  `Hugging Face <https://huggingface.co/01-ai/Yi-34B-Chat>`__ |
  `4-bit <https://huggingface.co/01-ai/Yi-34B-Chat-4bits>`__ |
  `8-bit <https://huggingface.co/01-ai/Yi-34B-Chat-8bits>`__

Extended-context base variants supporting up to a 200K-token context window:

- **Yi-6B-200K**: `Hugging Face <https://huggingface.co/01-ai/Yi-6B-200K>`__
- **Yi-9B-200K**: `Hugging Face <https://huggingface.co/01-ai/Yi-9B-200K>`__
- **Yi-34B-200K**: `Hugging Face <https://huggingface.co/01-ai/Yi-34B-200K>`__


2. Yi-VL Multimodal Series
--------------------------

**Released:** January 2024 | `GitHub repo <https://github.com/01-ai/Yi>`__

Open-weight vision-language models for image understanding, chart/document reading, and visual reasoning.

- **Yi-VL-6B**: 6B-parameter multimodal model.
  `Hugging Face <https://huggingface.co/01-ai/Yi-VL-6B>`__
- **Yi-VL-34B**: 34B-parameter multimodal model.
  `Hugging Face <https://huggingface.co/01-ai/Yi-VL-34B>`__


3. Yi-1.5 Series
----------------

**Released:** May 2024 | `GitHub repo <https://github.com/01-ai/Yi-1.5>`__ |
`Hugging Face collection <https://huggingface.co/collections/01-ai/yi-15-2024-05>`__

Upgraded open-weight generation built on continuous pretraining (500B additional tokens) and diverse fine-tuning, with improved coding, math, reasoning, and instruction following. Every size is available in 4K, 16K, and 32K context variants (see the collection for each variant).

- **Yi-1.5-6B**: 6B parameters, base.
  `Hugging Face <https://huggingface.co/01-ai/Yi-1.5-6B>`__
- **Yi-1.5-6B-Chat**: 6B parameters, chat.
  `Hugging Face <https://huggingface.co/01-ai/Yi-1.5-6B-Chat>`__
- **Yi-1.5-9B**: 9B parameters, base.
  `Hugging Face <https://huggingface.co/01-ai/Yi-1.5-9B>`__
- **Yi-1.5-9B-Chat**: 9B parameters, chat.
  `Hugging Face <https://huggingface.co/01-ai/Yi-1.5-9B-Chat>`__
- **Yi-1.5-34B**: 34B parameters, base.
  `Hugging Face <https://huggingface.co/01-ai/Yi-1.5-34B>`__
- **Yi-1.5-34B-Chat**: 34B parameters, chat.
  `Hugging Face <https://huggingface.co/01-ai/Yi-1.5-34B-Chat>`__


4. Yi-Coder Series
------------------

**Released:** September 2024 | `GitHub repo <https://github.com/01-ai/Yi-Coder>`__ |
`Hugging Face collection <https://huggingface.co/collections/01-ai/yi-coder>`__

Compact open-weight code generation models supporting 52 programming languages and a 128K context window.

- **Yi-Coder-1.5B**: 1.5B parameters, base.
  `Hugging Face <https://huggingface.co/01-ai/Yi-Coder-1.5B>`__
- **Yi-Coder-1.5B-Chat**: 1.5B parameters, chat.
  `Hugging Face <https://huggingface.co/01-ai/Yi-Coder-1.5B-Chat>`__
- **Yi-Coder-9B**: 9B parameters, base.
  `Hugging Face <https://huggingface.co/01-ai/Yi-Coder-9B>`__
- **Yi-Coder-9B-Chat**: 9B parameters, chat.
  `Hugging Face <https://huggingface.co/01-ai/Yi-Coder-9B-Chat>`__

--------------------------------------------------------------------------------------------------------------------------


.. toctree::
   :hidden:
   :maxdepth: 3
   
   