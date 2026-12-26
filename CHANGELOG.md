# Changelog

## 2.9.3 — Async DSH Subagents, Ground-Up Files Changed Engine, Live Production Stage & Cross-Video Asset Reuse

- **Official DSH Async Subagents, Background Jobs & Long-Video Resilience.** Mounted `@deepseek-ai/dsh-tool-jobs` (`completionDelivery: 'wakeup'`, `waitTimeoutMs: 30_000`, `maxWaitTimeoutMs: 600_000`), `@deepseek-ai/dsh-workspace-changes`, and `tool-subagent-control` (`interrupt: true`), patched `compaction-basic` (`auto: true`), and raised child subagent `maxTokens` to `64000`. Updated `dsh-driver.mjs` to track active subagents and background jobs with a `750ms` wakeup grace period and bounded `max-tokens` continuation (`MAX_TOKEN_CONTINUATIONS = 3`), preventing premature `"Interrupted before finishing"` stops when the parent waits for parallel subagents.
- **Rebuilt Files Changed Diff Engine.** Replaced the legacy checkpoint-vs-active-scenes diff with a byte-for-byte disk snapshot before vs after each turn. Eliminates phantom deletions of untouched scenes from other videos in the same project, ignores `project.json` metadata churn (`rev`, `updatedAt`, `render`, `activeVideoId`), hides boilerplate `nodes: []` scene JSON files when authored `.html`/`.tsx` exists, and calculates exact Myers unified diff line counts.
- **Live Studio Production Stage (Generic Tips Carousel Removed).** Replaced the static preview tips carousel and background LLM call with a live production stage showing build phase, elapsed timer, progress bar, canvas/fps/duration/voice/audio pills, clickable **Scene Pipeline** cards, and clickable **Active Crew** chips across Dark and Light themes.
- **Synced Real-Time Usage Across Root & All Subagents.** Serialized usage writes, priced subagent turns using each child's model, excluded the current message on resume to prevent double-counting, and emitted `projectTotals` on every live SSE `usage` event so both the assistant response footer and AppFooter stay accurately synchronized.
- **Locked Official DeepSeek Endpoint & Title Skeleton Fix.** Locked Official DeepSeek to DSH's native `deepseek-official` adapter (`https://api.deepseek.com/anthropic`, Messages protocol with prompt caching, Files API, and mid-conversation tool updates) and removed the redundant `API endpoint` selector from Settings (Custom Provider endpoint controls remain untouched). Fixed left-panel and TopBar title flex collapse so a crisp shimmering skeleton displays while generating titles instead of blank space.
- **Cross-Video Asset Reuse Setting.** Added **Reuse assets from existing videos** (enabled by default) right under **Save assets to global library** in Settings → Stock, allowing new videos to safely reuse SFX, music, and media from existing DMC projects even when global library saving is disabled.

## 2.9.2 — Real-Time DSH Events, 64K Output Ceiling, Auto-Rename Safety, Official `todo_write` Steps & Tool UI Polish

- **Real-Time DeepSeek Harness Streaming & Fixed Thinking Timers.** Added an in-process `agent/assistant-stream` bridge (`16ms` coalescing) from `dmc-studio-guard` into `agent-sdk.mjs` with per-attempt reconciliation so thinking, reply text, and tool calls stream smoothly with zero duplicate replies and zero empty phantom `Thought` rows. Fixed thinking timers continuing to count after completion (`done: true` + real `ms >= 1`), fixed `tool` `status: 'start'` and `mcpServer` metadata, extracted DSH image results safely, normalized all DSH tool names/args (`str_replace_editor`, `apply_patch`, `team_task_*`, goal & agent controls), and wired `subagent/catalog`, `subagent/descriptor`, `agent-preset/selected`, `llm/retry`, compaction, `plan_mode`, and `goal_state`.
- **Fixed Mid-Video Stops (`max-tokens` at `8000`).** Raised the default and maximum output ceiling from legacy `8000`/`16000` to `64000` across settings, profile builder, driver, and `resolveTurnMaxTokens` so high-effort DeepSeek reasoning plus multi-scene tool calls never truncate mid-reasoning. Added bounded auto-continuation (up to 2 attempts) on `max-tokens`, honest resumable paused terminal state (`reason: 'max_tokens'`, `resumable: true`, unfinished plan stays `paused` instead of `done`), and raised `initializeTimeoutMs` from `45_000` to `90_000`.
- **Fixed Auto-Rename Scene-Wipe Bug.** Replaced `saveProject(projectId, afterVid.project)` (missing `scenes` argument) inside `applyUnifiedSessionTitle` with a locked metadata-only `renameProjectTitle()` helper, and hardened `saveProjectUnlocked()` to preserve existing active scenes and skip pruning whenever `scenes === undefined`.
- **Official DSH `todo_write` Steps Card Alignment.** Mounted `@deepseek-ai/dsh-tool-todo` conditionally on `showLiveSteps !== false` with `reminder: { enabled: true, intervalSteps: 10 }`, added `todo_write`/`TodoWrite` to `HIDDEN_PLAN_TOOLS` (no duplicate raw rows), disallowed `todo_write` in subagents, updated prompts to clean DSH tool names with zero em-dashes, and updated `LiveStepsCard.tsx` to keep unfinished paused/stopped/failed plans expanded with accurate `Paused after ...` labels.
- **Zero-Cutoff Tool Row & Group UI.** Allowed `.cc-tool-head`, `.cc-tool-group-head`, `.cc-group-chips`, and `.cc-head-right` to wrap gracefully on narrow chat widths (`299px`+), removed fixed `58%`/`180px`/`224px` caps so chips and borders never slice mid-pill, preserved `#L` line ranges, and eliminated the redundant `Created N` chip on pure `"Created N files"` group headers.

## 2.9.1 — Packaged Desktop App DSH Boot & Runtime Fix

- **Fixed `dsh profile "sdk-minimal": JSON-RPC input closed` in Installed Desktop App (3 Root Causes).**
  1. **Unpacked runtime dependencies:** In `v2.9.0`, `asarUnpack` only unpacked `node_modules/@deepseek-ai/**/*` while leaving transitive ESM/CJS dependencies (like `yaml`, `zod`, `commander`, `chokidar`, `openai`, `@mariozechner/pi-ai`, and `ajv`) inside `app.asar`, where Node under `ELECTRON_RUN_AS_NODE=1` could not resolve them. Standalone now unpacks `node_modules/**/*` while pruning unused DSH Office/Web-UI/Experimental/CUA packages and `win32-arm64` binaries.
  2. **Synced stripped peer/transitive DSH packages:** `electron-builder` v26 strips `peerDependencies` from its packed dependency graph, leaving 27 required `@deepseek-ai/*` and runtime packages missing. `scripts/after-pack.mjs` now runs `syncDshUnpackedDeps()` after packaging to restore every reachable dependency, peer dependency, and optional dependency from `@deepseek-ai/dsh`, `dsh-sdk-client`, and `dsh-sdk-protocol` into `app.asar.unpacked/node_modules/`.
  3. **Pinned Electron `44.11.5` (Node `24.22.3`):** `@deepseek-ai/dsh-app-boot`'s native `node-addon-require-builtin` addon enforces an exact Electron V8 runtime fingerprint allowlist that excludes Electron `45.8.2` while explicitly supporting `44.11.5` (Node `24.22.3`, Chromium `152`). Electron is now exact-pinned to `44.11.5`, and `scripts/check-deps.mjs` skips exact-pinned specs (`=== PINNED ===`) so `deps:update` never bumps `electron` or `@deepseek-ai/dsh*` off validated versions.
- **Modular Edition Kept Lean.** Excluded `node-pty` and restricted Modular `asarUnpack` strictly to TypeScript 7, DMC plugins, scripts, skills, and `dmc-engine`.
- **Packaged DSH Boot Smoke Test in Release Pipeline.** `scripts/release.mjs` now verifies `node_modules/yaml/package.json` exists in `app.asar.unpacked` and runs a real `DeepSeekHarness.start()` `sdk-minimal` handshake using the actual packaged `DeepMotionCode.exe` (`ELECTRON_RUN_AS_NODE=1`) and a generated turn overlay before building the Standalone installer.

## 2.9.0 — DeepSeek Harness SDK, Unified Plugin-First UI, `/plan` & `/goal`, Anthropic Prompting & Composer Fixes

- **Full Migration to DeepSeek Harness SDK (`@deepseek-ai/dsh@0.3.0-rc.5`).** Replaced `@anthropic-ai/claude-agent-sdk` with the customizable, token-lean DeepSeek Harness runtime (`sdk-minimal` + loopback credential proxy + `dmc-studio-guard` Cordis plugin), defaulting to DeepSeek's official OpenAI-compatible endpoint (`https://api.deepseek.com/v1/chat/completions`) with optional native DeepSeek and custom OpenAI/Anthropic providers. Split DMC MCP tools into eager `dmc_core` and on-demand `dmc_extra` (`0` baseline tokens until requested), and switched permission presets to official DSH `read-only`, `workspace-write`, and `danger-full-access`.
- **Official `/goal`, `/plan`, `/compact` & `/file` Slash Commands.** Mounted `@deepseek-ai/dsh-goal`, `@deepseek-ai/dsh-goal-round-driver`, `@deepseek-ai/dsh-command-goal`, `@deepseek-ai/dsh-tool-goal`, and `@deepseek-ai/dsh-plan-mode` alongside `@deepseek-ai/dsh-command-compact`. Removed all 13 legacy Claude Agent SDK slash commands, added clean verbatim slash routing (zero `<turn_context>` corruption, instant `$0.00` state-only commands), and rendered full Markdown plans inside `AskUserQuestion` for **Approve** / **Keep planning** review.
- **Unified Plugin-First Architecture (Skills & MCPs inside Plugins).** Consolidated Skills, Plugins, and MCP servers into one **Plugins** tab inside **Customize** (`Plugins`, `Rules`, `Tools`), unified `/` menu entries under a single **Plugins** group with bare kebab-case skill slugs, and wired DSH's native `excludedSkills` filtering so disabled, unready, inline, and external-agent skills stay excluded cleanly.
- **Anthropic-Style Natural Skill Discovery & User Priority.** Refined `DMC_SYSTEM_APPEND`, `skillsPrompt()`, `pluginsPrompt()`, `mcpsPrompt()`, and bundled skill frontmatters (`rea-video`, `modern-web-guidance`, `threejs-skills`, `webapp-testing`, `shot-director`) in calm outcome-based Anthropic style with zero em-dashes. The agent now naturally loads matching skills even when the user does not name them or already gives detailed instructions, always prioritizes the user's explicit direction, and respects explicit opt-outs immediately.
- **Unified `session/title`, Agentic Teamwork, Accurate PKT Usage & Balance Delta.** Synced chat and video titles from DSH's single LLM-backed `session/title` stream with subtle skeleton shimmer, added unified **Agentic Teamwork** (`@deepseek-ai/dsh-agent-team` + `dsh-tool-agent-team`) under **Ultra Motion**, persisted per-call usage (root + subagents) immediately so mid-turn restarts never reset totals, and added live DeepSeek balance delta tracking with PKT peak/off-peak pricing.
- **UI Polish: Hover Tooltips, Centered Boot Screen & Composer Scroll Fix.** Moved **Ultra Motion** and **Agentic Teamwork** multi-line descriptions into crisp portaled hover/focus tooltips with single-line titles, redesigned `.boot-screen` as a centered dark/light glass loader with hairline shimmer bar, and removed the markdown div-swap in `Chat.tsx` so long pasted prompts keep `<textarea>` mounted with zero scroll reset or double-click caret jump.

## 2.8.0 — Official TypeScript 7 Checker, 6 Official Skills, DeepSeek V4.1 Optimization, Anthropic-Style Prompts & Live DOM Review

- **Official TypeScript 7 Code Checker & Fixed Validation Gaps.** Added unified `server/code-check.mjs` powered by official Microsoft TypeScript `7.1.2` (`tsgo` native compiler) with cached DMC ambient declarations (`--ignoreConfig`) for `.tsx`/`.ts` scenes, plus `vm.Script` inline JS syntax, unbalanced `<script>`/`<style>`, offline CSP (`http(s)://` CDN/`@import`), and relative `../src/` checks for `.html` scenes. Fixed `MultiEdit` bypassing `PreToolUse` validation, fixed `lint.mjs` ignoring React `scene.code` and mis-parsing HTML as JSX, and eliminated false-positive `Unexpected token` errors inside `review_video`.
- **Official Modern Default Stack.** Standardized defaults to Hybrid (`auto`): **TypeScript + React 19 + Tailwind CSS v4 (`scenes/<id>.tsx`)** for motion graphics, explainers, typography, and Shorts/Reels, and **Modern HTML5 + Baseline CSS (`oklch()`, `color-mix()`, `@property`, Container Queries) + ES2024+ JS (`scenes/<id>.html`)** for Three.js r188 WebGL and custom `<canvas>` shaders/simulations.
- **6 Official Default Skills Installed (`cinema-motion-craft` Retired).** Installed and adapted **`threejs-skills`** (Three.js r188 + 15 references), **`shot-director`** (cinematography, 22 camera moves, 8 references), **`watch`** (reference-video frame + transcript analysis), **`rea-video`** (reverse-engineering & remake blueprints), **`webapp-testing`** (headless Chromium/Playwright scene testing), and **`modern-web-guidance`** (Chrome/Edge/MDN Baseline CLI + offline DMC reference) directly in `skills/` and `~/.claude/skills/`, while automatically retiring custom `cinema-motion-craft` and keeping DMC's own guide skills.
- **Live Chromium DOM Audit & Transcript-Aligned Review (`watch` + `webapp-testing`).** `scripts/browser-render.mjs` now runs a lightweight live DOM audit (broken `<img>`, severe overflow, runtime console errors) persisted alongside each preview render and surfaced inside `review_video()` (`qualityReport.domIssues`), alongside `timelineSummary` mapping each scene's window to its spoken narration cues and audio counts.
- **Anthropic Claude 4 Style Prompts & Over-Review Convergence.** Rewrote DMC system instructions (`server/sdk-prompt.mjs`) with clean XML boundaries, standalone scene guidance, conservative `<scope_and_hygiene>` rules (no unrequested `README.md`, custom bundlers, or manual FFmpeg muxing), and non-rigid Steps planning (never pre-scheduling `"Fix defects"` / `"Export final MP4"`). Added turn-aware convergence hints on `render_preview` and `review_video` to eliminate endless micro-fix loops.
- **DeepSeek V4.1 Cost Optimization (-68.77%).** Isolated SDK config/telemetry, raised `CLAUDE_CODE_MAX_OUTPUT_TOKENS`, added `provider-proxy.mjs` DeepSeek subagent thinking guards, deferred non-core MCP tool loading (`defer_loading: true`), and tightened `narration_map` payloads — cutting 30s off-peak benchmark cost from `$0.635` to `$0.198` (`3.20x` cheaper).
- **Subagents Dock, Build Insights Reel & Global Numeric Typography.** Fixed stuck `resuming` and duplicate subagent rows, polished `SubagentsDock` and auto-collapsing `Ran N agents` cards, redesigned the Build Insights overlay into a smooth full-width 5-slot peeking horizontal reel with explicit pointer dragging and topic-tailored suggestions, removed duplicate `dev` footer badge and session strip, and applied modern tabular numeric typography globally (`--font-num`).

## 2.7.1 — Generate Short (9:16 Teaser Extraction), Audio Slicing, Preview Toolbar & Clean Tables

- **Generate Short (9:16 Vertical Teaser Without Scratch Rebuild).** Landscape videos with editable scenes now offer a **Generate Short** workflow right in the bottom-right corner of the Preview bar (with a custom vertical-reel play icon). It clones the primary video's assets, theme, scenes, and audio into a new `1080×1920` workspace (leaving the original landscape video 100% untouched), pre-reframes Canvas 2D layers into 9:16 safe zones, preserves React/HTML scene source verbatim, strips stale 16:9 baked renders, and runs a surgical adaptation turn honoring your **Voiceover** (`Keep Primary` / `New Teaser VO` / `No Voiceover`), **Scenes** (`Primary Scenes Only` / `Allow Hook / CTA`), **Target Length**, optional **Teaser Focus**, and **Auto-adjust with AI** toggle.
- **Non-Destructive Audio Trimming & Slicing (`move_sound`).** Extended `move_sound` with `trim`, `duration`, and `duplicate` so the agent can slice highlight beats from a single voiceover take without re-recording or losing the original clip.
- **Compact TopBar Aspect Chip & Dialog Polish.** Shortened the TopBar aspect ratio chip from `ASPECT RATIO 16:9` (~163px) to a compact `16:9` (~81px) pill so narrow desktop widths stay uncluttered, and unified `Generate Short` dialog mode cards with native `dialog-form` borders and badge spacing across Dark and Light themes.
- **Minimal Reference-Style Chat Markdown Tables.** Removed the `Table` label bar above AI response tables in chat, leaving a crisp rounded card with clean header shading, horizontal-only dividers, bold first-column row labels, breathable top-aligned padding, smooth inner horizontal scroll, and a subtle hover-only top-right copy icon button across Dark and Light themes.

## 2.7.0 — Standalone & Modular Editions, Runtime Packs, Geist Mono Typography, Voiceover Toggle & Latest SDK/Deps

