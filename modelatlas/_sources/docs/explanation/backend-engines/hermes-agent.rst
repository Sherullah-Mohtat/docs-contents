============
Hermes Agent
============

`Hermes Agent <https://hermes-agent.nousresearch.com>`_ is an open-source autonomous AI agent harness built by Nous Research (`NousResearch/hermes-agent <https://github.com/nousresearch/hermes-agent>`_). Rather than serving raw model weights itself, it orchestrates models across providers (including local OpenAI-compatible endpoints, Nous Portal, OpenRouter, OpenAI, and Anthropic) with 60+ built-in tools, Model Context Protocol (MCP) support, subagent delegation, scheduled cron jobs, and a messaging gateway spanning platforms like Telegram, Discord, Slack, and WhatsApp.

Its defining workflow is a closed learning loop with persistent memory (SQLite with FTS5 search, user modeling, and ``agentskills.io``-compatible Markdown skills that the agent can create and refine over time). It can run locally on your machine, as a desktop app, on a VPS, or with terminal execution across local, Docker, SSH, or cloud sandbox backends.

Resources
---------

- Website and downloads: https://hermes-agent.nousresearch.com
- Official documentation: https://hermes-agent.nousresearch.com/docs/
- Source code and releases: https://github.com/nousresearch/hermes-agent

Installation
------------

macOS & Linux
~~~~~~~~~~~~~

- Download the desktop installer from `Hermes Agent <https://hermes-agent.nousresearch.com>`_ (macOS DMG for Apple Silicon or Linux AppImage), or install via the official shell script:

  .. code-block:: bash

     curl -fsSL https://raw.githubusercontent.com/NousResearch/hermes-agent/main/scripts/install.sh | bash

Windows
~~~~~~~

- Install via the desktop app or run the official PowerShell installer in a terminal:

  .. code-block:: powershell

     irm https://hermes-agent.nousresearch.com/install.ps1 | iex

- Verify your environment and configuration after setup:

  .. code-block:: bash

     hermes doctor

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **Self-improving skills and persistent memory:** Automatically drafts and updates reusable ``agentskills.io``-compatible Markdown skills and indexes session history in SQLite/FTS5 so context persists across sessions and messaging channels.
- **Multi-channel reach and automation:** Supports CLI, desktop, cron automations, subagents, and messaging gateways (Telegram, Discord, Slack, WhatsApp, and more) from a shared session store.
- **Flexible model and execution backends:** Works with cloud APIs or local inference servers, supports MCP servers with tool filtering, and can run commands locally or inside isolated environments such as Docker, SSH, Daytona, or Modal.

Disadvantages
~~~~~~~~~~~~~

- **Requires a separate inference engine for local models:** Does not host local GGUF/Safetensors inference by itself—you still need a local server (such as Ollama, ``llama.cpp``, or LM Studio) or a cloud API endpoint.
- **Higher complexity than a simple chat UI:** Configuring gateways, MCP servers, profiles, and sandboxed terminal backends takes more setup than a single-purpose desktop chat client.
- **Agent autonomy and token overhead:** Multi-step tool loops, background cron jobs, and self-generated skills can consume significant tokens or execute unintended actions unless tool permissions and budgets are carefully scoped.

Quick Start Commands
--------------------

.. code-block:: bash

   # Run the interactive setup wizard and check health
   hermes setup
   hermes doctor

   # Select or switch the active model/provider
   hermes model

   # Start an interactive CLI session
   hermes
