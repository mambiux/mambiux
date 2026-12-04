# Armando Occelli

**I make AI run on real hardware, in real places.** From GPU kernels to field deployments to the
devices people actually hold. Based in the Netherlands · [occelli.nl](https://occelli.nl)

---

## 📘 Guides

### [LLAMA.CPP-ROCm](https://github.com/mambiux/LLAMA.CPP-ROCm) &nbsp; [![stars](https://img.shields.io/github/stars/mambiux/LLAMA.CPP-ROCm?style=flat&color=00e8fc)](https://github.com/mambiux/LLAMA.CPP-ROCm/stargazers)
Step-by-step guide to running llama.cpp on AMD Ryzen APUs with ROCm: driver setup, build flags and
performance tuning for local LLM inference.

### [P104 / Pascal inference guide](https://github.com/mambiux/p104-coding-agent-inference) &nbsp; [![stars](https://img.shields.io/github/stars/mambiux/p104-coding-agent-inference?style=flat&color=00e8fc)](https://github.com/mambiux/p104-coding-agent-inference/stargazers)
Running a 27B ternary coding model on a €30 Pascal mining card (NVIDIA P104-100, 2016): a one-command
install, the patched kernels, serving recipe and verification. 2.6× faster than stock, 42 tok/s on code.

![before/after](https://raw.githubusercontent.com/mambiux/p104-coding-agent-inference/main/docs/before-after.svg)

### [Awesome-HPT520](https://github.com/mambiux/Awesome-HPT520)
Turning a 6 W HP t520 thin client into a battery-powered x86 cyberdeck.

---

### 🤖 Robotics & embodied AI
- **Phones as the body of an assistant.** Rooted Android phones as ears, voice and face for a model
  running elsewhere, plus a round ESP32 display that streams live agent status.
- [LUMINA-TFT](https://github.com/mambiux/LUMINA-TFT): Arduino TFT status display for an AI rack.

### 🔍 Reverse engineering
- **Camera revived on open firmware.** An abandoned HiSilicon IP camera brought back on OpenIPC by
  tracing the sensor-enable GPIO through a pinmux register.
- **Biometric driver port.** A vendor GPLv2 palm-vein scanner driver ported to Linux 6.14, with DKMS.
- **Bricked switch recovery.** A dead 48-port 10G switch revived with a board-level resistor mod.

### 💻 Programming
- **Self-hosted AI platform.** My own distributed inference setup: model routing, a voice pipeline
  and agent memory, running on hardware I own.

`Python` · `C / C++` · `CUDA` · `llama.cpp` · `Rust` · `Linux` · `Android` · `ESP32 / Arduino` ·
`Mesh networking` · `UART & U-Boot` · `3D printing & CAD`
