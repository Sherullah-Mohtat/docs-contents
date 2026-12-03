==================
Tools & Runtimes
==================

Cloud notebooks, local inference engines, and agent clients for running and working with open-weight models.

Notebooks (Cloud)
-----------------

.. list-table::
   :header-rows: 1
   :widths: 24 76

   * - Tool
     - Description
   * - `Google Colab <google-colab.html>`__
     - Hosted Jupyter notebook environment in the browser with free and paid GPU/TPU runtimes for experimenting with models and code.
   * - `Kaggle <kaggle.html>`__
     - Data science platform offering cloud notebooks with GPU/TPU quotas, datasets, and competitions.

Local Inference Engines & Runtimes
----------------------------------

.. list-table::
   :header-rows: 1
   :widths: 24 76

   * - Tool
     - Description
   * - `Llama <llama.html>`__
     - Local model runner and integration surfaced in Hugging Face's local app menu.
   * - `llama.cpp <llama-cpp.html>`__
     - Lightweight C/C++ inference engine for running quantized (GGUF) models locally across CPUs and GPUs.
   * - `LM Studio <lm-studio.html>`__
     - Desktop application with a graphical interface for discovering, downloading, and running local LLMs, with a built-in local server.
   * - `Jan <jan.html>`__
     - Open-source, offline-first desktop AI assistant that runs local models and exposes a local API server.
   * - `vLLM <vllm.html>`__
     - High-throughput inference and serving engine (using PagedAttention), well suited to GPU servers and OpenAI-compatible endpoints.
   * - `Ollama <ollama.html>`__
     - Popular local model runner and CLI/daemon that simplifies pulling, managing, and serving open models locally.
   * - `Unsloth Desktop <unsloth-desktop.html>`__
     - Desktop tooling from the Unsloth ecosystem for working with fast, memory-efficient local models and fine-tuning workflows.
   * - `Docker Model Runner <docker-model-runner.html>`__
     - Docker's workflow for pulling and running AI models with standard container and CLI commands (``docker model run ...``).
   * - `Lemonade <lemonade.html>`__
     - Local model server and CLI (``lemonade pull`` / ``lemonade run``) for running models on your own machine.

Agents, Harnesses & Chat Clients
--------------------------------

.. list-table::
   :header-rows: 1
   :widths: 24 76

   * - Tool
     - Description
   * - **Pi**
     - Command-line coding and agent harness that can connect to local OpenAI-compatible model servers (such as ``llama.cpp``).
   * - `Hermes Agent <hermes-agent.html>`__
     - Open-source agent framework from `Nous Research <https://nousresearch.com/>`__, designed around iterative tool use, persistent memory, and skill creation, supporting both cloud APIs and local model endpoints.
   * - `Atomic Chat <atomic-chat.html>`__
     - Desktop AI chat app for running local GGUF models (and connecting cloud models), which can also expose a local OpenAI-compatible server for agents.
   * - `OpenClaw <openclaw.html>`__
     - Open-source personal assistant and agent framework that operates across messaging channels and tools, configurable with local or cloud models.

.. toctree::
   :hidden:
   :maxdepth: 1

   google-colab
   kaggle
   llama
   llama-cpp
   lm-studio
   jan
   vllm
   ollama
   unsloth-desktop
   docker-model-runner
   lemonade
   hermes-agent
   atomic-chat
   openclaw


