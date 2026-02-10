# Architecture

How transcriber works under the hood.

## Pipeline

When you call `transcriber::transcribe(url)`, here's what happens:

```
1. Download      yt-dlp grabs the best audio stream, saves as WAV
                  (skipped for local files)

2. Decode        ffmpeg converts any format to raw PCM
                  16-bit signed little-endian

3. Resample      ffmpeg resamples to 16kHz mono
                  (whisper.cpp only accepts 16kHz mono float32)

4. Process       Optional: DC offset removal, normalization, silence trim
                  (all off by default)

5. Model         Check ~/.cache/transcriber/models/ for the GGML file
                  Download from HuggingFace if missing

6. Transcribe    whisper.cpp processes the audio
                  Returns segments with timestamps

7. Format        Convert segments to text/SRT/VTT/JSON
```

## Crate structure

```
transcriber/              core library
├── lib.rs                public API (transcribe, transcribe_file)
├── download.rs           yt-dlp subprocess, URL validation, path safety
├── audio.rs              ffmpeg decode + optional processing
├── model.rs              model download + caching from HuggingFace
├── transcribe.rs         whisper-rs integration
├── config.rs             TranscribeOptions, Model, Language, AudioProcessing
├── types.rs              Transcript, Segment, Word + output formatters
└── error.rs              error types

transcriber-cli/          CLI binary
└── main.rs               clap argument parsing, wires everything together

transcriber-py/           Python bindings (PyO3, not yet implemented)
└── lib.rs                stub
```

## Why ffmpeg instead of pure Rust?

Earlier versions used symphonia (pure Rust audio decoder) + rubato (resampler). The switch to ffmpeg happened because:

- ffmpeg handles every format out there, including edge cases
- One subprocess call does decode + resample + channel mix in a single pass
- It's what the proven WhisperX/whisper.cpp pipelines use
- symphonia doesn't support some container formats (webm, some AAC variants)

The tradeoff is an external dependency, but ffmpeg is installed on almost every system that would run a transcription tool.

## Temp files and cleanup

URL downloads create temp files in `$TMPDIR/transcriber/`. These are cleaned up automatically via an RAII guard — even if transcription fails or panics, the temp file gets deleted when the guard is dropped.

## Security

- URLs are validated to start with `http://` or `https://` before being passed to yt-dlp
- yt-dlp is called with `--no-exec` to prevent post-processing command execution
- Downloaded file paths are validated to be inside the output directory (prevents path traversal)
- Arguments are passed via `.arg()`, never through shell expansion
