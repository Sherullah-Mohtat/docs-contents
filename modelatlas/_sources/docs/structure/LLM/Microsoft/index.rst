===========
Microsoft
===========

Open-weight models and tooling from Microsoft, licensed mostly under MIT, listed by model family. Proprietary MAI enterprise models such as ``MAI-Code-2``, ``MAI-Cyber-2-Flash``, ``MAI-Image-2.7``, ``MAI-Realtime-1``, and ``MAI-Transcribe-2`` are excluded.

- Hugging Face organization: https://huggingface.co/microsoft
- GitHub organization: https://github.com/microsoft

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
     - Phi
     - 2023 - 2026
     - Small language, reasoning, and multimodal models
   * - 2
     - BitNet
     - 2025 - 2026
     - 1.58-bit ternary models for CPU and edge inference
   * - 3
     - VibeVoice
     - 2025 - 2026
     - Long-form TTS, real-time TTS, and streaming ASR
   * - 4
     - Florence & Kosmos
     - 2023 - 2024
     - Vision-language foundation models
   * - 5
     - Document AI & OCR
     - 2019 - 2022
     - Layout understanding and OCR
   * - 6
     - Encoders, Biomedical & 3D
     - Various
     - Pre-trained encoders and domain-specific models


1. Phi Small Language, Reasoning & Multimodal Models
----------------------------------------------------

**Released:** 2023 - 2026 | **License:** MIT |
`GitHub (PhiCookBook) <https://github.com/microsoft/PhiCookBook>`__

Open-weight small and mid-sized language, reasoning, and vision-language models.

- **Phi-4 reasoning & multimodal series** (2025 - 2026):
  `Phi-4-Reasoning-Vision-15B <https://huggingface.co/microsoft/phi-4-reasoning-vision-15b>`__
  (``15B`` multimodal model with selective thinking/non-thinking, built on ``SigLIP-2`` and the Phi-4-Reasoning backbone; English-focused, ``16K`` context) |
  `Phi-4-reasoning <https://huggingface.co/microsoft/Phi-4-reasoning>`__ and
  `reasoning-plus <https://huggingface.co/microsoft/Phi-4-reasoning-plus>`__ (``14B`` chain-of-thought and RL reasoning models) |
  `Phi-4 <https://huggingface.co/microsoft/phi-4>`__ (``14B`` dense) |
  `Phi-4-multimodal-instruct <https://huggingface.co/microsoft/Phi-4-multimodal-instruct>`__ (``5.6B``, text, vision, and speech/audio) |
  `Phi-4-mini-instruct <https://huggingface.co/microsoft/Phi-4-mini-instruct>`__ and
  `Phi-4-mini-reasoning <https://huggingface.co/microsoft/Phi-4-mini-reasoning>`__ (``3.8B``)
- **Phi-3 & Phi-3.5 families** (2024): ``Phi-3.5-MoE-instruct`` (``42B`` total / ``6.6B`` active), ``Phi-3.5-vision-instruct`` (``4.2B``), ``Phi-3.5-mini-instruct`` (``3.8B``, ``128K`` context), ``Phi-3-medium`` (``14B``), ``Phi-3-small`` (``7B``), ``Phi-3-mini`` (``3.8B``), and ``Phi-3-vision-128k-instruct`` (``4.2B``).
  `Hugging Face models <https://huggingface.co/models?search=microsoft/Phi-3>`__
- **Phi-2, Phi-1.5 & Phi-1** (2023): Foundational textbook-quality small language models (``2.7B`` and ``1.3B``), plus ``Orca-2`` (``7B`` and ``13B``) instruction-tuned reasoning checkpoints.
  `Phi-2 <https://huggingface.co/microsoft/phi-2>`__ |
  `Orca-2 <https://huggingface.co/models?search=microsoft/Orca-2>`__


2. BitNet 1-Bit Ternary & Edge Inference Models
-----------------------------------------------

**License:** MIT | `GitHub (bitnet.cpp) <https://github.com/microsoft/BitNet>`__

Open-source 1.58-bit ternary (``{-1, 0, 1}``) native language and speech models engineered for fast CPU and edge inference.

- **BitNet b1.58 2B4T** (April 2025): First native 1-bit open-weight ``2B`` LLM, trained from scratch on ``4T`` tokens, with ``GGUF`` / ``bitnet.cpp`` support.
  `Hugging Face <https://huggingface.co/microsoft/bitnet-b1.58-2B-4T>`__
- **VibeVoice-ASR-BitNet** (July 2026): Heterogeneous ``I8_S + I2_S`` 1.58-bit quantized edge speech recognition model for real-time multi-thread CPU execution via ``VibeASR.cpp``.
  `Hugging Face <https://huggingface.co/microsoft/VibeVoice-ASR-BitNet>`__


3. VibeVoice Open-Source Speech & Audio AI Series
-------------------------------------------------

**Released:** 2025 - 2026 | `GitHub <https://github.com/microsoft/VibeVoice>`__

