# AI Video Edit Engine — Workspace Rules Template

Replace `<WORKSPACE_DIR>`, `<ENGINE_DIR>`, `<PYTHON_VENV>`, and `<PROJECT_NAME>` with your local paths before using this template.

## Workspace Layout
- **Workspace root:** `<WORKSPACE_DIR>/`
- **Raw footage:** `<WORKSPACE_DIR>/raw-footage/`
- **Style references:** `<WORKSPACE_DIR>/references/`
- **Final rendered outputs:** `<WORKSPACE_DIR>/output/`
- **Video projects:** `<WORKSPACE_DIR>/projects/`
- **External skills (on-demand only):** `<WORKSPACE_DIR>/skills/` (do **not** run `npm install` or `pip install` inside cloned skill repos unless explicitly requested).

## External Skills (On-Demand Only)
Load these skills only when relevant to the current step so context stays fast and lightweight:

- **`herk-edit-kit`** (`<WORKSPACE_DIR>/skills/herk-edit-kit/`) — talking-head edit workflows, silence/mistake cutting, storytelling, HyperFrames/GSAP motion cards, and style library.
- **`earshot`** (`<WORKSPACE_DIR>/skills/earshot/`) — local CPU sound-effect synthesis, loudness/sync critique, and audio inspection.
- **`ffmpeg-skill`** (`<WORKSPACE_DIR>/skills/ffmpeg-skill/`) — FFmpeg filtergraphs, trimming, scaling, crossfades, and audio leveling reference.
- **`contentskills`** (`<WORKSPACE_DIR>/skills/contentskills/`) — YouTube titles, descriptions, Shorts hooks, and localization copy. Do **not** load this folder during coding or rendering tasks.

## Strict Override Rules (Always Take Priority)
- **Locked Engine & Voice Presets:** If you define a local `VOICE_PROFILE.md` or `shared/theme.py`, those settings always take highest priority over any external skill defaults or recommendations.
- **Default Resolution & Export:** Always build, configure, and prepare everything for **1440p (`2560x1440@30fps`)** using the `--quality youtube` preset. Do **not** switch to 1080p (`--quality fast`) unless explicitly requested.
- **Token-Saving Manual Render Rule (Never Auto-Render):** Do **not** run `run.py` or execute the final heavy video render automatically inside your AI IDE. Finish all preparation first (scripts, `beats_config.py`, overlays, motion scenes, assets), then stop and hand over a single ready-to-copy Terminal command so the user can render locally and save tokens.

## Locked Production Workflow Rules
1. **Reference Style Matching:** Whenever a reference clip is placed in `<WORKSPACE_DIR>/references/` and you ask to match its style, analyze its animation, motion graphics, pacing, and SFX using `herk-edit-kit` and `earshot` on-demand, save the reusable notes in `<WORKSPACE_DIR>/references/STYLE_GUIDE.md`, and apply them to future edits.
2. **Exact Manual 1440p Render Command:** Always replace `<PROJECT_NAME>` with the actual project folder name and hand over the ready-to-copy command instead of running the render:
   ```bash
   <PYTHON_VENV> "<ENGINE_DIR>/run.py" --project "<PROJECT_NAME>" --quality youtube --out-dir "<WORKSPACE_DIR>/output"
   ```
   Only execute the render if explicitly asked to run it in that message.
3. **Mandatory Pre-Edit Visual Storyboard First:** Before writing final edit configs, generating heavy assets, or handing over the manual 1440p render command, ALWAYS create and show a lightweight Visual Storyboard first (**no heavy image generation**):
   - Using the script/transcript and `<WORKSPACE_DIR>/references/STYLE_GUIDE.md` (if present), plan the key scenes (overlays, lower-thirds, motion graphics, B-roll/card layouts, callouts, timers, and transitions).
   - Do **not** generate heavy contact-sheet images (e.g., `storyboard.png`). Create a fast, lightweight HTML grid preview saved inside the project folder as `storyboard.html` (showing key frame mockups with exact text placement, colors, and scene labels) **and** save `storyboard.md` inside the project folder.
   - Present a concise scene-by-scene table alongside it (`Timestamp/Beat`, `Visual/Graphic`, `Animation/Transition`, `SFX`) in chat and inside `storyboard.md`.
   - Pause and wait for approval (or requested tweaks) before finalizing configs, heavy assets, or handing over the manual 1440p Terminal render command.
