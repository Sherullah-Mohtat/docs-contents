============
Google Colab
============

`Google Colab <https://colab.research.google.com>`_ (Colaboratory) is a hosted Jupyter Notebook service that lets you write and execute Python in your browser with zero local setup. It provisions ephemeral Linux virtual machines on Google Cloud with access to CPUs, GPUs, and TPUs, storing ``.ipynb`` notebooks directly in Google Drive or syncing them with GitHub.

In local-first model workflows, Colab is commonly used to fine-tune open-weight models, quantize checkpoints to GGUF, or prototype inference workloads on cloud GPUs before downloading artifacts to run locally. It can also connect to a local Jupyter runtime on your own machine when you want the Colab interface backed by local hardware.

Resources
---------

- Web application: https://colab.research.google.com
- Documentation and FAQ: https://research.google.com/colaboratory/faq.html
- GitHub organization and tools: https://github.com/googlecolab
- Colab Enterprise (Google Cloud): https://cloud.google.com/colab

Setup & Access
--------------

Cloud Runtime (Browser)
~~~~~~~~~~~~~~~~~~~~~~~

- No installation is required. Open `Google Colab <https://colab.research.google.com>`_ in any modern browser, sign in with a Google account, and create a new notebook or open an existing ``.ipynb`` file from Google Drive or GitHub.
- Select a hardware accelerator via **Runtime > Change runtime type** (for example, CPU, T4 GPU, L4/A100/H100 GPUs on paid tiers, or TPU).

Local Runtime (Optional)
~~~~~~~~~~~~~~~~~~~~~~~~

- To execute Colab notebooks against your own hardware instead of a cloud VM, install Jupyter locally and start a server configured for Colab:

  .. code-block:: bash

     pip install jupyterlab
     jupyter server --NotebookApp.allow_origin='https://colab.research.google.com' --port=8888 --NotebookApp.port_retries=0

- In Colab, open the **Connect** dropdown in the top-right corner, select **Connect to a local runtime**, and paste the local server URL.

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **Zero setup and free GPU/TPU entry point:** Pre-configured with common ML libraries (PyTorch, Transformers, NumPy, pandas) and provides free, time-bounded access to cloud accelerators without local driver installation.
- **Easy sharing and reproducibility:** Notebooks behave like Google Docs for sharing and commenting, and can be opened directly from GitHub repositories via badge links.
- **Native Google ecosystem integration:** Mounts Google Drive for dataset and checkpoint persistence, includes built-in Gemini code assistance, and scales up via Pay As You Go compute units, Colab Pro/Pro+, or Google Cloud's Colab Enterprise.
- **Supports local runtime bridging:** Can attach to a local Jupyter kernel when you outgrow cloud limits or want direct access to local files and GPUs.

Disadvantages
~~~~~~~~~~~~~

- **Ephemeral storage and strict session limits:** VM local disks are wiped when a runtime disconnects or recycles. Free sessions run for at most 12 hours and disconnect quickly when idle; background execution with the browser closed is restricted to Colab Pro+ (up to 24 hours while code is actively running).
- **Dynamic quotas and unguaranteed hardware:** GPU availability, memory profiles, and idle timeouts fluctuate based on demand and usage patterns, and consumer Colab restricts interactive web UI hosting or SSH tunneling on free runtimes.
- **Cloud privacy trade-offs:** Code, data, and prompts executed on hosted runtimes run on Google's infrastructure rather than remaining strictly air-gapped on local hardware.

Quick Start Commands
--------------------

Inside a Colab notebook cell, prefix shell commands with ``!`` to install packages, inspect the assigned GPU, or run inference:

.. code-block:: console

   # Check assigned GPU and VRAM
   !nvidia-smi

   # Mount Google Drive to save model checkpoints or outputs
   from google.colab import drive
   drive.mount('/content/drive')

   # Install Hugging Face libraries and run a quick inference test
   !pip install -q transformers accelerate
   from transformers import pipeline

   generator = pipeline("text-generation", model="google/gemma-3-1b-it", device_map="auto")
   print(generator("Why is the sky blue?", max_new_tokens=60)[0]["generated_text"])
