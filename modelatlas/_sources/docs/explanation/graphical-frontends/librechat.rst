============
LibreChat
============

`LibreChat <https://www.librechat.ai>`_ is an open-source, self-hostable AI chat and agent orchestration platform (MIT License) that brings commercial APIs, open-weight models, and local inference endpoints into a single web workspace. It does not run model weights in-process. Instead it acts as an orchestration layer that connects to providers such as OpenAI, Anthropic, Google/Vertex AI, AWS Bedrock, Groq, Mistral, OpenRouter, and custom OpenAI-compatible endpoints (such as Ollama, vLLM, or LM Studio).

It offers agents, Model Context Protocol (MCP) tools, a sandboxed Code Interpreter, RAG and file search, Code Artifacts, presets, and multi-user authentication.

Resources
---------

- Website: https://www.librechat.ai
- Docker install guide: https://www.librechat.ai/docs/local/docker
- Source code: https://github.com/danny-avila/LibreChat
- ``librechat.yaml`` configuration guide: https://www.librechat.ai/docs

Installation
------------

Docker & Docker Compose (recommended)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Clone the repository and create the ``.env`` file from the template (on Windows without ``cp``, use ``copy .env.example .env``):

  .. code-block:: bash

     git clone https://github.com/danny-avila/LibreChat.git
     cd LibreChat
     cp .env.example .env

- Start the stack. The default Docker Compose file launches LibreChat together with MongoDB, Meilisearch (conversation search), and the RAG API with a PostgreSQL/pgvector database (file search). The first launch pulls images and may take a few minutes.

  .. code-block:: bash

     docker compose up -d

- Open ``http://localhost:3080``, register the first account, and configure provider keys or endpoints. If the port is already in use, restart with ``docker compose down && docker compose up -d`` and use ``http://localhost:3081``.
- Extend the stack with a ``docker-compose.override.yml`` (for example to add a reverse proxy such as Traefik). On CPUs without AVX support, an override that pins an older MongoDB image (``mongo:4.4.18``) works around the issue.

npm / local Node.js (development or custom setups)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Prerequisites: a current Node.js and npm, a MongoDB database (Atlas or Community Server), at least one API key or endpoint, and optionally Meilisearch for conversation search. Building the frontend from source needs more memory than running prebuilt Docker images.
- Build and start the app:

  .. code-block:: bash

     npm ci
     npm run frontend
     npm run backend

- Then visit ``http://localhost:3080``. To update, run ``npm run update`` from the project directory.

Cloud & Kubernetes hosting
~~~~~~~~~~~~~~~~~~~~~~~~~~

- Deploy with the official Helm chart on Kubernetes, or host on cloud and VPS providers such as DigitalOcean, Railway, or Vultr.

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **Multi-provider and local/remote flexibility:** Mix commercial APIs, open models, and local OpenAI-compatible endpoints in one interface, switch endpoints and presets per conversation, and avoid vendor lock-in.
- **Rich agentic and workspace features:** AI agents, MCP tool support, a sandboxed Code Interpreter, RAG over files, Code Artifacts, conversation branching and search, and resumable streams.
- **MIT license and multi-user controls:** Free under the MIT license for personal and commercial self-hosting, with multi-user authentication (email, OAuth2, LDAP/OIDC), roles, and admin controls.

Disadvantages
~~~~~~~~~~~~~

- **Multi-service self-hosting overhead:** You operate LibreChat together with its datastore (MongoDB) and optional services (Meilisearch, Redis, a separate RAG or Code Interpreter service), plus backups and reverse-proxy and TLS care.
- **Not a standalone inference engine or offline switch:** It orchestrates external or local model servers (such as Ollama or vLLM) rather than running weights itself. A local chat endpoint doesn't make add-ons such as external web search or remote tools offline.
- **More moving parts for simple use cases:** If you only want a lightweight single-user local wrapper or a quick document-RAG setup, its broader multi-service stack can feel heavier than simpler alternatives.

Quick Start Commands
--------------------

.. code-block:: bash

   git clone https://github.com/danny-avila/LibreChat.git
   cd LibreChat
   cp .env.example .env
   docker compose up -d

   # Then open http://localhost:3080

Troubleshooting tip: if containers exit right after starting, check the logs with ``docker compose logs api``.