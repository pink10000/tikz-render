# quartz-plugin-tikz

Compiles TikZ code blocks into high-quality, accessible SVG graphics during the Quartz build process.

This plugin is built from [obsidian-tikzjax](https://github.com/artisticat1/obsidian-tikzjax) and inspired by [Aaron Pham's implementation](https://github.com/aarnphm/aarnphm.github.io/blob/main/quartz/plugins/transformers/tikz.ts).

## Installation

```bash
npx quartz plugin add github:quartz-community/tikz-render
```

## Usage

Use the `tikz` code block in your Markdown files.

## Features

- **High Quality**: Renders TikZ code using a real TeX engine (`node-tikzjax`).
- **Accessibility**: Includes hidden MathML/LaTeX annotations for screen readers.
- **Interactivity**: Adds a "copy source code" button to each generated figure.
- **Fast Re-renders**: Supports pre-rendered base64 SVGs via the `alt` metadata attribute.

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| `showConsole` | `boolean` | `false` | Whether to show the TeX engine output in the console during build. |

## Environment Variables

- `SKIP_TIKZ`: Set this to `true` in your environment to skip TikZ compilation for faster local development builds.

## License

MIT