- **Dual Editions: DeepMotionCode Standalone & DeepMotionCode Modular.** Both installers build identically from the same codebase — the only difference is bundled binaries. **Standalone** (`DeepMotionCode-2.7.0-x64.exe`, ~245 MB, 40 MB smaller than v2.6.3) bundles Claude Agent SDK `0.3.353` & FFmpeg. **Modular** (`DeepMotionCode-Modular-2.7.0-x64.exe`, ~109 MB, 62% smaller) ships without bundled binaries and opens a Light/Dark-themed setup gate until **Essential Runtime** is installed. Pruned unused `lucide-static`, `@fontsource`, and non-JS `gl-transitions` assets from `app.asar` and switched to `-mx=5` archive compression.
- **3 Cumulative Runtime Packs (`Essential Runtime`, `Standard Studio`, `Complete Pro Suite`).** Modular pack manager in **Settings → System** (and on Modular's first-launch gate) with live detection for Claude Code CLI, FFmpeg (`winget`/Scoop/Chocolatey/PATH), Edge/Chrome, Git Bash, Whisper, Python 3, Pillow/NumPy, and optional specialty libraries — with official download links, copyable `winget`/PowerShell commands, fixed single-line **Re-check Machine** button with session sync & toast feedback, Light/Dark theme toggle on the Setup Gate, and a third-party link disclaimer.
- **Global `Geist Mono` Typography.** Bundled offline **`Geist Mono`** (with `JetBrains Mono` fallback and `tabular-nums`) as the global `--mono` / `--font-mono` / `.mono` typeface and replaced hardcoded `ui-monospace` stacks across stylesheets so counts (`4/4`, `7/7`), paths, commands, timestamps, and code blocks render crisply everywhere.
- **Maintainer Playbook & Dependency Utility.** Added [`MAINTAINER.md`](./MAINTAINER.md) documenting dual-edition releases, SDK/dependency upgrades, C# 5 installer rules, and copy-paste commands for future chats, plus `scripts/check-deps.mjs` (`npm run deps:check` / `deps:update` / `verify` / `release:standalone` / `release:modular`).
- **Voiceover Master Toggle (`voiceEnabled`).** Added a Settings toggle in **Settings → Voice & SFX → Voiceover** matching **Sound effects**: turning Voiceover off disables `generate_voice`, `generate_narration`, and `generateVoice()`, updates agent capability prompts, and hides voiceover engine controls until re-enabled.
- **Monochrome Studio Installer & Automatic Update Mode.** Redesigned the custom WPF Windows installer (`DmcSetup.cs`) to drop bright blue colors in favor of DeepMotionCode's native Dark/Light monochrome palette with smooth hover feedback, edition badge (`Studio` / `Lite`), dynamic space estimate, and automatic existing-install detection that switches **Install Now** to **Update Now** (or **Reinstall Now**) while preserving API keys, skills, and projects.
- **Android-Style Developer Options & Third-Party Cleanup.** Removed all third-party built-in skills (`lemo-opuscar`, `skill-creator`, `directing-stickman-videos`), plugins, and MCPs. Added **Developer Options** (7 taps on **Build** in **Settings → System → About & Build**), locked `enginePolicy` to **App Engine Only** by default when off, kept **Agent Security / Permissions**, **External Agent Studio**, and **Voices Library** available to normal users, unified **Settings → Developer** monochrome styling, fixed the **Updates & Dependencies** popover overlapping the timeline, and upgraded the **Ultra Motion** toggle to a machined obsidian-bronze pro key.
- **All Dependencies, Electron & Bundled Claude Agent SDK Upgraded.** Updated `@anthropic-ai/claude-agent-sdk` (`0.3.337` → `0.3.353`, native `win32-x64`), `@anthropic-ai/sdk` (`1.23.0`), `@modelcontextprotocol/sdk` (`1.32.3`), `electron` (`45.8.2`), `vite` (`8.4.5`), `typescript` (`7.1.2`), `lucide-react` / `lucide-static` (`1.94.0`), `shiki` (`4.7.0`), `three` (`0.188.0`), `mediabunny` (`1.66.8`), `motion` (`15.0.3`), `tar` (`8.1.12`), `@fontsource/inter` (`5.3.2`), `@types/node` (`26.6.12`), `@types/react` (`19.3.4`), `express` (`5.3.0`), `react` / `react-dom` (`19.3.1`), `ffmpeg-static` (`5.3.0`), rebuilt offline vendor bundles, and synced `dmc-engine` (`2.7.0`).

## 2.6.3 — Ultra Motion Cinematography Gating, Export Redesign, Auto-Resume Subagents & Pro Picker Polish

- **Ultra Motion Mode & Cinematography Engine.** Moved deep cinematography tools (`direct_camera` with multi-shot `shots[]`, Catmull-Rom 3D spline `path[]`, 17 moves, `lens_mm`/FOV, `near`/`far`, DOF, shake, `window.DMCCamera` + `--cam-*` CSS vars), batch `manage_markers`, 2.5D depth/parallax/DOF, and `.glb`/`.gltf` guidance cleanly behind **Ultra Motion** so standard runs stay fast and lean while preserving unified render/preview/export across React, HTML, Canvas 2D, and Hybrid scenes.
- **Compact Pro Effort Picker & Ultra Motion Redesign.** Replaced the slider with a compact, keyboard-accessible segmented pill selector with spring active highlight, restrained neutral trigger, and a signature warm amber-bronze **Ultra Motion** toggle with clear user-friendly copy.
- **Agent-Owned Naming & Antigravity-Style Recent Video Sorting.** Removed prompt-scraping heuristic auto-titles so the agent assigns crisp 2-5 word Title Case English titles via `rename_video` (syncing video, standalone workspace, and untitled chat together), added `Naming...` shimmer while naming is in flight, tracked per-video `updatedAt`, and displayed clean right-aligned compact timestamps (`now`, `1m`, `2d`, etc.) across Left Panel videos and Chat History.
- **3-Mode Fast Export & Resumable Subagents.** Streamlined Export to 3 crisp modes (`Preview` zero-rerender merge, `Fast`, `Max Quality` + `Enhanced Master`) and wired interrupted subagents into automatic retry/resume recovery.

## 2.5.0 — Standalone 5-Field Cron Automations Studio, Director's Eye Visual QA, Cinema Motion Runtime & Unified Chat Events

- **Standalone Automations & 5-Field Cron Engine.** Replaced the basic weekday scheduler and removed `Scheduled` + `YouTube & Visual Effects` from Settings into a dedicated **Automations** studio in the TopBar, featuring a zero-dependency 5-field cron engine (`M H DoM Mon DoW`), recurring and one-shot cadences, live next-run previews, starter templates, real autonomous AI Agent execution, YouTube OAuth/API credentials, Visual Effects settings, Script & Pacing rules, `.claude/scheduled_tasks.json` inspection, execution history logs, and agent `automation_*` MCP tools.
- **Director's Eye Video Inspection (`review_video`) & Cinema Coding Runtime (`DMCKIT`).** Upgraded `review_video` with optional YouTube 9:16 Shorts and 16:9 Long UI safe-zone overlays (`safe_zones`), targeted `timestamps` and HD `full_frame` stills, plus automated ffmpeg freeze-frame, black-frame, and static layout/audio telemetry (`qualityReport`); added frame-locked analytical `spring()`, SVG `drawPath()`, `wordHighlight()`, `typewriter()`, `counter()`, `safeZone()`, and responsive `--dmc-safe-*` CSS variables.
- **Anthropic-Style Directing Playbooks & Complete Tool Event Overhaul.** Expanded `cinema-motion-craft` (`visual-qa-directing.md`, retention curves, SVG + spring + caption recipes) and `dmc-channel-director`, aligned `Write` (`create` vs `update` diffs), `MultiEdit`, `LSP`, `TaskOutput`, and `TaskGet` with official Claude Code SDK hooks, and docked resolved `AskUserQuestion` summaries cleanly inside `Worked for`.
- **Default-Collapsed `Worked for`, Instant In-Place Resume & External Plugin Reference Loading.** Fixed `Worked for` / `Stopped after ...` turns staying expanded by default, implemented Antigravity-style in-place continuation (`extractResumeAnchor`) so interrupted/resumed runs continue seamlessly inside the same `Worked for` card instead of creating a duplicate block, and added `--file` multi-file reference loading across `dmc-engine` and all 9 external-agent guides.
- **Empty-Preview Stacked Tips Carousel, Official On-Demand Packages & Smooth Inner `Worked for` Scroll.** Added an interactive 3D stacked tips carousel with subtle animated illustrations for blank previews, interactive chat approval for official (`three`, `gsap`, `chart.js`, `d3`, `matter-js`, `lottie-web`, `p5`, `manim`) and persistent custom packages, and sealed `Worked for` inner scrolling across Dark and Light themes.

## 2.0.19 — Sticky Chat & Thought Scroll Fixes, Timer Freeze on Stop & Mid-Turn Self-Healing

- **Sticky Prompt Seal & Chat Auto-Scroll Stability.** Removed the `12px` top-gap bleed above pinned user bubbles in `.chat-body` across Dark and Light themes (`Chat.tsx`, `20-apple-polish.css`), preserved `.ag-steps-card` placement without mid-turn jumps during intermediate AI commentary (`partitionLiveStreamSteps`), and prevented collapsing live `Thought` rows from falsely detaching `.chat-body` bottom auto-scroll.
- **Scrollable Completed Thought Box & Live Auto-Scroll Tracking.** Restored a clean bounded scrollable container on expanded completed and live `Thought` / `Context` blocks (`overscroll-behavior: auto`, zero scroll traps), added `ResizeObserver` + upward-wheel/scrollbar intent detection so live streaming thoughts scroll smoothly until the user scrolls up, and preserved live `startedAt` timing across wrapper updates.
- **Stopped Timer Freeze & Stale Running-Step Self-Healing.** Gated `ToolEventRow` and `CompactRow` interval timers strictly on `live === true` so stopped or historical chats never loop elapsed clocks (`182m 45s`), added immediate `freezeLiveSteps` on `stopChat`, implemented frontend/backend stale-message sanitization (`sanitizeCompletedMessage`, `sanitizeStaleMessages`, `finalizeOpenSteps` + `injectMessage`), isolated trailing replies (`trailingReplyContent`), and reinforced Step 0 `update_steps` triggering for multi-step builds.

## 2.0.18 — Single-Scroll Live Chat, Unified Write Diffs, Smart Auto-Naming & Studio Polish

- **Single-Scroll Live Chat & Non-Cramped Thought/Tool Panels.** Removed the nested live event scrollbox so `.chat-body` owns one unified smooth scroll with curved top and bottom fades, kept the live `Steps` card in normal document flow with only the slim 1-line focus bar sticky while running, added immediate upward-wheel and row-expand auto-scroll yield (`0px` yank-back), removed cramped `128px`/`240px` height clamps and wheel traps on expanded Thoughts and tool outputs, and fixed live shimmer visibility across all `Thought` and running tool rows.
- **`Write` Tool File Diffs, Language Badges & Instant `Building` Sync.** Fixed oversized JSON argument truncation and added streaming partial-field extraction so file creation transitions cleanly from `Writing` to `Created <filename>` with file-type badges, `+N -M` line pills, and pre-write snapshot unified diffs (`WriteBody`), plus instant `Building` status badges and real-time Left Panel project syncing.
- **Smart Semantic Auto-Naming, Portaled Overlays, Changes Card & Continuation Steps.** Upgraded `auto-title` to extract clean topic titles instead of raw opening script lines, portaled `Modal` and `UndoConfirmDialog` to `document.body` so image viewers and diffs layer cleanly above timeline and sticky controls, refined `ChangesCard` styling across Dark and Light themes, and strengthened continuation context hints so `"continue"` turns emit structured `update_steps` progress reliably.

## 2.0.17 — Official SDK Question & Permission Docks, Background Task Fixes & Neutral UI Polish

- **Official SDK `AskUserQuestion` Dock & In-Chat Question Card.** Added a docked question prompt above the chat composer (`InteractivePromptDock`) supporting single- and multi-select options, multi-question pagination (`← 1/N →`), 1-line collapse toggle, inline `Other (write your answer)`, `Skip`, `Continue`/`Submit`, and keyboard navigation, paired with an always-visible in-chat `N questions` summary card (`ToolEventRow`).
- **Official SDK Scoped Permission Dock & Minimal Inline Rejections.** Upgraded `canUseTool` (`describePermissionPrompt` / `buildScopedPermissions` / `resolvePermission`) to issue official SDK `PermissionUpdate` rules (`session` conversation scope and `localSettings` project scope), rendered inside a clean docked approval prompt with syntax-highlighted command/path preview, 4 numbered choices, custom denial instructions, and minimal inline `Rejected <target>` rows in chat.
- **Permission Mode Isolation, DeepSeek Endpoint Normalization & Background Task Drawer Fixes.** Isolated Agent SDK sessions from global CLI `~/.claude/settings.json` overrides via `settingSources: ['project', 'local']` plus `ensureUserSkillsPluginBridge()` so `Ask when needed`, `Accept edits`, and `Never ask` enforce reliably, normalized DeepSeek root/`/v1` URLs to `/anthropic` in `provider-proxy.mjs`, fixed `.bg-tasks-drawer` flex alignment clipping and false `"Paused · waiting for your approval"` status during background tasks, added `.vid-title` ellipsis truncation matching scenes, and unified loading/hint colors to neutral `var(--muted)` across Customize, Chat History, Library, and Scheduler dialogs.

## 2.0.16 — Custom Light/Dark Windows Installer, Redesigned What's New Modal, Multi-Stack HTML/CSS/JS Engine & Synced Runtimes

- **Custom Light & Dark Windows Installer & Uninstaller.** Replaced the legacy NSIS wizard with a native WPF custom installer featuring automatic Windows Light/Dark detection plus a live theme switcher, smooth animated progress, wrapped typography with zero clipping, crisp alpha-rounded squircle branding with zero white outlines, silent `/S` / `/D=` support, automatic cleanup of legacy installer entries, and safe preservation of API keys, skills, and video projects.
- **Redesigned What's New Modal & Specific Footer Update Indicator.** Updated the footer update pill to display `Update available · ...` naming the specific app version or skills ready to update, and redesigned **What's New** to showcase the latest version with categorized icon cards while keeping all older releases collapsed by default inside a `Previous versions` accordion.
- **Multi-Stack HTML/CSS/JS Video Engine (Zero Hardcoded Lock-In).** Removed framework lock-in across prompts, skills, and validator rules (`shared/spec.mjs`, `server/web-render.mjs`): scenes now execute pure HTML/CSS/Vanilla JS, CSS keyframes/WAAPI, SVG animations, GSAP timelines, Canvas 2D particles, Three.js WebGL, React, or any loaded skill stack seamlessly inside one deterministic frame-clock renderer (`__seek` / `__dmcSeek` / `dmc:seek`).
- **All Dependencies, Runtime Bundles & Built-In Skills Updated.** Upgraded Electron (`45.6.2`), Vite (`8.4.2`), Motion (`15.0.2`), `@anthropic-ai/sdk` (`1.18.0`), Lucide (`1.89.0`), Shiki (`4.6.1`), `gl-transitions` (`3.7.0`), Fontsource typography (`5.3.1`), `tar` (`8.1.5`), and `@ash_j1997/ffmpeg-mcp-server` (`0.7.3`) alongside `@anthropic-ai/claude-agent-sdk` (`0.3.337`), rebuilt offline vendor bundles, and synced all bundled `anthropics/skills` packages.
- **Codebase Naming Alignment.** Renamed legacy modules, tests, stylesheets, and built-in channel director skill to DeepMotionCode names (`server/routes/youtube.mjs`, `server/youtube-tools.mjs`, `server/test/youtube-routes.test.mjs`, `src/styles/19-light-studio.css`, `skills/dmc-channel-director`) and retired old duplicate skill copies cleanly on startup.

## 2.0.15 — GitHub Releases In-App App Updater, Global & Per-Route Rate Limiting & Bundled Runtime Alignment

- **In-App GitHub Releases Updater (`XTN-xtechnext/DeepMotionCode`).** Added `server/app-update.mjs` and `/api/setup/app/update*` endpoints + UI controls in the Footer Updates popover and `Settings → Setup`. Checks GitHub Releases for new desktop versions, enforces trusted GitHub download hosts, verifies SHA-256 checksums from `SHA256SUMS.txt` / `release.json`, supports live pause/resume/cancel streaming downloads, and launches the verified Windows installer cleanly.
- **Bundled Agent SDK & Separate GitHub Skills Model.** Removed standalone in-app Claude Agent SDK downloading so the bundled SDK and runtimes always ship tested and aligned inside each DeepMotionCode release, while keeping third-party GitHub skills independently updatable in Customize and the Footer popover.
- **Global & Per-Route Rate Limiting + `uiMutationGuard` Defense-in-Depth.** Upgraded `server/ratelimit.mjs` with caller-role-isolated buckets (`app` vs `external`) and route skip filters; wired a global `/api` limiter (`600/min`) alongside dedicated limiters for chat (`30/min` turns, `60/min` actions), exports/renders (`20/min`), automation (`60/min`), setup/update/install jobs (`25/min`), ReelVane (`30/min`), and connection tests (`30/min`), and tightened mutating UI endpoints in `system.mjs` to `uiMutationGuard`.

## 2.0.14 — Closed-Source Hardening, Sealed ASAR + Electron Fuses, Security Audit & Skills/SDK Update Fixes

- **Closed-Source Packaging, ASAR + Electron Fuses & Oxc Minification.** Converted first-party licensing (`LICENSE`, `package.json`, `packages/dmc-engine`, `packages/dmc-claude-plugin`) to proprietary `UNLICENSED`, enabled sealed `app.asar` with selective `asarUnpack` binaries/scripts/CLI, enabled `@electron/fuses` (`enableEmbeddedAsarIntegrityValidation`, `onlyLoadAppFromAsar`, `enableCookieEncryption`, `enableNodeOptionsEnvironmentVariable: false`, `enableNodeCliInspectArguments: false`, `grantFileProtocolExtraPrivileges: false`), added `scripts/after-pack.mjs` to minify & mangle first-party `.mjs`/`.js` modules with Oxc and refresh Windows `ELECTRONASAR` integrity PE resources, locked `--dev` / DevTools out of packaged `.exe` builds, and bridged `dmc-engine` CLI transparently into `app.asar`.
- **Full Security Remediation (Server, Desktop, Agent & Headless CLI).** Required `x-dmc-token` across non-browser `GET /api/*` requests while blocking cross-site `Sec-Fetch-Site`, closed IPv6-mapped/NAT64/6to4/compatible IPv4 SSRF bypasses in `url-safety.mjs`, stripped `PEXELS_API_KEY` / `YOUTUBE_*` / `EXT_*` / `DMC_KEYCHAIN*` secrets from `childEnv`, added strict base64 validation before DPAPI PowerShell execution, expanded `PreToolUse` read/search isolation to `Read|Grep|Glob` against `APP_HOME` vaults and disabled skills, added sandbox CSP + `nosniff` on asset/library file routes, enforced cryptographic single-use `state` nonces on YouTube OAuth callbacks, hardened zip extraction & setup command filtering & numeric backup sorting, and enforced `assertExternalEnabled()` + file-path confinement in headless `dmc-engine` CLI.
- **Skills Loading, Claude SDK Updates & Codebase Cleanup.** Deduplicated GitHub tree checks with folder-tree & CRLF-normalized blob SHA matching so bundled playbooks avoid API rate limits and false-positive updates, kept broken managed SDK recovery automatic (`brokenManagedDirs` + native binary version lockstep + multi-token SRI parsing + registry tarball host validation), fixed Whisper model retry IDs and footer update priority, prevented duplicate Vite `public/` copying in `public/vendor/`, and removed unused `DeepDiveButton.tsx` and stale artifacts.

## 2.0.13 — Antigravity/ChatGPT Chat Tables & Rich Markdown, Timeline Zoom Stability & Studio Polish

- **Rich Chat Markdown & Antigravity/Claude/ChatGPT Tables.** Upgraded `markdown.ts`, `MarkdownHtml.tsx`, and chat styles with editorial tables (`Table` card with `Copy` action, horizontal-only row dividers, column alignments, escaped `|` & inline-code pipe handling), H1-H6 heading hierarchy, `---` dividers, GitHub/Antigravity callouts (`[!NOTE]`, `[!TIP]`, `[!IMPORTANT]`, `[!WARNING]`, `[!CAUTION]`), nested lists and task checklists (`- [x]` / `- [ ]`), strikethrough/highlight/math formatting, and lightweight syntax highlighting inside collapsible code blocks.
- **Timeline Stability, CapCut Polish & Manual Edit Redesign.** Fixed timeline zoom height creeping upward when dragging the zoom slider, upgraded playhead smoothness and sticky ruler/track stacking, added pro `StudioSlider` track controls (`Scene`, `Audio`, `Video` tabs with track `M`/`S` & mix presets), and added loading + equalizer wave playback states on voice preview buttons.
- **Light Theme Contrast & Effort Slider Upgrades.** Refined Light theme token contrast across timeline waveforms, chat code/table cards, and footer indicators, and upgraded Effort / Deep Dive picker with discrete snap dragging and progressive intensity colors.

## 2.0.12 — Root-Cause API Key Persistence Fix, Hardened OS Keychain & DPAPI Upgrade Vault

- **Fixed Sibling API Key Wiping in Packaged Desktop App.** In `server/secrets.mjs`, packaged Electron mode previously returned `{}` from `readSecrets()` because `.env` is intentionally removed under `DMC_KEYCHAIN=1`, causing `setSecret()` to broadcast empty values for every other key (`DEEPSEEK_API_KEY`, `ELEVENLABS_API_KEY`, `PIXABAY_API_KEY`, `CUSTOM_API_KEY`, etc.) whenever any single key was saved — silently deleting sibling keys from `keys.enc` and `keys.dpapi` until the next restart or reinstall. The server now mirrors Electron's keychain-loaded keys via `DMC_KEYCHAIN_NAMES` and sends targeted single-key (`set-secret`) or batch (`set-secrets`) patches without ever clearing untouched keys.
- **Hardened Electron Keychain & Windows DPAPI Vault Across Upgrades & Reinstalls.** `electron/main.mjs` now maintains an authoritative in-memory `keychainState`, backs up `keys.dpapi` to `keys.dpapi.bak`, protects healthy `keys.enc.bak` from being overwritten by unreadable blobs, coalesces DPAPI writes with generation ordering + synchronous quit flush (`waitForDpapiFlush` / `flushDpapiVaultSync`), and automatically reconciles `keys.enc` and `keys.dpapi` across upgrades, reinstalls, Portable ↔ Installed switches, and standalone server runs.
- **Fixed SettingsDialog ElevenLabs Re-Save Loop & Key Hint Consistency.** Fixed missing `setElevenKey('')` clearing after save in `SettingsDialog.tsx`, guarded post-save input clears against concurrent typing, relaxed API key autosave debounce to 850ms, removed duplicate key saves during `Test connection`, fixed External Agent Studio saving typed own keys on Done, and standardized `publicSettings()` masked hints and key sources across all providers.

## 2.0.11 — Preview-Only Fast Workflow, Single-Scene Re-Renders, Auto Skill Discovery & Analyzing Line Ranges

- **Preview-Only Agent Workflow & Parallel Single-Scene Previews.** Removed automatic film export from the in-app agent so the agent renders only previews and the user triggers final exports (standard or Enhanced Master) from DMC's Export button. Upgraded preview rendering to run uncached scenes in parallel, stream-copy assemble the seamless timeline preview (`latest.json`) automatically in under a second even after a single-scene fix, and upgraded `review_video` to inspect rendered previews directly (including fast single-scene `scene_id` review) without needing an export.
- **Fast Audio-First Production Order & Style-Neutral System Prompts.** Reordered system instructions so the agent loads matching creative skills first, locks voiceover/audio timing before authoring visuals (eliminating late-voiceover full re-renders), re-renders only edited `scene_id` scenes on fixes or user revisions, and stripped hardcoded aesthetic defaults from system prompts so design direction comes purely from the user's brief, creativity, or loaded skills.
- **Automatic Creative Skill Discovery & Antigravity `Analyzing` / `Analyzed` Line Ranges (`#L1-160`).** Injected an explicit index of ready creative/design skills into every turn and opened read-only access to installed skill folders. Renamed all file/skill/page reading events to **Analyzing** / **Analyzed** with a custom `analyze` icon, added exact `#L1-160` line-range telemetry for scenes, code files, and skills (`skill-name/SKILL.md#L1-N`), fixed missing `Read` preview details, and kept skill analysis events visible outside collapsed tool groups.

## 2.0.10 — SDK & Skills Auto-Update Reliability, Permissions, Usage Analytics & Logs Polish

- **Reliable Engine & Skills Auto-Updates.** Fixed version comparison so the bundled engine is preferred on equal versions, deduplicated concurrent update jobs, added weighted download/install progress with Windows file-lock recovery, added a **Reset to bundled** recovery action in Setup, and wired footer update popovers with inline **Retry** / **Dismiss**, completion toasts, and immediate auto-update triggers when toggled in Settings.
- **Permissions, Workspace Access & Read-Only Guard.** Exposed clear mode descriptions in the footer Permissions and Workspace access menus, added a `Read only` indicator in the chat header when workspace writes are restricted, and ensured pending permission requests cancel cleanly when a run is stopped.
- **Usage Analytics, Token Pricing & System Logs.** Preserved exact model IDs in Usage & Analytics with a **By model** breakdown, **Copy summary**, and **Reset** controls, fixed per-video time analysis attribution, expanded secret redaction in System Logs, and added live stream dedupe, Pause/Resume, Refresh, `.log` download, and automatic client crash reporting.

## 2.0.9 — Antigravity Message Queue, Smooth Mid-Work Switching & Persistent Files Changed Cards

- **Antigravity-Style Queued Messages Above Composer.** Typing and sending while the agent is actively working now docks follow-up prompts into a sleek **Queued** tray directly above the composer (`QueuedMessages`), complete with inline **Edit**, **Remove**, and immediate **Send** actions plus a queue button beside Stop.
- **Smooth Queue Auto-Drain & Mid-Turn Switch Without Losing Progress.** Queued messages dispatch automatically when the current run finishes normally; clicking **Send** on any queued card gracefully interrupts the active run (`next_message`), saves all steps and changes from the paused turn cleanly (`Paused · moved to your next message`), and starts the next request seamlessly without busy-state collisions.
- **Reliable Per-Turn Files Changed Cards (Including Stop & Interrupt).** Every assistant turn now keeps its own `Files Changed` card visible in history even after user stops, interrupts for a queued message, or follow-up sends, and `agent-sdk` now tracks all non-scene files touched via `Write`/`Edit`/`NotebookEdit` alongside scene diffs across normal completion, user abort, and error paths.

## 2.0.8 — Live Context Window Ring, Seamless Auto-Compaction & Long-Run Turn Recovery

- **Antigravity Context Window Ring & Popover.** Added a live circular progress ring directly beside the composer Send/Stop button (`ContextWindowControl`) showing exact context fill percentage, token counts (`X of Y tokens`), a segmented breakdown bar for **Instructions and tools**, **Conversation**, and **Free** tokens, the auto-compact threshold, and a manual **Compact now** action across both Dark and Light themes.
- **Seamless Mid-Turn Auto-Compaction & Live Timeline Event.** When context approaches capacity during a turn, compaction runs inline without halting execution — rendering a shimmering `Compacting context…` event with live ticking seconds, transitioning cleanly to compact before/after token totals once finished, and updating the live context ring immediately.
- **Turn-Limit & Context-Overflow Recovery (`001` Long-Run Fix).** Fixed SDK error result unwrapping so `max_turns` and `context_overflow` errors never collapse into generic `"Something went wrong on the local server"` failures, raised per-turn step limits for multi-scene builds, and added seamless automatic continuation / compact-and-resume recovery when long sessions hit turn or context limits.

## 2.0.7 — Antigravity Chat Events, File Attachments, Chips, Unified Dropdowns & Studio Polish

- **Unified Antigravity Dropdowns & Clean Context Menus.** Standardized every portal menu, `Select` popover, theme preset list, `@` / `/` command palette, and footer popover on the solid frosted `var(--raised)` surface with neutral monochrome hover/active states, `Video actions` / `Scene actions` section headers, and viewport-aware portal sizing.
- **Antigravity / Claude.ai Tool Events, Failed Rows & Diff Colors.** Replaced yellow tool-failure banners and yellow deletion counters with crisp soft-red (`--danger`) icons, subtle `Failed` badges, red `-N` / deleted diff lines across tool rows, inline diffs, Changes cards, and Review modals, upgraded vector icons & baseline text alignment, and redesigned turn error cards and response footers (`Worked for …`, token usage, timestamp, and Copy).
- **Rich File Attachments, Slash/Mention Chips & Floating Scroll Arrow.** Added support for document/text/PDF/spreadsheet uploads (`PDF`, `DOCX`, `XLSX`, `PPTX`, `TXT`, `MD`, `CSV`, `JSON`) alongside media with Antigravity-style attachment cards in both the composer and pinned/user bubbles, clean monochrome `/` skill & `@` scene/file chips, a centered circular arrow-only scroll-to-latest button, and removed the redundant `Close history` X button.
- **Settings & Customize Fixes + Left Panel Font Calibration.** Removed `All collapsed` from `Conversation steps` (keeping `Default` and `Verbose` matching Antigravity/Claude Code), fixed Customize sidebar tab label vertical centering, improved `AI Provider` `Default` badge contrast, and calibrated Left Panel Video & Scene typography across `12px`, `14px`, and `16px` display scales.

## 2.0.6 — Chat Error & Retry Recovery, Duplicate MCP Guard & Session Self-Healing

- **Fixed `present_artifact` Duplicate MCP Registration Crash.** Prevented `dmcServer()` in `server/agent-sdk.mjs` from registering `present_artifact` twice (from both `TOOL_DEFS` and custom SDK tool definitions), eliminating the `"Something went wrong on the local server"` startup error on every chat turn.
- **Smart Retry, Persistent Dismiss & Next-Message Recovery.** Retrying a failed prompt that made zero progress (`Retry`) now resends the original prompt with its attachments and replaces any empty error placeholder instead of sending `"Continue from where the run stopped"` or creating duplicate user bubbles; `Dismiss` persists across reloads (`POST /api/projects/:id/chats/:chatId/dismiss-error`); sending a follow-up message cleanly retires prior error cards to a muted `moved on` state and feeds prior tool/error context without duplicating the current prompt.
- **SDK Result Error Mapping & Stale Session Self-Healing.** Mapped `SDKResultError` (`errors[]`, `error_max_turns`, `api_error_status`) to actionable messages (`Open Settings` / `Retry` / `Dismiss`), automatically cleared corrupted/stale `sdkSessionId` values on startup failure, and added mtime cache invalidation in `server/secrets.mjs` and `server/settings.mjs` so key/settings updates propagate across processes.

## 2.0.5 — Video Smoothness Engine, Enhanced Master Export, Claude SDK Fixes & Antigravity Chat Events

- **Video Smoothness Engine & Anti-Pixelation Fixes.** Removed `unsharp` ringing over JPEG captures, disabled DirectWrite pixel-snapping hinting and ClearType RGB fringes in Chromium (`--font-render-hinting=none`, `--disable-lcd-text`, dynamic `--force-device-scale-factor`), added sub-pixel text/SVG antialiasing in `finishDoc()`, and enabled `imageSmoothingQuality = 'high'` across the Canvas 2D and fast-headless renderers.
- **Optional Enhanced Master Export (`2× SSAA`).** Added an optional **Enhanced Master** toggle in `ExportDialog`, `export_film` (`enhanced: true`), and `dmc-engine` (`--enhanced`) that renders at 2× supersampled backing pixels (`1.5×` above 1080p) with lossless PNG frames, Lanczos downscaling, dark-glass debanding, and CRF 13 high-profile encoding.
- **Apple / Antigravity Smoothness Craft in System Prompts & Skills.** Updated in-app system instructions and `dmc-scene-engine` / `dmc-external-agent` guides with mandatory GPU transform curves, concentric hairline rings, crisp SVG/HiDPI canvas buffers, and anti-banding rules while keeping design aesthetic/style 100% flexible.
- **Claude Agent SDK, MCP Bridge & Provider Proxy Upgrades.** Combined tool + turn abort signals so *Stop* interrupts active renders immediately, throttled huge `tool_input` JSON deltas, persisted real thought durations and `finalizeOpenSteps` cleanup across normal/abort/error paths, added per-turn MCP server lookup caching, enabled clean upstream HTTP cancellation on client disconnect, and fixed custom OpenAI token usage + effort mapping.
- **Antigravity / Claude.ai Chat Events Overhaul.** Redesigned collapsed and expanded tool rows, thought blocks, context indicators, and multi-tool groups (`Used N tools`) with smooth `AnimatePresence` accordions, rotating chevrons, unified diffs, clean inline copy/open actions, structured MCP cards/lists without raw JSON walls or useless `Arguments` buttons, and full Dark/Light theme parity.

## 2.0.4 — Antigravity UI Precision, Timeline Render Bar & Compact-Screen Layout

- **Timeline Render & Spec Controls + Streamlined TopBar.** Moved `Re-render`, active render `Stop`, and the `1080×1920 · 30fps` spec pill next to the Timeline zoom toolbar, removed the redundant `File` / `Edit` / `View` dropdown group from TopBar, and redesigned the Aspect Ratio switcher pill and menu into sleek frosted monochrome chrome.
- **Full-Screen Small LCD Responsiveness (`1024px–1366px`).** Added container-aware and viewport-clamped workspace columns so the right Assistant / Manual Edit panel never clips off compact displays while keeping preview transport and timeline controls usable.
- **Antigravity Frosted Dropdowns, Hover Scrollbars & Chat Polish.** Unified `.menu` and footer popovers (`Workspace access`, `Permissions`, `Updates`) to neutral frosted glass without blue hover artifacts, converted all app scrollbars (Timeline, Left Panel, Diffs, Chat History, Inspector) to sleek hover-only monochrome bars, fixed `ChatHistory` double-card borders, and added inline `Deep dive` text while removing its hover tooltip.
- **Manual Edit Inspector, Diff Review & Landing Refinements.** Fixed `Inspector` section collapse/expand geometry and neutral badge chrome, unlocked full unclipped horizontal + vertical scrolling inside the `Review changes` modal diff view, fixed `Loop on` hover state inversion, refined `Icons.tsx` chrome glyphs and Left Panel video metadata chips, and polished Landing Page toggles, Bento cards, and Standalone labels.

## 2.0.3 — Contrast, Typography, Seasonal Touches, Apple Redesign & External Agent Studio

- **Dedicated External Agent Studio (`TopBar` → `External Agent`) & Footer `Logs`.** Moved External Agent configuration out of `Settings` into its own Apple frosted header dialog (`Overview`, `Setup`, `Engine`, `Permissions`, `Voice & SFX`, `Search & Media`, `API Keys`, `Limits`), moved `Logs` into a compact footer bar chip, and separated external-agent configuration completely from the app's own Settings with one-time upgrade seeding.
- **Per-Key Isolation (`Shared / Own / Off`) & Strict Settings/Auth Lockdown.** Added independent key mode selection (`Shared` app key, dedicated `Own` `EXT_*` OS keychain/vault key with zero fallback, or `Off`) without ever displaying secret characters, locked `/api/session` strictly to browser/Electron origins, enforced scoped 0600 `agent-token` authentication (`DMC_CALLER=external`, `403 external_settings_locked`), added ownership & rate-limit quotas (`1h` renders / `24h` voice chars), and logged blocked attempts live in the UI.
- **Clean External Prompt & `dmc-external-agent` Skill (`audience: external`).** Replaced the long setup prompt with a concise, leak-free prompt pointing to `dmc-external-agent` while isolating external-only CLI guide skills from the in-app Claude SDK, and upgraded `dmc-engine` CLI (`2.0.3`) with `whoami`, read-only `settings`, `explain`, runtime port discovery, and unified exit codes `0..5`.
- **Appearance Contrast, Typography & Seasonal Touches (`Settings → Appearance`).** Added `Contrast` (`Default` / `Strong` sharpening borders, hairlines, and panels in Dark & Light modes), `Font` (`System UI`, `Inter`, `Sans`), `Font size` (`12px`, `14px`, `16px`), and `Seasonal touches` (`Small holiday details through Jan 1`) with subtle seasonal studio accents.
- **Global Icon Overhaul & Unified Status Pills.** Replaced legacy perforated film-strip and plain rectangle icons with modern Apple SF-style play frames, open-book icons, snowflake, and fit-width controls; unified `Set`, `this machine`, and `Ready` status pills; centered media attachment and chip close buttons; upgraded Landing active model pill, Left Panel `+` add buttons, canvas spec footer, and working Timeline `Fit to width` toggle.
- **Chat UX, Deep Dive, Sticky Prompts & External Agent Cards.** Introduced an icon-only spring-animated Deep dive toggle with instant floating Apple tooltip, circular Send and animated Stop buttons, frosted glass Sticky pinned prompts without terminal chevrons, smooth pointer hover in Chat history, refined playbook skill chips, and a sleek `Managed in Antigravity` card with one-click copy confirmation.
- **Apple Redesign of System, Analytics & Customize.** Redesigned `Settings → System` with grouped macOS-style inset lists and folder icon tiles, locked Analytics header dimensions across project/overview switches with segmented scope controls and tabular KPI cards, added a crisp full-height vertical sidebar divider in `Customize`, and refreshed `Skills`, `Plugins`, `MCPs`, `Rules`, `Tools`, and `Voices` across Dark & Light themes.

## 2.0.2 — Theme Engine Parity, Apple Studio Polish, Split Footer Controls & Flexible Skill Uploads

- **Complete Theme Engine & Contrast Parity.** Replaced all remaining non-semantic teal/green chrome and hardcoded blue accents across layout, stage, chat, history drawer, voices, logs, timeline, and settings with dynamic theme variables (`--accent`, `--accent-soft`, `--accent-line`, `--accent-fg`), fixed muted disabled CTA buttons, and removed all double focus outlines globally.
- **Timeline Playhead, Editor Tabs & Left Panel Upgrade.** Raised the timeline playhead cleanly above the `0s 2s 4s` ruler (`z-index`), vertically centered the Editor `Preview` tab strip, upgraded core icons (`film`, `file`, `folder`, `library`, `save`, `trash`), added `...` portal action menus on Video and Scene rows (removing inline Duplicate clutter), compacted the Left Panel search input, fixed scene count pill spacing, and normalized mixed scene badges to `Hybrid`.
- **Chat Composer, Clean Attachment Cards & Sticky Media Bubbles.** Removed the composer `>` chevron, redesigned the `+` upload button and rounded media attachment cards (hiding internal `assets/` paths), fixed `UserBubble` and pinned sticky prompts to show attached files cleanly without auto-generated path boilerplate, and split the footer Permissions and Workspace access popovers into two dedicated controls with per-mode icons.
- **Settings, Customize, Library Return Flow & Smart Landing Defaults.** Simplified Settings sidebar tabs to clean single-row items with a full-height vertical divider, removed sidebar summary footers and masked API key characters across all providers, redesigned the DeepSeek and ElevenLabs API key sections in Apple frosted card style, aligned the `2 available` refresh button and Landing Page composer pills (`High` effort, `Hybrid` engine, `Auto` aspect ratio), and wired `Settings → Library` so closing Library returns directly to Settings.
- **Flexible Skill & Plugin Package Uploads.** Removed custom video-only / app-only upload blocks and relaxed strict `SKILL.md` filename rules so general Claude Code skills and plugins install cleanly while keeping path-traversal and size safeguards.

## 2.0.1 — Appearance Studio, Theme Presets, Custom Colors & Settings Redesign

- **Appearance Theme Studio & Presets (`Settings → Appearance`).** Added System/Light/Dark mode switching plus 10 curated dark presets (`Default Dark` `#101010`/`#FFFFFF`/`#FFC799`, `Legacy Dark`, `Catppuccin`, `Dracula`, `Everforest`, `Gruvbox Material`, `Nord`, `One Dark Pro`, `Tokyo Night`, `Solarized Dark`) and paired light presets, alongside live custom hex pickers for `Background`, `Foreground`, and `Accent` with automatic surface/contrast derivation.
- **Conversation Steps Detail (`Default` / `Verbose`).** Added `Settings → Appearance → Chat → Conversation steps` to toggle compact vs auto-expanded tool call diffs, outputs, and thinking rows.
- **Settings Apple HIG Redesign & Dedicated Scheduled Tab.** Standardized fixed-height sidebar tabs (`Model`, `Appearance`, `Engines`, `Voice & SFX`, `Web search`, `Stock`, `Scheduled`, `Agents`, `System`, `Library`), fixed all button/dropdown text truncation in `Model`, split `Scheduled` video/script defaults into its own tab, and upgraded `Engines`, `Voice & SFX`, `Web search`, and `Stock` cards with Apple-style selectable cards and toggle switches.
- **Apple Studio Landing Page & Full Prompt Composer.** Transformed the opening screen into an Apple-style Studio Landing Page with capability Bento cards, 3-step workflow strip, full studio prompt composer (auto-growing textarea with Model, Effort, Deep dive, Engine, and Aspect controls), redesigned frosted pill controls, circular Apple Close buttons across all modals/tabs, and global text-truncation guardrails.
- **Official Anthropic Skills & One-Click Chat Skill Artifacts.** Bundled Anthropic's `skill-creator`, `frontend-design`, `canvas-design`, `algorithmic-art`, `theme-factory`, and `web-artifacts-builder`, added `present_artifact` inline cards with one-click ready Skill install in chat, and upgraded Customize skill uploads for `.zip`/`.skill` archives, drag-and-drop folders, and inline `SKILL.md` authoring.

## 2.0.0 — Hybrid Programmatic Engine, Apple-inspired UI, DPAPI Key Vault & Live Updater

- **Hybrid (`auto`) Programmatic Video Generation.** Combines React 19, HTML/CSS, and HTML5 `<canvas>` across scenes or inside a single scene, selected by default for every new video (`1080×1920`, `30 fps`), with matching scene-engine badges in the left panel.
- **Professional Royal Navy Themes & Apple-like Fluid UI.** Dual Dark and Light themes upgraded with translucent frosted surfaces, crisp hairline borders, subtle concentric radii, smooth spring transitions, and compact Timeline lanes for animations, transitions, overlays, and FX.
- **Persistent Windows DPAPI Key Vault & Safe Upgrades.** API keys (`DEEPSEEK_API_KEY`, `CUSTOM_API_KEY`, ElevenLabs, Pixabay, Pexels, YouTube, and MCP secrets) seal into both `keys.enc` and `~/.deepmotioncode/keys.dpapi` (`CurrentUser` Windows DPAPI) shared seamlessly between Electron builds and the local server, backed up with `.bak` recovery and `deleteAppDataOnUninstall: false`.
- **Incremental GitHub Skill Updates & Official Versions.** Compares local Git blob SHAs against upstream GitHub trees to download only modified or added files (reusing unchanged local files instantly), displays official skill versions and incoming version diffs, decouples updates cleanly from skill setup, and supports Pause / Resume / Cancel and auto-updates.
- **Selective Scene Re-Render & Core SDK/Runtime Upgrades.** Upgraded `@anthropic-ai/claude-agent-sdk@0.3.335`, Electron `45.6.0`, folded core guides with Time Budget into system instructions, symlink-safe project write guards, single-scene preview re-rendering, and live Footer Left update status + Footer Right Release History.

## 1.6.15 — universal external-agent automation, Fast headless export, and full engine tool bridge

- **One universal prompt, zero per-agent setup clutter.** **Settings → Automation**
  replaces manual enable toggles, per-agent buttons, and skill-installer forms
  with a single copyable prompt pointing any AI agent to `packages/dmc-engine/cli.mjs`,
  `packages/dmc-engine/SKILL.md`, and DMC’s built-in `skills/` guides.
- **Automatic external-agent detection & live Open links.** `server/agent-detect.mjs`
  identifies calling agents automatically (Antigravity, Claude Code, Hermes,
  Cursor, Codex, Windsurf, Cline, Roo Code, OpenCode, Aider, Gemini CLI, Copilot)
  and **Settings → Automation** shows detected agents and external-agent videos
  with one-click **Open** actions. External-agent ownership (`shared/automation.mjs`)
  renders dynamically in the chat pane, right tab, and `409 external_agent` guard.
- **Built-in system skills updated for both lanes.** `dmc-system-guide`,
  `dmc-scene-engine`, and `dmc-voice-and-audio` now document external-agent CLI
  usage alongside DMC’s in-app tools so external agents read the exact same guides.
- **Fast canvas headless render & export.** `fast-headless/` builds into
  `public/fast-headless/` and drives DMC’s own Canvas 2D renderer inside headless
  Edge/Chrome via `scripts/browser-render.mjs`, with `mixSoundtrack` +
  `muxSoundtrack` audio delivery in `dmc-engine export`. `doctor` now reports
  both `cinematic: true` and `fast: true`.
- **Full engine domain tool bridge.** `server/engine-tools.mjs` exposes the
  closed set of 48 DMC engine operations (`dmc-engine tool <name> --project <id>`
  and `GET /api/automation/tools`, `POST /api/automation/tool`), including Fast
  node/layer/block/icon tools, stock media & shared library, full narration &
  audio analysis (`generate_narration`, `narration_map`, `analyze_audio`),
  `fit_scene_duration`, quality review (`check_project`, `review_scene`,
  `review_project`, `review_video` with contact-sheet paths), and baked-film
  registration/sync/mix (`register_render`, `sync_render_scenes`,
  `mix_render_audio`).
- **Clean `--json` CLI stdout.** `packages/dmc-engine/cli.mjs` sets `DMC_QUIET=1`
  when `--json` is passed so server info logs never corrupt JSON output.

## 1.6.14 — headless voice, music and effects use the app’s engines

- **The engine can speak and sound.** The automation route and CLI now expose
  `voice` and `sound`, plus `import-audio`, `sounds list/move/remove`, and the
  scene/video/canvas/brief operations an external agent needs. Voice and SFX are
  generated by DMC’s existing modules, so the engine, voice, SFX choice and API
  keys are the ones configured in DMC Settings.
- **One timeline placement path.** `server/audio-placement.mjs` is shared by the
  DMC tool and the headless route: frame snapping, voice collision handling and
  effect gain defaults are identical.
- **Voice words are returned** with the asset, so an external agent can sync
  picture to the real timing instead of estimating.
- **No clone.** DMC’s built-in agent skills stay in DMC; the installed Hermes
  skill only carries engine commands and the schema pointer.
- **Verified:** 428 server tests, 40 Vitest tests, real local voice and SFX
  requests through the automation route, and a real CLI voice request.

## 1.6.13 — headless engine access for Hermes

- **One engine, an external agent.** `packages/dmc-engine` is a headless client of
  the installed app: it loads DMC's own project store, scene schema, browser
  renderer and film export, so a project it creates is the same project the
  desktop app opens. It does not import the Claude Agent SDK or copy DMC's agent
  skills.
- **Settings → Automation.** Enable the local handshake, see the engine CLI path,
  install a thin Hermes skill, and disable it again. The skill contains engine
  commands and the schema pointer only; DMC's built-in skills stay in DMC.
- **Hermes-owned films have no DMC chat.** A project marked `agent: hermes` shows
  a read-only empty state with the film and Hermes conversation names. The DMC
  chat route refuses a stale DMC-agent message; scenes, code, timeline and manual
  editing stay available.
- **Shipped complete playbooks are usable before a user copy exists.** A
  read-only shipped package no longer reports `setup_required` merely because
  `installBuiltinSkills()` has not copied it into the user folder yet; loader
  packages with `SETUP_REQUIRED` still wait for setup.
- **No scheduling in DMC.** No cron jobs or uploads are added here; Hermes owns
  those.
- **Verified:** 428 server tests, 40 Vitest tests, `tsc`, production build, a real
  2-second engine render and a film export; the app shows the Hermes chat state
  and the engine-created scene in a real browser.

## 1.6.12 — previews are read, not rebuilt automatically

- **No automatic preview re-render.** The preview pane no longer starts an
  encoder when a project opens, a scene changes, the resolution changes or the
  agent finishes a turn. It reads the previews already on disk; the agent's own
  `render_preview` and `register_render` supply the picture. **Re-render**,
  **Render this scene only**, **Retry those scenes**, the 1080p/480p picker and
  the Stop control remain, but encoding starts only from those explicit actions.
- **Stale clips no longer drive the player.** `preview-scenes` returns only
  clips whose content/duration hash matches the current scene; older renders are
  reported as `stale` and not played. A short old clip was why the playhead
  jumped while the scene became longer, until the agent re-rendered or registered.
  A scene rendered at 1080p is accepted for the 480p setting too.
- **The timeline has a real duration before the render exists.** When there is no
  scene duration and no registered MP4, the ruler now extends to the end of the
  placed narration/music instead of zero, and the empty-state panel stays out of
  the way when audio lanes exist. The playhead scrubs smoothly during a build;
  the scene lane fills in on register/import.
- **Version:** 1.6.12. Server tests 426, Vitest 40, `tsc` and production build
  clean.

## 1.6.11 — accurate review stamps, one film timeline, delivery loudness

- **The contact sheet no longer lies about its frames.** A time-based `fps`
  sampler rounded non-integer intervals onto a later source frame: a 1.333 s
  sheet showed the 3.0 s frame under the 2.67 s stamp. The sampler now selects
  the first frame at/after each interval, so a tile and its printed time are at
  most one source frame apart (verified against coloured one-second bars).
- **Engine overlays stay out of the timeline.** `data-start="0"` was treated as
  “missing”, which moved a full-length captions overlay to 51.68 s; importing it
  made a 51.68 s film a 103.36 s timeline and kept a stray descriptor segment.
  Import keeps explicit zeros, drops a segment that overlaps the picture
  sequence (preferring the shorter scene at the same start), drops segments
  starting at/after the MP4 end, and clamps an overrun. `sync_render_scenes`
  re-probes the MP4 before applying an old descriptor and removes the scene that
  descriptor no longer maps; verified on the real 10-segment HyperFrames project
  → 9 scenes, 51.7 s, descriptor 9.
- **Delivery loudness is automatic.** The mixer measured −22 LUFS on a balanced
  voice/effect mix. `mixSoundtrack` now applies one static gain from the measured
  EBU R128 integrated loudness to −14 LUFS with a −1.5 dBTP limiter when needed.
  Relative levels and dynamics are preserved; no manual `loudnorm` pass or
  preview overwrite.
- **Cloud sound lengths are honest.** A missing duration is reported as the 1.0 s
  default instead of passing silently. A bed longer than the provider’s 30 s cap
  is generated once with looping and extended locally to the requested length,
  instead of requiring a second bed and a hard butt-join. A local recipe now also
  honours the tool’s top-level `duration`.
- **Version:** 1.6.11. Server tests 426, Vitest 37, `tsc` and production build
  clean.

## 1.6.10 — export, sound and narration work on a real reel

- **`export_film` no longer fails before rendering.** The timeout was built from
  a float scene duration (`41.6 × 30 000 = 1 248 000.0000000002`), and
  `AbortSignal.timeout` rejects a fractional delay, so every real export returned
  a generic 500 in about 90 ms. The budget is now integral and bounded; the same
  41.6 s, 17-scene project exports to 1080×1920/30 fps in one pass.
- **Sound generation works without Python.** `scripts/audio_gen.py` is now
  included in the installer, and the JS fallback has its missing `wavBuffer`, so
  a recipe renders a valid 44.1 kHz WAV on a clean install instead of throwing
  `ReferenceError`. The Python engine is recipe-only: its preset table, `--kind`
  renderer and preset list are removed; `--list` is a health probe.
- **Narration keeps the right voice.** An ElevenLabs failure now passes a
  caller-named local voice through to the fallback instead of clearing it, and a
  line with Devanagari/Urdu text switches to a voice that speaks that script
  rather than letting an English voice skip every non-Latin word. WAV duration is
  read from the actual `fmt`/`data` chunks (ffmpeg writes a LIST chunk first), so
  a 24 kHz take is no longer reported ~1.84× short.
- **Invisible entrances are caught.** A scene write is refused when a `motion`
  element starts at `opacity: 0` and its static `animate` object never sets
  opacity, the exact pattern that made several scenes look empty; `check_project`
  also reports it. The seek runtime forces a paint pass after scrubbing so
  composited opacity/filter settle before the screenshot. Renderer probes with
  `initial={{opacity:0}}`, `whileInView` and `filter: blur()` all settle
  correctly.
- **YouTube-safe colour.** Renders are tagged H.264 `yuv420p` limited range
  (BT.709) instead of inheriting full-range `yuvj420p` from the JPEG frames.
- **Version:** 1.6.10. Server tests 420, Vitest 37, `tsc` and production build
  clean.

## 1.6.9 — reel timing is native, sound is designed, skills are guides

- **Voice-led timing is a real tool.** `analyze_audio` measures any project or
  DMC Data audio/video file with ffprobe + ffmpeg `silencedetect`: duration,
  silence spans, speech windows, and optional scene segments built on the real
  pauses (`noise`, `min_silence`, `count`). It resolves `voiceover/take.mp3`,
  project assets and absolute paths inside those roots. The system prompt now
  applies the reel workflow globally: voiceover first, cuts on speech, 1080×1920
  / 30 fps / H.264 / yuv420p / AAC, 220/340 px safe zones, 3–4 lines, preview
  frames, and the ffmpeg 9 rule (`-vsync` removed — use `-fps_mode passthrough`
  or omit it).
- **Retired design skills.** `reel-studio-kit` and `motion-design` are gone from
  the repo, the catalogue and the installed skills folder; startup removes
  app-installed copies of both. The three built-in guides
  (`dmc-scene-engine`, `dmc-system-guide`, `dmc-voice-and-audio`) were rewritten
  as short technical guides with no visual-style or motion-design recipes.
- **No default sound effects.** The preset menu (`list_sound_kinds`) and every
  preset example were removed from the tool surface and prompts. `generate_sound`
  now requires a scene-specific `recipe` (local) or `prompt` (ElevenLabs); a
  failed cloud call is reported instead of being replaced by a default preset,
  and a repeated design is called out in the result.
- **Version:** 1.6.9. Server tests 408, Vitest 37, `tsc` and production build
  clean.

## 1.6.8 — one DMC Data folder, a linked library, and the Reel Studio Kit

- **The user-facing studio folder.** On first launch the app creates
  `Desktop/DMC Data/` with `assets/`, `voiceover/`, `scripts/`, `frames/`,
  `output/`, a `CLAUDE.md` reel guide and a short README. Electron passes the
  real Desktop path (`app.getPath('desktop')`, including OneDrive redirection).
  Only the skeleton and the small docs are created; no media, packages or sample
  films are bundled.
- **The Shared Library now lives in `DMC Data/assets`.** App uploads use
  readable file names (`soft-piano-loop-1a2b3c.mp3`); `library.json` sits at the
  folder root. A watcher reconciles both directions: a supported file dropped
  into the folder is indexed and appears in the app, a file deleted there leaves
  the app, and deleting in the app deletes the file. The legacy
  `~/.deepmotioncode/library` is copied across once and left untouched.
  `GET /api/session` exposes the paths; the Library dialog shows the folder with
  **Open folder** and **Refresh**.
- **Reel Studio Kit.** A built-in `reel-studio-kit` skill (small markdown, no
  assets) carries the Hinglish reel workflow: voiceover-first timing via
  `ffprobe` + `silencedetect`, Python/Pillow frames, ffmpeg encode, the
  cream/crimson bold-text design, safe zones, a 3–4 line limit and the final
  **1080×1920 / 30 fps / H.264 / yuv420p / AAC** MP4. The studio folder's
  `CLAUDE.md` carries the same guide for the folder itself.
- **Setup is real and small.** Settings → This machine now shows the DMC Data
  folder, its five subfolders, Python, Pillow, NumPy, ffmpeg and ffprobe, with a
  click-only **Install Pillow + NumPy** action (nothing is installed without the
  click). The dashboard has a **Set up** button that opens that page directly.
- **The agent can work in the studio folder.** The capability block prints its
  absolute path and the reel output spec; official `Read`/`Write`/`Edit` and
  `Bash` may use it in every access mode, and the write guard allows it while
  still blocking the rest of the filesystem. The prompt tells the agent to use
  the user's voiceover first, never overwrite user files without asking, and
  check frames for clipped text.
- **Library search** now splits hyphenated file names into words, so
  `city-night.mp3` matches “city night”.
- **Tests:** 404 server tests (external folder add/delete, watcher sync, legacy
  migration, folder skeleton, studio capability line) and 37 Vitest tests pass;
  `tsc` and the production build are clean.

## 1.6.7 — video-first by default, projects optional, and labels are not briefs

- **Projects are optional and off by default.** The dashboard, top bar and left
  panel now list **videos**, not project folders. A new video creates a one-video
  workspace (`standalone`) with the video title the user typed; its scenes,
  sounds, chat, assets and exports belong to that film. `settings.projectsEnabled`
  turns ChatGPT-style grouping back on. Old solo videos remain reachable: the
  projects dashboard adds a “Solo videos” section, and the video list never hides
  them.
- **No more style-by-folder-name.** A new chat in the old
  “Skill setup — directing-stickman-videos” folder chose stickman because the
  folder name was presented to the agent as project context. The prompt now says
  explicitly that the workspace label is storage, never a style/skill/subject
  brief, and an internal setup workspace’s name is omitted from the prompt
  entirely. Skill setup marks its scratch workspace `internal`. `list_projects`
  hides internal workspaces; `create_project` refuses while Projects is off.
- **The workspace label is no longer the title in the UI.** Video cards, the top
  bar switcher and left-panel rows show the video name. A film inside a user
  project keeps a quiet project chip only when that name adds information.
- **Mode-aware creation and deletion.** `NewProjectDialog` asks for a video title
  and can create a standalone video; in Projects mode it offers “New project” vs
  “Standalone video”. The dashboard multi-select deletes videos: a solo
  workspace is removed whole, while a film in a multi-video project is removed
  without touching its siblings. Confirmation explains which one will happen.
  Opening a video from another workspace activates that film before the editor
  opens, so its own chat is shown.
- **Responsive dashboard.** The video/project header stacks into one full-width
  tools row below 720 px; verified at 1024, 760, 480 and 390 px with zero
  horizontal overflow.
- **Tests:** standalone workspace naming/listing, internal setup detection,
  video/project flattening, and a prompt regression that the setup label and
  “infer a style from the name” instructions are gone. Server suite 400 pass,
  Vitest 37 pass, `tsc` and production build clean.

## 1.6.6 — a streamed table cannot freeze the chat, and exports are the film

- **Fixed the “app stuck on a long answer” freeze.** The built-in markdown
  renderer could not consume a `| # | … |` table header that had arrived before
  its `|---|` separator row: the table branch declined it and the paragraph
  branch excluded it, so the loop never advanced. Every reply containing a
  table therefore hung the renderer the moment the header started streaming,
  and reloading showed the completed message. The paragraph branch now takes a
  table-shaped line until a real table starts, with a guard that always consumes
  the line. Verified on the actual 8 000-character report: all 8 000 streaming
  prefixes render in ≤1.4 ms; the old build never returned.
- **`review_video` reviews the file it was given.** The contact sheet used the
  stored render descriptor and fell back to 0.5 s, so a 71.7 s export was
  “reviewed” as one frame. The sheet now probes the MP4 (`server/media-probe.mjs`
  with a last-packet fallback when a container's duration lies) for duration,
  width, height and fps. A regression test reviews a 3 s file while the active
  descriptor says 2 s.
- **A full-film export tool.** `export_film` renders every Cinematic scene in one
  browser pass at canvas size and mixes the timeline voice/music/effects into
  `exports/`. The Export dialog's SSE route now uses the same
  `server/film-export.mjs` core, so the agent no longer concatenates scene
  previews or hand-mixes audio. `render_preview({ full: true })` renders at the
  project canvas width for inspecting fine type.
- **`set_canvas`.** Portrait, square and landscape frames are first-class: the
  tool validates 240–4096, rounds to even, sets fps, and reframes Fast canvas
  nodes around their centres like the aspect switcher.
- **Animations hold their final frame in an export.** Motion cancels a finished
  WAAPI animation without committing the last keyframe, so a heading animated
  with `opacity: [1,1,0]` snapped back to 1 and overlapped the next heading.
  The seek protocol now commits the last keyframe and cancels the effect once
  its end has passed; repeating animations are left to seek normally. Verified
  frame-by-frame in a rendered MP4.
- **Real word times from edge-tts.** The local neural engine now asks for
  `WordBoundary` events and saves them beside the take (CLI fallback for older
  packages). Hinglish tokens come back clean (“Sabko”, “lagta”, “hai”) instead of
  Whisper's merged text. Narration, narration_map and set_brief no longer cut
  line text at 80/120/400 characters.
- **Library search understands a description.** Long queries such as “light
  curious explainer background bed minimal” match on the words that exist, and
  when nothing matches by name or tag a medium word (“bed”, “background”) shows
  the real music on the shelf with an explicit fallback flag. The capability
  block now states the shelf's item counts so the agent plans with what exists.
- **Skill package fixes (installed copy).** `audio-library.mjs` compared a URL
  to `argv[1]`; on Windows the short/full path mismatch made every command exit
  0 with no output. It now compares real paths, so `list`, `recommend` and
  `export` work. The B-style preview ceiling is 180 s instead of 60 s, so a
  72 s film can be reviewed in one piece.

## 1.6.5 — chats belong to films, and the dashboard starts the work

- **Chat history is a small anchored menu, not a full-screen drawer.** It opens
  inside the assistant pane below the clock button with no page scrim. Escape
  or an outside click closes it; the clock button toggles it. The list keeps
  rename, delete, new chat and clear; current-film chats come first.
- **“Follow the open video” (on by default).** Conversations now store an
  optional `videoId`. Opening a project, switching a film, creating a video, or
  reopening one restores that film's newest chat or starts one for it. An older
  project-wide chat is adopted by the first film instead of becoming invisible.
  New chats, clears and the last deleted chat stay attached to the film. The
  setting is persisted and can be switched off to return to one project-wide
  list. Server tests cover reopen, adoption, lazy creation, clear and delete.
- **Dashboard prompt composer.** The home page now has a real “describe the
  film” box that creates the project on the selected canvas and sends the first
  instruction into that film's own chat, with loading and no-key states.
- **Bulk project selection.** The dashboard can search projects, show all
  projects beyond the recent six, enter Select mode, choose several, and delete
  them in one confirmed action. The confirmation names the consequence (chats,
  scenes, assets, exports and renders), failed deletions stay selected for a
  retry, and partial results are reported honestly. A busy open project is
  stopped before deletion.
- **Responsive dashboard.** The composer, project tools, selection bar and
  confirmation stack cleanly at 1024, 760 and 480 px with no horizontal
  overflow; the assistant history menu fits inside its pane at phone width.
- **Customize is redesigned.** The fixed 560 px, tiny-type panel is now a
  1120 px / 640 px frame with an anchored six-page rail and live counts. Filters
  stick above the scrolling body; Skills cards have readable type and grouping;
  Tools are compact rows grouped into Claude Code and DMC actions instead of 55
  large cards; Rules gets an explicit CLAUDE.md explainer and real empty states;
  Voices scrolls inside the body. At 980/720/520 px the rail becomes a
  horizontal strip, cards go one column, forms stack, and the rule dialog fits
  the viewport. Verified on every tab, detail view, add-skill/plugin/MCP form
  and the rule form with no overflow or console errors.
- **Skill-engine timelines heal after an in-place re-render.** A re-render that
  overwrote the preview MP4 without changing `project.json` stayed hidden behind
  a one-hour browser cache, and the metadata healer refused a second probe under
  the same registration key. The project stamp now exposes the active MP4's
  `mtime:size`, the player includes it in the preview URL, the preview route
  revalidates with Last-Modified, and the healer re-probes whenever decoded
  metadata disagrees. End-to-end test: a fake 2 s descriptor over the real
  8.13 s film healed to 8.1 s (fit 97 %, full pane); overwriting the MP4 in
  place with 12 s healed to 12.0 s (fit 66 %, full pane) and a ruler drag landed
  exactly on the pointer.

## 1.6.4 — the agent knows what exists, and the timeline stops re-rendering itself

- **The agent gets a live capability block every turn.** Stock (Pixabay key and
  enabled kinds), the shared library, local/cloud voice engines, SFX engines,
  Whisper readiness, the selected web engine (and whether local ddgs is really
  installed), ffmpeg, the browser renderer and Git Bash are reported before the
  first tool call. Missing keys/engines are named with the exact Settings path,
  so the agent plans a local alternative instead of discovering the gap after a
  failed call. Cached 60 s; presence and engine names only, never a key.
- **Web search finally obeys its own Settings.** The official `WebSearch` and
  `WebFetch` tools ignored the app's on/off switch and engine choice. App
  sessions now use `mcp__dmc__web_search` / `web_extract` through DeepSeek
  Search or the local DuckDuckGo engine; both MCP tools are removed when Web
  search is off. This is the behaviour the Settings page already promised.
- **Removed tools no longer leak into prompts or tool output.** `create_scene`,
  `library_add`, `add_stock`, React/canvas hints and the MCP descriptions now
  point at official `Read`/`Edit` on the real source (`tsx`, `html`, or a Fast
  canvas `nodes` array). A stock video is embedded with `<video>`, not `<img>`;
  `add_stock` infers the media kind when the model omits `type`. A regression
  test fails if any registered tool description names a removed tool.
- **The timeline no longer re-renders the whole editor at 60 fps.** Only the
  playhead subscribes to playback time. Track headers are module-level
  components, `px()` is stable per zoom, and resize/reorder gestures read refs
  so the window listeners bind once per gesture instead of once per pointermove.
  `pointercancel` cancels a gesture without committing a stale trim or reorder.
- **Timeline correctness from the audit.** A per-scene clip is seeked with its
  own local time, not the whole film's time (clicking scene 6 used to land on
  that clip's last frame). A finished full film loops by actually restarting
  the video element, not just the clock. Explicit seeks increment
  `seekVersion` and win while the video is playing. Fit subtracts the measured
  layer column. Trimming freezes the filmstrip and debounces waveform requests,
  so one drag no longer queues hundreds of ffmpeg thumbnails. Filmstrip tiles
  fill the whole clip instead of leaving a blank tail, and thumbnail URLs carry
  the project revision so a re-render is not hidden by a 24 h browser cache.
- **Scene workers are no longer blocked by CSP.** Some scene libraries build
  their renderer in a blob worker. The sandboxed scene document now declares
  `worker-src blob:` explicitly instead of falling back to `script-src` and
  failing silently (visible as a CSP error while a HyperFrames-style scene
  loaded). Covered by `server/test/web-render.test.mjs`.
- **Preview cannot adopt another film's render.** The delayed preview pass
  clears its timer when leaving Cinematic, and every await checks the abort
  signal before merging scene URLs. The playback clock only trusts a video
  element whose `src` matches the current scene.
- **Chat and project switches can no longer cross-contaminate a turn.** Each
  live run carries an epoch and its owning project. Leaving the project, film or
  chat aborts the stream and invalidates the run; its late `done`, tool events
  and title update are dropped. Opening two projects quickly cannot let the
  slower response overwrite the newer one, and a late file read cannot display
  or save file A under file B. `newProject` and `closeProject` reset the same
  run/video/chat/usage state as `openProject`.
- **Chat streaming costs less.** Finished messages, text rows and tool rows are
  memoised; markdown for a persisted reply is parsed once; scroll-to-latest
  measurement is throttled to one animation frame; the retry clock stops when
  the turn does. A transport failure is labelled as an interrupted run and its
  partial steps are preserved, not shown as “you stopped this run”.
- **Effects now sit under the voice.** In a narrated film `generate_sound`
  defaults an effect to 35% instead of 50%, caps it at 80%, and returns a
  `mix_note` when a requested level is too high. The tool descriptions and the
  system prompt teach the range (0.3–0.45 normal, 0.5–0.65 deliberate impact,
  0.2–0.3 UI, 0.25–0.35 ambience) and say to use `list_sounds` + `move_sound`
  after narration. The mixer trims every effect by 15% when narration exists
  and by another 45% when it covers a line, so one loud effect can no longer
  bury the words. Covered by `server/test/sound-switch.test.mjs`.
- **Left panel fixes.** Filtering scenes keeps their real film index for seek,
  numbering and the `@Scene` drag chip; the filter now also works on Videos,
  Assets and Exports. The active video highlight follows `project.activeVideoId`
  immediately, and nested scene action buttons keep their own Enter/Space.

## 1.6.3 — app tools survive background work

- **`mcp__dmc__*` tools no longer die after a background render.** The agent turn
  was sent to the SDK as a string prompt, which is a one-shot run: the SDK
  closed the CLI's stdin at the model's first result. When the background
  render finished and the session woke again, Read/Bash still worked, but every
  app tool (`register_render`, `list_videos`, `generate_sound`,
  `mix_render_audio`, `review_video`) was aborted with “The tool call was
  interrupted before a result was received” for the rest of the turn. Turns now
  stream their input (`server/turn-input.mjs`) and hold it open while
  `background_tasks_changed` reports live work; the input closes after a result
  with no live task, and the SDK ends stdin only when the run is genuinely over.
  Reproduced deterministically against the real CLI with a mock provider: the
  string-prompt run aborts the app tool, the streaming run returns it. Covered
  by `server/test/turn-input.test.mjs`.
- The film from the reported run was not lost: the turn-end registration
  fallback completed it, and the MP4 is present with its real 75 s duration.
- **Rules are back in Customize, on Claude Code's own memory.** The Rules tab
  manages always and on-demand rules again. Always rules are written by the
  server into a managed block in the project `CLAUDE.md` (the SDK loads it as
  official memory each turn), while on-demand rules are mirrored to
  `.deepmotion/rules/` and indexed by trigger; the agent opens one with the
  official `Read` tool. The custom `read_rule` tool and the separate rules
  prompt append are gone. The user's own CLAUDE.md notes outside the managed
  block survive every sync, and a deleted rule is pruned from the project.
- **Background work is visible and controllable.** The SDK's live
  `background_tasks_changed` set is shown above the composer with elapsed time
  and a per-task Stop; finished tasks leave the bar. While the model is paused
  on background work the normal spinner is hidden (the bar is the status).
  Stopping a task wakes the model with a short follow-up instead of leaving the
  turn paused on a queued “killed” notification. A stop keeps the SSE open
  until the server has saved the stopped turn, so the next message starts
  cleanly instead of racing a closing process; the stopped turn's thinking,
  tools and answer stay in the transcript when that next message is sent. Only
  its live spinner and Resume button retire.
- **Analytics replaces the usage receipt.** A full page with spend, requests,
  wall time, cache rate, the measured model/foreground/background time stack, a
  14-day spend/requests chart, per-video turns and cost, conversations, recent
  requests, peak/off-peak, and an all-projects ledger table. Hues are a
  validated dark-surface categorical set and every segment is labelled.
- **Media engines fall back instead of failing.** ElevenLabs selected without a
  key now speaks through the local engine and returns `fallback: true` with the
  reason; a cloud sound prompt maps to the closest local preset. The turn's
  context and Settings say which engine is available. `narration_map` reports
  the actual timing source (“Whisper timings”, “voice-engine timings”, or
  “Estimated timings”), never a bare voice-engine name, and does not run
  Whisper over a take that already has the voice engine's word times.
- **`.deepmotion/tmp` is writable again.** The write hook was denying the exact
  review-stills folder the prompt told the agent to use, so each still produced
  a `PreToolUse` error. Only that scratch subfolder is writable; chats,
  checkpoints, previews and the render descriptor stay app-managed.
- **Tool rows stop pretending.** A call with no detail (ToolSearch's
  `[tool_reference]`) is one non-expandable line with a useful label instead of
  an empty “Call” box. Failed tools keep a neutral row, add a small `error` tag
  and show the error text inside; no full red row and no cross.
- **Timeline follows the real MP4.** When the browser probes a duration/size
  different from the descriptor, the server saves the truth; if the probe cannot
  be saved, the decoded values are adopted locally. The timeline re-fits when
  the render duration arrives or the pane resizes until the user zooms, and a
  drag uses the live duration, so the “timeline half, video full” and playhead
  jump after a stopped or imperfect render no longer reproduce.

## 1.6.2 — film timeline, calmer agent, better review

- **One film, one timeline.** A skill-engine MP4 is now a single **Film** clip
  spanning the whole picture. Eleven scene clips with guessed cuts, the
  half-length lane and the separate voice/SFX lanes on a baked film are gone.
  Numbered markers show the engine’s scene starts; the left panel still opens
  every scene’s real source. “Skill cuts”, “Baked MP4”, “Film audio”, “Timeline
  audio”, “Mix timeline audio” and “Sync scenes” were removed from the editor
  (their backend tools remain for the agent).
- **The whole film fits on open.** A 75 s Short opens at ~12 px/s, one screen
  wide, instead of 6,800 px of horizontal scrolling that looked like the
  timeline stopped after ten seconds. The view refits on pane resize until the
  user zooms.
- **Review sheets are readable.** Contact sheets pack 24 frames at 2 px gaps,
  use the film’s own portrait/landscape aspect (no black bars), stamp absolute
  times, and page across up to 6 images (144 moments) for longer films. A
  75 s film produced two tight sheets instead of one sparse mosaic.
- **Chat images behave.** Tool images stay collapsed with the tool row; opening
  the row shows thumbnails and a click opens a full-screen viewer. The
  end-of-chat task checklist was removed.
- **Permission mode moved to the footer**, beside usage, where session state
  belongs. Usage now separates wall time, model + waits, and tool/render time
  (including a Monitor wait), with a per-video breakdown for new turns.
- **The agent waits like Claude Code.** The prompt now requires one background
  launch, one Monitor, and no tail/sleep/BashOutput polling loops; tool elapsed
  time is recorded so usage can prove it. SDK task tools are exposed in Customize.
- **Left panel** has separate “new video” and “add scene” buttons in their own
  sections, hides secondary metadata as the panel narrows, and never overflows.
- **Playback** seeks the baked MP4 when metadata arrives and calls play() inside
  the click gesture, so the first frame and its audio start together.
- **Full-quality previews.** Baked MP4s play at their native resolution. The
  app engine now renders previews at 1080p by default; 480p is opt-in and saved.
  Existing “low” defaults migrate to high.
- **Registration cannot look lost.** `register_render` saves the render and
  returns without building a contact sheet, so an interrupted tool result no
  longer hides a completed registration. `list_videos` reports the render file
  and duration for a single cheap check; the prompt forbids filesystem
  forensics after an interrupted write.
- **Contact sheet pages have no black cells.** Pages end on a whole row and the
  interval absorbs the remainder.

## 1.6.1 — skill-engine films match their MP4

- **The player follows the film's own frame.** A skill that renders a vertical
  Short no longer appears stretched into the project's 16:9 canvas. The stage
  uses the render descriptor's width/height (or the browser's decoded metadata),
  letterboxes with `object-fit: contain`, and shows the real size/fps in the top
  bar and left-panel footer. The scene canvas is skipped entirely behind a baked
  MP4.
- **One authoritative film timeline.** `shared/film-timeline.mjs` now supplies
  the ruler, scene clips, left-panel seeks and the thumbnail route. The render's
  duration is the film; engine cut points are used while they still match the
  rows; rows without a cut are placed in their gap; a reorder or delete spreads
  the rows proportionally instead of collapsing the lane to half the picture.
  This is the “timeline ends before the video” bug.
- **Playhead dragging no longer jumps.** The playback clock checks the live
  playing flag before writing a frame, so a scrub that pauses cannot be
  overwritten by the frame already in flight. Scrubbing captures the ruler rect
  once for the whole gesture, and the timeline dropped `scroll-behavior: smooth`
  so panning and scrubbing follow the pointer directly.
- **Filmstrips for skill films.** The thumbnail route samples the baked MP4 at
  each row's absolute second (then caches it) instead of looking for per-scene
  previews that a one-take engine never writes. Left-panel rows and timeline
  clips now show real frames.
- **The file wins on duration.** `register_render` prefers the probed MP4
  duration over a model-supplied number, and a new
  `POST /api/projects/:id/render/probe` re-reads duration/size/fps/audio when the
  browser's decoded metadata disagrees, so older registered films heal too.
- **Baked cuts stay honest.** Drag-reorder and trim are locked for a baked film
  with an explanation; selecting, seeking, code editing and the audio timeline
  stay available.
- **House rules reach the model again.** Always rules are appended to every SDK
  turn, on-demand rules are indexed by name/trigger and read with `read_rule`,
  and that tool is exposed to the agent. After the SDK migration the Rules tab
  still saved files but nothing injected them.
- **Security pass.** SDK updates now verify the SHA-512/SHA-1 digest npm
  publishes for each tarball before extraction; a mismatch installs nothing.
  Child processes (skills, plugins, browser, Python workers) are stripped of
  Anthropic/OpenAI/Gemini keys as well as the app's own providers. The Electron
  window gained an explicit sandbox policy (no webviews, no drag navigation, no
  insecure content, redirects confined to the local origin, clipboard-only
  permissions). A page that redirects to loopback/private space is refused.
  DemoMagic was removed from the MCP catalogue: its bundled Zod v3 carries an
  unfixable high-severity memory-exhaustion advisory. `npm audit --omit=dev`
  is clean.
- **Smaller, cleaner package.** Build-only packages (React icon set, Three,
  GSAP, Shiki, clsx, tailwind-merge) no longer ship in the runtime; only the
  three scripts needed at runtime are packaged. The installer drops from
  237,423,120 to 235,107,254 bytes, and the packaged app folder drops from 356 MB
  to 329 MB (unpacked) by no longer shipping ~27 MB of unused node_modules.
- **Leaner modules and a clean tree.** `agent-sdk.mjs` no longer owns baked-film
  delivery (`baked-render.mjs`), skill package transport has its own module
  (`skill-package.mjs`), and the timeline filmstrip/waveform are components. The
  dead old chat-summary layer, narration-sync helper, engine helpers, config
  constants, two unimported stylesheets (their live rules moved into loaded
  sheets), one-off migration probes, historical planning documents and the stale
  handoff journal are gone. The README codebase map and `docs/dsl.md` reflect the
  current files and format.

## 1.6.0 — Stickman Video Director and reliable large-skill updates

- **New built-in: Stickman Video Director.** The catalogue now offers
  `kaomei/stickman-video-director` (`directing-stickman-videos`): stickman
  explainers and shorts in minimal line art, colourful hand-drawn, retro TV,
  survival thriller, character explainer, meme, rubber-hose and pixel-theatre
  styles, with its A prompt workflow and B local renderer. The card says the
  real size (~490 MB of reference films and a licensed audio library) and Setup
  installs its pinned `@napi-rs/canvas` / `sharp` runtime.
- **Large packages install completely.** Skill limits are now 2,500 files /
  600 MB / 50 MB per file, downloads run six at a time with retries, deep asset
  paths (12 levels) are kept, and legitimate `.html.txt` licence/evidence files
  are no longer mistaken for failed web pages. A real install was verified
  against all 1,928 upstream files with zero missing.
- **Faster, safer skill updates.** Update checks compare the lightweight root
  tree SHA instead of downloading a giant recursive tree; Lemo-Opuscar’s check
  no longer times out. Motion Design was updated end-to-end from the UI path
  and the new skill reports current.
- **Staging stays out of the skill roots.** A half-downloaded package used to
  sit under `~/.claude/skills/.stage-…`, where the official discovery could show
  it as a skill. Staging now lives in `~/.deepmotioncode/.staging` and is only
  swapped in after validation.
- **Setup respects package.json.** When a package ships a manifest, Setup runs
  `npm install --no-save`, using the author’s pinned versions instead of
  resolving the latest by name.
- **Test isolation.** `userSkillsDir()` no longer reads the developer’s real
  `~/.claude/skills` during tests.

## 1.5.2 — render can no longer freeze the editor

- **MCP images are valid MCP content.** `review_video` and the contact sheet
  returned by `register_render` used the Anthropic message shape
  (`source:{type:'base64'}`), which the MCP validator rejects with `-32602`.
  The sheet is now `{ type:'image', data, mimeType }`; the chat decoder accepts
  both shapes. This was why a successful register_render still reported a failed
  tool call.
- **Final render no longer floods the machine with ffmpeg.** Timeline filmstrips
  made dozens of thumbnail requests at once, each loading the whole project and
  spawning its own encoder. The thumbnail route now reads only the two files it
  needs, queues extraction (2 at a time), shares duplicate jobs, retries a seek
  past the last frame, and caps each scene at 16 tiles. Filmstrips pause while an
  agent turn or preview render is running.
- **A render always ends.** Scene analysis has a 60 s timeout (it could hang on a
  corrupt preview forever), the per-scene browser timeout dropped from 5 min to
  2 min, and a full `render_preview` call has an overall deadline. The analysis
  result is cached beside the MP4 by mtime, so cached scenes do not run two more
  ffmpeg passes on every review.
- **The last scene can be deleted.** An empty video is valid; `delete_scene` and
  the left-panel trash no longer require one scene, so a test video can be
  cleared without deleting and recreating the video.
- **Running rows show a live clock.** A running tool's elapsed chip is computed
  locally when the SDK has not sent progress yet, and the work bar names the
  running call and its command.

## 1.5.1 — truthful running state and consistent Bash rows

- **A running tool never says “done”.** The closed Bash row used to fall back to
  the literal text “done” when it had no output yet, even while the spinner was
  still running. A running row now shows no result line, an elapsed chip
  (`4m 05s`), and the work bar names the real call — “Running Bash” with the
  command — instead of a rotating “Pondering…” while the command is still going.
- **One shape for every Bash row.** Collapsed Bash rows clamp the command to two
  lines and the output to three; expanded rows wrap long commands and cap output
  at 260 px with their own scroll. Every row is the same width and the same
  compact height, so a 500-line traceback or a one-line command no longer makes
  the transcript jump.
- **Write bodies are capped too.** An expanded Write preview no longer grows to
  the full file; it scrolls inside the same 260 px panel.
- **Faster installer builds.** NSIS compression is `normal` instead of `maximum`;
  the installer is a little larger but a release build no longer spends minutes
  grinding an 800 MB app through `7za -mx=9`.

## 1.5.0 — skill films become editable scenes, one-sheet review and batching

- **A skill-rendered film now has real scenes.** `register_render` reads the
  engine's timed scene index (HyperFrames `index.html` + `compositions/`, or an
  explicit `segments` list), copies each composition into
  `scenes/<id>.html`, and stores its exact start/duration on the render. The left
  panel shows HTML scenes instead of empty rows, the code button opens the real
  composition, and the timeline ends at the MP4's duration instead of at the sum
  of guessed scene lengths. A previously rendered film can be repaired with
  `sync_render_scenes` (also on the render route). One-take engines with no
  per-scene source get honest marker scenes, not invented code.
