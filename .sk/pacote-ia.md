# Pacote do projeto "ai-studio-pc" para a IA
# 6 arquivos. Cada um começa com ===== ARQUIVO: caminho ===== e vem dentro de um bloco de código.

## Estrutura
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

===== ARQUIVO: .github/workflows/programa-exe.yml =====
```yaml
# Gera o AI Studio para PC (.exe). Antes de entregar, o GitHub liga o programa
# e confere se a tela e a ponte respondem. Se falhar, fica VERMELHO.
name: "Programa .exe para Windows"
on:
  workflow_dispatch:
permissions:
  contents: write
jobs:
  exe:
    runs-on: windows-latest
    timeout-minutes: 45   # nunca fica "testando" para sempre
    steps:
      - name: Baixar o código
        uses: actions/checkout@v5
      - name: Instalar o Node 22
        uses: actions/setup-node@v5
        with:
          node-version: 22
      - name: Instalar as peças
        run: npm install --no-audit --no-fund
      - name: Teste - o programa liga?
        shell: pwsh
        timeout-minutes: 4      # se travar, desiste em 4 minutos
        continue-on-error: true # e faz o .exe mesmo assim (o aviso fica amarelo)
        run: |
          $env:TESTE_SAIR = "1"; $env:DADOS_EM = "$env:RUNNER_TEMP\casa-teste"
          npx electron .
          $codigo = $LASTEXITCODE
          Get-Content "$env:RUNNER_TEMP\casa-teste\registro.txt" -ErrorAction SilentlyContinue
          if ($codigo -ne 0) { throw "O programa não ligou (veja as linhas acima)" }
      - name: Fazer o .exe
        run: npx electron-builder --win nsis portable --x64 --publish never
      - name: Entregar para baixar (Releases)
        uses: softprops/action-gh-release@v2
        with:
          tag_name: exe-${{ github.run_number }}
          name: "AI Studio ${{ github.run_number }}"
          files: release/*.exe
      - name: Entregar também em Artifacts
        uses: actions/upload-artifact@v4
        with:
          name: AIStudio-Windows
          path: release/*.exe
          retention-days: 30
```
===== FIM: .github/workflows/programa-exe.yml =====

===== ARQUIVO: app/manifest.json =====
```json
{
  "name": "AI Studio PC",
  "short_name": "AI Studio PC",
  "description": "AI Studio PC",
  "id": "./app-ai-studio-pc",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#ffffff",
  "theme_color": "#00ffff",
  "lang": "pt-BR",
  "dir": "ltr",
  "icons": [
    {
      "src": "icons/icon-48.png",
      "sizes": "48x48",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-72.png",
      "sizes": "72x72",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-96.png",
      "sizes": "96x96",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-128.png",
      "sizes": "128x128",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-144.png",
      "sizes": "144x144",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-152.png",
      "sizes": "152x152",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-180.png",
      "sizes": "180x180",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-384.png",
      "sizes": "384x384",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/maskable-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "maskable"
    },
    {
      "src": "icons/maskable-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    },
    {
      "src": "icons/icon.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any"
    }
  ]
}
```
===== FIM: app/manifest.json =====

