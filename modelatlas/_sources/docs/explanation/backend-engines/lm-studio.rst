===========
LM Studio
===========

`LM Studio <https://lmstudio.ai>`_ is a desktop application, CLI (``lms``), and headless daemon (``llmster``) from Element Labs, Inc. for discovering, downloading, running, and serving open-weight language and multimodal models locally. It can also route workloads across devices through **LM Link**, or use optional hosted models.

It runs ``llama.cpp`` (``GGUF``) on macOS, Windows, and Linux and supports Apple's ``MLX`` on Apple Silicon. It exposes local OpenAI-compatible, Anthropic-compatible, and native REST endpoints (default port ``1234``) and works as an MCP client.

Resources
---------

- Website: https://lmstudio.ai
- Developer docs: https://lmstudio.ai/docs/developer
- Headless deployment (``llmster``): https://lmstudio.ai/docs/developer/core/headless
- TypeScript SDK (``lmstudio-js``): https://github.com/lmstudio-ai/lmstudio-js
- Python SDK (``lmstudio-python``): https://github.com/lmstudio-ai/lmstudio-python
- Docs source: https://github.com/lmstudio-ai/docs
- Bug tracker: https://github.com/lmstudio-ai/lmstudio-bug-tracker

Installation
------------

macOS
~~~~~

- Download the installer from `lmstudio.ai <https://lmstudio.ai>`_ and drag LM Studio into **Applications**, or run the install script:

  .. code-block:: bash

     curl -fsSL https://lmstudio.ai/install.sh | bash

- Launch the app at least once so ``lms`` is initialized, then run ``lms --help`` in Terminal.

Windows
~~~~~~~

- Download and run the ``.exe`` installer from `lmstudio.ai <https://lmstudio.ai>`_, or run this in PowerShell:

  .. code-block:: powershell

     irm https://lmstudio.ai/install.ps1 | iex

- Open the app once, then verify with ``lms --help`` in a terminal.

Linux
~~~~~

- Download the AppImage or ``.deb`` package from `lmstudio.ai <https://lmstudio.ai>`_, make the AppImage executable (``chmod +x``) if needed, and launch it. Or run the install script:

  .. code-block:: bash

     curl -fsSL https://lmstudio.ai/install.sh | bash

- For headless servers or CI pipelines without a GUI, use the ``llmster`` daemon and the ``lms`` CLI:

  .. code-block:: bash

     lms daemon up
     lms server start --port 1234

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **GUI, CLI, and headless flexibility:** Combines a visual model browser (Hugging Face), chat interface, document chat, MCP support, and Developer Mode tuning with the ``lms`` CLI and the ``llmster`` headless daemon.
- **GGUF and MLX support with local APIs:** Runs ``GGUF`` models across platforms and ``MLX`` on Apple Silicon, with OpenAI-compatible, Anthropic-compatible, and REST endpoints on port ``1234``.
- **Free for personal and work use:** The core app is free for both personal and organizational use, with optional paid tiers only for hosted cloud models in Bionic.

Disadvantages
~~~~~~~~~~~~~

- **Closed-source software:** The application itself is proprietary, even though it runs open-weight models.
- **Hardware and storage demands:** Capable local models need adequate RAM or VRAM (often ``16GB+`` of RAM for smooth use) and substantial disk space for multi-gigabyte weights, plus a learning curve for GPU offload, quantization, and context windows.
- **Server defaults and cloud considerations:** Server authentication is off by default, so binding beyond ``localhost`` or exposing the server to untrusted clients needs care. Optional hosted and web-search features send traffic externally (to US-hosted infrastructure, per LM Studio's policy).

Quick Start Commands
--------------------

.. code-block:: bash

   # Download a model
   lms get qwen2.5-7b-instruct

   # Load it into memory
   lms load qwen2.5-7b-instruct

   # Start the local server
   lms server start --port 1234

Once the server is running, you can call the OpenAI-compatible endpoints at ``http://localhost:1234/v1``.