- **Live refresh.** The editor polls a cheap stat fingerprint (`/stamp`) of
  `project.json`, every scene sidecar and the preview MP4. A skill writing scene
  HTML or a second window saving now reaches the left panel and timeline within
  about a second, without clobbering an unsaved edit.
- **One-sheet film review.** `review_video` samples the whole film every 2s and
  returns one labelled JPEG contact sheet (real timestamps, 4-column grid) as an
  image. Fast mode uses exactly that one review; Deep dive uses it for a quick
  look and opens full-resolution stills only for a specific defect.
  `register_render` in Fast mode returns the sheet automatically.
- **Batch tools.** `create_scene` accepts the whole plan as `scenes: [...]` and
  `generate_sound` accepts every effect as `sounds: [...]`; the chat shows one
  expandable row with all results. Cloud sound credits are still per rendered
  clip; batching saves calls, not credits.
- **Audio that reaches the film.** Long “effect” beds (the 30s designed sounds)
  now duck under narration like music, and short effects over a line step back
  further. A baked film exposes **Film audio / Timeline audio** in the player and
  a **Mix timeline audio** action, so moving a sound on the timeline is audible
  instead of silently ignored. Mix results report real mean/peak levels.
- **Skill cuts are explicit.** The timeline marks imported scenes with
  **Skill cuts**; resizing or reordering changes the scene metadata and code but
  not the already-rendered MP4. Re-render/re-register with the skill to change
  the picture.
