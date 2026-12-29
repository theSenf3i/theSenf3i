<p align="right">
  <a href="./README.md"><strong>English</strong></a> |
  <a href="./README.pt-BR.md">Português (Brasil)</a>
</p>

# Arthur Pereira Costa

Computer Engineering student at UNASP in São Paulo (`theSenf3i`). I keep Python scripts, local AI tooling, and hardware-related projects here.

## Projects

- **[master-router](https://github.com/theSenf3i/master-router)** (Python, v2.1.0): maps 970 catalog items into a deterministic graph (950 nodes, 483 connections, 84 specialist agents) with PT-BR and EN lookup and 2-level context loading, plus an interactive [3D graph](https://thesenf3i.github.io/master-router/). Built so AI agents stop skipping local skills or loading whole manuals for simple tasks.
- **[AeroLAB](https://github.com/theSenf3i/AeroLAB)** (Python, Windows release v1.0.1): desktop wrapper around `google-colab-cli` with Compute Units and VRAM visibility, Hugging Face shortcuts, live logs, and a `--demo` flag.
- **[Patchbay-pro](https://github.com/theSenf3i/Patchbay-pro)** (TypeScript, MCP, Chrome extension): connects a logged-in `gemini.google.com` tab to local project files through a Side Panel IDE and local MCP server, with `/master-router` wiring and diff preview before writing to disk.
- **[arthec-site](https://github.com/theSenf3i/arthec-site)** (React 19, Vite 7, Tailwind CSS v4, Docker/Nginx): site and interactive technical briefing builder running at [arthec.shop](https://arthec.shop/).

<details>
<summary>Technical notes</summary>

- **master-router:** `route_lookup.py` reads `SKILL_GRAPH.json` and `CATALOGO_INDEX.json` locally with zero LLM calls during routing, following `composes_with`, `references`, and `supersedes` edges. Short `[card]` rules stay inline; `[full-read]` guides load on demand across Tiers 1, 2, and 3.
- **AeroLAB:** tracks Compute Units balance and burn rate (`CU/hr`), detects live GPU specs via `nvidia-smi`, watches `.colab-model.json` manifests inside `models/` over SSE, and stores the Hugging Face token locally with automatic log redaction.
- **Patchbay-pro:** exposes `route_skills` and `bundle_master_router` in the extension, via `--stdio`, and over `POST /mcp`, with a `Ctrl+Shift+M` shortcut inside Gemini Web.
- **arthec-site:** runs Nginx inside Docker as an unprivileged user (`UID 101`) on port `8080`, with base images pinned by `@sha256:` digest, `server_tokens off`, `GET`/`HEAD` only, security headers, and `Cache-Control: no-cache` on `/index.html`.

</details>

## Hardware

I have been opening up, diagnosing, rebuilding, and modifying desktop PCs and notebooks since 2020. That shapes how I debug software too: check root causes step by step and trust measured load behavior over assumptions.

<details>
<summary>Bench notes</summary>

- Rule out power, memory, storage, driver, and thermal causes one by one before replacing a part.
- Test temperatures under sustained load after cleaning or repasting, not just at idle.
- Check fan clearances, cable routing, basic BIOS settings, and post-assembly stability.
- Pick upgrades around actual bottlenecks (PSU headroom, board VRM/slots, physical clearance, and workload).

</details>

## Tools

I work directly with PC hardware, Python (CLIs, automation, graphs), Git/GitHub, MCP servers, and Docker/Nginx configs. For web and desktop UIs (TypeScript/React, Vite, Electron), I build with AI tools, review diffs, and test the real build before pushing.

---

`arthur.p.costa@mail.com` | [arthec.shop](https://arthec.shop/) | [LinkedIn](https://www.linkedin.com/in/arthec/)
