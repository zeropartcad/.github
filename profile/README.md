<p align="center">
  <img src="https://raw.githubusercontent.com/zeropartcad/zeropart-free/main/assets/banner.png" alt="ZeroPart — AI-Native Parametric B-Rep CAD" width="100%" />
</p>

<h2 align="center">ZeroPart — Building ZeroPart, an AI-native parametric CAD. Our ambition: send what AI invents to space. CAD</h2>

<p align="center">
  <em>Built Offline-First for Real Engineering. "The best part is no part."</em>
</p>

<p align="center">
  <a href="https://github.com/zeropartcad/zeropart-free"><img src="https://img.shields.io/badge/ZeroPart_Free-v4.0.9_GA-0ea5e9?style=for-the-badge" alt="ZeroPart Free" /></a>
  <a href="https://zeropart.dev"><img src="https://img.shields.io/badge/Website-zeropart.dev-111827?style=for-the-badge" alt="Website" /></a>
  <a href="https://zeropart.dev/benchmarks"><img src="https://img.shields.io/badge/Benchmarks-AI_CAD_Verification-059669?style=for-the-badge" alt="Benchmarks" /></a>
  <a href="https://zeropart.dev/tools"><img src="https://img.shields.io/badge/Tools-Calculators_%26_Generators-4f46e5?style=for-the-badge" alt="Tools" /></a>
  <a href="https://x.com/zeropartcad"><img src="https://img.shields.io/badge/X-@zeropartcad-000000?style=for-the-badge" alt="X" /></a>
</p>

---

### What We Build — ZeroPart v4.0.9 GA

**ZeroPart** pairs a native parametric B-Rep CAD kernel with a fail-closed Model Context Protocol (**MCP**) engine so AI coding agents design, inspect, and verify manufacturable mechanical and mechatronics assemblies directly on your local machine — with **`0%` AI token markup**.

- **SMLib 1.0.2 Parametric B-Rep Kernel** — Exact analytic solids, constrained 2D sketches, multi-file assemblies, live kinematics, and STEP/STL/DXF manufacturing outputs.
- **8-Agent Local MCP / CLI Terminal 2.0 / Native ACP** — First-class local integration for **Claude Code**, **Codex CLI**, **Antigravity CLI**, **OpenCode**, **Gemini CLI**, **Grok Build**, **Windsurf**, and **VS Code** using your existing agent accounts at **`0%` AI token markup**.
- **Converged `tet10` Structural & Thermal FEA** — Quadratic tetrahedral finite element analysis built directly into the desktop workflow for stress, displacement, and thermal verification.
- **Unified 4-Layer ECAD with Split 3D|2D Cross-Probe** — Co-design enclosures and 4-layer PCBs in one workspace with synchronized 3D mechanical and 2D schematic/board cross-probing.
- **Exact `export.plate_dxf` Manufacturing Output** — Verified flat-pattern and plate DXF export backed by a `< 0.01 mm²` area cross-check against the source B-Rep solid.
- **Offline-First & Permanent Data Non-Hostage Guarantee** — Runs locally with no cloud lock-in; your `.zeropart` and `.json` engineering files stay on your disk and remain permanently openable and editable for free.

---

### Official Repositories (10 Public Packages & Tools)

| Repository | License | Description |
| :--- | :---: | :--- |
| [`zeropartcad/zeropart-free`](https://github.com/zeropartcad/zeropart-free) | Free EULA | Official Windows x64 Free desktop installers, live captures, starter parametric CAD files, 20 copy-paste prompts & `server.json` |
| [`zeropartcad/ai-cad-benchmark`](https://github.com/zeropartcad/ai-cad-benchmark) | MIT | AI CAD Verification Benchmark: 10 graded L1–L7 tasks, B-Rep vs mesh rubric & zero-dependency Python DXF/STL geometry verifier |
| [`zeropartcad/cad-agent-skills`](https://github.com/zeropartcad/cad-agent-skills) | MIT | 6 engineering CAD `SKILL.md` modules (CNC DFM, flat-plate DXF, ISO fasteners, sheet metal, 3D printing, MCP loop) + `AGENTS.md` + Cursor rules |
| [`zeropartcad/cad-web-tools`](https://github.com/zeropartcad/cad-web-tools) | MIT | Zero-dependency, zero-copyleft ES2020 JS browser CAD toolkit (DXF viewer/area checker, STL volume/watertightness, ISO threads, CNC DFM) powering [zeropart.dev/tools](https://zeropart.dev/tools) |
| [`zeropartcad/cad-preflight`](https://github.com/zeropartcad/cad-preflight) | MIT | GitHub Action (`uses: zeropartcad/cad-preflight@v1`) & Python CLI verifying DXF closed loops/holes/area and STL watertightness on every PR |
| [`zeropartcad/zeropart-mcp-launcher`](https://github.com/zeropartcad/zeropart-mcp-launcher) | MIT | Lightweight `@zeropart/mcp` Node.js stdio launcher & MCP Registry `server.json` bridge for local `xl-mcp` |
| [`zeropartcad/cad-pr-viewer`](https://github.com/zeropartcad/cad-pr-viewer) | MIT | 100% local, zero-upload Chrome/Edge Manifest V3 extension previewing `.dxf`, `.stl`, and `.zeropart` CAD files inside GitHub PRs |
| [`zeropartcad/iso-fasteners-db`](https://github.com/zeropartcad/iso-fasteners-db) | MIT | Machine-readable mechanical standards JSON database + Python/JS helpers (ISO 261/273/4762 threads, bearings, NEMA motors, FPV stacks, extrusions) |
| [`zeropartcad/vscode-zeropart`](https://github.com/zeropartcad/vscode-zeropart) | MIT | VS Code, Cursor & Windsurf extension providing JSON Schema validation for `.zeropart`/`.zp.json`, CAD snippets & non-destructive `.mcp.json` setup |
| [`zeropartcad/scoop-bucket`](https://github.com/zeropartcad/scoop-bucket) | MIT | Official Windows Scoop bucket (`scoop bucket add zeropart https://github.com/zeropartcad/scoop-bucket`) |

---

### Engineering Resources & Machine-Readable Discovery

- **Guides & Workflows:** [zeropart.dev/guides](https://zeropart.dev/guides)
- **Engineering Calculators & Tools:** [zeropart.dev/tools](https://zeropart.dev/tools)
- **CAD Comparisons:** [zeropart.dev/vs](https://zeropart.dev/vs)
- **AI CAD Benchmarks:** [zeropart.dev/benchmarks](https://zeropart.dev/benchmarks)
- **MCP Server Manifest (`server.json`):** [zeropart.dev/server.json](https://zeropart.dev/server.json)
- **LLM Discovery Index (`llms.txt`):** [zeropart.dev/llms.txt](https://zeropart.dev/llms.txt)
- **Contact:** `hello@zeropart.dev` · `support@zeropart.dev` · `legal@zeropart.dev`
