# Pokémon Image Generation

Fine-tuning of Stable Diffusion models with LoRA to generate original Pokémon-style creatures — UTBM AI54 project.

Started with a custom GAN as baseline, then applied LoRA fine-tuning on SD 1.5, 2.1, XL and 3.5 using 898 Pokémon images fused with custom backgrounds. Inference served via a Gradio interface.

## Results

| SD 1.5 | SD XL | SD 3.5 |
|:---:|:---:|:---:|
| ![SD1.5](assets/sd15_sample.png) | ![SDXL](assets/sdxl_sample.png) | ![SD3.5](assets/sd35_sample.png) |

## Stack

PyTorch · Hugging Face Diffusers · LoRA (PEFT) · Weights & Biases · Gradio

## Checkpoints

[Google Drive](https://drive.google.com/drive/folders/11gZyL1zH4WxQEyCm9jXPIUEoXW_z2qvL?usp=sharing)
