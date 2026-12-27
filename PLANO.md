# Plano do projeto: ai-studio-pc

_Gerado pelo Mini SK em 27/12/2026, 08:46:23_

## Resumo

- Arquivos: **97** (2.5 MB)
- Tipo: projeto Node com 1 package.json
- Arquivos por tipo: JavaScript 43, PNG 30, JSON 4, SVG 4, Python 4, HTML 3, Markdown 3, ICO 2, YAML 1, Batch 1, Shell 1, NSH 1
- Dependências diferentes: **4** (2 obrigatórias, 2 só para montar)
- Restos da Replit: nenhum

## 📦 ai-studio-pc — `package.json`

- Arquivo principal: `electron/main.cjs`

**Comandos (scripts):**

| Comando | O que faz | Executa |
|---|---|---|
| `programa` | — | `electron .` |
| `exe` | — | `electron-builder --win nsis portable --x64 --publish never` |

**Dependências (o app precisa) — 2:**

| Pacote | Versão | Pra que serve | Tipo |
|---|---|---|---|
| `ws` | ^8.18.0 | Conexão em tempo real (WebSocket) | 🗄 Servidor |
| `msedge-tts` | >=1.3.4 | (sem descrição — toque no nome para ver no npm) | ❔ |

**Dependências de montagem (dev) — 2:**

| Pacote | Versão | Pra que serve | Tipo |
|---|---|---|---|
| `electron` | 33.2.1 | Executável de computador (janela própria) | 💻 EXE |
| `electron-builder` | 25.1.8 | Gera o .exe do Electron | 💻 EXE |

## Arquivos importantes (6) — mandar estes para a IA

- `.github/workflows/programa-exe.yml`
- `app/manifest.json`
- `electron/main.cjs`
- `electron/preload.cjs`
- `manifest.json`
- `package.json`

## Estrutura completa (97 arquivos)

```
├── .github/
│   └── workflows/
│       └── programa-exe.yml
├── .sk/
│   └── hub.json
├── app/
│   ├── icons/
│   │   ├── apple-touch-icon.png
│   │   ├── icon-128.png
│   │   ├── icon-144.png
│   │   ├── icon-152.png
│   │   ├── icon-16.png
│   │   ├── icon-180.png
│   │   ├── icon-192.png
│   │   ├── icon-32.png
│   │   ├── icon-384.png
│   │   ├── icon-48.png
│   │   ├── icon-512.png
│   │   ├── icon-72.png
│   │   ├── icon-96.png
│   │   ├── icon.svg
│   │   ├── maskable-192.png
│   │   ├── maskable-512.png
│   │   └── maskable.svg
│   ├── js/
│   │   ├── ais-tudo.js
│   │   ├── baixar-seguro.js
│   │   ├── celular-firme.js
│   │   ├── conversa-celular.js
│   │   ├── economico.js
│   │   ├── editor-projeto.js
│   │   ├── ferramentas-extras.js
│   │   ├── github-projeto.js
│   │   ├── juridico-motor.js
│   │   ├── kits-terminal.js
│   │   ├── md-vivo.js
│   │   ├── modo-juridico.js
│   │   ├── pacotes.js
│   │   ├── partes-juntar.js
│   │   ├── pc-acoes.js
│   │   ├── pc-extras.js
│   │   ├── ponte-pai.js
│   │   ├── previa-viva.js
│   │   ├── receitas-guardar.js
│   │   ├── receitas-leitor.js
│   │   ├── receitas-prontas.js
│   │   ├── receitas.js
│   │   ├── repo-ais.js
│   │   ├── rodar-projeto.js
│   │   ├── saldo-comum.js
│   │   ├── sk-repo.js
│   │   ├── tela-compacta.js
│   │   ├── terminal-chat.js
│   │   ├── terminal-claro.js
│   │   ├── voz-ais.js
│   │   ├── voz-conversa.js
│   │   └── zip-indice.js
│   ├── kits/
│   │   ├── juntar.py
│   │   ├── organizar.py
│   │   ├── servir.py
│   │   ├── verificar.bat
│   │   ├── verificar.sh
│   │   └── voz-francisco.py
│   ├── lib/
│   │   ├── jszip.min.js
│   │   └── segredos.js
│   ├── favicon.ico
│   ├── index.html
│   ├── manifest.json
│   └── service-worker.js
├── electron/
│   ├── instalar.nsh
│   ├── main.cjs
│   ├── navegador.html
│   ├── ponte.cjs
│   ├── preload-nav.cjs
│   ├── preload.cjs
│   ├── saude.cjs
│   ├── terminal.cjs
│   └── voz.cjs
├── icons/
│   ├── apple-touch-icon.png
│   ├── icon-128.png
│   ├── icon-144.png
│   ├── icon-152.png
│   ├── icon-16.png
│   ├── icon-180.png
│   ├── icon-192.png
│   ├── icon-32.png
│   ├── icon-384.png
│   ├── icon-48.png
│   ├── icon-512.png
│   ├── icon-72.png
│   ├── icon-96.png
│   ├── icon.svg
│   ├── maskable-192.png
│   ├── maskable-512.png
│   └── maskable.svg
├── favicon.ico
├── index.html
├── LEIA-ME.md
├── manifest.json
├── package.json
├── PLANO.md
├── RECEITA.md
└── service-worker.js
```