Open-source long-form text-to-speech, real-time streaming TTS, and unified streaming speech recognition models built on a ``7.5 Hz`` acoustic tokenizer.

- **VibeVoice-TTS** (``1.5B`` and ``7B``): Next-token diffusion multi-speaker TTS for expressive conversational audio up to 90 minutes with 4 speakers.
  `VibeVoice-1.5B <https://huggingface.co/microsoft/VibeVoice-1.5B>`__
- **VibeVoice-Realtime** (``0.5B``): Low-latency streaming TTS (~``300 ms`` first audible latency) with streaming text input.
  `VibeVoice-Realtime-0.5B <https://huggingface.co/microsoft/VibeVoice-Realtime-0.5B>`__
- **VibeVoice-ASR & VibeVoice-ASR-Streaming** (2026): Unified speech-to-text with speaker attribution, timestamps, and hotwords across 10 languages. VibeVoice-ASR transcribes up to ``60`` minutes of audio in one pass.
  `Hugging Face models <https://huggingface.co/models?search=microsoft/VibeVoice-ASR>`__


4. Florence & Kosmos Vision-Language Foundation Models
------------------------------------------------------

**License:** MIT

Open-weight prompt-based vision foundation models, multimodal grounding systems, and document-reading VLMs.

- **Florence-2** (``base``, ``large``, ``base-ft``, ``large-ft``): ``0.23B`` and ``0.77B`` sequence-to-sequence vision models trained on ``FLD-5B`` for captioning, detection, grounding, segmentation, and OCR.
  `Hugging Face models <https://huggingface.co/models?search=microsoft/Florence-2>`__
- **Kosmos-2 & Kosmos-2.5**: Grounded multimodal vision-language model (``Kosmos-2``) and a ``1.37B`` text-intensive document/OCR model (``Kosmos-2.5``, with ``kosmos-2.5-chat``).
  `kosmos-2.5 <https://huggingface.co/microsoft/kosmos-2.5>`__
- **LLM2CLIP & X-CLIP**: Vision-language alignment backbones (``LLM2CLIP-Openai-B-16``, ``LLM2CLIP-Openai-L-14-336``) and video-text retrieval models.
  `LLM2CLIP <https://huggingface.co/models?search=microsoft/LLM2CLIP>`__ |
  `X-CLIP <https://huggingface.co/models?search=microsoft/xclip>`__


5. Document AI, OCR & Layout Understanding Models
-------------------------------------------------

Open-weight document layout transformers and optical character recognition models.

- **LayoutLM series** (``LayoutLM``, ``LayoutLMv2``, ``LayoutLMv3``, ``LayoutXLM``): Multimodal text-layout-image transformers for form understanding, receipt parsing, and multilingual document intelligence.
  `Hugging Face models <https://huggingface.co/models?search=microsoft/layoutlm>`__
- **TrOCR & DiT** (``trocr-base``, ``trocr-large``, ``dit-base``, ``dit-large``): End-to-end transformer OCR for printed and handwritten text, and Document Image Transformers.
  `TrOCR <https://huggingface.co/models?search=microsoft/trocr>`__ |
  `DiT <https://huggingface.co/models?search=microsoft/dit>`__


6. Pre-Trained Encoders, Multilingual & Domain-Specific Models
--------------------------------------------------------------

Widely adopted transformer encoders, domain-specialized biomedical and scientific models, and 3D generation.

- **DeBERTa, UniLM, MiniLM, CodeBERT series**: ``DeBERTa`` / ``DeBERTa-v2`` / ``DeBERTa-v3`` (disentangled attention encoders), ``MiniLM`` / ``Multilingual-MiniLM``, ``UniLM`` / ``UniLMv2``, ``CodeBERT`` / ``GraphCodeBERT`` / ``UniXcoder``, and ``DialoGPT``.
  `DeBERTa <https://huggingface.co/models?search=microsoft/deberta>`__ |
  `CodeBERT <https://huggingface.co/microsoft/codebert-base>`__ |
  `DialoGPT <https://huggingface.co/models?search=microsoft/DialoGPT>`__
- **Biomedical, medical & scientific foundation models**: ``BioGPT`` (``BioGPT-Large``), ``PubMedBERT`` / ``BiomedBERT``, ``RAD-DINO`` / ``MAIRA-2`` (radiology vision encoder), ``BioViL-T``, ``MatterGen`` (materials generation), and ``Aurora`` (atmospheric and weather foundation model).
  `BioGPT <https://huggingface.co/models?search=microsoft/BioGPT>`__ |
  `MatterGen <https://github.com/microsoft/mattergen>`__ |
  `Aurora <https://github.com/microsoft/aurora>`__
- **TRELLIS**: Open-weight 3D asset generation model (``TRELLIS-image-large``) using Structured Latents (``SLAT``).
  `GitHub <https://github.com/microsoft/TRELLIS>`__ |
  `TRELLIS-image-large <https://huggingface.co/microsoft/TRELLIS-image-large>`__

---------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   