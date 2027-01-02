# Models

| | made by | license | steps | download | memory while painting |
|---|---|---|---|---|---|
| [FLUX.2 klein 4B](https://huggingface.co/black-forest-labs/FLUX.2-klein-4B) | Black Forest Labs | Apache 2.0 | 4 | 16.0 GB | 13 GB, or [6.5 GB on a small Mac](memory-16gb.md) |
| [Z-Image Turbo](https://huggingface.co/Tongyi-MAI/Z-Image-Turbo) | Tongyi, Alibaba | Apache 2.0 | 8 | 32.8 GB | 17 GB |

## Downloads

- Stop a download whenever you like. It goes on later from where it was, and every file is checked when it arrives.
- Both models share a language model. With one of them there, the other is 8 GB smaller.
- The files go where Hugging Face's own tools keep theirs, `~/.cache/huggingface/hub`. What you already have is used, and other
  tools can use what BloodFlux downloads. (They still fetch a few small settings files that BloodFlux has no use for.)

## Another folder

`HF_HUB_CACHE`, `HF_HOME`, `XDG_CACHE_HOME` and `HF_ENDPOINT` work as they do in Hugging Face's tools. The app only sees them
when it is started from a terminal, because macOS does not show a shell's variables to apps opened from the Finder.
