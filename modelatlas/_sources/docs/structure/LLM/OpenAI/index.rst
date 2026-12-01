========
OpenAI
========

Open-weight models and tooling from OpenAI, listed by model family. Closed API and ChatGPT models such as ``GPT-4``, ``4o``, ``4.1``, ``4.5``, ``5``, ``o1``, ``o3``, ``o4-mini``, ``DALL-E 2`` / ``3``, ``Sora``, and ``GPT-3`` are excluded.

- Hugging Face organization: https://huggingface.co/openai
- GitHub organization: https://github.com/openai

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
     - gpt-oss
     - 2025
     - Open-weight MoE reasoning and safety models
   * - 2
     - Whisper
     - 2022 - 2024
     - Multilingual speech recognition and translation
   * - 3
     - CLIP & Consistency Models
     - 2021 - 2023
     - Vision-language encoders and fast diffusion
   * - 4
     - 3D, Audio & Image Research Models
     - 2019 - 2023
     - Point-E, Shap-E, Jukebox, GLIDE
   * - 5
     - GPT-2, GPT-1 & tiktoken
     - 2018 - 2025
     - Early language models and open tokenizers


1. gpt-oss Open-Weight Reasoning & Safety Models
------------------------------------------------

**Released:** 2025 | **License:** Apache 2.0 |
`Announcement <https://openai.com/index/introducing-gpt-oss/>`__

Open-weight Mixture-of-Experts (MoE) text reasoning and policy-customizable safety guardrail models, natively quantized in ``MXFP4``. OpenAI's first open-weight language models since GPT-2.

- **gpt-oss-120b** (August 5, 2025): ``117B`` total / ``5.1B`` active MoE (36 layers, 128 experts with 4 active, ``128K`` context) with low, medium, and high reasoning efforts, chain-of-thought tool use (browsing and Python), and single-80GB GPU deployment.
  `Hugging Face <https://huggingface.co/openai/gpt-oss-120b>`__
- **gpt-oss-20b** (August 5, 2025): ``21B`` total / ``3.6B`` active MoE (24 layers, 32 experts with 4 active) for local and edge deployment within ``16GB`` of memory.
  `Hugging Face <https://huggingface.co/openai/gpt-oss-20b>`__
- **gpt-oss-safeguard-120b & gpt-oss-safeguard-20b** (2025): Fine-tuned safety reasoning models built on ``gpt-oss`` that apply custom developer safety policies.
  `120b <https://huggingface.co/openai/gpt-oss-safeguard-120b>`__ |
  `20b <https://huggingface.co/openai/gpt-oss-safeguard-20b>`__


2. Whisper Automatic Speech Recognition & Translation Models
------------------------------------------------------------

**Released:** 2022 - 2024 | **License:** MIT | `GitHub <https://github.com/openai/whisper>`__

Multilingual speech recognition, language identification, and speech-to-English translation, trained on 680K to 5M hours of audio.

- **Whisper Large series** (``whisper-large-v3-turbo``, ``whisper-large-v3``, ``whisper-large-v2``, ``whisper-large``): ``1.55B`` flagship models (``809M`` for the pruned ``large-v3-turbo``) covering 99+ languages.
  `large-v3-turbo <https://huggingface.co/openai/whisper-large-v3-turbo>`__ |
  `large-v3 <https://huggingface.co/openai/whisper-large-v3>`__ |
  `large-v2 <https://huggingface.co/openai/whisper-large-v2>`__
- **Whisper compact & English-only checkpoints**: ``medium`` (``769M``), ``small`` (``244M``), ``base`` (``74M``), and ``tiny`` (``39M``), plus ``.en`` English-only variants.
  `Hugging Face models <https://huggingface.co/models?search=openai/whisper>`__


3. CLIP & Consistency Vision / Multimodal Models
------------------------------------------------

**Released:** 2021 - 2023 | **License:** MIT

Open-source vision-language representation and fast generative diffusion models.

- **CLIP vision-language encoders** (``clip-vit-large-patch14``, ``clip-vit-large-patch14-336``, ``clip-vit-base-patch16``, ``clip-vit-base-patch32``, ``RN50`` / ``RN101`` / ``RN50x4`` / ``RN50x16`` / ``RN50x64``): Contrastive zero-shot image-text encoders across Vision Transformer and ResNet backbones.
  `GitHub <https://github.com/openai/CLIP>`__ |
  `clip-vit-large-patch14 <https://huggingface.co/openai/clip-vit-large-patch14>`__
- **Consistency Models** (2023): Single-step and few-step generative diffusion checkpoints trained via consistency distillation and consistency training.
  `GitHub <https://github.com/openai/consistency_models>`__


4. 3D, Audio & Image Generative Research Models
-----------------------------------------------

**Released:** 2019 - 2023

Open-source generative models for 3D point clouds and meshes, raw music and singing synthesis, and text-to-image diffusion.

- **Point-E & Shap-E** (2022 - 2023): Text-to-3D and image-to-3D models producing RGB point clouds (``Point-E``) and implicit neural radiance fields and textured meshes (``Shap-E``).
  `Point-E <https://github.com/openai/point-e>`__ |
  `Shap-E <https://github.com/openai/shap-e>`__
- **Jukebox & MuseNet** (2019 - 2020): Hierarchical VQ-VAE music generation that synthesizes raw audio with singing across genres and artist styles.
  `Jukebox <https://github.com/openai/jukebox>`__
- **GLIDE, Guided Diffusion (ADM), Improved DDPM & DALL-E dVAE**: Text-to-image diffusion (``GLIDE`` filtered weights), class-conditional ImageNet diffusion models, and the original ``DALL-E`` discrete variational autoencoder.
  `GLIDE <https://github.com/openai/glide-text2im>`__ |
  `guided-diffusion <https://github.com/openai/guided-diffusion>`__ |
  `improved-diffusion <https://github.com/openai/improved-diffusion>`__ |
  `DALL-E <https://github.com/openai/DALL-E>`__


5. Foundational Language Models & Open-Source Tokenizers
--------------------------------------------------------

Early open-weight autoregressive language models and OpenAI's open-source BPE tokenization tools.

- **GPT-2 series** (2019): ``gpt2`` (``124M``), ``gpt2-medium`` (``355M``), ``gpt2-large`` (``774M``), and ``gpt2-xl`` (``1.5B``), released under the Modified MIT License.
  `GitHub <https://github.com/openai/gpt-2>`__ |
  `Hugging Face models <https://huggingface.co/models?search=openai-community/gpt2>`__
- **GPT-1 & Image GPT** (``openai-gpt``, ``117M``, 2018; ``iGPT``): The original Generative Pre-Trained Transformer and the unsupervised pixel-prediction Transformer.
  `openai-gpt <https://huggingface.co/openai-community/openai-gpt>`__ |
  `image-gpt <https://github.com/openai/image-gpt>`__
- **tiktoken & o200k_harmony**: Fast BPE tokenizers including ``o200k_harmony`` (released with gpt-oss), ``o200k_base``, ``cl100k_base``, ``p50k_base``, and ``r50k_base``.
  `GitHub <https://github.com/openai/tiktoken>`__
   
   