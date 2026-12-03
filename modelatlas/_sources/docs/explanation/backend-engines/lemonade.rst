=========
Lemonade
=========

`Lemonade <https://lemonade-server.ai>`_ is an open-source (Apache-2.0) local AI server, CLI (``lemonade``), and desktop/web application for downloading, managing, and running local language, vision, speech, audio, and image generation models. It exposes a local HTTP server (defaulting to port ``13305``, with the web UI served at ``/app``) supporting OpenAI-, Anthropic-, and Ollama-compatible endpoints.

Rather than acting as a single monolithic runtime, Lemonade sits in front of multiple inference engines—using ``llama.cpp`` by default across GPUs and CPUs while also supporting NPU engines (such as Ryzen AI LLM and FastFlowLM on supported AMD Ryzen AI hardware) and backends like ``vLLM`` or ``Diffusers`` depending on the model and platform. Each model/engine runs as an isolated subprocess with multi-model LRU caching and model aliases.

Resources
----------

- Website and installers: https://lemonade-server.ai
- Documentation: https://lemonade-server.ai/docs/
- GitHub repository: https://github.com/lemonade-sdk/lemonade
- Container images: https://ghcr.io/lemonade-sdk/lemonade-server

Installation
-------------

macOS
~~~~~~

- Download and run the macOS ``.pkg`` installer from `Lemonade macOS Installation <https://lemonade-server.ai/docs/guide/install/macos/>`_ (Apple Silicon with Metal via ``llama.cpp``).

Linux
~~~~~~

- Install via the Ubuntu PPA, Snap, or distribution packages listed in `Lemonade Linux Installation <https://lemonade-server.ai/docs/guide/install/linux/>`_:

  .. code-block:: bash

     # Ubuntu PPA
     sudo add-apt-repository ppa:lemonade-team/stable
     sudo apt install lemonade-server

     # Or via Snap
     sudo snap install lemonade-server

- Alternatively, run the official Docker container image:

  .. code-block:: bash

     docker run -d \
       --name lemonade-server \
       -p 13305:13305 \
       -v lemonade-cache:/opt/lemonade/.cache/huggingface \
       -v lemonade-llama:/opt/lemonade/llama \
       -v lemonade-data:/opt/lemonade/.cache/lemonade \
       -v lemonade-config:/opt/lemonade/.config/lemonade \
       ghcr.io/lemonade-sdk/lemonade-server:latest

Windows
~~~~~~~~

- Download and run the ``.msi`` installer from `Lemonade Windows Installation <https://lemonade-server.ai/docs/guide/install/windows/>`_.
- After installation, ``lemonade`` is added to your ``PATH`` and the server runs in the background.

Advantages & Disadvantages
---------------------------

Advantages
~~~~~~~~~~~

- **Multi-backend and NPU/GPU support:** Automatically selects and installs appropriate inference engines for your hardware—including ``llama.cpp`` (Vulkan, ROCm, Metal, CUDA, CPU) and NPU acceleration (Ryzen AI LLM / FastFlowLM) where supported.
- **Broad API and agent compatibility:** Exposes OpenAI-, Anthropic-, and Ollama-compatible endpoints (and can bind to port ``11434`` for Ollama-compatible clients), plus helpers like ``lemonade launch claude`` to run coding agents against local models.
- **Multi-modal and multi-model management:** Supports LLMs, vision, speech-to-text, text-to-speech, and image generation alongside simultaneous multi-model loading, LRU memory management, and model aliases.

Disadvantages
~~~~~~~~~~~~~~

- **Hardware- and format-specific backend rules:** NPU acceleration requires supported hardware (such as AMD Ryzen AI 300-series+ with XDNA2), some backends are platform-specific or experimental, and model formats must match the target engine (such as GGUF for ``llama.cpp`` or ONNX/FLM formats for NPU engines).
- **Subprocess and memory overhead:** Running separate engine subprocesses and keeping multiple models loaded in memory increases RAM/VRAM usage compared to running a single minimal model at a time.
- **Security caveats on network exposure:** Like most local inference servers, binding to ``0.0.0.0`` or exposing the server over a network without proper authentication/TLS is risky on untrusted networks.

Quick Start Commands
---------------------

.. code-block:: bash

   # Pull a model from the registry or Hugging Face
   lemonade pull Gemma-4-E2B-it-GGUF

   # Load the model and open the chat UI (add --chat-cli for terminal chat)
   lemonade run Gemma-4-E2B-it-GGUF

   # List available models
   lemonade list
