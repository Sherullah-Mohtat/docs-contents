========
OpenClaw
========

`OpenClaw <https://openclaw.ai>`_ is an open-source (MIT-licensed) personal AI assistant and agent runtime that runs on your own hardware and connects AI models to your shell, files, browser, scheduled jobs, and messaging apps (such as WhatsApp, Telegram, Discord, Slack, and Signal). Rather than serving model weights itself, it acts as an orchestration layer backed by a background Node.js **Gateway** (with a web Control UI defaulting to port ``18789``).

OpenClaw supports Bring Your Own Model (BYOM)—routing reasoning to cloud providers or local OpenAI-compatible servers (such as Ollama or LM Studio)—while storing workspace memory and skills in plain Markdown files (such as ``MEMORY.md``, ``SOUL.md``, and ``SKILL.md``) under ``~/.openclaw/workspace`` and configuration in ``~/.openclaw/openclaw.json``.

Resources
---------

- Website and downloads: https://openclaw.ai
- Source code and documentation: https://github.com/openclaw/openclaw
- Docs repository: https://github.com/openclaw/docs
- Community forum: https://community.openclaw.ai

Installation
------------

macOS & Linux
~~~~~~~~~~~~~

- Install via the desktop app from `OpenClaw <https://openclaw.ai>`_, run the CLI/installer, or build from source (Node 26 is recommended; Node 24.22.1+ or 26.12.1+ is supported):

  .. code-block:: bash

     git clone https://github.com/openclaw/openclaw.git
     cd openclaw && corepack enable && pnpm install
     pnpm openclaw onboard

Windows
~~~~~~~

- Download the desktop app or run the setup flow from `OpenClaw <https://openclaw.ai>`_ (supporting native Windows execution/sandboxing as well as Node-based CLI setups).
- Install and start the Gateway service if not already enabled during onboarding:

  .. code-block:: bash

     openclaw gateway install
     openclaw gateway start

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **Action-oriented, multi-channel assistant:** Goes beyond chat to run shell commands, read/write files, automate browsers, schedule cron jobs/webhooks, and interact across chat apps and paired mobile nodes from one Gateway.
- **Model-agnostic and self-hosted:** Works with cloud APIs or local servers like Ollama and LM Studio, with no hosted middleman or subscription required and configuration/memory stored locally.
- **Extensible skills and plugins:** Supports Markdown skills, community skills/plugins, and custom extensions for channels, providers, and tools.

Disadvantages
~~~~~~~~~~~~~

- **Requires an external model backend:** Does not run model weights on its own; you must configure a cloud provider or local inference engine (and local models generally need a large context window—such as 64k+ tokens—to handle injected workspace context).
- **High security and blast-radius responsibility:** Because skills, shell commands, and browser automation can touch local files, credentials, and external data, prompt injection, misconfigured permissions, or unsafe network exposure carry real operational risk.
- **Setup and maintenance complexity:** Configuring messaging channels, access allowlists, sandboxing, and multi-agent rules takes more effort than running a standalone chat UI.

Quick Start Commands
--------------------

.. code-block:: bash

   # Run guided setup and start the Gateway service
   openclaw onboard
   openclaw gateway install
   openclaw gateway start

   # Open the browser Control UI dashboard
   openclaw dashboard
