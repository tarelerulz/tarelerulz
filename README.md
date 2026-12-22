# Tarel

**[All speed and accuracy numbers, every build, on one page](https://github.com/tarelerulz/SpeechVoice/blob/main/SPEED.md)**

I tune speech models to run offline on small hardware: a Raspberry Pi 400, an Android phone and a Pico.

## Highlights

- **[oido](https://github.com/tarelerulz/oido)**: offline speech-to-text with a tuned Pi 400 build. It also runs on the Pi's GPU, which is slower than the CPU (463 ms against 323 ms on a 10 s clip) but leaves the CPU mostly free. [How it got there](https://github.com/tarelerulz/gpu-port-kit/blob/main/OIDO_GPU_STORY.md).
- **[oido-streaming](https://github.com/tarelerulz/oido-streaming)**: the live streaming dictation code for oido on the Pi 400 GPU (chunked encoder on the GPU, VAD with a 5 s pre-roll).
- **[gpu-port-kit](https://github.com/tarelerulz/gpu-port-kit)**: tools, layout tests and measured results for porting models to the Pi 4/400 GPU (Vulkan, V3D), including a hand-written QPU matmul.
- **[pi-gpu-asr4all](https://github.com/tarelerulz/pi-gpu-asr4all)**: asr4all-m speech-to-text on the Pi GPU with hand-written shaders.
- **[hn-fast](https://github.com/tarelerulz/hn-fast)**: a fast CPU build of the sanoTTS heart-nano voice for the Pi 4/400.
- **[tts-bench](https://github.com/tarelerulz/tts-bench)**: a repeatable speed test for command-line text-to-speech engines.
- **[heart-tts](https://github.com/tarelerulz/heart-tts)**: a Read Aloud window and command for the Raspberry Pi.
- **[oido-dictate-deb](https://github.com/tarelerulz/oido-dictate-deb)**: Debian packages for offline dictation on Raspberry Pi OS.
- **[pi400-ai-notes](https://github.com/tarelerulz/pi400-ai-notes)**: measured results for speech-to-text, text-to-speech and small LLMs on a Pi 400.
- **[pi-wake-word](https://github.com/tarelerulz/pi-wake-word)**: train a tiny wake-word model on your own voice on a Pi.
- **[pi-code](https://github.com/tarelerulz/pi-code)**: a small dependency-free agent CLI for a local llama.cpp server.
- **[pico-experiments](https://github.com/tarelerulz/pico-experiments)** and **[universal_build_pico](https://github.com/tarelerulz/universal_build_pico)**: RP2040 experiments, including llama2.c stories260K on the Pico.

## Speed on a PC (Intel Core i5-2500)

| | FreeBSD | Windows 10 |
|---|---:|---:|
| Oido, 11 s of speech to text | 138 ms | 141 ms |
| Heart Nano | 41 ms (6.9 s of audio) | 139 ms (different test) |

[All speed numbers and how they were measured](https://github.com/tarelerulz/SpeechVoice/blob/main/SPEED.md).

## Contributions

**[audio.cpp](https://github.com/0xShug0/audio.cpp)** (upstream): 9 merged pull requests.

- ARM speed-ups for the sanoTTS voices: [#860](https://github.com/0xShug0/audio.cpp/pull/860), [#1394](https://github.com/0xShug0/audio.cpp/pull/1394), [#1421](https://github.com/0xShug0/audio.cpp/pull/1421), [#1428](https://github.com/0xShug0/audio.cpp/pull/1428)
- Word timestamps and contraction pronunciation in sanoTTS: [#1221](https://github.com/0xShug0/audio.cpp/pull/1221), [#1417](https://github.com/0xShug0/audio.cpp/pull/1417)
- Faster long-text speech and WAV saving: [#1426](https://github.com/0xShug0/audio.cpp/pull/1426), [#1427](https://github.com/0xShug0/audio.cpp/pull/1427), [#1436](https://github.com/0xShug0/audio.cpp/pull/1436)
- Open: a NeMo Conformer-CTC speech-to-text model port, [#1474](https://github.com/0xShug0/audio.cpp/pull/1474)
