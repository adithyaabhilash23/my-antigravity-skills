# Google Antigravity IDE Audit Report (`affaan-m/ECC` v2.2.3)

**Scope:** Read-only diagnostic scan of `skills/` (328 directories), `rules/` (`common/`, `python/`, `typescript/`, plus optional `react/` and `web/`), `commands/` (99), `agents/` (72), `.antigravity-plugin/`, `docs/ANTIGRAVITY-GUIDE.md`, `hooks/`, `mcp-configs/`, `.mcp.json`, and Antigravity adapter scripts under `scripts/`.  
**Excluded per constraints:** `.claude`, `.cursor`, `.codex`, `.opencode`, `.kiro`, `.kimi`, `.qwen`, `.trae`, `.zed`, `.grok-plugin`, `.vscode`, `tests/`, `docker/`, `ecc2/`.  
**Target stack:** Python + PyTorch (YOLOv8/v11, BiLSTM, real-time CV, edge-AI) · FastAPI + WebSockets + multi-camera streams + low-latency queues · React + TypeScript + Vite + Three.js / WebGL + minimalist UI.  
**Hardware:** Windows 11 · AMD Ryzen 9 8945HS · NVIDIA RTX 4060 Laptop GPU (8 GB VRAM) · 16 GB DDR5 RAM.

---

## 1. Antigravity Compatibility Summary

Per `docs/ANTIGRAVITY-GUIDE.md`, `.antigravity-plugin/`, and ECC's Antigravity adapter implementations (`scripts/lib/install-targets/antigravity-project.js`, `antigravity-home.js`, `scripts/lib/install/antigravity-rule.js`, `scripts/lib/install/antigravity-agent.js`, `scripts/lib/antigravity-plugin.js`, `scripts/lib/antigravity-hooks.js`, `scripts/lib/antigravity-mcp.js`):

### Directory & Installation Layouts
Antigravity 2.0 discovers customizations from **two canonical scopes** (legacy `.agent/` is deprecated—do not use or manually rename ECC-managed `.agent/` folders):

