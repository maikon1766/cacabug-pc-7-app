# 📋 Plano do projeto: cacabug-pc (7)

_Gerado em 27/12/2026, 14:38:43 — sem IA, lendo os arquivos._

## 📊 Visão geral
| Item | Valor |
|---|---|
| Arquivos | 209 |
| Linhas | 15.640 |
| Telas/páginas | 5 |
| Rotas do backend | 7 |
| Chamadas do app | 12 |
| Tabelas do banco | 0 |
| Variáveis de ambiente | 14 |

**Linguagens:** JavaScript (144), Imagem (32), Python (6), HTML (5), Markdown (5), Outros (4), Imagem SVG (4), JSON (3), Ícone (2), YAML (1), CSS (1), Batch (Windows) (1), Shell (1)

## 💡 O que fazer (em ordem)
1. 🧹 Tirar a Replit de 52 arquivo(s) (🏗️ Preparar → Fazer tudo)
2. 🔌 O app chama 4 endereço(s) que o backend deste projeto NÃO tem — veja "O que falta no backend"
3. 🔐 Criar um .env.example com: AI_INTEGRATIONS_GEMINI_API_KEY, AI_INTEGRATIONS_GEMINI_BASE_URL, BASE_PATH, DADOS_EM, DATABASE_URL, DATAJUD_KEY, GITHUB_STEP_SUMMARY, LOCALAPPDATA, PONTE_BASE, PONTE_CODIGO, PONTE_PORTA, PORT… (os valores você coloca no servidor, nunca no código)

## 🚀 Por onde começa
- `app/ferramentas/ai-studio/index.html`
- `app/ferramentas/um-por-um/index.html`
- `app/index.html`
- `index.html`

## ⌨️ Comandos (package.json)
| Pasta | Comando | O que roda |
|---|---|---|
| . | `npm run programa` | `electron .` |
| . | `npm run exe` | `electron-builder --win nsis portable --x64 --publish never` |

## 📱 Telas e páginas
| Endereço | Arquivo |
|---|---|
| `app/ferramentas/ai-studio/index.html` | app/ferramentas/ai-studio/index.html |
| `app/ferramentas/um-por-um/index.html` | app/ferramentas/um-por-um/index.html |
| `app/index.html` | app/index.html |
| `electron/navegador.html` | electron/navegador.html |
| `index.html` | index.html |

## 🖥️ Rotas do backend
| Método | Rota | Arquivo |
|---|---|---|
| GET | `/api/x` | app/ferramentas/mapa-rotas.js |
| USE | `/api/x` | app/ferramentas/porteiro.js |
| GET | `/api/ementas` | app/ferramentas/raiox-projetos.js |
| POST | `/api/ementas` | app/ferramentas/raiox-projetos.js |
| POST | `/api/documentos` | app/ferramentas/raiox-projetos.js |
| POST | `/api/importar` | app/ferramentas/raiox-projetos.js |
| POST | `/api/ai/stream` | app/ferramentas/raiox-projetos.js |

## 📡 O que o app pede ao servidor
| Método | Endereço | Onde |
|---|---|---|
| POST | `/models/${encodeURIComponent(c.modelo)}:generateContent` | app/ferramentas/cirurgiao.js |
| POST | `/messages` | app/ferramentas/cirurgiao.js |
| POST | `/chat/completions` | app/ferramentas/cirurgiao.js |
| GET | `/api/data` | app/ferramentas/corretor-auto.js |
| POST | `/api/documentos` | app/ferramentas/raiox-projetos.js |
| GET | `/api/ementas/${id}` | app/ferramentas/raiox-projetos.js |
| POST | `/api/export/docx` | app/ferramentas/raiox-projetos.js |
| POST | `/api/ai/stream` | app/ferramentas/raiox-projetos.js |
| GET | `/proxy/ia` | app/ferramentas/um-por-um.js |
| GET | `/pc/verificar` | app/ferramentas/um-por-um.js |
| POST | `/pc/preparar-exe` | app/ferramentas/um-por-um.js |
| GET | `/api/` | electron/faxina.cjs |

