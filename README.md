# AI Video Edit Engine (Public Starter Template)

A lightweight, local-first **1440p (`2560x1440@30fps`)** AI-assisted video editing workflow designed to run comfortably on an **8GB M1 Mac** with zero cloud rendering fees and minimal token usage.

> This repository is a clean starter scaffold (folder layout, workflow rules, `.gitignore`, and setup guide). You connect your own local video pipeline script (`run.py`), voice profile, and assets on your machine.

## What It Gives You

- **Local 1440p workflow** — targets YouTube-ready `2560x1440@30fps` (`--quality youtube`) using isolated stages friendly to 8GB unified memory.
- **Storyboard-First planning** — generates a fast, lightweight `storyboard.html` grid preview + `storyboard.md` scene table before any heavy assets or final edits (zero heavy storyboard image generation).
- **Reference Style Matching** — drop a clip into `references/` to extract reusable motion, pacing, and SFX notes into `references/STYLE_GUIDE.md`.
- **Token-saving manual rendering** — your AI coding IDE prepares scripts, scene configs, and edits, then stops and hands you a single Terminal command to render locally on your Mac.
- **On-demand modular skills** — keeps 4 open-source editing skill repos locally inside `skills/` (git-ignored) so agents load only what a task needs.

## Folder Structure

```text
ai-edit-engine/
├── AGENTS.md           # Workflow rules template for AI coding IDEs
├── README.md
├── .gitignore          # Keeps skills, footage, outputs, and secrets out of git
├── raw-footage/        # Source recordings and B-roll (git-ignored)
├── references/         # Reference clips + reusable STYLE_GUIDE.md (git-ignored)
├── output/             # Final 1440p .mp4 and .srt exports (git-ignored)
├── projects/           # Per-video project folders and storyboard previews
└── skills/             # Shallow-cloned open-source editing skills (git-ignored)
```

## Quick Setup

### 1. Clone this starter template

```bash
git clone https://github.com/<YOUR_GITHUB_USERNAME>/ai-edit-engine.git
cd ai-edit-engine
```

### 2. Prerequisites (macOS / Apple Silicon)

- **Git**
- **FFmpeg** (with `ffprobe`): `brew install ffmpeg`
- **Python 3.10+** (inside an isolated `.venv`)
- **Node.js 22+** (optional, if running JS/HyperFrames tools from `herk-edit-kit`)

### 3. Clone the 4 Open-Source Skill Repos into `skills/`

Use `--depth 1` to keep disk usage small (do **not** run `npm install` or `pip install` inside them until you actually need a specific tool):

```bash
cd skills
git clone --depth 1 https://github.com/nateherkai/herk-edit-kit herk-edit-kit
git clone --depth 1 https://github.com/Leonxlnx/earshot earshot
git clone --depth 1 https://github.com/kajisho5/ffmpeg-skill.git ffmpeg-skill
git clone --depth 1 https://github.com/blotato/contentskills.git contentskills
cd ..
```

| Skill | Purpose |
| --- | --- |
| `herk-edit-kit` | Talking-head edits, silence/mistake cutting, storytelling, HyperFrames/GSAP motion cards, style library |
| `earshot` | Local CPU sound-effect synthesis, loudness/sync critique, and audio inspection |
| `ffmpeg-skill` | FFmpeg filtergraphs, trimming, scaling, crossfades, and audio leveling reference |
| `contentskills` | YouTube titles, descriptions, Shorts hooks, and localization copy |

### 4. Customize `AGENTS.md`

Replace these placeholders in `AGENTS.md` with your actual local values:

- `<WORKSPACE_DIR>` — absolute path to your local `ai-edit-engine` folder
- `<ENGINE_DIR>` — path to the folder containing your `run.py` video pipeline
- `<PYTHON_VENV>` — path to your Python virtualenv executable (e.g., `.venv/bin/python`)
- `<PROJECT_NAME>` — replaced per video when handing over a render command

## Copy-Paste Initialization Prompt (Google Antigravity / Any AI Coding IDE)

Open your local workspace folder in Google Antigravity (or another AI coding IDE that reads `AGENTS.md`) and paste:

```text
Read AGENTS.md and initialize my local AI Video Edit Engine workflow without installing global packages or modifying any locked voice/theme presets.

1. Confirm raw-footage/, references/, output/, projects/, and skills/ exist.
2. Confirm which of the 4 skills are cloned under skills/: herk-edit-kit, earshot, ffmpeg-skill, contentskills.
3. Whenever I share a video script or raw clip, ALWAYS follow these rules:
   - Check references/STYLE_GUIDE.md if present (or analyze any clip in references/ using herk-edit-kit and earshot to create/update it).
   - First produce a lightweight storyboard.html grid preview and storyboard.md scene-by-scene table (NO heavy image generation) and wait for my OK.
   - Build everything for 1440p (2560x1440@30fps, --quality youtube).
   - Do NOT auto-render the final video. Stop after prep and give me a single ready-to-copy Terminal command using --quality youtube and --out-dir "<WORKSPACE_DIR>/output".
```

## Manual 1440p Render Command Template

Replace the placeholders with your actual local paths and project name, then run in Terminal:

```bash
<PYTHON_VENV> "<ENGINE_DIR>/run.py" --project "<PROJECT_NAME>" --quality youtube --out-dir "<WORKSPACE_DIR>/output"
```

## Security & Hygiene

- Keep `raw-footage/`, `references/`, `output/`, `skills/`, `.env`, and `.venv/` ignored by git.
- Never commit personal paths, API keys, voice model binaries, or rendered `.mp4`/`.wav`/`.mp3` files.
- Always review the license of any external skill repository before using it on monetized or commercial channels.
