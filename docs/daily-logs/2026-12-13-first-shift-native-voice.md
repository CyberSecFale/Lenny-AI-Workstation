# First Shift — Native AI Voice Recovery and Linux Administration

**Work date: December 13, 2026 · Central Time**  
**Project owner and technical implementer: Bobby Falero · FALE Network Solutions**  
**Status: Native Kokoro speech synthesis and playback validated; experimental container stopped.**

## Session overview

I began this shift by exploring eza as a modern Linux directory-listing utility. That exercise developed into a review of my earlier AI voice work, dependency recovery, and a controlled GPU-container test. I performed the terminal work on my Ubuntu workstation, reviewed the results, and personally evaluated the generated speech. I use AI-JAKK as a research, troubleshooting and documentation assistant. First Shift is a session label, not a timesheet.

## Linux administration and configuration

I installed eza 0.23.4 with Git support from Ubuntu's package repositories, backed up my Bash configuration, reorganized my aliases, and ran a syntax check before sourcing the file. I preserved traditional Linux commands and existing LM Studio integration. I exercised detailed listings, hidden-file listings, directory trees, modification-date sorting and size sorting. Git status inside a repository and remaining shortcuts were not functionally tested.

During directory inspection, I found a discrepancy between the JAK speech alias and the actual script location. I verified that the original target was not a regular file and that the script in JAK/scripts existed and was executable. I corrected the alias and validated Bash and script syntax. I did not test the corrected alias itself end to end; today's successful speech test used a direct HTTP request.

I also identified rotated kernel and system logs of approximately 500 MB and 504 MB respectively. Their cause remains undetermined; I did not delete or alter them.

## Recovering earlier voice research

My earlier work this year provided a 418-line Python conversational pipeline, JAK shell scripts, project documentation, Piper voice assets and a Faster-Whisper model cache. I reviewed these rather than starting from scratch.

My diagnostics showed that the original virtual environment recorded Python 3.12.3, but its interpreter resolved to Python 3.14.4. Imports of NumPy, SoundDevice, SoundFile, Faster-Whisper, OpenAI and CTranslate2 all failed. I recovered the original package-version inventory from Python 3.12 metadata, including Faster-Whisper 1.2.1, CTranslate2 4.7.1 and NumPy 2.4.4. Package integrity remains unverified. I preserved the old environment and source code.

I identified a hardcoded LAN endpoint, an audio-device index and a 48 kHz recording array passed directly to transcription without visible resampling. I have not yet measured their runtime effects. The local LM Studio model-list endpoint responded and advertised Meta Llama 3.1 8B Instruct among six model identifiers. PipeWire, its PulseAudio compatibility service and WirePlumber were active; the Yeti GX was detected as the default microphone. Native microphone capture and transcription remain pending.

## Controlled native Kokoro test

I found an existing Kokoro FastAPI GPU image in my local Docker inventory, but no corresponding container and no working API listener. I created an isolated test container using the existing image, disabled automatic restart, and published port 8880 on loopback only. I did not modify Open WebUI or the system Python environment.

The container reported existing valid model files, CUDA availability and 67 loaded voice packs. I verified the OpenAPI and voice-list endpoints, then submitted a speech request using af_bella, speed 0.94, WAV output and non-streaming mode. The speech endpoint returned HTTP 200. I confirmed the generated file was 16-bit PCM, mono, 24 kHz WAV (569k displayed), and played it directly using aplay.

This demonstrated browser-independent speech synthesis and playback. It did not demonstrate native two-way conversation or fully offline operation.

| GPU snapshot | Total used VRAM | Kokoro-associated process | LM Studio inference process |
|---|---:|---:|---:|
| Baseline | 7,842 MiB | Not present | 5,806 MiB |
| Container startup | 8,710 MiB | 908 MiB | 5,806 MiB |
| After speech test | 9,038 MiB | 1,158 MiB | 5,806 MiB |

Total reported VRAM was 16,376 MiB and temperature was 44°C at all three snapshots. These are snapshots, not peak utilization or latency benchmarks.

## My listening assessment

I was delighted with the enunciation, clarity and spacing between words. Compared with my earlier robotic voice experiments, this was a substantial subjective improvement. I also found this native Bella output more pleasing than the Bella voice I had recently configured through Open WebUI. I have not established the cause of that difference; a controlled comparison of model implementations, speed and playback paths is future work.

## Closeout and next steps

I intentionally stopped the test container and verified it remained available in an Exited (143) state. The original Python application and environment remain preserved.

My next objective is to build an independently managed Python runtime, validate microphone capture and Faster-Whisper, and integrate the tested Kokoro service with local model conversations. I am also exploring a portable, private-first AI assistant that could work online and offline on supported hardware, with an independent runtime and persistent user-controlled identity. A bootable external-drive environment, accessibility applications and potential commercial use are research directions, not completed products.

## References and evidence

- [Original JAK voice research](../../JAK/README.md)
- [eza upstream project](https://github.com/eza-community/eza)
- [Kokoro FastAPI upstream project](https://github.com/remsky/Kokoro-FastAPI)
- [Faster-Whisper upstream project](https://github.com/SYSTRAN/faster-whisper)

I retained the terminal transcripts and my listening observations as evidence. Public documentation omits private network details, credentials, client information and raw infrastructure inventories.

*Hands-on implementation, testing, research direction and listening assessment: Bobby Falero. AI-JAKK assisted research, diagnostic guidance and documentation.*
