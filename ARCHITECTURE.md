# Hermes Dev Architecture

Hermes Dev is a collection of agent-facing assets for the Hermes Agent environment: reusable skills written as `SKILL.md` instruction files, plus standalone shell and Python utilities for HTML/GLSL workflows, document conversion, and Mermaid diagram rendering. It has no application runtime or package manifest; each directory holds self-contained artifacts that are dropped into or invoked from a Hermes workspace on a Raspberry Pi / Linux host. The central idea is convention over framework: capabilities are expressed as markdown skill definitions and small scripts that run on the host's existing toolchain (bash, Python 3, Node/Playwright, LibreOffice, Mermaid CLI).

## Core Components

### 1. Skills (`skills/`)

Each subdirectory is a Hermes skill whose entrypoint is `SKILL.md` with YAML frontmatter (`name`, `description`, optional `category`/`metadata`).

- `skills/better-documents/SKILL.md` — Document generation/review guidance based on Anil Dash's "Make better documents"; ships supporting material in `skills/better-documents/README.md`, `skills/better-documents/document-design.md`, `skills/better-documents/BLOG-NOTES.md`, `skills/better-documents/references/` (`ai-tells.md`, `boardroom.md`, `formatting-restraint.md`, `visual-style.md`), and a worked example in `skills/better-documents/examples/board-update-ab.md`. Includes its own `LICENSE`.
- `skills/init-web-workspace/SKILL.md` — Procedure for scaffolding an HTML5 canvas page with `write_file` and starting `python3 -m http.server 8080 &` in the background.
- `skills/serve-website/SKILL.md` — Procedure to clear port 8080 (`lsof`/`fuser`) and serve `~/hermes-workspace` using `npx serve . -l 8080` with Python as fallback, aimed at Tailscale access.
- `skills/validate-glsl-playwright/SKILL.md` — Procedure for a headless Playwright Chromium script that loads a local HTML file and flags WebGL shader compile errors (`ERROR: 0:` / `WARNING: 0:`) from console output, using SwiftShader launch flags.
- `skills/tf1-legacy-restoration/SKILL.md` — Procedure for running legacy TensorFlow 1.x projects inside a `python:3.6-slim` Docker container with dependency patching.
- `skills/rpi-of-gpu-dev/SKILL.md` — Checklist for headless OpenGL/V3D GPU bring-up on a Raspberry Pi (headless Wayland compositor, Xwayland display `:0`, GL/API verification).

### 2. Mermaid tools (`tools/mermaid-tools/`)

- `tools/mermaid-tools/graph_crawler.py` — Walks a static site starting at `index.html` using Python's `html.parser`, collects relative `.html`/`.htm` links from `a`, `area`, `link`, `frame`, and `iframe` elements, and prints a `graph TD` Mermaid edge list.
- `tools/mermaid-tools/mermaid_to_svg.py` — Converts a Mermaid source file to SVG via `mmdc`, falling back to `npx --yes -p @mermaid-js/mermaid-cli`, writing a temporary `mermaid-config.json` with `maxEdges: 5000`.
- `tools/mermaid-tools/mm-convert.sh` — One-line invocation: `mmdc -i graph.mmd -o graph.svg -c graph_config.json -C graph_style.css`.
- `tools/mermaid-tools/graph_config.json` and `tools/mermaid-tools/graph_style.css` — Mermaid config (ELK renderer, `maxEdges: 999999`, node/rank spacing) and large-font CSS styling for graph output.

### 3. Docling tools (`tools/docling-tools/`)

Scripts operating on the current working directory (`.`):

- `tools/docling-tools/find_dupes.py` — Phase 1 removes Office files (`.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`) when a same-named `.pdf` exists in the folder; Phase 2 reports identical files by MD5 hash.
- `tools/docling-tools/delete_dupes.py` — Deletes MD5-identical duplicates, keeping the shortest path, preferring paths without `draft` or `incorrect`.
- `tools/docling-tools/convert_to_pdf.py` — Reads file paths from `remaining_non_pdf_files.txt`, batches per directory through a macOS LibreOffice `soffice` binary (`/Applications/LibreOffice.app/Contents/MacOS/soffice`), and removes originals after conversion.
- `tools/docling-tools/rename_files.py` — Flattens nested files to the root by joining path components with `__` via `shutil.move`.

### 4. Install and transfer artifacts

- `tools/hermes-install.sh` — Commands to install Hermes via its hosted `install.sh`, then run `npm install`, `uv run hermes doctor --fix`, and `hermes setup` inside `~/.hermes/hermes-agent`.
- `docs/HERMES_TRANSFER.md` — Guide for migrating `~/.hermes/config.yaml` and per-profile `skills/`, `plugins/`, `cron/`, and `memories/` directories, verifying with `hermes doctor` and `hermes skills list`.
- `tools/deploy.sh` and `tools/run_tests.sh` — Present but empty placeholders.

## Repository Layout

```
hermes-dev/
├── docs/
│   └── HERMES_TRANSFER.md       # config/profile migration guide
├── skills/                       # SKILL.md definitions for Hermes Agent
│   ├── better-documents/         # doc guidance + references/ + examples/
│   ├── init-web-workspace/
│   ├── rpi-of-gpu-dev/
│   ├── serve-website/
│   ├── tf1-legacy-restoration/
│   └── validate-glsl-playwright/
├── tools/
│   ├── deploy.sh                 # empty
│   ├── hermes-install.sh         # install commands
│   ├── run_tests.sh              # empty
│   ├── mermaid-tools/            # crawler, SVG conversion, config/CSS
│   └── docling-tools/            # duplicate detection, PDF conversion, renaming
└── .gitignore                    # ignores .DS_Store, __pycache__, venv, node_modules, etc.
```

## Usage

All commands are copied from the repository files; none were executed during writing of this document.

```bash
# Install Hermes (tools/hermes-install.sh)
curl -fsSL https://hermes-agent.nousresearch.com/install.sh | bash
cd ~/.hermes/hermes-agent/ && npm install
cd ~/.hermes/hermes-agent/hermes_cli && uv run hermes doctor --fix
hermes setup

# Mermaid graph generation (tools/mermaid-tools/)
python3 graph_crawler.py > graph.mmd
python3 mermaid_to_svg.py input.mermaid output.svg
mmdc -i graph.mmd -o graph.svg -c graph_config.json -C graph_style.css

# Document cleanup (tools/docling-tools/, run from target directory)
python3 find_dupes.py
python3 delete_dupes.py
python3 convert_to_pdf.py
python3 rename_files.py
```

## Constraints & Limitations

- Compilation/conversion scripts have host-specific assumptions: `tools/docling-tools/convert_to_pdf.py` hardcodes a macOS LibreOffice path; `tools/mermaid-tools/mm-convert.sh` and `tools/mermaid-tools/mermaid_to_svg.py` require `mmdc` (global or via `npx`).
- Several Python utilities hardcode `root_dir = "."` or `start_file = "index.html"` relative to the current directory; `tools/docling-tools/convert_to_pdf.py` expects a pre-existing `remaining_non_pdf_files.txt`.
- `tools/deploy.sh` and `tools/run_tests.sh` contain no commands, and the repository includes no test suite or dependency manifests.
