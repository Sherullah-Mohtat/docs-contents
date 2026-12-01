==============
Open WebUI
==============

`Open WebUI <https://openwebui.com>`_ (formerly *Ollama WebUI*) is an extensible, self-hosted web interface and chat platform for interacting with local and remote AI models. It connects out of the box to backends such as **Ollama**, **vLLM**, and **OpenAI-compatible** APIs.

It provides a ChatGPT-style workspace with multi-user accounts and role-based access, document retrieval (RAG and knowledge bases), web search, voice and image integrations, MCP and tool support, and Progressive Web App (PWA) installability on desktop and mobile.

Resources
---------

- Documentation: https://docs.openwebui.com
- Quick start: https://docs.openwebui.com/getting-started/quick-start/
- Source code: https://github.com/open-webui/open-webui
- Desktop app: https://github.com/open-webui/desktop
- Container images: https://github.com/open-webui/open-webui/pkgs/container/open-webui
- Enterprise plans: https://docs.openwebui.com/enterprise

Installation
------------

Docker (officially recommended)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Run the standard container with persistent storage and a secret key:

  .. code-block:: bash

     docker run -d -p 3000:8080 \
       --add-host=host.docker.internal:host-gateway \
       -v open-webui:/app/backend/data \
       -e WEBUI_SECRET_KEY=your-secret-key \
       --name open-webui \
       --restart always \
       ghcr.io/open-webui/open-webui:main

- Image tags:

  - ``:main`` includes built-in embeddings, document extraction, and speech recognition.
  - ``:ollama`` bundles Ollama (use ``--gpus=all`` and a volume for ``/root/.ollama``).
  - ``:cuda`` runs local embeddings, reranking, and Whisper on NVIDIA GPUs.
  - ``:slim`` (``main-slim``) is a lightweight build that relies on external services.
  - ``:dev`` carries pre-release features.

- Open ``http://localhost:3000`` in your browser and create the first administrator account.
- The ``open-webui`` volume holds your chats, users, and settings. Never run without it.

Python (``uv`` or ``pip``)
~~~~~~~~~~~~~~~~~~~~~~~~~~

- Quick run with ``uv`` (macOS and Linux):

  .. code-block:: bash

     DATA_DIR=~/.open-webui uvx --python 3.12 open-webui@latest serve

- Or install with ``pip`` and start the server:

  .. code-block:: bash

     pip install open-webui
     open-webui serve

- Then open ``http://localhost:8080``.

Kubernetes, Desktop app & PWA
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Deploy with Kubernetes for larger or horizontally scaled setups.
- Use the native `Desktop app <https://github.com/open-webui/desktop>`_, which runs Open WebUI on your system without Docker or manual setup.
- Install the web app as a Progressive Web App (PWA) from your browser or phone home screen.

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **Rich feature set and unified provider support:** Combines multi-user roles, RAG and knowledge bases, web search, voice and image features, tools, MCP, and pipelines over Ollama, vLLM, and OpenAI-compatible APIs.
- **Privacy, self-hosting, and team readiness:** Keeps prompts, chats, and documents on your own infrastructure with offline capability, usage tracking, and access controls for households, teams, or regulated environments.
- **Flexible deployment and free self-hosting:** Runs on Docker, ``uv`` and ``pip``, Kubernetes, the Desktop app, and PWA clients.

Disadvantages
~~~~~~~~~~~~~

- **Self-hosting and maintenance overhead:** Unlike a single-user desktop wrapper or managed cloud service, you must run a model backend alongside it and manage containers, storage, updates, and TLS or reverse-proxy security if it's exposed beyond localhost.
- **Setup and integration complexity for advanced features:** Basic chat and document upload are straightforward, but custom Python tools, pipelines, MCP and OpenAPI integrations, or enterprise SSO take extra configuration.
- **Branding and licensing constraints at scale:** The license includes a branding requirement above a user threshold unless you get permission or an enterprise plan (custom branding, SLA support, and Long-Term Support are sold under Enterprise).

Quick Start Commands
--------------------

.. code-block:: bash

   docker run -d -p 3000:8080 \
     --add-host=host.docker.internal:host-gateway \
     -v open-webui:/app/backend/data \
     -e WEBUI_SECRET_KEY="$(openssl rand -hex 32)" \
     --name open-webui \
     --restart always \
     ghcr.io/open-webui/open-webui:main