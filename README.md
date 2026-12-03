# Gemma 4 E4B QLoRA Knowledge Addition

This repository contains a Google Colab notebook for fine-tuning Gemma 4 E4B using QLoRA (specifically with Unsloth) to add specific knowledge via a simple 5-question Q&A format. It is optimized for the free T4 GPU tier in Google Colab.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/oriyu90/gemma4-e4b-qlora-knowledge/blob/main/Gemma4_E4B_QLoRA_Colab_T4_Knowledge_v3_5QA.ipynb)

## Overview

The notebook allows you to:
- Set up a specific environment with Unsloth and optimized dependencies.
- Load a pre-quantized 4-bit Gemma 4 model.
- Define a custom set of Q&A pairs.
- Perform QLoRA fine-tuning to inject knowledge.
- Evaluate the model's ability to answer the new questions and its generalization.
- Save the trained LoRA adapters.

## How to Use

1. **Open in Colab**: Click the badge above or go to the link provided.
2. **Select Runtime**: Ensure you are using a **T4 GPU** runtime (Runtime -> Change runtime type -> T4 GPU).
3. **Execute Cells**: Follow the numbered steps in the notebook:
   - **Cell 1**: Setup libraries and download the model.
   - **Cell 2**: Prepare the GPU and model for inference/training.
   - **Cell 3**: Test the base model (optional).
   - **Cell 4**: Edit your Q&A data and training parameters.
   - **Cell 5**: Run the training and evaluation.
   - **Cell 6**: Test the fine-tuned model.

## License

This project is licensed under the MIT License.

Copyright (c) 2026 Yuki_Orita
