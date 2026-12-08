# Quarto for Zed

Quarto support for the [Zed editor](https://zed.dev).

## Features

- Full syntax highlighting for `.qmd` files
  - Headers, lists, block quotes, thematic breaks
  - Bold, italic, strikethrough, inline code
  - Links and images
  - Tables
  - YAML front matter (with YAML syntax highlighting)
- Code block injections for:
  - R (`{r}`)
  - Python (`{python}`)
  - Julia (`{julia}`)
  - Observable JS (`{ojs}`)
  - Mermaid diagrams (`{mermaid}`)
  - Graphviz/Dot (`{dot}`)
  - LaTeX/TeX (`{latex}`, `{tex}`)
  - Standard markdown code blocks (```python, ```r, etc.)
- Outline view for document navigation (headings)
- Code snippets for common Quarto patterns

## Installation

### Zed Extensions

The Zed Extension will install the non-upgraded original upstream version of this repo. To try it, run `zed: extensions` from the Command Palette, search for "Quarto" and click **Install**.

To get the upgrades, use the manual installation approach.

### Manual Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/byarielm/zed-quarto-plugin.git
   ```
2. Open Zed
3. Open the Command Palette (`Cmd+Shift+P`)
4. Search for "zed: install dev extension"
5. Select the `zed-quarto-plugin` directory

## Snippets

The extension includes snippets for common Quarto patterns:

- `r` - R code chunk
- `py` - Python code chunk
- `note` - Callout note block
- `yaml` - YAML front matter template

## Tasks

The extension bundles tasks for rendering and previewing in [`languages/quarto/tasks.json`](languages/quarto/tasks.json). With a `.qmd` file active, run `task: spawn` (`Cmd+Shift+R`) and type `Quarto`. The `quarto` CLI must be on your `PATH`.

| Task | Command |
| --- | --- |
| Preview document | `quarto preview <file>`, also as `--to html` and `--to pdf` |
| Preview draft (HTML, no code) | `quarto preview <file> --to html --no-execute` |
| Render document | `quarto render <file>` |
| Render document (format) | `--to` `all`, `html`, `pdf`, `docx`, `typst` or `revealjs` |
| Render document (refresh cache) | `quarto render <file> --cache-refresh` |
| Render document (skip code execution) | `quarto render <file> --no-execute` |
| Render project | `quarto render` |
| Preview project | `quarto preview`, also with `--render all` |
| Save document as .ipynb (convert) | `quarto convert <file> --output <stem>.ipynb` |
| Check installation | `quarto check` |

Behaviour to know about:

- Draft preview reloads the browser on save without running chunks. It does not use live Jupyter REPL outputs and is **not read-only**: it can replace HTML in the project's configured `output-dir`.
- Normal **Render document** uses Quarto's configured output format and execution policy.
- With Quarto 1.9.36 and knitr on Linux, cache refresh can leave the cache unchanged when the `.qmd` filename contains spaces. The same happens when running Quarto directly.
- Bundled tasks are listed only while a Quarto buffer is active, so they don't appear in `_quarto.yml` or `.ipynb` files.
- Project tasks search upward from the active file and run in the nearest folder with a `_quarto.yml` or `_quarto.yaml`, so projects in subfolders work. They stop with a message if there is none.
- Preview project needs a project type that supports it, such as a website or book. A `default` project also needs an index file, otherwise Quarto stops with an error.
- To stop a preview, focus its task terminal and press Ctrl+C. Spawn the task again to restart it.
- The convert task refuses to overwrite an existing `.ipynb`, because `quarto convert` otherwise replaces it silently.
- Paths are passed through environment variables so the shell treats filenames as data. The tasks use POSIX shell syntax; Windows shells are not tested.
- Zed ignores the order in `tasks.json`. It lists recently used tasks first, then tasks using more `ZED_*` variables, then sorts by label. To keep Preview document at the top of a fresh list, no task should use more variables than it does, and the convert task's label should sort after the Render tasks.

### Using the tasks without the extension

Copy the entries you want from `languages/quarto/tasks.json` into one of these files:

- `.zed/tasks.json` for one project (`zed: open project tasks`)
- `~/.config/zed/tasks.json` for all projects (`zed: open tasks`)

Tasks in these files are not limited to Quarto buffers, so they are listed for every file type. If the extension is also installed, you will see duplicates.

### Keybindings

[`examples/keymap.json`](examples/keymap.json) binds preview to `Cmd+Shift+K` and render to `Cmd+Alt+K` in `.qmd` files. Copy it into your keymap (`zed: open keymap`). `Cmd+Shift+K` matches RStudio and the Quarto VS Code extension, but replaces Zed's default `editor::DeleteLine` in `.qmd` files.

## Project Structure

```
zed-quarto-plugin/
├── extension.toml              # Extension metadata
├── languages/
│   ├── quarto/                 # Main Quarto language
│   │   ├── config.toml         # Language configuration
│   │   ├── highlights.scm      # Syntax highlighting queries
│   │   ├── injections.scm      # Language injection queries
│   │   ├── outline.scm         # Outline/symbol queries
│   │   └── tasks.json          # Render and preview tasks
│   └── markdown-inline/        # Inline markdown (bold, italic, etc.)
│       ├── config.toml
│       └── highlights.scm
├── examples/
│   └── keymap.json             # Optional keybindings for the tasks
├── grammars/                   # Tree-sitter grammar source
└── snippets/
    └── quarto.json             # Code snippets
```

## Contributing

Contributions are welcome! Please feel free to submit issues or pull requests.

## License

MIT

## Credits

- Uses [tree-sitter-markdown](https://github.com/tree-sitter-grammars/tree-sitter-markdown) grammar
- Built by [Prefrontal Systems](https://prefrontal.systems)
- Task menu adapted from Francisco Wilhelm’s [PR #4](https://github.com/prefrontal-systems/zed-quarto-plugin/pull/4).
