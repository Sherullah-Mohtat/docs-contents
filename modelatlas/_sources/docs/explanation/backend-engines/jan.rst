===
Jan
===

`Jan <https://www.jan.ai>`_ is an open-source (Apache 2.0), offline-first desktop AI application that lets you download, manage, and chat with open-weight models locally on your computer, or connect to remote cloud providers when needed. In addition to its graphical chat interface, Jan includes a built-in OpenAI-compatible local API server (defaulting to ``127.0.0.1:1337``).

Under the hood, Jan integrates ``llama.cpp`` directly for local GGUF inference across Apple Silicon (Metal), NVIDIA GPUs (CUDA), AMD GPUs (ROCm/Vulkan), and CPUs. It also supports custom Assistants, Projects, Model Context Protocol (MCP) connectors, and connecting to external local backends such as Ollama or LM Studio.

Resources
---------

- Website and downloads: https://www.jan.ai/download
- Documentation: https://docs.jan.ai
- Source code and releases: https://github.com/janhq/jan

Installation
------------

macOS
~~~~~

- Download the ``.dmg`` installer from `Jan Download <https://www.jan.ai/download>`_ (supports both Apple Silicon and Intel Macs) and drag **Jan** into **Applications**.

Linux
~~~~~

- Download the ``.deb``, ``.AppImage``, or Flatpak package from `Jan Download <https://www.jan.ai/download>`_ or `GitHub Releases <https://github.com/janhq/jan/releases>`_:

  .. code-block:: bash

     # Example for Debian/Ubuntu .deb package
     sudo dpkg -i jan-linux-amd64-*.deb

Windows
~~~~~~~

- Download and run the ``.exe`` installer from `Jan Download <https://www.jan.ai/download>`_ (or install from the Microsoft Store).
- On first launch, Jan automatically sets up a default foundation model or lets you browse hardware-matched GGUF models in the built-in **Hub**.

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **All-in-one desktop GUI and local API server:** Combines a polished ChatGPT-style interface (with Projects, custom Assistants, and MCP tool integrations) with a one-click OpenAI-compatible local server on port ``1337``.
- **100% open-source and offline by default:** Licensed under Apache 2.0 with no account requirement; local conversations, files, and model weights stay on your device unless you explicitly add cloud API keys.
- **Built-in Hugging Face Hub with hardware guidance:** Lets you search and download GGUF models directly inside the app while indicating whether a model fits your system's RAM/VRAM.
- **Hybrid local and cloud routing:** Allows switching between local GGUF models, external local servers (like Ollama or LM Studio), and cloud providers (OpenAI, Anthropic, Google, Groq) in the same workspace.

Disadvantages
~~~~~~~~~~~~~

- **Heavier footprint than headless CLI engines:** As a full desktop application, it uses more background memory and disk space than running ``llama.cpp`` or ``ollama serve`` headless.
- **Not designed for multi-user server deployments:** Built as a single-user desktop workstation rather than a high-concurrency production inference server.
- **GUI-first workflow:** Although it provides an API server and an optional separate CLI agent (``Jan CLI``), model discovery and configuration are primarily driven through the desktop UI rather than terminal commands.

Quick Start Commands
--------------------

Once Jan is running and you have enabled the **Local API Server** in the app (defaulting to ``http://localhost:1337``), you can call it from any OpenAI-compatible client or ``curl``:

.. code-block:: bash

   # List available local models loaded in Jan
   curl http://localhost:1337/v1/models

   # Send a chat completion request to Jan's local API server
   curl http://localhost:1337/v1/chat/completions \
     -H "Content-Type: application/json" \
     -d '{
       "model": "your-downloaded-model-id",
       "messages": [{"role": "user", "content": "Why is the sky blue?"}]
     }'
