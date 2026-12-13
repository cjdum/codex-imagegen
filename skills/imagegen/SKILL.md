---
name: imagegen
description: "Generate or edit images (illustrations, icons, textures, sprites, mockups, concept art, photos, banners) by running the imagegen script, which uses the Codex CLI on the user's ChatGPT plan with no API key. Use whenever the user asks you to make, draw, design, generate, redraw or restyle an image or picture, or a task needs a new image file."
---

# imagegen

Make images with `scripts/imagegen` in this skill's folder. It drives the Codex CLI's built-in image tool on the user's ChatGPT plan and saves a PNG where you say.

## Run it

```bash
<skill folder>/scripts/imagegen "<prompt>" -o <path/to/out.png>
```

- `--size square|landscape|portrait`: ask for 1024x1024, 1536x1024 or 1024x1536.
- `-i <image>`: a reference image to edit or restyle ("same scene, at night"). Repeat for several.
- `--batch prompts.txt -d out/`: one prompt per line, saved as 001.png, 002.png... Re-running skips files already made.
- It prints the saved path. Each image takes about a minute: run it in the background for several, and tell the user it's working.
- Calls queue machine-wide, so starting several at once is safe; they run one after another.

## Write good prompts

Say, in this order: the subject, the style (watercolour, 16-bit pixel art, product photo, flat vector icon...), the composition and camera, the light and colour, then what to leave out ("no text, no watermark"). Name a style, never a living artist. Ask for text in the image only when it's needed, and quote it exactly.

For an edit, attach the image with `-i` and say what changes and what stays: "Keep the composition and every object. Change only the time of day to night."

## After it runs

Look at the image before you call it done (open it with your image-reading tool). If it misses, change the prompt and run again; don't describe a result you haven't seen.

## If it fails

The script prints the end of Codex's output.
- `codex: command not found`: the user installs it with `npm i -g @openai/codex` (or `brew install codex`) and runs `codex login` with their ChatGPT account. Those are the user's steps, not yours.
- "not supported when using Codex with a ChatGPT account": their Codex CLI is out of date; they update it, or you pass `-m <model>`.
- A usage-limit message: their plan's limit is used up for now. Say so and stop.
