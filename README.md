<p align="right">
  <a href="./README.md"><strong>English</strong></a> |
  <a href="./README.pt-BR.md">Portugues (Brasil)</a>
</p>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Arthur Pereira Costa - Hardware Diagnostics, Python and Practical AI Tooling" src="./assets/banner-light.svg" width="100%">
</picture>

<br/><br/>

![Location](https://img.shields.io/badge/Location-Sao_Paulo%2C_BR-0f172a?style=flat-square)
![Core](https://img.shields.io/badge/Core-Hardware_%26_Python-334155?style=flat-square)
[![Interactive 3D Graph](https://img.shields.io/badge/3D_Graph-master--router-0284c7?style=flat-square)](https://thesenf3i.github.io/master-router/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-16a34a?style=flat-square)](https://www.linkedin.com/in/arthec/)

</div>

---

Computer Engineering student at UNASP (Sao Paulo, Brazil). Strongest on the hardware side, working with Python and practical AI tooling.

## Hardware & Technical Work

Hands-on experience since 2020 diagnosing, assembling, upgrading, and maintaining desktop PCs and notebooks. I focus on root-cause troubleshooting, thermal performance and cleaning, clean builds, and rational parts selection based on cost-benefit, turning vague symptoms into reliable machines.

<details>
<summary>Diagnostics, thermals and build workflow</summary>

- **Root-cause diagnosis:** isolate instability, power, storage, memory, or driver symptoms step by step instead of guessing and swapping parts blindly.
- **Thermal work and cleaning:** full dust removal, thermal paste replacement, airflow tuning, and temperature checks under load.
- **Clean assembly:** organized cable routing, secure mounting, BIOS configuration, and basic post-build stress checks.
- **Rational upgrades and parts selection:** match components to the actual workload and budget, avoiding bottlenecks and unnecessary spending.

</details>

## What I Build

- **AI tooling & agent workflows:** deterministic graph routing, MCP servers, and local developer tools designed to make LLMs less noisy and more reliable.
- **Python automation & CLIs:** lightweight scripts, tooling, and backend glue to solve real day-to-day bottlenecks.
- **Product delivery:** web and desktop applications specified, reviewed, tested, and shipped end to end.

## Featured Projects

Interactive highlight: explore the live 3D graph of [master-router at thesenf3i.github.io/master-router](https://thesenf3i.github.io/master-router/).

| Project | What it is | Stack / Format |
|---|---|---|
| [master-router](https://github.com/theSenf3i/master-router) | Deterministic graph router for AI skills and specialist agents (970 catalog items, PT-BR & EN, 2-level context loading, interactive [3D graph](https://thesenf3i.github.io/master-router/)) | Python, GitHub Pages, v2.1.0 |
| [AeroLAB](https://github.com/theSenf3i/AeroLAB) | Desktop control hub for Google Colab CLI with GPU/VRAM telemetry, Hugging Face integration, live logs, and demo mode | Python, Windows Release v1.0.1 |
| [Patchbay-pro](https://github.com/theSenf3i/Patchbay-pro) | Side Panel IDE and local MCP server for Gemini Web with native `/master-router` integration and diff preview before saving | TypeScript, MCP, Chrome Extension |
| [arthec-site](https://github.com/theSenf3i/arthec-site) | Institutional website and interactive technical briefing builder running in production at [arthec.shop](https://arthec.shop/) | React, Vite, Tailwind, Docker/Nginx |

<details>
<summary>Technical notes on each project</summary>

- **master-router:** deterministic lookup script over a structured graph (`SKILL_GRAPH.json`) with zero LLM calls during routing, separating compact inline `[card]` rules from on-demand `[full-read]` references. Includes an interactive 3D visualization hosted on GitHub Pages.
- **AeroLAB:** wraps Google Colab CLI workflows into a desktop hub focused on visibility: live GPU/VRAM readings, Hugging Face model handling, streaming logs, and a demo mode for inspecting the UI without an active session.
- **Patchbay-pro:** connects Gemini Web directly to local project workflows through a Side Panel IDE and local MCP server, adding `/master-router` lookup support and diff preview before writing files.
- **arthec-site:** static frontend delivered through Vite, React, and Tailwind CSS, containerized with Docker and served behind Nginx with security headers configured in production at `arthec.shop`.

</details>

## Technical Profile

- **Hands-on strength:** PC and notebook hardware diagnostics, assembly, maintenance, upgrades, thermal tuning, and parts consulting.
- **Primary programming language:** Python.
- **Tooling & concepts:** Git/GitHub, MCP (Model Context Protocol), deterministic routing graphs, CLI workflows, Docker/Nginx basics.
- **AI-assisted product stack:** TypeScript/React, Vite, Electron, and web styling delivered through specification, review, and verification. I do not pretend to write these stacks from scratch by hand.

<details>
<summary>How I separate hands-on mastery from AI-assisted stacks</summary>

Hardware work and Python scripting are what I troubleshoot and write directly. For frontend, TypeScript, Electron, and containerized web deliverables, I use AI tools as implementation leverage while keeping ownership of problem definition, technical constraints, review, diff checks, and real execution verification before shipping.

</details>

## Links

- LinkedIn: [linkedin.com/in/arthec](https://www.linkedin.com/in/arthec/)
- ARTHEC: [arthec.shop](https://arthec.shop/)
- Email: `arthur.p.costa@mail.com`
