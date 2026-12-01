======
Meta
======

Open-weight models and tooling from Meta, listed by model family.

- Hugging Face (Muse): https://huggingface.co/meta-models
- Hugging Face (Llama): https://huggingface.co/meta-llama
- Hugging Face (research models): https://huggingface.co/facebook
- GitHub (Llama and Purple Llama): https://github.com/meta-llama
- GitHub (research): https://github.com/facebookresearch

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
     - Muse
     - Aug - Oct 2026
     - Open-weight agentic and frontier models from Meta Superintelligence Labs
   * - 2
     - Llama 4
     - 2025
     - Natively multimodal MoE models
   * - 3
     - Llama 3.x & Llama 2
     - 2023 - 2024
     - Dense text, vision, and edge models
   * - 4
     - Code Llama
     - 2023
     - Code synthesis and infilling
   * - 5
     - Purple Llama
     - 2023 - 2025
     - Safety, guardrail, and security models
   * - 6
     - Vision & World Models
     - 2020 - 2026
     - SAM, DINO, V-JEPA
   * - 7
     - Speech, Audio & Translation
     - 2020 - 2024
     - Seamless, AudioCraft, MMS, NLLB


1. Muse Open-Weight Agentic & Frontier Models
---------------------------------------------

**Released:** August - October 2026

Next-generation multimodal and agentic foundation models from Meta Superintelligence Labs. Closed-only variants such as ``Muse Spark`` 1.0 to 1.3 and ``Muse Wonder`` are excluded.

- **Muse Spark Open** (October 2026): Open-weight Mixture-of-Experts (MoE) agentic reasoning model with ``~816B`` total / ``~42B`` active parameters (256 experts, 8 active per token). Shares its tokenizer and vocabulary with Muse Glimmer.
  `Blog <https://huggingface.co/blog/meta-muse-spark-open>`__ |
  `816B-A42B <https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B>`__ |
  `NVFP4 <https://huggingface.co/meta-models/Muse-Spark-Open-816B-A42B-NVFP4>`__
- **Muse Glimmer** (August 10, 2026): ``30B`` dense multimodal model built for local agentic use, with a perception encoder (``~2B``, ViT-style) and a ``~28B`` text decoder. ``128K`` context (extendable), Apache 2.0, and a 4-bit variant (~18 GB). Distilled from Muse.
  `Blog <https://huggingface.co/blog/muse-glimmer>`__ |
  `Muse-Glimmer-30B <https://huggingface.co/meta-models/Muse-Glimmer-30B>`__


2. Llama 4 Natively Multimodal MoE Family
-----------------------------------------

**Released:** April 2025 | **License:** Llama 4 Community License |
`GitHub <https://github.com/meta-llama/llama-models>`__

Natively multimodal (text, image, and video) Mixture-of-Experts models trained on over ``30T`` tokens across 200 languages. ``Llama 4 Behemoth`` (~2T teacher preview) has no public weights and is excluded.

- **Llama 4 Maverick** (``400B`` total / ``17B`` active; 128 routed experts + 1 shared): Multimodal MoE with a ``1M``-token context for general reasoning, coding, and visual understanding.
  `Hugging Face <https://huggingface.co/meta-llama/Llama-4-Maverick-17B-128E-Instruct>`__
- **Llama 4 Scout** (``109B`` total / ``17B`` active; 16 experts): Long-context multimodal MoE with a ``10M``-token input window and single-server deployment.
  `Hugging Face <https://huggingface.co/meta-llama/Llama-4-Scout-17B-16E-Instruct>`__


3. Llama 3.x & Llama 2 Text, Vision & Edge Families
---------------------------------------------------

**Released:** 2023 - 2024 | **License:** Llama Community Licenses

Open-weight dense language and multimodal models, from mobile and edge to frontier-scale checkpoints.

- **Llama 3.3** (``70B`` Instruct): Text-only model matching 405B-class performance on key benchmarks, with a ``128K`` context.
  `Hugging Face <https://huggingface.co/meta-llama/Llama-3.3-70B-Instruct>`__
- **Llama 3.2** (``1B``, ``3B`` text; ``11B``, ``90B`` Vision): Edge and mobile text models plus Meta's first open-weight vision-language models.
  `Hugging Face models <https://huggingface.co/models?search=meta-llama/Llama-3.2>`__
- **Llama 3.1** (``8B``, ``70B``, ``405B`` Base & Instruct): Dense generation expanding context to ``128K`` across 8 languages, including the ``405B`` frontier dense checkpoint.
  `Hugging Face models <https://huggingface.co/models?search=meta-llama/Llama-3.1>`__
- **Llama 3** (``8B``, ``70B`` Base & Instruct): Trained on ``15T`` tokens with an ``8K`` context.
  `Hugging Face models <https://huggingface.co/models?search=meta-llama/Meta-Llama-3->`__
