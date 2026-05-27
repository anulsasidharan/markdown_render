# Markdown + Mermaid Renderer

A single-file browser app for writing, previewing, and sharing Markdown documents with embedded [Mermaid](https://mermaid.js.org/) diagrams. No build step or server required—open `markdown-renderer.html` in any modern browser.

## Features

### Markdown editing & preview
- Split **Editor** and **Preview** panes with live rendering (300ms debounce)
- GitHub Flavored Markdown via [marked](https://marked.js.org/) (tables, lists, blockquotes, code blocks, etc.)
- **Load Example** — sample document with Mermaid styling tips
- **Clear** — reset editor and preview

### Upload local files
- **Upload File** — pick `.md`, `.markdown`, `.mdown`, `.mkd`, or `.txt`
- **Drag and drop** a file onto the editor pane
- Uploaded filename shown next to the Editor title

### Mermaid diagrams
- Fenced code blocks with the `mermaid` language render as interactive diagrams
- Each diagram has toolbar buttons:
  - **Zoom** — open the resizable diagram viewer
  - **PiP** — picture-in-picture (browser API or floating window)
  - **SVG** — download that diagram as an SVG file
- Click the diagram itself to open the viewer

### Diagram viewer (zoom window)
Desktop-style window for inspecting diagrams:

| Action | How |
|--------|-----|
| **Move** | Drag the purple title bar |
| **Resize** | Drag any edge or corner (8 handles) |
| **Maximize** | Title bar □ button, or double-click the title bar |
| **Restore** | Click maximize again after full screen |
| **Zoom in / out / reset** | Toolbar buttons |
| **Pan** | Click and drag inside the diagram area |
| **Wheel zoom** | Scroll while the viewer is open |
| **Close** | × button, **Esc**, or click the dimmed backdrop |
| **Download SVG** | Button in the viewer footer |
| **Picture in picture** | Opens a second floating or browser PiP window |

Default viewer size is about 960×680, centered on screen.

### Export HTML
- **Export HTML** produces a standalone `.html` file
- Exported file includes full content plus the same diagram controls and viewer (zoom, resize, maximize, pan, SVG download)
- Diagram SVG data is embedded safely as JSON (works offline after export)
- Re-export after changes; older exports may lack newer viewer fixes

## Quick start

1. Clone or download this repository.
2. Open `markdown-renderer.html` in Chrome, Edge, Firefox, or Safari.
3. Type Markdown in the editor, or use **Upload File** / drag-and-drop.
4. Use diagram **Zoom** or click a diagram to open the viewer.

No `npm install` or local server is required. CDN scripts load marked and Mermaid when you have internet; the exported HTML works offline for viewing (CDN not needed in the export).

## Mermaid example

````markdown
```mermaid
graph TD
    A[Start] --> B{Decision}
    B -->|Yes| C[Done]
    B -->|No| D[Retry]
    D --> A
```
````

Use **Load Example** in the app for more diagram types and color customization samples.

## Project structure

```
MARKDOWN_RENDER/
├── markdown-renderer.html   # Complete application (HTML + CSS + JS)
└── README.md
```

## Browser notes

- **Chrome / Edge** — Document Picture-in-Picture is supported for PiP.
- **Other browsers** — PiP falls back to a draggable floating panel with the same maximize and resize controls.
- Opening the app via `file://` is supported; some browser PiP features may be limited on local files.
- For exported HTML, use a fresh export after updating the renderer so zoom and window controls work correctly.

## Dependencies (CDN)

Loaded automatically when using the main app:

- [marked 11.1.1](https://cdn.jsdelivr.net/npm/marked@11.1.1/)
- [mermaid 10.6.1](https://cdn.jsdelivr.net/npm/mermaid@10.6.1/)

## License

Use and modify freely for personal or project use. Add a license file if you distribute this repository publicly.
