# Architecture: TikZ-Render Plugin

This plugin compiles TikZ code blocks into SVG graphics embedded within an HTML figure.

## Core Components

### 1. Transformer Plugin (`src/transformer.ts`)

The plugin implements the `markdownPlugins` hook. It uses `unist-util-visit` to find code blocks with the language `tikz`.

### 2. TikZ Compiler (`tex2svg`)

- Uses **`node-tikzjax`** to compile LaTeX/TikZ code.
- **Workflow**:
  - `load()`: Initializes the TikZ environment.
  - `tex()`: Compiles the input TikZ code with a pre-configured set of packages (`pgfplots`, `amsmath`) and libraries (`arrows.meta`, `calc`, `positioning`).
  - `dvi2svg()`: Converts the resulting DVI output into an SVG string.

### 3. HTML Generator (`makeTikzGraph`)

Constructs a complex HAST (Hypertext Abstract Syntax Tree) structure:

- **`figure.tikz`**: The root container.
- **`span.tikz-mathml`**: Contains a `<math>` element with a LaTeX annotation for accessibility and potential re-parsing.
- **SVG Injection**: Uses `fromHtmlIsomorphic` to inject the raw SVG string as an element.
- **`figcaption`**: Contains a "copy source code" button with interactive icons (copy icon and success checkmark).

### 4. External Resources

The plugin provides a `externalResources` hook that injects a CSS link to the TikZJax font stylesheet, ensuring the SVG fonts render correctly.

## Data Flow

1. Visit `tikz` code block.
2. Check for cached base64 representation in node metadata (for faster re-renders).
3. If not cached, call `tex2svg` to compile the code.
4. Construct the HTML figure element using `hastscript`.
5. Convert the element to an HTML string using `hast-util-to-html`.
6. Replace the Markdown code node with an `html` node.
