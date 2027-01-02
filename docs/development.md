# Development

You need [Blood](https://github.com/anomalyco/blood#install) 0.0.26 and Apple's command line tools (`xcode-select --install`).
The first build fetches a few of Blood's own packages.

```sh
blood test       # needs a GPU, but no model
blood check && blood lint
```

- `main.blood` is the command.
- `engine/` turns a description into a picture. Start at `painter.blood`. `tokenizer.blood` and `reader.blood` are the
  language model, `transformer.blood` is klein, `zimage.blood` is Z-Image, `canvas.blood` is what those two share, and
  `decoder.blood` makes pixels. `kernels.blood` holds the Metal kernels that every Mac uses. The matrix products come
  twice: `matrix_new.blood` for macOS 26, and `plain_layers8.blood`, `plain_layers16.blood`, `plain_attention.blood` and
  `plain_conv.blood` for macOS 15. `metal.blood` calls Metal and picks between them, `weights.blood` loads
  the model, `glimpse.blood` makes the rough preview. `model.blood` describes the models, `files.blood` says which files
  they are and where, `download.blood` gets them, and `unix.blood` calls curl for it and checks what came. `update.blood`
  finds out what the newest release is.
- `app/` is the window: `app.blood` runs it, `state.blood` is what it knows and how that changes, `look.blood` how it is
  drawn, `order.blood` the shapes and sizes, `studio.blood` the threads that paint, download and look for updates,
  `mac.blood` the calls to macOS. `icon/` holds the icon as Icon Composer keeps it, and what Xcode made of it. `covers/` holds what the empty canvas
  shows, painted by the models themselves. `release.sh` makes the downloads of a release.
- `skills/` teaches agents to use the command.
- `bench/` times the stages of klein with made-up weights, so it needs no model.
- `check/` compares every stage with mflux, number by number, and times the two.

  ```sh
  python check/mflux_dump.py /tmp/dump      # with mflux's Python; mflux_dump_z.py for Z-Image
  blood build bloodflux.check.main -o check-it
  ./check-it MODEL_FOLDER /tmp/dump net     # or text, or pic; with a z for Z-Image
  ```

## A release

Set the version in `package.blood` and `main.blood`, then:

```sh
SIGN_AS="Developer ID Application: …" NOTARY=saved-login app/release.sh
```

The files in `release/` keep the same names every time, because the README, the skill and the app's Update button point at the
latest release. Tag it `v` and the version: that is what the app compares its own version with.
