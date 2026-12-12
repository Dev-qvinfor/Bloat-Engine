# Bloat Engine

Bloat Engine is a local AI workspace for Windows, built for PCs with limited RAM. Run models offline, chat with project files, review proposed edits, and preview generated HTML in the app.

## Download

[**Download Bloat Engine v1.0.0 for Windows**](https://github.com/Dev-qvinfor/Bloat-Engine/releases/download/v1.0.0/Bloat-Engine-Windows-x64-1.0.0-setup.exe)

**Windows 11 x64 · CPU + Vulkan · 10.7 MiB**

Microsoft Edge WebView2 is required. The installer is unsigned, so Windows may show a warning. Model weights are downloaded separately.

**Installer SHA-256**

`1368ec25b9c3aa5cb7ca5869051a4cd45b12d2c7e0d2e2826756d41b232fb5f8`

## Features

- **Local chat** with saved conversations and adjustable context and generation settings.
- **Project workspace** where the model can read files and propose edits. Review the before-and-after diff and approve the change before it’s saved.
- **Code editor and inline HTML preview** for working with generated code inside the app. You can also ask Bloat to check a saved page on localhost after approving an edit.
- **Project terminal** with command approval. Approved commands run with your Windows user permissions.
- **Sequential and parallel agents.** Use `/agents` to split work. Agents can run one at a time to conserve memory, or in parallel when enabled in Settings.
- **Parallel chats.** One chat generates at a time by default. Set your preferred concurrency limit in Settings.
- **CPU and Vulkan inference** with automatic CPU fallback when GPU offload is unavailable.

## Performance on an 8 GB laptop

These are developer-observed CPU generation speeds on one laptop. Results vary with the hardware, model file, context length, and available memory.

| Model | Observed generation speed |
| --- | ---: |
| Qwen2.5 0.5B | 35+ tokens/s |
| Llama 3.2 1B | 25+ tokens/s |
| Qwen3 1.7B | 20+ tokens/s |
| Qwen3 4B | 8+ tokens/s |
| Gemma 3 4B | 10 tokens/s |
| Gemma 4 E4B | 8 tokens/s |

Bloat can stream weights from SSD when a model exceeds available RAM. A 10B+ parameter model loaded and generated tokens on the test laptop. Decode speed depends heavily on how much of the model stays in RAM, and models that rely on SSD streaming can run much slower.

## Quick start

1. Install Bloat Engine and open it from the Start menu.
2. Open the model library, select **Import**, and choose a supported model. A small Q4 GGUF is a good starting point on a low-RAM laptop.
3. Select the model and start a chat. To work with files, open **Workspace** and connect a project folder.

Bloat Engine supports selected dense GGUF models, including Qwen, Llama, and Gemma. Supported SafeTensors models require their matching configuration and tokenizer files.

## Contribute model architecture support

Want to run a model architecture that Bloat Engine doesn’t support yet? Use the [Bloat Engine SDK](https://github.com/Dev-qvinfor/Bloat-Engine-SDK) to create and validate an architecture profile, then submit it for review. Architectures that introduce new operators or model layouts may also require engine changes.

## Report a bug

Open a GitHub issue with your Windows version, CPU, GPU, RAM, model filename, and steps to reproduce the problem. Reports about first-time installation, upgrades, and Vulkan fallback are especially helpful.
