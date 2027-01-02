<div align="center">

<img src="docs/icon.png" width="112" alt="">

# BloodFlux

**Describe a picture. Have it two seconds later.**<br>
Free AI image generation that runs on your own Mac.

Needs Apple Silicon and macOS 26. Tested on an M5 Max.<br>
The [command](#from-the-terminal) also paints with FLUX.2 klein on macOS 15 and [with 16 GB of memory](docs/memory-16gb.md).

**[Download the app](https://github.com/CyrisXD/bloodflux/releases/latest/download/BloodFlux.zip)** ·
[Command line](#from-the-terminal) · [For AI agents](#give-it-to-your-agent)

</div>

![Six pictures: a hedgehog reading by candlelight, a brass submarine over a reef, a snow leopard under northern lights, a chameleon on a violet flower, a clay treehouse, and a fox in stained glass](docs/gallery.webp)

<div align="center"><sub>Painted by BloodFlux on an M5 Max in about two seconds each.</sub></div>

## Why you'll like it

- **Fast.** Up to 3 times as fast as [mflux](https://github.com/filipstrand/mflux), a popular Python tool for the same
  models, with [less than half the memory](docs/benchmarks.md) of its normal mode.
- **Free.** No account, no credits, no limits.
- **Private.** Your prompts and pictures stay on your Mac.
- **Small.** A 2 MB command with nothing else to install. Written in [Blood](https://github.com/anomalyco/blood), a new
  programming language, and Metal.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/speed-dark.svg">
  <img src="docs/speed-light.svg" alt="Seconds per 1024 by 1024 picture on an M5 Max. FLUX.2 klein: BloodFlux 2.0, mflux 3.5. Z-Image Turbo: BloodFlux 5.3, mflux 17.6.">
</picture>

## The app

![The BloodFlux window with a finished picture](docs/app.webp)

[Download it](https://github.com/CyrisXD/bloodflux/releases/latest/download/BloodFlux.zip), open it and pick a model. It fetches
that model once, then works offline. It also tells you when there is a new version.

## Two models, more coming

These are the first two we support and test with. Which one should be next? [Tell us](https://github.com/CyrisXD/bloodflux/issues).

| | good at | download | memory |
|---|---|---|---|
| **FLUX.2 klein 4B** | speed | 16 GB | 13 GB |
| **Z-Image Turbo** | photos, and text in pictures | 33 GB | 17 GB |

Both are Apache 2.0. [More about the models](docs/models.md)

## Give it to your agent

Add the BloodFlux skill, and Claude Code, Codex, Cursor and others can make pictures for you. No API key, nothing to pay:

```sh
npx skills add CyrisXD/bloodflux
```

Then just ask: *"Make a hero picture for this page."* Your agent sets up the command, and asks before it downloads a model.

## From the terminal

Get the [command](https://github.com/CyrisXD/bloodflux/releases/latest/download/bloodflux-command.zip), unzip it, and in its folder:

```sh
./bloodflux --download                  # once, 16 GB
./bloodflux "a red fox in the snow" -o fox.png
./bloodflux "a red fox in the snow" -o wide.png -W 1360 -H 768 --seed 7
./bloodflux -o pic.png < prompts.txt    # one picture per line: pic-1.png, pic-2.png
```

Add `-m z-image` to any of them for Z-Image Turbo.

## Build it

With [Blood](https://github.com/anomalyco/blood#install) 0.0.26 it takes seconds:

```sh
app/bundle.sh && open BloodFlux.app
```

[How the code is laid out](docs/development.md) · [Benchmarks](docs/benchmarks.md) · [Sponsor](https://github.com/sponsors/CyrisXD)

## License

[MIT](LICENSE). Some GPU code is adapted from [MLX](LICENSE-MLX), and the downloads contain parts of [Blood](licenses/blood). An independent project, not made or endorsed by Black
Forest Labs, Alibaba or Apple.
