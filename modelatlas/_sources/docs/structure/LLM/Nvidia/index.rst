========
NVIDIA
========

Open-weight models, datasets, and tooling from NVIDIA, listed by model family. Proprietary API-only NIM and cloud services without public weights are excluded.

- Hugging Face organization: https://huggingface.co/nvidia
- Nemotron 3 collection: https://huggingface.co/collections/nvidia/nvidia-nemotron-v3
- Cosmos 3 collection: https://huggingface.co/collections/nvidia/cosmos3
- GitHub (Nemotron): https://github.com/NVIDIA-NeMo/Nemotron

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
     - Nemotron 3 & 3.5
     - Dec 2025 - Oct 2026
     - Open hybrid Mamba-Transformer MoE agentic models
   * - 2
     - Llama-Nemotron, Nemotron-4 & Minitron
     - 2024 - 2025
     - Reasoning, reward, and pruned foundation models
   * - 3
     - Multimodal, Parsing, Retrieval & Safety
     - 2024 - 2026
     - Vision-language, document parsing, embeddings, guardrails
   * - 4
     - Cosmos Physical AI
     - 2025 - 2026
     - World foundation models for robotics and driving
   * - 5
     - Speech & Audio
     - 2024 - 2026
     - ASR, translation, TTS, conversational voice
   * - 6
     - Science, Genomics & Healthcare
     - Various
     - BioNeMo, Clara, Earth-2


1. Nemotron 3 & Nemotron 3.5 Agentic Foundation & Reasoning Series
-------------------------------------------------------------------

**Released:** December 2025 - October 2026 |
`GitHub <https://github.com/NVIDIA-NeMo/Nemotron>`__ |
`Collection <https://huggingface.co/collections/nvidia/nvidia-nemotron-v3>`__

Open-weight hybrid Mamba-Transformer MoE models with open training data and recipes for multi-agent workflows, configurable reasoning, coding, and up to ``1M``-token context windows. Ultra and all Nemotron 3.5 models use OpenMDW-1.1. Nano and Super (Nemotron 3) use the NVIDIA Nemotron Open Model License.

- **Nemotron 3 Ultra** (June 2026): ``550B`` total / ``55B`` active hybrid LatentMoE with MTP layers. Frontier model for long-running agents and complex reasoning. Pretrained natively in NVFP4.
  `Hugging Face collection <https://huggingface.co/collections/nvidia/nvidia-nemotron-v3>`__
- **Nemotron 3.5 Super VL & Nemotron 3 Super** (October 2026; March 2026): ``120B`` total / ``12B`` active hybrid MoE models. ``3.5 Super VL`` is multimodal and distilled from Nemotron 3 Ultra.
  `Technical report <https://research.nvidia.com/labs/nemotron/Nemotron-3.5-Super-and-Lightning/>`__
- **Nemotron 3.5 Bolt** (October 2026): ``74B-A9B`` multimodal MoE, with a 2-bit quantized ``24GB`` build for GeForce RTX-class GPUs and a ``256K`` context. A ``Bolt E4B`` (4GB) edge variant is also planned.
  `Hugging Face organization <https://huggingface.co/nvidia>`__
- **Nemotron 3.5 Lightning** (August 11, 2026): ``30B`` total / ``3B`` active text-only hybrid MoE distilled from Nemotron 3 Super Base, with Multi-Token Prediction (``MTP``) speculative decoding and ``1M`` context. Base, BF16, NVFP4, and drafter checkpoints.
  `BF16 <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-BF16>`__ |
  `NVFP4 <https://huggingface.co/nvidia/NVIDIA-Nemotron-3.5-Lightning-30B-A3B-NVFP4>`__
- **Nemotron 3 Nano & Nano Omni** (``30B-A3B``; December 15, 2025 and April 2026): Compact agentic model and multimodal omni model (``256K`` context on Nano Omni).
  `Hugging Face models <https://huggingface.co/models?search=nvidia/NVIDIA-Nemotron-3-Nano>`__
