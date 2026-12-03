=========
llama.cpp
=========

`llama.cpp <https://github.com/ggml-org/llama.cpp>`_ is a lightweight, open-source C/C++ inference engine built on the ``ggml`` tensor library for running quantized (GGUF) language and multimodal models locally with minimal overhead. It provides a CLI runner (``llama cli`` / ``llama-cli``) and an OpenAI-compatible HTTP server (``llama serve`` / ``llama-server``, defaulting to ``127.0.0.1:8080``) with a built-in web UI (Llama Chat).

It serves as the foundational inference runtime behind many higher-level tools—including Ollama, LM Studio, and Jan—while exposing direct low-level control over GPU layer offloading, KV cache quantization, speculative decoding, and context handling across NVIDIA (CUDA), AMD (ROCm/Vulkan), Apple Silicon (Metal), and CPUs.

Resources
---------

- Website and guides: https://llama.app
- Source code and releases: https://github.com/ggml-org/llama.cpp
- Server documentation: https://github.com/ggml-org/llama.cpp/blob/master/tools/server/README.md
- Hugging Face GGUF models: https://huggingface.co/models?library=gguf
- Docker images: https://github.com/ggml-org/llama.cpp/pkgs/container/llama.cpp

Installation
------------

macOS
~~~~~

- Run the official one-line install script, download the Llama desktop app from `llama.app <https://llama.app>`_, or install via Homebrew:

  .. code-block:: bash

     brew install llama.cpp

  .. code-block:: bash

     curl -LsSf https://llama.app/install.sh | sh

Linux
~~~~~

- Run the official install script to fetch prebuilt binaries for your platform, or build from source with CMake:

  .. code-block:: bash

     curl -LsSf https://llama.app/install.sh | sh

- To compile from source (for example, with CUDA support):

  .. code-block:: bash

     git clone https://github.com/ggml-org/llama.cpp
     cd llama.cpp
     cmake -B build -DGGML_CUDA=ON   # Omit -DGGML_CUDA=ON for CPU-only
     cmake --build build --config Release -j

Windows
~~~~~~~

- Download the Llama app from `llama.app <https://llama.app>`_, or run the official install script in PowerShell:

  .. code-block:: powershell

     irm https://llama.app/install.ps1 | iex

- Verify the setup in a new terminal:

  .. code-block:: bash

     llama --version

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **Minimal overhead and maximum control:** Pure C/C++ runtime with no Python dependency, offering granular flags for GPU layer offloading (``-ngl``), KV cache quantization, batch sizes, and continuous batching.
- **Day-zero model and quantization support:** New model architectures and GGUF quantizations typically land in ``llama.cpp`` first before propagating to downstream wrappers.
- **Built-in OpenAI-compatible server and web UI:** ``llama serve`` (or ``llama-server``) exposes standard ``/v1/chat/completions`` endpoints along with the built-in Llama Chat browser interface out of the box.
- **Direct Hugging Face integration:** Can pull and run GGUF models directly from Hugging Face repositories using the ``-hf`` flag without manual file downloads.

Disadvantages
~~~~~~~~~~~~~

- **Steeper learning curve:** Exposes a large number of CLI flags and requires understanding GGUF quantization variants (``Q4_K_M``, ``Q8_0``, etc.) and memory trade-offs for optimal tuning.
- **No background model-management daemon by default:** Unlike Ollama, it does not maintain a persistent background registry unless run via the Llama menu-bar/tray app or paired with a model-swapping proxy such as ``llama-swap``.
- **Hardware-specific builds when compiling:** Custom builds on Linux and Windows require matching the appropriate CMake backend flags (CUDA, ROCm, or Vulkan) and GPU toolkits to your system.

Quick Start Commands
--------------------

.. code-block:: bash

   # Download and run an interactive CLI session directly from Hugging Face
   llama cli -hf ggml-org/gemma-3-4b-it-GGUF

   # Start the OpenAI-compatible HTTP server on port 8080
   llama serve -hf ggml-org/gemma-3-4b-it-GGUF --port 8080

   # Call the OpenAI-compatible chat completions endpoint
   curl http://localhost:8080/v1/chat/completions \
     -H "Content-Type: application/json" \
     -d '{
       "messages": [{"role": "user", "content": "Why is the sky blue?"}]
     }'
