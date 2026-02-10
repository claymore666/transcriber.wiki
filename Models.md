# Models

Whisper comes in several sizes. Bigger models are more accurate but slower and use more memory.

| Model | Size | VRAM | Good for |
|-------|------|------|----------|
| `tiny` | 75 MB | ~1 GB | Quick testing, throwaway transcripts |
| `tiny.en` | 75 MB | ~1 GB | Same, English only (slightly better for English) |
| `base` | 142 MB | ~1 GB | Drafts, real-time-ish on CPU |
| `base.en` | 142 MB | ~1 GB | Same, English only |
| `small` | 466 MB | ~2 GB | Decent quality, still fast |
| `small.en` | 466 MB | ~2 GB | Same, English only |
| `medium` | 1.5 GB | ~5 GB | Good quality, reasonable speed on GPU |
| `medium.en` | 1.5 GB | ~5 GB | Same, English only |
| `large-v2` | 2.9 GB | ~10 GB | High quality |
| `large-v3` | 2.9 GB | ~10 GB | Best quality (default) |
| `large-v3-turbo` | ~1.6 GB | ~6 GB | Near large-v3 quality, much faster |

## Which one should I use?

**If you have a GPU**: start with `large-v3`. It's the default for a reason. If you need faster turnaround and can accept a tiny quality drop, try `large-v3-turbo`.

**If you're on CPU only**: `small` or `base` are practical. `medium` works but you'll be waiting a while. `large-v3` on CPU is painful for anything longer than a minute or two.

**English-only (`.en`) models**: slightly better for English than their multilingual counterparts at the same size. Won't work for other languages.

## Custom models

If you have your own fine-tuned GGML model:

```rust
use std::path::PathBuf;
use transcriber::{TranscribeOptions, Model};

let opts = TranscribeOptions::new()
    .model(Model::Custom(PathBuf::from("/path/to/my-model.ggml")));
```

## Where models are stored

Models are downloaded from HuggingFace on first use and cached at:
- Linux: `~/.cache/transcriber/models/`
- macOS: `~/Library/Caches/transcriber/models/`

You can override this:

```rust
let opts = TranscribeOptions::new()
    .cache_dir(PathBuf::from("/my/model/dir"));
```

Or with the CLI:

```sh
transcriber-cli --cache-dir /my/model/dir ...
```
