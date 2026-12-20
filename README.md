# Hi, I'm liu56646

**Android systems · virtualization · security tooling**

I build open-source tools for Android — from full-system virtualization to security hardening and developer productivity.

## Projects I'm building

### [Youlong Sandbox (游龙沙箱)](https://github.com/liu56646/youlongsx)

A QEMU-based Android-in-Android virtualization sandbox. It runs a complete AOSP guest system on an Android phone using pure TCG software emulation — no root required.

- The guest runs its own kernel, SurfaceFlinger and HAL, providing system-level isolation instead of app-level hooking
- Display output, touch input injection, multi-instance management and snapshot quickboot (v0.2.0)
- Stack: Kotlin · C/JNI · QEMU · AOSP · GPL-2.0-only
- [Source code](https://github.com/liu56646/youlongsx) · [Releases & downloads](https://github.com/liu56646/youlong-sandbox)

### [Youlong Security Shield (游龙安全护盾)](https://github.com/iill392/youlong-security)

An open-source Android security and app risk governance tool. I contribute as a collaborator, focusing on security hardening:

- Fixed unauthenticated privilege escalation and forged authorization results in the Shizuku compatibility layer
- Prevented PID reuse in sentinel liveness detection with `starttime`, and hardened native targets

### [llmboot](https://github.com/liu56646/locallm)

A one-command CLI for local LLMs: detects hardware, downloads models, runs llama-cpp-python and exposes an OpenAI-compatible API.

`Python` · `FastAPI` · `llama-cpp-python`

## Smaller projects and experiments

- [mochilib](https://github.com/liu56646/Mochi_package) — math, string and list helpers for the Mochi language
- [Ollama Chat Mod](https://github.com/liu56646/mod) — chat with Ollama models in Minecraft Forge 1.20.1 via `/ai`
- [securechat-server](https://github.com/liu56646/securechat-server) — Express + WebSocket prototype for device registration and discovery

---

<sub>Always learning. Open to collaboration on Android virtualization, systems security and developer tooling.</sub>