- **Fewer failed commands.** The SDK/Bash PATH now includes the real Node/npm
  folders and npm global bin, so a skill command no longer dies with exit 127
  until the model manually exports `/c/Program Files/nodejs`. The prompt also
  states that writes outside the project are blocked, so the agent stops
  retrying the memory folder.

## 1.4.0 — plugins, tested MCPs and honest engine labels

- **Plugin library.** `Customize → Plugins` installs official Claude Code plugin
  packages through `plugins: [{ type: 'local', path }]`, not a custom runtime.
  HyperFrames by HeyGen is a built-in library card: Download verifies the
  release archive and its checksum, Setup runs the plugin's own pinned CLI, and
  the card only switches the plugin on after that passes. GitHub marketplace /
  folder installs and folder uploads are validated for a real plugin manifest and
  video relevance; unrelated plugins are rejected before they reach the SDK.
- **MCP library.** `Customize → MCPs` manages external Model Context Protocol
  servers from a curated, video-only library (FFmpeg tools, CaptionsEasy,
  MakeAIVideo, DemoMagic). Install writes a server config; Setup connects with
  the real MCP client, lists its tools and stores the result. A server is only
  handed to the agent after that test passes. Custom local/remote servers are
  supported, keys live in a private `mcp-secrets.json`, and unrelated servers are
  rejected at setup. `strictMcpConfig` keeps global/unreviewed MCPs out of a film
  turn.
- **Engine chip in chat.** App tool rows now say which engine actually ran:
  Whisper / voice engine / Estimated for `narration_map`, ElevenLabs / local
  voices for voice, the sound engine for effects, React for previews, ffmpeg for
  audio mixing and “Skill engine” for baked renders. External MCP rows show their
  server name. No more guessing from a generic “Both engines” tag.
- **Slash attachments are real.** The `/` picker now has **Plugins** and **MCPs**
  groups beside Skills. A picked plugin skill is attached by its canonical
  `plugin:skill` name; the turn prompt now tells the agent to load it with the
  official `Skill` tool. Attached rules are included in full and attached MCP
  servers are named, instead of only decorating the user bubble.
- **System prompt and setup.** The SDK append lists the enabled plugins and MCPs
  dynamically, keeps plugin-qualified skills in the allowlist, and tells the
  agent never to install or configure one itself. Secret values never reach a
  response, log or tool result; only the field names and whether a value exists
  are public.
- **UI.** New Plugins and MCPs tabs with icon, name, description, version,
  transport, tool count, setup state, progress/cancel, details and private key
  forms. Cards wrap instead of clipping at narrow widths.

## 1.3.0 — full-resolution export, real transcription and no stuck turns

- **Vertical export keeps its resolution.** Web export chose a *height* and
  derived the width from the aspect, so a 1080×1920 project exported as
  608×1080. The export dialog now chooses a **width** (Full / 75% / Half), and
  Full sends the canvas width (1080), producing 1080×1920. The summary and toast
  show the real output size.
- **No more stuck after the final message.** The chat store reconciles with the
  saved transcript and releases the composer if the SSE stream closes without a
  terminal `done`; the auto-register scan has a 20s cap; unfinished tool rows are
  closed as “stopped”. Web export has a stall watchdog (3 minutes with no
  progress) and an overall cap, so a browser renderer that stops painting ends
  with a real error instead of a frozen app.
- **Real transcription in narration_map.** Placed voice clips (not only a
  narration.json take) are transcribed with the installed Whisper model. The map
  now reports `word_timing: measured` and per-line word times; failures name the
  actual error.
- **Silent gaps fixed at the source.** For two or more lines the prompt now
  requires `generate_narration` (one take; scene durations follow the voice),
  not separate `generate_voice` clips at scene starts. `narration_map` reports
  `silent_gaps` for any gap over 0.8s and the fit/move steps to close it; the
  prompt requires the exact requested total duration.
- **Video naming.** If the active video is still “Video 1”/“Untitled” and the
  request names the film, the agent renames it with `rename_video` before
  finishing.
- **Python commands work in Bash.** The app finds the real Python folder even
  when the Electron/Git Bash PATH is lean, puts it on PATH, and adds
  `python`/`python3`/`pip`/`pip3` launchers for `py`-only installs.
- **Read path trap fixed.** A `Read /tmp/...` from Git Bash is denied with a
  clear instruction to use the project `.deepmotion/tmp/` or the Windows TEMP
  path, instead of a raw “File does not exist”.
- **Tool UI truthfulness.** Failed tools show the real first error line, not
  “Failed”. Successful tools with no output no longer print fake “done/ok”;
  video rename/switch/delete rows show the video name instead of `v_…` ids. Bash
  output has no scrollbar while collapsed and expands to the full output when
  opened; Write follows the same rule.

## 1.2.0 — engine policy, preview audio and faster turns

- **The preview now has sound.** `readVolume()` treated a missing stored value
  as `Number(null) === 0`, so the player started at 0% and every finished
  voiceover played silent. A baked MP4 is now unmuted (unless the user mutes
  it), while a silent baked MP4 keeps the timeline soundtrack. This was the
  reason the GPS film looked like it had no voiceover even though the MP4 had an
  AAC audio stream.
- **Engine policy setting.** Settings → Engines offers **Auto — app + skill
  engines** and **App engine only**. Auto uses a skill's renderer/TTS/SFX only
  where the package actually provides them, then falls back to DMC. App only
  uses DMC React/Canvas, voice, sound effects and narration_map; `register_render`
  is refused so a skill MP4 cannot bypass the policy. Word timing always uses
  the app engine.
- **Voice/SFX never silently skipped.** A requested voiceover must be audible in
  the delivered MP4; if a skill engine omitted it, the app engine makes it and
  `mix_render_audio` bakes it into the film (`keep_existing` preserves a skill
  voice while adding app effects). Explicit duration, scene timestamps, script
  lines, aspect, resolution, fps and on-screen text are hard requirements.
- **Fast / Deep dive is real again.** The composer Fast/Deep toggle is visible
  and persisted. Fast is one inspection + one implementation + one verification,
  with one review round and no contact-sheet tours; Deep dive is careful but
  bounded to two verification/fix rounds. Neither raises effort above the
  selected level.
- **Off really disables thinking; Low/High/Max stay distinct.** The SDK now gets
  `thinking: {type:'disabled'}` (plus `MAX_THINKING_TOKENS=0`) for Off, instead
  of only lowering effort. Thinking-on turns use adaptive thinking and the chosen
  effort; Fast/Deep turns also have a bounded `maxTurns` so a 200-step polish
  loop cannot run for 25 minutes.
- **25-minute skill turn audit.** The GPS/Lemo turn used 217 steps and 133 tool
  calls, mostly library reads, still renders and repeated review passes. The
  system prompt now forbids re-running a ready skill's setup, repeated reads of
  unchanged files, full re-renders for local fixes, and more than one contact
  sheet plus one fix round. It also states that explicit user requirements win
  over skill style guidance.
- **Baked export cannot hang the dialog.** Export is disabled while the agent is
  finishing, the server refuses to copy a film mid-turn, the copy is logged, and
  the client request has a two-minute timeout with a real error instead of a
  stuck progress card. Baked exports no longer show speed/quality controls that
  do nothing.
- **Skill-film audio.** `register_render` records whether the MP4 has audio;
  `mix_render_audio` mixes or preserves it; Preview uses the MP4's audio for a
  baked film and the timeline soundtrack only for a silent one.

## 1.1.0 — background work, official SDK updates and a closer Claude Code chat

- **Tool rows are closer to Claude Code.** Read shows the file and the exact
  `lines x-y` that came back; Bash shows the command and the first output lines
  outside, then the full command/output when expanded; Write shows the file
  name, line count and the first lines outside, opens the same file in the
  centre editor when expanded or clicked; Edit stays in the chat with a
  `modified` label for a one-line change and `N lines added · M lines removed`
  for a larger one. Scene sidecars open under their scene name, not their
  generated id.
- **Official Claude Agent SDK updates.** Settings → This machine checks the
  official npm registry (`@anthropic-ai/claude-agent-sdk` and its native
  runtime), shows installed vs latest, downloads and installs a newer release
  into the app home with progress/cancel, and switches to it on the next turn.
  A failed or cancelled update keeps the current SDK. Auto-update is an opt-in
  switch (off by default), checks after startup and every six hours.
- **Background commands and waiting are supported.** Bash inherits a ten-minute
  foreground timeout and a two-hour background ceiling; the agent can start a
  render/install in the background, wait with Monitor, read the result and stop
  it with TaskStop. Chat rows mark background calls with `bg` and the task id.
  MCP app tools now allow a two-hour call, and a long preview scene no longer
  dies at two minutes.
- **ffmpeg is found where it is installed.** The app scans portable tool folders
  (`%LOCALAPPDATA%/hermes/tools/ffmpeg-*`, scoop and a local tools folder) in
  addition to Settings, `FFMPEG_PATH` and ffmpeg-static. The detected folder is
  prepended to PATH and `FFMPEG_PATH` for the SDK's Bash, skill setup scripts,
  browser renders and every audio/mux child. Setup shows the real path.
- **Skill films reach every panel.** `register_render` accepts the path a skill
  actually wrote (`<film>/<film>.mp4`, `<film>/out/video.mp4` or an absolute
  path), copies it into the preview folder, reads its real duration/size with
  ffprobe and creates a marker scene with a source sidecar when the video has
  none. A turn that produces an MP4 does this automatically even if the model
  never calls the tool. Preview, Timeline, the left panel and the code tab now
  all have the film; a baked film shows a `Baked MP4` badge instead of the
  scene Re-render controls.
- **The baked preview no longer clears itself.** A per-scene effect ran in the
  same commit as the baked-film effect and reset the URL to empty; that is why a
  skill film existed on disk but the centre player said “No preview yet”.
- **Skill paths are repaired and built-ins stay built-in.** Stale
  `~/.deepmotioncode/skills` paths are rewritten to the package the SDK actually
  discovers (`~/.claude/skills` or the bundled folder). A shipped/catalogue
  skill copied into the user folder or set up is still built-in; only packages
  the user added appear under Yours.
- **Irrelevant skills are refused.** A package that is not about video, motion,
  design, narration or sound is excluded from the agent's skill list and cannot
  be installed or set up. Built-in and relevant setup still works; a setup turn
  only becomes ready when it produced real evidence (a test scene or MP4), and a
  turn that reports the package unsupported is recorded as unsupported.
- **Skill cards and the permission card.** Card metadata wraps, actions wrap,
  the group note sits on its own line and narrow windows use two readable
  columns. The permission card is compact: tool/path line, reason, collapsed
  request details and three small actions.
- **Correct tool paths.** A Read/Edit outside the project shows its real path
  (home shortened to `~`) instead of a bare basename; Open file only appears for
  project-relative files.
- **Setup paths.** This machine lists the projects folder, official user skills
  folder and bundled skills folder beside ffmpeg/Python/browser status.

## 1.0.0 — the Claude Agent SDK replaces the custom agent

- **The agent is now the official Claude Agent SDK.** `query()` owns the loop,
  context, compaction, sessions, tools, skills and permissions. The custom agent
  loop, DeepSeek transport, prompt builder, context compressor, coding-tool
  registry and skill preloader are gone.
- **Official coding tools.** Read, Write, Edit, Glob, Grep, Bash, Task, TodoWrite,
  Skill, WebSearch and WebFetch do the file and web work. The model reads scene
  files on demand; project source is no longer injected wholesale into every turn.
- **Scene source has a real file.** Cinematic source lives in
  `scenes/<id>.tsx` and HTML source in `scenes/<id>.html`; the JSON file keeps
  metadata. Official Write/Edit now edit code without JSON-escaping a whole
  component, and the old 8k/16k output truncation path is gone.
- **DMC app actions are an in-process MCP server.** Videos, scenes, audio,
  narration, stock, library, preview and render registration are exposed as
  `mcp__dmc__*` tools; domain validation still runs through `shared/spec.mjs`.
- **Project watching without a UI-update tool.** Writes and app actions stream a
  fresh project view to the editor. A PreToolUse guard rejects writes outside the
  project, app-managed files and invalid scene JSON/TSX.
- **Official skills.** Skills live in `~/.claude/skills` and project
  `.claude/skills`; the SDK discovers and invokes them with the `Skill` tool.
  The bundled playbooks are installed there on first run. Custom rules are
  replaced by `CLAUDE.md`.
- **Official permissions.** Permission modes, `canUseTool` prompts and allow/deny
  decisions are exposed in the app; the chat shows the live session model,
  permission mode, MCP servers, skills, tools, usage and compaction events.
- **Skill-owned engines can deliver an MP4.** `register_render` records a baked
  film; Preview, Timeline duration and Export use the MP4 instead of running the
  scene renderer on stale metadata.
- **Chat is a Claude Code transcript.** Flat rows, `⏺` tool bullets, indented `⎿` results, inline edit diffs, thinking rows, plan checklists and one generic renderer for every official tool and `mcp__dmc__*` action. The chat no longer prints the same assistant paragraph twice: streamed text is reused by the final assistant message, and legacy duplicate text rows are dropped when a transcript is rendered.
- **Chat commands and mentions.** `/` opens the Claude Code command surface (`/clear`, `/compact`, `/model`, `/permissions`, `/context`, `/cost`, `/export`, `/skills`, `/resume`, `/init`, `/help`) plus official skills; `@` lists scenes and project files, and file mentions use the SDK's own `@path` expansion.
- **Live session events.** The status line clarifies that the skill count is **available**, not loaded, and shows loaded skills, subagent tasks, compaction notices and a rotating Claude Code work indicator (`Vibing`, `Crafting`, `Pondering`, …). Tool rows use `⏺` and `⎿` result lines.
- **Timeline and left panel pass.** The timeline has real horizontal scrolling, sticky layer heads/ruler, a playhead spanning every lane, an add-scene action and a zoom readout; scene rows open the `.tsx`/`.html` sidecar, can be duplicated, and actions reveal on hover. Tab strips are unchanged.
- **Long renders no longer wedge the app.** The MCP call's abort signal and the turn's stop signal now reach the tool state, a scene render has a finite timeout, and scene-by-scene progress is streamed into the working indicator. Stop cancels the browser render instead of leaving the app busy.
- **Export understands baked films.** A skill-rendered MP4 gets a dedicated export card and is copied into `exports/` without re-running the scene renderer.
- **Settings reorganized.** “Voiceover & sound effects” replaces the old sound tab; Setup moved into **This machine**, with Whisper downloads, Claude Code runtime/Git Bash status, ffmpeg/Python/browser links, skills and project paths in one place.
- **Dashboard, header, tabs and side panels.** New wide dashboard with recent-project cards, canvas presets and an agent preview; compact responsive header with panel controls; editor tab strip and preview transport cleaned up (removed duplicate render/resolution/checkerboard/safe-area clutter).
- **Timeline pass.** Horizontal scrolling, sticky ruler and layer heads, a playhead spanning every lane, add-scene and zoom readout, clip polish and responsive controls.
- **Claude Code tool inner UI.** Edit now renders a side-by-side old/new diff card with file name and +/- counts; Write shows the file and line count; Bash shows `$ command` plus output; official/MCP tools share the same `⏺ … ⎿` rows.
- **Playhead and timeline fixes.** The timeline head width is measured instead of hard-coded, so clicking/dragging the playhead lands exactly under the pointer; the line spans every lane and is directly draggable.
- **Chat polish.** Read image results show a small thumbnail and file name inline, with the full image one click away; scene ids are replaced by scene/file names in Read/Edit/Write/MCP rows; render preview rows show live progress and open into their output. The composer now has the Claude Code `›` prompt, attach button, model/effort, permission chip, context/compact meter and Claude-style slash/@ menus and attachment cards.
- **Preview controls.** Re-render and preview quality are restored; duplicate checkerboard/safe-area/FPS clutter stays removed. Export card, dashboard, header, tab strip and left panel remain responsive.
- **Workspace access.** Settings now has three modes: Read only (no file/app mutation), Write (open project only), and Full (all projects and outside DeepMotionCode). Full mode exposes list_projects, list_scenes, create_project, open_project and rename_project tools; a project switch opens the project in the editor. In write mode those project-level writers are hidden.
- **Playback/tool UI cleanup.** Playback transport buttons are restored (play/pause, step, loop, re-render, preview quality); timeline playhead now uses the measured ruler origin so clicks land where the pointer is. Scene/asset ids are replaced by friendly names in Read/Edit/Write/MCP rows, Read images show thumbnails, and Edit uses a side-by-side old/new diff card.
- **Export modes.** Only three real modes remain: Quality, Fast and Turbo; Smart/Flash labels are gone. Export dialog cards, resolution/quality controls and progress were restyled and made equal-sized.
- **Change card audit.** Revision-only project saves no longer appear as changed files; sidecar paths, added lines, deleted scene labels and diff counts are corrected.
- **set_brief** remains as the app-owned creative brief, now injected into future project prompts; update_scene was removed from the MCP surface because official Edit handles scene metadata.
- **Extra test skills removed.** `Huge Ref`, `My Skill` and `Neon Art Style` were deleted from the official skill folder and skill state; only the real playbooks remain.
- **Settings, models and effort use the SDK.** Chat model and effort changes apply
  to the next turn; Settings exposes the official permission mode; Setup reports
  the packaged Claude Code binary and Git Bash.
- **DeepSeek stays the provider.** The SDK is configured with the DeepSeek
  Anthropic-compatible endpoint and model aliases; usage is still costed with
  DMC's own pricing table.
- **Removed:** the custom agent, provider stream client, prompt/context builder,
  compressor, old coding tools and their tests. Version 1.0.0 is the cutover
  release; the remaining editor-panel polish is tracked as a follow-up.

## 0.9.0 — real word timings, a Setup page, a leaner tool menu

- **Whisper.cpp runs locally for real word timestamps.** Settings → Setup can
  download the CPU engine and one ggml model (`base.en` for English,
  `small-q5_1` for Urdu/Hindi/mixed) with byte progress and cancel. Once present,
  `generate_narration` and `narration_map` get word-level times from the audio
  itself instead of sharing the line out by character count; old estimated maps
  are upgraded in place on first read. Nothing is bundled and nothing runs until
  a narration needs measuring.
- **A Setup page in Settings.** It reports the real state of Whisper, ffmpeg,
  Python, the browser renderer, the built-in sound engine and skills, with the
  download actions and folder/cache controls. Skills show how many are installed,
  ready, need setup, or are available from the built-in catalogue, with a direct
  route to Customize for download, setup, update checks and official-GitHub
  updates.
- **Local sound no longer needs Python.** A zero-dependency JS synth is the
  fallback for every preset and custom recipe; Python remains the fuller recipe
  engine when present. Three new presets: sparkle, camera shutter, heartbeat.
- **A leaner, Claude-Code-style tool menu.** `skills_list` (the prompt already
  carries the index), `check_project` (review_project covers it), `install_skill`
  (installation is a UI action) and `skill_setup` (setup turns only) are no
  longer offered. Retired aliases (`edit_file`, `patch_file`, `read_web_page`,
  `list_skills`, `load_skill`, `read_skill_file`) remain executable for old
  transcripts but are hidden from the model and Customize. `skill_view` now says
  plainly that the turn is already preloaded and it is for unshown resources.
- **No hard “read a skill first” gate.** Preloading the matching material is the
  route; a scene write is never blocked by `skill_required`/`style_required`.
  The prompt was rewritten to use the loaded material instead of naming a
  playbook to read, and the attached-chip block no longer asks for a second
  `skill_view` of a body already in context.
- **Narration maps carry the source.** `narration_map` returns `word_timing`
  (`engine`, `whisper` or `estimated`), the word list per scene, and a clear hint
  when Whisper is not installed. `generate_narration` reports the same and keeps
  working if transcription fails.

## 0.8.0 — the chat shows what it loaded, skills open whole, catalogue downloads

- **The chat now records context, not only calls.** Before the first model call
  the agent emits a `context` step listing every skill it preloaded, why it was
  selected (attached chip, mentioned name, named style, style match), the exact
  material that entered the prompt (SKILL.md, the chosen style, library guide,
  reference/asset counts) and the character count. The row is collapsible and is
  saved with the turn, so a preloaded playbook no longer looks as if the agent
  never used it. A skill that was only *suggested* is not claimed as loaded.
- **Every tool row names its call and exposes its input.** The closed row shows
  the tool name beside the sentence; the open row keeps the formatted result and
  adds a collapsible “Input” with the stored call payload. `skill_view` labels
  now include the file, section or grep window, so two reads of one skill are
  distinguishable.
- **A turn's tokens and cost are visible.** Finished and live turns show prompt
  and completion tokens, the cached share, request count and real cost; the copy
  transcript now reports the same numbers it displays.
- **Less context, not less skill.** The preload budget is 24k characters (from
  36k), style fallback only loads when the request actually has style evidence,
  and attached chips no longer tell the model to call `skill_view` again for a
  body that is already in `SKILLS IN FORCE`.
- **Skill View is the whole package.** The detail pane shows SKILL.md plus a
  package file tree, installed library guides, all styles and library resources;
  any text file opens raw in place. The skill-file route uses the same resolver
  as `skill_view`, so it can read `runtime/…` without widening the path guard.
- **Built-in catalogue instead of bundling.** Lemo-Opuscar and Motion Design are
  no longer packed into the installer. They appear as built-in cards with
  **Download**; the server chooses the upstream URL, the normal GitHub job shows
  progress, and after the download the ordinary **Setup** flow takes over. The
  app's own three contracts stay shipped.
- **Retired tools are out of Customize.** `edit_file`, `patch_file`,
  `read_web_page`, `list_skills`, `load_skill` and `read_skill_file` remain
  executable for old transcripts but are no longer offered to the model or shown
  as toggles; the tool list now says which engine each tool belongs to and
  whether it changes the project.
- The system prompt no longer points referenced scenes at the retired
  `edit_file`; it names `patch`.

## 0.7.8 — backend audit: state safety, setup safety and render truth

- **Checkpoint ids are validated.** `deleteCheckpoint`/`restoreCheckpoint` used
  the URL id directly in `path.join`; a crafted id could recursively delete
  directories outside the project. Ids now match `cp_…` and must exist in the
  folder's index.
- **Video scene ids are validated.** A crafted `videos[].sceneIds` could make
  `deleteVideo` or `asset-owners` address arbitrary `.json` files. Scene ids are
  now checked on save and again at every filesystem sink.
- **Skill setup no longer runs through a shell.** Commands are parsed into argv
  and spawned directly, Windows package-manager commands are quoted explicitly,
  Git's `bin`/`usr\bin` folders are on PATH, and provider keys are stripped from
  every child environment. Rejecting an unsupported reinstall leaves the old
  package untouched.
- **Skill identity is canonical.** The author name and the folder slug resolve to
  the same setup record; install/upload return the name `skill_setup` expects.
  Editing an unready package keeps it unready, and its engine/setup/license
  frontmatter survives the edit. One over-limit reference no longer hides the
  whole skill from the index.
- **Staged installs.** Uploads and GitHub installs write to a staging folder and
  swap it in, so a failed download or an unsupported replacement cannot delete
  or mix with the package already installed. A cancelled install leaves nothing.
- **Scene writes roll back on validation failure.** `set_scene_react`,
  `set_scene_html` and `patch` build and validate a candidate before touching the
  live scene; a rejected write can no longer poison the rest of the turn.
- **Preview truth.** A one-scene smoke test no longer marks the whole film
  verified; only a full render of every current scene does. Any later commit
  clears the verdict.
- **Tool-loop correctness.** Read prefetch now stops at the first write in a
  step, a timeout can no longer commit late over a newer turn, `update_scene`
  refuses to smuggle `code`/`html` past the engine writer, `add_stock` no longer
  treats its stock id as a scene id, a stale review is re-run after edits, and
  the timing pass/rename now reaches the editor.
- **Narration timing.** `fit_scene_duration` uses the scene's measured line, not
  the whole-film take that also starts at zero.
- **Concurrent writes are serialized.** Project saves, video changes and library
  index writes use per-project/per-library queues and unique temp names; parallel
  saves no longer lose updates or fail with ENOENT.
- **Local web fetch is SSRF-safe.** Loopback, private, link-local and metadata
  addresses are rejected before the Python worker is called.
- **Library files cannot be served as HTML.** MIME is derived from the stored
  file, never from the upload query, closing a stored-XSS path through the file
  route. Preview/thumbnail assets are deduped and capped during inline render.
- **Pixabay keys persist.** Saving a Pixabay key now writes it to the secret
  store instead of silently discarding it.
- **Body-parser errors keep their status** (400 malformed JSON, 413 too large)
  instead of becoming generic 500s.

## 0.7.7 — the skill’s whole library is the playbook

- **One resolver for skill material.** Package files, `runtime/…`, style slugs
  and titles, nested references and bare asset names all resolve through the
  same server path, so `skill_view`, `skill_asset` and `skill_run` cannot
  disagree about where a skill keeps its work.
- **Style candidates are ranked against the request.** Every style skill’s
  package references and installed styles get a title/body score. A style named
  in the brief — “impasto”, “swiss”, “watercolour” — is treated as a match, and
  the closest candidates are loaded into the turn with exact `file_path`s. The
  top candidate’s document is preloaded (whole when the style is named).
- **`skill_view` returns the complete manifest.** Package references (including
  nested `director/`, `patterns/` folders), scripts, presets, binary assets,
  runtime guides, installed styles and runtime resources are listed in one
  result. Style paths, guides and assets no longer require guessing.
- **Search finds styles, not only lines.** `search_skills` returns ranked style
  candidates, line hits and matching assets; it indexes runtime guides, style
  demos, presets, templates and scripts, and package style references.
- **Windowed style reads work through `skill_view`.** `file_path` now keeps
  `section`, `offset`, `limit` and `grep` instead of dropping them.
- **Audio import reuses the project copy.** A missing `~/Downloads` path matches
  the uploaded asset by normalized name and hash suffix, places that existing
  file without copying it again, and falls back to the shared library. Sound
  paths may contain parentheses, so the user’s own filename stays valid.
- **Library readiness is generic.** A runtime is ready when it contains source
  files, guides or styles — not only when one particular library ships
  `core/render/still.mjs`.
- **The project map is not silently cut.** `buildContext` now keeps 24k chars
  instead of 7k, so the skill index, engine references and assets survive a
  project with rules and media.
- **The prompt stays name-free.** Removed the remaining hardcoded playbook
  names from the workflow and voice guidance; retrieval and manifests carry the
  specifics.

## 0.7.6 — no hardcoded playbook names; every installed skill exposes its files

- **The prompt is provider-neutral.** Removed the Lemo-Opuscar and HyperFrames
  names from system instructions. The contract is now generic: the retrieved or
  attached skill supplies its own guide, styles, references, assets and presets.
  User-installed skills follow the same path without a prompt edit.
- **Runtime skill search is generic.** Any installed library with
  `styles/<slug>/STYLE.md` is searched by `search_skills`; no built-in names.
- **`skill_view` returns the full package map.** `linked_files` groups
  references, scripts, binary assets and other files; `library_styles` lists
  installed style slugs; loader skills also return their library guide.
- **Style paths are normalised generically.** A retrieved style reference and
  its actual `runtime/styles/<slug>/STYLE.md` both work.

## 0.7.5 — skill manifests, runtime styles and references are part of the turn

- **Search reaches runtime styles.** `search_skills` now scans installed library
  style files such as `runtime/styles/swiss-motion/STYLE.md`, not only the two-file
  package wrapper, so it returns a real style path instead of guessing.
- **`skill_view` exposes the whole package.** It now returns `linked_files`
  (references, scripts, binary assets, other files) and `library_styles`, plus
  the installed library guide. Agents can see what exists before building.
- **Prompt contract is explicit.** The system prompt says never to stop at
  `SKILL.md`; read the style/reference/asset/script the task needs, and use
  `skill_asset`/`skill_run` for bundled files.
- **Style paths are normalized.** Both `runtime/styles/<slug>/STYLE.md` and the
  legacy `references/styles/<slug>.md` resolve to the installed style document.
- **Music can come from the project.** When the original download path is
  missing, import matches the existing project asset and saves it to the shared
  library.

## 0.7.4 — Lemo styles resolve and attached context is not a stub

- **Style paths resolve to the installed library.** `references/styles/swiss.md`
  (and the same path under `runtime/`) now resolves to
  `styles/swiss-motion/STYLE.md` through a prefix match instead of failing with
  “not a file of lemo-opuscar”.
- **Retrieved style skills are loaded, not just indexed.** The top retrieved
  style skill now contributes its body and installed `AGENTS.md` guide even when
  it was named in the request instead of attached with `/`.
- **`skill_view` on a loader returns its library guide.** The tool result
  includes `runtime_dir`, `runtime_hint`, `library_guide` and library stats, so
  a 2-file wrapper is no longer the whole read.
- **Existing project audio is reusable.** When the original `~/Downloads`
  path is gone, `import_audio` matches the track already in `assets/`, places it
  on the music lane and saves it to the shared library.
- **`list_files` now includes assets**, not only scenes/project source.

## 0.7.3 — attached skills carry their library, and local music can come in

- **Attached loader skills now arrive with their library guide.** Lemo’s
  `SKILL.md` is a setup wrapper; attaching it used to inject only the wrapper,
  so the agent defaulted to the generic scene contract. The turn now also
  injects the installed `runtime/AGENTS.md` guide and tells the agent that setup
  is already complete. No new read-first guard was added.
- **Local audio import exists.** `import_audio` accepts the path the user names
  (for example `~/Downloads/song.mp3`), copies it into the project music lane,
  and saves it to the shared music library. A missing path returns a clear
  file-not-found message so the agent asks for the file instead of building a
  silent film.
- **Music import has a compact result card.** It shows the track name, start
  time and whether it reached the library, not the source path or JSON.

## 0.7.2 — skills choose their engine during setup

- **Setup decides the renderer.** After reading a package, the agent records
  `cinematic` (React), `fast` (Canvas) or `both` with `skill_setup({ action:
  "engine" })`. The choice is persisted, shown on the skill card, and used by
  `list_skills`/`skills_list`; the other engine no longer sees the skill.
- **The test project follows the engine.** A setup project starts empty with
  the package’s declared engine. If the agent narrows an unknown package, the
  setup project switches engine before the first scene, so a Canvas-only skill
  is never “tested” in a React project (or the reverse). The switch is refused
  once scenes exist, because the two renderers cannot be converted.
