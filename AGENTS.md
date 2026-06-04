# Agent Instructions: TikZ-Render Plugin

## Plugin Purpose

This plugin provides high-quality TikZ rendering capabilities for Quartz pages, converting TikZ code into accessible HTML/SVG figures.

## Key Files

- `src/transformer.ts`: Main logic for TikZ compilation and HTML generation.
- `package.json`: Contains `node-tikzjax` and HAST utility dependencies.

## Development Guidelines

### TikZ Compilation

- Compilation is performed using `node-tikzjax`, which wraps a TeX engine. This is a heavy process.
- The `SKIP_TIKZ` environment variable can be used to skip rendering for faster builds.
- If you need to add more LaTeX packages or TikZ libraries, update the `tex()` call in `tex2svg`.

### HTML Structure

- Use `hastscript` (`h`) and `hastscript/svg` (`s`) to build the component tree.
- Ensure the result remains accessible by maintaining the `<math>` and `<annotation>` tags inside the figure.
- If modifying icons, keep them inside the `<button>` as SVG elements using the `s()` helper.

### Performance

- Compilation is slow. Re-use the TikZ environment by calling `load()` only once per build if possible (currently handled inside `tex2svg`).
- Check `node.meta` for pre-rendered base64 data to avoid redundant work.

## Common Tasks

- **Updating Styles**: If you need to add CSS for the figure or buttons, update `externalResources` or the `properties.style` object in `makeTikzGraph`.
- **Modifying icons**: Use the `s()` helper for SVG icons to ensure they have the correct `xmlns` and attributes.
