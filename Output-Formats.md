# Output Formats

transcriber can give you the result in four formats.

## Plain text

Just the words, nothing else.

```rust
let text = transcript.text();
// "Hello world. How are you?"
```

## SRT (SubRip)

The most common subtitle format. Works with VLC, Premiere, DaVinci Resolve, etc.

```rust
let srt = transcript.to_srt();
```

```
1
00:00:00,000 --> 00:00:02,500
Hello world.

2
00:00:03,000 --> 00:00:05,500
How are you?
```

## WebVTT

Used on the web (`<track>` element in HTML5 video). Similar to SRT but with a period instead of comma in timestamps.

```rust
let vtt = transcript.to_vtt();
```

```
WEBVTT

00:00:00.000 --> 00:00:02.500
Hello world.

00:00:03.000 --> 00:00:05.500
How are you?
```

## JSON

Full structured data — segments, word-level timestamps (if enabled), confidence scores, metadata.

```rust
let json = transcript.to_json_pretty()?;
```

```json
{
  "segments": [
    {
      "start": 0.0,
      "end": 2.5,
      "text": "Hello world.",
      "speaker_turn": false,
      "no_speech_probability": 0.1,
      "words": [
        { "text": "Hello", "start": 0.0, "end": 1.0, "probability": 0.95 },
        { "text": "world.", "start": 1.0, "end": 2.5, "probability": 0.90 }
      ]
    }
  ],
  "language": "en",
  "duration": 5.5,
  "model": "large-v3",
  "source_url": "https://youtube.com/watch?v=...",
  "source_title": "My Video"
}
```

Word-level timestamps and probabilities are included when you set `.word_timestamps(true)` in options. Otherwise the `words` field is `null`.

## CLI

```sh
transcriber-cli file.mp3 --format text    # default
transcriber-cli file.mp3 --format srt
transcriber-cli file.mp3 --format vtt
transcriber-cli file.mp3 --format json
```
