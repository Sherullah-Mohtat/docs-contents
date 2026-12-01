========
Google
========

Open-weight models from Google, Google DeepMind, and Google Research, listed by family.

- Hugging Face organization: https://huggingface.co/google
- Gemma documentation: https://ai.google.dev/gemma
- GitHub (Gemma library): https://github.com/google-deepmind/gemma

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
     - Gemma Core
     - Feb 2024 - Jun 2026
     - Foundation and instruction-tuned models, Gemma 1 to 4
   * - 2
     - Specialized Gemma Variants
     - 2024 - 2026
     - Code, recurrent, embeddings, safety, encoder-decoder
   * - 3
     - PaliGemma
     - Jul - Dec 2024
     - Vision-language models
   * - 4
     - Health AI Developer Foundations
     - 2024 - 2026
     - Medical text, imaging, speech, and therapeutics
   * - 5
     - Encoders, Encoder-Decoders & Time Series
     - Various
     - BERT, T5, FLAN-T5, TimesFM


1. Gemma Core Foundation & Instruction Models
---------------------------------------------

**Released:** 2024 - 2026

Lightweight to mid-scale open models for text generation, reasoning, coding, multilingual tasks, function calling, and multimodal/agentic workflows across edge, workstation, and self-hosted environments.

- **Gemma 4** (April - June 2026, Apache 2.0): Five sizes with built-in thinking modes, native function calling, and 140+ pre-training languages. Context is ``128K`` on the edge models and ``256K`` on the larger ones.
  `Model card <https://ai.google.dev/gemma/docs/core/model_card_4>`__ |
  `Hugging Face models <https://huggingface.co/models?search=google/gemma-4>`__

  - ``31B`` dense (text and image)
  - ``26B-A4B`` MoE (``25.2B`` total / ``3.8B`` active, 128 experts with 8 active plus 1 shared; text and image)
  - ``12B Unified``: encoder-free multimodal model (image, video, and audio input)
  - ``E4B`` and ``E2B``: edge models with image and audio input and per-layer embeddings

- **Gemma 3** (March 2025): ``1B``, ``4B``, ``12B``, and ``27B`` (``128K`` context, 140 languages, function calling, multimodal on ``4B`` and larger).
  `Hugging Face models <https://huggingface.co/models?search=google/gemma-3>`__
- **Gemma 2** (June 2024): ``2B``, ``9B``, and ``27B`` (``8K`` context, Grouped-Query Attention, distillation from larger checkpoints).
  `Hugging Face models <https://huggingface.co/models?search=google/gemma-2>`__
- **Gemma 1 & Gemma 1.1** (February 2024): ``2B`` and ``7B`` base and instruction-tuned (``-it``) checkpoints (``8K`` context).
  `gemma-7b <https://huggingface.co/google/gemma-7b>`__ |
  `gemma-2b <https://huggingface.co/google/gemma-2b>`__


2. Specialized Gemma Variants
-----------------------------

Task-specific adaptations built on or alongside Gemma for code completion, recurrent sequence modeling, multimodal embeddings, and content moderation.

- **CodeGemma**: ``2B`` and ``7B`` code-specialized checkpoints (``base`` and ``-it``) derived from Gemma 1.
  `Hugging Face models <https://huggingface.co/models?search=google/codegemma>`__
- **RecurrentGemma**: ``2B`` and ``9B`` (``base`` and ``-it``) models built on the Griffin recurrent architecture.
  `Hugging Face models <https://huggingface.co/models?search=google/recurrentgemma>`__
- **EmbeddingGemma 2** (Apache 2.0): ``740M`` multimodal embedding model (a ``270M`` text backbone with selectively loadable ``170M`` vision and ``300M`` audio encoders) mapping text, images, video, and audio into one ``768``-dimensional space, with Matryoshka truncation to ``128``, ``256``, or ``512`` dimensions and an ``8K`` context window.
  `Hugging Face <https://huggingface.co/google/embeddinggemma-2>`__ |
  `Model card <https://ai.google.dev/gemma/docs/embeddinggemma/model_card_2>`__
- **ShieldGemma & ShieldGemma 2**: Safety classifiers for text (``2B``, ``9B``, ``27B``) and images (``ShieldGemma 2``, ``4B``).
  `Hugging Face models <https://huggingface.co/models?search=google/shieldgemma>`__
- **DataGemma & T5Gemma**: Retrieval-grounded factual statistical models (``DataGemma``) and encoder-decoder variants (``T5Gemma`` / ``T5Gemma 2``, including ``270m-270m``, ``1b-1b``, and ``4b-4b``).
  `DataGemma <https://huggingface.co/models?search=google/datagemma>`__ |
  `T5Gemma <https://huggingface.co/models?search=google/t5gemma>`__


3. Vision-Language Models (PaliGemma)
-------------------------------------

Lightweight vision-language understanding and transfer for image captioning, visual question answering, OCR, and multimodal tasks.

- **PaliGemma 2** (December 2024): ``SigLIP`` vision encoder with ``Gemma 2`` (``3B``, ``10B``, ``28B``) at ``224``, ``448``, and ``896`` resolutions.
  `Hugging Face models <https://huggingface.co/models?search=google/paligemma2>`__
- **PaliGemma** (July 2024): ``3B`` model combining ``SigLIP-So400m`` with ``Gemma 1 2B``.
  `Hugging Face models <https://huggingface.co/models?search=google/paligemma-3b>`__


4. Health & Biomedical Open Models (Health AI Developer Foundations)
--------------------------------------------------------------------

Clinical text comprehension, medical imaging, biomedical speech recognition, therapeutics discovery, and pathology/respiratory audio embeddings.

- **MedGemma**: ``4B`` multimodal and ``27B`` text models for clinical text reasoning and medical image analysis.
  `Hugging Face models <https://huggingface.co/models?search=google/medgemma>`__
- **MedASR & MedSigLIP**: Medical speech recognition (``MedASR``) and medical vision/embedding encoders (``MedSigLIP``).
  `MedSigLIP <https://huggingface.co/models?search=google/medsiglip>`__ |
  `MedASR <https://huggingface.co/models?search=google/medasr>`__
- **TxGemma, HeAR & Path Foundation**: Models and embeddings for therapeutics development (``TxGemma``), respiratory acoustic health (``HeAR``), and histopathology (``Path Foundation``).
  `TxGemma <https://huggingface.co/models?search=google/txgemma>`__ |
  `HeAR <https://huggingface.co/google/hear>`__ |
  `Path Foundation <https://huggingface.co/google/path-foundation>`__


5. Foundational Encoders, Encoder-Decoders & Time-Series Models
---------------------------------------------------------------

Foundational NLP representations, instruction-tuned sequence-to-sequence tasks, and time-series forecasting.

- **BERT & T5 / FLAN-T5**: Classic open-source transformer encoders (``bert-base-cased``, ``bert-base-uncased``, ``bert-large-*``) and encoder-decoder models (``T5`` and instruction-tuned ``FLAN-T5``, Apache 2.0).
  `BERT <https://huggingface.co/google-bert>`__ |
  `T5 <https://huggingface.co/google-t5>`__ |
  `FLAN-T5 <https://huggingface.co/models?search=google/flan-t5>`__
- **TimesFM**: Open time-series foundation models for forecasting.
  `GitHub <https://github.com/google-research/timesfm>`__ |
  `Hugging Face models <https://huggingface.co/models?search=google/timesfm>`__

--------------------------------------------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
