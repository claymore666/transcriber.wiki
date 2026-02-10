# GPU Setup

Whisper runs fine on CPU but a GPU makes it dramatically faster, especially for larger models.

## CUDA (NVIDIA)

You need the CUDA toolkit installed. Then build with:

```toml
[dependencies]
transcriber = { version = "0.1", features = ["cuda"] }
```

Or for the CLI:

```sh
cargo install transcriber-cli --features cuda
```

Make sure `nvcc` is in your PATH and your driver supports the CUDA version you installed.

## Vulkan

Works on NVIDIA, AMD, and Intel GPUs. Needs the Vulkan SDK.

```toml
[dependencies]
transcriber = { version = "0.1", features = ["vulkan"] }
```

Vulkan support in whisper.cpp is newer than CUDA. It works well but CUDA is more mature if you're on NVIDIA.

## Selecting a GPU

If you have multiple GPUs:

```rust
let opts = TranscribeOptions::new()
    .gpu(true)
    .gpu_device(1);   // second GPU
```

Or with the CLI:

```sh
transcriber-cli file.mp3 --gpu-device 1
```

## Disabling GPU

If you built with CUDA/Vulkan but want to force CPU for a specific run:

```rust
let opts = TranscribeOptions::new()
    .gpu(false);
```

```sh
transcriber-cli file.mp3 --no-gpu
```

## Rough speed expectations

These are ballpark figures for a 10-minute audio file:

| Model | CPU (8 cores) | CUDA (RTX 3090) |
|-------|---------------|-----------------|
| tiny | ~10s | ~2s |
| small | ~45s | ~5s |
| large-v3 | ~5min | ~15s |
| large-v3-turbo | ~3min | ~8s |

Your mileage will vary with hardware, audio length, and language.
