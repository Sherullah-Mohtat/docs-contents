===========
PrismML
===========

PrismML publishes its open-weight models under the ``prism-ml`` organization on Hugging Face, primarily under the Apache 2.0 license. The lineup is organized into three families: the Bonsai 2 / 2.5 series (latest ternary vision-language models), Bonsai Image (text-to-image), and the first-generation Bonsai models (1-bit and ternary).

- Hugging Face organization: https://huggingface.co/prism-ml
- Website: https://prismml.com
- Bonsai 27B collection: https://huggingface.co/collections/prism-ml/bonsai-27b

Overview
--------

.. list-table::
   :header-rows: 1
   :widths: 5 30 25 40

   * - #
     - Series
     - Released
     - Focus
   * - 1
     - Bonsai 2 & 2.5
     - Sep - Nov 2026
     - Ternary vision-language models with tool calling and reasoning
   * - 2
     - Bonsai Image
     - 2026
     - Compact text-to-image generation
   * - 3
     - First-Generation Bonsai
     - 2026
     - 1-bit and ternary models in GGUF and MLX formats


1. Bonsai 2 & 2.5 Series (Latest Vision-Language Models)
--------------------------------------------------------

**Released:** September - November 2026

All Bonsai 2 and 2.5 models use ternary (``{-1, 0, +1}``) weights, support a ``262K``-token context window, and offer native tool calling, reasoning, and vision input. Vision uses an optional ``mmproj`` vision tower in GGUF builds and is bundled in MLX builds.

.. list-table::
   :header-rows: 1
   :widths: 22 14 22 42

   * - Model
     - Base model
     - Footprint
     - Repositories
   * - **Ternary Bonsai 2.5 27B** (flagship, November 24, 2026)
     - Qwen3.8-27B
     - ~5.93 GB (PTQ1_0 GGUF), ~7.2 GB (PQ2_0 GGUF)
     - `GGUF <https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-GGUF>`__ |
       ``Ternary-Bonsai-2.5-27B-gguf-mtp`` (with speculative decoding draft head) |
       `MLX 2-bit <https://huggingface.co/prism-ml/Ternary-Bonsai-2.5-27B-mlx-2bit>`__
   * - **Ternary Bonsai 2 27B** (predecessor to 2.5, September 2026)
     - Qwen3.6-27B
     - Not listed
     - ``Ternary-Bonsai-2-27B-gguf`` |
       ``Ternary-Bonsai-2-27B-mlx-2bit``
   * - **Ternary Bonsai 2 9B**
     - Qwen3.5-9B
     - ~2.00 GB (PTQ1_0 GGUF), ~3.46 GB (MLX with vision)
     - ``Ternary-Bonsai-2-9B-gguf`` |
       ``Ternary-Bonsai-2-9B-mlx-2bit``
   * - **Ternary Bonsai 2 4B**
     - Qwen3.5-4B
     - ~0.95 GB (PTQ1_0 GGUF), ~2.05 GB (MLX with vision)
     - ``Ternary-Bonsai-2-4B-gguf`` |
       ``Ternary-Bonsai-2-4B-mlx-2bit``
   * - **Ternary Bonsai 2 2B**
     - Qwen3.5-2B
     - ~0.43 GB (PTQ1_0 GGUF), ~1.34 GB (MLX with vision)
     - ``Ternary-Bonsai-2-2B-gguf`` |
       ``Ternary-Bonsai-2-2B-mlx-2bit``

All Bonsai 2 and 2.5 models are listed on the
`Hugging Face organization page <https://huggingface.co/prism-ml>`__.


2. Image Generation Models
--------------------------

- **Bonsai Image 4B**: A compact, low-bit text-to-image generation model built with PrismML's compression techniques for local hardware.
  `Bonsai Image collection <https://huggingface.co/prism-ml>`__


3. First-Generation Bonsai Models (1-Bit & Ternary)
---------------------------------------------------

PrismML's earlier releases remain available on Hugging Face in both 1-bit (``{-1, +1}``) and ternary formats, in GGUF and MLX.

27B series (derived from Qwen3.6-27B)
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

- **1-bit** (~3.9 GB, 1.125 effective bits per weight):
  `Bonsai-27B-gguf <https://huggingface.co/prism-ml/Bonsai-27B-gguf>`__ |
  `Bonsai-27B-mlx-1bit <https://huggingface.co/prism-ml/Bonsai-27B-mlx-1bit>`__
- **Ternary** (~5.9 GB, 1.71 effective bits per weight):
  `Ternary-Bonsai-27B-gguf <https://huggingface.co/prism-ml/Ternary-Bonsai-27B-gguf>`__ |
  `Ternary-Bonsai-27B-mlx-2bit <https://huggingface.co/prism-ml/Ternary-Bonsai-27B-mlx-2bit>`__

8B series
~~~~~~~~~

- ``Bonsai-8B-gguf`` and ``Bonsai-8B-mlx-1bit``
- ``Bonsai-8B-AWQ-4-bit``

4B series
~~~~~~~~~

- ``Bonsai-4B-gguf`` and ``Bonsai-4B-mlx-1bit``
- ``Ternary-Bonsai-4B-gguf``

1.7B series
~~~~~~~~~~~

- ``Bonsai-1.7B-gguf`` and ``Bonsai-1.7B-mlx-1bit``
- ``Ternary-Bonsai-1.7B-gguf``