## 🔌 O que falta no backend
O app chama estes endereços, mas **nenhuma rota deste projeto responde**. Ou o backend ficou na Replit, ou está em outro projeto. Para recriar, cada linha vira uma rota:

| Método | Endereço | Quem chama |
|---|---|---|
| GET | `/api/data` | app/ferramentas/corretor-auto.js |
| GET | `/api/ementas/${id}` | app/ferramentas/raiox-projetos.js |
| POST | `/api/export/docx` | app/ferramentas/raiox-projetos.js |
| GET | `/api/` | electron/faxina.cjs |

## 💤 Rotas que o app não usa
- GET `/api/x` — app/ferramentas/mapa-rotas.js
- GET `/api/ementas` — app/ferramentas/raiox-projetos.js
- POST `/api/ementas` — app/ferramentas/raiox-projetos.js
- POST `/api/importar` — app/ferramentas/raiox-projetos.js

## 🗄️ Banco de dados
_Nenhuma tabela encontrada._

## 🔐 Variáveis de ambiente (configurar no servidor)
- `AI_INTEGRATIONS_GEMINI_API_KEY`
- `AI_INTEGRATIONS_GEMINI_BASE_URL`
- `BASE_PATH`
- `DADOS_EM`
- `DATABASE_URL`
- `DATAJUD_KEY`
- `GITHUB_STEP_SUMMARY`
- `LOCALAPPDATA`
- `PONTE_BASE`
- `PONTE_CODIGO`
- `PONTE_PORTA`
- `PORT`
- `REPL_ID`
- `TESTE_SAIR`

_Só os nomes. Os valores (chaves, senhas) nunca vão no código nem no GitHub._

## 🤖 IA usada
- generativelanguage.googleapis.com
- api.groq.com
- openrouter.ai
- api.openai.com
- api.anthropic.com

## 🌐 Serviços de fora que ele acessa
- api-publica.datajud.cnj.jus.br
- api.allorigins.win
- api.anthropic.com
- api.codetabs.com
- api.deepseek.com
- api.exemplo.com
- api.github.com
- api.groq.com
- api.mistral.ai
- api.openai.com
- api.perplexity.ai
- api.together.xyz
- api.x.ai
- bejewelled-bienenstitch-3f78dd.netlify.app
- bucolic-babka-4c12ea.netlify.app
- cdn.jsdelivr.net
- cdn.tailwindcss.com
- cdnjs.cloudflare.com
- claude.ai
- codeload.github.com
- cors-anywhere.herokuapp.com
- corsproxy.io
- cvv.org.br
- esm.sh
- expo.dev
- fonts.googleapis.com
- fonts.gstatic.com
- generativelanguage.googleapis.com
- git-scm.com
- github.com
- hilarious-profiterole-c0c785.netlify.app
- iridescent-speculoos-1db22c.netlify.app
- jorgecaldeira62-gif.github.io
- jsonp.afeld.me
- laboratorio-html.local
- maikonadvogadomg-alt.github.io
- monica.im
- nodejs.org
- ollama.com
- openapi.monica.im
- openrouter.ai
- phenomenal-caramel-18cdfe.netlify.app
- pypi.org
- raw.github.com
- raw.githubusercontent.com
- registry.npmjs.org
- stuartk.com
- stuk.github.io
- thingproxy.freeboard.io
- u.expo.dev
- unpkg.com
- www.calculojuridico.com.br
- www.d-project.com
- www.denso-wave.com
- www.npmjs.com
- www.opensource.org
- www.stf.jus.br
- www.stj.jus.br
- www.tjmg.jus.br

## 📦 Peças principais (dependências)
`msedge-tts` · `pg` · `ws`

