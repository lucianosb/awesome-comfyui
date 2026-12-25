# Emerging ComfyUI Projects

> GitHub repositories related to ComfyUI with fewer than 5 stars. Once a repository reaches 5 or more stars, it can be promoted to the [main list](README.md).

## Contents

- [Custom Nodes and Plugins](#custom-nodes-and-plugins)
- [Workflows](#workflows)
- [Projects Using ComfyUI](#projects-using-comfyui)

## Custom Nodes and Plugins

- [GenMagic](https://github.com/yumaheymans/comfyui-genmagic) - Pay-as-you-go API nodes for Veo 3.1, Wan 3.0, HappyWan (45s), Seedance 2.5, Hailuo 3, Runway Gen-4.5, Nano Banana 2.1, speech, and music on one API key with no local GPU required ([Comfy Registry](https://registry.comfy.org/nodes/genmagic)). (Paid)
- [Wan for ComfyUI](https://github.com/AceDataCloud/WanComfyUI) - Wan video nodes for submitting one hosted generation task, retrieving it by ID, and loading the completed media. (Paid)
- [ComfyUI AssetFeed](https://github.com/assetfeed/comfyui-assetfeed) - Nodes for AssetFeed OCR (image to text) and AI text check. (Freemium)
- [ComfyUI-XAPIKEY](https://github.com/thieuhoangviet/ComfyUI-XAPIKEY) - Unified LLM prompt enhancer, native 4K image generation, and XVoice Studio TTS nodes with live catalog sync and pay-as-you-go pricing. (Freemium)
- [ComfyUI Updater](https://github.com/andreszs/comfyui-updater) - Native updater for independently managing ComfyUI Core and Frontend releases.
- [ComfyUI-Labnana](https://github.com/exoticknight/ComfyUI-Labnana) - Custom nodes for the Labnana image generation API. (Paid)
- [FrameThrower](https://github.com/framethrower-ai/comfyui-framethrower) - Search a cinematography reference library of film stills by lighting, lens character, shot size, color, and mood, and load the result as an IMAGE node. (Paid)
- [BudgetPixel](https://github.com/budgetpixel-ai/comfyui-budgetpixel) - Hosted image, video, music, and sound-effect model nodes via BudgetPixel API. (Paid)
- [ComfyUI RigShare](https://github.com/xiaodoudou/ComfyUI-RigShare) - Multi-user team workspace for one ComfyUI server with accounts, shared folders, live co-editing, chat, and workflow history.
- [ComfyUI-PhobosStream](https://github.com/martianacademy/ComfyUI-PhobosStream) - Zero-VRAM diffusion streaming engine for massive 12B–20B+ video and image DiTs (Wan2.1 14B, FLUX.1 12B, HunyuanVideo 13B) on consumer 8GB GPUs and 16GB Macs.
- [ModelRunner Nodes](https://github.com/modelrunner/modelrunner-comfyui) - Hosted nodes for image, video, audio, and 3D AI models through one API key. (Paid)
- [HaryAI for ComfyUI](https://github.com/haryai-com/comfyui-haryai) - Hosted nodes for Seedance video, Seedream and Nano Banana images, and DeepSeek prompt assistance. (Paid)
- [Treza](https://github.com/treza-labs/treza-comfyui) - Veo 3.1, Kling, Seedance, and other video and image models as hosted nodes with upfront pricing and a configurable max cost. (Paid)
- [Comic Lettering](https://github.com/KazeKaze93/sd-comic-lettering) - Fills speech bubbles in generated images with text, captions, and sound effects using a visual editor.
- [Wiro AI](https://github.com/wiroai/Wiro-ComfyUI) - Hosted nodes for 1,000+ image, video, audio, 3D, and LLM models from the Wiro AI catalog with native IMAGE, VIDEO, and AUDIO outputs. (Paid)
- [ComfyUI-HappyWan](https://github.com/apimodels/ComfyUI-HappyWan) - Zero-dependency nodes for Alibaba HappyWan (Wan 4.0) 2–45s native-audio video, Last-Frame-Only reveals, 70-asset reference binding, and 1080p video editing. (Paid)
- [ComfyUI-Kling-4-5](https://github.com/apimodels/ComfyUI-Kling-4-5) - Zero-VRAM nodes (published on the Official ComfyUI Registry via `comfy node install comfyui-kling-4-5`) for Kuaishou Kling 4.5 3–45s 2D anime sakuga, 52K JSON scripts, and 14-day `draft_task_id` 480p-to-1080p frame-locked promotion. (Paid)
- [ModelPop AI Multimodal API Nodes](https://github.com/modelpop-ai/comfyui-modelpop) - MIT pay-as-you-go nodes (registered in ComfyUI Manager) for ByteDance Seedance 2.6, Kling 4.5 Preview, Sand AI Magi-2, Alibaba HappyWan, MiniMax-H3, Nano Banana 3, and Midjourney REST with `Idempotency-Key` retries. (Paid)
- [comfyless](https://github.com/byvfx/comfyless) - Adds a Local/Cloud GPU switch to ComfyUI (L40S, A100, H100 via Modal) with automatic custom-node mirroring, direct Hugging Face/Civitai cloud model downloads, starter packs, partner-node support, and spend tracking. (Freemium)
- [ComfyUI-ModSignal-Guard](https://github.com/modsignal-dev/ComfyUI-ModSignal-Guard) - MIT zero-bloat pre-generation (prompt + up to 6 reference images) and batch-aware post-generation 50-signal content safety guard nodes, published on the [Comfy Registry](https://registry.comfy.org/publishers/modsignal/nodes/comfyui-modsignal-guard) and registered in ComfyUI Manager. (Freemium)

## Workflows

- [MiniMax H3 on One RTX 3090](https://github.com/yanbangqing-beep/h3-3090-bench) - API-format MiniMax H3 workflows (FL2VA / Ref2VA, 2-step Spark vs 8-step dense) with 27 benchmark runs, `nvidia-smi` peak memory, and raw logs on a single 24GB RTX 3090.
- [ComfyUI Workflow Inspector](https://github.com/william08190/comfyui-workflow-inspector) - Browser-only workflow JSON diagnostics for output nodes, preview branches, duration/FPS fields, prompts, seeds, workflow diffs, and repair briefs.
- [FramesField ComfyUI API Graphs & VRAM Fit Checker](https://github.com/imtiazrayhan/framesfield-library/tree/main/comfyui) - Verified Apache 2.0 and open-weight ComfyUI API JSON workflows (Wan 2.2 I2V, LTX-2, FLUX) with guaranteed terminal output nodes, paired with a browser-local [GPU & VRAM Fit Checker](https://framesfield.com/tools/vram-calculator).

## Projects Using ComfyUI

- [AI Media Studio](https://github.com/HARSH-THAKAR/ai-media-studio) - Local topic-to-video pipeline driving a ComfyUI workflow for per-scene images, narration, subtitles, and rendering.
- [AIVideoAdherenceGate](https://github.com/madebysaira/AIVideoAdherenceGate) - Offline post-render semantic and motion health gate for AI video outputs (motion, morph-drift, lip-sync) before delivery.
- [ComfyUI Portable Launcher](https://github.com/Martlet-Tech/ComfyUI-portable-launcher) - Windows desktop launcher for managing multiple ComfyUI portable instances with independent ports, directories, and proxied one-click updates.
- [Sketchbook Style](https://github.com/Keith-CY/sketchbook-style) - Agent skill for Claude Code and other coding agents that renders objects as black-ink industrial-design sketchbook pages with Qwen-Image 2.1 on ComfyUI.
- [ComfyUI Model Manager](https://github.com/Gogotony/ComfyUI_Model_Manager) - Scans official workflow templates, checks missing models, and downloads them with 16-thread aria2 without launching ComfyUI.
- [Asset Forge](https://github.com/Noamcelermajer/comfyui-text-to-3d-mcp) - MCP server and agent skill that generates low-poly 3D game assets (`.glb`, PBR textures) through ComfyUI with mesh checks and preview renders.
- [Marea](https://github.com/indecenti/marea) - Windows utility that replaces verified ComfyUI model files with 0-byte placeholders and restores them with SHA-256 verification on load, with `.ckpt`/`.pt` safety checks.
- [open-koma](https://github.com/jjjjjjjjnnjnn/open-koma) - Apache-2.0 offline-testable video director harness compiling one-line briefs into `UnetLoaderGGUFDynamicVRAM` ComfyUI graphs, 3-stage 8GB offload plans, `1.3-2.2s <|cutoff|>` sub-shots, and `Real-CUGAN`/`SeedVR2` 4K upscaling workflows.

## Contributing

Contributions are welcome! Read the [contribution guidelines](contributing.md) first.

## Footnotes

Items without a pricing label are free and open source. `(Freemium)` indicates a free tier or open core with optional paid plans or credits, and `(Paid)` indicates paid software, APIs, or hosted services.
