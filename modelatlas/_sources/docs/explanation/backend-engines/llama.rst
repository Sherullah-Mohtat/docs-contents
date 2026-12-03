=====
Llama
=====

The `Llama <https://github.com/meta-llama/llama-stack>`_ local runner (surfaced in Hugging Face's **Local Apps** menu)[span_2](start_span)[span_2](end_span) provides an official command-line workflow for downloading and running Meta's Llama models locally on your own machine.

Positioned alongside lower-level engines like ``llama.cpp`` [span_3](start_span)[span_3](end_span), it streamlines getting started with official Llama checkpoints and connecting local inference to compatible apps and workflows.

Resources
---------

- Meta Llama portal: https://www.llama.com
- GitHub organization: https://github.com/meta-llama
- Hugging Face Local Apps documentation: https://huggingface.co/docs/hub/en/local-apps
- Hugging Face Meta Llama collection: https://huggingface.co/meta-llama

Installation
------------

macOS & Linux
~~~~~~~~~~~~~

- Install via Python's package manager (verify the exact package name in the official Meta Llama / Hugging Face Local Apps documentation):

  .. code-block:: bash

     pip install llama-stack

Windows
~~~~~~~

- Install in a Python environment (or via WSL2 for Linux-native GPU acceleration) following the official Meta Llama quickstart instructions.

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **First-party Llama ecosystem alignment:** Maintained within the official Meta Llama tooling ecosystem, tracking new Llama releases, prompt formats, and safety/tool-calling conventions directly.
- **Direct Hugging Face Hub integration:** Accessible directly from the **Use this model > Local Apps** dropdown on Hugging Face model pages[span_4](start_span)[span_4](end_span), reducing friction when testing official checkpoints.
- **Local privacy and offline execution:** Once weights are downloaded, inference runs locally on your hardware without per-token API costs.

Disadvantages
~~~~~~~~~~~~~

- **Narrower model scope:** Primarily centered on the Llama model family rather than acting as a universal runner for arbitrary third-party architectures like Ollama or ``llama.cpp``.
- **Rapidly evolving CLI surface:** As a newer addition to the local runner lineup[span_5](start_span)[span_5](end_span), package names, commands, and backend defaults evolve faster than established tools like Ollama.
- **Hardware and VRAM constraints:** Running larger Llama checkpoints (such as 70B+ parameter models) requires substantial GPU VRAM or unified memory, or quantized variants.

Quick Start Commands
--------------------

.. code-block:: bash

   # Verify the CLI installation
   llama --help

   # Check available local or downloadable Llama models
   llama model list