- **Shared dependencies for both.** `both` packages install their dependency
  set once and use it from either engine; they are not duplicated per engine.
  Complex renderer-specific packages stay on React or Canvas rather than being
  miscategorised as both.
- **Agent setup is engine-aware.** Setup turns see both engine tool sets, while
  normal film turns still see exactly one; the engine action updates the setup
  project and the persisted skill record together.
- **Built-ins are classified.** Lemo-Opuscar is recorded as React/Cinematic
  (its library renderer is browser/HTML based); Motion Design remains Both
  because it is an engine-agnostic motion playbook.
- **Loader packages tell the truth.** Lemo ships a two-file setup wrapper by
  design; its full library is installed separately. The card now shows both the
  package size and the installed library (files, styles and bytes), and setup
  fails clearly if required library files such as `AGENTS.md` or
  `core/render/still.mjs` are missing.
- **Video list and switch cards are readable.** `list_videos` uses its own
  film-list icon and shows name, open marker, scene count and duration;
  `set_video` uses a switch icon and says only which film is open. Both hide
  ids, JSON, arguments and duplicate output.

## 0.7.1 — setup never touches your film

- **Setup is isolated.** Starting setup creates a fresh project and a new chat; the test film lives there, never in the open project.
- **Install progress is real.** GitHub installs run as cancellable jobs and show downloaded bytes, total size, speed, file count and phase. The add-skill form is locked while one runs.
- **One Add new skill flow.** GitHub and folder upload are the two choices; writing a blank skill was removed. GitHub packages can be updated from their official source, uploads cannot.
- **Built-ins are full packages.** Lemo-Opuscar and Motion Design ship as app skills; fragmented design style packages are gone. Lemo library dependencies are part of its setup gate, and its cloned `AGENTS.md`/style files are readable through `runtime/…` after setup.
- **Voices follow Settings.** Voice engine and ElevenLabs model moved to Settings. Customize → Voices shows the selected engine only; local voices are starred from the full library into My voices.
- **Search rows are queries, not forms.** `search_files` and `search_skills` show the pattern and matching lines only.

## 0.7.0 — installed skills are set up before use

- **Live tool rows speak in the present tense.** `Rendering 3 scenes` becomes
  `Rendered 3 scenes` when the result lands; a running render expands to its
  input only, and the output appears after the frames exist. The same
  writing/patching/adding/reviewing rule applies to every tool row, and render
  counts are scene counts, not call counts.
- **Search stock is a query, not a result table.** While it runs it opens on
  `Input` with the query; when it finishes the same query is the whole body. No
  duplicate input/output sections and no asset ids.
- **New video and stock media have their own icons and clean bodies.** `create_video`
  uses the scene glyph and shows only the new film name; `add_stock` uses the
  image glyph and shows the media summary, never the returned JSON or file path.
- **Settings own the voice engine.** `voiceBrief` compared the family `local`
  against engine ids (`edge`/`piper`/`sapi`) and then fell through to
  ElevenLabs, so `list_voices` told the model cloud was in force even when the
  user chose Local. The selected family now resolves only inside itself; a voice
  id can choose a voice, never switch engines. Regression test added.
- **Local search survives non-Latin results.** Windows Python defaults stdout to
  cp1252; `ensure_ascii=False` then raised `UnicodeEncodeError` before the
  worker could print its envelope. The search/extract workers and the spawn
  environment now force UTF-8.
- **Skill packages are installed, then set up.** An installed package starts
  `setup_required` and is absent from the agent index. Its card shows **Setup this
  skill**; the button starts a hidden agent turn. The agent inspects the package,
  refuses unrelated or unsupported skills, runs the declared setup commands,
  registers the package engine, builds a short test film, renders it, and marks
  the skill ready. Only then can it guide a film.
- **Skill reads are complete.** `skill_view` / `load_skill` return the whole
  `SKILL.md` and its linked `files`; `read_skill_file` returns the whole reference
  by default. The old 60-line preview was the reason an agent could not follow a
  playbook. The index carries when-to-use, engine and package size.
- **One install, one package.** GitHub and folder installs keep the author’s
  exact bytes and canonical name, reject non-video packages before keeping them,
  and never create duplicate skills for one package.

## 0.6.8 — skills are retrieved, then read before the first frame

- **Skill retrieval works on real briefs.** `skillsForQuery` used to scan whole
  skill bodies requiring every word of a sentence, so a Titanic documentary brief
  never matched `lemo-opuscar`. It now scores each skill's own name, description,
  `when` and section titles; a style package is promoted for a video brief even
  when the brief contains no craft keywords. The turn context lists the style
  skill and the scene/voice playbooks before the first tool call.
- **No scene without its playbooks.** The first `set_scene_react` / `build_scene`
  write is refused until a playbook has been read; with a style package installed,
  one `references/styles/<slug>.md` must be read too. If no skill is installed the
  gate is bypassed, so ordinary projects are never blocked. A failed read does not
  count as a read.
- **A plan is written once, with the method.** `set_plan` asks for 3–6 steps naming
  the skill/tool and the scene, voice or sound each produces, plus the look and
  runtime; the prompt says not to re-plan at the end or after a render. Repeated
  identical plans return the saved plan instead of creating another one.
- **One review per turn.** A manual `review_project` suppresses the automatic
  review of the same dirty scenes; a second manual review returns the first
  verdict instead of re-running it.
- **A named length is an aim, not a contract.** The prompt no longer asks the agent
  to force the script to a requested total; a natural 53-second read stays 53
  seconds instead of being padded to 60.
- **A resume is a continuation, not a new message.** The Resume card now sends a
  hidden `resume` request: no user bubble is added to the chat, the previous
  assistant turn is marked continued, and the backend replays the stopped turn's
  saved `api` transcript (tool calls and results included) before the hidden
  continuation request. An interrupted tool call is repaired with an explicit
  “not run” result instead of leaving an unanswered call.
- **The prompt reads like an operating brief.** The studio prompt is now grouped
  into clear blocks — role, objective, scope, workflow, tool protocol, craft,
  narration, execution/recovery, shape, guardrails, output and examples — with
  context/environment kept as a separate dynamic block. The scene gate only
  applies to the first content write of a new scene; editing existing content no
  longer forces a skill read.
- **Tool cards** (0.6.8): plan is a checklist rather than a JSON array; brief is
  readable prose; scene, render and skill cards hide `scene_id`, `force`, JSX and
  other payload noise; opened cards have real padding; an empty result says so
  instead of dumping the call's arguments; the render icon is a play glyph.
  Scene cards now read `Added N scenes` / `Updated N scenes` / `Rendered N scenes`
  / `Reviewed N scenes` / `Patched N scenes` with no second “N calls” cell;
  add/update/review bodies list real scene names without ids; render shows input
  and output; review shows the verdict, not a note count. Writes and patches share
  one compact diff card with green/red `+N −N` beside the title and wrapped code.
- **Files-changed card is one line.** The film label no longer sits on a second
  line: the header reads `Vid 2 and 11 files changed`, with the full film name
  kept in its tooltip. Long labels ellipsize instead of wrapping the row.

## 0.6.7 — previews stay with their video

- **One preview directory implementation.** `previewDirFor` and the preview
  writer now share the same function; the duplicate copy had a broken character
  class and reduced every video id to “w”, so a render could be written into (or
  read from) the wrong film's folder.
- **DMCKIT counters seek correctly.** Setting an animation's `currentTime` in
  headless Chrome does not fire `Animation.onframe`; the seek loop now calls it.
  A version counter no longer stays at `0.0` in a rendered frame, and the count
  accounts for its own start delay.
- **The Blender film's version scene** now shows `5.3` from its first frame instead
  of counting from `0.0`, and the scene was re-rendered.

## 0.6.6 — skills that behave like skills

- **A “/” skill is loaded, not suggested.** Picking a skill in the composer now puts
  its body in the turn context before the first tool call; the agent no longer has
  to decide to call `skill_view`, and a work turn cannot start without it.
- **The request bubble and the pinned prompt show what was attached.** Skill and
  rule chips travel on the user message, render in the bubble, survive a reload and
  stay visible in the sticky prompt.
- **Packages install exactly as written.** `Add package` accepts a folder or GitHub
  link, keeps the author’s `SKILL.md` and frontmatter, and carries references,
  scripts and binary assets. Limits are now 500 files / 64 MB / 20 MB per file;
  any file type is accepted and unsafe paths are refused. The old app-marker gate
  is gone — the engine tag filters a skill instead of the app refusing the package.
- **Assets and scripts are first-class.** `skill_asset` copies a bundled image,
  clip, sound, font or SVG into the project and returns a URL; `skill_run` runs a
  script shipped by a trusted skill in its own folder. The skill files index now
  reports binary files and the reference reader returns their metadata.
- **Runtime libraries for imported skills.** GSAP 3.15 and Three.js r187 ship with
  the scene runtime (`window.gsap`, `window.THREE`). The renderer scrubs every GSAP
  timeline with the same virtual clock as Framer Motion, so a paused skill timeline
  exports the right frame instead of frame zero.
- **Exact upstream design libraries.** The HyperFrames skills are installed as
  `motion-doctrine`, `cut-the-curve`, `seam-craft`, `oversized-cursor` and
  `captions-overlay`; Lemo is installed as `lemo-opuscar` with its 99 style
  references. No translated copy is installed in their place.
- **Docs and tests** cover exact package installs, binary upload, skill assets,
  skill scripts, the GSAP seek path and the corrected skill names (`388` tests).

- **Package skill import is paused.** Customize → Skills shows “Add package
  (soon)” disabled; GitHub package installs and folder uploads return a clear
  `skill_import_coming_soon` error from the backend. The **New skill** form still
  writes a skill normally. The `install_skill` tool is no longer offered to the
  agent; its executor stays for old transcripts and returns the same message.
- **The skill set is now a small system layer plus replaceable design
  libraries.** The 17 bundled/old playbooks were reduced to three system skills,
  all named `dmc-*`: `dmc-system-guide` (screens, settings, project files, stock,
  recovery), `dmc-scene-engine` (Cinematic React + Fast canvas + DMCKIT, merged
  from `cinematic-scene`, `fast-canvas-scene` and `motion-kit`) and
  `dmc-voice-and-audio` (narration, tags, levels, sound placement, merged from
  `voiceover` + the audio rules). `stock-media` and `troubleshooting` merged into
  the system guide. The style playbooks (`vox-explainer`, `launch-video`,
  `milestone-reveal`, `stage-show`, `title-sequence-3d`, `motion-graphics`,
  `motion-effects`, `data-and-charts`, `layout-and-type`, `motion`,
  `motion-briefs`, `svg-and-vector`, `sound-design`) were removed from the bundle.
- **Official design libraries installed as user skills:** `hyperframes-motion`
  (five HyperFrames motion/seam/caption skills, Apache-2.0, adapted to Framer
  Motion/DMCKIT) and `lemo-film-styles` (99 Lemo-Opuscar STYLE.md prompts,
  CC BY-NC 4.0 docs, personal use; the Lemo Node/ffmpeg toolchain is not shipped).
  Both live in `~/.deepmotioncode/skills/` and appear under Yours in Customize.

## 0.6.5

- **The scene contract was wrong in the app, not just in the model's answer.**
  The Cinematic manual told the model `window.motion` was the Framer Motion
  namespace, so `const { motion } = window.motion` became the standard mistake
  and five scenes rendered black. The manual, the `set_scene_react` definition
  and the generator brief now state the exact start:
  `export function Scene() { const { motion, AnimatePresence } = window; ... }`.
  The write returns an immediate warning if old code still destructures from
  `window.motion`, and the renderer rewrites that destructure in old scene files
  so an existing film does not stay black.
- **A page read no longer succeeds with an empty body.** Blocked, paywalled and
  JS-only pages used to return `{ok:true, content:""}` — the row showed only the
  URL, and the agent had nothing to cite. Both engines now return `page_empty`
  with a “read another result” hint. Search rows and exported transcripts show
  each result's **summary**, not just its title and URL.
- **One search is enough.** The search result hint now says the summary is the
  answer, and to `web_extract` one page if a fact is missing — rephrasing the
  same query returns the same pages. The product-vs-concept rule handles
  “GameLoop on PUBG Mobile” before the turn is spent on the wrong film.
- **A named length is a target, not a contract.** A 15-second ask may land at
  17–19 seconds when the language needs the words; the prompt no longer invites
  a paid re-record to shave seconds. Re-record only a bad read.
- `cinematic-scene` is named as the pre-scene read, and the first scene is a
  smoke test: render that one scene before writing the rest, so one broken
  contract cannot spread across five.
- `skill_view` accepts `section`, `offset`, `limit` and `grep`; a wrong section
  returns the real section list instead of “no readable body”.
- `review_project` is labelled a **structural** review — it cannot see a blank
  frame; `render_preview` remains the runtime gate.
- Headlines must be complete from their first frame: emphasis is scale/colour,
  never `opacity: 0` on a key word, and a wrapped line may not leave an orphan
  final word.

## 0.6.4

- **The header project menu lists projects only.** No videos or scenes inside it.
  Each row shows the project name and how many videos it holds; video switching
  stays in the left panel’s Videos tab, where it belongs. The menu is a fixed
  288px, rows are 47px with a left-aligned name and count, long names ellipsize
  with the full name in a tooltip, and there is no horizontal scrollbar.
- The generic menu shortcut wrapper no longer centres `.menu-item-main`, which was
  what made the first project-only build look uneven.

## 0.6.3

- **Local search no longer loses the first turn.** The disposable worker now has
  a 40-second cap and one fresh retry; the retry switches ddgs to its `html`
  backend. A cold Python/ddgs start or a rate-limited backend used to surface as
  “No results found” on the first search of a turn; the event now fills with real
  hits instead of an error.
- **The chat prompt is compact again.** The clock / restore / copy cluster is no
  longer a reserved 16px row inside the bubble. It is an absolute overlay in the
  bottom-right corner (outside the bubble), so a one-line message is 43px, not
  76px, and the clamp mask on the sticky prompt cannot fade the controls. Same
  behaviour for every prompt and for the pinned prompt.
- **Search events are identical for both engines.** Local ddgs and DeepSeek
  official both produce “Searched ‘query’” rows with the query line, result
  count, and title + three-line snippet; a grouped run says “N queries”.
- Verified live: one turn searched and built a scene with `web_search` +
  `build_scene`; the local event rendered six title/snippet rows; the sticky
  prompt’s footer stayed visible over the mask.

## 0.6.2

- **“I cannot search — this turn has no tools” is gone.** A conversation turn used
  to receive an empty tool list, so a question about the news reached the model
  with a working local search engine but no way to call it. Chat now gets the
  **read-only half** of the toolset: `web_search`, `read_web_page`, file/scene
  reads and skills. Write tools are still absent, so the project cannot change on
  a chat turn.
- **Lookup requests are work, not chatter.** “tum kr web or search”, “google …”,
  “look up …”, “latest news” and the Roman-Urdu lookup verbs are classified as a
  job before any model call. The exact failing message now gets the full toolset.
- **The chat prompt says what is true:** read-only research is allowed; building
  and editing are not. It no longer tells the model that it has no tools.
- **The agent knows which engine is armed.** The context block and the tool
  description now name the selected engine (DeepSeek official or DuckDuckGo local)
  and say plainly that only that engine answers; it is told never to switch or
  claim the other one is running. Both remain visible in Settings.
- **Selected engine only, including the cache.** The search and page caches are
  keyed by engine, so switching engines can never replay the other engine's result
  and label it as the selected one. Live check: official → `engine: deepseek`,
  billed; local → `engine: local`, free.
- **Search events are Hermes-shaped for both engines.** A single search reads
  “Searched ‘query’”, a page read names the host (“Read openai.com”), results are
  title + three-line snippet instead of a URL dump, and a grouped run says
  “Searched · N queries”.
- **Page reads are in the chat toolset too:** `web_extract` is read-only, so a
  conversation can search and open the page it needs without becoming a build.
- Verified live: a plain chat question (“What is the latest OpenAI news?”) called
  `web_search` and answered from the results; the exact failing message classifies
  as `work/lookup`; the write tools remain out of chat.

## 0.6.1

- **Local web search is now Hermes' ddgs engine, copied exactly.** The previous
  long-lived worker, its forced `auto`/`html` backend loop and the
  “simplify the query and retry” step are gone. Each query runs in a disposable
  Python child with a 30-second wall-clock cap — `DDGS(timeout=10)` and
  `client.text(query, max_results=limit)`, the same calls as Hermes'
  `plugins/web/ddgs` provider — and returns the same
  title/url/description/position rows. A hung native request can no longer hold
  the agent.
- **`read_web_page` still works locally** through a separate one-shot ddgs
  extractor, so switching to the free engine does not lose page reading.
- **Settings names it honestly:** “DuckDuckGo (ddgs) — free · no key”, with the
  installed ddgs version and the same Install / repair action.

## 0.6.0

- **Skills are scoped to this app.** Installing a package (GitHub or folder) now
  requires `app: deepmotioncode` in its SKILL.md; a coding, office or other-app
  playbook is refused with the exact line to add. The agent's index filters
  anything without the marker, so it can never pull a video turn into a different
  domain. Customize still lists an old incompatible install — with a warning, a
  disabled switch and Delete, so it can be cleaned up instead of lingering.
- **Assets belong to the film that uses them.** The Assets tab shows the open
  film's media by default (`This video`) and the whole project on request
  (`All videos`, with the owning film on each row). Ownership is derived from the
  scene sources and the film's audio, so existing projects need no migration.
- **Reusable by choice.** Settings → Stock media has “Save new assets to the
  global library”: stock photos/clips and generated sound effects are copied into
  the shared library and become available in every project. Narration is never
  copied — a voice take belongs to its script.
- **A film can be started by hand.** Compositions has a labelled New video row;
  it creates and opens an empty film and starts its rename, next to the copy and
  delete actions.
- **Exports look like films.** Each row has a real frame from the middle of the
  export, the name and date/size, with hover play/download affordances.
- **The header project menu is film-shaped.** It lists this project's videos
  first, the active video's scenes underneath (click to jump), then the other
  projects with video counts. File gains New Video; Export and Logs are no longer
  duplicated in menus that already have a button.
- **Files changed reads in two lines:** the count, then the film name — not the
  film squeezed after the count.
- **Effort can be changed while a reply runs.** The new level applies to the next
  message, with a composer note saying so; the running turn keeps the level it
  started with.
- **Jump to the latest message.** Scrolling up shows a Hermes-style pill with the
  number of messages below; one click pins the transcript back to the newest
  message.
- **Left panel polish:** taller video rows, 24px copy/delete targets, no blue
  stripe on the active scene, and projects/scenes now scroll with room instead of
  clipping.
- **One focus line.** Text fields no longer draw a border, a box-shadow ring and
  the global focus outline at once; Customize inputs show a single coloured border.
- **No dev badge** in the header on source builds.

## 0.5.99

- **The context tail is Hermes-shaped.** History now keeps six *complete* turns
  (the same tail `CONTEXT_LIMITS.keepTurns` compacts to), not the last eight
  messages — a message count could keep half a turn and summarise the other half.
- **Old tool output is demoted, not dropped.** When the replayed transcript no
  longer fits the 200k-character budget, the older turn keeps its shape: tool
  results become a 1.2k stub with a “call the tool again” marker and long
  reasoning is cut to 1.5k. Before this, an over-budget turn was dropped whole and
  its unanswered `tool_calls` were repaired as “interrupted”, which read like a
  failure. Mirrors Hermes' `_lean_recovery_stub`.
- **A stopped or failed turn keeps its transcript too.** `api` is now written on
  the stop and error records as well (capped 160k, 12k per tool result), so a
  Continue after a provider error replays the calls that did run instead of only
  their summaries. Both records strip `api` from the event sent to the browser.
- **Confirmed against the Hermes source:** compression triggers at 50% of the
  window on both (DMC 64k of 128k), the tail is protected by turns, old tool
  output is pruned/demoted before summarising, and the summary folds the previous
  one instead of stacking.
- **A long brief survives.** History used to cut every message at 4,000 characters,
  so a pasted 7.5k-character script lost half its instructions on the next turn.
  User messages now keep 16,000; assistant replies still 4,000; the transcript
  budget bounds the total.
- Verified from code and a live `toApiMessages` probe (300k tool result → 1,275
  characters with pairing intact); the full suite was not re-run in this pass.

## 0.5.98

- **The turn's real transcript is replayed, not summarised away.** Every
  assistant record now stores `api`: the assistant `tool_calls` with their
  reasoning, the tool results that answered them, and the notes in between
  (capped at 160k characters). The next request replays it newest-first within a
  120k budget; only turns that no longer fit fall back to their written reply.
  This is the Hermes/Claude Code behaviour the agent was missing — it can see the
  calls it already made and the exact data they returned. Verified end to end on
  a real turn: 22 transcript parts, 10 tool messages replayed. The browser never
  receives `api` (the GET route and the `done` event strip it).
- **“DeepSeek rejected the request” is fixed at its cause.** When a tool failed
  twice, the loop pushed a plain `user` note *inside* the tool round — before the
  failed call's own tool result. DeepSeek requires every `tool_calls` message to
  be followed by tool messages, so the next request died with “insufficient tool
  messages following tool_calls message”. Notes are now queued and appended only
  after the whole block is answered, and `sanitize()` repairs any transcript that
  still arrives with a missing result (or an orphan tool message) instead of
  letting the provider reject the turn.
- **Continue finishes the interrupted turn.** A resume message now carries a
  RESUME block built from the stored steps of the stopped turn — what ran, what
  failed, the last thing it said — and the replayed transcript above. It no
  longer starts by auditing the same files again.
- **A new chat starts clean.** The project-level `plan.json` is injected only
  when it belongs to the current conversation (`chatId`) and never on a
  conversation's first turn; a brief for a new film now calls `create_video`
  instead of restyling the open one.
- **The search row tells the truth.** `search_files` summarised `data.hits` — a
  field that never existed — so every search read “0 hits” while its body listed
  real matches; that is why the agent searched twelve times. It now counts
  `matches` / `files` for all three output modes.
- **The preview metric stops inviting a loop.** `render_preview` now says that a
  90%+ black ratio on a deliberately dark frame is not a failure (`blank: true`
  is), and a turn that builds a scene without opening a retrieved playbook gets
  one factual nudge naming it.
- Tests: 380 pass.

## 0.5.97

- **The Quick/Deep switch is gone, end to end.** The UI select, `settings.mode`,
  `resolveMode`, the per-mode tool blocklist and the per-mode review bar are all
  removed. Effort is the only depth control, and it is the provider's own: low
  asks for a lean frame, high/max for a composed one. Every project now gets the
  full tool set and the full skill index — nothing is hidden behind a mode.
- **The two engines are separated by capability, not by rank.** `executeTool`
  now refuses a tool the project's engine cannot draw, in words the model can
  act on (`add_node` on Cinematic, `set_scene_react` on Fast), so a stale or
  invented call cannot write markup the renderer ignores. `set_scene_html` is
  the one deliberate exception: a legacy HTML scene stays editable, while a new
  HTML block on Cinematic is refused with a hint to use `set_scene_react`.
- **Each engine gets its own manual.** The canvas layer fields and keyframe DSL
  used to sit in the frozen system prompt of every project, including React
  ones. Cinematic now receives `reactReference` (component shape, motion globals,
  no canvas layers); Fast receives the layer fields and `dslReference`. Every
  tool definition carries an `[Engine: …]` tag and a test enforces it.
- **Prompt cleanup.** The "reason briefly / two or three lines / never draft in
  reasoning" block is gone (Effort decides how much the model thinks), the
  duplicated asset-download rule is gone, and the long THINKING OFF directive is
  now one line. The only thinking rule left is the true one: do not re-derive a
  number a tool already returned.
- Tests: 371 pass.

## 0.5.96

- **Effort is a real provider setting, and now it is wired like one.** DeepSeek's
  `GET /models` advertises `effort.supported_levels` per model (`low`, `high`,
  `max` with a default of `high`); the app was ignoring that field, guessing the
  ladder in the picker and trusting the guess on the wire. The catalogue is read
  now, cached per model, and the request sends the chosen `reasoning_effort` on
  every call. Measured on the same planning prompt: `low` = 1,142 reasoning
  characters in 7.3s, `max` = 5,692 in 12.5s — the control does what it says.
- **The thought cap is gone.** 0.5.95 switched thinking off for the rest of a
  turn after 4,000 reasoning characters, which could silence a model in the
  middle of a fix that needed the deliberation. That guard is removed: the model
  is never cut off for thinking, and effort is the one honest control. Quick mode
  still runs with no reasoning pass at all, and `think` stays in `usage.jsonl` so
  a slow turn can still be traced.
- **The prompt no longer rations thinking.** The “three lines / ~400 characters”
  rule is deleted; what remains is the loop prevention that is actually true:
  trust the number a tool returned instead of recomputing it. Deep mode plans at
  the start and revisits the plan when a tool contradicts it.
- **Off is always offered.** The provider lists thinking levels only, so the
  picker adds Off itself — it sends `thinking: { type: "disabled" }`, not a level.
- Tests: 368 pass.

## 0.5.95

- **Quick and Deep are two different engines now, not two adjectives.** Quick
  runs with no reasoning pass at all — a real three-scene teaser finished in
  58.5s with 0 thoughts and 0 reasoning events. Deep plans once at the chosen
  effort, then executes: measured on the same brief, one 8.8s thought (5.4k
  characters) and nothing after it, where the old build scattered 20–45s
  thoughts through the whole turn.
- **A reasoning budget, enforced.** `reasoning_effort` is accepted by DeepSeek
  but does not change how long the model thinks (measured: `low` 668 chars,
  `max` 732 on the same prompt), so the loop now does the work itself: the first
  request plans at the user's effort, every later request runs at low, and a step
  that passes 4,000 characters of reasoning switches the rest of the turn to
  no-thinking with an explicit EXECUTION MODE note in the transcript.
- **The ledger records how much the model thought.** Every request writes
  `think` (reasoning characters) to `usage.jsonl`, so a slow turn can be traced
  to deliberation instead of guessed at.
- **Mode and Effort say what they do.** The tooltips promised the two settings
  were independent; they are not. Quick skips thinking, Deep plans once and then
  runs briskly.
- **The files-changed card keeps a scene's name after it is deleted.** Labels
  were resolved against the *current* scene list, so every deleted scene fell
  back to the literal word “Scene” (or a raw `sc_…` id). A delete now reads the
  name out of the snapshot the turn started with, and an unknown scene is
  labelled `Scene abcd`, never a bare id.
- Tests: 365 pass.

## 0.5.94

- **Narration is measured at last.** `generate_narration` passed `assetPath()` —
  an async function — straight into ffprobe, so every take failed to measure, the
  error was swallowed, and each scene got an equal four-second window. In a real
  62.7s Urdu film that put line two at 4s (it starts at 7.2s) and left every
  scene after the first reporting no line at all; the agent then re-derived the
  timing by hand twice, 45s and 24s of reasoning, and still cut to a guess. The
  path is awaited, and scene lengths are re-timed from the take.
- **Seams follow the script, not the longest breath.** `chooseSegments` takes the
  line lengths and snaps each boundary to the nearest real pause, so a dramatic
  breath inside a sentence no longer splits it while a 19.7s segment swallows
  three lines.
- **`narration_map` reports a line for every scene.** A single take sits at 0s
  and is longer than every scene, so it was attributed whole to scene one and
  dropped as "the scene's own sound" everywhere else. It is ignored when it
  spans the film, each scene gets its slice from the script map, every row says
  `timing: measured | estimated`, and an unmeasured take is shared out by how
  much each line says instead of by equal windows.
- **The review stops flagging vectors it cannot see.** The depth check looked for
  `<svg`, but cinematic scenes draw with `<motion.svg>` / `<motion.path>` — all
  eight finished scenes were reported as having no vector and the agent spent
  eight patches adding detail that was already there. Thin is judged by
  composition (elements, vectors, images), not by line count.
- **Note counts include low.** The row said “ok · 0 notes” above a list of eight
  notes because only medium was counted.
- **Tool rows tell the truth about React scenes and the library.**
  `list_layers` reports “react · 4.8k chars · 52 lines” instead of “0 layers”,
  `library_search` counts matches instead of everything on the shelf, a sound
  item is refused while sound effects are off, and stock results show their tags
  so relevance can be judged before downloading.
- **The facts no longer read as “one budget for the whole turn”.** The reply
  ceiling is per assistant reply, which is what the model needs to know to build
  a film across several messages instead of compressing every scene to fit one.
- **Prompt:** read the retrieved playbook before the first scene, read a scene
  before rewriting it, treat stock as stock (never a historical figure or a real
  document), leave low-severity notes alone unless asked for polish, and send at
  most two scene writes per reply.
- Tests: 362 pass.

## 0.5.93

- **Copy under an answer hands over the whole turn.** It used to copy the reply
  text, which explains nothing when something went wrong. `lib/transcript.ts`
  builds a text report: the turn's header with date, duration and usage, every
  thought with its timing, every tool call with pretty-printed arguments, its
  summary and its real output, search results, diffs, the final response and the
  film's file list — the same merged set the card shows. Verified on a real turn:
  323,497 characters, 20 thoughts, 47 tool calls, 17 file rows.
- Tests: 355 pass.

## 0.5.92

- **The files-changed card belongs to the film, not to the last fix pass.** A
  build is several turns — build, render, review, repair, render again — and each
  turn reported only its own files, so the card under the final answer showed the
  two scenes that were repaired and none of the film's real files. Cards are now
  merged across every turn that touched the same video, the latest diff for a file
  wins, and only that film's last turn draws the card. Measured on the WWII chat:
  the card reads "9 files changed" instead of the two repaired scenes.
- Tests: 355 pass.

## 0.5.91

- **The chat history panel opens.** The header's clock button set an
  `historyOpen` flag that nothing rendered, so the click did nothing at all. The
  panel is mounted now: chats with their age and message count, rename, delete,
  New chat and Clear current, Escape to close.
- Tests: 355 pass.

## 0.5.90

- **Manual edit is three tabs.** The panel now reads Scene · Timeline · Audio.
  Timeline holds the two actions that shape the film's structure (add a scene,
  show/hide the layer column) and the working notes; Audio holds the narration's
  file, length and volume plus the repeatable Remove silence button. Only things
  that edit the generated video are in there — the chat keeps everything else.
- **The timeline toolbar is view-only**: zoom out, zoom in, fit. The silence
  button, the layer toggle and add-scene moved to Manual edit; the duplicate fit
  control is gone.
- **Drag the empty timeline to pan**, like a hand tool. Measured 0 → 180px on a
  180px drag.
- **No horizontal scrollbar under the timeline** — the strip is panned, not
  scrolled; vertical scrolling is untouched.
- Tests: 355 pass.

## 0.5.89

- **Real audio waveforms on the timeline.** `GET /api/projects/:id/waveform?src=`
  decodes the file with ffmpeg to 4 kHz mono, keeps the min/max of each bucket and
  caches the result under `.deepmotion/waveforms/`. Voice, effects and soundtrack
  clips draw those peaks on a canvas, and the bucket count follows the clip's pixel
  width — zooming in asks for finer peaks, so words and breaths resolve instead of
  a stretched 200-number sketch. Flat stretches are real silence.
- **The timeline can no longer clip its last lane.** The panel's height is
  `max(measured rows, the height you dragged)`, re-measured when lanes appear, so a
  remembered height shorter than the voice row is ignored instead of cutting the
  waveform in half.
- Tests: 355 pass.

## 0.5.88

- **The code pane no longer flashes.** The immediate tokeniser used VS Code's
  palette (orange strings) and was replaced a frame later by Shiki's
  github-dark-dimmed — that swap read as a yellow flash. Both layers now share one
  palette, so the hand-off is invisible.
- **Dead code removed**: the old `SceneThumb` (superseded by the ffmpeg filmstrip)
  and its `.tl-thumb` rule, the attachment chip row's CSS, and the silence-level
  select's styles.
- Tests: 355 pass.

## 0.5.87

- **Remove silence works again.** `assetPath()` is async, but the route used its
  return value directly, so `path.dirname()` received a Promise and every press
  ended in "Something went wrong on the local server" — the narration was never
  even read. The source, the target and the path handed to `splitNarration` are
  all awaited now.
- **Clicking empty timeline clears the focus.** A scene stays selected until you
  click the blank part of the timeline; clips, handles, ruler and layer heads keep
  their own behaviour.
- Tests: 355 pass.

## 0.5.86

- **Silence is one button, pressed again.** The low/high/zero selector is gone.
  Each press runs `silenceremove` again on the *already cleaned* take with a
  tighter threshold (0.45s → 0.28s → 0.14s), re-times the scenes to the result,
  and the button reads `Remove silence · 1/3`, `2/3`, then `Silence removed` and
  disables itself. The step lives on the project (`narration.silenceStep`), so a
  reload remembers where the voice got to.
