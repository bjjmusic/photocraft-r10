# PhotoCraft R10 - ButterFly Edition

An independent distribution by ButterFly, based on [PhotoCraft](https://github.com/storytold/photocraft) by the ArtCraft Team and PhotoCraft contributors. This is not an official ArtCraft release and does not imply its endorsement.

## PhotoCraft editor

Copyright (c) 2026 ArtCraft Team and the PhotoCraft contributors. The upstream code and original fox icon are offered under MIT or Apache-2.0. See LICENSE-MIT, LICENSE-APACHE, NOTICE, ATTRIBUTION.md, and PhotoCraft-app-icon.txt. Third-party components retain their respective licenses.

ButterFly modifications include the local ComfyUI launcher and installer integration, AI Fill and Generative Expand wiring, connection status and crop controls. The startup artwork and installer icon adapt the upstream PhotoCraft fox illustration with ButterFly team artwork.

## Bundled ComfyUI runtime

The installed PhotoCraft-ComfyUI directory includes source files for the Python runtime application and custom nodes in ComfyUI/ and ComfyUI/custom_nodes/, together with their license files. The runtime-versions.txt file records bundled Python package versions. The embedded Python license and package notices are in python_embeded/ and its Lib/site-packages/ metadata directories.

- ComfyUI: https://github.com/Comfy-Org/ComfyUI (GPL-3.0).
- ComfyUI-GGUF: https://github.com/city96/ComfyUI-GGUF (see the bundled license).
- PhotoCraft-BiRefNet: see the bundled source and license under ComfyUI/custom_nodes/PhotoCraft-BiRefNet.

## Model downloads

Model weights are downloaded separately by the installer. Each model and related asset keeps its own terms. See the repositories recorded in install-qwen2511-models.ps1, including:

- Qwen Image Edit 2511: https://huggingface.co/Qwen/Qwen-Image-Edit-2511
- 2511 GGUF: https://huggingface.co/unsloth/Qwen-Image-Edit-2511-GGUF
- Lightning LoRA: https://huggingface.co/lightx2v/Qwen-Image-Edit-2511-Lightning
- Qwen Image 2.1 Turbo: https://huggingface.co/Qwen/Qwen-Image-2.1-Turbo
- 2.1 Turbo GGUF: https://huggingface.co/molbal/Qwen-Image-2.1-Turbo-GGUF
- Qwen Image split assets: https://huggingface.co/Comfy-Org/Qwen-Image and https://huggingface.co/Comfy-Org/Qwen-Image-2.1

Qwen Image 2.1 Turbo is provided under the Qwen Research License Agreement for non-commercial research and evaluation. Commercial use of those Qwen materials requires separate permission from the licensor. Review the applicable model terms before use.

Optional FLUX.2 Klein 4B: [Black Forest Labs](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B), [Unsloth GGUF weights](https://huggingface.co/unsloth/FLUX.2-klein-4B-GGUF), and [Comfy-Org encoder and VAE](https://huggingface.co/Comfy-Org/Flux-2-Klein-4B). See the linked repositories for their license texts and credits.
