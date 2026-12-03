================
Unsloth Desktop
================

`Unsloth Desktop <https://unsloth.ai/docs/desktop>`_ is a free, open-source native desktop application (built with Tauri) for running, fine-tuning, and generating media with AI models locally on your own hardware. It supports language models, multimodal/vision models, audio/speech models, and diffusion image/video generation across GGUF, MLX, and safetensors formats.

In addition to local chat and no-code fine-tuning (such as LoRA, QLoRA, and full fine-tuning), Unsloth Desktop exposes a local API and CLI helpers (such as ``unsloth run`` and ``unsloth start``) so coding agents like Claude Code or Codex, external tools, and local network clients can connect to your models.

Resources
---------

- Website and downloads: https://unsloth.ai
- Unsloth Desktop documentation: https://unsloth.ai/docs/desktop
- Installation guide: https://unsloth.ai/docs/get-started/install
- Unsloth Studio documentation: https://unsloth.ai/docs/new/studio

Installation
------------

macOS
~~~~~

- Download the ``.dmg`` installer (supporting Apple Silicon and Intel) from `Unsloth <https://unsloth.ai>`_ or `Unsloth Installation <https://unsloth.ai/docs/get-started/install>`_, and drag the app into **Applications**.
- On macOS, both local inference (including GGUF and MLX) and training are supported within the Unsloth workflow.

Linux
~~~~~

- Download the ``.deb`` package (for Ubuntu and compatible distributions) or check all platform builds from `Unsloth <https://unsloth.ai>`_ / `Unsloth Installation <https://unsloth.ai/docs/get-started/install>`_ (WSL is also supported on Windows).

Windows
~~~~~~~

- Download and run the ``.exe`` installer for Windows 10 and later from `Unsloth <https://unsloth.ai>`_ or `Unsloth Installation <https://unsloth.ai/docs/get-started/install>`_, then launch the app and wait for initial setup to complete.

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **Combined inference, fine-tuning, and media generation:** Goes beyond basic chat by letting you fine-tune models (including from local files like PDF, CSV, or JSON), generate or transcribe audio, and generate images or video locally.
- **Agent and API integration:** Exposes an OpenAI-compatible API, supports local network (``-H 0.0.0.0``) or HTTPS tunneling access, and lets CLI agents like Claude Code or Codex connect to local models.
- **Built-in tooling and sandboxing:** Includes features such as browser automation, sandboxed code execution, and configurable file/internet access controls.
- **100% local and open-source:** Runs free and locally on your hardware without per-token inference fees.

Disadvantages
~~~~~~~~~~~~~

- **Broader scope than a minimal engine:** Packaging chat, media workflows, browser/tool features, and fine-tuning into a desktop app makes it heavier than a single-purpose headless runtime.
- **Hardware and VRAM requirements for training:** While quantized models can run on modest memory setups, fine-tuning larger models or generating video/diffusion media still demands substantial GPU VRAM or unified memory.
- **Evolving beta feature set:** Unsloth Desktop is in active development/beta with rapidly expanding features across desktop, Studio, and CLI workflows, so exact flags and UI options can shift between releases.

Quick Start Commands
--------------------

Once a model is downloaded in Unsloth Desktop, you can also serve models or attach coding agents from a terminal:

.. code-block:: bash

   # Serve a model from the CLI with custom options
   unsloth run <model-name>

   # Connect a coding agent (such as Claude Code) in the current project directory
   unsloth start claude .
