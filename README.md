# Bloat Engine v1.1.0 — Local AI, Connected.

Bloat Engine v1.1.0 introduces Mixture-of-Experts support, improved autonomous agents, VS Code integration, a refined interface and **Bloat Connect**, bringing desktop and mobile inference together.

Built for everyday hardware, Bloat Engine continues to push the limits of local AI while keeping memory consumption, installation size and unnecessary overhead to a minimum.

## What's new in v1.1.0

### Mixture-of-Experts (MoE) Support

Run larger supported MoE models on hardware with limited physical memory through intelligent expert management and adaptive weight streaming.

- Dynamic expert memory allocation.
- Frequently used expert retention.
- Predictive expert prefetching.
- Asynchronous SSD reads.
- Prioritized loading of confirmed experts.
- Adaptive memory management under system pressure.

In our testing, **Qwen3 30B-A3B achieved up to 2.5 tokens per second on an 8 GB RAM laptop without a dedicated GPU.**

Performance varies depending on model quantization, available memory, storage speed and processor capabilities.

### Introducing Bloat Connect

**Your PC is your cloud.**

Bloat Connect allows you to access models available on your desktop directly from Bloat Engine Mobile. Run larger models using your computer's hardware while interacting with them from your phone.

Simply scan a QR code and connect.

- QR-based device pairing.
- Encrypted local communication.
- Automatic reconnection on the same network.
- Persistent paired devices across restarts.
- Multiple connected device support.
- Remote desktop model discovery.
- Select which desktop models appear in your mobile chat selector.
- Remove paired devices at any time.
- No external inference server or cloud subscription required.

Your computer handles inference while your phone provides the interface. Model weights remain on your computer, eliminating the need to download large models onto your mobile device.

Bloat Connect currently operates over a shared private local network.

### Improved Autonomous Agents

Bloat Engine's agent runtime has been refined to make multi-step coding tasks more reliable across supported model architectures.

- Improved tool-call recognition and recovery.
- Better handling of malformed tool calls.
- Reduced repetitive tool execution.
- Improved continuation after file approval.
- More reliable context compaction during extended tasks.
- Better coordination and information sharing between agents.
- Improved workspace file discovery and patch matching.
- Live agent activity tracking.

Agents can inspect projects, read files, propose changes, execute approved terminal commands and check locally hosted applications.

### Multi-Agent Workflows

Break complex tasks into specialized responsibilities with up to **10 agents**.

Agents can work together on code analysis, implementation, debugging, testing and review while sharing relevant findings.

| Command | Function |
|---|---|
| `/agents auto` | Allow the model to plan and distribute tasks automatically. |
| `/agents 3` | Enable three collaborating agents. |
| `/drop` | Release active agents and return to normal operation. |
| `/compact` | Compact the current conversation context. |

Sequential execution helps conserve memory on lower-end devices, while configurable parallel execution allows more powerful computers to handle multiple workloads simultaneously.

### VS Code Integration

Bring local AI directly into your development environment through the Bloat Engine VS Code extension.

- Work with selected code.
- Request code fixes and improvements.
- Generate changes using locally hosted models.
- Keep the connection enabled across application restarts.
- Automatically refresh connection credentials.

Use your own hardware and models without relying on an external inference API.

### Smarter Memory Management

Bloat Engine dynamically adjusts how model weights are managed according to available system resources.

- Adaptive RAM residency.
- SSD-backed weight streaming.
- Memory-mapped model loading.
- Automatic CPU instruction selection.
- Hardware-aware GPU offloading.
- Memory pressure safeguards.
- Improved handling of models larger than available physical RAM.

These optimizations allow supported larger models to run on memory-constrained systems, although generation speed depends on how much of the model can remain resident in memory.

### Refined Workspace and Coding Experience

- Dedicated Chat and Workspace modes.
- Editable code panels with syntax highlighting.
- Interactive inline HTML previews.
- File creation and editing with approval.
- Before-and-after change reviews.
- Integrated terminal with permission controls.
- Localhost browser checks.
- Persistent project connections.
- Improved document attachments.
- Configurable parallel chat sessions.

### Interface and Usability Improvements

A more mature, minimal interface designed for extended use.

- Refined charcoal dark theme.
- Softer, warmer light theme.
- Improved typography, spacing and controls.
- Redesigned generation settings.
- Live context usage breakdown.
- Improved prompt queue management.
- Pause and resume generation.
- Editable previous prompts.
- Background execution and system tray shortcuts.
- Native Windows notifications for completed tasks and pending approvals.

## Real-world performance

Observed CPU inference performance on an **8 GB RAM laptop without a dedicated GPU**.

| Model | Observed generation speed |
|---|---:|
| Qwen2.5 0.5B | 35+ tok/s |
| Llama 3.2 1B | 25+ tok/s |
| Qwen3 1.7B | 20+ tok/s |
| Qwen3 4B | 8–10 tok/s |
| Gemma 3 4B | 9–10 tok/s |
| Gemma 4 E4B | 4–8 tok/s |
| Qwen3 30B-A3B MoE | Up to 2.5 tok/s |

These are observed results from individual device tests. Actual performance varies with hardware, quantization, context length, available memory and background workloads.

## Bloat Engine Mobile v1.0.0

Alongside this update, we're introducing **Bloat Engine Mobile for Android**.

Run supported AI models directly on your phone or connect to your desktop through Bloat Connect when you need access to larger models.

- On-device CPU inference.
- ARM64-optimized execution.
- Local model management.
- Chat and workspace functionality.
- Code generation and file editing.
- Inline code previews.
- Bloat Connect integration.
- Lightweight, desktop-inspired interface.

One ecosystem. Two devices. Your hardware.

## Developer SDK

Want to use your favorite model architecture?

The **Bloat Engine SDK** allows developers to contribute additional architecture support and help expand the ecosystem.

[Explore the Bloat Engine SDK](https://github.com/Dev-qvinfor/Bloat-Engine-SDK)

## Downloads

| Platform | Version | Package size |
|---|---|---:|
| Windows x64 — CPU + Vulkan | v1.1.0 | 10.6 MB |
| Android ARM64 | v1.0.0 | 12.9 MB |

[Download Bloat Engine](https://github.com/Dev-qvinfor/Bloat-Engine/releases)

Model weights are downloaded separately. The current Windows installer is unsigned, and the Android APK uses a development signing certificate.

---

**Bloat Engine — Everything except the bloat.**

Developed by Qvinfor.
