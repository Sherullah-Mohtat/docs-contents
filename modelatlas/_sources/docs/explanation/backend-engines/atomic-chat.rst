===========
Atomic Chat
===========

`Atomic Chat <https://atomic.chat>`_ is an open-source local AI application and inference engine for running open-weight models locally and offline on your own hardware. It supports text, vision, image, video, and audio workflows across GGUF (and MLX on Apple Silicon) models, organizes work into Chats and Projects with persistent session memory, and exposes a local OpenAI-compatible API server (defaulting to ``127.0.0.1:1337`` with endpoints under ``/v1``).

Under the hood, Atomic Chat (which originated as a fork of Jan) lets you install and choose inference engines under **Settings > Providers**, including ``llama.cpp`` (upstream or an ``atomic-llama-cpp-turboquant`` fork with 3-bit/4-bit KV cache compression), ``GenieX`` (Qualcomm Snapdragon), ``FastFlowLM`` (AMD XDNA2), ``TensorRT-LLM``, and ``vLLM``. It also ships a standalone core CLI (``atomic-chat-core serve ...``) and one-click integration helpers for tools and agents such as Hermes, OpenClaw, and Cline.

Resources
---------

- Website and downloads: https://atomic.chat
- Self-hosted LLM setup guide: https://atomic.chat/blog/guides/self-hosted-llm
- Source code and releases: https://github.com/AtomicBot-ai/Atomic-Chat
- AtomicChat models on Hugging Face: https://huggingface.co/AtomicChat

Installation
------------

macOS
~~~~~

- Download the macOS installer from `Atomic Chat <https://atomic.chat>`_ (available for macOS 13.6+ on Intel and Apple Silicon) and install it like a standard Mac application.

Linux
~~~~~

- Download the Linux build (such as an AppImage) from `Atomic Chat <https://atomic.chat>`_ or `GitHub Releases <https://github.com/AtomicBot-ai/Atomic-Chat>`_.

Windows
~~~~~~~

- Download and run the Windows installer from `Atomic Chat <https://atomic.chat>`_ (covering Windows x64 / ARM64 builds, with WSL support also available for Linux-hosted tooling).
- After launching the app, open **Models** to browse and download GGUF models or import an existing local ``.gguf`` file under **Settings > Model Providers > llama.cpp**.

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **Local privacy and offline operation:** Prompts, files, and chats stay on your device with no account required for local inference and no per-message usage caps.
- **Multiple inference backends and speedups:** Supports ``llama.cpp`` (including TurboQuant KV cache compression), hardware-specific runtimes (such as GenieX and FastFlowLM), ``TensorRT-LLM``, and ``vLLM``, plus speculative/block-diffusion acceleration options on supported models.
- **Built-in OpenAI-compatible server and agent integrations:** Exposes ``http://localhost:1337/v1`` (bound to ``127.0.0.1`` by default) and includes an **Integrations** view to connect external agents, editors, or CLIs.

Disadvantages
~~~~~~~~~~~~~

- **Heavier than a minimal headless CLI:** Combines a desktop UI, model management, integrations, and multiple inference engines rather than running as a lightweight single-purpose binary.
- **Hardware and quantization trade-offs:** Model quality, context length, and supported modalities (such as vision projectors or GPU/NPU backends) depend on your available RAM/VRAM, quantization level, and platform support.
- **Loopback-only default and active development:** The local API binds to ``127.0.0.1`` by default (requiring explicit host/trusted-host configuration for LAN access), and features/UI workflows evolve rapidly across releases.

Quick Start Commands
--------------------

Once a model is loaded in Atomic Chat and the **Local API Server** is started (defaulting to ``http://localhost:1337/v1``), you can query it via the OpenAI-compatible HTTP endpoints or run the standalone core CLI:

.. code-block:: bash

   # List available models from the local OpenAI-compatible server
   curl http://localhost:1337/v1/models

   # Send a chat completion request
   curl http://localhost:1337/v1/chat/completions \
     -H "Content-Type: application/json" \
     -d '{
       "model": "your-loaded-model-id",
       "messages": [{"role": "user", "content": "Why is the sky blue?"}]
     }'

   # Or run the standalone core CLI directly
   atomic-chat-core serve --help