## 🧹 Arquivos com coisa da Replit
- app/ferramentas/ai-studio/js/ferramentas-extras.js
- app/ferramentas/ai-studio/js/kits-terminal.js
- app/ferramentas/ai-studio/js/receitas-prontas.js
- app/ferramentas/ai-studio/js/rodar-projeto.js
- app/ferramentas/ai-studio/js/sk-repo.js
- app/ferramentas/ai-studio/kits/organizar.py
- app/ferramentas/ai-studio/kits/servir.py
- app/ferramentas/analisador-projeto.js
- app/ferramentas/analisador-universal.js
- app/ferramentas/banco-neon.js
- app/ferramentas/catalogador.js
- app/ferramentas/cirurgiao.js
- app/ferramentas/colecionador-comandos.js
- app/ferramentas/comparador-versoes.js
- app/ferramentas/corretor-auto.js
- app/ferramentas/debug-visual.js
- app/ferramentas/faxina-sk.js
- app/ferramentas/gerador-relatorio.js
- app/ferramentas/laboratorio-html.js
- app/ferramentas/limpa-projeto.js
- app/ferramentas/mapeador.js
- app/ferramentas/montar.py
- app/ferramentas/oficina-v4.js
- app/ferramentas/porteiro.js
- app/ferramentas/preparador.js
- app/ferramentas/procurar.js
- app/ferramentas/projeto-lab.js
- app/ferramentas/raio-x-pasta.js
- app/ferramentas/raiox-pacotes.js
- app/ferramentas/raiox-projetos.js
- app/ferramentas/raiox-zip.js
- app/ferramentas/raiox.js
- app/ferramentas/restaurador.js
- app/ferramentas/sk-mapa.js
- app/ferramentas/testar-ia.js
- app/ferramentas/tsx-para-html.js
- app/ferramentas/um-por-um.js
- app/ferramentas/validador-api.js
- app/js/30-projeto.js
- app/js/46-limpo.js
- app/js/47-abrir-github.js
- app/js/60-comparar.js
- app/js/80-terminal.js
- app/js/99-app.js
- app/js/lib/chat-oficial.js
- app/js/lib/expo-core.js
- app/js/lib/kits-embutidos.js
- app/js/lib/plano-core.js
- app/js/lib/sk-repo.js
- app/service-worker.js
- electron/main.cjs
- service-worker.js

## 🔁 Roteiro para recriar fora da Replit
1. Importar o projeto no Mini SK e tocar em 🏗️ Preparar → ✅ Fazer tudo (tira a Replit, cria os arquivos que faltam).
2. Backend: escolher onde ele vai ficar ligado (Render/Railway grátis) — ou pedir à IA para transformar as rotas em funções do Netlify/Vercel, usando a tabela "O que falta no backend".
3. Variáveis: cadastrar 14 variável(is) no servidor (lista acima).
4. Testar a prévia; se der erro, 🤖 Mandar os erros para a IA.
5. App: 📲 Instalável (PWA), 📦 APK ou 🖥️ Desktop (.exe) pelo 🏗️ Preparar.

