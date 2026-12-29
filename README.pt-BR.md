<p align="right">
  <a href="./README.md">English</a> |
  <a href="./README.pt-BR.md"><strong>Portugues (Brasil)</strong></a>
</p>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="./assets/banner-light.svg">
  <img alt="Arthur Pereira Costa - Diagnostico de Hardware, Python e Ferramentas de IA" src="./assets/banner-light.svg" width="100%">
</picture>

<br/><br/>

![Local](https://img.shields.io/badge/Local-Sao_Paulo%2C_BR-0f172a?style=flat-square)
![Base](https://img.shields.io/badge/Base-Hardware_%26_Python-334155?style=flat-square)
[![Grafo 3D](https://img.shields.io/badge/Grafo_3D-master--router-0284c7?style=flat-square)](https://thesenf3i.github.io/master-router/)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Conectar-16a34a?style=flat-square)](https://www.linkedin.com/in/arthec/)

</div>

---

Estudante de Engenharia de Computacao no UNASP (Sao Paulo, Brasil). Meu ponto mais forte e hardware, junto com Python e ferramentas praticas de IA.

## Hardware & Pratica Tecnica

Experiencia pratica desde 2020 diagnosticando, montando, atualizando e dando manutencao em PCs desktop e notebooks. Foco em achar a causa raiz do problema, controle termico e limpeza, montagem limpa e escolha racional de pecas pelo melhor custo-beneficio, transformando sintoma vago em maquina estavel.

<details>
<summary>Diagnostico, termica e fluxo de montagem</summary>

- **Diagnostico por causa raiz:** isolar passo a passo falhas de instabilidade, energia, armazenamento, memoria ou driver em vez de sair trocando peca no chute.
- **Termica e limpeza:** higienizacao interna completa, troca de pasta termica, revisao de fluxo de ar e checagem de temperatura sob carga.
- **Montagem limpa:** organizacao de cabos, fixacao correta, ajustes basicos de BIOS e validacao pos-montagem.
- **Upgrades e escolha de pecas:** dimensionar componentes de acordo com o uso real e o orcamento, evitando gargalo e gasto desnecessario.

</details>

## O que eu construo

- **Ferramentas de IA e fluxos de agentes:** roteamento deterministico em grafo, servidores MCP e utilitarios locais para deixar a IA mais direta e confiavel.
- **Python e automacao:** scripts, CLIs e ferramentas leves para resolver gargalos reais do dia a dia.
- **Entrega de produto:** aplicacoes web e desktop especificadas, revisadas, testadas e colocadas no ar.

## Projetos em Destaque

Destaque interativo: navegue pelo grafo 3D ao vivo do [master-router em thesenf3i.github.io/master-router](https://thesenf3i.github.io/master-router/).

| Projeto | O que e | Stack / Formato |
|---|---|---|
| [master-router](https://github.com/theSenf3i/master-router) | Roteador deterministico em grafo para skills e agentes de IA (970 itens, PT-BR e EN, leitura em 2 niveis e [grafo 3D interativo](https://thesenf3i.github.io/master-router/)) | Python, GitHub Pages, v2.1.0 |
| [AeroLAB](https://github.com/theSenf3i/AeroLAB) | Hub desktop para Google Colab CLI com telemetria GPU/VRAM, integracao Hugging Face, logs ao vivo e modo demo | Python, Release Windows v1.0.1 |
| [Patchbay-pro](https://github.com/theSenf3i/Patchbay-pro) | Side Panel IDE e servidor MCP local para Gemini Web com integracao nativa ao `/master-router` e preview de diff antes de salvar | TypeScript, MCP, Extensao Chrome |
| [arthec-site](https://github.com/theSenf3i/arthec-site) | Site institucional e montador de briefing tecnico em producao em [arthec.shop](https://arthec.shop/) | React, Vite, Tailwind, Docker/Nginx |

<details>
<summary>Notas tecnicas de cada projeto</summary>

- **master-router:** script deterministico sobre um grafo estruturado (`SKILL_GRAPH.json`) sem gastar chamada de LLM no roteamento, separando regras curtas `[card]` inline de referencias completas `[full-read]` sob demanda. Inclui visualizacao 3D interativa publicada no GitHub Pages.
- **AeroLAB:** transforma o fluxo do Google Colab CLI em um hub desktop com visibilidade real: leitura de GPU/VRAM, integracao com Hugging Face, logs ao vivo e modo demo para testar a interface sem sessao ativa.
- **Patchbay-pro:** conecta o Gemini Web ao fluxo local de projeto via Side Panel IDE e servidor MCP local, com suporte nativo ao `/master-router` e preview de diff antes de gravar arquivos.
- **arthec-site:** frontend em Vite, React e Tailwind CSS, empacotado com Docker e servido via Nginx com headers de seguranca configurados em producao em `arthec.shop`.

</details>

## Perfil Tecnico

- **Ponto forte na pratica:** diagnostico, montagem, manutencao, upgrades, controle termico e consultoria de hardware para PCs e notebooks.
- **Linguagem principal:** Python.
- **Ferramentas e conceitos:** Git/GitHub, MCP (Model Context Protocol), grafos de roteamento, CLI, nocoes de Docker/Nginx.
- **Stack de produto com apoio de IA:** TypeScript/React, Vite, Electron e web entregues via especificacao, revisao e verificacao, sem fingir que domino essas linguagens na mao.

<details>
<summary>Como separo dominio pratico de stacks com apoio de IA</summary>

Hardware e scripts em Python sao o que eu diagnostico e escrevo diretamente. Em entregas de frontend, TypeScript, Electron e containerizacao web, uso IA como apoio de implementacao, mantendo o controle sobre especificacao, restricoes tecnicas, revisao de diff e verificacao real antes de publicar.

</details>

## Links

- LinkedIn: [linkedin.com/in/arthec](https://www.linkedin.com/in/arthec/)
- ARTHEC: [arthec.shop](https://arthec.shop/)
- Email: `arthur.p.costa@mail.com`