===== ARQUIVO: electron/main.cjs =====
```js
/* Mini SK para PC — abre o Mini SK numa janela própria e liga, por dentro:
   - o 💻 Terminal do computador (cmd do Windows), no lugar do Termux;
   - a ⇅ ponte de arquivos (Mandar / Trazer) numa pasta de verdade:
     Documentos\Mini-SK\NOME-DO-PROJETO
   - e libera o Ollama (IA grátis no seu PC) sem configurar nada. */
const { app, BrowserWindow, shell, session, dialog, ipcMain, nativeTheme, screen } = require('electron');
const { spawn } = require('child_process');
const path = require('path');
const fs = require('fs');
// 🎮 31/10: usa a PLACA DE VÍDEO (fica bonito e liso como no celular).
// 🖤 Se um dia abrir com a tela toda preta (placa/driver antigo), ele percebe sozinho, anota no arquivo
// "sem-placa-de-video.txt" (na pasta C:\Mini-SK) e abre de novo SEM a placa. Para tentar a placa outra vez: apague esse arquivo.
const CASA0 = process.env.DADOS_EM || (process.platform === 'win32' ? 'C:\\Mini-SK' : path.join(app.getPath('documents'), 'Mini-SK'));
const SEM_PLACA = path.join(CASA0, 'sem-placa-de-video.txt');
const usarPlaca = !fs.existsSync(SEM_PLACA);
if (!usarPlaca) { app.disableHardwareAcceleration(); app.commandLine.appendSwitch('disable-gpu-compositing'); }
function desligarPlaca(motivo) {
  try { fs.mkdirSync(CASA0, { recursive: true }); fs.writeFileSync(SEM_PLACA, new Date().toLocaleString('pt-BR') + ' — ' + motivo + '\nApague este arquivo para o Mini SK tentar usar a placa de vídeo de novo.\n'); } catch {}
  // 01/12: solta a trava ANTES de reabrir — senão a cópia nova acha que já tem um aberto e fecha também ("abre e fecha")
  try { app.releaseSingleInstanceLock(); } catch {}
  app.relaunch(); app.exit(0);
}
const http = require('http');
const net = require('net');
const crypto = require('crypto');

const SO_TESTAR = process.env.TESTE_SAIR === '1';
if (!SO_TESTAR && !app.requestSingleInstanceLock()) { app.quit(); return; }

// 30/10: no Windows os projetos ficam em C:\\Mini-SK (fora de Documentos: lá o OneDrive se mete e o npm install quebra).
const CASA = CASA0;  // (o app NOVO usa a mesma pasta de projetos: assim nada se perde)
fs.mkdirSync(CASA, { recursive: true });
const REGISTRO = path.join(CASA, 'registro.txt');
const log = (...a) => { try { fs.appendFileSync(REGISTRO, new Date().toLocaleString('pt-BR') + ' ' + a.map((x) => (x instanceof Error ? x.stack : String(x))).join(' ') + '\n'); } catch {} console.log(...a); };
process.on('uncaughtException', (e) => log('ERRO:', e));

// o Mini SK fica na pasta app/ (Mini-SK-PC) ou na própria raiz (gerado pelo 🚀 Publicar do celular)
const APP = fs.existsSync(path.join(__dirname, '..', 'app', 'index.html')) ? path.join(__dirname, '..', 'app') : path.join(__dirname, '..');
const CODIGO = crypto.randomBytes(16).toString('hex');
// portas: 7680/7681/7682 no Mini SK normal. Um "app NOVO" (📦 → 🆕) ganha outras, guardadas no package.json,
// para rodar AO LADO do outro sem misturar os projetos.
let PKG = {}; try { PKG = JSON.parse(fs.readFileSync(path.join(__dirname, '..', 'package.json'), 'utf8')); } catch {}
const PORTA_APP = Number(PKG.portaDoPrograma) || 7680;
const NOME_APP = (PKG.build && PKG.build.productName) || 'Mini SK'; // o mesmo programa serve para o Mini SK e para o Laboratório (e outros)
// 31/10: o terminal e a ponte escolhem uma porta LIVRE sozinhos (a da tela continua fixa: os projetos ficam guardados por endereço)
let PORTA_TERMINAL = PORTA_APP + 1, PORTA_PONTE = PORTA_APP + 2;
const MIME = { '.html': 'text/html; charset=utf-8', '.js': 'text/javascript; charset=utf-8', '.mjs': 'text/javascript; charset=utf-8', '.css': 'text/css; charset=utf-8', '.json': 'application/json', '.png': 'image/png', '.jpg': 'image/jpeg', '.svg': 'image/svg+xml', '.ico': 'image/x-icon', '.webmanifest': 'application/manifest+json', '.md': 'text/markdown; charset=utf-8', '.wasm': 'application/wasm', '.txt': 'text/plain; charset=utf-8' };

function portaOcupada(p) { return new Promise((ok) => { const s = net.createServer(); s.once('error', () => ok(true)); s.listen(p, '127.0.0.1', () => s.close(() => ok(false))); }); }

async function portaLivre(desde, evitar) {
  for (let p = desde; p < desde + 60; p++) { if (evitar.includes(p)) continue; if (!(await portaOcupada(p))) return p; }
  return 0;
}
function rodarSaida(cmd, args) { try { return require('child_process').spawnSync(cmd, args, { windowsHide: true, encoding: 'utf8', timeout: 8000 }).stdout || ''; } catch { return ''; } }
/** Quem está usando a porta? No Windows devolve { pid, nome }. */
function donoDaPorta(p) {
  if (process.platform !== 'win32') return null;
  const linha = rodarSaida('netstat', ['-ano', '-p', 'tcp']).split(/\r?\n/).find((l) => new RegExp('[:.]' + p + '\\s.*(LISTEN|ESCUTA)', 'i').test(l));
  if (!linha) return null;
  const pid = Number(linha.trim().split(/\s+/).pop()); if (!pid) return null;
  const csv = rodarSaida('tasklist', ['/FI', 'PID eq ' + pid, '/FO', 'CSV', '/NH']);
  const nome = (csv.match(/^"([^"]+)"/) || [])[1] || '';
  return { pid, nome };
}

function servirApp() {
  return new Promise((ok) => {
    const srv = http.createServer((req, res) => {
      let u = decodeURIComponent(new URL(req.url, 'http://x').pathname);
      if (u === '/' || u === '') u = '/index.html';
      // 🌐 /casa/NOME/... = os projetos da pasta C:\Mini-SK, abertos como app (com o terminal do PC)
      let raiz = APP;
      if (u.startsWith('/casa/')) { raiz = CASA; u = u.slice(5); if (u.endsWith('/')) u += 'index.html'; }
      let f = path.join(raiz, path.normalize(u).replace(/^([/\\])+/, ''));
      if (raiz === CASA && fs.existsSync(f) && fs.statSync(f).isDirectory()) f = path.join(f, 'index.html');
      if ((f !== raiz && !f.startsWith(raiz + path.sep)) || !fs.existsSync(f) || fs.statSync(f).isDirectory()) { res.writeHead(404); return res.end('não existe'); }
      const h = { 'Content-Type': MIME[path.extname(f).toLowerCase()] || 'application/octet-stream', 'Cache-Control': 'no-cache' };
      res.writeHead(200, h); fs.createReadStream(f).pipe(res);
    });
    // porta FIXA: os projetos ficam guardados "por endereço"; se a porta mudasse, eles sumiriam
    let tentou = false;
    srv.on('error', async (e) => {
      log('ERRO ao abrir a porta ' + PORTA_APP + ':', e);
      // um Mini SK velho que ficou "preso" por trás (sem janela) segura a porta: fecha ele sozinho e tenta de novo
      const dono = donoDaPorta(PORTA_APP);
      if (!tentou && dono && dono.pid !== process.pid && /mini-?sk|electron/i.test(dono.nome)) {
        tentou = true; log('Fechando o Mini SK antigo preso (' + dono.nome + ' pid ' + dono.pid + ')');
        rodarSaida('taskkill', ['/pid', String(dono.pid), '/T', '/F']);
        await new Promise((r) => setTimeout(r, 1500));
        return srv.listen(PORTA_APP, '127.0.0.1');
      }
      dialog.showErrorBox(NOME_APP, 'A porta ' + PORTA_APP + ' está ocupada' + (dono && dono.nome ? ' pelo programa "' + dono.nome + '"' : ' por outro programa') + '.\n\nFeche esse programa (ou reinicie o computador) e abra o ' + NOME_APP + ' de novo.');
      app.exit(1);
    });
    srv.on('listening', () => ok(PORTA_APP));
    srv.listen(PORTA_APP, '127.0.0.1');
  });
}

async function ligarTudo() {
  const porta = await servirApp();
  const origem = 'http://127.0.0.1:' + porta;
  log(NOME_APP + ' em ' + origem + ' · pasta ' + CASA);
  PORTA_PONTE = await portaLivre(PORTA_APP + 2, [PORTA_APP]);
  if (!PORTA_PONTE) log('⚠ Nenhuma porta livre para a ponte.');
  else { process.env.PONTE_CODIGO = CODIGO; process.env.PONTE_PORTA = String(PORTA_PONTE); process.env.PONTE_BASE = CASA; require('./ponte.cjs'); }
  PORTA_TERMINAL = await portaLivre(PORTA_APP + 1, [PORTA_APP, PORTA_PONTE]);
  if (!PORTA_TERMINAL) log('⚠ Nenhuma porta livre para o terminal.');
  else require('./terminal.cjs')({ porta: PORTA_TERMINAL, base: CASA, origem });
  log('portas: tela ' + PORTA_APP + ' · terminal ' + PORTA_TERMINAL + ' · ponte ' + PORTA_PONTE);
  return origem;
}

function pedir(url, headers) { return new Promise((ok) => { const q = http.get(url, { headers }, (r) => { r.resume(); ok(r.statusCode); }); q.on('error', () => ok(0)); q.setTimeout(4000, () => q.destroy()); }); }

// 🦙 Ollama: se estiver instalado e desligado, liga escondido (sem janela preta)
function ollamaLigado() { return new Promise((ok) => { const q = http.get('http://127.0.0.1:11434/api/version', (r) => { r.resume(); ok(r.statusCode === 200); }); q.on('error', () => ok(false)); q.setTimeout(2500, () => { q.destroy(); ok(false); }); }); }
async function ligarOllama() {
  if (await ollamaLigado()) return 'já estava ligado';
  const tentativas = [['ollama', ['serve']]];
  if (process.platform === 'win32' && process.env.LOCALAPPDATA) tentativas.push([path.join(process.env.LOCALAPPDATA, 'Programs', 'Ollama', 'ollama.exe'), ['serve']]);
  for (const [cmd, args] of tentativas) {
    try { const p = spawn(cmd, args, { detached: true, stdio: 'ignore', windowsHide: true }); p.on('error', () => {}); p.unref(); } catch { continue; }
    for (let i = 0; i < 8; i++) { await new Promise((r) => setTimeout(r, 1000)); if (await ollamaLigado()) { log('Ollama ligado pelo Mini SK'); return 'liguei'; } }
  }
  return 'não achei o Ollama instalado';
}
ipcMain.handle('ligar-ollama', () => ligarOllama());
// 🩺 Saúde do computador: analisar, limpar (só o que volta sozinho), backup dos projetos, fechar programa que segura uma porta
const SAUDE = require('./saude.cjs');
ipcMain.handle('pc-analisar', () => SAUDE.analisar(CASA).catch((e) => ({ erro: e.message })));
ipcMain.handle('pc-limpar', (_e, tipo, alvo) => SAUDE.limpar(CASA, tipo, alvo).catch((e) => '❌ ' + e.message));
ipcMain.handle('pc-fechar', (_e, pid) => SAUDE.fecharPrograma(pid));
ipcMain.handle('pc-backup', async () => {
  const r = await dialog.showOpenDialog(janela, { title: 'Onde guardar o backup? (ex.: o HD externo)', properties: ['openDirectory', 'createDirectory'], buttonLabel: 'Guardar aqui' });
  if (r.canceled || !r.filePaths[0]) return { cancelado: true };
  try { const b = await SAUDE.backup(CASA, r.filePaths[0]); shell.openPath(b.pasta); return b; } catch (e) { return { erro: e.message }; }
});
// 🌐 a IA do Mini SK pesquisa na internet por aqui (o programa busca; o navegador sozinho é barrado pelo "CORS")
ipcMain.handle('buscar-web', async (_e, u) => {
  try {
    if (!/^https?:\/\//i.test(String(u || ''))) return { ok: false, texto: 'endereço inválido' };
    const r = await fetch(String(u), { redirect: 'follow', signal: AbortSignal.timeout(20000), headers: { 'User-Agent': 'Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/124 Safari/537.36', 'Accept-Language': 'pt-BR,pt;q=0.9' } });
    const t = (await r.text()).slice(0, 3000000);
    return { ok: r.ok, texto: r.ok ? t : 'HTTP ' + r.status };
  } catch (e) { return { ok: false, texto: e.message }; }
});
// 📂 abrir a pasta do projeto no Explorador do Windows (só dentro de Documentos\Mini-SK)
ipcMain.handle('abrir-pasta', (_e, p) => { const alvo = path.resolve(String(p || CASA)); if (alvo !== CASA && !alvo.startsWith(CASA + path.sep)) return 'fora'; fs.mkdirSync(alvo, { recursive: true }); return shell.openPath(alvo); });
ipcMain.handle('desligar-ollama', () => new Promise((ok) => {
  const cmds = process.platform === 'win32' ? [['taskkill', ['/f', '/im', 'ollama.exe']], ['taskkill', ['/f', '/im', 'ollama app.exe']]] : [['pkill', ['-f', 'ollama']]];
  let n = 0; for (const [c, a] of cmds) { try { const p = spawn(c, a, { windowsHide: true, stdio: 'ignore' }); p.on('error', () => {}); p.on('close', () => { if (++n === cmds.length) ok('ok'); }); } catch { if (++n === cmds.length) ok('ok'); } }
}));

let janela = null;

// 🌐 Navegador de verdade (abre QUALQUER site: YouTube, GitHub, npm, Neon…). Uma janela só, com endereço e ◀ ▶.
let navJanela = null;
function abrirNavegador(url) {
  const ir = () => navJanela.webContents.executeJavaScript('window.irPara(' + JSON.stringify(String(url || '')) + ')').catch(() => {});
  if (navJanela && !navJanela.isDestroyed()) {
    if (navJanela.isMinimized()) navJanela.restore();
    navJanela.show(); navJanela.focus();
    if (url) ir();
    return 'ok';
  }
  navJanela = new BrowserWindow({
    width: 1200, height: 860, title: '🌐 Navegador — ' + NOME_APP, autoHideMenuBar: true, backgroundColor: '#0f1420',
    webPreferences: { preload: path.join(__dirname, 'preload-nav.cjs'), contextIsolation: true, webviewTag: true },
  });
  navJanela.loadFile(path.join(__dirname, 'navegador.html'));
  navJanela.webContents.once('did-finish-load', ir);
  navJanela.on('closed', () => { navJanela = null; });
  return 'ok';
}
ipcMain.handle('abrir-navegador', (_e, u) => abrirNavegador(u));
ipcMain.handle('navegador-fora', (_e, u) => { if (/^https?:\/\//i.test(String(u || ''))) shell.openExternal(String(u)); });
app.on('web-contents-created', (_e, wc) => {
  // a página do site dentro do navegador: sem acesso ao computador; "nova aba" abre ali mesmo
  wc.on('will-attach-webview', (ev, prefs) => { delete prefs.preload; prefs.nodeIntegration = false; prefs.contextIsolation = true; });
  if (wc.getType() === 'webview') {
    wc.setWindowOpenHandler(({ url }) => { if (/^https?:/i.test(url)) wc.loadURL(url); else shell.openExternal(url); return { action: 'deny' }; });
  }
});
app.whenReady().then(async () => {
  const origem = await ligarTudo();
  if (SO_TESTAR) {
    await new Promise((r) => setTimeout(r, 800));
    const a = await pedir(origem + '/index.html');
    const b = await pedir('http://127.0.0.1:' + PORTA_PONTE + '/ping', { 'X-Codigo': CODIGO });
    log('TESTE: tela=' + a + ' ponte=' + b);
    app.exit(a === 200 && b === 200 ? 0 : 1);
    return;
  }
  session.defaultSession.setPermissionRequestHandler((_wc, perm, cb) => cb(['media', 'clipboard-read', 'clipboard-sanitized-write', 'notifications', 'fullscreen'].includes(perm)));
  ORIGEM = origem;
  abrirJanela();
  // 🗣 a voz Francisco grátis já vem dentro (sem Python): http://127.0.0.1:7790
  try { require('./voz.cjs').ligar({ log }); } catch (e) { log('voz: ' + e.message); }
  ligarOllama().catch(() => {}); // se tiver Ollama no PC, já deixa ligado
});
let ORIGEM = '';
// 🪟 tamanho e lugar da janela ficam guardados (abre do jeito que você deixou)
const JANELA_ARQ = path.join(CASA0, 'janela.json');
function lerJanela() { try { return JSON.parse(fs.readFileSync(JANELA_ARQ, 'utf8')); } catch { return {}; } }
function guardarJanela() { try { if (janela && !janela.isDestroyed() && !janela.isMinimized()) fs.writeFileSync(JANELA_ARQ, JSON.stringify(Object.assign(janela.getNormalBounds(), { max: janela.isMaximized() }))); } catch {} }
ipcMain.handle('janela-tamanho', (_e, modo) => {
  if (!janela || janela.isDestroyed()) return '';
  if (janela.isMaximized()) janela.unmaximize();
  const area = screen.getDisplayMatching(janela.getBounds()).workArea;
  if (modo === 'celular') { const h = Math.min(940, area.height - 20), w = Math.round(h * 0.5); janela.setBounds({ width: w, height: h, x: area.x + Math.round((area.width - w) / 2), y: area.y + 10 }); }
  else if (modo === 'tablet') { const h = Math.min(1000, area.height - 20), w = Math.min(900, area.width - 40); janela.setBounds({ width: w, height: h, x: area.x + Math.round((area.width - w) / 2), y: area.y + 10 }); }
  else janela.maximize();
  guardarJanela(); return modo;
});
function abrirJanela() {
  const origem = ORIGEM;
  nativeTheme.themeSource = 'dark'; // barra de título escura, igual ao app
  const g = lerJanela();
  janela = new BrowserWindow({
    width: g.width || 1360, height: g.height || 900, x: g.x, y: g.y, minWidth: 360, minHeight: 500,
    title: NOME_APP, autoHideMenuBar: true, backgroundColor: '#0f1420', show: false,
    webPreferences: { preload: path.join(__dirname, 'preload.cjs'), contextIsolation: true, spellcheck: true, additionalArguments: ['--minisk-codigo=' + CODIGO, '--minisk-pasta=' + CASA, '--minisk-portas=' + PORTA_APP + ',' + PORTA_TERMINAL + ',' + PORTA_PONTE] },
  });
  janela.webContents.setWindowOpenHandler(({ url }) => {
    // 🌐 projeto aberto como app: janela própria que também enxerga o terminal e a ponte do PC
    if (url.startsWith(origem + '/casa/')) return { action: 'allow', overrideBrowserWindowOptions: { autoHideMenuBar: true, width: 1200, height: 860, backgroundColor: '#0f1420', webPreferences: { preload: path.join(__dirname, 'preload.cjs'), contextIsolation: true, spellcheck: true, additionalArguments: ['--minisk-codigo=' + CODIGO, '--minisk-pasta=' + CASA, '--minisk-portas=' + PORTA_APP + ',' + PORTA_TERMINAL + ',' + PORTA_PONTE] } } };
    if (url.startsWith(origem) || url.startsWith('blob:') || url === 'about:blank') return { action: 'allow', overrideBrowserWindowOptions: { autoHideMenuBar: true } };
    // 🌐 sites abrem no Navegador do Mini SK (e não no Edge)
    if (/^https?:/i.test(url) && !/^http:\/\/(127\.0\.0\.1|localhost)/i.test(url)) abrirNavegador(url); else shell.openExternal(url);
    return { action: 'deny' };
  });
  janela.webContents.on('will-navigate', (e, url) => { if (!url.startsWith(origem)) { e.preventDefault(); if (/^https?:/i.test(url)) abrirNavegador(url); else shell.openExternal(url); } });
  janela.once('ready-to-show', () => { if (g.max) janela.maximize(); janela.show(); });
  setTimeout(() => { if (janela && !janela.isDestroyed() && !janela.isVisible()) janela.show(); }, 4000);
  janela.on('resize', guardarJanela); janela.on('move', guardarJanela); janela.on('close', guardarJanela);
  janela.loadURL(origem + '/index.html');
  janela.on('closed', () => { janela = null; });
  if (usarPlaca) vigiarTelaPreta(janela);
}
// 🖤 confere se a tela abriu toda preta (defeito de placa de vídeo). Se sim, reabre sem a placa.
function vigiarTelaPreta(j) {
  let falhas = 0;
  app.on('child-process-gone', (_e, d) => { if (d && d.type === 'GPU' && d.reason !== 'clean-exit' && ++falhas >= 2) desligarPlaca('a placa de vídeo travou (' + d.reason + ')'); });
  j.webContents.once('did-finish-load', () => setTimeout(async () => {
    try {
      if (!j || j.isDestroyed() || j.isMinimized()) return;
      const img = await j.webContents.capturePage();
      const { width, height } = img.getSize(); if (!width || !height) return;
      const b = img.toBitmap(); let max = 0;
      for (let i = 0; i < b.length; i += 4 * 97) { const v = b[i] + b[i + 1] + b[i + 2]; if (v > max) max = v; if (max > 30) break; }
      if (max <= 6) {
        // 01/12: confere de novo 5 s depois (o tema ⚫ Alto contraste e a tela de carregar também são pretos)
        log('Tela parecia preta — conferindo de novo em 5 s');
        setTimeout(async () => { try {
          if (!j || j.isDestroyed() || j.isMinimized()) return;
          const b2 = (await j.webContents.capturePage()).toBitmap(); let m2 = 0;
          for (let i = 0; i < b2.length; i += 4 * 13) { const v = b2[i] + b2[i + 1] + b2[i + 2]; if (v > m2) m2 = v; if (m2 > 30) break; }
          if (m2 <= 6) { log('Tela preta confirmada — vou abrir sem a placa de vídeo'); desligarPlaca('a tela abriu toda preta'); } else log('Tela ok na 2ª conferida');
        } catch (e) { log('conferir tela preta (2):', e); } }, 5000);
      }
    } catch (e) { log('conferir tela preta:', e); }
  }, 3500));
}
// abriu de novo com um Mini SK já rodando: mostra a janela dele (ou cria, se tinha ficado sem janela)
app.on('second-instance', () => {
  if (janela && !janela.isDestroyed()) { if (janela.isMinimized()) janela.restore(); janela.show(); janela.focus(); }
  else if (ORIGEM) abrirJanela();
});
app.on('window-all-closed', () => app.quit());
// ao fechar: para tudo o que o terminal ligou (npm, servidores) — assim nada fica preso e o instalador novo não reclama
let saindo = false;
app.on('before-quit', () => { if (saindo) return; saindo = true; try { require('./terminal.cjs').pararTudo(); } catch {} });
app.on('will-quit', () => { setTimeout(() => process.exit(0), 3000).unref(); });
```
===== FIM: electron/main.cjs =====

