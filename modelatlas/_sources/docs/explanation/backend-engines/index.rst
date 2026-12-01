================
Backend Engines
================

A backend engine loads open-weight models and serves them to your applications, either through a built-in interface or an OpenAI-compatible API. Pick the one that matches your hardware and how you plan to use it.

Engines
-------

#. :doc:`Ollama <ollama>`: Simple CLI and local REST API for running models on a laptop, workstation, or small server.
#. :doc:`vLLM <vllm>`: High-throughput serving engine for GPU servers and multi-user production workloads.
#. :doc:`LM Studio <lm-studio>`: Desktop app with a built-in model browser and chat UI, plus a CLI and headless daemon.

Comparison
----------

.. list-table::
   :header-rows: 1
   :widths: 18 32 20 30

   * - Engine
     - Best for
     - Default API port
     - Platforms
   * - :doc:`Ollama <ollama>`
     - Quick local setup, single-user use, prototyping
     - ``11434``
     - macOS, Linux, Windows
   * - :doc:`vLLM <vllm>`
     - High-concurrency serving on GPU servers
     - ``8000``
     - Linux (WSL on Windows, vLLM-Metal on Apple Silicon)
   * - :doc:`LM Studio <lm-studio>`
     - Desktop users who want a GUI with local APIs
     - ``1234``
     - macOS, Windows, Linux

.. toctree::
   :hidden:
   :maxdepth: 1

   Ollama <ollama>
   vLLM <vllm>
   LM Studio <lm-studio>