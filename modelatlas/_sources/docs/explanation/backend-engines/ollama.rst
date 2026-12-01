========
Ollama
========

`Ollama <https://ollama.com>`_ is an open-source runtime and CLI tool for downloading, managing, and running open-weight language, multimodal, and audio models locally on your own machine, or connecting to cloud models when needed. It exposes a local REST API (``127.0.0.1:11434``).

Under the hood it wraps ``llama.cpp``-style inference and handles hardware acceleration automatically across NVIDIA GPUs (CUDA), AMD GPUs (ROCm/Vulkan), Apple Silicon (Metal), and CPUs.

Resources
---------

- Website and downloads: https://ollama.com/download
- Documentation: https://docs.ollama.com
- Model library: https://ollama.com/library
- Source code: https://github.com/ollama/ollama
- Docker image: https://hub.docker.com/r/ollama/ollama

Installation
------------

macOS
~~~~~

- Download the desktop app from `Ollama Download <https://ollama.com/download>`_ and drag it into **Applications**, or install the CLI with Homebrew:

  .. code-block:: bash

     brew install ollama

- Alternatively, run the official install script in Terminal:

  .. code-block:: bash

     curl -fsSL https://ollama.com/install.sh | sh

Linux
~~~~~

- Run the official install script, or deploy the official ``ollama/ollama`` Docker image for servers:

  .. code-block:: bash

     curl -fsSL https://ollama.com/install.sh | sh

- Start the service if needed:

  .. code-block:: bash

     ollama serve

Windows
~~~~~~~

- Download and run the ``.exe`` installer from `Ollama Download <https://ollama.com/download>`_, or run this in PowerShell:

  .. code-block:: powershell

     irm https://ollama.com/install.ps1 | iex

- Verify the setup in a new terminal, then pull and run a model:

  .. code-block:: bash

     ollama --version
     ollama run llama3.1

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **Privacy and offline execution:** Prompts and outputs stay on your hardware once a model is downloaded, with no per-token API fees for local inference.
- **Simple CLI and API compatibility:** Pulling, running, and customizing models with a ``Modelfile`` takes a few commands, and the local server offers OpenAI-style REST compatibility for apps, coding agents, and frameworks.
- **Broad hardware and quantization support:** Works across Apple Silicon unified memory, NVIDIA and AMD GPUs, and CPUs, with quantized checkpoints (``Q4``, ``Q8``, and so on) matched to memory limits.
- **Optional cloud models:** Cloud models run on Ollama's servers with no download, and use a ``:cloud`` suffix in the CLI (for example ``gemma4:cloud``).

Disadvantages
~~~~~~~~~~~~~

- **Hardware and memory limits:** Model size and effective context length depend on your available VRAM or unified/system RAM, and CPU-only or RAM-spilled runs are slower.
- **Not built for high-concurrency production or fine-tuning:** It targets local, single-user workflows and prototyping rather than heavy multi-user serving, batching, or fine-tuning.
- **CLI-centric and unauthenticated local port:** The core experience is command-line driven (a full chat UI needs a separate frontend such as Open WebUI). The default local API on port ``11434`` has no authentication, so keep it bound to loopback unless you protect it.

Quick Start Commands
--------------------

.. code-block:: bash

   # Download the model
   ollama pull gemma4:e2b

   # Run it interactively
   ollama run gemma4:e2b

   # Or call the local REST API
   curl http://localhost:11434/api/generate -d '{
     "model": "gemma4:e2b",
     "prompt": "Why is the sky blue?"
   }'