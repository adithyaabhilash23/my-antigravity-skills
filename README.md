
# Windows

```powershell
git clone --depth 1 https://github.com/adithyaabhilash23/my-antigravity-skills.git .agents; Remove-Item -Recurse -Force .agents\.git
```

# Mac
```powershell
git clone --depth 1 https://github.com/adithyaabhilash23/my-antigravity-skills.git .agents && rm -rf .agents/.git
```

# my-antigravity-skills

Standalone, zero-dependency customization pack for **Google Antigravity IDE**, curated from `affaan-m/ECC` (v2.2.3) and adapted for:

- **AI / ML / CV:** Python, PyTorch, real-time computer vision, edge-AI (8 GB VRAM constraints)
- **Backend / Realtime:** FastAPI, WebSockets, Redis streams/queues, low-latency pipelines
- **Frontend:** React 18/19, TypeScript (strict), Vite, minimalist UI design & polish
- **OS / Shell:** Windows 11 (PowerShell 5.1 + cross-platform Python)

No `hooks.json` or Node runtime dependencies are included—zero background hook latency.

## Contents

| Folder | Count | Notes |
|---|---|---|
| `rules/` | 22 `.md` files | 7 `common-*.md` (`trigger: always_on`) + 15 language/framework files (`trigger: glob` with quoted comma-separated `globs:`) |
| `skills/` | 21 folders (26 files) | Adapted `SKILL.md` packs + kept `references/` (`re-render-optimization.md`, `type-design.md`, `type-level-testing.md`, `sources.md`) and `cloud-infrastructure-security.md` |
| `workflows/` | 10 `.md` files | Slash workflows adapted from ECC `commands/` (Claude-only paths and placeholders removed) |
| `agents/` | 10 `.md` files | `model: pro`, Antigravity Editor tool names (`view_file`, `write_to_file`, `replace_file_content`, `run_command`), no `color:` or `mcp__*` |
| `custom-skills-todo/` | 3 placeholders | Stack gaps to author next: `yolo-edge-cv`, `rtsp-multicam-fastapi`, `threejs-r3f-vite` |

## Installation (Windows 11 PowerShell)

Set `$repo` to the path where you cloned or copied this folder:

```powershell
$repo = "C:\Users\VICTUS\OneDrive\Desktop\ECC-main\my-antigravity-skills"
```

### 1. Global Install (Skills + Workflows)

Copies all 21 skills into `%USERPROFILE%\.gemini\config\skills\` and all 10 workflows into `%USERPROFILE%\.gemini\config\workflows\`:

```powershell
$globalSkills    = Join-Path $env:USERPROFILE ".gemini\config\skills"
$globalWorkflows = Join-Path $env:USERPROFILE ".gemini\config\workflows"

New-Item -ItemType Directory -Path $globalSkills, $globalWorkflows -Force | Out-Null
Copy-Item -Path "$repo\skills\*"    -Destination $globalSkills    -Recurse -Force
Copy-Item -Path "$repo\workflows\*" -Destination $globalWorkflows -Force
```

*(Optional — if you also want global plugin loading for rules and agents:)*

```powershell
$globalPlugin = Join-Path $env:USERPROFILE ".gemini\config\plugins\my-antigravity-skills"
New-Item -ItemType Directory -Path $globalPlugin -Force | Out-Null
Copy-Item -Path "$repo\plugin.json","$repo\rules","$repo\skills","$repo\agents" -Destination $globalPlugin -Recurse -Force
```

### 2. Per-Project Install (`<project>\.agents\`)

Recommended when you want to customize rules per repository:

```powershell
$project = "C:\path\to\your-project"
$agentsRoot = Join-Path $project ".agents"

New-Item -ItemType Directory -Path $agentsRoot -Force | Out-Null
Copy-Item -Path "$repo\rules","$repo\skills","$repo\workflows","$repo\agents" -Destination $agentsRoot -Recurse -Force
```

## Custom Skills To Author Next

See [`custom-skills-todo/`](./custom-skills-todo/) for placeholder notes on:
1. `yolo-edge-cv` — YOLOv8/v11, BiLSTM temporal pipelines, ONNX/TensorRT quantization, 8 GB RTX 4060 & Jetson constraints
2. `rtsp-multicam-fastapi` — Multi-camera RTSP ingest queues, backpressure, WebSocket binary/JSON streaming
3. `threejs-r3f-vite` — Standalone Three.js / React Three Fiber / WebGL performance and GPU resource disposal
