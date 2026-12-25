# DeepMotionCode

**DeepMotionCode** is a local, privacy-first motion-graphics studio and AI editing
agent. It turns a natural-language brief into a finished motion-graphics video,
then keeps every scene editable — source, timing, voice and sound — in a real
editor.

Everything runs on the machine: project files, canvases, JSX transpilers, browser
sandboxes, rendered previews and MP4 encodes. No render farm, no telemetry, no
watermark.

---

## Download DeepMotionCode v2.9.0 (Windows x64)

Both installers ship the **exact same full DeepMotionCode studio** from the same
source tree — the only difference is whether large native runtimes are bundled.

| Edition | Installer | Size | Best For |
| --- | --- | ---: | --- |
| **DeepMotionCode Standalone** | `DeepMotionCode-2.9.0-x64.exe` | **228.4 MB** | Complete offline install with bundled DeepSeek Harness SDK (`0.3.0-rc.5`), FFmpeg & Official TypeScript 7 |
| **DeepMotionCode Modular** | `DeepMotionCode-Modular-2.9.0-x64.exe` | **182.9 MB** | Same full studio without bundled runtime binaries — install only the Runtime Packs you need via official sites or `winget` |

### Runtime Packs (Modular & Standalone)
In **Settings → System** (and on **Modular**'s first-launch Light/Dark setup gate), DeepMotionCode detects installed engines across 3 cumulative packs:
- **Essential Runtime** *(Required)* — DeepSeek Harness Runtime, FFmpeg, Edge/Chrome, Git Bash
- **Standard Studio** *(Recommended)* — Core motion libraries, Whisper CPU engine + `base.en`, Python 3
- **Complete Pro Suite** *(Full Suite)* — Reel Studio (Pillow + NumPy), Whisper multilingual (`small-q5_1`), optional specialty libraries

### Verify Downloads (SHA-256)
```text
687e2df0adb0fb8342dd75b1cac9cab1fb0410e56b9fe625c314b144623d058c  DeepMotionCode-2.9.0-x64.exe
02b98f79e75a765fe3e68fa0055e45a4ad9c93f3ade258279301bba66bc5cad6  DeepMotionCode-Modular-2.9.0-x64.exe
a360e4ca46ae0e33b1b59628777405afa3866eddb6c910649ba477b12699c39c  dmc-engine.plugin
```

Download from **[Releases → v2.9.0](https://github.com/XTN-xtechnext/DeepMotionCode/releases/tag/v2.9.0)**.

---

## 1. System overview

DeepMotionCode pairs an intuitive three-panel timeline editor with an autonomous
coding agent. The official **Claude Agent SDK** edits project files with
`Read`/`Write`/`Edit`; a small in-process MCP server performs app actions.

```
┌─────────────────────────────────────────────────────────────────────────────────┐
│                                DeepMotionCode                                   │
├─────────────────────┬─────────────────────────────────┬─────────────────────────┤
│     LEFT PANEL      │         CENTRE STAGE            │       RIGHT PANEL       │
│                     │                                 │                         │
│ • Videos & Scenes   │ • Dual-engine preview           │ • AI chat               │
│ • Assets            │   Canvas 2D (Fast)              │   streamed events       │
│ • Exports           │   React iframe (Cinematic)      │   tool rows             │
│                     │   Baked MP4 (skill engine)      │   permissions           │
│ • Scene code        │ • Timeline                      │ • Inspector             │
│                     │   ruler, clips, voice, SFX      │   layers, motion        │
└─────────────────────┴─────────────────────────────────┴─────────────────────────┘
```

### Three tiers

1. **Frontend (`src/`)** — React 19 + TypeScript + Vite + Zustand, custom CSS
   design system, Canvas 2D engine, WebCodecs/Mediabunny export.
2. **Server (`server/`)** — Express 5 on Node 20+, bound to `127.0.0.1`. Hosts the
   Agent SDK session, the DMC MCP server, credential proxy, project storage, JSX
   compilation, audio/voice, headless render orchestration and SSE streams.
3. **Desktop (`electron/`)** — Electron main process. Forks the Express server in
   a utility process, picks a free loopback port, keeps the app single-instance
   and opens the packaged SDK runtime.

---

## 2. Dual video engines

Both engines share project storage, timeline controls, audio lanes and the agent.

| Capability | Fast (`fast`) | Cinematic (`cinematic`) |
| --- | --- | --- |
| Use case | kinetic text, quick explainers, overlays | SaaS demos, product films, spring motion |
| Architecture | HTML5 Canvas 2D + deterministic keyframes | headless Chrome/Edge DOM + WAAPI frame seeking |
| Scene source | JSON layer nodes | React 19 + Tailwind + motion + Lucide, or an HTML document |
| Preview | instant real-time canvas | sandboxed iframe seeked to the playhead |
| Export | WebCodecs + Mediabunny in the renderer | CDP frame capture + FFmpeg |

**Fast** builds scenes from `text`, `rect`, `ellipse`, `line`, `image`, `video`,
`icon`, `progress`, `cube` and `mesh`, plus an `html` layer that rasterizes
flexbox/grid markup to a bitmap.

**Cinematic** mounts real React 19 components through Sucrase into a sandboxed
document. The vendor runtime (`public/vendor/react-runtime.js`) exposes React 19,
`motion/react`, Lucide icons and shadcn-style components; Tailwind runs inside
the sandbox. A scene may also be a plain HTML document.

A project keeps its engine after the first scene; converting React documents to
canvas layers (or back) is refused with a plain explanation.

---

## 3. Skill-engine films (baked MP4s)

A skill may bring its own renderer (HyperFrames, Lemo, Stickman and similar).
That engine produces an MP4, and DeepMotionCode treats the file as the picture.

**Registration.** `register_render` copies the MP4 into
`.deepmotion/preview/<videoId>/`, probes it with ffprobe and stores a `render`
descriptor: duration, pixel size, fps, audio presence and, when the engine has a
timed composition index, exact `segments` (scene id, start, duration).

**Scene import.** `server/baked-scenes.mjs` reads the engine's `index.html`
composition tags (`data-composition-src`, `data-start`, `data-duration`), turns
each composition into editable scene HTML and writes `scenes/<id>.html`. The left
panel then lists real scenes, the code tab opens their real source, and the
timeline uses the engine's cut points. `sync_render_scenes` repairs an older
film without touching the MP4.

**One timeline.** `shared/film-timeline.mjs` is the single geometry shared by the
player, timeline, left panel and the server's thumbnail route:

- the render's duration is the film, so the lane never ends early;
- before a scene duration or render exists, the end of the last placed sound is
  the provisional duration (the playhead still scrubs while a film is being built);
- engine cut points are used while they still describe the rows in order;
- rows without a cut are placed in the gap they belong to;
- after a reorder or delete, rows are spread proportionally across the MP4
  instead of collapsing the lane.

**Player.** A baked film keeps its own aspect ratio (a vertical Short is not
stretched into the 16:9 project canvas), plays its own audio, and uses its own
fps for frame stepping. The browser's decoded metadata is compared with the
descriptor; on a mismatch the server re-probes the file and saves the truth. If
the probe cannot be saved (a busy turn, a file still being written), the decoded
duration and pixel size are adopted in memory so the player and timeline still
agree. A render-duration change re-fits the timeline unless the user has chosen
a zoom, which closes the “timeline half, video full” and playhead-jump cases
after a stopped or imperfect render.

**In-place re-renders.** The project stamp carries the active MP4's
`mtime:size` as `renderStamp`; the player puts it in the preview URL. An engine
that overwrites its film without touching `project.json` therefore gets a new
URL, a fresh decode and a fresh duration probe. The preview route is
`no-cache`/`must-revalidate` (Last-Modified gives a cheap 304 for an unchanged
file), and the metadata healer re-probes when the decoded duration disagrees
with the descriptor even under the same registration key. Verified with a stale
2 s descriptor over a real 8.13 s film, then a 12 s in-place overwrite: the
timeline healed to 8.1 s and then 12.0 s, re-fitted, filled the pane, and the
playhead followed the pointer exactly.

**Engine overlays.** An engine index can list a captions overlay after the last
composition. Registration and `sync_render_scenes` use the MP4's real duration:
a segment starting at/after the end is not a scene, and one that runs past the end
is clamped to it. This keeps a 51.7 s film a 51.7 s timeline and keeps the stray
segment out of `render.segments`, where the next sync would otherwise resurrect
it. A stale descriptor with no duration is re-probed from the MP4 before applying.

**Film mode.** On the timeline a baked film is one **Film** clip spanning the
whole MP4 — not eleven editable scene clips with guessed cuts, and no separate
voice/SFX/music lanes. Thin numbered markers show where the engine's scenes
start; the left panel keeps the scene rows and their real source files for
inspection and edits. The picture is the film; re-render with the skill to
change it. The old “Skill cuts”, “Baked MP4”, “Film audio” and “Mix timeline
audio” controls are gone from the editor. `mix_render_audio` and
`sync_render_scenes` remain agent tools.

**Fit to view.** A long film opens fitted to the timeline width (a 75 s Short is
one screen wide), so the ruler and the film clip visibly agree. Zooming is
manual after that; until the user zooms, the view refits when the pane is
resized and when the render's real duration arrives.

**Preview rendering.** Opening a film, editing a scene or the agent finishing a
turn never starts an encoder. The player reads only the previews already on disk
(`preview-scenes` / `preview-cache` are cache reads); the agent supplies its own
renders and registers a baked MP4. **Re-render**, **Render this scene only** and
**Retry those scenes** are explicit actions. A clip is played only when its
content hash matches the current scene: an older render is reported as stale and
is not used, because its shorter duration made the playhead jump until a fresh
render existed. The quality picker (1080p/480p) stays and applies to the next
explicit render; the same scene is accepted from either quality, so changing it
does not black out the player.

**Timeline while a film is being built.** Placed narration and music already
define the film's length before any scene or registered render exists. The ruler
uses the end of the last sound when there is nothing else, so dragging the
playhead scrubs a real duration instead of snapping to zero; the scene lane
fills in when the agent writes scenes or registers the MP4.

**Review.** `review_video` samples the film into tight labelled contact sheets:
24 frames per sheet, up to 6 sheets (144 moments) for a long film, with portrait
tiles for portrait films so there are no black bars. Fast mode reads the first
sheet; a full review reads all of them. The sheet probes the MP4 it was given
(`probeVideo`): a file named explicitly, an export, or a render descriptor that
no longer matches the file is measured from the file itself, so a 72 s film is
never reviewed as a single 0.5 s frame. Sampling selects the first source frame
at/after each interval rather than using a time-based `fps` sampler, so the
printed time and the picture stay together (they can differ by at most one
source frame). `render_preview({ full: true })` renders scenes at the project
canvas width for inspecting fine type.

**Delivery.** `export_film` renders every Cinematic scene in one browser pass at
the canvas size, then mixes the timeline voice, music and effects into
`exports/<film>-<stamp>.mp4`. It is the same code the Export dialog's SSE route
uses, so the agent no longer hand-concatenates scene previews or hand-mixes
audio. A skill engine's MP4 is delivered as that file; `mix_render_audio` only
adds timeline audio when it still needs to go in.

---

## 4. Skills, plugins and MCP servers

There is no template library. The agent composes every scene from the brief and
uses **Claude Code skills**: markdown playbooks discovered from the official
locations:

```
~/.claude/skills/<name>/SKILL.md             user skills
<project>/.claude/skills/<name>/SKILL.md     project skills
```

The app ships three playbooks in `skills/` and installs them on first run:
`dmc-system-guide`, `dmc-scene-engine` and `dmc-voice-and-audio`. They are
technical guides only — no visual styles or motion recipes — and are read on
demand, never preloaded into every turn.

`Customize → Skills` lists, installs, updates, views and switches packages off.
GitHub and ZIP packages install into the official folders; a lightweight root
tree check gives a cheap update signal; large packages (the Stickman video
director is ~490 MB) download with six workers and a 2,500-file ceiling, and a
skill that needs a runtime installs it inside its own folder during Setup.

Built-in catalogue cards (no files shipped in the installer):

| Card | Source | What it adds |
| --- | --- | --- |
| Stickman Video Director | `github.com/kaomei/stickman-video-director` | stickman explainers, shorts, reference films and audio library |
| Lemo-Opuscar | `github.com/lemomo-ai/lemo-opuscar` | code-only film styles (oil paint, watercolour, ukiyo-e, …) |

A catalogue card is a download offer: it is off until installed.

### The DMC Data folder and the reel workflow

The app keeps one user-facing folder on the Desktop, created on first launch:

```
DMC Data/
  CLAUDE.md      reel instructions (Hinglish workflow, design rules, safe zones)
  README.md      what each subfolder is for
  assets/        the Shared Library files (music, effects, images, clips, fonts)
  voiceover/     narration MP3/WAV (ElevenLabs, another TTS, or a recording)
  scripts/       Python/Pillow and ffmpeg render scripts
  frames/        temporary frames
  output/        finished reels: 1080×1920, 30 fps, H.264, yuv420p, AAC
  library.json   managed by the app; leave it alone
```

`assets/` **is** the shared library. The app writes readable file names there
(`soft-piano-loop-1a2b3c.mp3`), and a watcher reconciles both directions: a
supported file dropped into the folder is indexed and appears in the app; a file
deleted there leaves the app; deleting an item in the app deletes the file.
Older libraries in `~/.deepmotioncode/library` are copied across once and the old
copy is left untouched. `GET /api/session` returns the folder paths, the Library
dialog shows them with **Open folder** and **Refresh**, and `setup` reports the
folder skeleton.

The agent may read and write this folder in every access mode; it is the one
exception to the “project only” write guard. The app's global instructions tell
the agent to use the user's voiceover first, measure pauses with `analyze_audio`
(ffprobe + silencedetect), draw frames with Pillow, encode with ffmpeg, keep the
reel's exact output spec, and check frames for clipped text before delivery. Setup → This machine shows the
folder, Python, Pillow, NumPy, ffmpeg and ffprobe status, with a click-only
**Install Pillow + NumPy** action. Nothing heavy is bundled.

**Plugins** (`Customize → Plugins`) install official Claude Code plugin packages
(skills, commands, agents, hooks). HyperFrames by HeyGen is a built-in library
card whose download is verified against the signed release archive and SHA-256;
Setup runs the plugin's own pinned CLI. An install alone never enables a plugin.

**MCPs** (`Customize → MCPs`) manages external Model Context Protocol servers.
The library is deliberately small and video-only (FFmpeg tools, CaptionsEasy,
MakeAIVideo, DemoMagic). Setup connects with the real MCP client, lists tools and
stores them; only a tested server is passed to the agent, and `strictMcpConfig`
keeps unreviewed global MCPs out. Keys live in `mcp-secrets.json` (0600) and are
never returned by the API, logged or shown in chat.

**Rules** (`Customize → Rules`) manages standing instructions in two kinds.
**Always** rules are written into a managed block in the project `CLAUDE.md`, so
Claude Code loads them as its own memory on every turn; notes the user wrote
outside the markers are preserved. **On demand** rules are mirrored as real
markdown files in `<project>/.deepmotion/rules/`, and the same block lists each
trigger with its readable path; the agent opens one with the official `Read`
tool only when the work matches. Up to 40 rules, 12,000 characters each. A rule
attached from the composer applies in full for that turn.

---

## 5. External agent automation

Settings → **Automation** provides one universal prompt to hand to any external
AI agent (Antigravity, Claude Code, Hermes, Codex, Cursor, or custom CLI
scripts) without adding a second editor or a second agent:

- `packages/dmc-engine/cli.mjs` loads the installed app's own project store,
  scene schema, browser renderer and film export. It never imports the Claude
  Agent SDK. Voice and sound operations use DMC’s own settings and keys.
- `packages/dmc-engine/SKILL.md` and DMC's built-in `skills/` guides
  (`dmc-system-guide`, `dmc-scene-engine`, `dmc-voice-and-audio`) are shared
  references that external agents read directly — nothing is duplicated or
  copied into separate agent folders.
- `server/agent-detect.mjs` identifies calling agents automatically from flags,
  headers, environment signatures, or parent processes, and **Settings →
  Automation** lists live detected agents and external-agent videos with direct
  **Open** actions.
- Films created with an external `--agent <id>` (or auto-detected caller) appear
  in the app with their scenes, code and timeline. Their DMC-agent chat is
  intentionally replaced by a read-only **This video’s chat lives in \<Agent\>**
  state; DMC rejects a DMC-agent message for that film.
- The setting creates no scheduled jobs or uploads. The external agent owns
  orchestration and delivery; DMC supplies the engine.

```bash
npm run engine -- doctor --json
npm run engine -- project create --name "Daily short" --agent antigravity --json
npm run engine -- scene create <project> --name "Opening" --duration 4 --json
npm run engine -- render <project> --json
npm run engine -- export <project> --json
npm run engine -- voice <project> --text "One line." --json
npm run engine -- sound <project> --prompt "a dry low thud" --json
npm run engine -- import-audio <project> --source ./bed.mp3 --json
npm run engine -- tool check_project --project <project> --json
```

The package requires an installed DeepMotionCode (or `DMC_ROOT`) and supports
both **Cinematic** (React/HTML) and **Fast** (Canvas 2D via `public/fast-headless/`)
projects, plus all engine domain operations through `dmc-engine tool`.

## 6. The AI agent (Claude Agent SDK + DeepSeek)

DeepMotionCode runs the official **Claude Agent SDK** inside its local server.
The SDK owns the agent loop, context, compaction, sessions, tools, skills and
permissions. DeepSeek is the provider through its Anthropic-compatible endpoint.

- Official tools: `Read`, `Write`, `Edit`, `Glob`, `Grep`, `Bash`, `Task`,
  `TodoWrite`, `Skill`, `WebSearch`, `WebFetch` and the rest of the preset.
- App actions are an in-process MCP server named `dmc`; they appear as
  `mcp__dmc__*` tools.
- The provider key stays in the server. The Claude Code child receives a loopback
  credential proxy and a dummy token, so Bash and skill subprocesses cannot read
  the real key.
- One SDK session is stored beside each chat; reopening resumes it, a new chat
  starts a new session.
- **Turns use streaming input, never a string prompt.** A string prompt makes
  the SDK a one-shot run whose stdin it closes at the model's first result. When
  a background render later wakes the session, the CLI keeps working but the
  host→CLI control channel is gone, so every `mcp__dmc__*` call is aborted as
  “interrupted” while Read/Bash still run. `server/turn-input.mjs` writes the
  turn message and keeps the input open while `background_tasks_changed`
  reports live work; it closes only after a result with no live task (plus a
  short settle), and the SDK then ends stdin when the run is genuinely over.
- Chat events carry the session header, streamed text/thinking/tool input, tool
  results, permission requests, compaction boundaries, usage and the terminal
  result.
- Tool images stay collapsed with their row; opening the row shows thumbnails
  and clicking one opens a full-screen viewer. The redundant end-of-chat task
  checklist is gone. Permission mode sits in the footer beside usage.
- **Tool rows are honest about their content.** A call with no detail (for
  example the `ToolSearch` placeholder) is a single non-expandable line with a
  useful label instead of opening onto an empty “Call” box. A failed tool keeps
  its row neutral, adds a small `error` badge and shows the error text in the
  body; it is not painted entirely red and never uses a cross.
- **Analytics** is a full page, not a receipt: total spend, requests, wall time,
  cache rate, a validated three-part time stack (model + waits, foreground
  tools, background work), a 14-day spend/requests chart, per-video turns, time,
  tokens and cost, conversations, recent requests, peak/off-peak split, and an
  all-projects ledger table. Every number is from the on-disk ledger and turn
  records. Voice/JSON detail never sits in the chart as an estimate.
- **Workspace access** is selectable: Read only, Write (open project only), or
  Full (all projects). A `PreToolUse` hook still refuses writes outside the open
  project and into app-managed paths.
- **Fast / Deep dive** is a working-mode switch: Fast is one inspection, one
  implementation and one verification; Deep dive is bounded to two
  verification/fix rounds. Both respect the selected reasoning effort.
- **Background work:** Bash has a ten-minute foreground limit and a two-hour
  background limit; the agent can start an install/render, wait with `Monitor`,
  read the result and stop it with `TaskStop`. The composer shows the live
  `background_tasks_changed` set above the input — only running tasks, with
  elapsed time and a Stop button. While the model is paused on that work the
  normal working spinner is hidden (the task bar is the status), and stopping a
  task wakes the model with a short follow-up so the turn continues instead of
  hanging. A whole-turn stop keeps the SSE open until the server saves the
  stopped record, so the next message starts cleanly rather than racing a
  closing process. That stopped turn's thinking/tools/response stay in the
  transcript when the next message is sent; only its live spinner and Resume
  button retire.
- **ffmpeg is discovered, not assumed.** A portable install is found and added to
  PATH and `FFMPEG_PATH` for SDK Bash, skill setup, browser renders and every
  audio/mux child.
- **Media engines degrade instead of dead-ending.** If ElevenLabs is selected
  with no key (or the key is rejected), voice generation speaks with the local
  engine and returns `fallback: true` with the reason. A sound effect is different:
  with no cloud key a prompt cannot render, so the agent designs a local recipe
  instead of receiving a default preset. The turn's context says which engine is
  actually available, and Settings shows the same warning before the first call. `narration_map` reports the timing source
  (`voice-engine timings`, `Whisper timings`, `Estimated timings`), never a bare
  voice-engine name.
- **House rules use Claude Code's memory.** Always rules are written into a
  managed block in the project `CLAUDE.md`, which the SDK loads as official
  memory on every turn; the user's own notes outside the markers are preserved.
  On-demand rules are mirrored as markdown files in `.deepmotion/rules/`, and the
  block lists each trigger with its readable path. The agent opens one with the
  official `Read` tool only when the work matches. Attached rules from the
  composer outrank both for that turn. There is no custom rule-reading tool.
- **Chats follow the film.** Each conversation can carry a `videoId`; with
  “Follow the open video” on (the default, persisted in localStorage), opening
  a project, film or new video reopens that film's newest chat or creates one
  for it. An older project-wide chat is adopted by the first film instead of
  being hidden. Turning the option off returns to one project-wide list. The
  history menu is a small panel anchored inside the assistant pane, not a
  full-screen drawer, and it closes on Escape or an outside click.
- **The app is video-first; projects are optional.** With `projectsEnabled`
  off (the default), the home composer creates a one-video workspace and the
  dashboard, top bar and left panel list **videos**, not projects. Each video
  owns its scenes, sounds, chat, assets and exports. The workspace folder is an
  implementation detail: a card shows the video name, poster art and length, and
  turning Projects on groups videos as before. A video that belongs to a
  user-created project keeps a small project label; skill-setup workspaces
  (`internal`) never show their folder name as a project and their
  label is deliberately withheld from the agent. Setting `projectsEnabled` on
  adds “New project” and the project dashboard; old solo videos stay reachable
  under “Solo videos”. Videos can be searched, expanded beyond six, and selected
  in bulk; deleting asks for confirmation and warns that chats, scenes, assets,
  exports and renders go with them. Deleting every video of a solo workspace
  removes the workspace; deleting one film from a multi-video project leaves its
  siblings intact.
- **A workspace label is never a creative brief.** The agent is told the folder
  label is storage, not direction; internal setup workspace names are omitted
  from the prompt entirely. This is what stopped a new chat in an old
  “Skill setup — …” folder from choosing stickman (or any style) by folder name.
- **Customize is a responsive six-page panel.** Skills, Plugins, MCPs, Rules,
  Tools and Voices share an anchored navigation rail with live counts. A
  full-height frame, sticky filters and one-column fallbacks at 980/720/520 px
  keep every page usable without a full-screen drawer. Tools are compact grouped
  rows (Claude Code vs DMC app actions) instead of 55 large cards; Rules uses an
  explicit CLAUDE.md explainer and real empty states. The fixed 560 px / tiny
  type layout is gone.
- **Engine policy:** Auto (a skill's own renderer/TTS/SFX when the package
  provides it, DMC otherwise) or App engine only.
- **SDK updates:** Settings → This machine checks npm for a newer SDK/native
  runtime, installs into the app home with progress/cancel, and uses it from the
  next turn. Auto-update is opt-in.

---

## 7. Tools reference

The SDK provides coding and web tools. DMC provides only app-control actions
through the in-process `dmc` MCP server.

| Official tool | Use |
| --- | --- |
| `Read`, `Glob`, `Grep` | inspect metadata, sidecars and assets on demand |
| `Write`, `Edit` | edit `scenes/<id>.tsx`, `scenes/<id>.html`, scene JSON, `CLAUDE.md` |
| `Bash`, `PowerShell` | run the platform shell, including a skill's own renderer |
| `Task`, `TodoWrite` | subagents and the visible plan |
| `Skill` | invoke an official Claude Code skill |

The official `WebSearch`/`WebFetch` are removed from app sessions: they bypass the
Web search switch and the DeepSeek/local engine choice. DMC exposes `web_search`
and `web_extract` instead, so Settings governs both.

| DMC MCP tool | Use |
| --- | --- |
| `list_videos`, `create_video`, `set_video`, `rename_video`, `delete_video` | films inside a project |
| `create_scene`, `duplicate_scene`, `delete_scene`, `reorder_scenes`, `fit_scene_duration` | scene structure; source is edited with official `Read`/`Edit` (`tsx`, `html`, or the Fast canvas `nodes` array) |
| `import_audio`, `generate_voice`, `generate_narration`, `list_voices`, `generate_sound` (recipe/prompt only), `narration_map`, `analyze_audio`, `list_sounds`, `move_sound`, `remove_sound` | voice, narration, audio analysis and sound design |
| `search_stock`, `add_stock`, `library_search`, `library_add` | stock and the shared library |
| `web_search`, `web_extract` | research through the engine selected in Settings; removed when Web search is off |
| `render_preview`, `export_film`, `set_canvas`, `register_render`, `clear_render`, `sync_render_scenes` | DMC preview, full-film export, frame size, skill-owned MP4 delivery |
| `review_video`, `mix_render_audio`, `set_brief` | contact-sheet review, audio mix (agent-only), creative brief |

`create_scene` and `generate_sound` accept batches. `read_file`-style tools are
gone: the official tools do that work.

Every turn appends a live capability block from
[`server/capabilities.mjs`](server/capabilities.mjs): whether the Pixabay key is
set and which stock kinds are on, which local/cloud voice and SFX engines can
run, whether Whisper is installed, the web engine and whether it is ready,
ffmpeg, the browser renderer and Git Bash. The agent plans with what exists
instead of discovering a missing key after a failed call. It is cached for 60 s
and contains presence/engine names only, never a key.

---

## 8. Voiceover and sound

The assistant narrates a film end to end: it writes the lines, picks a voice,
renders and places each clip on the voice lane.

- **Engines, in preference order** — `edge` (Microsoft neural voices through
  `edge-tts`; free, needs a network round trip), `sapi` (Windows voices, fully
  offline), `piper` (local neural, set `DMC_PIPER` and `DMC_PIPER_MODEL`) and
  `elevenlabs` (official cloud API, per-character pricing shown before use).
- **One audio path** — a voiceover is a placed sound with `role: "voice"`, so the
  same mixer, preview clock and export handle it.
- **Normalised output** — every render becomes 44.1 kHz mono WAV; the duration
  is read from the WAV chunks, not assumed from a fixed 44.1 kHz byte rate.
- **A voice that can read the script** — a line containing Devanagari, Urdu or
  another supported script switches to a voice whose language matches it, and a
  local voice named by the caller survives an ElevenLabs failure. Without this,
  an English house voice silently skipped every Devanagari word and produced a
  take at roughly half its real length.
- **Recipe engine ships with the app** — `scripts/audio_gen.py` is packaged; the
  zero-dependency `server/sfx-builtin.mjs` path is the fallback when Python is
  missing and writes the same 44.1 kHz WAV itself.
- **Sound design** — there is no preset menu. `generate_sound` takes a
  scene-specific local `recipe` (tone/noise layers with frequency, envelope,
  reverb, delay) or an ElevenLabs `prompt`; it never substitutes a default preset
  when the cloud fails, and repeated designs are called out. Long effects
  (≥ 3 s) duck under voice like music; short effects sit over it. A cloud clip
  with no `duration` reports the 1.0 s default; a bed longer than the provider's
  30 s cap is generated once with looping and extended locally to the requested
  length.
- **Delivery loudness** — `mixSoundtrack` measures the finished mix with EBU
  R128 and applies one static gain to −14 LUFS, with a −1.5 dBTP limiter only
  when the gain would exceed the ceiling. The relative voice/music/effect levels
  are unchanged; no manual `loudnorm` pass or preview overwrite is needed.
- **Audio analysis** — `analyze_audio` measures any project or DMC Data file
  with ffprobe + ffmpeg silencedetect and returns duration, silence spans,
  speech windows and optional scene segments. Reels use it before writing scene
  timings; `narration_map` remains the word-level map for the placed take.
- **Voice first, effects under it** — in a narrated film an effect defaults to
  35% and is capped at 80%; the prompt teaches 0.3–0.45 for most beats,
  0.5–0.65 for a deliberate impact and 0.2–0.3 for UI ticks. `list_sounds`
  exposes each gain and `move_sound({ gain })` balances it. The mixer also
  trims every effect by 15% when narration exists and by another 45% when the
  effect actually covers a line — a safety net, not a substitute for levels.
- **The bed steps back** — with music and narration together, the mixer keys a
  sidechain compressor from the voice bus.

---

## 9. Quality checks

1. **Write guard** — `PreToolUse` rejects writes outside the project, writes into
   `.deepmotion`, invalid scene JSON and TSX Sucrase cannot compile.
2. **Scene validation** — `shared/spec.mjs` checks ids, durations, layers,
   transitions, keyframe bounds and colours on every app action and save.
3. **Preview render** — `render_preview` renders Cinematic scenes in a real
   browser and reports blank/black frames and errors.
4. **Contact-sheet review** — `review_video` samples the whole film into one
   labelled image for a cheap visual verdict.
5. **Manual timing** — `fit_scene_duration` remains an explicit app action; there
   is no automatic review/self-healing loop.

---

## 10. Performance

Numbers from `npm run bench` and render probes on the reference machine
(i5-4590, 16 GB, Intel HD 4600):

| Path | Before | Current |
| --- | --- | --- |
| Cinematic frames (960×540, 90 frames) | 58.7 s · 652 ms/frame | **8.8 s · 97 ms/frame** |
| Seek handshake per frame | 329 ms | **31 ms** |
| 3-scene 12 s preview (480 px) | 64 s | **18.4 s** |
| Text layout per frame (40 layers) | 360 `measureText` | **0** |
| `list_voices` | 22.3 s | **0.5 ms** |
| Canvas export (6 s, 720p30) | — | **5.1 s** |

Frames stream into ffmpeg over a pipe; scene documents acknowledge a seek after
painting; previews render at a low device scale; two scenes render in parallel;
the canvas engine caches word wrapping, geometry and the grain tile. Timeline
filmstrips pause during a render, share one thumbnail job per output file and are
cached on disk. A baked film skips the scene canvas entirely.

---

## 11. Storage format & security

```
projects/my-video-p_abc123/
├── project.json                 canvas, fps, theme, videos[], activeVideoId, brief
├── scenes/
│   ├── sc_mvi1.json             metadata: duration, background, camera, transitionIn, nodes
│   ├── sc_mvi1.tsx              Cinematic React source
│   └── sc_mvi2.html             HTML source (engine-imported scenes included)
├── assets/                      images, video, audio, stock downloads
├── exports/                     finished MP4s and posters
├── CLAUDE.md                    project standing instructions
└── .deepmotion/
    ├── chats/<id>.json          conversations and SDK session ids
    ├── preview/<videoId>/       rendered previews, baked MP4s, contact sheets
    ├── checkpoints/<id>/        restorable snapshots
    ├── backup/                  rolling JSON snapshots
    └── usage.jsonl              the provider usage ledger
```

- **Localhost only** — the server binds `127.0.0.1` and checks the session token
  on mutating calls.
- **Path confinement** — project reads and writes resolve inside the project root;
  the baked-film source reader additionally confines to the project.
- **Sandboxed pictures** — iframes and HTML renderers run under a data-only CSP.
- **Keys** — `~/.deepmotioncode/.env` is written 0600, never served and never
  logged; logs redact bearer tokens and API-key shapes. Child processes get an
  environment without provider keys.
- **Runtime audit** — `npm audit --omit=dev` reports zero vulnerabilities; the
  shipped tree contains no dev toolchain (Vite, Electron, TypeScript, Vitest) and
  no build-only frontend packages.
- **Outbound reads** — `server/url-safety.mjs` refuses loopback, private and
  cloud-metadata addresses (including a page that redirects to one) for
  model-chosen URLs.
- **Update integrity** — SDK updates verify the digest npm publishes for every
  tarball before extraction; a mismatch deletes the download and installs
  nothing.
- **Desktop hardening** — context isolation, sandbox, no Node in the renderer,
  no webviews, navigation/redirects confined to the local origin, external links
  opened in the system browser, only clipboard permissions granted.
- **Dev settings** — a developer's `.claude/settings.local.json` is never loaded
  into app sessions; the selected permission mode is passed explicitly.

---

## 12. CLI & npm scripts

| Script | Command | Purpose |
| --- | --- | --- |
| `npm run dev` | `node server/index.mjs --dev` | Vite middleware + Express with HMR |
| `npm start` | `node server/index.mjs` | production server for the built `dist/` |
| `npm test` | `node scripts/test.mjs` | 391 server tests, then 33 Vitest tests |
| `npm run test:server` | `node scripts/test.mjs --server-only` | server suite only |
| `npm run test:unit` | `vitest run` | client unit tests |
| `npm run build` | `node scripts/build-vendor.mjs && vite build` | runtime bundle + renderer |
| `npm run electron:dev` | `electron . --dev` | desktop shell against the dev server |
| `npm run electron:app` | `npm run build && electron .` | desktop shell against the built app |
| `npm run release` | `node scripts/release.mjs` | installer + portable, prunes old versions |
| `npm run release:dir` | `node scripts/release.mjs --dir` | portable only |
| `npm run bench` | `node scripts/bench/tools.mjs` | tool/engine benchmarks |
| `npm run preview:scene` | `node scripts/preview-scene.mjs` | render one scene from the CLI |

---

## 13. Documentation

| Document | Contents |
| --- | --- |
| [docs/dsl.md](docs/dsl.md) | project JSON, scene sidecars, videos, sounds, baked-render descriptor |
| [docs/browser-renderer.md](docs/browser-renderer.md) | headless browser frame renderer |
| [docs/renderers.md](docs/renderers.md) | renderer decision record |

---

## 14. Codebase map

Every maintained first-party file, grouped by layer. Generated output
(`dist/`, `dmc-release/`, `node_modules/`, project folders) is excluded.

### 13.1 Root configuration & desktop shell

| File | Responsibility | Key contents | Change guidance |
| --- | --- | --- | --- |
| [`package.json`](package.json) | manifest, scripts, Electron Builder config | pinned Agent SDK `0.3.325`, native package, NSIS config, `asar: true` + `electronFuses`, `UNLICENSED` proprietary license, `compression: normal` | Edit for dependencies/scripts; keep the SDK pin and the packaged native package in step. |
| [`vite.config.ts`](vite.config.ts) | renderer bundler | port 4780, `@`/`@shared` aliases, React plugin | Edit for bundler behaviour only. |
| [`tsconfig.json`](tsconfig.json) | TypeScript | strict, `react-jsx`, `@/*`, `@shared/*`, includes `shared/` | Keep strict; add path aliases here and in Vite together. |
| [`vitest.config.ts`](vitest.config.ts) | unit tests | node environment, `src/**/*.test.ts`, aliases | Edit when adding unit-test conventions. |
| [`index.html`](index.html) | SPA root | `#root`, viewport, fonts | Edit for global head tags only. |
| [`README.md`](README.md) | this reference | architecture, flows, file map | Update whenever behaviour, routes, files or commands change. |
| [`CHANGELOG.md`](CHANGELOG.md) | release history | versioned feature/fix notes | Append a new version on every release. |
| [`CLAUDE.md`](CLAUDE.md) | project working rules | engineering, UI, security, testing and documentation standards | Follow it when modifying the codebase. |
| [`.claude/settings.local.json`](.claude/settings.local.json) | developer-only Claude Code settings | local permission config; never loaded into app sessions | Do not ship secrets; do not rely on it at runtime. |
| [`electron/main.mjs`](electron/main.mjs) | desktop lifecycle | single instance, free-port selection, `utilityProcess.fork` of `server/index.mjs`, `DMC_DESKTOP` for the real Desktop (OneDrive-aware), window/CSP, `safeStorage`, portable userData switch | Edit when changing desktop startup, menus or the packaged server path. |

### 13.2 Server core (`server/`)

| File | Responsibility | Key contents |
| --- | --- | --- |
| [`server/index.mjs`](server/index.mjs) | Express entry point | static/Vite wiring, health, session token, route mounting, SSE heartbeat |
| [`server/agent-sdk.mjs`](server/agent-sdk.mjs) | Agent SDK host | `runAgent()`, sessions, event normalizer, in-process DMC MCP server, turn lifecycle, busy registry, web-tool policy; calls tools through streaming-input turns and appends the live capability block; `projectWriteHook()` confines writes and refuses a scene entrance that can never become visible |
| [`server/turn-input.mjs`](server/turn-input.mjs) | one turn's streaming prompt | `createTurnInput()` writes the user message, tracks `background_tasks_changed`, exposes `liveTaskCount`, accepts `send()` follow-ups, and closes the input only after a result with no live background work. Never pass a string prompt to `query()`; that closes stdin at the first result and breaks app MCP calls after a background continuation. |
| [`server/baked-render.mjs`](server/baked-render.mjs) | skill MP4 delivery | `registerBakedFilm()`, `mixBakedAudio()`, newest-film scan; re-exports `probeVideo` |
| [`server/media-probe.mjs`](server/media-probe.mjs) | the real duration/size of any media file | `probeVideo()`; ffprobe stream/format duration, last-packet fallback when a container lies, ffmpeg `readDuration()` last resort |
| [`server/sdk-prompt.mjs`](server/sdk-prompt.mjs) | DMC instructions appended to the preset | `DMC_SYSTEM_APPEND`, `projectPrompt()`, batch, review, media and canvas-node guidance |
| [`server/capabilities.mjs`](server/capabilities.mjs) | live engine/key/binary state for the agent | `capabilitiesBrief()`, `describeCapabilities()`; stock, library (with counts), studio folder + reel output spec, voice, SFX, Whisper, web, ffmpeg, browser and Git Bash availability, cached 60 s without secret values |
| [`server/sdk-runtime.mjs`](server/sdk-runtime.mjs) | resolves the SDK and `claude.exe` | packaged vs installed runtime, version reporting |
| [`server/sdk-update.mjs`](server/sdk-update.mjs) | official SDK updates | version compare, SHA-512/SHA-1 tarball verification, install job, progress/cancel |
| [`server/provider-proxy.mjs`](server/provider-proxy.mjs) | loopback credential proxy | keeps the real key out of the SDK child environment |
| [`server/tool-defs.mjs`](server/tool-defs.mjs) | MCP tool schemas | zod-facing JSON schemas, engine tags |
| [`server/tools.mjs`](server/tools.mjs) | DMC app-action executor | scene/video/audio/stock/library/render domain mutations, validation |
| [`server/tool-context.mjs`](server/tool-context.mjs) | per-tool cancellation context | signals survive awaits after a timeout |
| [`server/plugins.mjs`](server/plugins.mjs) | Claude Code plugin manager | library, install/setup jobs, `activePluginPaths()`, `pluginSkillNames()` |
| [`server/mcps.mjs`](server/mcps.mjs) | external MCP manager | library, secrets, connection test, `activeMcpServers()` |
| [`server/skills.mjs`](server/skills.mjs) | shipped skill discovery | official folders, `formatSkillIndex()`, install/update helpers, test isolation |
| [`server/skill-state.mjs`](server/skill-state.mjs) | installed skill state | setup verdict, dependency install, engine registry |
| [`server/agent-detect.mjs`](server/agent-detect.mjs) | automatic caller detection | identifies Antigravity, Claude Code, Hermes, Cursor, Codex, Windsurf, Cline, OpenCode, Aider, Gemini CLI, Copilot from env/headers/process |
| [`server/automation.mjs`](server/automation.mjs) | external agent prompt & activity | universal copyable prompt, `automation-activity.json` tracking, external-project list with Open links |
| [`server/engine-tools.mjs`](server/engine-tools.mjs) | external-agent engine tool runner | closed allowlist of DMC domain operations (`tool` CLI + `/api/automation/tool`), including Fast node tools, stock/library, narration, review and baked-film helpers |
| [`packages/dmc-engine/SKILL.md`](packages/dmc-engine/SKILL.md) | external-agent engine guide | agent-agnostic CLI workflow pointing to DMC's built-in `skills/` guides |
| [`packages/dmc-engine/cli.mjs`](packages/dmc-engine/cli.mjs) | headless DMC client | project/scene/validate/render/export/tool commands for both Cinematic and Fast; loads the installed app's own engine |
| [`packages/dmc-engine/index.mjs`](packages/dmc-engine/index.mjs) | engine locator | `findDmcRoot()`, `loadDmc()`; refuses to become a second renderer |
| [`server/skill-catalog.mjs`](server/skill-catalog.mjs) | built-in download catalogue | Stickman and Lemo download cards; retired packages are no longer offered |
| [`server/customize.mjs`](server/customize.mjs) | skills/tools/rules state | toggles, rule files, `rulesMarkdown()`, `syncRulesToProject()` (project `CLAUDE.md` block + `.deepmotion/rules` mirror), `writeSkill`, `readSkillSource`, public view |
| [`server/skill-package.mjs`](server/skill-package.mjs) | skill package transport | GitHub fetch/stage/commit, install and update jobs, package limits |
| [`server/settings.mjs`](server/settings.mjs) | user settings | `loadSettings()`, `saveSettings()`, `publicSettings()`, provider defaults; `projectsEnabled` (off by default) |
| [`server/secrets.mjs`](server/secrets.mjs) | key storage | `.env` 0600, migration, redaction-safe reads |
| [`server/store.mjs`](server/store.mjs) | project persistence | create/load/save/duplicate/delete, `standalone`/`internal` workspace flags, per-video summaries for the video-first dashboard, sidecar hydration, backups, stamps |
| [`server/chats.mjs`](server/chats.mjs) | conversations | per-project chat files, optional `videoId`, `activeConversationForVideo()` (reopen/adopt/create), session ids, message persistence |
| [`server/checkpoints.mjs`](server/checkpoints.mjs) | snapshots | create/list/restore/delete, confined ids |
| [`server/config.mjs`](server/config.mjs) | paths and defaults | `APP_HOME`, projects root, `STUDIO_ROOT` (Desktop DMC Data; test-isolated), test isolation, browser detection |
| [`server/errors.mjs`](server/errors.mjs) | typed user errors | `AppError`, `asAppError()` |
| [`server/log.mjs`](server/log.mjs) | diagnostics | structured log, redaction, recent-log ring, SSE feed |
| [`server/engines.mjs`](server/engines.mjs) | engine policy | `engineTagsOf()`, `canChangeEngine()` |
| [`server/binaries.mjs`](server/binaries.mjs) | tool discovery | ffmpeg/ffprobe, node dirs, PATH injection |
| [`server/child-env.mjs`](server/child-env.mjs) | safe child environment | strips DeepSeek/ElevenLabs/Pixabay/Anthropic/OpenAI keys, keeps PATH/TEMP |
| [`server/shell.mjs`](server/shell.mjs) | shell discovery | Git Bash/PowerShell path for the SDK |
| [`server/setup.mjs`](server/setup.mjs) | machine readiness | ffmpeg, Git Bash, voice engines, browser, SDK report; studio folder, Python/Pillow/NumPy reel status, click-only dependency install |
| [`server/usage.mjs`](server/usage.mjs) | usage ledger and analytics | per-request lines, token/cost totals, per-video turn join (`timeAnalysis`), 30 s cross-project `usageOverview()` |
| [`server/pricing.mjs`](server/pricing.mjs) | DeepSeek prices | peak/off-peak rates, cost calculation |
| [`server/ratelimit.mjs`](server/ratelimit.mjs) | local rate limiting | caller-isolated in-memory buckets (`app` vs `external`) across global `/api` and mutating/expensive routes |
| [`server/app-update.mjs`](server/app-update.mjs) | in-app GitHub Releases updater | checks `XTN-xtechnext/DeepMotionCode` releases, enforces trusted hosts & SHA-256 checksums, streams download with pause/resume/cancel, launches verified installer |
| [`server/url-safety.mjs`](server/url-safety.mjs) | SSRF guard | blocks loopback/private/metadata addresses |

### 13.3 Scene engines, media and rendering (`server/` & `shared/`)

| File | Responsibility | Key contents |
| --- | --- | --- |
| [`shared/spec.mjs`](shared/spec.mjs) | project format single source | `createScene()`, `validateScene()`, node catalogue, timing, limits |
| [`shared/automation.mjs`](shared/automation.mjs) | external agent ownership helpers | `normalizeAgentId()`, `isExternalAgent()`, `externalAgentLabel()` |
| [`shared/html.mjs`](shared/html.mjs) | HTML sanitizer | safe tags/styles/CSP for iframe scenes |
| [`shared/film-timeline.mjs`](shared/film-timeline.mjs) | authoritative film geometry | `filmTimeline()`, `sceneIndexAt()`, cut mapping, proportional fallback, placed-audio duration for a film still being built |
| [`fast-headless/main.ts`](fast-headless/main.ts) | headless Fast canvas entry | drives `renderFrame`/`prepareVideos`/`preloadHtml` for `scripts/browser-render.mjs` via `scripts/build-fast-headless.mjs` → `public/fast-headless/` |
| [`server/baked-scenes.mjs`](server/baked-scenes.mjs) | engine film → scenes | composition index parser, `applyRenderScenes()` (drops overlays outside the MP4, clamps overruns), `syncBakedScenes()` re-probes the film for an old descriptor |
| [`server/storyboard.mjs`](server/storyboard.mjs) | contact sheets | `buildContactSheets()`, probes the MP4 it was given (`probeVideo`) instead of trusting a render descriptor, selects the frame at each interval so the stamp matches the picture, 24-frame pages, portrait/landscape tiles, MCP image payload |
| [`server/preview.mjs`](server/preview.mjs) | preview renders | scene render queue, full-canvas or 480 px scale, ffmpeg helpers, analysis cache |
| [`server/web-render.mjs`](server/web-render.mjs) | browser film renderer | document builder, Sucrase, CDP orchestration, ffmpeg pipe; the seek protocol commits an ended animation's last keyframe before Motion cancels it |
| [`server/film-export.mjs`](server/film-export.mjs) | whole-film export shared by the UI route and `export_film` | browser render pass at canvas size, soundtrack mix/mux, named `exports/*.mp4`, progress/start callbacks |
| [`server/export.mjs`](server/export.mjs) | Fast export | frame stream, audio mix, mux |
| [`server/audio.mjs`](server/audio.mjs) | sound design and mixing | recipe design or cloud prompt (no preset menu), 30 s cloud-bed extension, ducking, `mixSoundtrack()` with −14 LUFS mastering, `audioStats()` |
| [`server/sfx-builtin.mjs`](server/sfx-builtin.mjs) | recipe fallback | JS synthesis of the agent's tone/noise layers when Python is absent, including the 16-bit 44.1 kHz WAV writer |
| [`server/voice.mjs`](server/voice.mjs) | narration render | edge/sapi/piper engines, edge `WordBoundary` capture (real word times, clean Hinglish tokens) with CLI fallback, WAV normalisation |
| [`server/elevenlabs.mjs`](server/elevenlabs.mjs) | cloud voice/SFX | voice list, models, usage, generation |
| [`server/narration.mjs`](server/narration.mjs) | narration timing | split, silence detection, retiming |
| [`server/whisper.mjs`](server/whisper.mjs) | transcription | Whisper.cpp binary/model management |
| [`server/lint.mjs`](server/lint.mjs) | layout lint | contrast, overflow, type sizing, `invisibleMotionWarning()` for an opacity-0 entrance that never animates opacity |
| [`server/review.mjs`](server/review.mjs) | film review checks | safe margins, reading time, off-canvas |
| [`server/blocks.mjs`](server/blocks.mjs) | Canvas UI blocks | browser/phone/nav/hero/cards/stat/table builders |
| [`server/icons.mjs`](server/icons.mjs) | icon geometry | lucide-static paths scaled to a node |
| [`server/pixabay.mjs`](server/pixabay.mjs) | stock media | search/download/caching |
| [`server/studio.mjs`](server/studio.mjs) | the DMC Data folder | `STUDIO_ROOT`, folder skeleton, `CLAUDE.md`/`README.md` written only when missing, `studioInfo()`, `insideStudio()` |
| [`server/library.mjs`](server/library.mjs) | shared library | files in `DMC Data/assets`, index at `DMC Data/library.json`, one-time legacy migration, two-way `reconcileLibrary()`, readable app file names, safe file paths, token-wise ranking |
| [`server/library-watch.mjs`](server/library-watch.mjs) | folder↔app sync | mtime polling + debounced `reconcileLibrary()` (no native watcher, so deleting `assets/` cannot crash the server), slow full refresh, recreated folder |
| [`server/websearch.mjs`](server/websearch.mjs) | DeepSeek search/fetch | tool payloads, readable text |
| [`server/localsearch.mjs`](server/localsearch.mjs) | free search | isolated DuckDuckGo lookups |
| [`server/readable.mjs`](server/readable.mjs) | page extraction | rejects empty/blocked pages |
| [`server/timing.mjs`](server/timing.mjs) | pacing math | reading speed, duration fitting |
| [`server/fuzzy.mjs`](server/fuzzy.mjs) | snippet matching | whitespace/indent-tolerant find |
| [`server/summaries.mjs`](server/summaries.mjs) | file-change diffs | `collectFileChanges()`, unified diff, change counts |
| [`server/syntax-error.mjs`](server/syntax-error.mjs) | error formatting | line/column snippet with caret |
| [`server/cache-signal.mjs`](server/cache-signal.mjs) | cache invalidation | skill-material change bus |

### 13.4 HTTP routes (`server/routes/`)

| File | Responsibility |
| --- | --- |
| [`routes/index.mjs`](server/routes/index.mjs) | mounts every router, shared middleware |
| [`routes/chat.mjs`](server/routes/chat.mjs) | SSE agent turns, stop, chats, attachments |
| [`routes/projects.mjs`](server/routes/projects.mjs) | projects, videos, stamps, render sync/mix/probe, narration, checkpoints, files |
| [`routes/export.mjs`](server/routes/export.mjs) | preview assets, filmstrips, waveform, export jobs, baked download |
| [`routes/assets.mjs`](server/routes/assets.mjs) | uploads, asset URLs, reveal |
| [`routes/library.mjs`](server/routes/library.mjs) | shared-library listing/import |
| [`routes/customize.mjs`](server/routes/customize.mjs) | skills/plugins/MCPs/rules actions and jobs |
| [`routes/setup.mjs`](server/routes/setup.mjs) | readiness and tool installation |
| [`routes/system.mjs`](server/routes/system.mjs) | settings, models, voices, SDK status/update |
| [`routes/logs.mjs`](server/routes/logs.mjs) | log history and stream |
| [`routes/common.mjs`](server/routes/common.mjs) | `wrap()`, folder reveal helpers |

### 13.5 Frontend (`src/`)

**Shell and state**

| File | Responsibility |
| --- | --- |
| [`src/main.tsx`](src/main.tsx) | React root, ErrorBoundary, global styles |
| [`src/App.tsx`](src/App.tsx) | three-panel layout, video-first dashboard (videos by default, projects toggle, solo-video section, video search/multi-select), dialogs, keyboard shortcuts, boot |
| [`src/store.ts`](src/store.ts) | Zustand editor state, save queue, stamp watcher, chat stream, follow-video chats, bulk project delete, undo |
| [`src/types.ts`](src/types.ts) | shared TypeScript types (project, scene, render, chat, settings) |
| [`src/state/play.ts`](src/state/play.ts) | playhead/volume/loop store |
| [`src/state/selectors.ts`](src/state/selectors.ts) | derived scene/total-duration selectors |
| [`src/state/types.ts`](src/state/types.ts) | editor slice types |

**Components**

| File | Responsibility |
| --- | --- |
| [`src/components/Chat.tsx`](src/components/Chat.tsx) | conversation, composer, running-tool bar |
| [`src/components/ChatHistory.tsx`](src/components/ChatHistory.tsx) | anchored chat menu inside the assistant pane | current-film chats, other-film count, follow-video toggle, rename/delete/new/clear |
| [`src/components/Preview.tsx`](src/components/Preview.tsx) | stage, baked aspect/audio, transport, render-stamp URL, metadata healing that re-probes an in-place re-render |
| [`src/components/Timeline.tsx`](src/components/Timeline.tsx) | ruler, clips, audio lanes, scrubbing |
| [`src/components/timeline/Filmstrip.tsx`](src/components/timeline/Filmstrip.tsx) | clip filmstrip; samples the scene render or the baked MP4 |
| [`src/components/timeline/Waveform.tsx`](src/components/timeline/Waveform.tsx) | real audio peaks for voice/music chips |
| [`src/components/LeftPanel.tsx`](src/components/LeftPanel.tsx) | videos (all films in default mode; the open project's films in projects mode), scenes, assets, exports |
| [`src/components/Inspector.tsx`](src/components/Inspector.tsx) | scene/node properties and motion |
| [`src/components/TopBar.tsx`](src/components/TopBar.tsx) | active video/project switcher, duration, export, settings; File actions follow the project mode |
| [`src/components/MediaPane.tsx`](src/components/MediaPane.tsx) | asset/export viewer |
| [`src/components/EditorPane.tsx`](src/components/EditorPane.tsx) | source/JSON file tabs with highlighting |
| [`src/components/ImageViewer.tsx`](src/components/ImageViewer.tsx) | full-screen viewer for a tool image |
| [`src/lib/permissions.ts`](src/lib/permissions.ts) | permission/workspace labels used by the footer |
| [`src/components/StageGizmo.tsx`](src/components/StageGizmo.tsx) | on-stage move/resize handles |
| [`src/components/AspectRatioSwitcher.tsx`](src/components/AspectRatioSwitcher.tsx) | canvas presets |
| [`src/components/AppFooter.tsx`](src/components/AppFooter.tsx) | status/footer controls |
| [`src/components/LogsDialog.tsx`](src/components/LogsDialog.tsx) | live log viewer |
| [`src/components/ErrorBoundary.tsx`](src/components/ErrorBoundary.tsx) | crash recovery |
| [`src/components/Icons.tsx`](src/components/Icons.tsx) | custom icon family |
| [`src/components/ui.tsx`](src/components/ui.tsx) | buttons, selects, spinners, empty states |
| [`src/components/chat/MessageItem.tsx`](src/components/chat/MessageItem.tsx) | user/assistant message layout |
| [`src/components/chat/ToolEventRow.tsx`](src/components/chat/ToolEventRow.tsx) | tool row, elapsed timer, command/output caps; neutral error tag, no expander when a call has no detail |
| [`src/components/chat/BackgroundTasks.tsx`](src/components/chat/BackgroundTasks.tsx) | live task bar above the composer | running tasks only, elapsed clock, per-task Stop |
| [`src/components/chat/ThoughtRow.tsx`](src/components/chat/ThoughtRow.tsx) | streamed thinking |
| [`src/components/chat/ChangesCard.tsx`](src/components/chat/ChangesCard.tsx) | changed-file summary |
| [`src/components/chat/ContextRow.tsx`](src/components/chat/ContextRow.tsx) | context/compaction notice |
| [`src/components/chat/UsageLine.tsx`](src/components/chat/UsageLine.tsx) | tokens/cost line |
| [`src/components/chat/MessageMeta.tsx`](src/components/chat/MessageMeta.tsx) | timestamps/model metadata |
| [`src/components/chat/constants.ts`](src/components/chat/constants.ts) | shared labels/format helpers |
| [`src/components/dialogs/index.ts`](src/components/dialogs/index.ts) | dialog exports |
| [`src/components/dialogs/CustomizeDialog.tsx`](src/components/dialogs/CustomizeDialog.tsx) | responsive six-page Customize panel | skills, plugins, MCPs, rules, compact grouped tools, voices; counts, sticky filters, detail/add/rule forms |
| [`src/components/dialogs/SettingsDialog.tsx`](src/components/dialogs/SettingsDialog.tsx) | provider, engine, workspace, permissions, projects on/off, SDK |
| [`src/components/dialogs/ExportDialog.tsx`](src/components/dialogs/ExportDialog.tsx) | DMC export or baked-film delivery |
| [`src/components/dialogs/NewProjectDialog.tsx`](src/components/dialogs/NewProjectDialog.tsx) | video title/canvas/engine; in projects mode, new project vs standalone video |
| [`src/components/dialogs/LibraryDialog.tsx`](src/components/dialogs/LibraryDialog.tsx) | shared library browser; shows the DMC Data path with Open folder / Refresh |
| [`src/components/dialogs/VoicesPanel.tsx`](src/components/dialogs/VoicesPanel.tsx) | voice engine/model/catalogue |
| [`src/components/dialogs/PluginsPanel.tsx`](src/components/dialogs/PluginsPanel.tsx) | plugin cards and jobs |
| [`src/components/dialogs/McpsPanel.tsx`](src/components/dialogs/McpsPanel.tsx) | MCP cards, secrets, test |
| [`src/components/dialogs/SetupPanel.tsx`](src/components/dialogs/SetupPanel.tsx) | readiness checks; DMC Data folder, Reel Studio Python/Pillow/NumPy status and click-only install |
| [`src/components/dialogs/UsageDialog.tsx`](src/components/dialogs/UsageDialog.tsx) | Analytics page | KPI tiles, validated time stack, 14-day spend/requests chart with hover, per-video table, conversations, recent requests, all-projects view; styles in [18-analytics.css](src/styles/18-analytics.css) |
| [`src/components/dialogs/ShortcutsDialog.tsx`](src/components/dialogs/ShortcutsDialog.tsx) | keyboard reference |
| [`src/components/dialogs/EngineGuide.tsx`](src/components/dialogs/EngineGuide.tsx) | engine explainer |
| [`src/components/dialogs/Toasts.tsx`](src/components/dialogs/Toasts.tsx) | toast stack |

**Engines and utilities**

| File | Responsibility |
| --- | --- |
| [`src/engine/render.ts`](src/engine/render.ts) | Canvas 2D scene renderer |
| [`src/engine/exporter.ts`](src/engine/exporter.ts) | WebCodecs/Mediabunny export |
| [`src/engine/html.ts`](src/engine/html.ts) | HTML layer rasterization |
| [`src/engine/audio.ts`](src/engine/audio.ts) | Web Audio soundtrack/effects clock |
| [`src/engine/assets.ts`](src/engine/assets.ts) | image/video cache |
| [`src/engine/depth.ts`](src/engine/depth.ts) | cube/mesh projection |
| [`src/lib/api.ts`](src/lib/api.ts) | typed REST/SSE client (projects, render probe, skills, chats) |
| [`src/lib/scene-timing.ts`](src/lib/scene-timing.ts) | typed wrapper over `filmTimeline` |
| [`src/lib/chatLabels.ts`](src/lib/chatLabels.ts) | tool/event labels |
| [`src/lib/format.ts`](src/lib/format.ts) | timecode, bytes, title helpers |
| [`src/lib/workspaces.ts`](src/lib/workspaces.ts) | video-first view of projects: `videoEntries()`, `soloVideos()`, `userProjects()`, `videoLabel()`; keeps workspace folders out of the user-facing title |
| [`src/lib/markdown.ts`](src/lib/markdown.ts) | sanitized chat markdown; every line is consumed, so a table header that arrives before its separator row renders as text instead of freezing the pane |
| [`src/lib/highlight.ts`](src/lib/highlight.ts) | code highlighting |
| [`src/lib/shiki.ts`](src/lib/shiki.ts) | Shiki highlighter setup |
| [`src/lib/transcript.ts`](src/lib/transcript.ts) | chat transcript shaping |
| [`src/lib/export-size.ts`](src/lib/export-size.ts) | estimated export size |
| [`src/lib/clipboard.ts`](src/lib/clipboard.ts) | layer copy/paste |
| [`src/lib/effort.ts`](src/lib/effort.ts) | reasoning-effort options |
| [`src/lib/hardware.ts`](src/lib/hardware.ts) | capability detection |

**Styles (`src/styles/`)**

`styles.css` imports the ordered sheets:
`00-hermes`, `01-base`, `02-layout`, `03-stage`, `04-chat`, `05-inspector`,
`06-dialogs`, `07-toasts`, `08-polish`, `09-ui`, `10-logs`, `11-chat-cc`,
`12-timeline`, `13-left-panel`, `14-dashboard`, `15-center`, `16-export`,
`17-plugins-mcp`, `18-analytics`. Each owns one surface; add a rule to the sheet
that owns the component rather than appending cross-cutting overrides.

### 13.6 Scripts (`scripts/`)

| File | Responsibility |
| --- | --- |
| [`scripts/build-vendor.mjs`](scripts/build-vendor.mjs) | builds `public/vendor/react-runtime.js` |
| [`scripts/runtime-entry.jsx`](scripts/runtime-entry.jsx) | vendor runtime entry (React, motion, Lucide, shadcn) |
| [`scripts/browser-render.mjs`](scripts/browser-render.mjs) | headless Chrome CDP frame capture; encodes limited-range H.264 `yuv420p` tagged BT.709 |
| [`scripts/preview-scene.mjs`](scripts/preview-scene.mjs) | one-scene CLI preview |
| [`scripts/release.mjs`](scripts/release.mjs) | build + NSIS/portable ASAR artifacts, `release.json` |
| [`scripts/after-pack.mjs`](scripts/after-pack.mjs) | Oxc minification/mangling + `app.asar` integrity refresh before fuses |
| [`scripts/test.mjs`](scripts/test.mjs) | isolated server suite, then Vitest |
| [`scripts/predev-keys.mjs`](scripts/predev-keys.mjs) | dev key bootstrap |
| [`scripts/keys-dev.cjs`](scripts/keys-dev.cjs) | dev key helper |
| [`scripts/bench/tools.mjs`](scripts/bench/tools.mjs) | tool/engine benchmark suite |
| [`scripts/bench/render.mjs`](scripts/bench/render.mjs) | render benchmark |
| [`scripts/bench/preview.mjs`](scripts/bench/preview.mjs) | preview benchmark |
| [`scripts/dev/ui-preview-server.mjs`](scripts/dev/ui-preview-server.mjs) | throwaway server with a chat transcript for visual checks |
| [`scripts/dev/ui-baked-preview.mjs`](scripts/dev/ui-baked-preview.mjs) | throwaway server with a registered baked MP4 |

### 13.7 Tests

Server suite (`server/test/`, `node --test`):

| File | Covers |
| --- | --- |
| [`alignment.test.mjs`](server/test/alignment.test.mjs) | character alignment → word timings |
| [`attachments.test.mjs`](server/test/attachments.test.mjs) | slash-attached skills as turn instructions |
| [`audio-duck.test.mjs`](server/test/audio-duck.test.mjs) | music ducking under narration |
| [`audio.test.mjs`](server/test/audio.test.mjs) | recipe sound, mixing |
| [`baked-render.test.mjs`](server/test/baked-render.test.mjs) | skill MP4 becomes the picture; audio mix |
| [`baked-scenes.test.mjs`](server/test/baked-scenes.test.mjs) | composition import, marker scenes, batch creation, overlays after the film end are not scenes |
| [`blocks.test.mjs`](server/test/blocks.test.mjs) | Canvas UI blocks |
| [`chats.test.mjs`](server/test/chats.test.mjs) | video-scoped conversations, adoption of legacy chats, clear/delete semantics |
| [`checkpoint-restore.test.mjs`](server/test/checkpoint-restore.test.mjs) | restore semantics |
| [`checkpoints.test.mjs`](server/test/checkpoints.test.mjs) | checkpoint id confinement |
| [`customize.test.mjs`](server/test/customize.test.mjs) | skills/tools/rules state |
| [`edit-ambiguous.test.mjs`](server/test/edit-ambiguous.test.mjs) | ambiguous snippet handling |
| [`elevenlabs.test.mjs`](server/test/elevenlabs.test.mjs) | cloud voices/models |
| [`engine-guards.test.mjs`](server/test/engine-guards.test.mjs) | engine mismatch guards |
| [`engine-policy.test.mjs`](server/test/engine-policy.test.mjs) | app-only vs skill engines |
| [`engine-switch.test.mjs`](server/test/engine-switch.test.mjs) | engine choice while empty |
| [`files-card.test.mjs`](server/test/files-card.test.mjs) | change cards keep old names |
| [`film-export.test.mjs`](server/test/film-export.test.mjs) | whole-film export budget stays integral and bounded |
| [`fuzzy.test.mjs`](server/test/fuzzy.test.mjs) | snippet matching |
| [`import-audio.test.mjs`](server/test/import-audio.test.mjs) | audio import fallbacks |
| [`layer-mute.test.mjs`](server/test/layer-mute.test.mjs) | mute/solo semantics |
| [`lint-motion.test.mjs`](server/test/lint-motion.test.mjs) | an opacity-0 entrance that never animates opacity is reported |
| [`library.test.mjs`](server/test/library.test.mjs) | shared library storage, external folder add/delete sync |
| [`studio-library.test.mjs`](server/test/studio-library.test.mjs) | legacy library migration, folder skeleton, generated reel-guide upgrade |
| [`analyze-audio.test.mjs`](server/test/analyze-audio.test.mjs) | duration/silence/speech windows and path confinement for `analyze_audio` |
| [`library-watch.test.mjs`](server/test/library-watch.test.mjs) | external add/delete reaches the app through the watcher |
| [`logs.test.mjs`](server/test/logs.test.mjs) | redaction and streaming |
| [`loudness.test.mjs`](server/test/loudness.test.mjs) | the finished mix reaches −14 LUFS with a true-peak ceiling |
| [`motion.test.mjs`](server/test/motion.test.mjs) | keyframes and easings |
| [`narration-silence.test.mjs`](server/test/narration-silence.test.mjs) | silence removal edge cases |
| [`narration-wiring.test.mjs`](server/test/narration-wiring.test.mjs) | resolved narration paths |
| [`narration.test.mjs`](server/test/narration.test.mjs) | silence interval parsing |
| [`pixabay.test.mjs`](server/test/pixabay.test.mjs) | stock search |
| [`plugins-mcps.test.mjs`](server/test/plugins-mcps.test.mjs) | plugin/MCP lifecycle |
| [`provider.test.mjs`](server/test/provider.test.mjs) | provider migration/validation |
| [`read-memo.test.mjs`](server/test/read-memo.test.mjs) | unchanged reads |
| [`render-and-conflict-fix.test.mjs`](server/test/render-and-conflict-fix.test.mjs) | forced saves and revision conflicts |
| [`review-doc.test.mjs`](server/test/review-doc.test.mjs) | review findings |
| [`review.test.mjs`](server/test/review.test.mjs) | review passes |
| [`route-imports.test.mjs`](server/test/route-imports.test.mjs) | route helper imports |
| [`scene-depth.test.mjs`](server/test/scene-depth.test.mjs) | document depth |
| [`scene-doc.test.mjs`](server/test/scene-doc.test.mjs) | HTML vs React mounting |
| [`scene-resolution.test.mjs`](server/test/scene-resolution.test.mjs) | scene id resolution |
| [`sdk-sidecar.test.mjs`](server/test/sdk-sidecar.test.mjs) | sidecar format |
| [`sdk-update.test.mjs`](server/test/sdk-update.test.mjs) | version comparison |
| [`search-tools.test.mjs`](server/test/search-tools.test.mjs) | grep-style search |
| [`secrets.test.mjs`](server/test/secrets.test.mjs) | key storage |
| [`server-startup.test.mjs`](server/test/server-startup.test.mjs) | route factories load |
| [`sfx-engine.test.mjs`](server/test/sfx-engine.test.mjs) | procedural effects |
| [`skill-catalog.test.mjs`](server/test/skill-catalog.test.mjs) | catalogued packages incl. Stickman |
| [`skill-install.test.mjs`](server/test/skill-install.test.mjs) | install naming |
| [`skill-upload.test.mjs`](server/test/skill-upload.test.mjs) | folder uploads preserve assets |
| [`skills.test.mjs`](server/test/skills.test.mjs) | shipped skills |
| [`sound-switch.test.mjs`](server/test/sound-switch.test.mjs) | SFX off blocks billing |
| [`spec.test.mjs`](server/test/spec.test.mjs) | fresh project shape |
| [`stock-download.test.mjs`](server/test/stock-download.test.mjs) | resumable downloads |
| [`store.test.mjs`](server/test/store.test.mjs) | path confinement and persistence |
| [`storyboard-timing.test.mjs`](server/test/storyboard-timing.test.mjs) | each contact-sheet tile shows the moment printed on it |
| [`turn-input.test.mjs`](server/test/turn-input.test.mjs) | streaming turn input stays open while background work is live; a stop follow-up wakes it |
| [`usage-overview.test.mjs`](server/test/usage-overview.test.mjs) | cross-project totals and per-video ledger join |
| [`voice-fallback.test.mjs`](server/test/voice-fallback.test.mjs) | ElevenLabs without a key falls back to local voice/SFX; a non-Latin line switches to a script-capable voice |
| [`voice-cloud-fallback.test.mjs`](server/test/voice-cloud-fallback.test.mjs) | a failed ElevenLabs take keeps the named local voice and speaks Devanagari in Hindi |
| [`syntax-error.test.mjs`](server/test/syntax-error.test.mjs) | caret formatting |
| [`thinking-mode.test.mjs`](server/test/thinking-mode.test.mjs) | thinking controls |
| [`capabilities.test.mjs`](server/test/capabilities.test.mjs) | capability block names missing keys/engines/binaries instead of failing later |
| [`tool-events.test.mjs`](server/test/tool-events.test.mjs) | every tool has a human label |
| [`tool-surface.test.mjs`](server/test/tool-surface.test.mjs) | registered tools match schemas, no removed tool is advertised, web policy follows Settings |
| [`tool-limits.test.mjs`](server/test/tool-limits.test.mjs) | no silent truncation |
| [`tool-parity.test.mjs`](server/test/tool-parity.test.mjs) | every offered tool has an executor |
| [`url-safety.test.mjs`](server/test/url-safety.test.mjs) | SSRF refusals |
| [`usage.test.mjs`](server/test/usage.test.mjs) | peak/off-peak pricing |
| [`usage-time.test.mjs`](server/test/usage-time.test.mjs) | tool/render time vs the rest of a turn |
| [`videos.test.mjs`](server/test/videos.test.mjs) | multi-video saves |
| [`write-hook.test.mjs`](server/test/write-hook.test.mjs) | scene writes that can never become visible are refused before rendering |
| [`voice-engine.test.mjs`](server/test/voice-engine.test.mjs) | cloud voice availability |
| [`voice.test.mjs`](server/test/voice.test.mjs) | machine engines |
| [`web-and-audio-fixes.test.mjs`](server/test/web-and-audio-fixes.test.mjs) | web search and audio fixes |
| [`web-document.test.mjs`](server/test/web-document.test.mjs) | virtual clock and sandbox |
| [`web-render.test.mjs`](server/test/web-render.test.mjs) | seek protocol |
| [`helpers.mjs`](server/test/helpers.mjs) | shared temp-home fixture |

Client unit tests (`src/lib/`):

| File | Covers |
| --- | --- |
| [`aspect.test.ts`](src/lib/aspect.test.ts) | aspect-ratio math |
| [`effort.test.ts`](src/lib/effort.test.ts) | effort mapping |
| [`export-size.test.ts`](src/lib/export-size.test.ts) | export size estimate |
| [`film-timeline.test.ts`](src/lib/film-timeline.test.ts) | baked cut mapping, proportional fallback |
| [`format.test.ts`](src/lib/format.test.ts) | time/byte formatting |
| [`markdown.test.ts`](src/lib/markdown.test.ts) | chat markdown, including a table that is still streaming |
| [`workspaces.test.ts`](src/lib/workspaces.test.ts) | video/project flattening, solo videos and titles |
| [`store-selectors.test.ts`](src/lib/store-selectors.test.ts) | duration/selection selectors |
| [`play.test.ts`](src/state/play.test.ts) | explicit seeks bump `seekVersion`; clock updates do not |

## 15. License

Copyright (c) 2026 DeepMotionCode. All rights reserved. Proprietary and
confidential (`UNLICENSED`); unauthorized redistribution, modification, or
reverse engineering is prohibited.

