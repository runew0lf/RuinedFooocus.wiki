Ruined Fooocus has support for a number of different base models in both safetensors and gguf format.

Development of Ruined Fooocus was made mostly with the SDXL type in mind. Some models might want different Performance settings than those who are included by default. You can click the "+" button or select "Custom..." to make a new one or run one of the add-performance prompts below. Please note that these are examples to get you started and not the absolute truth of what the "best" setting is.

Also be aware that distilled versions of models that require fewer steps like Turbo, Schnell, LCM, DMD2, etc., also want different settings.

RF will also automatically find text encoders and VAE for the supported models, if they aren't included in the safetensors file.

You can find more models at [CivitAI](https://civitai.com), [CivArchive](https://civarchive.com/), [HuggingFace](https://huggingface.co/).

# Image models

### Anima
URL: https://huggingface.co/circlestone-labs/Anima

### AuraFlow
URL: https://huggingface.co/fal/AuraFlow

### BaseModel (The original SD1.x model)
URL: https://huggingface.co/CompVis/stable-diffusion-v1-4

### Boogu
URL: https://huggingface.co/Boogu/Boogu-Image-0.1-Base

### CosmosPredict2
URL: https://huggingface.co/nvidia/Cosmos-Predict2-2B-Text2Image

### ErnieImage
URL: https://huggingface.co/baidu/ERNIE-Image

### Fibo2
URL: https://huggingface.co/briaai/Fibo-2.0-dev

### Flux
URL: https://huggingface.co/black-forest-labs/FLUX.1-dev

### Flux2
URL: https://huggingface.co/black-forest-labs/FLUX.2-dev

### Flux2Klein4B
URL: https://huggingface.co/black-forest-labs/FLUX.2-klein-4B

### Flux2Klein9B
URL: https://huggingface.co/black-forest-labs/FLUX.2-klein-9B

### Flux3
URL: https://huggingface.co/black-forest-labs/flux-3-image-klein-comfy

### HiDream
URL: https://huggingface.co/HiDream-ai/HiDream-I1-Full

### HiDreamO1
URL: https://huggingface.co/HiDream-ai/HiDream-O1-Image

### Ideogram4
URL: https://huggingface.co/ideogram-ai/ideogram-4-fp8

### Krea2
URL: https://huggingface.co/krea/Krea-2-Raw

### Lumina2
URL: https://huggingface.co/Alpha-VLLM/Lumina-Image-2.0

### Mage Flow / Mage Flow Edit
* https://huggingface.co/Comfy-Org/Mage-Flow
* https://huggingface.co/microsoft/Mage-Flow

To use the Image Edit functionallity. Drop an image into the "Input Image" in the PowerUp tab. Make sure CheatCode is not selected and set to None. Then write what you want to change in the Prompt.

```
#!add performance
name: Mage Flow
steps: 20
cfg: 5
sampler: euler
scheduler: linear_quadratic
```

```
#!add performance
name: Mage Flow Turbo
steps: 4
cfg: 1
sampler: euler
scheduler: linear_quadratic
```
### MOSS Image
URL: https://huggingface.co/OpenMOSS-Team/MOSS-Image-Base

### NewBieImage
URL: https://huggingface.co/NewBie-AI/NewBie-image-Exp0.1

### PixArt
URL: https://huggingface.co/PixArt-alpha/PixArt-XL-2-1024-MS

### PixelDiTT2I
URL: https://huggingface.co/nvidia/PixelDiT-1300M-1024px

### QwenImage
URL: https://huggingface.co/Qwen/Qwen-Image-2512

### SD3
URL: https://huggingface.co/stabilityai/stable-diffusion-3.5-large

### SDXL (Including Pony, Noob, Illustrious, etc.)
URL: https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0

### ZImage
URL: https://huggingface.co/Tongyi-MAI/Z-Image

# Video models

### LTXV2.3

### LTXV2.5
URL: https://huggingface.co/Lightricks/LTX-2.5

### MiniMax H3
URL: https://huggingface.co/MiniMaxAI/MiniMax-H3

### (TODO add more)