- **Attachments live inside the composer**, the way Hermes shows them: a bordered
  card with the picture as its thumbnail, the file name, and the stored path
  underneath, with the remove control on the corner. Clicking opens the image in
  a lightbox; the old chip row above the box is gone.
- **The user bubble carries the file too** — the same card above the text, so a
  sent request shows what went with it.
- **Thoughts stop following themselves once they are done.** Auto-scroll now
  happens only while the thought is live; opening a finished one starts at its
  first line instead of the last.
- **A request and its reply are one block**: 2px between them, 14px between turns.
- Tests: 355 pass.

## 0.5.85

- **The timeline has a real filmstrip.** Each clip shows frames across its whole
  length, extracted with ffmpeg from that scene's rendered preview
  (`GET /api/projects/:id/thumb/:sceneId?t=`), cached as JPEG under
  `.deepmotion/preview/<video>/thumbs/`. Tiles are a fixed pixel width, so the
  count follows the zoom — a few wide tiles zoomed out, a dense strip zoomed in —
  never "one frame per second" regardless of scale.
- **Older scene renders count.** `preview-scenes` fell back to no URL whenever an
  edit changed the cache hash; it now serves the newest render of that scene and
  marks the set incomplete instead of pretending there is nothing.
- **Expanded tools read like Hermes**: `ARGUMENTS` key/value rows above an
  `OUTPUT` block with Copy. Every event opens now, and the body is the tool's real
  result — `summarizeDetail` prints the payload for unlisted tools and has proper
  sentences for `list_voices`, `list_sounds` and the audio generators.
- Tests: 355 pass.

## 0.5.84

- **Thoughts have a glyph.** The thinking row now shows a three-dot mark like every
  other event, in the same 14px cell — the earlier spiral turned into a blob at
  12px.
- **A thought watches itself.** It opens the moment the model starts thinking,
  scrolls to the newest line with no scrollbar to grab, and folds back to its
  one-line record when the thought ends. The scrollbar appears only afterwards,
  when there is something to scroll back to.
- **No top gap inside an opened thought** — 2px under the row, zero margins.
- **Every event opens, and every body is real.** Tool rows are always expandable
  and print the tool's actual result. `summarizeDetail` no longer returns '' for
  unlisted tools: it prints the payload (with `ok`/`hint` stripped), and the tools
  that had no sentence — `list_voices`, `list_sounds`, `generate_voice`,
  `generate_sound`, `generate_music` — now report engine, voice counts, file,
  duration and characters. A record that stored only "ok" falls back to the call's
  recorded arguments rather than pretending an output exists.
- Tests: 355 pass.

## 0.5.83

- **The timeline no longer clips its last lane.** The panel's height came from a
  guessed constant and from its own scroll box (which fed the measurement back
  into itself); it is now the sum of the real rows — header + ruler + each lane —
  so the voice lane is always inside the panel, with no empty strip under it.
- **Dragging the timeline actually resizes it.** The drag origin and starting
  height refs were never assigned, so every drag computed `0 - clientY` and
  clamped to the 96px floor. The handle records both on mousedown; a dragged
  height is honoured and never allowed below the lanes.
- **Restore is an icon.** The prompt's hover controls show Hermes' undo glyph in a
  16px square with the action in its tooltip instead of the word "Restore".
- **Every event starts on the same x.** A thought without a live spinner had no
  glyph cell, so its label started 20px left of every tool row. The cell is now
  always present, empty when idle.
- Tests: 355 pass.

## 0.5.82

- **The plate behind the sticky prompt is gone.** `.msg-user::before` painted a
  dark rectangle (plus a blur) behind the pinned message, which is what read as a
  black shadow following it down the transcript. The bubble is now opaque
  (`rgb(22,28,51)` — the panel with the blue wash flattened), insets 12px from the
  panel edges, and nothing is painted behind it.
- **The pinned prompt sits on a panel-coloured band**, edge to edge: the sticky
  row paints `--panel` itself, so nothing scrolling underneath shows above,
  below or beside the bubble, and it still reads as background rather than a
  plate. Bubble inset is 4px.
- **The clamp is line-accurate.** `-webkit-line-clamp: 4` replaces the max-height
  guess (paragraph margins made 101.2px equal 3.8 lines), so the fourth line is
  whole, fades under a 58% mask and ends with an ellipsis instead of sliced
  glyphs.
- **The clamp lands on a whole line.** 85.6px cut the fourth line through its
  glyphs; it is now `18px + 4 × 20.8px` = 101.2px, so four complete lines fade
  under a 62% mask.
- **The transcript dissolves into the composer** instead of being sliced on a
  hard edge — a 20px gradient above the input.
- **Scrollbar waits for the pointer**: 8px, 7% ink at rest, 14% on hover.
- Bullets sit 18px in with a 35% marker; the 84px void under the last turn is
  down to 64px.
- **Opened prompts stay pinned.** Opening the newest request used to drop it back
  into the flow; it now opens in place on the band, with its own 352px scroll
  window, and only leaves the top when a newer request takes the pin — older
  prompts were never sticky to begin with.
- **Balanced side space**: the pin band bleeds to both panel edges and holds the
  bubble 12px in on each side.
- **Each request is a turn box**, so the pinned prompt belongs to its own reply:
  scroll past the turn and the prompt leaves with it, while an opened prompt keeps
  its open state instead of haunting the transcript.
- **Prompt hover controls moved inside the card**: Restore and the timestamp sit
  in a reserved 16px row under the text — no plate, no blur, no shadow, nothing
  overlapping the message. Fade-in only changes ink, never layout.
- Tests: 355 pass.

## 0.5.81

- **The side gutter is gone.** A legacy `margin-left:-4px` on the scaffold toggle
  (left over from the old hover plate) pulled every event row four pixels left of
  the reply text and clipped its first glyph — "Thought" rendered as "hought".
  Rows are now flush with the paragraph they belong to, and the 12px indent I had
  added is removed too: Hermes has no scaffold gutter.
- **One authoritative block owns the row shape.** 18px line, 6px gaps, 11px label,
  10px tabular meta, 14px glyph cell, 44% caret that only shows on hover. Every
  earlier `.scaffold-*` / `.tool-*` rule is neutralised in that block, so the
  surface cannot drift again.
- **Meta stops echoing tool arguments.** A row used to print raw params
  (`name World War II — 1939-1945`); now it shows a duration, a count or a diff
  stat, and nothing else.
- **Thinking reads as a caption**: 12px/16px at 56% ink, 4px under the row, 10px
  before the next block, no card, no border, 128px scroll window.
- Tests: 355 pass.

## 0.5.80

Engines get their real names, a page that explains them, and the mode is Quick/Deep.

- **Names that say what they are**: `React Engine` (React 19 scenes, captured frame by frame) and `Canvas Engine` (canvas layers, native MP4). Used in the top bar, New Project and the guide.
- **Engine lives in the header**: a chip reading `Engine · React`, with both engines in its menu and a **Learn more about engines…** entry that opens a written page — what each engine is, how it works, what it is best for, what it costs in time, and a side-by-side table. Switching is offered from the page itself.
- **Mode reads `Quick` / `Deep`** (was Std/Deep).
- **Composer options breathe**: 10px between the options, no crowding.
- **The prompt's furniture floats on top of it**: the clock, Restore and Copy are positioned over the bubble's corner instead of living inside its scroll area, so expanding a long brief and scrolling never drags them along — and closing it puts the bubble back at its top line.
- **The pin is a clean card**: solid lid instead of a blur (the blur left a dark smudge behind the prompt), a crisp bottom hairline, and the Hermes clamp — four lines with the fade starting at 55%.
- **Square-ish chrome everywhere**: 6px corners on bubbles, cards, menus and the composer's options, 8px on the composer itself; only real circles keep their radius.
- **Events take Hermes' ladder**: 11px labels on an 18px line, 6px between rows, 10px meta, no hover plate anywhere — tool rows and thinking rows are text, not cards.
- **Thinking prints a label, never the reasoning**: `Thought for 1.1s` with no caret, no body, no raw chain-of-thought to open and scroll. The body styles that came with the old expandable view are gone.
- Tests: 355 pass. Installer and portable rebuilt.

## 0.5.79

The composer becomes a strip of plain words, and the engine leaves the prompt.

- **The composer's options are words, not buttons**: `deepseek-flash`, `High`, `Deep` — no border, no chip, no shadow; they take the text colour on hover and nothing else. The real control is `.picker-btn`, which is what the styles now target.
- **Effort reads `Off / Low / High / Max`** — the "— balanced" tails are gone everywhere, including the model list.
- **Engine left the composer**: it is chosen when the video is created (New Project) and changed later from the **Project** menu (`Engine: Cinematic → Fast`), which refuses once scenes are built — the same rule as before, in the place where project settings live.
- **Smaller, calmer metrics**: 10px corners (not a pill), 8px side padding, options at 11.5px on a 22px line, a 28px `+` with a 17px glyph, and 7px of air under the control row so nothing sits on the floor.
- **Usage moved to the footer, beside the version** (`151 req · 5.77M in · 277k out · $0.289`), opening the ledger on click.
- **Timeline**: resize is measured from the drag origin, so the panel no longer jumps when you touch the handle; default height is 150px and auto-fits the lanes that exist (no empty strip when a film has no voice or effects), and dragging past the default is honoured up to 360px.
- Tests: 355 pass. Installer and portable rebuilt.

## 0.5.78

Message meta, the timeline strip, and a release.

- **The message clock is Hermes':** `3:27 PM`, `Yesterday, 3:27 PM`, `Sep 28, 3:27 PM` — tabular numerals at 0.6875rem in tertiary ink, with the age and the full date in the tip. Copy is one quiet icon that turns green when it lands.
- **The prompt carries its own footer**: clock, Restore and Copy sit inside the bubble's bottom-right corner, on a soft scrim, revealed only while you are on the message — not a row under it, not a bar over the transcript.
- **Timeline header rebuilt**: a 32px strip with a hairline under it, `Timeline · 6 scenes · 24.0s` on the left, and on the right one `Silence:` select instead of four buttons, a shorter zoom slider, icon buttons for fit / layers / add, and 24px control heights that match the composer.
- **Track controls appear on approach** instead of sitting lit in every row; zoom and dividers step out of the way under 1024px, the scene count under 1240px.
- Removed the dead `.tl-silence*`, `.tl-text-btn` and `.tl-add` rules left by the old header.
- Tests: 355 pass. Installer and portable rebuilt.

## 0.5.77

The composer is one surface, the panel is resizable, and the CSS duplicates are gone. Not released yet.

- **Composer docked like Hermes**: the box is the surface — one 14px rounded rectangle, a hairline border, the text on top and a single quiet control row inside (`+`, model, effort, engine, mode, send). The band, the top rule and the extra padding behind it are gone.
- **Short labels**: `Studio` / `Fast` for the engine and `Std` / `Deep` for the mode; the model keeps its real id. The row never wraps inside the panel.
- **Usage moved to the app footer**: a quiet `12 req · 84.2k in · 9.1k out · $0.0412` button that opens the usage ledger — project totals, not the last turn's.
- **The assistant panel resizes**: drag its left edge (320–760px, clamped to the window), double-click to return to the shipped width; the width is remembered.
- **One border everywhere**: `--border` is the same hairline the composer and bubbles use, with `--radius-sm/md/lg` tokens.
- **Removed 6.3k characters of duplicated composer CSS** across `04-chat.css` and `09-ui.css` — several rules had been fighting each other, which is why earlier border and radius changes looked ignored.
- Tests: 355 pass.

## 0.5.76

The pinned prompt gets its Hermes shape, and the clamp has one owner. Not released yet.

- **Three lines and a faded fourth**, slightly narrower than the column (6px inset) — the shape itself says the brief continues, instead of a hard sliced edge.
- **Not glued to the top**: the pinned row keeps an 8px pad, and the row's opaque lid covers that strip, so a pinned prompt breathes without a line of the answer showing above it.
- **A click anywhere closes an expanded prompt**, not just a second click on the bubble; the panel itself never scrolls away under it.
- **Removed eight duplicate `.msg-bubble.is-clamped` rules** (08-polish ×2, 09-ui ×6) — one of them set `max-height: none !important` and silently beat every later rule, which is why earlier clamps were ignored. One rule now owns the clamp.
- Tests: 355 pass.

## 0.5.75

The prompt pins to the pane's top edge, and the scrollbar is an overlay. Not released yet.

- **Nothing shows above the pinned prompt**: the transcript's top padding is gone (the first row brings the gap back with a margin), the prompt sticks at `-1px`, and its lid is opaque — a blur alone left a line of the answer visible in the strip above it.
- **Overlay scrollbars everywhere**: a 10px transparent gutter with a rounded 4px pill that sits on the content (white at 12%, 22% on hover), plus `scrollbar-width: thin` for Firefox. No more carved gutter and no more flat grey bar.
- Tests: 355 pass.

## 0.5.74

The prompt bubble is the column, and its furniture moved out of it. Not released yet.

- **The user message spans the chat column**, the way a Hermes human message does — no right-aligned card with a gap on the left — and it pins to the top while its answer scrolls (`position: sticky`, with its own surface so text does not show through).
- **Copy, time and Restore left the bubble**: they are a quiet footer row under it, right-aligned, revealed on hover, so nothing sits on top of the prompt.
- **An expanded prompt is capped**: `min(50vh, 20rem)` with its own thin scrollbar, so opening a long brief no longer pushes the conversation off screen — the bubble grows a little and scrolls inside itself.
- **The `/` palette has two modes**: an empty box lists `Actions` first, then `Skills & rules`; typing before the `/` narrows it to skills and rules only, grouped under their own labels.
- **One card per film**: a turn that touched two videos now renders one changed-files card per video, and the diff no longer reports another film's scenes as deleted when the turn switched videos.
- **No “Open” button in the card** (Hermes has none): a row opens its diff, and the diff header carries “Open file”.
- Tests: 355 pass.

## 0.5.73

Checkpoints, the way Hermes does them: on the request, not in a card. Not released yet.

- **The checkpoint block is gone from the changed-files card** — and with it the Save button, which Hermes never had. The card is a card again: files, stats, diffs.
- **Restore lives on the user message**, where the request is: hovering a message shows `Restore`, which confirms the time, restores the project to the state before that turn, and keeps the state it replaced as its own checkpoint so the restore is undoable. The conversation is left intact and the dialog says so.
- **The restore path is verified end to end**: a checkpoint taken before an edit brings the scene back (`BEFORE`, not `AFTER`), and a `Before restoring …` checkpoint is kept for undo.
- Dead code removed with the block: the client `saveCheckpoint` call and the checkpoint CSS.
- Tests: 355 pass (2 new for restore).

## 0.5.72

The changed-files card and the composer, measured against Hermes. Not released yet.

- **Card header reads “N files changed”**, with the +/− total flush right like Hermes' changed-files card; the list stops at ~5 rows (9.375rem) and scrolls instead of pushing the composer away.
- **Rows line up**: the name takes the width, the language and the +/− sit in one right-aligned cluster, and the diff opens inside the row with both number gutters and GitHub's dimmed colours.
- **Attachment pills**: a 22px icon tile, the file name at `0.72rem` medium, and a circular remove at the top-right corner that appears on hover — the shape Hermes uses for composer attachments.
- **Checkpoint rows** take a hover surface with Restore tucked behind the row; every hover-only action is revealed on touch and keyboard.
- Tests: 353 pass.

## 0.5.71

Hermes' voice in the prompt, its effort clamping, and the composer's quiet chips. Not released yet.

- **`0 · VOICE` added to the system prompt** with Hermes' own rules: plain claims over adjectives; agree because it is right; depth is earned; preserve identifiers exactly and never “repair” a token that fails a format; do not narrate every tool call.
- **Effort is clamped, not rejected**: `clampEffort()` picks the nearest weaker level the model's cached capability list accepts (`max → high`, `high → low`), so a level the wire would refuse never reaches the request and the user's ask is never silently upgraded.
- **Composer chips read like Hermes'**: attached files are a small surface with one icon, the name, and a remove that appears on hover; the pad above the box holds them on their own row.
- **Checkpoint rows** take a hover surface with the restore tucked behind the row, matching the changed-file rows rather than sitting as permanent blue text.
- Tests: 353 pass (3 new for effort clamping).

## 0.5.70

Created files look like created files, and a search looks like a list. Not released yet.

- **A new scene opens as its file, in colour**: the row carries the diff the tool wrote (`create_scene +28 −1`, then `set_scene_react +4 −1`), green for added lines, red for removed, two number gutters — the same shape as a Hermes file-edit card. Patches show their own diff too.
- **Search results are a list, not a sentence**: `web_search` returns its hits into the row (title at reading ink, `host · url` under it at meta ink) with the query above them; verified live with five real hits.
- **No more “Crafted cinematic React scene”**: writing a scene reads `Wrote scene “Card test”` / `Writing scene`, the way Hermes names a file write. `patch` rows read `Patched “Card test”`.
- **Tool icons cover the Hermes names** (`patch`, `skills_list`, `skill_view`, `web_extract`, `render_preview`, library and video tools), and the live event carries `diff`/`searchHits` so the row is complete before a reload.
- Tests: 350 pass.

## 0.5.69

Provider retries in the open, and Hermes' edit tool. Not released yet.

- **“Waiting on the provider — retry n/4 in Ns”** in the chat while a dropped socket is retried, with the attempt number, the countdown and the reason code. The answer continues from what is already written, and the turn no longer dies into an error the user has to answer by typing continue. Verified with the fault hook: `retry {attempt: 1, of: 4, wait: 874, code: stream_interrupted}` → the turn finished normally.
- **`patch` replaces `edit_file`/`patch_file`** with Hermes' own name, arguments and description (`path`, `old_string`, `new_string`, `replace_all`), fuzzy matching over the snippet the model actually read, a unified diff back, and scene validation after the edit. The legacy names still execute for old chats but are no longer offered.
- **Every editing call shows its diff inside the row** — green added lines, red removed lines, two number gutters — for `patch`, `write_file` and every scene mutator (`set_scene_react`, `update_scene`, …), because the agent snapshots the file before and after the call.
- Tests: 345 pass (4 new for `patch`).

## 0.5.68

Hermes parity, phase 1: the transcript and the code view.

- **Tool rows now read like Hermes**: a glyph cell, the line, one fact (duration, count, or the arguments a reader would ask about), and a caret that sits next to the text and appears on hover. A running call narrates itself in the present tense ("Reading reference") and switches to the past when the result lands ("Read SKILL.md").
- **The body shows the result, never the row again.** A result that only repeats the line is not expandable and has no caret; the body is an `Output` section with the text in a 5rem scroll surface and a Copy that keeps the full output. Paint is capped at 20 000 characters; the copy is not.
- **Scene builds stopped opening into noise** — their outcome is the scene, which the row already names, so they stay closed.
- **Changed files open into a real diff**: two number gutters, `+`/`-` lines on GitHub's dimmed palette, context trimmed to two lines, clipped at 240 lines. `server/summaries.mjs` computes the unified diff from the scene JSON before and after the turn.
- **Scene code reads like Hermes**: Shiki with the `github-dark-dimmed` theme (the same engine and theme as the Hermes transcript), `#0d1117` surface, dimmed line numbers, with the old tokeniser painting instantly while the grammar loads.
- `docs/parity-plan.md` — the phase map, file by file.
- Tests: 341 pass.

## 0.5.67

`analyseScene is not defined`, and the small voice jump at scene changes.

- **The preview no longer reports a phantom failure.** The blank check calls `analyseScene`, and the import for it had never landed in `server/routes/export.mjs` — so every scene of a 0.5.66 preview raised a ReferenceError and the overlay said “N scenes need a fix” although the renders were fine. Fixed, and a regression test now asserts that every helper the export route calls is imported (the class of bug `node --check` cannot see). Verified end to end: a real `preview-stream` on a six-scene project returns `{ok: true, failed: []}`.
- **The blank verdict is cached beside the clip** (`.look.json`, keyed by mtime), so a second preview does not re-run two ffmpeg passes per scene.
- **No more voice jump when the picture moves to the next scene.** The player used to re-time *all* placed sounds on a scene switch, which restarted the one continuous narration mid-file — an audible skip. `resyncEffects` now re-times only the one-shots; the voice and the bed keep running.
- **The playhead drags while the film is playing.** Scrubbing used to fight the video clock: the seek was overwritten on the next frame, so the line looked stuck. A drag now pauses playback first (the video seeks to the playhead while paused), and the line has a 12px grab target on both sides with a `col-resize` cursor.
- Tests: 341 pass.

## 0.5.66

Real word timings from the voice, and a motion kit that is fast by default.

- **ElevenLabs alignment, not an estimate.** Narration is generated through `/v1/text-to-speech/{voice}/with-timestamps`; the character-level start/end seconds are grouped into words and written into the narration map (`timing: "measured"`). `generate_narration` uses those seconds for every word, and the take keeps its leading silence so the times stay true — trimming is the user's own silence remover, not an invisible shift before the picture is built.
- **Fallback stays honest.** If the endpoint or the model refuses, the plain take is used and the map marks the timings `estimated`; nothing dies and no generation is wasted.
- **The motion kit ships in every scene**: `window.DMCKIT` with `pop`, `slide`, `wipe`, `stagger`, `count`, `type`, `mark`. Each is a paused Web Animation with a millisecond `at`, so the renderer's clock lands it on the same frame in the preview and the export. Verified: a wipe at `at: 400` leaves the frame dark before the beat (`YMAX 22`) and fully revealed after it (`YMAX 255`).
- **Fast by default in the prompt**: a cut-in is 140–320ms, a counter 500–900ms, a wipe 300ms; ten spoken words carry several beats, not one long fade.
- **New playbook `motion-kit`** (skills index now 20): the helper table, timing rules, and recipes — a number that counts, a staggered list, a word wiped in on its own second, a transition panel at 0.
- Tests: 340 pass (2 new for alignment).

## 0.5.65

The black-scene bug, found and fixed — plus the words on screen now have to be the voice.

- **Root cause of black scenes: React error #62.** Every scene written as plain HTML was converted into a JSX component and handed to React, which refuses a string `style` attribute. The mount threw, the catch panel never showed, and the frame stayed black while ffmpeg exited 0. Static markup now mounts as HTML with its CSS animations driven by the seek runtime; only real components go through the JSX transform. Verified end to end: a white test scene went from 92% black to `mean luma 234.8, contrast 255, blank false`.
- **The preview now reports blank scenes to the Fix button.** The preview stream measures each rendered (and cached) scene with `blackdetect`/`signalstats`; a blank one raises `sceneFailed` with “rendered blank — N% of the frame is black”, so the existing card shows it and **Fix with the agent** sends the numbers, the scene name and its id.
- **A restore point per change card.** The checkpoint is created before a work turn's first edit and attached to that turn's `changes`; the card shows its own single checkpoint instead of the project's newest four, which made every card look identical.
- **The words on screen must be the line.** `server/sync.mjs` reads the visible text out of a scene and compares it with the narration line: below 50% word coverage, or a different script, the turn is sent back with the exact line and what the frame actually says, and must fix it before the preview gate.
- Tests: 338 pass (3 new for scene mounting, 3 for script sync).

## 0.5.64

Renderer diagnostics, and what the black-frame hunt found.

- **The browser renderer can now show why a page failed**: `DMC_RENDER_DEBUG=1` turns on `Runtime.consoleAPICalled` / `Runtime.exceptionThrown` forwarding, so a scene whose script threw prints `[page error]` instead of writing a black video and exiting 0. The CDP client grew the event hook this needs.
- **Stage CSP allows its own frames**: `frame-src`/`child-src` for this origin and inline documents, `object-src 'none'`, `base-uri 'none'`. Previously frames fell back to `default-src 'none'`.
- **Honest status**: a white test scene still renders black in isolation, and a direct headless screenshot of the generated stage is black too — the failure is inside the stage document, not the capture loop. The iframes are `display: none` until each scene posts `dmc:ready`; that handshake is where the next fix goes. The blank-scene detector from 0.5.63 catches the result either way.
- Tests: 332 pass.

## 0.5.63

Blank scenes are caught, not shipped.

- **DeepSeek cannot watch frames** — it reads text only — so a rendered scene is described in numbers the model can act on: `black_ratio`, `mean_luma`, `min_luma`, `max_luma`, `contrast`. Measured with `blackdetect` and `signalstats` on the actual file, at 4 samples per second.
- **Blank means no picture, not a dark design.** A scene is blank when it is ≥90% black with nothing bright anywhere, or when its luminance range is under 10 — a solid fill, a failed mount, type the same colour as the background. A dark background with one line of white type keeps a wide range and passes.
- **Cached scenes are checked too**, because a scene can be black because it was always black.
- **The agent is told, with the numbers**, and must fix that scene (`set_scene_react`, then `render_preview` with `force: true`) before it may answer. `render_preview` now returns `BLANK — <scene>: 92% black, mean luma 16`.
- Tests: 332 pass.

## 0.5.62

Switching sound effects off actually switches them off.

- **`generate_sound` refuses while the switch is off** — no local render, and above all no paid ElevenLabs call for a clip that could not be placed. The error says why and tells the agent to report it rather than retry, and the state reaches the model in APP FACTS (`sound effects are OFF`).
- **`audio.generateSound` enforces the same rule** for every other caller, so a route or a script cannot bypass the switch.
- Verified with a regression test: with `soundsEnabled: false` and the engine set to ElevenLabs, the tool rejects with “switched off”, the audio module rejects too, and the facts block carries the state. Nothing touches the network.
- Tests: 332 pass.

## 0.5.61

The picture follows the words.

- **Voice first, enforced.** The prompt now says a narrated film writes and places the voice before a single scene exists, because a scene written before the narration map is a guess.
- **Word timings in the map.** `generate_narration` writes `.deepmotion/narration.json` with every line's window and, inside it, the second each word starts. `narration_map` returns those per scene (`words[]`, `line_duration`, `out_of_sync`). Words are placed by their share of the spoken line — within a few frames of the speaker, and exact enough to move a shape on the word.
- **Animation on the words, not on the scene.** The craft section now demands several beats per line: the number ticks on the number, the item lands on the item, the frame changes when the sentence says it changed — and a scene that would sit under any other sentence is called wrong for this one.
- **The sync gate.** Before a narrated film may be answered, the turn compares each scene's duration with its line; a scene more than 0.3s off gets a message back with the exact numbers and must be fitted (`fit_scene_duration`) before the answer. Runs once, before the preview gate, from the same map.
- Tests: 331 pass.

## 0.5.60

One narration take, scenes that follow it, and a silence remover the user controls.

- **Narration is one file, whole.** `generate_narration` speaks the script in a single request and places that one file at 0s — no per-scene cuts, no trimming of the original. The pauses stay exactly as spoken.
- **Scenes follow the voice.** The tool measures where each line sits inside the take and sets every scene's duration to that span, so a scene no longer ends with dead air after its words. The screenshot case (2.8s scene, 1.9s line) becomes a 1.9s scene.
- **Silence remover on the timeline.** A small group next to the timeline title — **Off · Low · High · Zero** — filters the single take (`silenceremove`, 0.45s/-40dB, 0.28s/-32dB, 0.14s/-26dB), re-measures it and re-times the scenes to the cleaned audio, so the picture stays on the words. The original asset is kept.
- **The “no readable duration” bug is fixed.** Duration is read with `ffprobe` first, then `ffmpeg -i`, then the decode log; a take that cannot be measured is still placed whole instead of being thrown away.
- **A scene trim catches on the last word.** Dragging a scene's right edge snaps to the end of the voice clip inside it (within 100ms) — a detent you can drag through, like the trim in CapCut.
- **One preview render.** The agent, the gate and the editor write and read the same per-scene cache, and a project now runs one render at a time; a second request waits instead of fighting for the same files.
- Tests: 331 pass (2 new: duration reading, silence removal measured on a real ffmpeg run).

## 0.5.59

The build is not done until the film renders — and the agent now says what it is doing while it works.

