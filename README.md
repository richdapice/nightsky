# nightsky

A tiny, dependency-free terminal night-sky animation — twinkling stars and streaking meteors, rendered with raw ANSI escapes. No frameworks, one file, ~180 lines.

```
npx @richdapice/nightsky
```

Or run it straight from GitHub without installing:

```
npx github:richdapice/nightsky
```

Press **Ctrl-C** to exit. Resize your terminal any time — the sky reflows.

## Install

```
npm install -g @richdapice/nightsky
nightsky
```

## Options

```
nightsky [options]

  --meteors <n>      number of meteors on screen        (default: 3)
  --density <f>      star density, fraction of cells    (default: 0.05)
  --fps <n>          frames per second                  (default: 10)
  -h, --help         show this help
  -v, --version      show version
```

Examples:

```
nightsky --meteors 8 --fps 20      # a busy meteor shower
nightsky --density 0.12            # a denser starfield
nightsky --meteors 0               # calm — just stars
```

## How it works

The whole thing is one small technique, no rendering library:

1. **Cells, not strings.** Each screen position is a `{ ch, style }` object. A frame is a 2D grid of those.
2. **Scene as a function of time.** `buildScene(w, h, now, …)` recomputes the grid from `Date.now()` every tick. Stars twinkle via a sine of their phase; meteors advance along a 45° line so the `╲` glyphs tile into one continuous streak.
3. **Diff rendering.** `render(prev, next)` compares the previous grid to the new one and emits ANSI escapes for **only the cells that changed** — moving the cursor and switching styles only when needed. That's what keeps it flicker-free in a plain terminal.
4. **A frame loop.** `setInterval` drives it; a full clear happens only on the first frame or a terminal resize.

Inspired by the sleepy night-sky status screen in [gnhf](https://github.com/kunchenguid/gnhf).

## License

MIT
