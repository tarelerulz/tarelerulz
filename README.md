# Tarel

I tune speech models to run offline on small hardware: a Raspberry Pi 400, an Android phone and a Pico.

## Highlights

- **[oido](https://github.com/tarelerulz/oido)**: offline speech-to-text with a tuned Pi 400 build. It also runs on the Pi's GPU, level with the CPU on a 10 s clip. [How it got there](https://github.com/tarelerulz/gpu-port-kit/blob/main/OIDO_GPU_STORY.md).
- **[oido-streaming](https://github.com/tarelerulz/oido-streaming)**: the live streaming dictation code for oido on the Pi 400 GPU (chunked encoder on the GPU, VAD with a 5 s pre-roll).
- **[gpu-port-kit](https://github.com/tarelerulz/gpu-port-kit)**: tools, layout tests and measured results for porting models to the Pi 4/400 GPU (Vulkan, V3D), including a hand-written QPU matmul.
- **[pi-gpu-asr4all](https://github.com/tarelerulz/pi-gpu-asr4all)**: asr4all-m speech-to-text on the Pi GPU with hand-written shaders.
- **[pi400-ai-notes](https://github.com/tarelerulz/pi400-ai-notes)**: measured results for speech-to-text, text-to-speech and small LLMs on a Pi 400.
- **[pi-wake-word](https://github.com/tarelerulz/pi-wake-word)**: train a tiny wake-word model on your own voice on a Pi.
- **[pi-code](https://github.com/tarelerulz/pi-code)**: a small dependency-free agent CLI for a local llama.cpp server.
- **[pico-experiments](https://github.com/tarelerulz/pico-experiments)** and **[universal_build_pico](https://github.com/tarelerulz/universal_build_pico)**: RP2040 experiments, including llama2.c stories260K on the Pico.

## Contributions

- **[audio.cpp](https://github.com/0xShug0/audio.cpp)** (upstream): two merged pull requests for the sanotts TTS engine, an opt-in ARM NEON CPU decoder ([#860](https://github.com/0xShug0/audio.cpp/pull/860)) and word timestamps with that decoder ([#1221](https://github.com/0xShug0/audio.cpp/pull/1221)).
