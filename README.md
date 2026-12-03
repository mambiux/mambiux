# Armando Occelli

**I make AI run on real hardware, in real places.** From GPU kernels to field deployments to the
devices people actually hold. Based in the Netherlands · [occelli.nl](https://occelli.nl)

Open to **forward-deployed** and **hardware + AI** engineering roles.

---

### ⚡ [p104-coding-agent-inference](https://github.com/mambiux/p104-coding-agent-inference)
A 27B ternary coding model, **2.6× faster on a €30 mining GPU from 2016**: 42 tok/s on code,
48k context, 128 W, with logits verified within 3.6e-4 KL of the reference. Custom CUDA kernels,
a one-command install, and every dead end written down.

![before/after](https://raw.githubusercontent.com/mambiux/p104-coding-agent-inference/main/docs/before-after.svg)

### What I build
- **Self-hosted multi-site AI network.** About 20 nodes across NL, the US and Mexico on mixed Tesla
  P40/P4/P100, RTX 3060 and Instinct MI50 GPUs: model routing, a voice pipeline and agent memory,
  including nodes I can only reach over the network. *Write-up in progress.*
- **Phones as the body of an assistant.** Rooted Android phones as ears, voice and face for a model
  running elsewhere, plus an ESP32 round display streaming live agent status. *Write-up in progress.*
- **Hardware bring-up.** A HiSilicon camera revived on OpenIPC after tracing its sensor-enable GPIO
  through a pinmux register, a palm-vein driver ported to kernel 6.14, and a dead switch fixed with
  a resistor mod.

### Also here
- [LLAMA.CPP-ROCm](https://github.com/mambiux/LLAMA.CPP-ROCm): llama.cpp on AMD APUs with ROCm
- [LUMINA-TFT](https://github.com/mambiux/LUMINA-TFT): Arduino TFT status display for an AI rack
- [Awesome-HPT520](https://github.com/mambiux/Awesome-HPT520): a 6 W thin client turned x86 cyberdeck

`Python` · `C / C++` · `CUDA` · `llama.cpp` · `Rust` · `Linux` · `Android` · `ESP32 / Arduino` ·
`WireGuard / Tailscale` · `UART & U-Boot` · `3D printing & CAD`
