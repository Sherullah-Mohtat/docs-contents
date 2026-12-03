======
Kaggle
======

`Kaggle <https://www.kaggle.com>`_ is a cloud-based data science and machine learning platform (owned by Google) offering hosted Jupyter Notebooks, public datasets, pre-trained models, and ML competitions. Its notebook environment runs inside versioned Docker containers on cloud VMs with built-in access to CPUs, GPUs, and TPUs.

For open-weight model workflows, Kaggle is commonly used to fine-tune models, run evaluation benchmarks, or export quantized checkpoints (such as GGUF) using free weekly GPU/TPU quotas before downloading the resulting weights to run locally.

Resources
---------

- Web application and notebooks: https://www.kaggle.com/code
- Documentation: https://www.kaggle.com/docs/notebooks
- Datasets and models hub: https://www.kaggle.com/models
- Kaggle API (CLI and Python package): https://github.com/Kaggle/kaggle-api

Setup & Access
--------------

Cloud Notebook (Browser)
~~~~~~~~~~~~~~~~~~~~~~~~

- No local installation is required. Sign in at `Kaggle <https://www.kaggle.com>`_, verify your phone number (required to unlock GPU/TPU accelerators and internet access), and select **Create > New Notebook**.
- In the right-hand **Notebook Options** sidebar, configure the **Accelerator** (such as GPU T4 x2, GPU P100, or TPU VM), **Environment** (pinned or latest Docker image), and **Internet** toggle.

Kaggle CLI (Optional Local Access)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- To download datasets, models, or notebook outputs directly to your local machine, install the official ``kaggle`` CLI and place your ``kaggle.json`` API token (generated under **Settings > API**) in ``~/.kaggle/kaggle.json``:

  .. code-block:: bash

     pip install kaggle
     chmod 600 ~/.kaggle/kaggle.json

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **Generous free accelerator quotas:** Verified accounts receive weekly free quotas (typically up to 30 hours of GPU and 20 hours of TPU usage per week) with access to multi-GPU setups such as dual NVIDIA T4s without a paid subscription.
- **Direct access to datasets and models:** Public datasets, competition data, and open-weight models from Kaggle Models can be attached directly as read-only inputs under ``/kaggle/input/`` without manual downloading.
- **Reproducible, versioned execution:** Every notebook save ("Save Version") executes cleanly top-to-bottom in a background container, capturing logs, outputs, and artifacts in ``/kaggle/working/`` even after you close the browser tab.
- **Pre-configured ML environment:** Ships with PyTorch, TensorFlow, Transformers, PEFT, and common data science libraries pre-installed, and allows saving notebook outputs as reusable datasets or models.

Disadvantages
~~~~~~~~~~~~~

- **Strict session and disk constraints:** Interactive sessions time out after roughly 60 minutes of inactivity, single-run execution caps around 12 hours, and scratch storage in ``/kaggle/working/`` is ephemeral unless saved as a version output.
- **Weekly quota caps:** Unlike pay-as-you-go cloud platforms, once your weekly GPU or TPU quota is exhausted, you must wait for the weekly reset or fall back to CPU execution.
- **Cloud privacy and network restrictions:** Code and data execute on Kaggle's hosted infrastructure rather than local hardware, and internet access inside notebooks requires phone verification and explicit per-notebook enablement.

Quick Start Commands
--------------------

Inside a Kaggle notebook cell, use ``!`` for shell commands to inspect hardware, install packages, or save artifacts to ``/kaggle/working/``:

.. code-block:: text

   # Check assigned GPU(s) and VRAM
   !nvidia-smi

   # List attached datasets or models mounted in /kaggle/input
   !ls /kaggle/input

   # Install Hugging Face libraries and run a quick inference test
   !pip install -q transformers accelerate
   from transformers import pipeline

   generator = pipeline("text-generation", model="google/gemma-3-1b-it", device_map="auto")
   print(generator("Why is the sky blue?", max_new_tokens=60)[0]["generated_text"])

