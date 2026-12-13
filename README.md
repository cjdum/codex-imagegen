<p align="center">
  <img src="media/hero.jpg" width="100%" alt="A terminal window with a fan of finished images pouring out of it: a watercolour fox, a pixel-art castle, a neon street, a sneaker photo, a mountain lake and a sprite sheet">
</p>

<h1 align="center">Give Claude Code image generation</h1>

<p align="center">
  <b>Claude Code can't make images. This lets it, on the ChatGPT plan you already pay for.</b><br>
  No API key, no per-image bill. Also a plain command-line tool for your own scripts.
</p>

<p align="center">
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-d97757">
  <img alt="No API key" src="https://img.shields.io/badge/API%20key-not%20needed-3fb950">
  <img alt="Runs on" src="https://img.shields.io/badge/runs%20on-ChatGPT%20plan%20via%20Codex%20CLI-26d7e8">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-7a5cff">
</p>

<p align="center"><sub>Every image on this page was made by this tool. The banner took one command and 55 seconds.</sub></p>

## What it looks like

A real run, with the plugin installed:

```text
> Make me a small app icon for a weather app: a cloud with a lightning bolt. Save it as icon.png in this folder.

Done — icon.png is saved in this folder: a clean flat-style white cloud with a yellow lightning bolt
on a blue gradient background.
```

You ask in plain words and never name the skill. Claude writes the prompt, runs the tool, and is told to look at the result and try again if it missed.

<p align="center">
  <img src="media/weather_icon.png" width="22%" alt="The weather app icon Claude Code made: a white cloud and yellow lightning bolt on blue">
  &nbsp;
  <img src="media/icon.png" width="22%" alt="An app icon: a terminal prompt turning into a pink brushstroke">
</p>

## Why

- **Claude Code has no image generation of its own.** It writes your game, your site, your app, then leaves the icons, sprites, textures and hero images to you.
- **The image APIs bill per image.** But if you pay for ChatGPT, you already have image generation, through OpenAI's [Codex CLI](https://github.com/openai/codex), logged in with your ChatGPT account.
- **Codex isn't built to be scripted for images.** You'd have to ask it in a chat, find where it saved the file, and copy it out. This wraps all of that into one command that prints the path.

## Install

**1. Codex CLI, logged in with your ChatGPT account** (one time):

```bash
npm i -g @openai/codex
```

```bash
codex login
```

**2. The Claude Code plugin.** Inside Claude Code:

```text
/plugin marketplace add cjdum/codex-imagegen
/plugin install imagegen@codex-imagegen
```

Now ask Claude for any image.

**Or just the command**, for your own scripts:

```bash
git clone https://github.com/cjdum/codex-imagegen.git
```

```bash
ln -s "$PWD/codex-imagegen/skills/imagegen/scripts/imagegen" /usr/local/bin/imagegen
```

## Use it from the command line

```bash
imagegen "a red fox in the snow, watercolour" -o fox.png
imagegen "a tileable cobblestone texture, top-down" --size square -o stone.png
imagegen "same scene as 16-bit pixel art, keep the composition" -i hero.png -o hero_pixel.png
imagegen --batch prompts.txt -d icons/
```

**Edit an image you already have:** give it with `-i` and say what changes.

<p align="center">
  <img src="media/hero.jpg" width="49%" alt="The banner image">
  <img src="media/hero_pixel.jpg" width="49%" alt="The same banner redrawn as 16-bit pixel art">
  <br><sub><code>imagegen "Redraw this exact image as 16-bit pixel art: same composition, same cards" -i hero.png</code></sub>
</p>

| Option | |
|---|---|
| `-o FILE` | Where to save the PNG. |
| `-i FILE` | A reference image to edit or restyle. Repeat for several. |
| `--size` | `square`, `landscape` or `portrait` (1024×1024, 1536×1024, 1024×1536). |
| `--batch FILE -d DIR` | One prompt per line, saved as `001.png`, `002.png`... Run it again and it only makes the missing ones. See [`examples/prompts.txt`](examples/prompts.txt). |
| `-m MODEL` | The Codex model that drives the image tool (default: your Codex config's). |
| `-q` | Print only the saved path. |

**Safe to run in parallel.** Codex drops every image into one shared folder, so two runs at once would grab each other's pictures. `imagegen` queues calls machine-wide: start ten agents and each gets its own image, one after another.

## Good to know

- **Each image takes about a minute** and counts toward your ChatGPT plan's usage limits, like asking ChatGPT for an image. Plans with more usage make more images.
- **It works in any folder.** Codex runs read-only, and the script copies the image out itself.
- **Images are 1024–1536 px PNGs.** Upscale or cut them up as you need.
- **If Codex says a model "is not supported with a ChatGPT account",** your Codex CLI is out of date: `brew upgrade codex` or `npm i -g @openai/codex`.
- **On failure** it prints the end of Codex's own output, so you can see why.

## Where it came from

I built a game in Godot with AI agents, and needed hundreds of images: textures, paint-overs of whole streets, UI. This is the tool the agents used.

**More from the same game:**
- [**godot-ai-paintover**](https://github.com/cjdum/godot-ai-paintover): turn a grey-box 3D level into a hand-painted one with this tool, and keep real lighting.
- [**godot-3d-pixel-art**](https://github.com/cjdum/godot-3d-pixel-art): make a 3D game look like crisp pixel art with no shimmer. One node.
- [**claude-gamedev-skills**](https://github.com/cjdum/claude-gamedev-skills): six skills that make Claude Code think like a game designer.

Not affiliated with OpenAI or Anthropic. It drives OpenAI's official Codex CLI, logged in to your own account.

If this saved you an API bill, a ⭐ helps other people find it.

## License

MIT. See [LICENSE](LICENSE).