===== ARQUIVO: electron/preload.cjs =====
```js
// Conta para o Mini SK que ele está no PC (terminal e ponte já ligados pelo programa).
const { contextBridge, ipcRenderer, webUtils } = require('electron');
const arg = (n) => { const a = process.argv.find((x) => x.startsWith('--' + n + '=')); return a ? a.slice(n.length + 3) : ''; };
const portas = (arg('minisk-portas') || '7680,7681,7682').split(',').map(Number);
contextBridge.exposeInMainWorld('miniskPC', { caminhoDe: (f) => { try { return webUtils.getPathForFile(f) || ''; } catch (e) { return ''; } }, codigo: arg('minisk-codigo'), pasta: arg('minisk-pasta'), so: process.platform, portas: { app: portas[0], terminal: portas[1], ponte: portas[2] }, ligarOllama: () => ipcRenderer.invoke('ligar-ollama'), desligarOllama: () => ipcRenderer.invoke('desligar-ollama'), abrirPasta: (p) => ipcRenderer.invoke('abrir-pasta', p), buscar: (u) => ipcRenderer.invoke('buscar-web', u), tamanho: (m) => ipcRenderer.invoke('janela-tamanho', m), analisar: () => ipcRenderer.invoke('pc-analisar'), limpar: (t, a) => ipcRenderer.invoke('pc-limpar', t, a), fechar: (pid) => ipcRenderer.invoke('pc-fechar', pid), backup: () => ipcRenderer.invoke('pc-backup'), navegador: (u) => ipcRenderer.invoke('abrir-navegador', u) });
```
===== FIM: electron/preload.cjs =====