- **Nemotron-Labs experimental & diffusion checkpoints** (2026): ``Nemotron-Labs-Sigma-8B-instruct`` and ``Nemotron-Labs-Sigma-distill-8B-nfe16`` (few-step diffusion language models), ``Nemotron-Labs-Dory1.0-4B`` (``BF16`` and ``MXFP8``), and ``Nemotron-Labs-Image-30B-A3B``.
  `Hugging Face organization <https://huggingface.co/nvidia>`__


2. Llama-Nemotron, Nemotron-4 & Mistral-NeMo-Minitron Foundation Families
-------------------------------------------------------------------------

**Released:** 2024 - 2025

Open-weight reasoning, post-trained, and neural-architecture-search pruned models across Llama, Nemotron, and Mistral backbones.

- **Llama-Nemotron reasoning series** (2025): ``Llama-3_1-Nemotron-Ultra-253B-v1``, ``Llama-3_3-Nemotron-Super-49B-v1`` / ``v1.5``, and ``Llama-3_1-Nemotron-Nano-8B-v1`` / ``Nano-4B-v1.1``. Distilled and RL-aligned reasoning models with toggleable thinking.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/Llama-3_1-Nemotron>`__
- **Llama-3.1-Nemotron-70B-Instruct & reward models**: RLHF-aligned ``70B`` instruction model with ``Llama-3.1-Nemotron-70B-Reward``.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/Llama-3.1-Nemotron-70B>`__
- **Nemotron-4** (``340B`` Base, Instruct, Reward; ``Nemotron-4-15B``): ``340B`` dense foundation, instruct, and reward pipeline for synthetic data generation.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/Nemotron-4>`__
- **Minitron & Nemotron-H** (``Mistral-NeMo-Minitron-8B``, ``Nemotron-H-8B`` / ``47B`` / ``56B``, ``Hymba-1.5B``): Pruned and distilled dense models and hybrid Mamba-Attention architectures.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/Nemotron-H>`__


3. Nemotron Multimodal, Document Parsing, Retrieval & Safety Models
-------------------------------------------------------------------

Open-weight models for vision-language understanding, document OCR and parsing, semantic embeddings, reranking, and content guardrails.

- **Vision-language & document intelligence**: ``Nemotron-3.5-Parse`` (October 2026 document/PDF/table parser), ``Llama-3.1-Nemotron-Nano-VL-8B-V1``, ``NVLM-D-72B``, ``Nemotron-Parse``, ``Eagle-2.5`` VLMs, and ``Radio`` / ``C-RADIO`` vision foundation encoders.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/Nemotron-Parse>`__
- **Retrieval (embeddings & rerankers)**: ``Nemotron-3-Embed-8B-BF16`` and ``1B-BF16`` (July 2026), ``Llama-NV-Embed-Reasoning-3B`` (March 2026), ``llama-embed-nemotron-8b``, ``NV-Embed-v1`` / ``v2``, ``nv-embedqa-e5-v5``, and ``llama-3.2-nv-rerankqa-1b-v2``.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/NV-Embed>`__
- **Content safety & guardrails**: ``Nemotron-3.5-Content-Safety`` (``4B`` multimodal, multilingual moderator, June 2026), ``Nemotron Content Safety Reasoning 4B``, and ``Llama-3.1-Nemotron-Safety-Guard-8B-v3``.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/Nemotron-Content-Safety>`__


4. Cosmos Physical AI & World Foundation Models
-----------------------------------------------

**Released:** 2025 - 2026 | **License:** NVIDIA Open Model License |
`Cosmos 3 collection <https://huggingface.co/collections/nvidia/cosmos3>`__

Open-weight world foundation models (WFMs) and video tokenizers trained on millions of hours of robotics, driving, and industrial video for physics-aware simulation and synthetic data generation.

