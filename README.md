# ContentFactory

**An agent-driven creative production workflow for LinkedIn and Instagram.** Turn an idea into a caption-led post, infographic, carousel, short motion video or hybrid deliverable using Codex or Claude Code. It combines research, writing, art direction, native imagery when available, precise code-based layout, local animation and actual-render review.

No external paid API is required. This is a repository of portable agent instructions and an optional local video dependency, not a standalone model, image-generation API, hosted app or automated publisher. Access to your coding agent and its image tools depends on its own plan, provider, quota and environment.

## 1. Clone and open

Install [Git](https://git-scm.com/) and either [Codex](https://developers.openai.com/codex/) or [Claude Code](https://code.claude.com/docs/en/quickstart) using their official setup instructions. Sign in through your agent, not this repository.

```sh
git clone https://github.com/PavanShelat/ContentFactory.git
cd ContentFactory
```

**Codex:** Open this cloned folder as your project in the desktop app, or run `codex` from its root. It picks up `AGENTS.md`. [Instructions documentation](https://developers.openai.com/codex/guides/agents-md).

**Claude Code:** Run `claude` from the same root. `CLAUDE.md` imports `AGENTS.md`, so the two agents share one workflow rather than maintaining separate copies. Use `/memory` to inspect loaded instructions. [Instructions documentation](https://code.claude.com/docs/en/memory).

Start a fresh session after installing any optional skills. Ask the agent to read `AGENTS.md`, `workflow.md` and the relevant rules, and confirm it understands the production stages. No Creative Studio Space or private assets are needed; you can use a Space of your own as an optional integration.

## 2. Optional tools for visual production

Install only the tools your format needs. The Markdown rulebook works without local dependencies for research and caption writing. Use HTML/CSS/SVG or local image tools for layout. For Pillow-based image editing and the animation fallback, install Python 3.11+ and Pillow; for MP4 encoding install FFmpeg (including FFprobe) from [FFmpeg downloads](https://ffmpeg.org/download.html). On Windows use `py` if `python` is unavailable; on macOS/Linux use `python3` if appropriate.

```sh
python -m venv .venv
```

Windows PowerShell:

```powershell
.\.venv\Scripts\python.exe -m pip install Pillow==11.3.0
```

macOS/Linux:

```sh
.venv/bin/python -m pip install Pillow==11.3.0
```

Verify `ffmpeg -version`, `ffprobe -version` and your virtual environment's Python can import PIL. Use a local licensed font or your system font fallback.

### Optional HyperFrames for motion

Requirements: Node.js 22+ (24 was used in development), npm, FFmpeg/FFprobe, a compatible Chromium runtime, disk space and sufficient available RAM. Low-memory integrated-graphics machines should render short low-resolution previews or use the CPU-friendly Pillow/FFmpeg fallback. The pinned CLI is `0.10.33` (Apache-2.0). Installation downloads npm dependencies; a local browser runtime may also be downloaded. Review before approving any install, and don't install every upstream repo or skill.

Set the privacy flags **before** running npm or HyperFrames, in each new terminal session. They disable reported telemetry and automatic skill installation, not the network itself. Keep all render inputs local and never use cloud/auth/billing/share commands.

PowerShell:

```powershell
$env:HYPERFRAMES_NO_TELEMETRY = '1'
$env:HYPERFRAMES_SKIP_SKILLS = '1'
npm ci
./node_modules/.bin/hyperframes.cmd --version
./node_modules/.bin/hyperframes.cmd doctor
```

macOS/Linux:

```sh
export HYPERFRAMES_NO_TELEMETRY=1
export HYPERFRAMES_SKIP_SKILLS=1
npm ci
./node_modules/.bin/hyperframes --version
./node_modules/.bin/hyperframes doctor
```

If doctor reports a missing browser, review `npx --no-install hyperframes browser --help` and approve the free browser download (`browser ensure` where supported). Do not bypass OS security or browser sandbox protections. See [HyperFrames docs](https://hyperframes.heygen.com/) and the installed CLI help for version-specific flags. Doctor and lint alone do not prove rendering works.

## 3. Match the original skill stack (optional but recommended)

All the production rules are already included and the agent selects relevant writing and visual methods automatically. To add the same third-party capabilities, review the source READMEs and security audit before accepting downloads; use the supported interactive install instructions for your agent. Install only approved skills. No third-party API keys are required for the editorial methods.

| Integration | Review/select |
|---|---|
| [LinkedIn skills](https://github.com/sergebulaev/linkedin-skills) | `linkedin-post-writer`, `linkedin-hook-extractor`, `linkedin-humanizer`, `linkedin-repurposer` |
| [Creative writing skills](https://github.com/haowjy/creative-writing-skills) | `writing-principles`, `story-planning`, `creative-writing-craft`, `creative-writing-muse`, `story-review` |
| [HyperFrames skills](https://github.com/heygen-com/hyperframes) | `hyperframes`, `hyperframes-cli`, `hyperframes-registry` only |

From the project root, use `npx skills add sergebulaev/linkedin-skills` and, for video, `npx skills add heygen-com/hyperframes`. Select the current agent and the exact allowed skills in the interactive picker; **do not select all**. Cancel if you cannot limit the selection or see unacceptable security findings. Do not enable publishing, inbox, comment or social API access. Specifically exclude `media-use`, `reverse-any-video` and `style-sampling`.

For the creative-writing plugin, the upstream README currently documents these agent-specific approaches:

Codex terminal (where supported):

```sh
codex plugin marketplace add haowjy/creative-writing-skills
codex plugin add creative-writing-skills@creative-writing-skills
```

Claude Code session:

```text
/plugin marketplace add haowjy/creative-writing-skills
/plugin install creative-writing-skills@creative-writing-skills
```

If your client doesn't support these commands, use its plugin UI or the source README; don't install unreviewed substitutes. Only use listed editorial/story methods, not unrelated agents or workflow managers. The original environment used LinkedIn skills 1.1.32 and creative-writing skills 0.11.5; upstream versions and selectors can change. This repo does not bundle or pin those third-party plugin builds, so exact plugin behavior is not guaranteed across versions. See [integration routing](rules/integrations.md) for public-source research/LinkedIn agent methods that are already represented locally, and the fallback if an upstream skill is missing. No ScrapeCreators API subscription needed.

## 4. Personalize your workflow after cloning

The approved ContentFactory production rules, storytelling frameworks, design themes, typography and infographic techniques are already in `rules/`. You do **not** need to write new rules, recreate a Creative Studio Space, or manually invoke every skill.

To get results that match your own creative style, add your own material before generating content:

| Local folder | What to add | How ContentFactory uses it |
|---|---|---|
| `Reference/` | A curated collection of posts, carousels, screenshots or design PDFs you like. Include different layouts, fonts, typography treatments, palettes and infographic styles. | Studies visual direction, composition and hierarchy; not a source of captions or facts. Does not copy another creator's work exactly. |
| `Assets/` | Original or licensed images, characters/mascots in different poses and expressions, illustrations, icons, fonts and brand marks. | Incorporates appropriate assets into posts, carousels and motion graphics while preserving originals. |
| `Posts/` | Leave empty initially; the agent creates a new title-named folder for each production brief. | Stores final exports, captions, metadata, source files and relevant assets together. |

Create these directories from the project root if they do not exist (or ask your agent to create them):

PowerShell:

```powershell
New-Item -ItemType Directory -Force Reference, Assets, Posts
```

macOS/Linux:

```sh
mkdir -p Reference Assets Posts
```

These folders are excluded by `.gitignore`. Only use material you are authorized to use. The public repository intentionally contains no private assets, design references, test outputs or existing posts. References and assets improve personalization but are optional; the agent can create original illustrations and diagrams without them.

### First-run readiness checklist

- [ ] Open the cloned ContentFactory folder in Codex or Claude Code.
- [ ] Confirm the agent reads `AGENTS.md` (via `CLAUDE.md` for Claude Code) and follows `workflow.md` and `rules/index.md`.
- [ ] If you want the same third-party writing and video capabilities, review and install the approved skill integrations in section 3, then restart the agent. Don't install the excluded skills.
- [ ] Set up only the local rendering tools needed for your desired format (section 2).
- [ ] Add your own visual references and authorized assets if you want a consistent personal design style.
- [ ] Give the agent a brief using section 5 and check that the deliverables appear under `Posts/<Post Title>/`.

### Copy-paste setup prompt (Codex or Claude Code)

Open the cloned repository as your workspace and paste this prompt once. It initializes the local folder structure and checks the workflow without generating a test post or changing the included rules:

```text
Set up ContentFactory in this cloned repository.

1. Read README.md, AGENTS.md, workflow.md and rules/index.md.
2. From the repository root, create Reference/, Assets/ and Posts/ if
   they do not already exist. Preserve all existing files and folders.
   Verify that .gitignore excludes these personal inputs and outputs.
3. Check the approved writing skills listed in README section 3 and the
   local tools needed for static graphics, carousels and motion videos.
   Report what is available and what is missing. Ask before installing
   only the approved tools or skills that I need. Never install blocked
   skills, use paid APIs or expose credentials.
4. In every future content production task, automatically create Posts/
   if missing and save the finished deliverables in a unique folder
   Posts/<Post Title>/. Include the caption, metadata, final images,
   carousel slides/PDF or video as applicable, and editable source.
   Never overwrite an unrelated post or publish automatically.
5. Tell me the setup status, the folders created, and where I should
   add my own authorized visual references and assets. Confirm that the
   original workflow and rule files are unchanged.

Do not generate content or start a service during setup.
```

The setup prompt is safe to run again: it creates only missing folders and checks existing tools. Even if you skip setup, each production brief automatically creates `Posts/` if necessary and saves finished deliverables in the title-named folder. You do not need to repeat the save instruction in every brief.

For image-heavy posts, use an image-capable ChatGPT session if your coding agent lacks native image generation. Save the image into `Assets/`, then ask Codex or Claude Code to verify the image and complete the editable composition and review. For informative visuals, original SVG/HTML graphics are another option.

## 5. Give your first brief

Paste into Codex or Claude Code with this folder open:

```text
Use the ContentFactory production workflow.
Idea: Explain how retrieval-augmented generation grounds answers in retrieved documents.
Audience: founders and builders.
Platform: LinkedIn
Format: 4:5 infographic
Pillar: informative
Make an original diagram showing question, retrieval, source context and answer.
Use editable code and meaningful graphics, not generic decorative boxes.
Run writing, design, rendering and quality review. Save the final PNG,
caption, alt text, metadata and editable source in Posts/<Post Title>/.
Do not publish, install anything without approval or use paid APIs.
```

Use `Format: caption-led post`, `informative carousel`, `short motion video` or `hybrid motion + carousel` for other outputs. Attach a storyboard, exact copy or authorized image when needed. If your agent has native image generation, it should verify the actual image file before code editing. If not, generate in an image-capable host and place the downloaded file in `Assets/`, or request original code-based illustrations. The workflow must not falsely claim native image capabilities.

For a first motion example, request a five-second vertical version of the same diagram with an editable local HTML composition and no external media. Ask the agent to preview at 720 × 1280, then render a final MP4 if the runtime passes checks. It may run commands equivalent to the following, replacing the folder with the actual composition directory inside `Posts/` (keep the prior flags set):

```sh
npx --no-install hyperframes lint "Posts/Your Title/scene"
npx --no-install hyperframes preview "Posts/Your Title/scene" --foreground
```

Open the localhost address printed by the preview command in your browser. Stop the foreground preview with Ctrl+C. For a background session, run `npx --no-install hyperframes preview "Posts/Your Title/scene" --stop` from repo root. Close browser tabs as desired; don't kill unrelated previews. To export, follow `hyperframes render --help` for your pinned CLI, using the scene folder and a local MP4 output. Do not use cloud/share commands. A preview is not a render. If headless Chromium is unavailable, use the local fallback and disclose the failed check.

### Check and stop

Open the actual PNG at mobile size: verify 1080 × 1350, correct copy, readable labels, meaningful diagram, no accidental clipping, and caption/source alignment. For carousels check every page; for motion sample each scene and play the final MP4, checking dimensions, fps, duration, encoding and audio if present. For example, use `ffprobe -hide_banner "Posts/Your Title/video.mp4"`. Confirm output files actually exist. No always-on service is required for writing or static exports. Stop any local preview with Ctrl+C or its `--stop` command.

The original environment verified static images and a Pillow/FFmpeg motion fallback. HyperFrames CLI and lint worked, but a headless-browser render was blocked in that execution environment. The portable edition is configured for both agents; the complete fresh-clone setup and render have not been verified across every OS/agent.

## 6. How the workflow works

Brief → verify sources → choose hook and structure → write captions → art direction → verify image handoff → edit with code → render and inspect → save.

- `AGENTS.md`, `CLAUDE.md`: agent entrypoints.
- `workflow.md`: shared production steps and security boundaries.
- `rules/`: writing, storytelling, hooks, 31 visual themes, integrated typography, infographic/carousel design, motion, asset usage, skill selection and quality review.
- `package.json`, `package-lock.json`: optional pinned local video tooling.
- `Posts/<Post Title>/`: generated locally, never committed. One folder per concept with final outputs, editable source, original assets, `caption.md` and `metadata.md` (including alt text, citations and blank posted date/URL).

See [the rule index](rules/index.md) for stage routing. Customize defaults in your clone, not in another user's private installation.

## Security and license

Keep secrets out of chat, commits and generated files. No external publishing or paid render/generation services. Review upstream skills and package dependencies before execution; the presence of a security review badge is not a guarantee of safety. Do not commit local inputs, rendered outputs, agent state, environment files or `node_modules`. Before committing, inspect `git status`, staged filenames and diffs.

The original ContentFactory documentation is MIT-licensed. Dependencies, upstream skills, fonts, user-supplied assets, model outputs and product trademarks retain their respective licenses and terms. This repo distributes no third-party skill source or original private design references.
