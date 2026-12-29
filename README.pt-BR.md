<p align="right">
  <a href="./README.md">English</a> |
  <a href="./README.pt-BR.md"><strong>Português (Brasil)</strong></a>
</p>

# Arthur Pereira Costa

Estudante de Engenharia de Computação no UNASP, em São Paulo (`theSenf3i`). Guardo aqui meus scripts em Python, ferramentas locais de IA e projetos ligados a hardware.

## Projetos

- **[master-router](https://github.com/theSenf3i/master-router)** (Python, v2.1.0): mapeia 970 itens em um grafo determinístico (950 nós, 483 conexões, 84 agentes especialistas) com busca em PT-BR e EN, leitura em 2 níveis e [grafo 3D](https://thesenf3i.github.io/master-router/). Feito para agentes de IA pararem de ignorar skills locais ou ler manuais inteiros em tarefas simples.
- **[AeroLAB](https://github.com/theSenf3i/AeroLAB)** (Python, release Windows v1.0.1): interface desktop sobre o `google-colab-cli` com saldo de Compute Units, uso de VRAM, atalhos para Hugging Face, logs ao vivo e modo `--demo`.
- **[Patchbay-pro](https://github.com/theSenf3i/Patchbay-pro)** (TypeScript, MCP, extensão Chrome): liga uma aba já logada do `gemini.google.com` aos arquivos locais via Side Panel IDE e servidor MCP local, com `/master-router` integrado e preview de diff antes de gravar no disco.
- **[arthec-site](https://github.com/theSenf3i/arthec-site)** (React 19, Vite 7, Tailwind CSS v4, Docker/Nginx): site e montador interativo de briefing técnico rodando em [arthec.shop](https://arthec.shop/).

<details>
<summary>Notas técnicas</summary>

- **master-router:** o `route_lookup.py` lê `SKILL_GRAPH.json` e `CATALOGO_INDEX.json` localmente sem chamadas de LLM no roteamento, seguindo arestas `composes_with`, `references` e `supersedes`. Regras curtas `[card]` ficam inline; guias `[full-read]` entram sob demanda nos Tiers 1, 2 e 3.
- **AeroLAB:** acompanha saldo e consumo de Compute Units (`CU/hr`), detecta a GPU via `nvidia-smi`, observa manifestos `.colab-model.json` em `models/` via SSE e guarda o token do Hugging Face localmente com mascaramento automático nos logs.
- **Patchbay-pro:** expõe `route_skills` e `bundle_master_router` na extensão, via `--stdio` e em `POST /mcp`, com atalho `Ctrl+Shift+M` no Gemini Web.
- **arthec-site:** roda Nginx em Docker como usuário não privilegiado (`UID 101`) na porta `8080`, com imagens base fixadas por digest `@sha256:`, `server_tokens off`, apenas `GET`/`HEAD`, headers de segurança e `Cache-Control: no-cache` em `/index.html`.

</details>

## Hardware

Desde 2020 eu abro, diagnostico, monto e modifico PCs desktop e notebooks. Esse hábito influencia como eu depuro software: testar uma hipótese de cada vez e confiar no comportamento medido sob carga real.

<details>
<summary>Anotações de bancada</summary>

- Isolar falhas de energia, memória, armazenamento, driver e temperatura antes de trocar qualquer peça.
- Checar temperatura sob carga contínua depois de limpeza ou troca de pasta térmica, não só em repouso.
- Verificar folga das ventoinhas, passagem de cabos, ajustes básicos de BIOS e estabilidade depois de montar.
- Escolher upgrade pelo gargalo real (folga de fonte, VRM e slots da placa-mãe, espaço físico e uso).

</details>

## Ferramentas

Trabalho direto com hardware de PC, Python (CLIs, automação e grafos), Git/GitHub, servidores MCP e configuração de Docker/Nginx. Em interfaces web e desktop (TypeScript/React, Vite, Electron), uso IA para acelerar a implementação, revisando diffs e testando o build real antes de subir.

---

`arthur.p.costa@mail.com` | [arthec.shop](https://arthec.shop/) | [LinkedIn](https://www.linkedin.com/in/arthec/)