- **Cosmos 3 omni-models** (May 31, 2026): Mixture-of-Transformers with a reasoner and a generator, covering reasoning, world generation, and action generation. ``Cosmos 3 Super`` (``64B``: ``32B`` reasoner + ``32B`` generator), ``Cosmos 3 Nano`` (``16B``: ``8B`` + ``8B``), and ``Cosmos 3 Edge`` (``4B``: ``2B`` + ``2B``, added after launch).
  `Hugging Face collection <https://huggingface.co/collections/nvidia/cosmos3>`__
- **Cosmos-Predict1 & Cosmos-Predict2** (``7B`` and ``14B`` Diffusion; ``4B`` and ``12B`` Autoregressive): World prediction models generating physics-consistent video from text, image, or video prompts.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/Cosmos-Predict>`__
- **Cosmos-Transfer1** (``7B``): Controllable world-to-world transfer conditioned on depth, segmentation, edge, LiDAR, and HDMap inputs.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/Cosmos-Transfer>`__
- **Cosmos-Reason1** (``7B``): Physical common-sense and embodied spatiotemporal reasoning VLM.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/Cosmos-Reason>`__
- **Cosmos Tokenizers** (``CV4x8x8``, ``CV8x8x8``, ``DV4x8x8``, ``DV8x16x16``, ``CI``, ``DI``): Continuous and discrete causal image and video tokenizers.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/Cosmos-Tokenizer>`__


5. Speech, Audio & Conversational Voice Models
----------------------------------------------

Open-weight ASR, multilingual speech translation, text-to-speech, and full-duplex voice models (primarily ``CC-BY 4.0``).

- **Nemotron Speech & PersonaPlex** (2026): ``Nemotron 3.5 Transcribe`` (``34B`` ASR, October 2026) and ``PersonaPlex 7B`` (full-duplex conversational voice, January 2026).
  `Hugging Face models <https://huggingface.co/models?search=nvidia/personaplex>`__
- **Parakeet ASR series**: ``Parakeet TDT 0.6B v3`` and ``v2``, ``TDT 1.1B``, ``CTC 1.1B`` and ``0.6B``, ``RNNT 1.1B`` and ``0.6B``, and ``TDT-CTC 110M``.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/parakeet>`__
- **Canary multilingual ASR & translation**: ``Canary-Qwen 2.5B``, ``Canary 1B v2``, ``Canary 1B Flash``, ``Canary 180M Flash``, and ``Canary 1B``.
  `Hugging Face models <https://huggingface.co/models?search=nvidia/canary>`__
- **FastConformer, QuartzNet, Citrinet, SpeakerNet & TitaNet**: NeMo acoustic, speaker verification, diarization, and TTS (``FastPitch``, ``HiFi-GAN``, ``Magpie-TTS``) checkpoints.
  `NeMo GitHub <https://github.com/NVIDIA/NeMo>`__


6. Domain-Specific Scientific, Genomics & Healthcare Models
-----------------------------------------------------------

Open-weight foundation models for drug discovery, genomics, medical imaging, and climate simulation.

- **BioNeMo & genomics**: ``Evo 2`` (``7B`` and ``40B``), ``ESM2``, ``Geneformer``, ``GenSLM``, ``DiffDock``, ``MolMIM``, ``ProteinMPNN``, and ``EquiDock``.
  `BioNeMo GitHub <https://github.com/NVIDIA/bionemo-framework>`__
- **Clara medical imaging & healthcare**: ``VISTA-3D``, ``MAISI``, and the ``MONAI`` Model Zoo for 3D segmentation and synthetic CT generation.
  `MONAI <https://github.com/Project-MONAI>`__
- **Earth-2 weather & climate**: ``FourCastNet``, ``CorrDiff``, and ``StormCast`` for kilometer-scale atmospheric forecasting and generative downscaling.
  `Earth2Studio <https://github.com/NVIDIA/earth2studio>`__
   