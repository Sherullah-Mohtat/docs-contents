======
Suno
======

Open-weight audio models from Suno. All of Suno's commercial music generation models, including ``Suno v6`` / ``v6-wild``, ``v5.5``, ``v5``, ``v4.5``, ``v4``, ``v3.5``, ``v3``, and ``Chirp``, are proprietary cloud-only services with no open weights and are excluded.

- Hugging Face organization: https://huggingface.co/suno
- GitHub: https://github.com/suno-ai/bark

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
     - Bark
     - 2023
     - Text-to-audio and multilingual speech
   * - 2
     - Bark Detector
     - 2023
     - Detecting Bark-generated audio


1. Bark Universal Text-to-Audio & Multilingual Speech Models
------------------------------------------------------------

**Released:** 2023 | **License:** MIT |
`GitHub <https://github.com/suno-ai/bark>`__ |
`Demo Space <https://huggingface.co/spaces/suno/bark>`__

Transformer-based autoregressive text-to-audio models that generate multilingual speech, singing and music, background noise, sound effects, and nonverbal vocalizations (laughter, sighs, crying) through a three-stage pipeline: text to semantic tokens (BERT-tokenized input), semantic to coarse tokens (the first two EnCodec codebooks), and coarse to fine tokens (all eight codebooks). The Hugging Face card says the models are for research use only, with uncensored output, while noting the MIT license allows commercial use.

- **Bark Large** (April - May 2023): Flagship full three-stage checkpoint generating ``24 kHz`` mono waveforms with 100+ built-in speaker presets across multiple languages.
  `suno/bark <https://huggingface.co/suno/bark>`__
- **Bark Small** (May 2023): Lightweight variant for lower-VRAM GPUs and faster CPU or edge synthesis.
  `suno/bark-small <https://huggingface.co/suno/bark-small>`__


2. Bark Audio Authenticity & Synthetic Detection Classifier
-----------------------------------------------------------

**Released:** 2023

A simple companion classifier to detect Bark-generated audio, published in the ``notebooks`` section of the official ``suno-ai/bark`` repository.

- **Bark detection notebook**: Binary audio classifier for detecting Bark-synthesized speech and audio.
  `GitHub repository <https://github.com/suno-ai/bark>`__
   