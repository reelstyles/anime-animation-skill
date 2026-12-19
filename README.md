# Anime animation skill (80s cel style)

Make an anime style animated video with code. You give Claude Code, Codex or Cursor a topic. It draws the scenes like a late-80s anime on an old videotape and renders an MP4 on your computer.

[<img src="previews/cel-anime-80s.gif" alt="Anime animation skill (80s cel style)" width="640">](https://reelstyles.com/style/cel-anime-80s?utm_source=anime-animation-skill)

The clip above was made with this kit. [Watch the full example film with sound](https://reelstyles.com/style/cel-anime-80s?utm_source=anime-animation-skill).

This kit is free, MIT licensed and needs no API key or video model. You can use it in paid work.

## Install

```
npx skills add reelstyles/anime-animation-skill
```

This needs Node.js and works with Claude Code, Codex, Cursor, Gemini CLI and other coding agents. Then tell your agent **"set up ReelStyles"**. It checks for Node.js 22+, ffmpeg and Chrome, and asks before it installs anything.

In Claude Code you can also add it as a plugin:

```
/plugin marketplace add reelstyles/anime-animation-skill
/plugin install anime-animation-skill@anime-animation-skill
```

## Make a video

Ask your agent for **"a 30 s anime video about a night courier who gets lost in the rain"**. It plans the shots, shows you the plan, draws the scenes in code and renders the film with HyperFrames. The first video takes about 20 minutes, setup included.

## What you get

- Flat two-tone cels over painted backgrounds, with neon, rain and videotape colour bleed
- Four characters that can act, so the same people stay the same from scene to scene
- Six places with depth, in four times of day
- Templates for 16:9 and 9:16, with word subtitles

Step-by-step guide: [80s cel anime animation with Claude Code](https://reelstyles.com/blog/80s-cel-anime-animation-claude-code?utm_source=anime-animation-skill)

## What it runs and downloads

- The setup script shows each install command and asks first. On Linux without Node it runs nvm's official installer, which ships in `setup/`.
- Rendering runs HyperFrames through npx. HyperFrames downloads its own headless Chrome.
- The film pages load the GSAP animation library from jsDelivr. Free narration uses Kokoro, and its voice model downloads the first time.
- Your topics, scripts and films stay on your computer.

## Licence

MIT, see LICENSE. Open-source parts keep their own licences, see `LICENSES` in the kit.

## More styles

This is one style from [ReelStyles](https://reelstyles.com/?utm_source=anime-animation-skill), a library of 161 video styles for coding agents. 10 of them are free in [reelstyles-free](https://github.com/reelstyles/reelstyles-free). The others are paid, from $9.
