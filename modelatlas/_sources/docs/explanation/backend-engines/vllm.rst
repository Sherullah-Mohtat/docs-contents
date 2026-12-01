======
vLLM
======

`vLLM <https://docs.vllm.ai>`_ is an open-source, high-throughput, memory-efficient inference and serving engine for large language, multimodal, and specialized open-weight models. Its headline innovations, **PagedAttention** (virtual-memory-style non-contiguous KV-cache blocks) and **iteration-level continuous batching**, cut KV-cache memory waste and let a server pack more concurrent requests onto GPUs or accelerators. It exposes an OpenAI-compatible HTTP API.

Resources
---------

- Documentation: https://docs.vllm.ai
- Installation guide: https://docs.vllm.ai/en/latest/getting_started/installation/gpu/
- Source code: https://github.com/vllm-project/vllm
- Nightly wheels: https://wheels.vllm.ai/nightly
- ROCm wheels: https://wheels.vllm.ai/rocm/

Installation
------------

NVIDIA CUDA GPUs (Linux)
~~~~~~~~~~~~~~~~~~~~~~~~

- Create an isolated Python environment with ``uv`` (recommended), then install the wheel. vLLM supports Python ``3.11`` to ``3.14`` on Linux.

  .. code-block:: bash

     uv venv --python 3.12 --seed --managed-python
     source .venv/bin/activate
     uv pip install vllm --torch-backend=auto

- Prebuilt wheels bundle PyTorch and target CUDA ``12.9`` by default, with ``12.8`` and ``13.0`` builds also available.
- Requires a GPU with compute capability **7.5 or higher** (such as T4, RTX 20-series and newer, A100, L4, H100, or B200). Blackwell GPUs need CUDA ``12.8`` or later.
- Use a fresh environment: the docs warn that PyTorch installed through ``conda`` statically links NCCL, which can cause problems.
- vLLM does not run natively on Windows. Use WSL or a community fork.

Other hardware backends
~~~~~~~~~~~~~~~~~~~~~~~

- **AMD ROCm:** Requires ROCm ``6.3`` or later and Python ``3.12`` for the prebuilt wheels:

  .. code-block:: bash

     uv pip install vllm --extra-index-url https://wheels.vllm.ai/rocm/

- **Intel XPU:** Supports Intel Data Center and Arc GPUs, requires Python ``3.12``, and uses the ``vllm-xpu-kernels`` package.
- **Google TPU, Ascend NPU, and CPUs:** Install the matching backend wheels or container image from the hardware docs.
- **Apple Silicon (Mac):** Uses ``vLLM-Metal``, a separate community-maintained plugin with MLX as the compute backend. Works with ``mlx-community`` models on Hugging Face.

Building from source or Docker
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- Use an official container (for example NVIDIA PyTorch containers with ``--ipc=host``, or vLLM images), or clone ``vllm-project/vllm`` and run ``pip install -e .`` when you need to customize kernels or match a specific PyTorch and CUDA build.

Advantages & Disadvantages
--------------------------

Advantages
~~~~~~~~~~

- **High throughput and KV-cache efficiency:** PagedAttention and continuous batching reduce KV-cache fragmentation and head-of-line blocking. The original vLLM paper reports about 2x to 4x higher throughput than prior serving systems on comparable hardware.
- **Broad model and quantization support:** Works across many Hugging Face architectures and quantization formats (``FP8``, ``INT8``, ``INT4``, ``AWQ``, ``GPTQ``), with tensor parallelism and speculative decoding.
- **OpenAI-compatible serving and portability:** Runs an OpenAI-compatible server (default ``http://localhost:8000``) and supports several accelerator ecosystems beyond CUDA.

Disadvantages
~~~~~~~~~~~~~

- **Heavier infrastructure:** Built mainly for Linux server deployments with substantial VRAM needs for larger models and long contexts, rather than lightweight desktop use.
- **Preemption overhead under memory pressure:** When KV-cache blocks run out, sequence preemption (``recompute`` or ``swap`` to host RAM over PCIe) can raise latency or lower throughput if ``max-model-len`` and concurrency aren't tuned.
- **Inference-focused and version-sensitive:** Designed for serving rather than training or fine-tuning, and matching PyTorch, CUDA or ROCm, and driver versions can be finicky outside the standard wheels and containers.

Quick Start Commands
--------------------

.. code-block:: bash

   # Start an OpenAI-compatible server
   vllm serve Qwen/Qwen2.5-7B-Instruct --port 8000

   # In another terminal, send a chat request
   curl http://localhost:8000/v1/chat/completions \
     -H "Content-Type: application/json" \
     -d '{
       "model": "Qwen/Qwen2.5-7B-Instruct",
       "messages": [{"role": "user", "content": "Hello!"}],
       "max_tokens": 50
     }'