- **Llama 2** (``7B``, ``13B``, ``70B`` Base & Chat): Trained on ``2T`` tokens with a ``4K`` context. The original ``LLaMA 1`` research weights (``7B``, ``13B``, ``33B``, ``65B``) were released earlier.
  `Hugging Face models <https://huggingface.co/models?search=meta-llama/Llama-2>`__


4. Code Llama Specialized Coding Models
---------------------------------------

**Released:** 2023 | `GitHub <https://github.com/meta-llama/codellama>`__

Code-specialized models built on Llama 2 for code synthesis, infilling, and long-context repository reasoning (``16K`` to ``100K`` context).

- **Code Llama Core, Python & Instruct** (``7B``, ``13B``, ``34B``, ``70B``): General ``Code Llama``, ``Code Llama - Python``, and ``Code Llama - Instruct`` across all four scales.
  `Hugging Face models <https://huggingface.co/models?search=meta-llama/CodeLlama>`__


5. Purple Llama Safety, Guardrail & Security Models
---------------------------------------------------

**Released:** 2023 - 2025 | `GitHub <https://github.com/meta-llama/PurpleLlama>`__

Open-weight trust, safety, prompt-injection defense, and cybersecurity evaluation tools designed to pair with self-hosted LLMs.

- **Llama Guard series** (``Llama Guard 4 12B``, ``Llama Guard 3 8B`` and ``1B``, ``Llama Guard 3 11B Vision``, ``Llama Guard 2 8B``, ``Llama Guard 7B``): Input/output safety classification for text and multimodal hazards.
  `Hugging Face models <https://huggingface.co/models?search=meta-llama/Llama-Guard>`__
- **Prompt Guard** (``Prompt Guard 2 86M`` and ``22M``, ``Prompt Guard 86M``): Lightweight classifiers for prompt injection and jailbreak attacks.
  `Hugging Face models <https://huggingface.co/models?search=meta-llama/Llama-Prompt-Guard>`__
- **CyberSecEval & Code Shield**: Open-source security benchmark suites and insecure-code filtering tools.
  `GitHub <https://github.com/meta-llama/PurpleLlama>`__


6. Computer Vision & World Models (SAM, DINO & V-JEPA)
------------------------------------------------------

Open-weight visual segmentation, self-supervised vision representation, 3D reconstruction, and predictive world models.

- **Segment Anything Model series** (``SAM 3``, ``SAM 3.1`` Object Multiplex, ``SAM 2`` / ``SAM 2.1``, ``SAM 1``, ``SAM 3D Objects``): Promptable concept segmentation (text, image exemplar, point, and box prompts) and real-time video tracking across ``Hiera`` and ``ViT`` backbones.
  `SAM 3 <https://github.com/facebookresearch/sam3>`__ |
  `SAM 2 <https://github.com/facebookresearch/sam2>`__ |
  `SAM 1 <https://github.com/facebookresearch/segment-anything>`__
- **DINO** (``DINOv3``, ``DINOv2``, ``DINO``): General-purpose self-supervised Vision Transformer backbones producing dense visual features without text supervision.
  `DINOv3 <https://github.com/facebookresearch/dinov3>`__ |
  `DINOv2 <https://github.com/facebookresearch/dinov2>`__ |
  `DINO <https://github.com/facebookresearch/dino>`__
- **V-JEPA & I-JEPA world models** (``V-JEPA 2``, ``V-JEPA 2.1``, ``V-JEPA``, ``I-JEPA``): Joint-Embedding Predictive Architecture models for physical reasoning, zero-shot planning, and visual representation learning.
  `V-JEPA 2 <https://github.com/facebookresearch/vjepa2>`__ |
  `I-JEPA <https://github.com/facebookresearch/ijepa>`__


7. Speech, Audio & Multilingual Translation Models
--------------------------------------------------

Open-weight speech-to-speech translation, generative audio and music, speech recognition, and massively multilingual NLP.

- **Seamless Communication series** (``SeamlessM4T v2`` Large/Medium, ``SeamlessM4T``, ``SeamlessExpressive``, ``SeamlessStreaming``): Unified speech-to-speech, speech-to-text, text-to-speech, and text-to-text translation across ~100 languages.
  `GitHub <https://github.com/facebookresearch/seamless_communication>`__ |
  `Hugging Face <https://huggingface.co/facebook/seamless-m4t-v2-large>`__
- **AudioCraft & music generation** (``MusicGen``, ``AudioGen``, ``EnCodec``, ``JASCO``, ``MAGNeT``): Text-to-music, text-to-sound-effects, and neural audio compression.
  `GitHub <https://github.com/facebookresearch/audiocraft>`__
- **MMS, Voicebox/Speech & NLLB** (``Massively Multilingual Speech``, ``wav2vec 2.0``, ``HuBERT``, ``NLLB-200``, ``M2M-100``): ASR and TTS covering 1,100+ languages, self-supervised speech encoders, and 200-language machine translation.
  `MMS <https://huggingface.co/facebook/mms-1b-all>`__ |
  `NLLB-200 <https://huggingface.co/models?search=facebook/nllb-200>`__

----------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   