| Scope | Root Path | Expected Subfolders |
|---|---|---|
| **Project-local** (`--target antigravity`) | `<project>/.agents/` | `rules/`, `workflows/`, `skills/<name>/SKILL.md`, `agents/<name>.md`, optional `hooks.json`, `mcp_config.json`, `plugins/<plugin-name>/plugin.json` |
| **Global / Home** (`--target antigravity-home`) | `%USERPROFILE%\.gemini\config\` | `workflows/` (global slash workflows) and `plugins/<plugin-name>/` containing `plugin.json`, `rules/`, `skills/`, `agents/`, optional `hooks.json`, `mcp_config.json`, `ecc/setup.json`, `scripts/`, `node_modules/` |

> **Important:** The repository's root `.agents/` directory is **Codex** packaging metadata—never copy it wholesale into an Antigravity workspace. Always pull canonical sources from `skills/`, `rules/`, `commands/`, and `agents/`.

### Exact Source-to-Antigravity Mapping & Frontmatter Rules

1. **Skills (`.agents/skills/<name>/SKILL.md` or `~/.gemini/config/plugins/<pkg>/skills/<name>/SKILL.md`)**
   - Required file: `SKILL.md` inside a named folder (`<name>/SKILL.md`).
   - All 328 repo skills already contain YAML frontmatter with `name` and `description`.
   - Extra keys found in ECC skills (`metadata`, `license`, `origin`, `author`, `tags`, `category`, `version`, `tools`, `allowed-tools`, `argument-hint`) are ignored or harmless for markdown skills, though stripping Claude-specific `tools` / `allowed-tools` / `argument-hint` makes extracted standalone skills cleaner.
   - Supporting subdirectories (`references/`, `templates/`, `examples/`, `scripts/`) stay inside `<name>/` and preserve relative links.

2. **Rules (`.agents/rules/<flattened-name>.md`)**
   - Rules **must sit directly inside `.agents/rules/`** (flat, collision-safe filenames such as `common-coding-style.md`, `python-fastapi.md`, `typescript-coding-style.md`).
   - **Critical activation rule (`scripts/lib/install/antigravity-rule.js`):** Antigravity **silently ignores** any rule file lacking a `trigger` YAML frontmatter key. Valid triggers: `always_on`, `glob`, `model_decision`, or `manual`.
   - ECC `common/` rules have **no frontmatter** → add:
     ```yaml
     ---
     trigger: always_on
     ---
     ```
   - ECC language/framework rules use Claude's `paths:` YAML list, which Antigravity **does not read** → convert to `trigger: glob` with a **quoted, comma-separated** `globs:` string (quoting is required because unquoted `*` is a YAML alias indicator):
     ```yaml
     ---
     trigger: glob
     globs: "**/*.ts,**/*.tsx,**/*.js,**/*.jsx"
     ---
     ```

3. **Workflows (`.agents/workflows/<name>.md` or `~/.gemini/config/workflows/<name>.md`)**
   - Mapped directly from `commands/<name>.md` and invoked in chat as `/<name>`.
   - Keep `description:` in frontmatter; replace `$ARGUMENTS` placeholders and `.claude/` references when adapting manually.

4. **Custom Agents (`.agents/agents/<name>.md`)**
   - Requires YAML frontmatter (`name`, `description`, `model`, `tools`).
   - **Model tier mapping (`antigravity-agent.js`):** `haiku` → `flash`; `sonnet` / `opus` → `pro`.
   - **Tool name mapping (`antigravity-agent.js`):** Invalid tool names can **hang** custom-agent execution in Antigravity. Supported mappings:
     - *Project / Editor:* `Read`/`ReadFile`/`NotebookRead` → `view_file`, `Write` → `write_to_file`, `Edit`/`MultiEdit` → `replace_file_content`, `Grep` → `grep_search`, `Glob` → `find_by_name`, `Bash` → `run_command`, `WebSearch` → `search_web`, `WebFetch` → `read_url_content`. *(Note: `EDITOR_TOOL_NAMES` drops `Grep`/`Glob`/`WebFetch`; `CLI_TOOL_NAMES` uses `read_file`, `write_file`, `edit_file`, `invoke_subagent`.)*
     - **Drop Claude-only fields:** strip `color:` and any `mcp__claude-in-chrome__*` / `mcp__context7__*` / `mcp__playwright__*` entries unless those exact MCP servers are installed.

5. **Plugin Manifest (`plugin.json`) & Lifecycle Hooks (`hooks.json`)**
   - Minimal valid manifest (`scripts/lib/antigravity-plugin.js`): `name`, `description`, `version` (`.antigravity-plugin/plugin.json` adds optional `author`, `homepage`, `repository`, `license`, `keywords`).
   - Note from `.antigravity-plugin/plugin.json`: ECC explicitly marks its adapter as `"Experimental ECC adapter metadata for Antigravity 2.0 and agy CLI; native acceptance pending"`.
   - Hooks use Antigravity's protojson stdin/stdout contract (`{ decision: "allow" | "deny" | "ask" | "continue", reason? }`) under `PreToolUse`, `PostToolUse`, and `Stop`.
   - **Windows 11 / `agy` CLI note:** `docs/ANTIGRAVITY-GUIDE.md` notes that Antigravity CLI 1.2.9 does not automatically list manually copied `~/.gemini/config/plugins/<name>` folders until imported, and IDE/hook execution still requires verification in a live Antigravity session.

---

## 2. Recommended Skills

All skills unrelated to your stack (Go, Rust, Java, Spring Boot, Quarkus, Kotlin, Swift/iOS, C#, F#, PHP/Laravel, Ruby/Rails, Perl, Angular, Vue, Nuxt, Godot, Django, blockchain/DeFi, healthcare, logistics/procurement, social/marketing) and all pure academic/paper-writing skills (`scientific-thinking-*`, `scientific-db-*`, `scientific-pkg-*`, `article-writing`, `brand-*`, `investor-*`, `seo`, etc.) are **excluded**.

> **Verified Stack Gaps (no dedicated skill in this repo):** There are **no** native skills for **YOLOv8/v11 (Ultralytics)**, **BiLSTM / temporal action recognition**, **ONNX Runtime / TensorRT / quantization for edge-AI** (`ito-inference` is an unrelated cloud LLM scaffold), **Jetson / DeepStream / GStreamer**, or **standalone Three.js / WebGL / React Three Fiber** (`skills/remotion-video-creation/rules/3d.md` is Remotion-specific, not general WebGL/R3F). Plan to author custom skills for those in your clean repo.

| Original Path | Proposed Clean Name | Category (ML / Frontend / Realtime / General) | Why It Fits My Stack | Antigravity Fixes Needed | Priority (Must-Have / Nice-to-Have) |
|---|---|---|---|---|---|
| `skills/pytorch-patterns/` | `pytorch-patterns` | ML | Core PyTorch idioms: device-agnostic `.to(device)`, deterministic seeding, shape-annotated `forward()`, `torch.amp.autocast("cuda")` + `GradScaler` (essential for **8 GB RTX 4060 VRAM**), gradient checkpointing, `torch.compile`, `pin_memory`/`persistent_workers`, custom `collate_fn` with `pad_sequence` (fits variable-length BiLSTM video clips), and `weights_only=True` checkpoints. | None. Pure `SKILL.md`, zero scripts/Claude paths. | **Must-Have** |
| `skills/mle-workflow/` | `mle-workflow` | ML | Production ML discipline beyond notebooks: data contracts, temporal/split leakage prevention, precision/recall/mistake-budget tradeoffs, error clustering, reproducibility hashes, and fail-closed latency promotion gates (`p95_latency_ms`). | None. Pure `SKILL.md`. Optionally trim cross-references to `clickhouse-io` / `mle-reviewer` if unused. | **Must-Have** |
| `skills/ml-adoption-playbook/` | `ml-adoption-playbook` | ML | Cleanly decouples ML inference behind a FastAPI/service boundary with baselines, timeouts, fallbacks, and feature flags. | None. Pure `SKILL.md`. | **Nice-to-Have** |
| `skills/latency-critical-systems/` | `latency-critical-systems` | Realtime | Budgets `p50`/`p95`/`p99` latency, freshness age, queue depth, hot-vs-cold path splitting, and backpressure across ingest → queue → inference → WebSocket → UI. Directly maps to multi-camera CV pipelines. | Strip Claude-style `tools: Read, Write, Edit, Bash, Grep, Glob` from YAML frontmatter. | **Must-Have** |
| `skills/benchmark-optimization-loop/` *(+ `references/sources.md`)* | `benchmark-loop` | ML | Baseline-first, single-hypothesis optimization loop with frozen evaluators, failure accounting, and comparison ledgers. Great for testing FPS / VRAM / batch-size / FP16 / TensorRT variants on RTX 4060 & 16 GB RAM. | Strip `references/sources.md` if you want minimal size; no Claude paths or scripts. | **Must-Have** |
| `skills/data-throughput-accelerator/` | `pipeline-throughput` | Realtime | Isolates source-extraction vs transform vs sink bottlenecks with checkpoint/manifest accounting. Transfers well to frame-extraction & video-preprocessing throughput on NVMe/RAM. | Strip Claude-style `tools:` frontmatter; mentally swap warehouse/ETL terms for video/dataset stages. | **Nice-to-Have** |
| `skills/content-hash-cache-pattern/` | `content-hash-cache` | General | Chunked SHA-256 content-hash caching (`{hash}.json`) decoupled from pure functions—ideal for caching extracted frames, preprocessed clips, or model features without stale path keys. | None. Pure `SKILL.md`. | **Nice-to-Have** |
| `skills/fastapi-patterns/` | `fastapi-patterns` | Realtime | Production FastAPI layout: app factory + `lifespan`, `pydantic-settings`, Pydantic v2 schemas, async SQLAlchemy `Depends`, JWT auth, CORS, and `httpx`/`pytest` async test patterns. | None. Pure `SKILL.md`. Add WebSocket lifecycle patterns locally as needed. | **Must-Have** |
| `skills/api-design/` | `api-design` | Realtime | REST naming, semantic HTTP status codes, consistent response/error envelopes, cursor pagination, filtering, versioning, and rate limiting. | None. Pure `SKILL.md`. | **Must-Have** |
| `skills/contract-first/` | `contract-first` | Realtime | Single authoritative OpenAPI 3.1 / AsyncAPI / JSON Schema contract driving generated TS consumer types and validated FastAPI provider responses—prevents drift between Python backend and React/TS frontend. | None. Pure `SKILL.md`. | **Must-Have** |
| `skills/hexagonal-architecture/` | `hexagonal-architecture` | General | Ports & Adapters boundaries (with Mermaid flowchart) decoupling CV/alert domain logic from RTSP adapters, PyTorch engines, notification providers, and DBs. | None. Pure `SKILL.md` (examples are TS/Java/Kotlin/Go; map ports to Python `Protocol`). | **Nice-to-Have** |
| `skills/redis-patterns/` | `redis-patterns` | Realtime | Redis Streams, Pub/Sub, atomic Lua sliding-window rate limiting, caching, and distributed locks—ideal for low-latency event queues and alert deduplication/cooldowns across cameras. | None. Pure `SKILL.md`. | **Must-Have** |
| `skills/error-handling/` | `error-handling` | General | Typed errors, retries, circuit breakers, and user-vs-log separation in both TypeScript and Python—essential for flaky RTSP cameras, WebSocket disconnects, and GPU OOM recovery. | None. Pure `SKILL.md`. | **Must-Have** |
| `skills/python-patterns/` | `python-patterns` | ML | PEP 8, modern Python typing, `Protocol` duck typing, frozen dataclasses, context managers, and exception chaining. | None. Pure `SKILL.md`. | **Must-Have** |
| `skills/python-testing/` | `python-testing` | ML | `pytest` fixtures, parametrization, mocking, `pytest.mark`, and `--cov` coverage discipline. | None. Pure `SKILL.md`. | **Must-Have** |
| `skills/typescript-patterns/` *(+ `references/`)* | `typescript-patterns` | Frontend | Strict `tsconfig.json`, `unknown` narrowing (banning `any`), discriminated unions, explicit public API types, and type-level testing (`references/type-design.md`, `references/type-level-testing.md`). | Update internal reference path wording (`rules/ecc/typescript/...` → `.agents/rules/typescript-*.md`). | **Must-Have** |
| `skills/vite-patterns/` | `vite-patterns` | Frontend | Vite 7/8+ config, `@vitejs/plugin-react-swc`, `vite-plugin-checker` (critical since `vite build` skips `tsc`), API/WebSocket dev proxy setup, dependency pre-bundling, and bundle optimization. | None. Pure `SKILL.md`. | **Must-Have** |
| `skills/react-patterns/` | `react-patterns` | Frontend | React 18/19 hooks discipline, state-location decision tree (local vs Zustand vs TanStack Query vs SSE/WebSockets), Suspense/Error Boundaries, and forms. | Update relative link `../../rules/react/hooks.md` → `.agents/rules/react-hooks.md` if copied standalone. | **Must-Have** |
| `skills/react-performance/` *(+ `references/re-render-optimization.md`)* | `react-performance` | Frontend | Priority-ordered React optimization rules (waterfalls, bundle size, re-render isolation for high-frequency WebSocket/telemetry updates, rendering perf). | Ignore/trim Next.js-specific `server-`/`after()` sections since you use React + Vite SPA. | **Must-Have** |
| `skills/frontend-design-direction/` | `minimalist-ui-direction` | Frontend | Product-domain UI tone calibration (dense, quiet, scannable for ops dashboards), 6-state matrix (`loading`, `empty`, `error`, `partial`, `success`, `permission`), anti-AI-slop rules, and responsive finish gate. | **Omit `scripts/check-evidence.js`** (optional Node CLI checker) and ignore the optional paid **UIZZE MCP** section at the bottom. | **Must-Have** |
| `skills/make-interfaces-feel-better/` | `ui-polish` | Frontend | Minimalist craft details: `tabular-nums` for live FPS/counters/timestamps, concentric border radius, explicit CSS `transition-property`, subtle motion, neutral image outlines, and 40–44px hit areas. | None. Pure `SKILL.md`. | **Must-Have** |
| `skills/design-system/` | `design-system` | Frontend | Generates `DESIGN.md`, `design-tokens.json`, CSS custom properties, 10-dimension visual audit, and AI-slop detector. | Replace optional browser MCP reference with Antigravity browser subagent; remove `/design-system` slash-command examples if desired. | **Nice-to-Have** |
| `skills/dashboard-builder/` | `dashboard-builder` | Realtime | Operator-question-first dashboard layout (health, latency, throughput, saturation, zero vanity panels). Great blueprint for multi-camera status & VRAM/FPS views. | None. Pure `SKILL.md` (adapt Grafana/SigNoz examples to React UI). | **Nice-to-Have** |
| `skills/frontend-a11y/` | `frontend-a11y` | Frontend | Practical React semantic HTML, form labeling, focus traps, keyboard navigation, and `aria-*` patterns. | None. Pure `SKILL.md`. | **Nice-to-Have** |
| `skills/accessibility/` | `accessibility` | Frontend | WCAG 2.2 AA cross-platform checklist including `aria-live` dynamic alert regions and non-color-only status indicators. | None. Pure `SKILL.md` (skip iOS/Android sections). | **Nice-to-Have** |
| `skills/motion-foundations/` | `motion-foundations` | Frontend | Shared `motionTokens` / `springs` map, GPU-only `transform`/`opacity` rules, and `prefers-reduced-motion` enforcement using `motion/react`. | Ignore Next.js `"use client"` / SSR hydration rules for pure Vite SPAs. | **Nice-to-Have** |
| `skills/motion-patterns/` & `skills/motion-advanced/` | `motion-patterns` / `motion-advanced` | Frontend | Concrete UI transitions and gestures (`useMotionValue`/`useTransform` zero-rerender updates, pause animations when tab is hidden). `motion-advanced` briefly references WebGL/GPU tab-pause discipline. | Same Vite note: strip `"use client"` / SSR references. | **Nice-to-Have** |
| `skills/react-testing/` | `react-testing` | Frontend | React Testing Library + **Vitest** (native for Vite) + MSW network mocking + accessibility assertions. | None. Pure `SKILL.md`. | **Nice-to-Have** |
| `skills/e2e-testing/` | `e2e-testing` | Frontend | Playwright E2E testing, Page Object Model, artifact management, and flake prevention. | None. Pure `SKILL.md`. | **Nice-to-Have** |
| `skills/browser-qa/` | `browser-qa` | Frontend | Smoke tests, console/network error checks, Core Web Vitals, 3-breakpoint visual checks, and axe-core audit ending in a `SHIP` / `DO-NOT-SHIP` verdict. | Replace `mcp__claude-in-chrome__*` / `mcp__browserbase__*` refs with Antigravity's built-in browser subagent or Playwright MCP. | **Nice-to-Have** |
| `skills/remotion-video-creation/rules/3d.md` *(single reference file, NOT whole skill)* | `r3f-three-reference` *(seed for custom `threejs-webgl` skill)* | Frontend | Only file in the repo mentioning **Three.js + React Three Fiber** (`<ThreeCanvas>`, lighting, deterministic frame animation). | **Extract only `rules/3d.md`** as a minimal reference; Remotion-specific (`useCurrentFrame()` replaces R3F `useFrame()`). Build a real standalone Three.js/R3F/WebGL skill separately. | **Nice-to-Have** |
| `skills/videodb/` *(specifically `reference/rtstream.md`, `rtstream-reference.md`, `scripts/ws_listener.py`)* | `rtsp-ws-stream-ref` | Realtime | Reference architecture for **RTSP/RTMP live streams → real-time indexing → WebSocket alerts**, plus a clean `asyncio` auto-reconnect WebSocket listener (`ws_listener.py`, exponential backoff, JSONL logging). | **Strip cloud VideoDB SDK/API key calls** (`VIDEO_DB_API_KEY`)—do not send private CCTV streams to SaaS. Keep `rtstream*.md` patterns & `ws_listener.py` reconnect logic only. | **Nice-to-Have** |
| `skills/taste-application/scripts/taste/frames.py` & `cadence.py` *(selective reference)* | `opencv-video-helpers` | ML | Unexpected gem: clean `opencv-python-headless` + `ffprobe` single-pass sequential frame sampling, temporal-variance static HUD/overlay masking (`content_mask`, `ui_safe_crop`), and single-decode scene-cut sweeps. | **Do NOT copy the full 80-file `taste-application/` skill** (contains fal.ai/Blender/Resolve scripts). Cherry-pick only `frames.py`/`cadence.py` as reference snippets. | **Nice-to-Have** |
| `skills/windows-desktop-e2e/` | `windows-desktop-e2e` | General | Unexpected Windows 11 helper: contains OpenCV `cv2.matchTemplate` + `debug_match` visualizer (lines 750–824), Windows Job Object process-tree cleanup (`restrict_process`), and `psutil` orphan-process reaping on Windows. | Only copy if building/testing native Qt/Windows apps or managing hanging CV worker subprocesses on Win11. | **Nice-to-Have** |
| `skills/generating-python-installer/` | `python-win-installer` | General | Profiles an OpenCV desktop app (`opencv-python-headless` slimming, Nuitka `--windows-console-mode=disable --lto=yes`, Inno Setup VC++ runtime bundling). | Bilingual (EN/ZH) text; only needed if distributing a standalone Windows `.exe`. | **Nice-to-Have** |
| `skills/postgres-patterns/` & `skills/database-migrations/` | `postgres-patterns` / `database-migrations` | Realtime | `BRIN` indexes for time-series camera event logs, composite/partial/GIN indexes, `FOR UPDATE SKIP LOCKED` queues, cursor pagination, and zero-downtime migrations. | None (`database-migrations` includes 2 optional `.sql` examples). | **Nice-to-Have** |
| `skills/verification-loop/` | `verification-loop` | General | 6-phase verification gate (build, type check via `pyright`/`tsc`, lint via `ruff`, tests + 80% coverage, secret scan, diff review) with separate `Target Acceptance` reporting (great for RTX 4060 vs edge hardware). | Rewrite Bash snippets (`pipefail`, `sed`, `awk`, `git grep`) into PowerShell 5.1/cross-platform Python for Windows 11. | **Must-Have** |
| `skills/security-review/` *(+ `cloud-infrastructure-security.md`)* | `security-review` | General | Secrets hygiene (RTSP creds/API keys), magic-byte image/upload validation, parameterized SQL, JWT `httpOnly`/RBAC, XSS/CSP checklist. | None. Pure `.md` files (includes note against `$N` placeholder syntax). | **Must-Have** |
| `skills/tdd-workflow/` | `tdd-workflow` | General | RED → GREEN → REFACTOR discipline with 80%+ coverage gate and untrusted-plan safety checklist. | **Remove/rewrite Step 0** (`CLAUDE_PLUGIN_ROOT`, `CLAUDE_PACKAGE_MANAGER`, `CLAUDE_CONFIG_DIR`, `scripts/setup-package-manager.js`) to detect `pytest` / `vitest` directly on Windows. | **Must-Have** |
| `skills/coding-standards/` | `coding-standards` | General | Universal KISS/DRY/YAGNI, immutability, naming, early returns, and error-handling baseline. | None. Pure `SKILL.md` (minor wording mentions hooks conceptually). | **Must-Have** |
| `skills/ai-regression-testing/` | `ai-regression-testing` | General | Guards against AI blind spots and sandbox/mock-vs-live parity drift (e.g., recorded video mock mode vs live RTSP stream mode). | Replace `.claude/commands/bug-check.md` example path and translate Vitest/Next.js examples to `pytest`/FastAPI/Vitest as needed. | **Nice-to-Have** |
| `skills/architecture-decision-records/` | `adr` | General | Lightweight Nygard ADR records in `docs/adr/` with rejected alternatives, consequences, and index README. | None. Pure `SKILL.md`. | **Nice-to-Have** |
| `skills/change-impact/` | `change-impact` | General | Pre/post blast-radius check across Code, Data, Interfaces, Tests, Docs, and Rollback. | None. Pure `SKILL.md`. | **Nice-to-Have** |
| `skills/codebase-onboarding/` | `codebase-onboarding` | General | Maps unfamiliar repos (entry points, data flow, stack, conventions). | Replace `CLAUDE.md` output name with `AGENTS.md` / `.agents/` rules. | **Nice-to-Have** |
| `skills/deployment-patterns/` | `deployment-patterns` | General | Multi-stage Dockerfiles (incl. Python), health checks, rolling/canary strategies, and readiness checklist. | None. Pure `SKILL.md`. | **Nice-to-Have** |
| `skills/docker-patterns/` | `docker-patterns` | General | Compose networking, volumes, security hardening, and resource limits. | Ignore references to ECC's CLI installer test-harness scripts; no scripts bundled. | **Nice-to-Have** |
| `skills/production-audit/` | `production-audit` | General | Local-evidence 100-point readiness audit (auth, data integrity, ops, UX) before demo/release. | None. Pure `SKILL.md`. | **Nice-to-Have** |
| `skills/prompt-optimizer/` | `prompt-optimizer` | General | Advisory prompt diagnosis and structured rewrite (useful when turning vague ideas into crisp Antigravity prompts). | Replace `CLAUDE.md`, ECC `/command` names, and Claude model labels with Antigravity equivalents. | **Nice-to-Have** |
| `skills/blueprint/` | `blueprint` | General | Multi-session PR-sized construction plans with dependency graphs and parallel steps. | Replace `~/.claude/skills/`, `/blueprint`, and `git`/`gh` assumptions if working solo/locally. | **Nice-to-Have** |
| `skills/search-first/` | `search-first` | General | PyPI/npm/GitHub lookup workflow before hand-rolling utilities. | Replace `~/.claude/`, `rg`, `Agent(...)`, and MCP checks with Antigravity tools. | **Nice-to-Have** |
| `skills/documentation-lookup/` | `documentation-lookup` | General | Live docs lookup pattern via Context7 MCP (`resolve-library-id`, `query-docs`) instead of stale training data. | Requires optional **Context7 MCP** configured in `mcp_config.json`. | **Nice-to-Have** |
| `skills/test-collaboration/` *(+ `templates/TESTS.example.md`)* | `test-collaboration` | General | Maps requirements/risks/bugs to stable `TEST-ID`s in `TESTS.md`. | Replace `CLAUDE.md`/`CLAUDE_MAP.md` refs with `AGENTS.md`. | **Nice-to-Have** |
| `skills/module-regression/` *(+ `templates/REGRESSION.example.md`)* | `module-regression` | General | `REGRESSION.md` ledger tracking cross-module downstream acceptance commands (e.g., frame loader → model → FastAPI → UI). | Replace Codex `$module-regression` wording with Antigravity invocation. | **Nice-to-Have** |

*(Note: `skills/frontend-patterns/` is superseded for React 18/19 + Vite by the sharper `react-patterns` + `react-performance` + `vite-patterns` trio, though it remains a clean optional reference.)*

---

## 3. Recommended Rules & Workflows

### Rules (`rules/` → `.agents/rules/`) and Workflows (`commands/` → `.agents/workflows/`)

| Original Path | Antigravity Target Path | Required Trigger Frontmatter | Purpose |
|---|---|---|---|
| `rules/common/coding-style.md` | `.agents/rules/common-coding-style.md` | `trigger: always_on` | Immutability, KISS/DRY/YAGNI, 200–400 line files (800 soft cap), early returns, explicit errors. |
| `rules/common/code-review.md` | `.agents/rules/common-code-review.md` | `trigger: always_on` | Severity rubric (`CRITICAL`/`HIGH`/`MEDIUM`/`LOW`), security triggers, review checklist. |
| `rules/common/security.md` | `.agents/rules/common-security.md` | `trigger: always_on` | Mandatory pre-commit secret, validation, SQLi, XSS, CSRF, auth, rate-limit checks. |
| `rules/common/testing.md` | `.agents/rules/common-testing.md` | `trigger: always_on` | 80% minimum coverage, RED/GREEN/REFACTOR TDD mandate, AAA test structure. |
| `rules/common/patterns.md` | `.agents/rules/common-patterns.md` | `trigger: always_on` | Repository pattern, consistent API response envelope, skeleton-first reuse. |
| `rules/common/development-workflow.md` | `.agents/rules/common-development-workflow.md` | `trigger: always_on` | Research → Plan → TDD → Review → Commit feature pipeline. *(Note: replace `planner`/`tdd-guide` names if not installed.)* |
| `rules/common/git-workflow.md` | `.agents/rules/common-git-workflow.md` | `trigger: always_on` | Conventional commits and PR diff workflow. *(Remove the `~/.claude/settings.json` co-author note.)* |
| `rules/common/performance.md` | `.agents/rules/common-performance.md` | `trigger: manual` *(optional / adapt)* | Context-window hygiene only; **heavily Claude-specific** (Haiku/Sonnet/Opus, `MAX_THINKING_TOKENS`, `/effort`). Skip or rewrite for Antigravity before enabling. |
| `rules/common/agents.md` | *(Skip or rewrite)* | — | Claude-specific `Agent(subagent_type: "ecc:...")` delegation syntax; only keep the "Delegation Completion Contract" principle. |
| `rules/common/hooks.md` | *(Skip)* | — | Claude-specific `TodoWrite` & `permissions.allow` in `~/.claude/settings.json`. |
| `rules/python/coding-style.md` | `.agents/rules/python-coding-style.md` | `trigger: glob`<br>`globs: "**/*.py,**/*.pyi"` | PEP 8, type annotations, frozen dataclasses, `black`/`isort`/`ruff`. |
| `rules/python/patterns.md` | `.agents/rules/python-patterns.md` | `trigger: glob`<br>`globs: "**/*.py,**/*.pyi"` | `Protocol` duck typing, DTO dataclasses, context managers, generators. |
| `rules/python/fastapi.md` | `.agents/rules/python-fastapi.md` | `trigger: glob`<br>`globs: "**/app/**/*.py,**/fastapi/**/*.py,**/*_api.py"` | `create_app()`, thin routers, async-only I/O, `Depends`, Pydantic schema separation, CORS/JWT security. |
| `rules/python/testing.md` | `.agents/rules/python-testing.md` | `trigger: glob`<br>`globs: "**/*.py,**/*.pyi"` | `pytest`, `--cov`, `pytest.mark` organization. |
| `rules/python/security.md` | `.agents/rules/python-security.md` | `trigger: glob`<br>`globs: "**/*.py,**/*.pyi"` | Env-var secret loading, `bandit -r src/`. *(Drop trailing `django-security` note.)* |
| `rules/python/hooks.md` | *(Skip)* | — | Points to `~/.claude/settings.json` hook setup. |
| `rules/typescript/coding-style.md` | `.agents/rules/typescript-coding-style.md` | `trigger: glob`<br>`globs: "**/*.ts,**/*.tsx,**/*.js,**/*.jsx"` | Explicit public API types, no `any`, `unknown` narrowing, Zod validation, no `console.log`. |
| `rules/typescript/patterns.md` | `.agents/rules/typescript-patterns.md` | `trigger: glob`<br>`globs: "**/*.ts,**/*.tsx,**/*.js,**/*.jsx"` | `ApiResponse<T>`, `useDebounce`, `Repository<T>`. |
| `rules/typescript/security.md` | `.agents/rules/typescript-security.md` | `trigger: glob`<br>`globs: "**/*.ts,**/*.tsx,**/*.js,**/*.jsx"` | Env-var secrets, fail-fast startup checks. |
| `rules/typescript/testing.md` | `.agents/rules/typescript-testing.md` | `trigger: glob`<br>`globs: "**/*.ts,**/*.tsx,**/*.js,**/*.jsx"` | Playwright E2E baseline for critical flows. |
| `rules/typescript/hooks.md` | *(Skip)* | — | Points to `~/.claude/settings.json` hook setup. |
| `rules/react/coding-style.md` *(bonus)* | `.agents/rules/react-coding-style.md` | `trigger: glob`<br>`globs: "**/*.tsx,**/*.jsx,**/components/**/*.ts,**/hooks/**/*.ts"` | React component/props style extending `typescript/coding-style.md`. |
| `rules/react/hooks.md` *(bonus)* | `.agents/rules/react-hooks.md` | `trigger: glob`<br>`globs: "**/*.tsx,**/*.jsx,**/hooks/**/*.ts,**/use-*.ts,**/use-*.tsx"` | React hooks discipline (`useState`, `useEffect`, cleanup, memoization)—not harness hooks. |
| `rules/react/patterns.md` *(bonus)* | `.agents/rules/react-patterns.md` | `trigger: glob`<br>`globs: "**/*.tsx,**/*.jsx,**/components/**/*.ts"` | React composition and state patterns. |
| `rules/react/security.md` *(bonus)* | `.agents/rules/react-security.md` | `trigger: glob`<br>`globs: "**/*.tsx,**/*.jsx,**/components/**/*.ts"` | XSS, `dangerouslySetInnerHTML`, `VITE_*` secret-leak guards. |
| `rules/react/testing.md` *(bonus)* | `.agents/rules/react-testing.md` | `trigger: glob`<br>`globs: "**/*.test.tsx,**/*.spec.tsx,**/__tests__/**/*.ts,**/__tests__/**/*.tsx"` | Vitest + RTL behavior-focused testing rules. |
| `rules/web/design-quality.md` *(bonus)* | `.agents/rules/web-design-quality.md` | `trigger: glob`<br>`globs: "**/*.css,**/*.scss,**/*.html,**/*.tsx,**/*.jsx"` | Anti-template UI standards banning generic cards/gradients/boilerplate dashboards. *(Drop `.vue`/`.svelte` globs.)* |
| `commands/plan.md` | `.agents/workflows/plan.md` | *(description frontmatter)* | Inline step-by-step plan + explicit WAIT-for-CONFIRM gate. *(Replace `.claude/plans/` with `plans/` or `docs/plans/`.)* |
| `commands/fastapi-review.md` | `.agents/workflows/fastapi-review.md` | *(description frontmatter)* | Focused FastAPI review (async correctness, DI, Pydantic, CORS/JWT, OpenAPI). |
| `commands/python-review.md` | `.agents/workflows/python-review.md` | *(description frontmatter)* | Python review + `ruff`/`mypy`/`black`/`bandit`/`pytest --cov` checks. |
| `commands/react-build.md` | `.agents/workflows/react-build.md` | *(description frontmatter)* | Incremental React/Vite build & `tsc --noEmit` error fixer. |
| `commands/react-review.md` | `.agents/workflows/react-review.md` | *(description frontmatter)* | React hooks, render perf, a11y, and `VITE_*` security review. |
| `commands/react-test.md` | `.agents/workflows/react-test.md` | *(description frontmatter)* | Vitest + RTL TDD loop. *(Update `../rules/react/testing.md` link → `.agents/rules/react-testing.md`.)* |
| `commands/build-fix.md` | `.agents/workflows/build-fix.md` | *(description frontmatter)* | Generic incremental build/type error fixer (`npm run build`, `tsc`, `mypy`). |
| `commands/code-review.md` | `.agents/workflows/code-review.md` | *(description frontmatter)* | Local uncommitted-diff & PR checklist review. *(Strip `$ARGUMENTS` and `.claude/` references.)* |
| `commands/refactor-clean.md` | `.agents/workflows/refactor-clean.md` | *(description frontmatter)* | Safe dead-code cleanup (`knip`, `vulture`) with test-after-delete rollback. |
| `commands/test-coverage.md` | `.agents/workflows/test-coverage.md` | *(description frontmatter)* | Coverage gap analysis (`vitest --coverage`, `pytest --cov`) targeting 80%+. |
| `commands/update-codemaps.md` | `.agents/workflows/update-codemaps.md` | *(description frontmatter)* | Token-lean `docs/CODEMAPS/` architecture maps. |
| `commands/update-docs.md` | `.agents/workflows/update-docs.md` | *(description frontmatter)* | Syncs `CONTRIBUTING`, env docs, and runbooks from source-of-truth manifests. |

*(Skip Claude-harness commands: `astra-review`, `auto-update`, `checkpoint`, `cost-report`, `epic-*`, `evolve`, `harness-audit`, `hookify*`, `instinct-*`, `learn*`, `loop-*`, `multi-*`, `plan-canvas`, `ui-canvas`, `pm2`, `project-init`, `projects`, `promote`, `prp-*`, `prune`, `resume-session`, `save-session`, `security-scan`, `sessions`, `setup-pm`, `skill-*`, `token-card`, plus all Go/Rust/Java/Kotlin/C++/Flutter/Vue commands.)*

### Clean Custom Agent Conversions (`agents/*.md` → `.agents/agents/*.md`)
When adapting any agent below, convert `model: haiku` → `flash` and `sonnet`/`opus` → `pro`, and translate tool names via `scripts/lib/install/antigravity-agent.js` (`Read`→`view_file`, `Write`→`write_to_file`, `Edit`→`replace_file_content`, `Grep`→`grep_search`, `Glob`→`find_by_name`, `Bash`→`run_command`).

| Original Agent | Antigravity Model | Fit for Your Stack |
|---|---|---|
| `agents/pytorch-build-resolver.md` | `pro` | CUDA/`nvidia-smi`, OOM (8 GB VRAM), tensor shape, autograd in-place, DataLoader/AMP debugging. |
| `agents/mle-reviewer.md` | `pro` | Leakage, reproducibility, unsafe `pickle`/`torch.load`, eval gates, serving safety. |
| `agents/fastapi-reviewer.md` | `pro` | Blocking calls in async routes, DI, Pydantic v2, CORS/JWT, OpenAPI. |
| `agents/python-reviewer.md` | `pro` | PEP 8, typing, security, concurrency, Python idioms. |
| `agents/react-reviewer.md` | `pro` | Hooks rules, render perf, a11y, `VITE_*` secret leaks. |
| `agents/react-build-resolver.md` | `pro` | Vite/TSX/JSX build & `tsconfig` error resolution. |
| `agents/typescript-reviewer.md` | `pro` | Strict TS safety, async correctness, Zod validation, XSS/security. |
| `agents/performance-optimizer.md` | `pro` | Algorithmic, React re-render, bundle, and memory bottleneck profiling. |
| `agents/silent-failure-hunter.md` | `pro` | Catches swallowed exceptions & fake fallbacks in async CV/WS workers. |
| `agents/security-reviewer.md` | `pro` | Secrets, auth, SQLi/XSS, upload/path-traversal review. |
| `agents/architect.md` / `agents/planner.md` / `agents/tdd-guide.md` | `pro` | Architecture trade-offs, phased planning, test-first execution. |

*(Skip `docs-lookup.md` and `gan-evaluator.md` unless you install the exact `context7` / `playwright` MCP servers, because their `tools:` frontmatter lists `mcp__context7__*` / `mcp__playwright__*` identifiers that can hang custom-agent execution if absent.)*

---

## 4. Plugins, Hooks & MCPs Worth Keeping

### Plugin Manifest (`.antigravity-plugin/plugin.json`)
- **Keep the manifest schema** (`name`, `description`, `version`, optional `author`/`license`/`keywords`) as the template for your standalone global plugin under `%USERPROFILE%\.gemini\config\plugins\my-antigravity-skills\plugin.json`.
- Remember: `.antigravity-plugin/` is marked **experimental / native acceptance pending** by ECC itself; for pure skills/rules/workflows, cloning into `.agents/` (or `%USERPROFILE%\.gemini\config\skills\`) requires **zero** hook runtime or Node dependencies.

### Hooks Analysis (`.antigravity-plugin/hooks.json`, `hooks/antigravity-hooks.json`, `scripts/hooks/antigravity-hook-bridge.js`)

| Hook / Component | Verdict on Windows 11 (Ryzen 9 / 16 GB RAM) | Reasoning & Risks |
|---|---|---|
| `pre:config-protection` (`scripts/hooks/config-protection.js`) | **Worth Keeping (optional)** | Lightweight (5s timeout) guard preventing the AI from weakening `.prettierrc`, `eslint`, or linter configs instead of fixing code. Runs fast, zero external deps. *(Note: still incurs one `node` + `spawnSync` process spawn per edit on Windows—expect ~50–150 ms per file edit.)* |
| `pre:bash:dispatcher` | **Optional / Caution** | Protects against destructive shell commands in `PreToolUse` (15s timeout), but ECC's Bash dispatcher contains POSIX/Bash-centric checks; test explicitly on Windows PowerShell 5.1 before relying on it. |
| `post:edit:accumulator` + `stop:format-typecheck` | **Caution (Heavy Latency Risk)** | Runs `biome`/`prettier` and `tsc --noEmit` on Stop with a **300s timeout** (`stop-format-typecheck.js` spawns `shell: true` for `.cmd` shims on Windows, writing temp files to `os.tmpdir()`). On Windows 11 with a Vite + TS + Three.js project, this can noticeably delay turn completion and does **not** run `ruff`/`mypy`/`pyright` for Python. Better to run verification explicitly via `verification-loop` or `/react-build` / `/python-review`. |
| `stop:check-console-log` | **Skip (Low ROI)** | 25s timeout checking only JS/TS `console.log` via an extra Node subprocess every turn; ignores Python `print()`. Enforce via ESLint `no-console` + `ruff` instead. |
| `pre:edit-write:gateguard-fact-force` | **Skip (Friction Risk)** | Deliberately **denies the first edit/write to every file** until you restate schema/importer facts. Adds turn latency and friction on rapid solo iteration. |
| `pre:write:doc-file-warning` | **Skip** | Warns on custom `.md`/`.txt` filenames (annoying when writing docs, notes, or experiment logs). |
| `.antigravity-plugin/hooks.json` inline `node -e` bootstrap | **Do NOT Copy Raw** | Ships a 4 KB fail-closed inline `node -e` script with a `3000ms` timeout, `O_NOFOLLOW`/`O_NONBLOCK` checks, and lookup across `~/.claude/` + `~/.gemini/` plugin roots. If no external `scripts/antigravity/hook-bridge.js` runtime is bound, **it denies every `run_command`, `write_file`, and `edit_file` call**. Only ever use hooks generated by ECC's installer with verified absolute paths. |
| `hooks/hooks.json` (55 KB) & `hooks/hermes/*.py` | **Skip** | Full Claude Code hook graph (contains macOS `desktop-notify`, `tmux-reminder`, `continuous-learning-v2` background observer, `cost-tracker`, `hookify`, `plan-canvas-pending`). High complexity, unnecessary latency, and POSIX assumptions. |

### MCP Servers (`mcp-configs/mcp-servers.json` & `.mcp.json`)

Keep **fewer than 10 MCPs** enabled (per ECC's own `_comments.context_warning`) to protect context window and startup latency:

| MCP Server | Verdict | Windows 11 / Stack Notes |
|---|---|---|
| `context7` (`@upstash/context7-mcp`) | **Keep (High Value)** | Live version-accurate docs for **PyTorch, FastAPI, Pydantic v2, React 19, Vite, Three.js / R3F**—no API key required to start. Note: replace `@latest` with a pinned version for supply-chain safety. |
| `chrome-devtools` (from repo `.mcp.json`, pinned `1.15.0`) | **Keep (High Value)** | Already pinned; great for inspecting React/Vite/WebGL console errors, network/WebSocket frames, and perf traces. *(Skip if Antigravity's built-in browser/DevTools plugin already covers it.)* |
| `playwright` (`@playwright/mcp --browser chrome`) | **Optional** | Useful for automated E2E/visual QA; uses Chrome locally (lighter than cloud browser MCPs). Remember Playwright downloads/spawns Chromium—watch 16 GB RAM when running alongside PyTorch training. |
| `ecc-memory` (`scripts/memory-mcp.mjs`) | **Optional** | Local cross-session Markdown vault (`.ecc/memory/`). Requires copying `scripts/memory-mcp.mjs`, `scripts/lib/memory-vault*.js`, `path-safety.js`, and `ajv` (`node_modules/`). Good only if you want persistent memory shared with other CLIs; otherwise skip to keep your repo zero-dependency. |
| `github`, `supabase`, `firecrawl`, `exa-web-search`, `vercel`, `railway`, `cloudflare-*`, `clickhouse`, `jira`, `confluence`, `laraplugins`, `ito-compute`, `fal-ai`, `browserbase`, `browser-use`, `devfleet`, `longhand`, `deja-vu`, `mnemosyne-os`, `memxus`, `arcmira`, `codescene`, `nexus` | **Skip** | Heavy startup/context cost, external API keys, unrelated stacks, or privacy/security risks (e.g., `deja-vu`/`longhand`/`mnemosyne-os` read local transcripts; `mnemosyne-os` exposes Telegram send/auto-update tools). Prefer `gh` CLI instead of GitHub MCP. |

---

## 5. Proposed Clean Repo Structure (`my-antigravity-skills`)

This standalone repository contains **only the Must-Have items** from Sections 2 and 3, cleanly renamed, stripped of Claude/POSIX bloat, zero Node/runtime dependencies, and structured so you can clone directly into a project's `.agents/` folder **or** into `%USERPROFILE%\.gemini\config\plugins\my-antigravity-skills\` (or copy `skills/` into `%USERPROFILE%\.gemini\config\skills\`).

```text
my-antigravity-skills/
├── plugin.json                              # Minimal Antigravity manifest (name, description, version)
├── README.md                                # Install snippets for .agents/ & ~/.gemini/config/
├── rules/                                   # Flatten into .agents/rules/ (all carry trigger: frontmatter)
│   ├── common-coding-style.md               # trigger: always_on
│   ├── common-code-review.md                # trigger: always_on
│   ├── common-development-workflow.md       # trigger: always_on (updated agent/skill names)
│   ├── common-git-workflow.md               # trigger: always_on (Claude co-author note removed)
│   ├── common-patterns.md                   # trigger: always_on
│   ├── common-security.md                   # trigger: always_on
│   ├── common-testing.md                    # trigger: always_on
│   ├── python-coding-style.md               # trigger: glob ("**/*.py,**/*.pyi")
│   ├── python-fastapi.md                    # trigger: glob ("**/app/**/*.py,**/fastapi/**/*.py,**/*_api.py")
│   ├── python-patterns.md                   # trigger: glob ("**/*.py,**/*.pyi")
│   ├── python-security.md                   # trigger: glob ("**/*.py,**/*.pyi")
│   ├── python-testing.md                    # trigger: glob ("**/*.py,**/*.pyi")
│   ├── typescript-coding-style.md           # trigger: glob ("**/*.ts,**/*.tsx,**/*.js,**/*.jsx")
│   ├── typescript-patterns.md               # trigger: glob ("**/*.ts,**/*.tsx,**/*.js,**/*.jsx")
│   ├── typescript-security.md               # trigger: glob ("**/*.ts,**/*.tsx,**/*.js,**/*.jsx")
│   ├── typescript-testing.md                # trigger: glob ("**/*.ts,**/*.tsx,**/*.js,**/*.jsx")
│   ├── react-coding-style.md                # trigger: glob ("**/*.tsx,**/*.jsx,**/components/**/*.ts,**/hooks/**/*.ts")
│   ├── react-hooks.md                       # trigger: glob ("**/*.tsx,**/*.jsx,**/hooks/**/*.ts,**/use-*.ts,**/use-*.tsx")
│   ├── react-patterns.md                    # trigger: glob ("**/*.tsx,**/*.jsx,**/components/**/*.ts")
│   ├── react-security.md                    # trigger: glob ("**/*.tsx,**/*.jsx,**/components/**/*.ts")
│   ├── react-testing.md                     # trigger: glob ("**/*.test.tsx,**/*.spec.tsx,**/__tests__/**/*.ts,**/__tests__/**/*.tsx")
│   └── web-design-quality.md                # trigger: glob ("**/*.css,**/*.scss,**/*.html,**/*.tsx,**/*.jsx")
├── skills/                                  # Ready for %USERPROFILE%\.gemini\config\skills\ or .agents/skills/
│   ├── api-design/
│   │   └── SKILL.md
│   ├── benchmark-loop/
│   │   ├── SKILL.md                         # From skills/benchmark-optimization-loop/
│   │   └── references/
│   │       └── sources.md
│   ├── coding-standards/
│   │   └── SKILL.md
│   ├── contract-first/
│   │   └── SKILL.md
│   ├── error-handling/
│   │   └── SKILL.md
│   ├── fastapi-patterns/
│   │   └── SKILL.md
│   ├── latency-critical-systems/
│   │   └── SKILL.md                         # Strip Claude `tools:` frontmatter
│   ├── minimalist-ui-direction/
│   │   └── SKILL.md                         # From skills/frontend-design-direction/ (scripts/ & UIZZE omitted)
│   ├── mle-workflow/
│   │   └── SKILL.md
│   ├── python-patterns/
│   │   └── SKILL.md
│   ├── python-testing/
│   │   └── SKILL.md
│   ├── pytorch-patterns/
│   │   └── SKILL.md
│   ├── react-patterns/
│   │   └── SKILL.md                         # Update link -> ../../rules/react-hooks.md
│   ├── react-performance/
│   │   ├── SKILL.md                         # Trim Next.js RSC/after() sections
│   │   └── references/
│   │       └── re-render-optimization.md
│   ├── redis-patterns/
│   │   └── SKILL.md
│   ├── security-review/
│   │   ├── SKILL.md
│   │   └── cloud-infrastructure-security.md
│   ├── tdd-workflow/
│   │   └── SKILL.md                         # Replace Step 0 Claude/Node detector with pytest/vitest check
│   ├── typescript-patterns/
│   │   ├── SKILL.md                         # Update rule refs -> rules/typescript-*.md
│   │   └── references/
│   │       ├── type-design.md
│   │       └── type-level-testing.md
│   ├── ui-polish/
│   │   └── SKILL.md                         # From skills/make-interfaces-feel-better/
│   ├── verification-loop/
│   │   └── SKILL.md                         # Adapt Bash snippets to PowerShell 5.1 / Python
│   └── vite-patterns/
│       └── SKILL.md
├── workflows/                               # Copy to .agents/workflows/ or %USERPROFILE%\.gemini\config\workflows\
│   ├── build-fix.md
│   ├── code-review.md                       # Strip $ARGUMENTS / .claude/ paths
│   ├── fastapi-review.md
│   ├── plan.md                              # .claude/plans/ -> docs/plans/
│   ├── python-review.md
│   ├── react-build.md
│   ├── react-review.md
│   ├── react-test.md                        # Update link -> ../rules/react-testing.md
│   ├── refactor-clean.md
│   └── test-coverage.md
├── agents/                                  # Frontmatter adapted: model=pro, Antigravity tool names
│   ├── fastapi-reviewer.md
│   ├── mle-reviewer.md
│   ├── performance-optimizer.md
│   ├── python-reviewer.md
│   ├── pytorch-build-resolver.md
│   ├── react-build-resolver.md
│   ├── react-reviewer.md
│   ├── security-reviewer.md
│   ├── silent-failure-hunter.md
│   └── typescript-reviewer.md
└── custom-skills-todo/                      # Author these next (not present in affaan-m/ECC)
    ├── yolo-edge-cv/                        # YOLOv8/v11, BiLSTM temporal pipelines, ONNX/TensorRT, 8 GB VRAM
    ├── rtsp-multicam-fastapi/               # Multi-camera frame queues, backpressure, WebSocket binary/JSON streaming
    └── threejs-r3f-vite/                    # Standalone Three.js / React Three Fiber / WebGL perf & disposal
```

### Quick Placement Reference (Windows 11 PowerShell)
- **Skills globally:** copy contents of `my-antigravity-skills\skills\` → `%USERPROFILE%\.gemini\config\skills\`
- **Global plugin (rules + skills + agents):** clone `my-antigravity-skills\` → `%USERPROFILE%\.gemini\config\plugins\my-antigravity-skills\` and copy `workflows\` → `%USERPROFILE%\.gemini\config\workflows\`
- **Per-project (recommended when customizing rules per repo):** copy `rules\`, `skills\`, `workflows\`, and `agents\` → `<your-project>\.agents\` (no `hooks.json` required—zero runtime overhead).
