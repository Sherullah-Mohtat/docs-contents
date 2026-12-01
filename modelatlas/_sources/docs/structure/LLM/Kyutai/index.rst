========
Kyutai
========

Open-weight speech and audio models from Kyutai, listed by model family.

- Hugging Face organization: https://huggingface.co/kyutai
- GitHub organization: https://github.com/kyutai-labs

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
     - Moshi & Mimi
     - September 2024
     - Full-duplex spoken dialogue and streaming audio codec
   * - 2
     - Hibiki & Hibiki-Zero
     - 2025 - 2026
     - Simultaneous speech translation
   * - 3
     - Streaming TTS & Helium
     - 2025
     - Streaming text-to-speech and the text backbone
   * - 4
     - Inference Infrastructure
     - Various
     - Open-source runtimes in PyTorch, Rust, and MLX


1. Moshi & Mimi Speech-Text Foundation Ecosystem
------------------------------------------------

**Released:** September 2024 | `GitHub <https://github.com/kyutai-labs/moshi>`__ |
`Moshi v0.1 collection <https://huggingface.co/collections/kyutai/moshi-v01-release>`__

Speech-text foundation model and full-duplex spoken dialogue framework with ultra-low latency (~``160 ms`` theoretical / ~``200 ms`` real-world on L4 GPUs), built on the Mimi neural audio codec. Model weights are CC-BY 4.0 and the code is MIT / Apache 2.0.

- **Moshi causal LM** (``moshiko`` and ``moshika``): ``7B``-parameter full-duplex speech-text model fine-tuned on synthetic male (Moshiko) and female (Moshika) voices, generating text and audio tokens simultaneously at ``12.5 Hz``.
  `moshiko (PyTorch bf16) <https://huggingface.co/kyutai/moshiko-pytorch-bf16>`__ |
  `moshika (PyTorch bf16) <https://huggingface.co/kyutai/moshika-pytorch-bf16>`__
- **Mimi neural audio codec** (``96M``): Streaming codec combining semantic and acoustic tokens at ``12.5 Hz`` with a ``1.1 kbps`` bitrate.
  `kyutai/mimi <https://huggingface.co/kyutai/mimi>`__
- **Runtime & quantized checkpoints**: Official inference weights for PyTorch, Rust (Candle), and Apple MLX, including bf16, q8, and q4 variants.
  `moshiko-mlx-q4 <https://huggingface.co/kyutai/moshiko-mlx-q4>`__ |
  `moshiko-mlx-q8 <https://huggingface.co/kyutai/moshiko-mlx-q8>`__ |
  `moshiko-pytorch-q8 <https://huggingface.co/kyutai/moshiko-pytorch-q8>`__ |
  `moshiko-candle-q8 <https://huggingface.co/kyutai/moshiko-candle-q8>`__


2. Hibiki & Hibiki-Zero Simultaneous Speech Translation Series
--------------------------------------------------------------

**Released:** 2025 - 2026 | **License:** CC-BY 4.0 / CC BY-NC-SA 4.0

Decoder-only hierarchical streaming speech-to-speech and speech-to-text translation models using Moshi's multi-stream architecture.

- **Hibiki-Zero 3B** (February 2026): ``3B`` hierarchical Transformer for simultaneous translation from French, Spanish, Portuguese, and German to English with voice transfer at ``12.5 Hz`` (audio at ``2.2 kbps``). It can be adapted to a new input language with under ``1000`` hours of speech data.
  `Collection <https://huggingface.co/collections/kyutai/hibiki-zero>`__ |
  `GitHub <https://github.com/kyutai-labs/hibiki-zero>`__ |
  `hibiki-zero-3b-pytorch-bf16 <https://huggingface.co/kyutai/hibiki-zero-3b-pytorch-bf16>`__
- **Hibiki 2B**: ``2.7B`` hierarchical Transformer for simultaneous French-to-English speech-to-speech translation, with classifier-free guidance for voice similarity.
  `pytorch-bf16 <https://huggingface.co/kyutai/hibiki-2b-pytorch-bf16>`__ |
  `mlx-bf16 <https://huggingface.co/kyutai/hibiki-2b-mlx-bf16>`__
- **Hibiki 1B / Hibiki-M**: ``1B`` compact model for real-time, on-device translation on smartphones and mobile hardware.
  `pytorch-bf16 <https://huggingface.co/kyutai/hibiki-1b-pytorch-bf16>`__ |
  `mlx-bf16 <https://huggingface.co/kyutai/hibiki-1b-mlx-bf16>`__


3. Kyutai Streaming Text-to-Speech & Speech-to-Text Models
----------------------------------------------------------

**License:** CC-BY 4.0

Open-weight streaming speech components built on delayed-streams modeling and the Mimi audio codec.

- **Kyutai TTS**: ``0.75B`` streaming text-to-speech model (``300M`` backbone + ``450M`` depth transformer) trained on public audio datasets, with a 16-step shift (``1.28 s`` delay).
  `Collection <https://huggingface.co/collections/kyutai/text-to-speech>`__ |
  `tts-0.75b-en-public <https://huggingface.co/kyutai/tts-0.75b-en-public>`__
- **Helium-1-2B base LLM**: Underlying ``2B`` text language model trained on Common Crawl, Wikipedia, Stack Exchange, and open research papers, used as the backbone for Kyutai's speech models.
  `Hugging Face organization <https://huggingface.co/kyutai>`__


4. Open-Source Inference Infrastructure & Tooling
-------------------------------------------------

Official open-source inference repositories and framework bindings on GitHub, under ``MIT`` (Python/WebUI) and ``Apache 2.0`` (Rust).

- **kyutai-labs/moshi**: Primary repository with PyTorch, Rust, and MLX implementations for Moshi and streaming speech tasks.
  `GitHub <https://github.com/kyutai-labs/moshi>`__
- **kyutai-labs/hibiki & hibiki-zero**: Codebases for running local and batched simultaneous speech translation.
  `hibiki <https://github.com/kyutai-labs/hibiki>`__ |
  `hibiki-zero <https://github.com/kyutai-labs/hibiki-zero>`__

--------------------------------------------------------------------------------------

.. toctree::
   :hidden:
   :maxdepth: 3
   
   
   