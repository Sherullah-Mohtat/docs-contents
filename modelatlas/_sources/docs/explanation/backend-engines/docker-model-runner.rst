====================
Docker Model Runner
====================

`Docker Model Runner <https://docs.docker.com/ai/model-runner/>`_ is Docker's official tool for pulling, packaging, managing, and running AI models locally using familiar Docker workflows and OCI-compatible registries. Models can be pulled from Docker Hub (such as the ``ai/`` namespace), Hugging Face, or custom registries, packaged as OCI artifacts, and served over OpenAI- and Ollama-compatible endpoints.

Under the hood, Docker Model Runner uses ``llama.cpp`` by default across platforms for quantized GGUF models, and also supports ``vLLM`` and ``Diffusers`` backends (for example, on Linux with NVIDIA GPUs for Safetensors or image generation workflows). Models load into memory on demand when requested and unload when idle to manage system resources.

Resources
------------

- Documentation: https://docs.docker.com/ai/model-runner/
- CLI reference: https://docs.docker.com/reference/cli/docker/model/start-runner/
- Model runner source code: https://github.com/docker/model-runner
- Docker Hub AI namespace: https://hub.docker.com/u/ai

Setup & Installation
-----------------------

Docker Desktop (macOS, Windows, Linux)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Install and open `Docker Desktop <https://www.docker.com/products/docker-desktop/>`_, enable Docker Model Runner in Docker Desktop settings (and host-side TCP access if calling the API directly from the host), and manage models either via the Docker Desktop UI or the ``docker model`` CLI plugin.
- If ``docker model`` is not recognized in your terminal, verify the CLI plugin path or symlink ``docker-model`` into ``~/.docker/cli-plugins/``.

Docker Engine / CLI (Linux & Standalone)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Install `Docker Engine <https://docs.docker.com/engine/>`_ and the ``docker model`` CLI plugin, then initialize and start the runner (specifying ``--gpu`` or ``--backend`` if needed):

  .. code-block:: bash

     docker model install-runner --gpu auto
     docker model start-runner

Advantages & Disadvantages
----------------------------

Advantages
~~~~~~~~~~~~

- **Familiar OCI and Docker workflows:** Pull, tag, push, list, inspect, and prune models using ``docker model`` commands and standard container registries, and wire models into Docker Compose setups.
- **Multiple inference engines and API compatibility:** Uses ``llama.cpp`` by default while supporting ``vLLM`` and ``Diffusers`` where supported, exposing OpenAI- and Ollama-compatible APIs for apps and coding tools (such as Cline, Continue, Cursor, or Aider).
- **On-demand loading and isolation:** Models load when called and unload when idle, with container isolation on Linux and OS-level sandboxing on macOS and Windows.

Disadvantages
~~~~~~~~~~~~~~~

- **Extra Docker layer and overhead:** Requires Docker Desktop or Docker Engine/CLI setup rather than running a standalone minimal binary directly.
- **Backend and hardware constraints:** While ``llama.cpp`` works broadly, ``vLLM`` and ``Diffusers`` have stricter OS and GPU requirements (such as Linux with NVIDIA GPUs), and larger models still depend on available VRAM or system memory.
- **Unauthenticated local API:** The Model Runner API is not authenticated by default, so any client or container that can reach the endpoint can load models and send inference requests.

Quick Start Commands
----------------------

.. code-block:: bash

   # Pull a model from Docker Hub or Hugging Face
   docker model pull ai/qwen2.5-coder

   # Run a model interactively with a prompt
   docker model run ai/qwen2.5-coder "Why is the sky blue?"

   # List locally cached models and configure context size
   docker model list
   docker model configure --context-size 8192 ai/qwen2.5-coder
