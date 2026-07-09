# Instalados na Máquina

Inventário do que já está disponível localmente, para não reinstalar nem duplicar ao começar um projeto novo. Verificado em 2026-07-09 (`command -v`, `npm list -g`, `brew list`, `pip3 list`, `~/.claude/plugins`, `~/.claude/skills`).

## Runtimes e CLIs de sistema

| Ferramenta | Versão |
|---|---|
| Node.js | v24.14.1 |
| npm / npx | 11.11.0 |
| Git | 2.50.1 (Apple Git-155) |
| Python | 3.14.4 (`/Library/Frameworks/Python.framework`) |
| pip | 26.0.1 |
| GitHub CLI (`gh`) | 2.95.0 |
| Homebrew | 6.0.9 |
| Claude Code (`claude`) | 2.1.206 |
| Vercel CLI | 54.7.1 |
| Ruby | 2.6.10 (sistema, do macOS) |
| jq | 1.7.1 |
| curl | 8.7.1 |

Não encontrados: `bun`, `deno`, `docker`, `rustc`/`cargo`, `go`, `psql`, `terraform`, `aws`, `gcloud`.

## Claude Code — plugins e skills instalados

| Nome | Escopo | Versão | No guia de recursos |
|---|---|---|---|
| `frontend-design` | usuário (global) | — | [Skills — Design & UI/UX](guia-de-recursos.md#skills--design--uiux) |
| `hooked-ux` | usuário (global, via `~/.agents/skills`) | — | [Skills — Design & UI/UX](guia-de-recursos.md#skills--design--uiux) |
| `find-skills` | usuário (global, via `~/.agents/skills`) | — | [Skills — Engenharia & Processo de Desenvolvimento](guia-de-recursos.md#skills--engenharia--processo-de-desenvolvimento) |
| `oracle` | usuário (global, via `~/.agents/skills`) | — | — (é este próprio repositório) |
| `ui-ux-pro-max` | projeto `Harmon IA` apenas | 2.5.0 | [Skills — Design & UI/UX](guia-de-recursos.md#skills--design--uiux) |
| `vercel` | usuário (global) | 0.44.0 | — (não está nos 39 links pesquisados) |
| `ponytail` | usuário (global) | 4.7.0 | — (não está nos 39 links pesquisados) |

## Pacotes npm globais

| Pacote | Versão | No guia de recursos |
|---|---|---|
| `@playwright/cli` | 0.1.14 | [Playwright](guia-de-recursos.md#dev-tools--bibliotecas-de-ui) |
| `agent-browser` | 0.31.1 | [agent-browser](guia-de-recursos.md#mcp-servers--automação-de-navegador) |
| `uipro-cli` | 2.2.3 | CLI do [ui-ux-pro-max-skill](guia-de-recursos.md#skills--design--uiux) |
| `vercel` | 54.7.1 | — |
| `@higgsfield/cli` | 0.1.40 | — (fora do guia) |
| `create-video` | 4.0.475 | — (fora do guia) |

## Python (pip, ambiente padrão)

`lxml`, `Markdown`, `pillow`, `pypdf`, `python-docx` — biblioteca de manipulação de documentos/imagens, nada relacionado aos recursos pesquisados.

## Homebrew

Majoritariamente bibliotecas transitivas (cairo, ffmpeg, freetype, openssl, x264/x265 etc.) instaladas como dependência de outra coisa — não representam ferramentas escolhidas diretamente. Únicas formulae de uso direto: `gh`, `ripgrep`, `gnupg`, `jq` (via cask nenhuma).