- **The preview gate.** After a cinematic build the turn itself renders every scene, waits, and reads the result before the agent may answer. If a scene produced no frames, the real renderer error is handed back to the model, which must fix that scene and render it again (`scene_id` + `force`). Once verified, the answer is written. A turn that already called `render_preview` does not render twice.
- Verified live: a two-scene test film produced `load_skill → set_scene_react ×2 → review_scene → render_preview → review_project → render_preview`, with the answer only after the renders passed (“Now I'll check both frames and render. Done — both frames render clean”).
- **Work talk is first person and English**, as asked: “I'll check the cinematic scene conventions, then build two 2-second scenes.” The finished reply stays in the user's language.
- Tests: 329 pass.

## 0.5.58

One narration take, checkpoints you can return to, and a footer that tells the truth.

- **`generate_narration`: one voice, many scenes.** The whole script is spoken in a single request — so pitch and energy stay the same across the film — then cut at the pauses the voice itself left, with the leading silence trimmed. Every line points at the same file with its own `trim`, so the film carries one take and one asset. Falls back to per-line clips when the engine’s character limit refuses the script (the error says which limit).
- **Checkpoints and restore.** Every turn that changes the film leaves a checkpoint (project.json + the scenes it points at) inside `.deepmotion/checkpoints`; the change card lists the last four with a Save button and Restore. A restore is itself undoable: the state it replaces is checkpointed first. Verified: save → add a scene → restore returns the earlier film.
- **Undo/redo never crosses films.** Snapshots carry the video id, and a stack is cleared when the film changes; an undo from another video is refused instead of silently rewriting the wrong one.
- **The agent knows which engine it is in.** APP FACTS now states that `render_preview` exists only on the Cinematic engine and that the Fast engine draws live — so it cannot wait for a preview that will never come.
- **Status footer**, 22px: backend state (live `/api/health` every 30s) and platform on the left, build version on the right, read from the running server. The app grid gained a third row for it, so no panel is squeezed.
- **Export modes measured** (`scripts/bench-export-modes.mjs`, 4s 1080×1920 sample): Balanced 1,959 ms / 127 KB · Fast 1,090 ms / 96 KB · Flash 636 ms / 268 KB. The modes change the encode, not only the label.
- Tests: 329 pass.

## 0.5.57

A film is only finished when its scenes actually render.

- **`render_preview` tool.** The agent can now render the open video's preview on the machine, scene by scene, and read the real result: which scenes produced frames, and the renderer's own error for the ones that did not. One retry runs inside the tool, so a transient browser start is not reported as a broken scene. Verified end to end: two scenes, 2/2 rendered, `ok: true`.
- **Fixing is part of finishing.** The prompt now says a Cinematic film is not done until `render_preview` reports every scene rendered; on a failure it reads the error, fixes that scene and renders that scene again (`scene_id` + `force`).
- **The preview says what failed.** When scenes produce no frames, the stage shows their names and the renderer's message, with two ways out: **Retry those scenes** (only the failures) and **Fix with the agent**, which sends the scene ids and errors into the chat so the agent can repair the code.
- Failures are collected per scene (`sceneFailed`, `failed[]`) instead of cancelling the whole preview.
- Tests: 325 pass.

## 0.5.56

Interrupts, error cards and the way a reply is drawn.

- **Stop then send works.** A message sent a moment after pressing Stop met “the agent is already working” because the abort had not unwound yet. The server now waits for the previous run to release the project (up to three seconds) before accepting the next message, and the editor keeps the draft in the box with a plain notice while a run is live instead of losing it.
- **“Clear error” no longer wipes the conversation.** It cleared the chat; it is now **Dismiss**, which only closes the error card. Retry and Open Settings stay.
- **Markdown renders while it streams.** Text steps were printed raw, so `**` appeared until the turn finished and occasionally stayed. A streaming balancer drops a half-written marker and the step text is rendered as markdown from the first character; final replies are balanced too.
- **Work talk is English; the reply is the user’s.** The between-tool line is now explicitly English regardless of the request language — the finished answer stays in the user’s language and script.
- **Reasoning stays small.** No JSX, JSON, scene copy or tool arguments inside thinking; two or three lines for one scene or one edit, and a plan belongs in `set_plan`, not in an essay.
- **The preview joins again.** Since 0.5.54 the step that concatenates per-scene renders called ffmpeg with an undefined `mode` variable, so every preview ended in a server error: scenes rendered, the film never assembled, and the status reset to zero. `mode` is now a real parameter (default balanced), and a full preview finishes with `ok: true`.
- **One bad scene no longer cancels the rest.** Failures are collected per scene and reported in `failed[]` with a `sceneFailed` event; the other scenes still render, and the join runs when everything that could render has.
- **Re-render works on what is missing.** The button counts the scenes with no preview and rebuilds only those (`Re-render 3`); when nothing is missing it asks before rebuilding the whole film. A scene with no preview also offers “Render this scene only”.
- **Status is a count, not a number that jumps**: “Rendering 3 of 7 scenes — 42% · 2 failed”.
- Tests: 325 pass (6 external stock/ElevenLabs tests fail only when the free APIs rate-limit a parallel run; they pass on their own).

## 0.5.55

Playback, progress and the small things around them.

- **A film plays through.** The end of a scene used to replay that same scene (or stop), so a finished video never played as one piece. The player now advances to the next rendered scene from its first frame, wraps only when loop is on, and stops at the end when it is off.
- **A paused film stays paused** when a new render arrives — the picture no longer starts itself.
- **Render status is stable**: “Rendering 3 of 7 scenes — 42%” instead of a scene number that jumped 1 → 3 as renders finished out of order.
- **Renaming a film updates the left panel at once**, and any film the agent creates, renames or deletes appears without switching videos.
- **The export estimate follows resolution**: 4K is four times 1080p’s pixels, so the frame count and the time estimate move when size, frame rate, quality or speed mode change.
- **Layer column is denser**: 22px rows, 16px buttons, one-line names — readable at a glance while a film plays.
- Tests: 325 pass.

## 0.5.54

Multi-video correctness: what the editor shows, what the agent edits, and what gets rendered are now the same film — plus the app's real limits are in every turn.

- **`rename_video` no longer fails.** It called `loadProject` without importing it, so every rename ended in “Something went wrong on the local server”. Fixed, and a tool-layer test now runs all five video tools end to end so a missing import fails the suite.
- **Previews are per video.** Scene clips, the joined render and the cache manifest live under `.deepmotion/preview/<videoId>/`, and the editor's local cache is keyed by video too. The old project-wide cache could replay the first film's clips while the second was rendering.
- **The open film is the film that gets edited.** The editor sends its `videoId` with each message; if the server still had another film active, it switches before the turn runs and tells the editor. A stale client can no longer write one film's scene into another — `saveProject` drops foreign scenes instead of adopting them.
- **Exports carry the film's name** (`project-video-timestamp.mp4`), so two videos exported in the same minute no longer collide, and the soundtrack mixed is that film's own.
- **Truncated scene calls recover.** A call cut off by the output limit is retried up to three times with its measured size and a concrete split plan (frame and anchors first, sections via `edit_file`); the prompt now states the real per-call budget so the first attempt fits.
- **APP FACTS in every working turn**: what the app is, where projects live, the storage shape, the engine in use, every limit read from `LIMITS` (200 scenes, 24 videos, 96 layers, 0.4–180s, 4000 chars, 240–4096px, 1–60fps, 120 sounds), file and upload caps, the current output-token budget and derived character ceiling, the context window, and the live model/thinking/effort settings.
- **Export dialog, rebuilt.** It names the film it is exporting (“roman empire” · 1080×1920 · 30 fps · 1m 00s), shows the frame count and a time estimate taken from this machine’s last export, and locks its close button and settings until the render is stopped. Animated GIF is gone.
- **Four speeds**: Balanced, Fast, Flash and Smart. Flash warns before it is chosen and trades file size and heat for time; Smart measures a second of frames and adapts; the browser renderer maps them to ffmpeg presets and thread use, the canvas renderer to encoder preference and yield cadence.
- **Exports carry the film’s name** in both engines, so two films exported in the same minute no longer collide.
- Tests: 325 pass.

## 0.5.53

Every prompt the app sends to the model is English — instructions and examples alike.

- The work-talk line now demonstrates itself in English: “First I will check the assets, then write the scene.” No Urdu, no Hindi, no Roman Urdu appears in any system prompt, tool description or skill body; the reply-language rule stays an English instruction (“answer in the language the script the user wrote in”), it is no longer illustrated with foreign text.
- Verified: the full system prompt (18,851 chars), the chat prompt, the compaction summariser prompt, tool schemas and the 19 bundled playbooks contain no non-Latin script.

## 0.5.52

Polish on the video/library work, plus the answer to "which film did that change land in?"

- **Changes say where they landed.** A turn's change card now names the video (“5 changes in Second film”), and marks any row whose file belongs to a different film. Bookkeeping diffs to `project.json` (scene ids shifting when a scene is added) no longer appear as “Project settings +8 −4”.
- **Library search is ranked, not substring-only.** Exact name, then name prefix, then tokens in the name, tags, category and kind — every word must appear — with recency as the tie-break. No embeddings, no model call: the words people file a sound under are the words they search.
- **The library refuses what it cannot safely serve.** Extensions allowlisted (audio, images, video, fonts); SVG, HTML, JS, archives and executables are refused; the first bytes must match the claimed type; served with `nosniff`. Uploads are limited to 20/minute, edits 90/minute (429 with `Retry-After`); project asset uploads 60/minute.
- **The agent narrates its work** in the user's language between steps (“Pehle assets dekhta hoon, phir scene likhta hoon”), and knows how many videos the project holds, which is open and what each contains.
- **Naming a film switches to it.** `set_video` moves the editor with the agent, and the selection follows to that film's first scene. Scenes from any video can be read with `read_file`, including films that are not open.
- **Touch and narrow layouts**: video rows, library rows and their actions get real tap targets, the library bar stacks and its kind strip scrolls sideways.
- Tests: 323 pass (9 new — library ranking and upload refusal, multi-video persistence, duplication and deletion).

## 0.5.51

A project is now a series, not a single film — plus a shared library and Hermes-style context compaction.

- **Videos in a project.** `project.json` holds `videos[]`; every scene carries its `videoId`, and the active video supplies the scenes, sounds, brief and music the editor shows. One file format, hydrated on load and folded back on save; existing projects migrate themselves the first time they are opened. New tools: `list_videos`, `create_video`, `set_video`, `rename_video`, `delete_video`.
- **Left panel: Videos.** A row per film with scene count and length, the active one marked; click to switch, double-click to rename, hover to duplicate or delete, `+` for a new film. Scenes below belong to the selected video.
- **Shared library.** `~/.deepmotioncode/library` keeps music, effects, images, clips and fonts across projects, with kind, category, tags and size. A modal Library (Assets tab or Settings) uploads by button or drop, searches, filters by tag, renames in place, previews audio and copies an item into the open project. `library_search` and `library_add` give the agent the same shelf; access is per project and can be switched off.
- **Context compression.** `/compress` in the composer, plus an automatic pass before a turn once a chat passes 64k tokens. Older turns become one summary — what was asked, which videos exist, standing preferences, what is unfinished — shown in the chat as a collapsible `Context compacted` line and read by later turns as `<context_summary>`.
- Verified end to end on the dev server: the agent created a second video, searched the library, placed its piano bed at 0.5s on the new film's timeline, and the chat compacted 16 messages into one summary (616 → 432 tokens).

## 0.5.50

Prompt and trace pass, benchmarked against Hermes Agent's own system prompt.

- **Identity carries the sizing rule**: a question gets a sentence, a finished film gets a short report; say what is true rather than what sounds impressive.
- **No turn ends on a promise** — anything announced is done in the same turn.
- **Held against the request** before the closing report: every subject, word, number and constraint the user named is in the film, at the length they asked for.
- **Literal preservation**: names, spellings, prices, claims, URLs and hashtags the user supplies go in exactly as written — not tidied, translated or "improved".
- **Playbooks are conventions, not documentation**: load the one that covers the craft about to be used, even when the answer feels known.
- **A fact a tool can answer is never guessed** — price, date, spec, brand colour, spelling; assumptions are named when the turn proceeds without one.
- **Tool detail reads like a trace**: mono tool name, quiet key/value rows, output on a hairline rail, no "ok" badge and no framed input boxes.
- **Skills are retrieved, not hoped for**: the two playbooks that match a request are in the turn's context with their section titles, and search ranks name and summary far above body text.

## 0.5.49 — voice-first timing, search that retries, thinking that follows itself

**Voice first, picture second**

- New **`narration_map`** tool: every narration line with `starts`, `in_scene`,
  `ends`, the silence around it, and each scene's `suggested_duration`
  (speech + 0.5 s). Verified: a 2.444 s line on a 5 s scene suggests **2.9 s**.
- **`fit_scene_duration` now prefers the voice** over the copy estimate: it never
  shrinks a scene below its last spoken word (verified 5 s → 2.9 s).
- The playbook and the `voiceover` skill changed order: brief → assets → scene
  shells → narration → **measure** → scenes at the measured length → effects →
  review. The renderer seeks frames to exact times, so drift came from writing the
  picture before the voice, not from render latency.

**Web search**

- The local engine now tries `auto` then `html`, eight seconds each, and returns
  **empty instead of an error** when a site answers “no results” — then retries
  once with a simplified query (quotes, stop words and operators removed).
- Errors are classified: rate-limited gets “wait a few seconds or switch engine”,
  a genuine miss says so and tells the model to stop repeating the same search.

**Chat**

- Thinking **auto-scrolls while it streams** (only when you are already at the
  bottom — scrolling up holds your place).
- The closing report has a shape now: one bold line and 3–6 bullets, not a run-on
  paragraph. No heading inside a chat reply, no tool names unless one failed.

## 0.5.48 — the exporter knows which keychain it is looking at

Pinning `userData` was not enough: electron-builder's portable build overrides it,
so `npm run keys:dev` still guessed the wrong identity and failed to decrypt.

- The app now writes `keys.meta` next to `keys.enc`, recording the exact
  `userData` it encrypted with. `npm run keys:dev` reads that file and points
  Electron at the same folder, so the export works for the installed build, the
  portable build, and any future rename without a flag.
- `DMC_KEYS_APPDIR` still overrides it when a blob comes from somewhere else.

## 0.5.47 — one keychain identity, and a way back to dev

Electron derives the safeStorage key from the app's `userData` folder, so the
installed build and the portable build were encrypting with **different** keys and
neither could read the other's file. Pinned it:

- `app.setPath('userData', <appData>/DeepMotionCode)` at startup, for both the
  installed and the portable build. Keys are now portable between the two.
- **`npm run keys:dev`** decrypts `keys.enc` into `.env` for the plain Node dev
  server (which cannot use safeStorage), so `npm run dev` keeps working after the
  packaged app has moved the keys into the keychain. Set `DMC_KEYS_APPDIR` if the
  blob belongs to another identity.
- Verified on this machine: packaged app adopted the plain keys, wrote
  `keys.enc`, deleted `.env`, answered `hasKey: true` and passed the ElevenLabs
  test (24 voices); `npm run keys:dev` then restored dev.

## 0.5.46 — fewer, better skills; a clock on every call; keys in the OS keychain

**Skills: 28 → 19, formed by merging what said the same thing**

- `motion` ← motion-design + motion-and-timing + animate-scenes (principles, timing, scene plans)
- `motion-briefs` ← motion-brief-writer + motion-prompt-writer + reference-to-motion
- `sound-design` ← sound-design + ui-sound-palette + sfx-elevenlabs (design rules, interface cues, cloud prompts)
- `voiceover` ← voiceover + elevenlabs-voice
- `data-and-charts` ← data-and-charts + animated-chart
- `motion-graphics` ← motion-graphics + reel-export
- Every merged playbook keeps its sources as H2 sections, so `load_skill(name, { section })` still reads one part instead of the whole file. Index is now **~490 tokens** (was ~780).

**Tool rows tell the time**

- A running call shows its own seconds; past a minute it says `still running · 63s` so a hung fetch no longer looks like a fast one.

**Faster reads**

- Independent read-only calls in one step now start together and are consumed in order — same transcript, same guards, less waiting (verified by `agent-tool-messages`, `read-memo`, `tool-limits` tests).

**Keys in the OS keychain**

- Packaged app: keys are encrypted with Electron `safeStorage` (DPAPI on Windows) into `keys.enc`; the plain `.env` is migrated once and deleted. The server is a utility process, so main decrypts at launch into its environment and re-encrypts on save (`set-secret` message).
- Dev (`npm run dev`) keeps the `.env` file — and if encryption or messaging is ever unavailable, writing falls back to `.env` instead of losing the key.

## 0.5.45 — skill packs, sound that lands on the beat

Thirteen new built-in playbooks (all MIT except the one we wrote ourselves), a
scene beat that narration and effects sync to, and role-based levels in the mixer.



**Skills (bundled, MIT, loaded on demand)**

- **motion-design** — LottieFiles' MIT playbook: timing, easing, choreography, the
  Disney principles as decisions a scene can take.
- **Ten Charlie Hills skills** (MIT): `motion-effects` (16 interface/type effects),
  `motion-brief-writer`, `motion-prompt-writer`, `milestone-reveal`,
  `launch-video`, `animated-chart`, `title-sequence-3d`, `reel-export`,
  `reference-to-motion`.
- **stage-show** — original text for this app (cursor arcs, anchors, acts, poster
  frame). Benji Taylor's upstream skill declares no licence, so none of its text
  is copied.
- Provenance and licence per skill: `docs/skills-bundled.md`; the Customize card
  shows `source` and `licence`.
- Fixed: `listSkills('both')` returned only engine-neutral skills, so Customize
  hid every Cinematic-only playbook (15 of 24 were listed). It now means “every
  engine”.
- Index trimmed to one ~78-character line per skill (24 lines, ~2.4 KB).

**Sound: placement, level and prompts**

- **`beat`** on a scene (`set_scene_react`/`set_scene_html`/`build_scene`/
  `update_scene`): seconds until the first element lands. Narration defaults to
  `beat − 0.05`, effects to `beat`, so sync comes from the scene instead of a
  guess. Verified: beat 0.6 → voice at 0.533 s, effect at 0.600 s.
- **Levels by role**: effects default 0.5 (ceiling 0.85), beds 0.32, voice 1.0 —
  no more every-sound-at-0.8. In the mixer, an effect overlapping a line is
  pulled down 4.4 dB.
- `projectSounds()` keeps the lane (`voice`/`music`/`effect`); dropping it made
  the ducking rule unreachable.
- Cloud SFX prompts get a production line appended (“single clean sound effect,
  close-miked, dry, no music, no speech, no ambience, studio quality”) and
  `prompt_influence` defaults to 0.4 — the generator stops making cartoon noises.
- `sound-design` skill gained: beat anchoring, level table, ElevenLabs prompt
  craft with worked examples, and where **not** to place a sound.

## 0.5.44 — a stale environment key can no longer shadow the saved one

The installed build showed `from ELEVENLABS_API_KEY` where the masked key should
be, and “Test key” answered **ElevenLabs rejected that key** — while the same key
worked in development. The machine had an **old user-level environment variable**
`ELEVENLABS_API_KEY` (…dff8, dead: `/v1/user` → **401**); the app read the
environment first, so it used that key instead of the valid one saved in
`~/.deepmotioncode/.env` (…11cc, 24 voices, starter plan).

- **The file is now authoritative; the environment is the fallback** when the file
  has no entry (CI still works). A key saved in the app is always the key used.
- `setSecret()` writes through to `process.env`, so saving a key takes effect in
  the same session — no restart.
- The UI shows the **masked key** (`••••11cc`) with the source as a separate,
  quiet line, instead of printing `from ELEVENLABS_API_KEY` in the value slot.
- Tests: 6 secrets tests, including “a stale environment variable cannot shadow a
  saved key” and “the environment is still used when the file has no entry”.

## 0.5.43 — a saved key is usable immediately

Moving the keys to `.env` left one stale copy behind: `saveSettings()` blanked the
key fields in the object it cached in memory, so right after saving a key the app
answered “ElevenLabs rejected that API key” until a restart, even though the key
was on disk and valid.

- The cache is now re-read from `.env` at the end of every save, so the next
  status call sees the new key.
- Verified live: save → `hasElevenKey: true` → `/api/voice` reports **24 voices,
  available** in the same process, and a real TTS call returns `eleven_v4_turbo`
  audio (1.5 s). The cloud sound engine also reaches the API (bytes returned).
- Regression test: `a key just saved reads back without a restart` (5 secrets
  tests total).

## 0.5.42 — keys in .env, a scene that cannot be erased, thinking that stays in its card

**Secrets**

- **All API keys move to `~/.deepmotioncode/.env`** (`server/secrets.mjs`): DeepSeek, ElevenLabs, Pixabay. Written `0600`, never returned by an API, never logged. `settings.json` keeps preferences only — a key an older version left there is moved on first load and deleted from the JSON. A real environment variable still wins over the file.
- 4 tests in `server/test/secrets.test.mjs` cover the move, the mode intent, legacy migration and env precedence.

**The scene-overwrite bug from the last run**

- `set_scene_react` with no `scene_id` used to fall back to the selected scene (or “the only scene”) and **overwrote the scene just written**. It now fills only an *empty* placeholder and otherwise creates a new scene, returning `created: true` and the new id. The cost of that bug was two extra turns and a scene rewritten twice.

**Engines that fail instead of the work**

- `generate_sound` no longer dead-ends when the ElevenLabs key is wrong/absent: the call falls back to the local synth, renders the same beat, and reports `fallback: true` with the reason.
- `generate_voice` says `fallback: true, engine_requested: elevenlabs` when the cloud voice could not answer and a local voice spoke — the model is told to say so rather than pass it off as the cloud voice.

**Thinking and the working line**

- Thinking opens in a **fixed 300 px card with its own scrollbar** (`overscroll-behavior: contain`), so a 6,500 px reasoning dump can no longer swallow the chat scroll. The fade/mask is gone.
- **“Working for …” now appears for every busy turn** (it was gated on a tool having run), with the name of the call in flight.
- At effort **low** the prompt now states the budget in words: six short lines, then act.

## 0.5.41 — the file tools, ported from Hermes

`server/fuzzy.mjs` is a line-by-line port of Hermes Agent's match chain
(`tools/fuzzy_match.py`): **exact → line_trimmed → whitespace_normalized →
indentation_flexible → escape_normalized → trimmed_boundary → unicode_normalized →
block_anchor → context_aware**, stopping at the first tier that matches. Approximate
tiers (block anchor, context aware) are allowed for one replacement and refused
under replace-all, exactly as Hermes does.

- `edit_file` now runs that chain when the exact bytes are absent, and reports
  `matched_by` + `line`. Curly quotes, tabs, stripped indentation, escaped
  newlines and a single drifted line in a block all match now. Ambiguity still
  refuses with the line numbers instead of guessing.
- **`delete_file`** (new): removes one asset — image, video, audio, font — with
  scene files redirected to `delete_scene` and `project.json` refused outright.
  The result names what was removed so the call is auditable.
- 8 new tests in `server/test/fuzzy.test.mjs` cover the tiers, ambiguity and
  replace-all.

## 0.5.40 — cheaper thinking, tighter narration, skills that know where they came from

**Agent cost and behaviour**

- **A conversation is no longer a job.** A greeting used to send the full 14 KB directing manual, the skill index and the whole tool catalogue: 5,021 prompt tokens and a reasoning pass. Chat turns now get a 456-character brief and a 254-character context, thinking is switched off for them, and the same “hi” costs **199 prompt tokens, 29 output, $0.000094, 1.85 s** — about 13× cheaper, with no thinking delay.
- The closing “here is what changed” summary also runs with thinking off: it is one sentence.
- Reasoning discipline is now written down: plan in a few lines, do not restate the brief, do not weigh options you are not taking.

**Narration placement (the gaps)**

- **Silence trimmed from every clip.** TTS engines leave 0.2–0.4 s of dead air at each end; each render is now trimmed (60 ms head, 80 ms tail) before it is measured, so a 1.92 s line becomes 1.75 s of actual speech.
- **Lines chain inside a scene.** `generate_voice` with `scene_id` and no offset now starts 80 ms after the previous line in that scene instead of back at the cut — that restart was the source of the silence between two lines.
- **The tool reports the gap.** Every result carries `next_line_at` and `silence_after`, and a gap over 1.2 s is called out with the three fixes (later offset, `tail: true`, longer line).
- **The same words are never rendered twice.** A repeat returns the existing clip with `reused: true` and points at `move_sound`, so a looping model cannot bill the same line again.

**Security**

- The settings file is written `0600` and re-chmodded on save — the DeepSeek and ElevenLabs keys live there and nowhere else. They are never returned by an API, never written to the log or the usage ledger.

**The loop**

- **`set_plan`**: 1–8 short steps plus `done: n`, saved to `.deepmotion/plan.json` beside the project and read back into the next turn as `[x]` / `[ ]` with “Next step: …”. The trace shows it as a checklist. A long build now resumes on its own plan instead of re-deriving one from the chat.
- `docs/agent-architecture.md` records the honest comparison with Hermes Agent — turn loop, effort ladder, tool guarantees, skills, plans, event rendering — including the four things DMC still does not do (per-model effort clamping, parallel reads, sub-agents, shell).

**Skills**

- `listSkills()` now carries `origin: system | user`, the prompt marks the user's own playbooks as “(yours)”, and **Customize → Skills lists Yours and Built-in separately** with counts. Editing a built-in skill saves your own copy (it already worked that way; the UI now says so).

**Chat rendering**

- **User bubbles render markdown**: headings, bullets, bold and code, with @Scene pills preserved (rendered from the same HTML, click still focuses the scene).
- The clamp moved to the bubble's inner block, so the quiet **Show more** control sits inside the bubble instead of being hidden by it; soft shadow, no hard cut.
- **Thinking renders as text**, not monospace: the same markdown as the reply, folded to a preview with “Show all”.
- The **pinned message** shows plain readable text (no `#`, no `**`).
- **No horizontal scrolling in the trace.** Long paths, JSON lines and command output wrap inside the chat column; nested detail hangs off a 1 px rail instead of a second card.
- **`edit_file` retries with whitespace tolerance.** When the copied snippet differs only in indentation or trailing spaces, the edit is applied at the matched lines and the result says so — the old behaviour was “Target text was not found”, which cost a whole turn and was the cause of the repeated edit loops.
- **Tool and event rows share one compact scale** — 22 px lines, 11.5 px labels, 10 px meta, and the same rhythm for tool details, the changes card and the turn footer. The old cascade of overrides in `09-ui.css` (26 → 24 → 14 px) is replaced by a single block, so nothing drifts back.

## 0.5.39 — UI audit: honest playback, real responsiveness

**Playback that cannot lie**

- A voice sample now shows a **spinner while it starts**, and the equaliser only appears when the audio element fires `playing`. A blocked or slow sample used to look like it was playing.
- Failures are named: `error`/rejected `play()` → “That sample would not play.”; a sample that never starts within 10 s → “That sample did not start — check the output device”, and the button resets instead of spinning forever.

**Responsive — the real bug**

- **The whole workspace was sized by its content.** `.app` had no explicit column, so the single grid column became `max-content`: at 1024 the workspace was 1060 px wide, the assistant panel and its messages were clipped by the window, and the stage could not shrink. `.app` now declares `minmax(0, 1fr)`, `.workspace` and `.right-panel` carry `min-width: 0`.
- Verified at **1024 / 1280 / 1440**: workspace width equals the window, right edge lands exactly on the viewport edge, no horizontal overflow, dialogs cap at `100vw - 48px`.

**Best practices**

- `prefers-reduced-motion` now disables the equaliser, spinners and transitions.
- One consistent `:focus-visible` ring for keyboard users; mouse clicks keep no outline.
- Modal bodies use `overscroll-behavior: contain` (the page behind no longer scrolls); the same for voice and picker lists.
- Error toasts announce with `role="alert"`; the rest stay polite.
- Timeline clip labels use a block box, so long names get a real ellipsis instead of a hard cut; the voice list has breathing room under its last row.

## 0.5.38 — audit: hardening, cleanup, stability

**Bugs found and fixed**

- **Voices panel could hang on “Loading your voices…”** — the cancel flag added for closed panels was never reset on mount, so React’s double-mount in dev dropped every answer. The flag now resets on mount.
- **Voice sample routes had no deadline or size cap** — a stalled CDN held the request open forever and a huge response was streamed unbounded. One shared `streamAudio` helper now enforces a 20 s deadline, a 24 MB ceiling (413) and maps a timeout to 504; the missing-key case is a 400 with a hint instead of a 500.
- **A forced voice refresh on every panel open** — opening Customize → Voices refetched edge-tts (hundreds of voices) plus ElevenLabs. It is cache-first now; the server already refetches a stale cloud list.
- **Audio kept playing after the dialog closed, and blob URLs leaked** — previews now stop on unmount and every object URL created for a rendered sample is revoked.
- **Chat and usage files were written in place** — a crash mid-write could truncate a conversation or half the usage ledger. Both now write a temp file and rename.
- **ElevenLabs selected without a key was invisible to the model** for sound effects; the prompt now says the synth falls back to local, and where to add the key.
- Attached `/` chips are sanitised to strings on the way in (objects could become “[object Object]”).

**Cleanup**

- Removed 1.9 KB of dead picker CSS (`.mention-popover*`, `.mention-item*`) left by the new composer picker.
- Dropped the unused `class-variance-authority` dependency; unused imports removed from Settings.
- Removed a stray `test_out.mp4` from the repo and ignored the pattern.
- README corrected: voices live in **Customize → Voices**, the key in **Settings → Sound effects**, and the ElevenLabs engine is listed with the local ones.

**Verification**

- `tsc --noEmit` clean, `npm run build` clean, `vitest` 20/20.
- Server suite: **300/300** across 49 files (run in chunks after the local test runner refused a whole-glob run in a non-TTY background shell).

## 0.5.37 — ElevenLabs voices actually speak

- **Choosing a voice no longer errors.** The list shows ids as `elevenlabs:<id>`; settings stored them that way and then rejected the colon with “That ElevenLabs voice id does not look right.” The bare id is stored now (both shapes accepted), so `Use` saves.
- **The house voice is read from the right field.** Cloud choices go to `elevenVoice`, local ones to `voiceDefault` — picking an edge/SAPI voice used to overwrite the cloud id. The highlight survives a reload because the stored bare id is normalised for comparison.
- **The agent is told which engine speaks.** The context now carries a `NARRATION ENGINE` block: model, price, audio-tag support, the per-line limit, the house voice id, and “call generate_voice without a voice id”. It also says out loud when ElevenLabs is selected but no key is saved, instead of promising a cloud voice and silently using edge.
- **`list_voices` returns something usable.** It used to return counts only, so on the cloud engine the model had no id to pass. It now returns the engine in force, the house voice with its name, and up to 24 real ids (`elevenlabs:<id>` + name + language + gender); the edge shortlist is only offered when edge is the engine.
- **A voice passed by name resolves to its id** (“Ahmed - Professional Hindi Voice” → `k7nOSUCadIEwB6fdJmbw`) instead of being sent to the API as an invalid id.
- **The character cap follows the model**: v4/v4 Turbo 3,000, v3 5,000, Flash 40,000 — the error names the limit and offers Flash for long lines, instead of a 400 from ElevenLabs after the script was written.
- Copy updated everywhere: voices live in **Customize → Voices**; the key stays in **Settings → Sound effects**.

## 0.5.36 — the composer treats / and @ the same way

- **No phantom scrollbar.** An empty box is always one line: measuring it looked safer, but in a narrow panel the width collapses, the placeholder wraps one letter per line and `scrollHeight` explodes — which is where the scrollbar came from.
- **`/` and `@` fire at the caret, anywhere in the message.** Detection used to run against the whole value, so `/` only worked in an empty box and `@` only at the start of a word. Both now open mid-sentence and filter as you keep typing.
- **`/` attaches the item, it does not write a sentence.** Picking a skill used to replace the entire draft with “Read the skill …”. Now it removes the `/query` text and adds a chip next to the scene chips — the message stays exactly what you typed.
- **Chips reach the model.** Picked skills and rules ride with the request (`skills` / `rules`) and become `load_skill("…")` / `read_rule("…")` lines in the context, capped at twelve each — the agent reads the playbook instead of guessing.
- **One picker for both**, with `↑ ↓` to move, `↵`/`Tab` to add, `esc` to close, mouse hover to highlight, the active row scrolled into view, and a one-line “no match” state. It is anchored to the input row, not to the whole panel.
- Chips sit on their own row above the text (side by side they squeezed the textarea to nothing), and the placeholder now says `@ scene, / skill`.

## 0.5.35 — voices moved to Customize

- **Voices left Settings.** Settings is now **Sound effects**: the on/off switch, the local/cloud engine, the SFX model and the ElevenLabs key both engines use. Narrators moved to **Customize → Voices**, next to skills and rules, because a voice is a creative choice.
- **Three sub-tabs inside Voices**, each on its own page instead of one long scroll:
  - **My voices** — every voice on your account (or this machine), with a **filter** for name, accent or gender, Play and Use. Favourites (★) come first, each with initials, and a `best on v4` hint when the selected model is not the one the voice was tuned for.
  - **Voice library** — search the public ElevenLabs library and add a voice, with the exact `voices_write` permission note when a key is read-only.
  - **Engine & model** — Local or ElevenLabs, and all six speech models with their `$/1k`, context limit and a `tags` / `no tags` badge plus the legend explaining what audio tags do.
- Voice settings save as you change them (engine, model, house voice) — no Save button to forget.

## 0.5.34 — keys collapse once they are set

- **A saved API key is one status row, not a form**: `API key · ••••d69f · change`. Clicking it unfolds the field and the guide; without a key the block is open, because that is the job.
- Same for the ElevenLabs key (its guide and model stay visible, the key field folds).
- **Voice rows got avatars and a playing state**: initials in a circle (the ElevenLabs API exposes no pictures for voices — `voice_id, name, labels, preview_url, favorited_at_unix…`, no image field), favourites listed first with a ★, and Play swaps to animated equaliser bars while that voice is speaking (`aria-label="Playing — click to stop"`).
- **Play is now free and instant**: it uses the `preview_url` the catalogue already carries, proxied through `/api/voice/eleven/preview` so the app window can play it (the CDN response is forced to `audio/mpeg`; a `text/plain` sample loads and silently never plays).
- **Add another voice guide**: Voice Library → search → *Add to my voices* → back here → **Refresh voices**, then Play and Use. The list is fetched from the paginated `/v2/voices` endpoint.
- **Voices are not filtered by model** — checked against the live API: a voice whose `high_quality_base_model_ids` omits the chosen model still answers `200` and speaks. What differs is fidelity and audio tags, so each row now says `best on v4` (or multilingual) when the selected model is not the one the voice was tuned for, with the exact list in its tooltip. Tags themselves only work on v4/v3 models — on Flash and Multilingual they are read out loud.

## 0.5.33 — an empty timeline is one line, not four

- Narratation, Effects and Music lanes no longer draw when they have nothing in them — the placeholder rows (“No narration yet…”, “No effects yet…”, “No music bed…”) are gone. A lane appears the moment its first clip lands.
- Empty lanes take no height either, so the timeline shrinks to what is actually there.
- A project with nothing in it shows the one existing empty state (“Add a scene”, with the one-line hint) instead of an empty state plus three empty lanes.
- **Your ElevenLabs voices appear in Settings**, with Play and Use just like the local ones: the whole voice list from your account (24 on the test key), each with language, gender and category. The catalogue no longer stays stale after a key is added — a cached list that predates the key is refetched, and pressing `Test key` refreshes the list immediately.

## 0.5.32 — no card in the middle

- Sound & voice now reads in one straight line: **engine → key → voice → effects**. The key and model no longer expand *inside* a choice button (that was the awkward card); they get their own card, shown only while ElevenLabs is selected.
- The voice card is one card for whichever engine is on — local voices with Local, ElevenLabs voices with the cloud engine, never both and never an empty duplicate.
- **The empty “ElevenLabs voice” card is gone**: with no key, the tab shows the key card (with Get API key) and nothing else — no placeholder list telling you to add a key somewhere above.
- Sound effects keeps its own switch and engine choice, and says plainly that it uses the key above.

## 0.5.31 — one tab, voice first

- Settings tab renamed **Sound & voice** (hint: “Voice first, then effects”).
- **Voice engine sits above Sound effects**, matching the order the work happens in: pick the voice, then the effects.
- **One ElevenLabs key for both**: the key field lives once, in the Voice card; the Sound effects card states “Uses the ElevenLabs key from Voice engine — one key for both” instead of pointing at a second field that never existed.

## 0.5.30 — key guides that match the real screens

- **DeepSeek key guide** in Settings → Model, written from the platform itself: sign in, top up (the API is prepaid), API keys → Create new API key, copy once, Test connection, and what a balance error means.
- **ElevenLabs key guide rebuilt against the actual Create API Key screen**: Name, Expire After, Usage Limits (Credits) → Per credit refresh period, then the Endpoints list — `Text to Speech` Access, `Sound Effects` Access, `Voices` Read, `Administration → Models` Access, `Administration → User` Access, everything else No Access, IP restriction off, auto-disable if leaked on.
- **Get API key button** next to the key field when nothing is saved — for DeepSeek (`platform.deepseek.com/api_keys`) and ElevenLabs (`elevenlabs.io/app/developers`); once a key exists it becomes a quiet “Manage keys” link.
- External links open in the system browser, never inside the app window.

## 0.5.29 — ElevenLabs: voices, sound effects, and a key guide

- **Two engines for narration** — local (edge / Windows / Piper) or ElevenLabs, chosen in Settings → Sound like the web-search engine. Speech model picker with ElevenLabs' list prices per 1M characters: `eleven_v4` $80, `eleven_v4_turbo` $40, `eleven_v3` $80, `eleven_v3_conversational` $40, `eleven_multilingual_v2` $80, `eleven_flash_v2_5` $40; the per-line character cap of each model is shown with it.
- **Two engines for sound effects** — the procedural synth, or ElevenLabs `POST /v1/sound-generation` (`eleven_text_to_sound_v3`, 0.5–30 s per generation, optional loop and prompt influence). A kind alone is turned into a real sound-designer prompt; a prompt is passed through as written. The on/off switch stays the user's call and hides the sound tools entirely when off.
- Voice and sound share one key. `Test key` reports the voice count and the characters left on the plan.
- **Key guide in Settings**, written from ElevenLabs' own permission model: the five scopes this app calls (`text_to_speech`, `sound_generation`, `voices_read`, `models_read`, `user_read`) and the other 23 to leave off, plus credit quota, IP allowlist and expiry advice.
- The agent is told which engines are active and how to write for them: audio tags on v4/v3 (`[whispers]`, `[sighs]`, …) and plain punctuation on the older models, and material/distance/room prompts for cloud sound effects. New `elevenlabs-voice` skill carries the deeper guide.
- **System prompt reorganised into nine lean sections** — what a turn is, an ordered playbook for making a video (read → research → brief → structure → build → motion → sound → review → reply), tools, craft rules, narration, discipline, project shape, safety, and how to write. Same rules, one place each.
- Fixed two files that a stale watcher had zeroed (`src/types.ts`, `server/prompt.mjs`); writes now go through a temp file and an atomic rename.

## 0.5.28 — the timer means work

- **“Working for …” only appears while tools are running.** A greeting or a question is answered without the elapsed bar; the bar belongs to turns that actually touch the project, the way a coding agent behaves.
- **“Worked for …” is saved only for turns that did something** (`tools.length` or a changes card). A pure conversation turn stores its duration but shows no footer on reload.
- Verified both ways: a chat-only turn (`tools: 0`) renders no timer at all; a build turn (`tools: 5`, 1 change) shows “Worked for 14s”.

## 0.5.27 — named rows, a quieter changes card, a footer that stays

- **Tool rows name the scene, not its file**: `Read scenes/sc_mw9c1zy4154f10.json` is now `Read “02 Three Continents”`, and edits, rewrites and reviews use the scene's own name. Detail lines follow ("“02 Three Continents” — 131 lines" or "— already in the conversation" for a stubbed repeat read).
- Old chats are rewritten on load, so a conversation from before this build also reads by name.
- **Changes card**: the “Review passed” badge is gone (a problem still shows as “N to fix”), the file-kind letter is a coloured dot, and rows are one grid — dot, name, language, `+n`, `−n` — with tabular numbers and a quiet “and 2 more files”.
- Removed three overlapping `.change*` rule sets that fought each other; one definition now.
- **The “Worked for …” footer can no longer disappear**: if the saved message has no duration (an older turn, a stopped run), the panel's own clock fills it in when the turn ends.
- Fixed the `nameToolLabels is not defined` crash that broke opening a project after the label change landed.

## 0.5.26 — a dropped stream retries itself, and reads stop repeating

**Retries, modelled on an agent that must survive a bad line**
- A stream that dies mid-answer is retried instead of asking the user to type "continue". Text already on screen is kept and the retry continues from it; if the provider rewrites the opening, the step is replaced (`text_sync`) so the reply never shows the same sentence twice.
- Four attempts, exponential backoff with jitter (0.7s → 1.6s → 3.5s, capped at 30s), honouring `Retry-After`. Retried: network errors, `terminated`/socket drops, stalled streams, 408/409/425/429/5xx. Not retried: user stop, bad key, exhausted balance, bad request. A silent socket gets exactly one more chance, so a dead network still fails fast.
- **Stall watchdog**: 45s without a single byte mid-stream is a dead socket, not a slow one — it aborts and retries rather than waiting for the 180s overall timeout.
- Errors now say what happened *and* what the app did: "Retrying automatically — the text so far is kept."

**Resume no longer re-reads the project**
- Reads are memoised per conversation (`.deepmotion/read-keys.json`): a repeat read of the same scene returns `unchanged: true` with a 280-character preview, not the whole source.
- Coverage ranges mean a second read of lines already delivered is a stub too, even when the model changes the arguments (`start_line`/`end_line`). A genuinely new range of a big file is still served.
- Memo entries are content-hashed: a scene that changed never matches its old key, and a stub is only issued while its full text is still inside the messages the model receives — a trimmed history gets a real read instead of a lie.
- The prompt now states the rule: `unchanged: true` means the text is already above — edit from it, do not read that path again, not even with a different range.

**Turn timer**
- The live row reads **"Working for 1m 12s"** — the "Writing the reply" detail line is gone.
- When the turn ends it becomes **"Worked for 1m 12s"**, saved with the message (`ms`), so it survives a reload; each turn keeps its own. Stopped runs read "Stopped after 2m 03s".
- Durations use one formatter: `42s`, `3m 07s`, `1h 12m` — never `4300s`.

## 0.5.25 — what every video actually cost

**Real usage, not estimates.** Each API request is written to a per-project ledger (`.deepmotion/usage.jsonl`, local only) with the model, input tokens split into cache hit / cache miss, output tokens, latency, conversation, turn and the price window in force at that moment. Every number in the UI is the sum of those lines.

- **DeepSeek's published table, peak and off-peak**: flash `$0.003 / $0.15 / $0.60` per 1M (cache hit / miss / output) off-peak, exactly double at peak; `deepseek-v4-pro` `$0.022 / $0.66 / $1.98` off-peak. Search and Fetch are billed per request at `$0.75 / 1,000`.
- **Peak is computed, not assumed**: 01:00–04:00 and 06:00–10:00 UTC, Monday–Friday, with China's official 2026 public holidays treated as off-peak all day. The UI says *why* the moment is peak or off-peak and when the window next flips.
- **Top bar shows the project's real spend** (`$0.0033`) with a peak/off-peak dot; clicking it opens **Usage**.
- **Usage panel**: total spent, requests and turns, input/output tokens with cache rate, average latency, search requests billed, a peak-vs-off-peak split bar, a **per-turn table** (one row per request you sent — the bill for each video revision), and the last 40 requests with exact costs down to `$0.000001`.
- **Per turn in chat**: the composer line now reads `5 req · 59k in · 96% cached · 2.6k out · $0.0021` and opens the same panel. `turn_usage` is computed from the in-memory ledger of that run, so the last request of a turn can never be dropped by a disk race.
- **Search requests are counted only when DeepSeek actually charged for them** — a cache hit or the local engine records `billed: false`.
- Settings quotes the live rate for the selected model at the current window instead of the old flat table.
- Fixed `searchCostOf` returning a string, which would have concatenated instead of summed in the ledger.

## 0.5.24 — creativity and reply limit tell you what they cost

- **Creativity** shows its default and a `Reset` control the moment it moves, plus a plain-language band: `0–0.2` “very precise — the same brief gives nearly the same scene”, `0.3–0.5` balanced, `0.6–0.9` loose, above that experimental.
- **Reply limit** resets to `8000` and now states what the number buys: 8000 tokens fits one full scene (about $0.0048 of output), the worst case at the chosen limit, and what a real scene edit lands near with a 20k-token context (about $0.0078).
- The Model card reads the **app's own price table** from `GET /api/pricing`, alongside the defaults it resets to — no price is hard-coded in the dialog.
- **Fixed an old dialog bug**: `Modal` re-ran its effect on every parent render, so it re-focused itself and stole the caret on the first keystroke — typing `12000` became `1000`. The effect now mounts once and focuses only if nothing inside is focused.
- **`NumberInput` no longer clamps while typing**: digits stay as typed, the value updates live, and the range is applied on blur or Enter.
- Effort tests now assert the full ladder for every model (the previous test encoded the guess that hid `Low/High/Max` on flash).

## 0.5.23 — models and reasoning arrive on their own

- **Saving a key loads the model list immediately** — no “Test connection” step to discover what the key can reach. A `2 available` control next to the Model field fetches the list again on demand.
- `GET /api/models?refresh=1` asks the provider every time; the cached list is only a fallback, so a model released today appears without anyone clearing a cache. Verified against the live API: `deepseek-v4-pro`, `deepseek-flash`.
- **Every model now offers the full reasoning ladder** — `Off`, `Low`, `High`, `Max`. The old code showed only “Off” for flash because it guessed the model was non-reasoning; the effort is now left to the request instead of being hidden by a guess.
- The Model card states how many models the key can use, and refreshes when the dialog opens if the list is empty.

## 0.5.22 — Settings, redesigned

- **Five pages instead of one long scroll**: `Model`, `Sound`, `Web search`, `Stock media`, `This machine`, each with an icon and a one-line hint in the rail, a status dot and the app version at the bottom.
- **Cards, one decision each**: the key card carries the status pill and `Test connection`; the model card holds model, reasoning, reply limit and creativity; sound has the effects switch plus the voice list with `Play` / `Use`.
- Web search is now a **choice of two cards** (DeepSeek / Local) instead of a dropdown, with the local engine's readiness and `Install / repair` inline.
- **Removed**: the Skills list (it belongs to Customize, which owns skills, rules and tool switches), the duplicate "Connection" column, and the licence/paths noise — This machine keeps only version, projects folder, sound engine and ffmpeg.
- Probes run when their page opens, not on dialog mount: opening Settings no longer fires a search probe and a voice probe at once.
- Same responsive shape as Customize: under 980 px the rail becomes a row of tabs and fields stack.

## 0.5.21 — the dashboard was blank, and the layer column now starts closed

- **The dashboard rendered into a 0 px column.** With the library panel removed on the dashboard, CSS grid auto-placement moved the stage into the collapsed first column — the DOM had the text, the window showed nothing. The stage and the assistant panel are now pinned to columns 2 and 3, so the dashboard is visible at any width.
- **The timeline no longer opens with the LAYERS column.** Lanes get the whole width; the `Layers` button in the timeline header opens the column (and the choice is remembered).
- Presets still select themselves and open New video with the shape already chosen (verified: Landscape → 1920 × 1080, Portrait → 1080 × 1920, Square → 1080 × 1080).

## 0.5.20 — readable layer headers on smaller laptops

- At 1100 px the layer column dropped to 96 px and the names were cut to “Sce…”. It keeps 124 px there, drops the repeated layer glyph instead, and every name stays whole — measured at 1100 and 1440.
- One note for anyone testing on an older build: the preset fix (`New video` opening with the shape you picked) landed in 0.5.14 and the chrome-free dashboard in 0.5.17 — install this build to see them.

## 0.5.19 — the right panel stops clipping, the composer stops growing, sound effects get a switch

- **Chat input no longer grows with an empty box.** The textarea was measured with `height: auto`, and as a flex child that meant the stretched height — so the composer stayed ~146 px tall with nothing in it. It now measures from `0`, sits at 22 px when empty, grows to 132 px with text, then scrolls.
- **The right panel can no longer be clipped by the window.** Panel widths are user-resizable and saved; a width from a bigger monitor used to push the assistant panel past the edge. The workspace grid clamps them (`min(saved, 26vw)` / `min(saved, 42vw)`), so the stage and the chat both stay on screen — verified at 1100, 1280, 1440.
- **Settings → Sound effects** is a real switch. Off, the assistant is not given `generate_sound` / `list_sound_kinds` at all, and its prompt says the switch is off and to send the user to Settings → Sound effects (voiceover is untouched). Verified: tool withheld, `generate_voice` still offered, warning present, restored on switch-on.
- Layer eyes and locks, the collapsible layer column and the per-width layout ladder from 0.5.18 are in this build too.

## 0.5.18 — layers you can see, hide and lock; a layout that fits every window

- **Every layer has an eye**: `H` hides the layer's clips without deleting anything (toggling it back shows them again), next to mute, solo and the padlock.
- **The lock now really locks.** Scenes used to ignore their lock: the clip could still be dragged and resized. Locked clips keep selecting and seeking, but the drag and the resize handle are gone.
- **The layer column can be tucked away** with the `Layers` button in the timeline header, and the choice is remembered between sessions.
- **Width ladder for desktop windows**: 1760+ gives the panels the extra room; 1320 and 1120 thin the layer header (160 → 132 → 96 px), hide the layer count, shrink the transport, and tighten Customize. Under 980 Customize's rail turns into a row of tabs and its cards go single-column. Checked at 1024×720, 1280×720, 1440×900, 1920×1080 and 2560×1440 — no horizontal overflow at any of them.

## 0.5.17 — the dashboard is its own screen

- **No editor chrome on the dashboard**: the library panel and the chat/inspector panel are gone, and the header keeps only the brand, logs, Customize and Settings. File/Edit/View, the project switcher, undo/redo, aspect, Export and the panel toggles belong to a project, so they only appear inside one.
- **The brand is the way home** (already in 0.5.16) and the dashboard now shows **Recent projects and Start from a shape together**, with the project's scene count and duration.
- Preset cards **select themselves** and open New video with that shape already chosen — Square lands as 1080 × 1080, 30 fps (verified in the dialog).

## 0.5.16 — volume changes while the video is playing, and the brand goes home

- **Preview volume used to need a stop/start.** Each sound baked the volume into its gain when it was scheduled, so a change only took effect on the next play. Every source (music bed and effects) now runs through one **master gain**, and the slider ramps that node — so the level changes the moment you drag it.
- **Clicking DeepMotionCode in the header returns to the dashboard** (it was a label; it is a button now, with a hover state).
- **Dashboard shows both lists**: Recent projects (icon tile, scenes, duration, an `Open →` affordance on hover) and Start from a shape, side by side in one column — before, presets only appeared when there were no projects at all.

## 0.5.15 — choosing a scene while it plays, and a volume that sits outside the picture

- **Clicking a scene now actually switches playback.** The video element is its own clock while playing, so a store-only seek was overwritten on the next frame — the old scene kept playing no matter what you picked. Selecting a scene (left panel or timeline) pauses for one beat, seeks to that scene's entrance, then continues playing. Verified: playing at 3.08 s → click scene 4 → 19.6 s and still playing; paused → click clip → 8.45 s.
- **The “same scene replays forever” loop is gone.** Reaching the end of a scene whose successor has not rendered used to rewind to 0; it now stops on the last frame (a single-scene film still loops, because that is a real loop).
- **Preview volume moved out of the frame**: a small pill sits in the preview chrome just above the play button, fades in on hover, and never covers the picture. Slider, mute and the remembered level all work (30% verified in the UI and in `localStorage`).

## 0.5.14 — dashboard presets actually choose

- The Quick Presets on the start screen were decorative: each opened the New video dialog but nothing was selected. A preset now **selects itself** (accent border, filled ratio frame) and the dialog opens with that shape already chosen — 9:16 lands as 1080 × 1920, 30 fps.
- The choice lives in one place (`newPreset` in the store), so the dashboard card and the dialog's Shape row can never disagree.
- Dashboard refreshed: centred column, larger preset cards with the real frame ratio drawn, arrow on hover, calmer recent-projects list, and a soft accent glow behind the hero.

## 0.5.13 — the customize frame fits the window

- The Customize panel no longer has a hard 460 px floor. It takes `min(66vh, 560px)` and the body scrolls, so on a short window the **New skill** / **Edit skill** form and its Save button stay inside the dialog instead of being cut off.
- The SKILL.md editor keeps a 180 px floor (it used to demand 260 px and push itself out of view), and the view panel scrolls when the text is longer than the space.
- The Skills toolbar (filter · **New skill** · **Add package**) was being clipped by the panel header: the body forced every child into one grid row, so the buttons overlapped the top edge. Only the single views (detail / new / add) stretch now; lists keep their natural height.

## 0.5.12 — upload a skill folder

- **Upload folder** beside the GitHub install: pick a skill folder from disk and the app reads its text files in the browser, then writes `SKILL.md` plus every `references/`, `scripts/` and template next to it — the same shape a GitHub install produces.
- Guard rails match the downloader: relative paths only (no `..`, no absolute), four folders deep, text files, 80 files / 8 MB total / 1 MB per file, SKILL.md required. Binaries are skipped and counted, and every refusal says exactly which file and why.
- A wrapped upload still lands flat: the folder that holds SKILL.md becomes the package root.
- Five tests cover the install, the missing SKILL.md, an empty selection, a path that climbs out, and an oversized file.
- Adding a skill no longer pushes forms into the list: **New skill** and **Add package** open their own panel view above the cards, with `← All skills` to come back.
- Fixed the skill editor collapsing to a few lines (it now fills the panel), and the rule dialog opening *behind* the Customize window (z-index 60 under 100 — now above it).

## 0.5.11 — a customization page that behaves like Claude Code

### Rules are files, in two kinds
- **Always** rules are markdown in `~/.deepmotioncode/rules/always/` and are part of every prompt, in full.
- **On demand** rules live in `rules/on-demand/` and are only *indexed* — name plus a “when to use it” line. The agent reads the body with a new `read_rule` tool when the work matches, so a long rule costs nothing until it is needed.
- No priority numbers and no mode scopes: the kind decides how a rule reaches the model.
- `Add rule` opens a small dialog (name, kind, “when to use it”, markdown body). Rules used to live in `customize.json`; they migrate to files once, on first read.
- Verified end to end: with an on-demand “brand voice” rule, a real turn called `read_rule` and produced a caption that obeyed it.

### Skills are packages, not single files
- A skill is a folder: `SKILL.md` plus any `references/`, `scripts/`, templates or data it ships.
- `Install a skill package` reads the repository tree from the GitHub API and downloads the **whole folder** — text files only, ≤80 files, ≤8 MB total, ≤1 MB per file, no path tricks, and every skipped file is reported by name.
- `read_skill_file` now resolves any file in the package (`reference/python_mcp_server.md`, `scripts/build.py`), confines the path to the package, and reports binary assets honestly.
- `search_skills` sweeps every text file of a package, not just `references/*.md`.
- `View` shows SKILL.md and the package file list; `Edit` saves your own copy of a shipped skill and copies its package files with it.
- Verified against the real `anthropics/skills` repo: `skills/mcp-builder` installed with 10 extra files (`reference/`, `scripts/`), read back through the skill reader, then removed.

### Volume
- Preview volume lives **on the picture**: a speaker and slider fade in over the bottom of the frame when you hover, with a live percentage. It never changes the exported mix.

### Removed
- Workflows (saved prompts and the `/` runner). Typing `/` in the chat now lists **skills and on-demand rules**, and picking one writes a plain instruction the agent cannot misread.

### Rebuilt
- The Customize page is cards, not a settings table: fixed 940 × 560 frame (no jumping between tabs), tab rail with icons and a live summary, skill cards with View/Edit/Delete, tool cards with switches, rule sections with their own Add buttons.
- Moved to the header beside Settings, with its own icon (four blocks), so it no longer looks like Manual edit.

### Fixed
- **Web search was broken**: `recall`, `remember` and `callApi` had been lost from `websearch.mjs`, so every search threw a ReferenceError. Restored, with real status mapping (401/402/403/429/5xx) and a 30 s timeout.
- Tests now create the scene they need instead of assuming a new project has one (a new project is empty by design).

## 0.5.10 — timeline editing, layers, conversations, honest empty states

### Customize
- **One page for what the agent may use and how it behaves**, opened from the chat header: `Skills`, `Tools`, `Rules`, `Workflows`.
- **Security**

- The settings file is written `0600` and re-chmodded on save — the DeepSeek and ElevenLabs keys live there and nowhere else. They are never returned by an API, never written to the log or the usage ledger.

**The loop**

- **`set_plan`**: 1–8 short steps plus `done: n`, saved to `.deepmotion/plan.json` beside the project and read back into the next turn as `[x]` / `[ ]` with “Next step: …”. The trace shows it as a checklist. A long build now resumes on its own plan instead of re-deriving one from the chat.
- `docs/agent-architecture.md` records the honest comparison with Hermes Agent — turn loop, effort ladder, tool guarantees, skills, plans, event rendering — including the four things DMC still does not do (per-model effort clamping, parallel reads, sub-agents, shell).

**Skills** — every playbook with its line count and engine. Switch one off and it leaves the agent's index; `New skill` writes your own into `~/.deepmotioncode/skills/<name>/SKILL.md` (so it survives updates); `Add from GitHub` installs a `SKILL.md` from a repo, folder or raw link (https only, text only, 200k cap, every failure reports the real reason).
- **Tools** — all 48 tools with what each does. A tool switched off is removed from the model's menu entirely (measured: 35 → 34 with `web_search` off), not merely refused when called.
- **Rules** — title, text, priority 0–100 and scope (`global`, `standard`, `advanced`, `cinematic`, `fast`). They are read at the top of every prompt, highest priority first, and scoped rules only apply in their mode or engine. Limits: 40 rules, 1,200 characters each — every rule costs context on every turn.
- **Workflows** — saved prompts. Type `/` in the chat to pick one; text after the name is appended as that run's specific request, and the expansion happens server-side so the saved prompt is what the model reads.
- **The agent can extend this itself**: `write_skill` and `install_skill` tools, plus an `app-guide` skill that documents every screen, setting and feature, so it can answer “how do I…” with the real label instead of guessing.

### Editing on the timeline
- **Sound and voice chips are editable where they sit**: drag to move a clip, pull either edge to trim it. Everything snaps to the frame grid, so a whoosh lands on the cut, not near it.
- A head trim keeps the audio in sync — the skipped part becomes the clip's `trim`, not a restarted file.
- The trim is real everywhere: the preview stops playing at the clip's end, and the mix cuts the file with `atrim` instead of playing all of it. Measured on a tone: audible 2.50–2.62 s, silent by 2.70 s, silent before the moved start.
- A whole drag is **one undo step**, not forty.

### Layers
- The timeline now has a layer column beside the lanes: **Scenes**, **Voice**, **Effects**, **Music**. Each lane is a row, so a header can never drift out of line with its content, and the headers stay put while you scroll sideways.
- Per-layer **M** (mute), **S** (solo) and lock. Solo wins over mute; a muted layer dims its chips, and a locked layer still selects but refuses to move.
- Mute and solo are the same rule in the preview and the mixer (`audibleSounds` / `audibleLayerSolo`), so what you hear is what exports — covered by four new tests that measure loudness windows in the mixed wav.

### Export
- The header button says **Export** (it exports); the duplicate transport button is gone, and so is the second hide-timeline control.

### Chat
- The empty state is one line: `Ask anything, @ to mention a scene`, with three openers, and the composer placeholder matches.
- A long message no longer leaves the attach button floating mid-height: it sits at the bottom with Send, and the box stops growing at 132 px.

### Conversations
- A project now keeps many chats (`.deepmotion/chats/`), not one endless log. The first message names the chat; the old `chat.json` is imported once and moved aside.
- Chat history lists every conversation with its age and message count: open, rename inline, delete, or clear the open one. Clearing removes it from history and starts a fresh chat that stays empty until the next message.
- Deleting the last conversation creates a new one, so the panel never points at something that no longer exists.
- Sending a message pins its conversation for the whole turn, so switching chats mid-answer cannot write into the wrong one.

### Empty states
- A new project is genuinely empty: no placeholder scene, so the timeline starts at zero and the agent builds from nothing (verified: an empty project produced a real scene in a normal turn).
- Timeline: one compact strip — icon, "No scenes yet", what to do, and `Add a scene`.
- Stage: "Nothing to preview yet" for both engines instead of a black rectangle.
- Chat: `Ask anything, @ to mention a scene` with three openers; the composer placeholder matches.

### Icons and controls
- Frame step buttons are now a matching `←` / `→` pair (the left one was a chevron).
- One hide-timeline control only, in the preview bar, with a panel-with-folded-bottom icon that shows the timeline dropping away.

### Sound levels (Manual edit)
- Volume rows are a grid — name | slider | percent — so the slider can never sit on top of the numbers; the selected sound's volume field is measured the same way.
- Volume drags, Mute/Unmute and Remove update the project file immediately (verified: 65% → 30%, mute → 0).

### Changes card
- Rows read like the work: `A Signal — Title Card [TSX] +28`, `M Project settings [JSON]` — scene names and real languages, no `sc_*.json`, no `project.json` path noise.

All notable changes to DeepMotionCode. Versions are the packaged app version.

## 0.5.9 — 2026-11-09

Web research, narration that never talks over itself, sound design that is not a
loop, and two UI traps closed.

### Web search (new capability)

- **The assistant can search the live web** through DeepSeek's own Search and
  Fetch APIs (`POST /v1/tools/search`, `/v1/tools/fetch`), which run server-side
  and are billed per successful request rather than per token.
- Two tools: `web_search` (title, url, site, date, authority, 600–800 character
  summary per result) and `read_web_page` (one page as markdown, capped).
  Results are cached five minutes, identical queries are free, and every failure
  carries the real HTTP reason (402 balance, 429 rate, 5xx retry once).
- **Settings → Web search**, on by default, with a pill and a plain explanation.
  Switching it off removes both tools from the model's menu entirely — it cannot
  call what it cannot see.
- The prompt now says when to search (named companies, products, prices, specs,
  release dates, brand colours) and to cite the url instead of guessing.
- `deepseek-flash` cannot use the *inline* server tool (that is `deepseek-v4-pro`
  only), which is exactly why search is a normal tool the agent calls: it works
  on the model this app runs.

### Narration

- **Lines can no longer overlap.** A second `generate_voice` at a beat the
  previous line still occupies steps to the end of that line, and says so in the
  result (`shifted: true`). Verified: a 1.00 s line ending at 3.45 s pushed the
  next request from 1.00 s to 3.50 s.
- If a line would end after the film, the result says which scene to lengthen.

### Sound design

- `generate_sound` now reports repetition: the second of a kind gets “vary the
  next one”, the third gets “it will sound like a loop — pass a recipe”.
- Prompt and `skills/sound-design.md` gained a match-the-move table (cut, slide,
  reveal, stat, settle, out) and the rule of one effect per cut, with silence in
  between.

### Fixes

- **`write_file` on an invented scene id** now returns the real scene list and
  the correct tool (`set_scene_react` / `create_scene`) instead of “No scene file
  … in this project”, which cost six failed calls and the whole turn.
- **Continue cannot duplicate.** The Resume button only appears on the newest
  turn, disappears the moment anything follows it, and the transcript records
  `continued` so a reload agrees. It also shrank to a small inline “Resume”.
- **Chat panel crash on older transcripts**: a stored step without `kind` was
  handed to the tool-row renderer and threw “Cannot read properties of undefined
  (reading 'length')”, blanking the AI Agent panel. Unknown step shapes are now
  normalised or skipped.

### Turn stability

- **Fixed the “DeepSeek rejected the request” dead end.** When a tool failed three
  times, the agent threw out of the tool loop, leaving the assistant message's
  `tool_calls` unanswered; the next request was rejected with “tool_calls must be
  followed by tool messages” and the turn died — exactly the failure after the
  six invented `write_file` calls. A hard stop is now expressed as a final tool
  answer, the tool is disabled for the rest of the turn, and any unanswered call
  is filled before the next request. Covered by a test that drives a stub provider
  through two tool calls that fail.
- **Research cannot loop.** Identical searches return “you already searched this”,
  a turn may search six times and read four pages, and any non-read tool repeated
  with identical arguments is refused with a hint instead of burning the turn.
  Before: one prompt produced 78 identical `web_search` calls and no video.
  After: 2 searches + 2 page reads, 65 s, 0 failures.

### Tests

- 9 new: search request/response shape, query cap, disabled switch, page cap,
  HTTP failure mapping, narration de-overlap, repetition hint, invented-scene
  error, and the unanswered-tool-call regression. 216/216 server, 20/20 vitest,
  `tsc` clean.

## 0.5.8 — 2026-11-09

Sound mixing controls, a timeline that tells the truth, tabs for media, chat
history, and a depth contract that actually changes what the agent builds.

### Sound

- **Per-sound volume.** Every placed effect and voiceover has a volume slider in
  Manual edit (0–100%, mute/unmute), and the Sounds list shows all of them with
  a slider each. The project's music bed keeps its own volume.
- **Timeline chips are as long as the sound.** Effect chips were a fixed ~104px
  pill, so a 1.6 s riser looked like a blip that never sat where it played. They
  now use `duration × zoom` (verified against 0.9/0.7/1.6 s sounds at 90 px/s),
  carry a thin gain bar, and are selectable.

### Timeline and panels

- **Slimmer timeline.** Clips 84 → 66 px, ruler 22 → 20 px, audio lanes 30 → 24 px.
- **Scenes list redesigned** (left panel): numbered index, name, duration, kind
  and content size, with actions on hover; active scene gets an accent rail.
- **Assets and exports open in the centre as tabs**, next to code. `+` keeps the
  old "add to scene" action, `↓` still downloads.
- **Inspector is now “Manual edit”**: compact header, gear shortcut, scene kind
  and a button that opens the React/HTML source, plus complete sound editing.
  It no longer claims an empty canvas scene is a “React scene”.
- **Settings icon is a real cog** (it was a sliders glyph), and the same cog sits
  in Manual edit.
- **Chat history** replaces the old “Adjust” button: a drawer with every turn in
  this project, grouped by day, showing steps/files/scenes; clicking a turn
  scrolls the chat to it.

### Agent depth (deep dive vs standard)

- **Fixed: React scenes were never reviewed.** `reviewProject` only treated
  `scene.html` as a document, so cinematic scenes (source in `scene.code`) were
  checked as empty canvas stacks and reported "no issues". They now get the full
  document review.
- **Depth review**: document scenes are checked for thin markup, missing motion,
  missing vectors and flat backgrounds, and for placeholder copy. Standard mode
  has a ceiling instead of a floor.
- **Deep dive produces composed frames.** A real turn went from ~50-line scenes to
  **93–121 lines / 3.9k–5.6k characters** with 12–18 motion nodes, versus
  **35–70 lines** in Standard for the same brief.
- **The library is documented and named**: `skills/cinematic-scene/` now ships
  `references/library.md` (shadcn primitives, Framer Motion patterns, Lucide
  icons, shadcn-style snippets, background recipes) and the skill tells the model
  what is already in the scene and what "finished" means per mode.

## 0.5.7 — 2026-11-09

Performance, the skill system, and a set of correctness fixes found while
measuring the render paths.

### Rendering and export

- **Cinematic renderer: 5–7× faster.** Frames now stream straight into ffmpeg as
  JPEG over a pipe instead of being written to disk as PNG and read back. A
  90-frame 960×540 scene went from **58.7 s to 8.8 s** (652 → 97 ms/frame) on the
  reference machine.
- **Seek handshake instead of a fixed sleep.** Each scene now acknowledges a seek
  after it has painted (`dmc:seeked`), so a frame costs about two animation
  frames instead of a timed 300 ms re-post. Measured seek cost: 329 → 31 ms.
- **Device-scale rendering for previews.** A 480 px preview renders at a 0.25
  device scale factor, so the browser rasterises 480×270 pixels instead of
  1920×1080 and downscaling afterwards.
- **Parallel scene rendering.** `preview-stream` renders two scenes at a time
  (four cores), keeping progress ordered. A three-scene 12 s preview went from
  64 s to 18.4 s end to end.
- **Canvas engine caches.** Word wrapping, parsed SVG geometry and the grain
  tile are cached: a 40-layer text scene now does **0 `measureText` calls** per
  frame after the first (360 before), 7.5 → 0.54 ms/frame in the browser probe.

### Skills

- **Search across every skill and reference** — new `search_skills` tool returns
  `skill/file:line` hits, ranked so headings beat passing mentions, with AND
  semantics so results stay on topic (~2 ms for a full sweep of the shipped
  playbooks).
- **Read by section or line window** — `load_skill` and `read_skill_file` accept
  `section`, `offset`/`limit` and `grep`. Large playbooks return an outline
  instead of a wall of text; small ones still arrive whole.
- **Numbered output** everywhere, so a search hit can be turned into an exact
  window without loading the file again.
- **Disk-backed parse cache** keyed by mtime and size, with an LRU bound.

### Audio

- **Music bed ducks under narration.** When a project has both a bed/music and a
  voice, the mix runs a sidechain compressor keyed by the voice bus: measured
  10 dB of duck under a line, back to full level in the gap. The key is padded to
  film length so the bed is never cut off at the last word.

### Tools

- **Tool results are never invalid JSON.** Results that exceeded the size limit
  used to be sliced mid-object, handing the model a broken payload. They are now
  returned as a valid envelope with `truncated`, `chars` and a `preview`, and a
  hint pointing at line windows.
- **`read_file` says when it clipped.** Long files report `truncated`,
  `total_chars` and `shown_lines` instead of silently shortening.
- **`list_voices`: 22.3 s → 0.5 ms.** The neural voice catalogue is cached on
  disk and refreshed in the background, and warmed at startup.

### Fixes

- `appVersion()` no longer falls back to a hardcoded version string.
- Voice catalogue engine probing is shared between the first call and the
  background refresh (no duplicate Python spawns).
- Preview workers now report a failed scene once and abort the rest cleanly
  instead of leaving `.part.mp4` files behind.

### Tooling

- `npm run bench` — real numbers for the renderer, the preview pipeline and
  every tool, run against a project on this machine (`scripts/bench/`).

## 0.5.6 and earlier

Unreleased working builds: voiceover (`generate_voice`, `list_voices`, voice
lane, Settings → Voice), sound design, two engines with parity, stock media,
the DeepSeek-only provider, and the NSIS installer + portable release pipeline.
