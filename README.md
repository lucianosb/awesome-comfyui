# Awesome ComfyUI [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

[<img src="https://i.imgur.com/zMm1jj6.png" align="right" width="240" alt="ComfyUI Mascot">](https://www.comfy.org/)

> A powerful and modular diffusion model GUI, API, and backend with a graph/nodes interface.

## Contents

- [Main Resources](#main-resources)
- [Google Colab Notebooks](#google-colab-notebooks)
- [Custom Nodes and Plugins](#custom-nodes-and-plugins)
- [Workflows](#workflows)
- [Projects Using ComfyUI](#projects-using-comfyui)
- [Tools & Directories](#tools--directories)

## Main Resources

- [ComfyUI](https://github.com/Comfy-Org/ComfyUI) - Main repository.
- [ComfyUI Examples](https://github.com/comfyanonymous/ComfyUI_examples) - Examples on how to use different ComfyUI components and features.
- [ComfyUI Blog](https://comfyanonymous.github.io/ComfyUI_Blog/) - Official blog for following the latest updates.
- [Tutorial](https://comfyanonymous.github.io/ComfyUI_tutorial_vn/) - Visual novel-style guide to ComfyUI.
- [Comfy Models](https://huggingface.co/comfyanonymous) - Models by comfyanonymous to use in ComfyUI.

## Google Colab Notebooks

- [Official Notebook](https://colab.research.google.com/github/comfyanonymous/ComfyUI/blob/master/notebooks/comfyui_colab.ipynb) - Official Colab notebook.
- [camenduru/comfyui-colab](https://github.com/camenduru/comfyui-colab) - Colab notebooks for ComfyUI using different Stable Diffusion models.
- [WAS Node Suite Colab](https://colab.research.google.com/github/WASasquatch/comfyui-colab-was-node-suite/blob/main/ComfyUI_%2B_WAS_Node_Suite.ipynb) - Colab notebook preconfigured with the WAS Node Suite.

## Custom Nodes and Plugins

- [ComfyUI-MiniMaxRefPack](https://github.com/Hearmeman24/ComfyUI-MiniMaxRefPack) - Reference management, portable configs, and VLM prompt writing for MiniMax H3 Reference-to-Video.
- [ComfyUI-LoRAPlotNode](https://github.com/Hearmeman24/ComfyUI-LoRAPlotNode) - Test multiple LoRAs across strength values, with an image saver that overlays the LoRA name and strength.
- [ComfyUI Manager](https://github.com/Comfy-Org/ComfyUI-Manager) - Extension for installing, updating, and managing custom nodes and models inside ComfyUI.
- [WASasquatch Plugins](https://github.com/WASasquatch/comfyui-plugins) - Collection of extensions, custom nodes, and plugins for ComfyUI.
- [ComfyUI Custom Scripts](https://github.com/pythongosssss/ComfyUI-Custom-Scripts) - UI enhancements and workflow quality-of-life scripts for ComfyUI.
- [WAS Node Suite](https://github.com/WASasquatch/was-node-suite-comfyui) - Extensive node pack for image processing, filters, masking, text, logic, and latent operations.
- [Civitai Nodes](https://github.com/civitai/civitai_comfy_nodes) - Custom nodes for integrating and loading Civitai resources directly in workflows.
- [Civitai Gallery Explorer](https://github.com/fabwaseem/ComfyUI-Civitai-Gallery-Explorer) - Browse the Civitai image gallery inside ComfyUI with masonry/grid/list layouts, filters, favorites, and prompt plus LoRA metadata loading ([Comfy Registry](https://registry.comfy.org/nodes/civitai-gallery-explorer)).
- [Impact Pack](https://github.com/ltdrdata/ComfyUI-Impact-Pack) - Custom node pack focused on image enhancement, detailing, segmentation, and face/object refinement.
- [ExLlama-Nodes](https://github.com/Zuellni/ComfyUI-ExLlama-Nodes) - ExLlamaV2 language model inference nodes for ComfyUI.
- [ComfyUI Cutoff](https://github.com/BlenderNeko/ComfyUI_Cutoff) - Implements prompt region cutoff to prevent attribute bleeding across concepts.
- [FaceRestore Node](https://civitai.com/models/24690/comfyui-facerestore-node) - Nodes for restoring faces in generated images using models such as CodeFormer and GFPGAN.
- [OpenPose Studio](https://github.com/andreszs/ComfyUI-OpenPose-Studio) - Interactive OpenPose skeleton editor node for ComfyUI workflows.
- [Images Grid (X/Y Plot)](https://github.com/LEv145/images-grid-comfy-plugin) - Plugin for generating X/Y comparison grids of ComfyUI outputs.
- [theally's Custom Nodes](https://civitai.com/models/19625/comfyui-custom-nodes) - Collection of utility custom nodes for modular Stable Diffusion workflows.
- [SeargeSDXL](https://github.com/SeargeDP/SeargeSDXL) - Custom nodes and workflows tailored for SDXL 1.0 base and refiner pipelines.
- [tinyterraNodes](https://github.com/TinyTerra/ComfyUI_tinyterraNodes) - Compact set of workflow utility nodes for Stable Diffusion in ComfyUI.
- [AnimateDiff](https://github.com/SipherAGI/comfyui-animatediff) - Video generation integration using motion modules for ComfyUI.
- [Post Processing Nodes](https://github.com/EllangoK/ComfyUI-post-processing-nodes) - Collection of post-processing nodes for applying image effects and adjustments.
- [ComfyUI-Allor](https://github.com/Nourepide/ComfyUI-Allor) - Image processing and alpha channel manipulation nodes.
- [Comfyroll Custom Nodes](https://github.com/Suzie1/ComfyUI_Comfyroll_CustomNodes) - Custom nodes for SDXL and SD 1.5 including Multi-ControlNet, LoRA, aspect ratio, and switches.
- [smZNodes](https://github.com/shiimizu/ComfyUI_smZNodes) - Custom nodes including CLIP Text Encode++ for advanced prompt conditioning.
- [Prompt Expansion](https://civitai.com/models/146480/prompt-expansion-custom-node-for-comfyui) - Local GPT-2-powered custom node that dynamically expands positive prompts.
- [ComfyUI-ReShot](https://github.com/maosika-ai/ComfyUI-ReShot) - Reference video to depth-map video for Seedance, MiniMax H3, and Wan VACE control to copy a shot's choreography and camera.
- [ComfyUI-OldTimeRadio](https://github.com/jbrick2070/ComfyUI-OldTimeRadio) - Writes and performs a complete radio drama locally (script, voices, music, captions, and video) under MIT with no API keys.
- [Numonic Workflow Recovery](https://github.com/numonic-labs/comfyui-workflow-recovery) - Recover prompts, models, LoRAs, and custom nodes from ComfyUI PNGs offline. (Freemium)
- [PerfectLab Studio](https://github.com/perfectmodelslab/ComfyUI-PerfectLab) - Single-node photoshoot prompt builder with photo-previewed presets.
- [ComfyUI-WaveSpeed](https://github.com/WaveSpeedAI/wavespeed-comfyui) - Nodes for running hosted image and video models via WaveSpeedAI. (Paid)
- [Style Grid](https://github.com/KazeKaze93/sd-comfyui-style-organizer) - Browse and apply prompt styles from a searchable visual card grid.
- [ComfyUI-YWave](https://github.com/yuanweizhang94-crypto/ComfyUI-YWave) - Custom nodes for hosted AI video and image generation via YWave Global Studio (Seedance 2.6, HappyWan 45s, MAGI 2.5, Kling 4.5, PixVerse V7, Nano Banana 3, Midjourney v9, Seedream 5.5) with native ComfyUI IMAGE tensor I2V/I2I upload, async progress polling, and balance lookup. (Paid)

## Workflows

- [Wan 2.2 Cinematic I2V + InfiniteTalk - 24GB-Tuned ComfyUI Workflow Pack (720p)](https://adel93.itch.io/wan22-comfyui-workflow-pack) - Three Wan 2.2 workflows tuned and measured on a single 24GB GPU (1280x720 I2V 8-step HIGH/LOW, 4-step Lightning, and 832x480 audio-driven InfiniteTalk). (Paid)
- [YouML](https://youml.com) - Share ComfyUI workflows and convert them into interactive apps.
- [OpenArt Workflows Gallery](https://openart.ai/workflows/dev) - Community gallery for discovering and sharing ComfyUI workflows. (Freemium)
- [RunComfy Workflows (formerly ComfyWorkflows)](https://www.runcomfy.com/comfyui-workflows) - Hosted gallery and cloud runner for sharing and running ComfyUI workflows. (Freemium)
- [HearmemanAI](https://hearmemanai.com/comfyui-workflows/) - Free ComfyUI workflows and Runpod templates for Wan 2.2, Qwen Image, MiniMax H3, and LTX 2.5.
- [Wyrde Workflows](https://github.com/wyrde/wyrde-comfyui-workflows) - Collection of curated ComfyUI workflow JSON files.
- [Templates by atlasunified](https://github.com/atlasunified/Templates-ComfyUI-) - Prompt and sampler comparison templates for ComfyUI.
- [SDXL in 4GB VRAM](https://civitai.com/models/117996/sdxl-config-comfyui-fast-generation-4gb-vram-refiner) - Fast SDXL 1.0 base and refiner workflow tuned for 4GB VRAM GPUs.
- [Convert to Sticker](https://civitai.com/models/138074/convert-to-sticker-or-comfyui-workflow) - Workflow that extracts the main subject onto a transparent background with a sticker border.
- [MOSS-Image ComfyUI Guide](https://mossimage.dev/blog/moss-image-comfyui-guide) - Walkthrough of the four official MOSS-Image workflow templates, the model files and sampler settings each loads, and their outputs.

## Projects Using ComfyUI

- [Blockflow Studio](https://github.com/Hearmeman24/Blockflow-Studio) - Open-source visual pipelines for AI image and video generation using your own API keys.
- [ComfyBox](https://github.com/space-nuko/ComfyBox) - Customizable Stable Diffusion frontend for ComfyUI.
- [Promptus](https://www.promptus.ai/comfyui) - Desktop app that runs ComfyUI locally, automatically installing missing custom nodes and models when dragging in workflow JSON. (Paid)
- [Comfy Pilot](https://github.com/ConstantineB6/Comfy-Pilot) - MCP server and embedded terminal that lets Claude Code view and edit ComfyUI workflows.
- [SwarmUI](https://github.com/mcmonkeyprojects/SwarmUI) - Modular Stable Diffusion web user interface (formerly StableSwarmUI).
- [KitchenComfyUI](https://github.com/canisminor1990/kitchen-comfyui) - React Flow-based Stable Diffusion GUI serving as an alternative ComfyUI interface.
- [CushyStudio](https://github.com/rvion/CushyStudio) - Generative art studio with a TypeScript SDK based on ComfyUI.
- [Krita Plugin](https://github.com/Acly/krita-ai-diffusion) - Streamlined AI image generation, inpainting, and outpainting plugin for Krita powered by ComfyUI.
- [Hinode](https://hinode.sh/) - Cloud Linux workspace with single-GPU machines (L4, L40S, RTX PRO 6000) and one-click ComfyUI setup in the browser. (Paid)
- [Image MetaHub](https://github.com/LuqP2/Image-MetaHub) - Local-first desktop app to search and organize AI-generated images by prompt, model, LoRA, seed, and full ComfyUI workflow across Windows, macOS, and Linux. (Freemium)
- [OpenLayer](https://github.com/MehranMarxian/OpenLayer) - Photoshop plugin for a local ComfyUI server to generate, inpaint, upscale, and split flat images into editable layers.
- [TakeBoard](https://github.com/Fourques/Takeboard) - Open-source desktop canvas for AI image and video creation powered by a local or remote ComfyUI instance.
- [Image Studio](https://github.com/tamimKTH/image-studio) - Local Qwen-Image 2.1 studio for Apple Silicon Macs with a prompt box and node canvas running ComfyUI.
- [HEISS UI](https://github.com/tristmeister/HEISS-UI) - Image-first open-source frontend for ComfyUI with 28 built-in image and video model families, phone mode, LoRA stacks, upscaling, and custom workflows ([website](https://heiss-ui.vercel.app/)).
- [Jopa](https://github.com/Vovala14/Jopa) - MIT-licensed, no-build image and video studio template for turning ComfyUI API workflows into forms on a local server.
- [ComfyUI Portable Installer](https://github.com/aivrar/comfyui-portable-installer) - One-click portable ComfyUI installer for Windows with a management GUI, multi-GPU instances, a model registry, and curated custom nodes.
- [gpu.nz](https://gpu.nz/en/solutions/comfyui) - Cloud GPU servers (RTX 3060 to H100, H200, and B200) billed by the minute with a ready ComfyUI template. (Paid)
- [OpenMontage Drama Studio](https://github.com/charliewwdev/OpenMontage) - Self-hosted AI short-drama and short-video studio that routes character, scene, and prop image generation to a ComfyUI server. (Freemium)
- [CloudGPU](https://cloudgpu.app/rent-gpu-for-comfyui) - On-demand GPU rentals (such as RTX 5090) with a ComfyUI template, root SSH, JupyterLab, and a public HTTPS endpoint for the ComfyUI API. (Paid)
- [LoRA Dataset Studio](https://github.com/perfectgf/lora-dataset-studio) - Dataset curation, captioning, and LoRA training workbench using ComfyUI for generation and checkpoint comparison. (Freemium)
- [Apidly](https://apidly.com/docs/tutorial-generate-images) - AI developer platform with a ready-made browser-accessible ComfyUI template. (Paid)
- [Colab Tools](https://github.com/LJMStark/Colab-Tools) - MIT-licensed macOS and Windows desktop app for Google Colab that uses `google-colab-cli` to run MiniMax H3 in ComfyUI with GPU queue fallback and automatic idle shutdown.
- [Filmworkbench](https://github.com/martinsommer3-oss/Filmworkbench) - Agent-driven multi-scene short film pipeline using MiniMax H3 in ComfyUI, rendered locally and refined up to 4K.

## Tools & Directories

- [vflow.live Open-Source Video Tools](https://vflow.live/tools/) - Curated directory of 135 active open-source AI video tools and ComfyUI workflows/nodes (500+ stars, updated within 6 months) with license and API-key requirement labels.
- [ToolKnit AI Image Metadata Viewer](https://toolknit.com/tools/ai-image-metadata-viewer.html) - Browser-based reader for saved prompts and ComfyUI UI workflows or API node graphs embedded in PNG, JPEG, and WebP images, with original JSON export.
- [isGenAI ComfyUI Workflow Viewer](https://isgenai.com/tools/comfyui-workflow-viewer) - Web tool that extracts saved workflow and API prompt JSON from a ComfyUI PNG or exported JSON file, lists its nodes, and downloads the JSON.
- [InferCalc](https://infercalc.com) - VRAM, KV cache, and inference cost calculator for local LLMs (Llama, DeepSeek, Qwen) and ComfyUI workflows.
- [willitrun](https://narphaaa.github.io/willitrun/) - Open-source VRAM, speed, and rental-cost calculator for image and video models (FLUX.2, Wan 2.2, LTX-2.3, HunyuanVideo) accounting for text encoders, VAE, resolution, frame count, and ComfyUI offloading.
- [FLUX.2 styles compared](https://stablediffusion.fr/flux2-styles) - 93 art styles rendered with FLUX.2 \[klein] 4B in ComfyUI across six identical scenes and seeds (564 images with copyable style sentences).
- [VRAMCalc](https://vramcalc.edgesites.workers.dev/) - Browser-based VRAM and CUDA OOM calculator for ComfyUI (FLUX.2, Wan 2.2, SDXL, Qwen-Image) and local LLMs, with GPU tier checks, quantization sizing, and `--lowvram`/`--novram` flag recommendations.

## Contributing

Contributions are welcome! Read the [contribution guidelines](contributing.md) first.

Newer GitHub repositories with fewer than 5 stars are listed in [emerging.md](emerging.md) until they reach 5+ stars.

## Footnotes

Items without a pricing label are free and open source. `(Freemium)` indicates a free tier or open core with optional paid plans or credits, and `(Paid)` indicates paid software, APIs, or hosted services.
