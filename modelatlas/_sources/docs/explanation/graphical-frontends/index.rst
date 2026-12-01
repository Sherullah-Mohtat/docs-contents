====================
Graphical Frontends
====================

A graphical frontend gives you a chat workspace in the browser on top of a backend engine such as Ollama, vLLM, or LM Studio. Both options below connect to local and remote models through OpenAI-compatible endpoints and support multiple users, document retrieval, and tool integrations.

Frontends
---------

#. :doc:`Open WebUI <webui>`: Self-hosted ChatGPT-style interface that connects directly to Ollama, vLLM, and OpenAI-compatible APIs. It runs as a single container or Python package and also has a Desktop app.
#. :doc:`LibreChat <librechat>`: Open-source orchestration platform for mixing commercial APIs and local endpoints, with agents, MCP tools, and a Code Interpreter. It runs as a small stack of services.

Comparison
----------

.. list-table::
   :header-rows: 1
   :widths: 20 40 20 20

   * - Frontend
     - Setup
     - Default port
     - Extra services
   * - :doc:`Open WebUI <webui>`
     - Single Docker container, ``pip``, Desktop app, or Kubernetes
     - ``3000`` (Docker), ``8080`` (``pip``)
     - None required
   * - :doc:`LibreChat <librechat>`
     - Docker Compose stack, or ``npm`` for development
     - ``3080``
     - MongoDB, Meilisearch, RAG API with pgvector

.. toctree::
   :hidden:
   :maxdepth: 1

   Open WebUI <webui>
   LibreChat <librechat>