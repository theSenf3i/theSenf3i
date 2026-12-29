<p align="right">
  <a href="./README.md"><strong>English</strong></a> |
  <a href="./README.pt-BR.md">Português (Brasil)</a>
</p>

# Arthur Pereira Costa

Computer Engineering student at UNASP in São Paulo. I keep my Python scripts, local AI tooling, and hardware-related projects here.

## Projects

- **[master-router](https://github.com/theSenf3i/master-router)** (Python, v2.1.0): maps 970 items into a deterministic graph (950 nodes, 483 connections, and 84 specialist agents), with PT-BR and EN lookup, 2-level context loading, and a [3D graph](https://thesenf3i.github.io/master-router/). I built it because I got tired of AI agents ignoring local skills or reading whole manuals just to handle simple tasks.
- **[AeroLAB](https://github.com/theSenf3i/AeroLAB)** (Python, Windows release v1.0.1): desktop interface over `google-colab-cli` so I stop flying blind without seeing my Compute Units balance or VRAM usage. Includes Hugging Face shortcuts, live logs, and a `--demo` mode.
- **[Patchbay-pro](https://github.com/theSenf3i/Patchbay-pro)** (TypeScript, MCP, Chrome extension): connects a logged-in `gemini.google.com` tab to project files through a Side Panel IDE and local MCP server, with `/master-router` integrated and diff preview before anything touches disk.
- **[arthec-site](https://github.com/theSenf3i/arthec-site)** (React 19, Vite 7, Tailwind CSS v4, Docker/Nginx): site and interactive technical briefing builder running at [arthec.shop](https://arthec.shop/).

<details>
<summary>Technical notes</summary>

- **master-router:** `route_lookup.py` reads `SKILL_GRAPH.json` and `CATALOGO_INDEX.json` locally with no LLM call during routing, traversing `composes_with`, `references`, and `supersedes` edges. Short `[card]` rules stay inline; `[full-read]` guides load only on demand across Tiers 1, 2, and 3.
- **AeroLAB:** tracks Compute Units balance and burn rate (`CU/hr`), reads live GPU specs via `nvidia-smi`, watches `.colab-model.json` manifests inside `models/` over SSE, and stores the Hugging Face token locally while masking it in logs.
- **Patchbay-pro:** exposes `route_skills` and `bundle_master_router` in the extension, over `--stdio`, and at `POST /mcp`, with a `Ctrl+Shift+M` shortcut directly in Gemini Web.
- **arthec-site:** runs Nginx in Docker as an unprivileged user (`UID 101`) on port `8080`, with base images pinned by `@sha256:` digest, `server_tokens off`, `GET`/`HEAD` only, security headers, and `Cache-Control: no-cache` on `/index.html`.

</details>

## Hardware

Since 2020 I have been opening up, diagnosing, building, and modifying desktop PCs and notebooks.
## Tools

I love hardware and work with Python (CLIs, automation, and graphs) and MCP servers. I use AI to speed up developing my projects, but I always review diffs and properly test everything before pushing.

---

`arthur.p.costa@mail.com` | [arthec.shop](https://arthec.shop/) | [LinkedIn](https://www.linkedin.com/in/arthec/)