## 🌳 Árvore de arquivos
```
├─ 📁 .github/
│  └─ 📁 workflows/
│     └─ programa-exe.yml
├─ 📁 app/
│  ├─ 📁 css/
│  │  └─ app.css
│  ├─ 📁 ferramentas/
│  │  ├─ 📁 ai-studio/
│  │  │  ├─ 📁 icons/
│  │  │  │  ├─ icon-192.png
│  │  │  │  └─ icon-512.png
│  │  │  ├─ 📁 js/
│  │  │  │  ├─ ais-tudo.js
│  │  │  │  ├─ baixar-seguro.js
│  │  │  │  ├─ celular-firme.js
│  │  │  │  ├─ conversa-celular.js
│  │  │  │  ├─ economico.js
│  │  │  │  ├─ editor-projeto.js
│  │  │  │  ├─ ferramentas-extras.js
│  │  │  │  ├─ github-projeto.js
│  │  │  │  ├─ isolado.js
│  │  │  │  ├─ juridico-motor.js
│  │  │  │  ├─ kits-terminal.js
│  │  │  │  ├─ md-vivo.js
│  │  │  │  ├─ modo-juridico.js
│  │  │  │  ├─ montar-app.js
│  │  │  │  ├─ pacotes.js
│  │  │  │  ├─ partes-juntar.js
│  │  │  │  ├─ pc-acoes.js
│  │  │  │  ├─ pc-extras.js
│  │  │  │  ├─ ponte-pai.js
│  │  │  │  ├─ previa-viva.js
│  │  │  │  ├─ receitas-guardar.js
│  │  │  │  ├─ receitas-leitor.js
│  │  │  │  ├─ receitas-prontas.js
│  │  │  │  ├─ receitas.js
│  │  │  │  ├─ repo-ais.js
│  │  │  │  ├─ rodar-projeto.js
│  │  │  │  ├─ saldo-comum.js
│  │  │  │  ├─ sk-repo.js
│  │  │  │  ├─ tela-compacta.js
│  │  │  │  ├─ terminal-chat.js
│  │  │  │  ├─ terminal-claro.js
│  │  │  │  ├─ voz-ais.js
│  │  │  │  ├─ voz-conversa.js
│  │  │  │  └─ zip-indice.js
│  │  │  ├─ 📁 kits/
│  │  │  │  ├─ juntar.py
│  │  │  │  ├─ organizar.py
│  │  │  │  ├─ servir.py
│  │  │  │  ├─ verificar.bat
│  │  │  │  ├─ verificar.sh
│  │  │  │  └─ voz-francisco.py
│  │  │  ├─ 📁 lib/
│  │  │  │  ├─ jszip.min.js
│  │  │  │  └─ segredos.js
│  │  │  └─ index.html
│  │  ├─ 📁 kits/
│  │  │  └─ voz-francisco.py
│  │  ├─ 📁 lib/
│  │  │  └─ jszip.min.js
│  │  ├─ 📁 um-por-um/
│  │  │  └─ index.html
│  │  ├─ analisador-corretor.js
│  │  ├─ analisador-projeto.js
│  │  ├─ analisador-universal.js
│  │  ├─ backup-pc.js
│  │  ├─ banco-neon.js
│  │  ├─ caca-sql.js
│  │  ├─ catalogador.js
│  │  ├─ cesta-ideias.js
│  │  ├─ chaves.js
│  │  ├─ cirurgiao-juridico.js
│  │  ├─ cirurgiao.js
│  │  ├─ colador-links.js
│  │  ├─ colecionador-comandos.js
│  │  ├─ colecionador-receitas.js
│  │  ├─ comparador-versoes.js
│  │  ├─ conversor-imagem.js
│  │  ├─ corretor-auto.js
│  │  ├─ dashboard-projeto.js
│  │  ├─ debug-visual.js
│  │  ├─ dependencias.js
│  │  ├─ desembrulhar.js
│  │  ├─ destravar-html.js
│  │  ├─ dissecador.js
│  │  ├─ dividir-juntar.js
│  │  ├─ extrator-regras.js
│  │  ├─ faxina-sk.js
│  │  ├─ gerador-eas.js
│  │  ├─ gerador-relatorio.js
│  │  ├─ gerar-apk-eas.js
│  │  ├─ iara-mapeador.js
│  │  ├─ imagem.js
│  │  ├─ juntador-plus.js
│  │  ├─ juntar-mds.js
│  │  ├─ laboratorio-html.js
│  │  ├─ leitor-backup.js
│  │  ├─ leitor-md.js
│  │  ├─ leitor.js
│  │  ├─ limpa-projeto.js
│  │  ├─ mapa-rotas.js
│  │  ├─ mapeador.js
│  │  ├─ markdown.js
│  │  ├─ medidor-imagem.js
│  │  ├─ meu-caminho.js
│  │  ├─ monta-projeto.js
│  │  ├─ montador-universal.js
│  │  ├─ montador.js
│  │  ├─ montar.py
│  │  ├─ oficina-v4.js
│  │  ├─ ordem.txt
│  │  ├─ playground.js
│  │  ├─ porteiro.js
│  │  ├─ preparador.js
│  │  ├─ preparar-prints.js
│  │  ├─ procurar.js
│  │  ├─ projeto-lab.js
│  │  ├─ pwa-builder.js
│  │  ├─ pwa.js
│  │  ├─ raio-x-pasta.js
│  │  ├─ raiox-pacotes.js
│  │  ├─ raiox-projetos.js
│  │  ├─ raiox-zip.js
│  │  ├─ raiox.js
│  │  ├─ recorta-monta.js
│  │  ├─ restaurador.js
│  │  ├─ scanner-pro.js
│  │  ├─ sem-chiclete.js
│  │  ├─ sk-mapa.js
│  │  ├─ testar-ia.js
│  │  ├─ triagem.js
│  │  ├─ tsx-para-html.js
│  │  ├─ um-por-um.js
│  │  ├─ validador-api.js
│  │  └─ virar-app.js
│  ├─ 📁 icons/
│  │  ├─ apple-touch-icon.png
│  │  ├─ icon-128.png
│  │  ├─ icon-144.png
│  │  ├─ icon-152.png
│  │  ├─ icon-16.png
│  │  ├─ icon-180.png
│  │  ├─ icon-192.png
│  │  ├─ icon-32.png
│  │  ├─ icon-384.png
│  │  ├─ icon-48.png
│  │  ├─ icon-512.png
│  │  ├─ icon-72.png
│  │  ├─ icon-96.png
│  │  ├─ icon.svg
│  │  ├─ maskable-192.png
│  │  ├─ maskable-512.png
│  │  └─ maskable.svg
│  ├─ 📁 js/
│  │  ├─ 📁 lib/
│  │  │  ├─ chat-oficial.js
│  │  │  ├─ expo-core.js
│  │  │  ├─ kits-embutidos.js
│  │  │  ├─ organizar-core.js
│  │  │  ├─ plano-core.js
│  │  │  └─ sk-repo.js
│  │  ├─ 00-core.js
│  │  ├─ 20-zip.js
│  │  ├─ 30-projeto.js
│  │  ├─ 40-ferramentas.js
│  │  ├─ 45-organizar.js
│  │  ├─ 46-limpo.js
│  │  ├─ 47-abrir-github.js
│  │  ├─ 48-repo.js
│  │  ├─ 50-relatorios.js
│  │  ├─ 60-comparar.js
│  │  ├─ 70-ia.js
│  │  ├─ 80-terminal.js
│  │  ├─ 99-app.js
│  │  ├─ janela-pc.js
│  │  └─ tema.js
│  ├─ 📁 lib/
│  │  ├─ acorn.min.js
│  │  ├─ diff-LICENSE.txt
│  │  ├─ diff.min.js
│  │  ├─ jszip-LICENSE.md
│  │  ├─ jszip.min.js
│  │  └─ pako.min.js
│  ├─ favicon.ico
│  ├─ index.html
│  ├─ LEIA-ME.md
│  ├─ manifest.json
│  ├─ README.md
│  ├─ service-worker.js
│  └─ sw.js
├─ 📁 electron/
│  ├─ faxina.cjs
│  ├─ instalar.nsh
│  ├─ main.cjs
│  ├─ navegador.html
│  ├─ ponte.cjs
│  ├─ preload-nav.cjs
│  ├─ preload.cjs
│  ├─ saude.cjs
│  ├─ terminal.cjs
│  └─ voz.cjs
├─ 📁 icons/
│  ├─ apple-touch-icon.png
│  ├─ icon-128.png
│  ├─ icon-144.png
│  ├─ icon-152.png
│  ├─ icon-16.png
│  ├─ icon-180.png
│  ├─ icon-192.png
│  ├─ icon-32.png
│  ├─ icon-384.png
│  ├─ icon-48.png
│  ├─ icon-512.png
│  ├─ icon-72.png
│  ├─ icon-96.png
│  ├─ icon.svg
│  ├─ maskable-192.png
│  ├─ maskable-512.png
│  └─ maskable.svg
├─ .gitignore
├─ favicon.ico
├─ index.html
├─ LEIA-ME.md
├─ manifest.json
├─ package.json
├─ PLANO.md
└─ service-worker.js
```