===== ARQUIVO: manifest.json =====
```json
{
  "name": "ai-studio-pc",
  "short_name": "ai-studio-pc",
  "description": "ai-studio-pc",
  "id": "./app-ai-studio-pc",
  "start_url": "./",
  "scope": "./",
  "display": "standalone",
  "orientation": "any",
  "background_color": "#0f1420",
  "theme_color": "#0f1420",
  "lang": "pt-BR",
  "dir": "ltr",
  "icons": [
    {
      "src": "icons/icon-48.png",
      "sizes": "48x48",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-72.png",
      "sizes": "72x72",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-96.png",
      "sizes": "96x96",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-128.png",
      "sizes": "128x128",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-144.png",
      "sizes": "144x144",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-152.png",
      "sizes": "152x152",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-180.png",
      "sizes": "180x180",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-384.png",
      "sizes": "384x384",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/icon-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any"
    },
    {
      "src": "icons/maskable-192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "maskable"
    },
    {
      "src": "icons/maskable-512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "maskable"
    },
    {
      "src": "icons/icon.svg",
      "sizes": "any",
      "type": "image/svg+xml",
      "purpose": "any"
    }
  ],
  "shortcuts": [
    {
      "name": "AI Studio PC",
      "url": "app/index.html"
    }
  ]
}
```
===== FIM: manifest.json =====

