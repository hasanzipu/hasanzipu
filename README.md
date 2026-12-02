## Hi, I'm Hasan Zipu.

I'm into **AI and LLM research**: how language and vision models can understand long, messy, real-world video, and how to run them well on ordinary hardware.

### What I'm building: Sling

**Sling** turns hours-long livestreams into short, ready-to-post vertical clips, **fully on-device**. No paid APIs, no cloud. It runs on a laptop with a 6 GB GPU.

- **Speech → text:** word-level transcription with [faster-whisper](https://github.com/SYSTRAN/faster-whisper), used for captions and timing.
- **LLM as editor:** a local model (Qwen 3.5 through [Ollama](https://ollama.com)) reads the transcript, picks the moments worth clipping, scores them and writes titles, under tight memory limits.
- **Computer vision:** finds the streamer's webcam box in any stream layout (edge lines, motion and face detection with YuNet / OpenCV), tested across many streamers with very different setups.
- **Video pipeline:** ffmpeg graphs for a dozen layouts, burnt-in word-by-word captions, hook teasers, smooth zooms and loudness levelling.
- **Product:** a local web dashboard to queue streams, review clips and re-make them.

Built on top of the open-source [Chopify](https://github.com/mehbul/chopify) and heavily extended. The code is private for now.

### Interests
`LLMs` · `multimodal / video understanding` · `on-device inference` · `evaluation` · `computer vision`

### Tools
Python · Ollama · faster-whisper · OpenCV · NumPy · ffmpeg · JavaScript · Git

---
📫 Open to roles and collaborations in AI / ML research and engineering.
