---
name: bloodflux
description: Make pictures from a description on the user's own Mac with the bloodflux command - free, no API key, nothing uploaded, seconds per picture. Use when the user asks to generate, create, draw or paint an image, photo, illustration, artwork, background, texture, wallpaper, cover or hero picture, or when the work at hand needs a picture that does not exist yet (a website, a game, a slide, a mockup). Needs a Mac with Apple Silicon and macOS 26, or macOS 15 for the klein model. Not for editing an existing picture, for charts and diagrams, or for vector logos.
---

# BloodFlux

`bloodflux "a red fox in the snow" -o fox.png` paints a picture on this Mac's GPU. It costs nothing, so make a few and keep the best.

## 1. Find the command

```sh
command -v bloodflux || ls ~/.local/bin/bloodflux
```

If it is not there, tell the user what it is (a 2 MB program from https://github.com/CyrisXD/bloodflux) and ask before you install it:

```sh
d=$(mktemp -d) && cd "$d" &&
curl -fsSLO https://github.com/CyrisXD/bloodflux/releases/latest/download/bloodflux-command.zip &&
ditto -x -k bloodflux-command.zip . &&
codesign --verify --strict -R='anchor apple generic and certificate leaf[subject.OU] = "9FGB857AS7"' bloodflux/bloodflux &&
mkdir -p ~/.local/bin && cp bloodflux/bloodflux ~/.local/bin/
```

If `codesign` complains, stop: the file is not the one that was published.

## 2. Pick a model

| `-m` | use it for | download, once | memory |
|---|---|---|---|
| `klein` (default) | nearly everything; the fastest | 16 GB | 13 GB, or 6.5 GB on a Mac with 16 GB |
| `z-image` | more than two or three words in the picture, the most lifelike photos | 33 GB | 17 GB |

`bloodflux: … is not on this Mac` means it still has to be downloaded. **Ask the user first and say how big it is.** Then run this in the background, as it takes a while; if it stops, the same command goes on from there:

```sh
bloodflux --download              # or: bloodflux --download -m z-image
```

## 3. Paint

```sh
bloodflux "PROMPT" -o hero.png -W 1360 -H 768 -s 7
```

- `-W`, `-H`: pixels, multiples of 16, 1024 each by default. Wide 1360 x 768, tall 768 x 1360, 4:3 1184 x 880, small 768 x 768. A full-width hero is 2560 x 1440, which takes about six times as long as 1360 x 768. Stay below about 4 million pixels.
- `-s`: the seed, **0 unless you say otherwise**. The same prompt and seed give the same picture, so change it to get another one. Another size also gives another picture.
- `-o`: `picture.png` if you leave it out. End it in `.png`: any other ending still gets PNG data. The folder must exist, and a file with that name is replaced. For a smaller file on a web page: `sips -s format jpeg -s formatOptions 80 hero.png --out hero.jpg`.
- Leave `--steps` alone.

If the prompt has quotes, a `$` or a backtick in it, write it to a file with your file tool, not on the command line. Inside `"PROMPT"` the shell takes those for itself: `"a sign that says "OPEN LATE""` stops with *unexpected argument*, and `"a sign that says "OPEN""` paints without telling you that the quotes were lost.

```sh
bloodflux "$(cat prompt.txt)" -o hero.png
```

A few versions of one picture:

```sh
for s in 1 2 3; do bloodflux "PROMPT" -o hero-$s.png -s $s; done
```

Different pictures: one prompt per line, and the model is loaded only once. They get the same size and seed, and are saved as `pic-1.png`, `pic-2.png` and so on. For a set that matches, end every line with the same words for setting, light and style.

```sh
printf '%s\n' "a red fox in the snow" "a brass submarine over a reef" | bloodflux -o pic.png
```

Run one `bloodflux` at a time: each one loads its own copy of the model.

## 4. Look at it

Open the file and look before you show it. Check hands, faces, words, stray lettering on signs and machines, and everything you asked for. If a detail is off, change the seed. If the layout is off, or something is there that should not be, keep the seed and change the words. Then give the user the picture, and its prompt and seed so that they can get it back.

## Writing the prompt

Write a sentence or two of plain description, the subject first, then the setting, the light and the style:

> A hedgehog in a knitted scarf reading by candlelight, dark wooden room, warm light from the left, oil painting

- Say what should be there. There is no way to say what should not be; "no people" can add people.
- Name only what may be seen: "window light" paints a window, "soft light from the left" does not.
- Say how much of the picture the subject fills: "close-up, filling most of the frame".
- Put words that must appear in quotes: `a shop sign that says "OPEN"`. `klein` spells a word or two; from three or four on it makes mistakes that `z-image` does not.
- For empty space beside the subject, put the subject to one side and let one background run across: "a lighthouse at the far right, the plain dusk sky runs across the whole picture, empty on the left". Not "the left half is dark sky": that paints two pictures with a hard edge between them.

It cannot change an existing picture or leave the background transparent.

## When it fails

Messages start with `bloodflux:` and the exit status is not 0.

- *width and height must be multiples of 16*: round them.
- *cannot use the file*: its folder does not exist yet.
- *this Mac has no Metal GPU*: a sandbox is in the way. Ask the user to let the command run outside it.
- *no GPU memory left*, killed, or the Mac slows to a crawl: use `klein`, a smaller size, and close other large apps.
