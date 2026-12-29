<p align="right">
  <a href="./README.md">English</a> |
  <a href="./README.pt-BR.md"><strong>Português (Brasil)</strong></a>
</p>

# Arthur Pereira Costa

Estudante de Engenharia de Computação no UNASP, em São Paulo. Guardo aqui meus scripts em Python, ferramentas locais de IA e projetos ligados a hardware.

## Projetos

- **[master-router](https://github.com/theSenf3i/master-router)** (Python, v2.1.0): mapeia 970 itens em um grafo determinístico (950 nós, 483 conexões e 84 agentes especialistas), com busca em PT-BR e EN, leitura em 2 níveis e [grafo 3D](https://thesenf3i.github.io/master-router/). Fiz porque cansei de ver agente de IA ignorando skill local ou lendo manual inteiro para resolver coisa simples.
- **[AeroLAB](https://github.com/theSenf3i/AeroLAB)** (Python, release Windows v1.0.1): interface desktop em cima do `google-colab-cli` para não rodar no escuro, sem ver saldo de Compute Units nem uso de VRAM. Traz atalhos para Hugging Face, logs ao vivo e modo `--demo`.
- **[Patchbay-pro](https://github.com/theSenf3i/Patchbay-pro)** (TypeScript, MCP, extensão Chrome): liga uma aba já logada do `gemini.google.com` aos arquivos do projeto via Side Panel IDE e servidor MCP local, com `/master-router` integrado e preview de diff antes de mexer no disco.
- **[arthec-site](https://github.com/theSenf3i/arthec-site)** (React 19, Vite 7, Tailwind CSS v4, Docker/Nginx): site e montador interativo de briefing técnico rodando em [arthec.shop](https://arthec.shop/).

<details>
<summary>Notas técnicas</summary>

- **master-router:** o `route_lookup.py` lê `SKILL_GRAPH.json` e `CATALOGO_INDEX.json` localmente sem chamar LLM no roteamento, percorrendo arestas `composes_with`, `references` e `supersedes`. Regras curtas `[card]` entram inline; guias `[full-read]` só carregam sob demanda nos Tiers 1, 2 e 3.
- **AeroLAB:** acompanha saldo e taxa de consumo de Compute Units (`CU/hr`), lê a GPU real via `nvidia-smi`, monitora manifestos `.colab-model.json` em `models/` via SSE e guarda o token do Hugging Face localmente, mascarando o valor nos logs.
- **Patchbay-pro:** expõe `route_skills` e `bundle_master_router` na extensão, via `--stdio` e em `POST /mcp`, com atalho `Ctrl+Shift+M` direto no Gemini Web.
- **arthec-site:** roda Nginx em Docker como usuário não privilegiado (`UID 101`) na porta `8080`, com imagens base fixadas por digest `@sha256:`, `server_tokens off`, só `GET`/`HEAD`, headers de segurança e `Cache-Control: no-cache` em `/index.html`.

</details>

## Hardware

Desde 2020 eu abro, diagnostico, monto e modifico PCs desktop e notebooks. Esse hábito vai direto para como eu depuro software: testar uma hipótese por vez e confiar no que apareceu medido na prática.

<details>
<summary>Anotações de bancada</summary>

- **Falhas intermitentes e sem vídeo (no-POST):** leio códigos POST, rastreio travamentos via `WHEA` (`WHEA_UNCORRECTABLE_ERROR`), rodo `MemTest86` e `OCCT` para separar defeito de módulo ou do controlador de memória (IMC), olho queda de tensão sob carga e checo saúde real de NVMe (atributos SMART, controladora e throttling de NAND) antes de condenar placa-mãe ou CPU.
- **Temperatura e energia sob carga:** acompanho no HWiNFO64 o hotspot, o delta entre núcleos, o clock efetivo vs. nominal e as flags de limitação por `PROCHOT`, VRM e `PL1`/`PL2`. Quando precisa abrir, reviso pressão de contato no die/IHS e espessura/assentamento dos thermal pads no VRM e na VRAM.
- **BIOS, memória e tensão:** faço atualização e recuperação de BIOS/UEFI, acerto de perfis XMP/EXPO, undervolt e limites de potência (PBO e curvas tensão-frequência) testados até segurar carga real sem travar.
- **Driver, latência e boot:** caço gargalo de `DPC latency`, conflito de driver e erro em tabela ACPI, recupero bootloader UEFI/GPT corrompido e deixo o sistema limpo, sem serviço sobrando em segundo plano.

</details>

## Ferramentas

Amo hardware, trabalho com Python (CLIs, automação e grafos) e servidores MCP. Uso IA para acelerar o desenvolvimento dos meus projetos, mas sempre reviso, testo e coloco à prova antes de subir qualquer coisa.

---

`arthur.p.costa@mail.com` | [arthec.shop](https://arthec.shop/) | [LinkedIn](https://www.linkedin.com/in/arthec/)