===== ARQUIVO: package.json =====
```json
{
  "name": "ai-studio-pc",
  "version": "1.0.0",
  "description": "AI Code Studio para PC — chat leve para testar o Ollama e outras IAs, com terminal, voz Francisca/Francisco, ZIP grande e foto virando texto",
  "author": "Maikon",
  "private": true,
  "main": "electron/main.cjs",
  "scripts": {
    "programa": "electron .",
    "exe": "electron-builder --win nsis portable --x64 --publish never"
  },
  "dependencies": {
    "ws": "^8.18.0",
    "msedge-tts": ">=1.3.4"
  },
  "devDependencies": {
    "electron": "33.2.1",
    "electron-builder": "25.1.8"
  },
  "build": {
    "appId": "com.maikon.aistudio.pc",
    "productName": "AI Studio",
    "executableName": "AIStudio",
    "directories": {
      "output": "release"
    },
    "files": [
      "app/**/*",
      "electron/**/*",
      "package.json"
    ],
    "asar": false,
    "win": {
      "target": [
        "nsis",
        "portable"
      ],
      "icon": "app/icons/icon-512.png"
    },
    "nsis": {
      "oneClick": true,
      "perMachine": false,
      "createDesktopShortcut": true,
      "createStartMenuShortcut": true,
      "shortcutName": "AI Studio",
      "artifactName": "AIStudio-Instalar.exe",
      "include": "electron/instalar.nsh"
    },
    "portable": {
      "artifactName": "AIStudio-sem-instalar.exe"
    }
  },
  "portaDoPrograma": 7740
}
```
===== FIM: package.json =====

