# 🧬 Receita para recriar: AI Studio PC

_Gerada sem IA, lendo 209 arquivo(s). Serve para remontar este app como HTML modular — com qualquer IA, um arquivo por vez._

## 1. O que é

- **Nome:** AI Studio PC
- **Partes de código:** 147 (5 tela, 139 logica, 2 servidor, 0 dados, 1 estilo)
- **Tem servidor (rotas /api):** sim — veja o passo do servidor
- **Peças de fora (bibliotecas):** @capacitor/cli, @neondatabase/serverless, @replit/vite-plugin-runtime-error-modal, @workspace/db, child_process, crypto, electron, express, fs, http, mammoth, msedge-tts, net, os, path, pg, react, react-dom, vite, ws

## 2. Estrutura modular proposta

```
index.html            ← a página; chama os módulos NA ORDEM
css/app.css           ← o visual
js/00-core.js         ← a "locomotiva": cria window.APP (registrar, guardar, avisar)
js/10-ais-tudo.js     ← AI Studio — ais-tudo.js (08/12-L) 🌓 Claro/escuro com um toque (só os  (era app/ferramentas/ai-studio/js/ais-tudo.js)
js/15-baixar-seguro.js← AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por (era app/ferramentas/ai-studio/js/baixar-seguro.js)
js/20-celular-firme.js← AI Studio — celular-firme.js (06/12-G) 1) CABEÇALHO NO CELULAR: antes, (era app/ferramentas/ai-studio/js/celular-firme.js)
js/25-conversa-celular.js← AI Studio — conversa-celular.js · 🗨 CONVERSA MAIS FÁCIL NO CELULAR (0 (era app/ferramentas/ai-studio/js/conversa-celular.js)
js/30-economico.js    ← 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mand (era app/ferramentas/ai-studio/js/economico.js)
js/35-editor-projeto.js← 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora t (era app/ferramentas/ai-studio/js/editor-projeto.js)
js/40-ferramentas-extras.js← AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas ago (era app/ferramentas/ai-studio/js/ferramentas-extras.js)
js/45-github-projeto.js← AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao  (era app/ferramentas/ai-studio/js/github-projeto.js)
js/50-isolado.js      ← AI Studio — isolado.js (27/12-A) · A IA ISOLADA, igual ao index sozinh (era app/ferramentas/ai-studio/js/isolado.js)
js/55-juridico-motor.js← AI Studio — juridico-motor.js (gerado da Oficina SK; + regras regex):  (era app/ferramentas/ai-studio/js/juridico-motor.js)
js/60-kits-terminal.js← Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — em (era app/ferramentas/ai-studio/js/kits-terminal.js)
js/65-md-vivo.js      ← 📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini S (era app/ferramentas/ai-studio/js/md-vivo.js)
js/70-modo-juridico.js← AI Studio — modo-juridico.js (13/12-A) · ⚖️ MODO JURÍDICO O mesmo jeit (era app/ferramentas/ai-studio/js/modo-juridico.js)
js/75-montar-app.js   ← AI Studio — montar-app.js (21/12-X) · 🧱 MONTAR APP: o jeito fácil de  (era app/ferramentas/ai-studio/js/montar-app.js)
js/80-pacotes.js      ← AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA q (era app/ferramentas/ai-studio/js/pacotes.js)
js/85-partes-juntar.js← AI Studio — partes-juntar.js · ✂️ DIVIDIR e 🧩 JUNTAR, DENTRO do chat  (era app/ferramentas/ai-studio/js/partes-juntar.js)
js/90-pc-acoes.js     ← AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "te (era app/ferramentas/ai-studio/js/pc-acoes.js)
js/91-pc-extras.js    ← logica (era app/ferramentas/ai-studio/js/pc-extras.js)
js/92-ponte-pai.js    ← 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala (era app/ferramentas/ai-studio/js/ponte-pai.js)
js/93-previa-viva.js  ← AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODU (era app/ferramentas/ai-studio/js/previa-viva.js)
js/94-receitas-guardar.js← 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no M (era app/ferramentas/ai-studio/js/receitas-guardar.js)
js/95-receitas-leitor.js← receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a I (era app/ferramentas/ai-studio/js/receitas-leitor.js)
js/96-receitas-prontas.js← AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro (era app/ferramentas/ai-studio/js/receitas-prontas.js)
js/97-receitas.js     ← logica (era app/ferramentas/ai-studio/js/receitas.js)
js/98-repo-ais.js     ← AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (era app/ferramentas/ai-studio/js/repo-ais.js)
js/98-rodar-projeto.js← ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar  (era app/ferramentas/ai-studio/js/rodar-projeto.js)
js/98-saldo-comum.js  ← 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você col (era app/ferramentas/ai-studio/js/saldo-comum.js)
js/98-sk-repo.js      ← ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: (era app/ferramentas/ai-studio/js/sk-repo.js)
js/98-tela-compacta.js← AI Studio — tela-compacta.js (06/12-J) Mais espaço para ver a conversa (era app/ferramentas/ai-studio/js/tela-compacta.js)
js/98-terminal-chat.js← AI Studio — terminal-chat.js (06/12-I) · ⌨️ TERMINAL NO CHAT (liga e d (era app/ferramentas/ai-studio/js/terminal-chat.js)
js/98-terminal-claro.js← AI Studio — terminal-claro.js (21/12-X) 1) No tema CLARO o terminal fi (era app/ferramentas/ai-studio/js/terminal-claro.js)
js/98-voz-ais.js      ← AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) n (era app/ferramentas/ai-studio/js/voz-ais.js)
js/98-voz-conversa.js ← 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/1 (era app/ferramentas/ai-studio/js/voz-conversa.js)
js/98-zip-indice.js   ← 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip p (era app/ferramentas/ai-studio/js/zip-indice.js)
js/98-juntar.js       ← -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/juntar.py)
js/98-organizar.js    ← -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/organizar.py)
js/98-servir.js       ← -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/servir.py)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era app/ferramentas/ai-studio/kits/voz-francisco.py)
js/98-segredos.js     ← 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem par (era app/ferramentas/ai-studio/lib/segredos.js)
js/98-analisador-corretor.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/analisador-corretor.js)
js/98-analisador-projeto.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/analisador-projeto.js)
js/98-analisador-universal.js← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/analisador-universal.js)
js/98-backup-pc.js    ← Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório (era app/ferramentas/backup-pc.js)
js/98-banco-neon.js   ← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era app/ferramentas/banco-neon.js)
js/98-caca-sql.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/caca-sql.js)
js/98-catalogador.js  ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/catalogador.js)
js/98-cesta-ideias.js ← Ferramenta do Caça-Bug 2.36 (23/12) (era app/ferramentas/cesta-ideias.js)
js/98-chaves.js       ← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era app/ferramentas/chaves.js)
js/98-cirurgiao-juridico.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/cirurgiao-juridico.js)
js/98-cirurgiao.js    ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/cirurgiao.js)
js/98-colador-links.js← Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório (era app/ferramentas/colador-links.js)
js/98-colecionador-comandos.js← Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório (era app/ferramentas/colecionador-comandos.js)
js/98-colecionador-receitas.js← Ferramenta do Caça-Bug 2.22 (era app/ferramentas/colecionador-receitas.js)
js/98-comparador-versoes.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/comparador-versoes.js)
js/98-conversor-imagem.js← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (conversor imagem. (era app/ferramentas/conversor-imagem.js)
js/98-corretor-auto.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/corretor-auto.js)
js/98-dashboard-projeto.js← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Dashboard.html) (era app/ferramentas/dashboard-projeto.js)
js/98-debug-visual.js ← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Debug Visual.html (era app/ferramentas/debug-visual.js)
js/98-dependencias.js ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/dependencias.js)
js/98-desembrulhar.js ← Ferramenta do Caça-Bug — vinda do Laboratório (16/11) (era app/ferramentas/desembrulhar.js)
js/98-destravar-html.js← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era app/ferramentas/destravar-html.js)
js/98-dissecador.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/dissecador.js)
js/98-dividir-juntar.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/dividir-juntar.js)
js/98-extrator-regras.js← Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório (era app/ferramentas/extrator-regras.js)
js/98-faxina-sk.js    ← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Faxina-SK (1)_cor (era app/ferramentas/faxina-sk.js)
js/98-gerador-eas.js  ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/gerador-eas.js)
js/98-gerador-relatorio.js← Ferramenta do Caça-Bug 2.36 (23/12) (era app/ferramentas/gerador-relatorio.js)
js/98-gerar-apk-eas.js← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (GerarAPK.html) (era app/ferramentas/gerar-apk-eas.js)
js/98-iara-mapeador.js← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (map 22 (3) (2).ht (era app/ferramentas/iara-mapeador.js)
js/98-imagem.js       ← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era app/ferramentas/imagem.js)
js/98-juntador-plus.js← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era app/ferramentas/juntador-plus.js)
js/98-juntar-mds.js   ← Ferramenta do Caça-Bug 2.36 (23/12) (era app/ferramentas/juntar-mds.js)
js/98-voz-francisco.js← !/usr/bin/env python3 -*- coding: utf-8 -*- (era app/ferramentas/kits/voz-francisco.py)
js/98-laboratorio-html.js← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Laboratorio-HTML  (era app/ferramentas/laboratorio-html.js)
js/98-leitor-backup.js← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era app/ferramentas/leitor-backup.js)
js/98-leitor-md.js    ← Ferramenta do Caça-Bug 2.31 (17/12) (era app/ferramentas/leitor-md.js)
js/98-leitor.js       ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/leitor.js)
js/98-limpa-projeto.js← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era app/ferramentas/limpa-projeto.js)
js/98-mapeador.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/mapeador.js)
js/98-markdown.js     ← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era app/ferramentas/markdown.js)
js/98-medidor-imagem.js← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Medidor de Imagem (era app/ferramentas/medidor-imagem.js)
js/98-meu-caminho.js  ← Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório (era app/ferramentas/meu-caminho.js)
js/98-monta-projeto.js← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era app/ferramentas/monta-projeto.js)
js/98-montador-universal.js← Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório (era app/ferramentas/montador-universal.js)
js/98-montador.js     ← Ferramenta do Caça-Bug 2.41 (24/12) (era app/ferramentas/montador.js)
js/98-montar.js       ← Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem me (era app/ferramentas/montar.py)
js/98-oficina-v4.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/oficina-v4.js)
js/98-playground.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/playground.js)
js/98-porteiro.js     ← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Porteiro) (era app/ferramentas/porteiro.js)
js/98-preparador.js   ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/preparador.js)
js/98-preparar-prints.js← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (preparador.html) (era app/ferramentas/preparar-prints.js)
js/98-procurar.js     ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/procurar.js)
js/98-projeto-lab.js  ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/projeto-lab.js)
js/98-pwa-builder.js  ← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Pwa 1bu.html) (era app/ferramentas/pwa-builder.js)
js/98-pwa.js          ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/pwa.js)
js/98-raio-x-pasta.js ← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era app/ferramentas/raio-x-pasta.js)
js/98-raiox-pacotes.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/raiox-pacotes.js)
js/98-raiox-zip.js    ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/raiox-zip.js)
js/98-raiox.js        ← Ferramenta do Caça-Bug — vinda do Laboratório (16/11) (era app/ferramentas/raiox.js)
js/98-recorta-monta.js← Ferramenta do Caça-Bug 2.36 (23/12) (era app/ferramentas/recorta-monta.js)
js/98-restaurador.js  ← Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem f (era app/ferramentas/restaurador.js)
js/98-scanner-pro.js  ← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/scanner-pro.js)
js/98-sem-chiclete.js ← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era app/ferramentas/sem-chiclete.js)
js/98-sk-mapa.js      ← Caça-Bug — SK Mapa 27/12-E (era app/ferramentas/sk-mapa.js)
js/98-testar-ia.js    ← Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório (era app/ferramentas/testar-ia.js)
js/98-triagem.js      ← Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite a (era app/ferramentas/triagem.js)
js/98-tsx-para-html.js← Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) (era app/ferramentas/tsx-para-html.js)
js/98-um-por-um.js    ← Caça-Bug — SK Um por Um 24/12-T (era app/ferramentas/um-por-um.js)
js/98-validador-api.js← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Validador C#U00f3 (era app/ferramentas/validador-api.js)
js/98-virar-app.js    ← Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Virar-App.html) (era app/ferramentas/virar-app.js)
js/98-zip.js          ← Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM  (era app/js/20-zip.js)
js/98-projeto.js      ← Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou  (era app/js/30-projeto.js)
js/98-ferramentas.js  ← Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto  (era app/js/40-ferramentas.js)
js/98-organizar.js    ← Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (a (era app/js/45-organizar.js)
js/98-limpo.js        ← Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da R (era app/js/46-limpo.js)
js/98-abrir-github.js ← Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um proje (era app/js/47-abrir-github.js)
js/98-repo.js         ← Caça-Bug — 48-repo.js (05/12): ☁️ o repositório do GitHub como banco ( (era app/js/48-repo.js)
js/98-relatorios.js   ← Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica (era app/js/50-relatorios.js)
js/98-comparar.js     ← Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais proje (era app/js/60-comparar.js)
js/98-ia.js           ← Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Ge (era app/js/70-ia.js)
js/98-terminal.js     ← Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo (era app/js/80-terminal.js)
js/98-janela-pc.js    ← 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a ja (era app/js/janela-pc.js)
js/98-chat-oficial.js ← O chat do Caça-Bug: SK Um por Um 24/12-T (econômico; 👁 mostra o que f (era app/js/lib/chat-oficial.js)
js/98-expo-core.js    ← expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Us (era app/js/lib/expo-core.js)
js/98-kits-embutidos.js← Kits do terminal embutidos (gerado) — funcionam mesmo abrindo o Caça-B (era app/js/lib/kits-embutidos.js)
js/98-organizar-core.js← logica (era app/js/lib/organizar-core.js)
js/98-plano-core.js   ← logica (era app/js/lib/plano-core.js)
js/98-sk-repo.js      ← ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: (era app/js/lib/sk-repo.js)
js/98-tema.js         ← 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os  (era app/js/tema.js)
js/98-faxina.js       ← 🧹 Faxina do computador — SK Jurídico para PC (27/11-X) Tudo em Node,  (era electron/faxina.cjs)
js/98-ponte.js        ← Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celu (era electron/ponte.cjs)
js/98-terminal.js     ← Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd  (era electron/terminal.cjs)
js/98-saude.js        ← 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português  (era electron/saude.cjs)
js/98-voz.js          ← 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não  (era electron/voz.cjs)
js/98-preload-nav.js  ← 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a (era electron/preload-nav.cjs)
js/98-preload.js      ← Conta para o Mini SK que ele está no PC (terminal e ponte já ligados p (era electron/preload.cjs)
js/98-mapa-rotas.js   ← Ferramenta do Caça-Bug 2.30 (16/12) (era app/ferramentas/mapa-rotas.js)
js/98-raiox-projetos.js← Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12 (era app/ferramentas/raiox-projetos.js)
js/98-ai-studio.js    ← AI Studio PC — Título (era app/ferramentas/ai-studio/index.html)
js/98-um-por-um.js    ← SK Um por Um — '+U.esc(cv.titulo)+' (era app/ferramentas/um-por-um/index.html)
js/98-app.js          ← Caça-Bug (era app/index.html)
js/98-navegador.js    ← 🌐 Navegador — Mini SK (era electron/navegador.html)
js/98-inicio.js       ← cacabug-pc (7) — cacabug-pc (7) (era index.html)
js/99-app.js          ← o último: monta a tela com o que embarcou
```

## 3. As partes, uma por uma

| # | Era | Vira | Tipo | O que faz | Usa |
|---|---|---|---|---|---|
| 1 | `app/ferramentas/ai-studio/js/ais-tudo.js` | `js/10-ais-tudo.js` | logica | AI Studio — ais-tudo.js (08/12-L) 🌓 Claro/escuro com um toque (só os temas simples). 🧰 K | — |
| 2 | `app/ferramentas/ai-studio/js/baixar-seguro.js` | `js/15-baixar-seguro.js` | logica | AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por aqui. No celular ap | — |
| 3 | `app/ferramentas/ai-studio/js/celular-firme.js` | `js/20-celular-firme.js` | logica | AI Studio — celular-firme.js (06/12-G) 1) CABEÇALHO NO CELULAR: antes, os botões extras (? | — |
| 4 | `app/ferramentas/ai-studio/js/conversa-celular.js` | `js/25-conversa-celular.js` | logica | AI Studio — conversa-celular.js · 🗨 CONVERSA MAIS FÁCIL NO CELULAR (05/12) 1) Código/arqu | — |
| 5 | `app/ferramentas/ai-studio/js/economico.js` | `js/30-economico.js` | logica | 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mandar até 32 mil tokens | — |
| 6 | `app/ferramentas/ai-studio/js/editor-projeto.js` | `js/35-editor-projeto.js` | logica | 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora trabalha com PROJETO, | — |
| 7 | `app/ferramentas/ai-studio/js/ferramentas-extras.js` | `js/40-ferramentas-extras.js` | logica | AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas agora vêm DENTRO do app | — |
| 8 | `app/ferramentas/ai-studio/js/github-projeto.js` | `js/45-github-projeto.js` | logica | AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao ☁️ do Meu Chat. • 📦 | — |
| 9 | `app/ferramentas/ai-studio/js/isolado.js` | `js/50-isolado.js` | logica | AI Studio — isolado.js (27/12-A) · A IA ISOLADA, igual ao index sozinho. O app continua co | — |
| 10 | `app/ferramentas/ai-studio/js/juridico-motor.js` | `js/55-juridico-motor.js` | logica | AI Studio — juridico-motor.js (gerado da Oficina SK; + regras regex): o motor do processo  | — |
| 11 | `app/ferramentas/ai-studio/js/kits-terminal.js` | `js/60-kits-terminal.js` | logica | Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos | — |
| 12 | `app/ferramentas/ai-studio/js/md-vivo.js` | `js/65-md-vivo.js` | logica | 📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini SK) e os blocos de co | — |
| 13 | `app/ferramentas/ai-studio/js/modo-juridico.js` | `js/70-modo-juridico.js` | logica | AI Studio — modo-juridico.js (13/12-A) · ⚖️ MODO JURÍDICO O mesmo jeito do AI Studio (impo | — |
| 14 | `app/ferramentas/ai-studio/js/montar-app.js` | `js/75-montar-app.js` | logica | AI Studio — montar-app.js (21/12-X) · 🧱 MONTAR APP: o jeito fácil de usar a receita "Mont | — |
| 15 | `app/ferramentas/ai-studio/js/pacotes.js` | `js/80-pacotes.js` | logica | AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA quando quer (desligad | — |
| 16 | `app/ferramentas/ai-studio/js/partes-juntar.js` | `js/85-partes-juntar.js` | logica | AI Studio — partes-juntar.js · ✂️ DIVIDIR e 🧩 JUNTAR, DENTRO do chat (06/12) Substitui a  | — |
| 17 | `app/ferramentas/ai-studio/js/pc-acoes.js` | `js/90-pc-acoes.js` | logica | AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "terminal completo" do  | — |
| 18 | `app/ferramentas/ai-studio/js/pc-extras.js` | `js/91-pc-extras.js` | logica | $id, tokenTerm, virouPC, acharTerminalPC | — |
| 19 | `app/ferramentas/ai-studio/js/ponte-pai.js` | `js/92-ponte-pai.js` | logica | 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala a mesma "língua" do | — |
| 20 | `app/ferramentas/ai-studio/js/previa-viva.js` | `js/93-previa-viva.js` | logica | AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODULAR Pega TODOS os ar | — |
| 21 | `app/ferramentas/ai-studio/js/receitas-guardar.js` | `js/94-receitas-guardar.js` | logica | 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e no Jurídico | — |
| 22 | `app/ferramentas/ai-studio/js/receitas-leitor.js` | `js/95-receitas-leitor.js` | logica | receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a IA mandar Aceita: o . | — |
| 23 | `app/ferramentas/ai-studio/js/receitas-prontas.js` | `js/96-receitas-prontas.js` | logica | AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro | — |
| 24 | `app/ferramentas/ai-studio/js/receitas.js` | `js/97-receitas.js` | logica | $id, toast, esc, pausa | — |
| 25 | `app/ferramentas/ai-studio/js/repo-ais.js` | `js/98-repo-ais.js` | logica | AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda  | — |
| 26 | `app/ferramentas/ai-studio/js/rodar-projeto.js` | `js/98-rodar-projeto.js` | logica | ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar só para jogar o códi | — |
| 27 | `app/ferramentas/ai-studio/js/saldo-comum.js` | `js/98-saldo-comum.js` | logica | 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDIT | — |
| 28 | `app/ferramentas/ai-studio/js/sk-repo.js` | `js/98-sk-repo.js` | logica | ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do | — |
| 29 | `app/ferramentas/ai-studio/js/tela-compacta.js` | `js/98-tela-compacta.js` | logica | AI Studio — tela-compacta.js (06/12-J) Mais espaço para ver a conversa no celular: - a lin | — |
| 30 | `app/ferramentas/ai-studio/js/terminal-chat.js` | `js/98-terminal-chat.js` | logica | AI Studio — terminal-chat.js (06/12-I) · ⌨️ TERMINAL NO CHAT (liga e desliga) Ligado: o te | — |
| 31 | `app/ferramentas/ai-studio/js/terminal-claro.js` | `js/98-terminal-claro.js` | logica | AI Studio — terminal-claro.js (21/12-X) 1) No tema CLARO o terminal fica claro também (ant | — |
| 32 | `app/ferramentas/ai-studio/js/voz-ais.js` | `js/98-voz-ais.js` | logica | AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat. Usa a IA  | — |
| 33 | `app/ferramentas/ai-studio/js/voz-conversa.js` | `js/98-voz-conversa.js` | logica | 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do juríd | — |
| 34 | `app/ferramentas/ai-studio/js/zip-indice.js` | `js/98-zip-indice.js` | logica | 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip para a IA, mostra a l | — |
| 35 | `app/ferramentas/ai-studio/kits/juntar.py` | `js/98-juntar.js` | logica | -*- coding: utf-8 -*- | x.css, x.js |
| 36 | `app/ferramentas/ai-studio/kits/organizar.py` | `js/98-organizar.js` | logica | -*- coding: utf-8 -*- | — |
| 37 | `app/ferramentas/ai-studio/kits/servir.py` | `js/98-servir.js` | logica | -*- coding: utf-8 -*- | — |
| 38 | `app/ferramentas/ai-studio/kits/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 39 | `app/ferramentas/ai-studio/lib/segredos.js` | `js/98-segredos.js` | logica | 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA ne | — |
| 40 | `app/ferramentas/analisador-corretor.js` | `js/98-analisador-corretor.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 1 (2).h | — |
| 41 | `app/ferramentas/analisador-projeto.js` | `js/98-analisador-projeto.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Analisa | — |
| 42 | `app/ferramentas/analisador-universal.js` | `js/98-analisador-universal.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 43 | `app/ferramentas/backup-pc.js` | `js/98-backup-pc.js` | logica | Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório | — |
| 44 | `app/ferramentas/banco-neon.js` | `js/98-banco-neon.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 45 | `app/ferramentas/caca-sql.js` | `js/98-caca-sql.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: caca-sq | — |
| 46 | `app/ferramentas/catalogador.js` | `js/98-catalogador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Catalog | — |
| 47 | `app/ferramentas/cesta-ideias.js` | `js/98-cesta-ideias.js` | logica | Ferramenta do Caça-Bug 2.36 (23/12) | — |
| 48 | `app/ferramentas/chaves.js` | `js/98-chaves.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 49 | `app/ferramentas/cirurgiao-juridico.js` | `js/98-cirurgiao-juridico.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 8 (2).h | — |
| 50 | `app/ferramentas/cirurgiao.js` | `js/98-cirurgiao.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 51 | `app/ferramentas/colador-links.js` | `js/98-colador-links.js` | logica | Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório | — |
| 52 | `app/ferramentas/colecionador-comandos.js` | `js/98-colecionador-comandos.js` | logica | Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório | — |
| 53 | `app/ferramentas/colecionador-receitas.js` | `js/98-colecionador-receitas.js` | logica | Ferramenta do Caça-Bug 2.22 | — |
| 54 | `app/ferramentas/comparador-versoes.js` | `js/98-comparador-versoes.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 5.html | — |
| 55 | `app/ferramentas/conversor-imagem.js` | `js/98-conversor-imagem.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (conversor imagem.html) | — |
| 56 | `app/ferramentas/corretor-auto.js` | `js/98-corretor-auto.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Correto | — |
| 57 | `app/ferramentas/dashboard-projeto.js` | `js/98-dashboard-projeto.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Dashboard.html) | — |
| 58 | `app/ferramentas/debug-visual.js` | `js/98-debug-visual.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Debug Visual.html) | — |
| 59 | `app/ferramentas/dependencias.js` | `js/98-dependencias.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 3 (2).h | — |
| 60 | `app/ferramentas/desembrulhar.js` | `js/98-desembrulhar.js` | logica | Ferramenta do Caça-Bug — vinda do Laboratório (16/11) | — |
| 61 | `app/ferramentas/destravar-html.js` | `js/98-destravar-html.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 62 | `app/ferramentas/dissecador.js` | `js/98-dissecador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: disseca | — |
| 63 | `app/ferramentas/dividir-juntar.js` | `js/98-dividir-juntar.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dividir | — |
| 64 | `app/ferramentas/extrator-regras.js` | `js/98-extrator-regras.js` | logica | Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório | — |
| 65 | `app/ferramentas/faxina-sk.js` | `js/98-faxina-sk.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Faxina-SK (1)_corrigido.html) | — |
| 66 | `app/ferramentas/gerador-eas.js` | `js/98-gerador-eas.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 67 | `app/ferramentas/gerador-relatorio.js` | `js/98-gerador-relatorio.js` | logica | Ferramenta do Caça-Bug 2.36 (23/12) | — |
| 68 | `app/ferramentas/gerar-apk-eas.js` | `js/98-gerar-apk-eas.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (GerarAPK.html) | — |
| 69 | `app/ferramentas/iara-mapeador.js` | `js/98-iara-mapeador.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (map 22 (3) (2).html) | — |
| 70 | `app/ferramentas/imagem.js` | `js/98-imagem.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 71 | `app/ferramentas/juntador-plus.js` | `js/98-juntador-plus.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 72 | `app/ferramentas/juntar-mds.js` | `js/98-juntar-mds.js` | logica | Ferramenta do Caça-Bug 2.36 (23/12) | — |
| 73 | `app/ferramentas/kits/voz-francisco.py` | `js/98-voz-francisco.js` | logica | !/usr/bin/env python3 -*- coding: utf-8 -*- | — |
| 74 | `app/ferramentas/laboratorio-html.js` | `js/98-laboratorio-html.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Laboratorio-HTML (5).html) | — |
| 75 | `app/ferramentas/leitor-backup.js` | `js/98-leitor-backup.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 76 | `app/ferramentas/leitor-md.js` | `js/98-leitor-md.js` | logica | Ferramenta do Caça-Bug 2.31 (17/12) | — |
| 77 | `app/ferramentas/leitor.js` | `js/98-leitor.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: leitor- | — |
| 78 | `app/ferramentas/limpa-projeto.js` | `js/98-limpa-projeto.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 79 | `app/ferramentas/mapeador.js` | `js/98-mapeador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: mapeado | — |
| 80 | `app/ferramentas/markdown.js` | `js/98-markdown.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 81 | `app/ferramentas/medidor-imagem.js` | `js/98-medidor-imagem.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Medidor de Imagem.html) | — |
| 82 | `app/ferramentas/meu-caminho.js` | `js/98-meu-caminho.js` | logica | Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório | — |
| 83 | `app/ferramentas/monta-projeto.js` | `js/98-monta-projeto.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 84 | `app/ferramentas/montador-universal.js` | `js/98-montador-universal.js` | logica | Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório | — |
| 85 | `app/ferramentas/montador.js` | `js/98-montador.js` | logica | Ferramenta do Caça-Bug 2.41 (24/12) | — |
| 86 | `app/ferramentas/montar.py` | `js/98-montar.js` | logica | Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem mexer neles). Uso: pyt | — |
| 87 | `app/ferramentas/oficina-v4.js` | `js/98-oficina-v4.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: SK v4.h | — |
| 88 | `app/ferramentas/playground.js` | `js/98-playground.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Playgro | — |
| 89 | `app/ferramentas/porteiro.js` | `js/98-porteiro.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Porteiro) | x |
| 90 | `app/ferramentas/preparador.js` | `js/98-preparador.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: prepara | package.json |
| 91 | `app/ferramentas/preparar-prints.js` | `js/98-preparar-prints.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (preparador.html) | — |
| 92 | `app/ferramentas/procurar.js` | `js/98-procurar.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: procura | — |
| 93 | `app/ferramentas/projeto-lab.js` | `js/98-projeto-lab.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 94 | `app/ferramentas/pwa-builder.js` | `js/98-pwa-builder.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Pwa 1bu.html) | — |
| 95 | `app/ferramentas/pwa.js` | `js/98-pwa.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Pwa 2 ( | — |
| 96 | `app/ferramentas/raio-x-pasta.js` | `js/98-raio-x-pasta.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 97 | `app/ferramentas/raiox-pacotes.js` | `js/98-raiox-pacotes.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 9.html | — |
| 98 | `app/ferramentas/raiox-zip.js` | `js/98-raiox-zip.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: raio-x- | — |
| 99 | `app/ferramentas/raiox.js` | `js/98-raiox.js` | logica | Ferramenta do Caça-Bug — vinda do Laboratório (16/11) | — |
| 100 | `app/ferramentas/recorta-monta.js` | `js/98-recorta-monta.js` | logica | Ferramenta do Caça-Bug 2.36 (23/12) | — |
| 101 | `app/ferramentas/restaurador.js` | `js/98-restaurador.js` | logica | Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada) | — |
| 102 | `app/ferramentas/scanner-pro.js` | `js/98-scanner-pro.js` | logica | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 7.html | — |
| 103 | `app/ferramentas/sem-chiclete.js` | `js/98-sem-chiclete.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 104 | `app/ferramentas/sk-mapa.js` | `js/98-sk-mapa.js` | logica | Caça-Bug — SK Mapa 27/12-E | — |
| 105 | `app/ferramentas/testar-ia.js` | `js/98-testar-ia.js` | logica | Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório | — |
| 106 | `app/ferramentas/triagem.js` | `js/98-triagem.js` | logica | Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o origina | — |
| 107 | `app/ferramentas/tsx-para-html.js` | `js/98-tsx-para-html.js` | logica | Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12) | — |
| 108 | `app/ferramentas/um-por-um.js` | `js/98-um-por-um.js` | logica | Caça-Bug — SK Um por Um 24/12-T | — |
| 109 | `app/ferramentas/validador-api.js` | `js/98-validador-api.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Validador C#U00f3digo e Api.html) | — |
| 110 | `app/ferramentas/virar-app.js` | `js/98-virar-app.js` | logica | Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Virar-App.html) | — |
| 111 | `app/js/00-core.js` | css/app.css | logica | Caça-Bug — 00-core.js (a mesma base do Mini SK, com banco próprio) Base de tudo: atalhos,  | — |
| 112 | `app/js/20-zip.js` | `js/98-zip.js` | logica | Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM biblioteca externa ( | — |
| 113 | `app/js/30-projeto.js` | `js/98-projeto.js` | logica | Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou pasta), guardar no a | — |
| 114 | `app/js/40-ferramentas.js` | `js/98-ferramentas.js` | logica | Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito | — |
| 115 | `app/js/45-organizar.js` | `js/98-organizar.js` | logica | Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (aquela pasta "embolad | — |
| 116 | `app/js/46-limpo.js` | `js/98-limpo.js` | logica | Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da Replit vem com tudo:  | — |
| 117 | `app/js/47-abrir-github.js` | `js/98-abrir-github.js` | logica | Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um projeto guardado (HTML, c | — |
| 118 | `app/js/48-repo.js` | `js/98-repo.js` | logica | Caça-Bug — 48-repo.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda o  | — |
| 119 | `app/js/50-relatorios.js` | `js/98-relatorios.js` | logica | Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica salva no aparelho,  | — |
| 120 | `app/js/60-comparar.js` | `js/98-comparar.js` | logica | Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais projetos guardados e veja | — |
| 121 | `app/js/70-ia.js` | `js/98-ia.js` | logica | Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Gemini, Groq, OpenRout | — |
| 122 | `app/js/80-terminal.js` | `js/98-terminal.js` | logica | Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo terminal do Laborat | — |
| 123 | `app/js/99-app.js` | css/app.css | logica | Caça-Bug — 99-app.js Liga tudo: abas de baixo, tela de Projetos e tela de Diagnóstico | — |
| 124 | `app/js/janela-pc.js` | `js/98-janela-pc.js` | logica | 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara d | — |
| 125 | `app/js/lib/chat-oficial.js` | `js/98-chat-oficial.js` | logica | O chat do Caça-Bug: SK Um por Um 24/12-T (econômico; 👁 mostra o que foi; no PC enxerga o  | — |
| 126 | `app/js/lib/expo-core.js` | `js/98-expo-core.js` | logica | expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Usado pelo Caça-Bug (D | app.json |
| 127 | `app/js/lib/kits-embutidos.js` | `js/98-kits-embutidos.js` | logica | Kits do terminal embutidos (gerado) — funcionam mesmo abrindo o Caça-Bug como arquivo | — |
| 128 | `app/js/lib/organizar-core.js` | `js/98-organizar-core.js` | logica | base, dir, ext, norm | — |
| 129 | `app/js/lib/plano-core.js` | `js/98-plano-core.js` | logica | ext, uniq, normRota, arvore | — |
| 130 | `app/js/lib/sk-repo.js` | `js/98-sk-repo.js` | logica | ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do | — |
| 131 | `app/js/tema.js` | `js/98-tema.js` | logica | 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escu | — |
| 132 | `electron/faxina.cjs` | `js/98-faxina.js` | logica | 🧹 Faxina do computador — SK Jurídico para PC (27/11-X) Tudo em Node, dentro do programa ( | — |
| 133 | `electron/ponte.cjs` | `js/98-ponte.js` | logica | Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celular, roda no Termux) | — |
| 134 | `electron/terminal.cjs` | `js/98-terminal.js` | logica | Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd (o do Termux), então | — |
| 135 | `electron/saude.cjs` | `js/98-saude.js` | logica | 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português simples: espaço nos  | — |
| 136 | `electron/voz.cjs` | `js/98-voz.js` | logica | 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não precisa de Python).  | — |
| 137 | `electron/main.cjs` | css/app.css | logica | Mini SK para PC — abre o Mini SK numa janela própria e liga, por dentro: - o 💻 Terminal d | ponte.cjs, terminal.cjs, faxina.cjs, saude.cjs |
| 138 | `electron/preload-nav.cjs` | `js/98-preload-nav.js` | logica | 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a página no navegador | — |
| 139 | `electron/preload.cjs` | `js/98-preload.js` | logica | Conta para o Mini SK que ele está no PC (terminal e ponte já ligados pelo programa) | — |
| 140 | `app/ferramentas/mapa-rotas.js` | `js/98-mapa-rotas.js` | servidor | Ferramenta do Caça-Bug 2.30 (16/12) | — |
| 141 | `app/ferramentas/raiox-projetos.js` | `js/98-raiox-projetos.js` | servidor | Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Raio-X  | importar, toolbar, chat |
| 142 | `app/ferramentas/ai-studio/index.html` | `js/98-ai-studio.js` | tela | AI Studio PC — Título | jszip.min.js, jszip.min.js, segredos.js, pc-extras.js |
| 143 | `app/ferramentas/um-por-um/index.html` | `js/98-um-por-um.js` | tela | SK Um por Um — '+U.esc(cv.titulo)+' | NN-nome.js, App.tsx, main.tsx,  |
| 144 | `app/css/app.css` | css/app.css | estilo | Caça-Bug — aparência. Cores do Mini SK (escuro), letras legíveis no celular | — |
| 145 | `app/index.html` | `js/98-app.js` | tela | Caça-Bug | app.css, manifest.json, favicon.ico, icon.svg |
| 146 | `electron/navegador.html` | `js/98-navegador.js` | tela | 🌐 Navegador — Mini SK | — |
| 147 | `index.html` | `js/98-inicio.js` | tela | cacabug-pc (7) — cacabug-pc (7) | manifest.json, favicon.ico, icon.svg, apple-touch-icon.png |

## 4. Montar passo a passo (cada bloco é um pedido pronto: 📋 Copiar → colar na IA)

### Passo 0 — combinar as regras com a IA

```text
Vamos recriar o app "AI Studio PC" como HTML MODULAR, que abre pelo index.html, sem servidor e sem nada da Replit.
Regras: (1) index.html chama os arquivos js/ na ordem, antes do </body>; (2) js/00-core.js cria window.APP com APP.registrar(modulo), APP.guardar(chave, valor) em IndexedDB/localStorage e APP.avisar(texto); (3) cada arquivo js/NN-nome.js cuida de UM assunto, começa com (function (APP) { e termina com })(window.APP); (4) js/99-app.js vem por último e monta a tela com os módulos registrados; (5) textos em português do Brasil.
Vou pedir UM arquivo por vez. Responda só com o arquivo completo, sem cortar nada. Primeiro: crie index.html, css/app.css e js/00-core.js.
```

### Passo 1 — `js/10-ais-tudo.js` (era `app/ferramentas/ai-studio/js/ais-tudo.js`, 119 linhas)

```text
Crie js/10-ais-tudo.js. Ele faz: AI Studio — ais-tudo.js (08/12-L) 🌓 Claro/escuro com um toque (só os temas simples). 🧰 Kits na barra do ⌨️ terminal: 🌐 Servir · 🔗 Juntar · ✂️ Dividir · 🗣 Voz · 🦙 Ollama · 🧹 Faxina · 🚀 Forçar abrir · 👁 portas (celular: Termux; computador: o terminal do programa).
No app original ele tinha estas funções/partes: $id, toast, pausa, PCX, NO_PC, lerTema, aplicarTema, botaoTema, escolher, projeto, b64, ponte, mandar, garantir, arquivo, mandarProjeto, ver, kitsNoTerminal.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 2 — `js/15-baixar-seguro.js` (era `app/ferramentas/ai-studio/js/baixar-seguro.js`, 29 linhas)

```text
Crie js/15-baixar-seguro.js. Ele faz: AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por aqui. No celular aparece: ⬇ Baixar  ou  📤 Enviar/Salvar (Drive, WhatsApp, Arquivos) — o que funcionar no seu aparelho.
No app original ele tinha estas funções/partes: fim.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 3 — `js/20-celular-firme.js` (era `app/ferramentas/ai-studio/js/celular-firme.js`, 61 linhas)

```text
Crie js/20-celular-firme.js. Ele faz: AI Studio — celular-firme.js (06/12-G) 1) CABEÇALHO NO CELULAR: antes, os botões extras (👁 🎙 📚 ☁️ 💳) espremiam a faixa de rolar até ela ficar com largura ZERO — sumiam a IA, o modelo, o 💻 Projeto, o ⌨️ Terminal e o ⚙️. Agora, em tela estreita, o cabeçalho.
No app original ele tinha estas funções/partes: estreito, arrumar, iniciar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 4 — `js/25-conversa-celular.js` (era `app/ferramentas/ai-studio/js/conversa-celular.js`, 86 linhas)

```text
Crie js/25-conversa-celular.js. Ele faz: AI Studio — conversa-celular.js · 🗨 CONVERSA MAIS FÁCIL NO CELULAR (05/12) 1) Código/arquivo GRANDE na resposta chega FECHADO (um "módulo"): 📄 nome · N linhas · ▸ Abrir · 📋 Copiar · 💾 Baixar · ↗ Editor. 2) Mensagem sua muito comprida (arquivo colado) aparece encurtada: ▾ Ver tudo.
No app original ele tinha estas funções/partes: nomeDo, embrulhar, encurtar, botao, comecar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 5 — `js/30-economico.js` (era `app/ferramentas/ai-studio/js/economico.js`, 76 linhas)

```text
Crie js/30-economico.js. Ele faz: 💰 Modo econômico — AI Studio (04/12) O que mais gastava crédito: mandar até 32 mil tokens de conversa antiga em CADA mensagem, 6 lembranças do cérebro e um resumo automático (que é mais uma chamada paga). Agora (uma vez só, sem mexer nas suas chaves): até 12 mil tokens por mensagem, 3 lembranças,.
No app original ele tinha estas funções/partes: limpo, aplicar, esc, tok, mostrar, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 6 — `js/35-editor-projeto.js` (era `app/ferramentas/ai-studio/js/editor-projeto.js`, 183 linhas)

```text
Crie js/35-editor-projeto.js. Ele faz: 💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12) O 💻 Editor agora trabalha com PROJETO, não só com um arquivo: • 📦 Projeto: traz um zip, vários arquivos, uma pasta ou o projeto do Caça-Bug — CADA ARQUIVO VIRA UMA ABA com o caminho certo (css/estilo.css, js/app.js…), sem embolar. Projeto grande abre o 📑 índice para escolher.
No app original ele tinha estas funções/partes: toast, _pausa, _aviso, _grande, langDe, tirarPastaDeFora, lerArquivos, doCacaBug, carregarNoEditor, projetoDasAbas, rodar, baixarZip, noTerminal, trazerDoPC, indice, escolherFonte, temCB, lidar.
Ele chamava estes endereços: http://127.0.0.1:. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 7 — `js/40-ferramentas-extras.js` (era `app/ferramentas/ai-studio/js/ferramentas-extras.js`, 30 linhas)

```text
Crie js/40-ferramentas-extras.js. Ele faz: AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas agora vêm DENTRO do app. Abrem numa aba própria (tela cheia), sem janelinha.
No app original ele tinha estas funções/partes: aviso, salvarMont, carregarZip, fechaChave, pedacos, add, pintarProj, verArquivo, etiqueta, sugerido, levar, pintarMont, editar, baixar, esc, norm, achar, resolver.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 8 — `js/45-github-projeto.js` (era `app/ferramentas/ai-studio/js/github-projeto.js`, 132 linhas)

```text
Crie js/45-github-projeto.js. Ele faz: AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao ☁️ do Meu Chat. • 📦 Projeto → 🐙 Do GitHub: aparece a lista dos seus repositórios (os 100 mais recentes); toca num → cada arquivo vira uma ABA (o projeto fica separado em partes, do jeito que está no repositório). Nada fica guardado no aparelho além das abas. • ▶ Rodar (já existe) abre na tela ou manda para o PC/Termux.
No app original ele tinha estas funções/partes: esc, token, janela, pedirToken, abrir, pintar, arvoreDe, blob, baixarArq, tam, menuRepo, trazer, mandar, b64, botao, titulo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 9 — `js/50-isolado.js` (era `app/ferramentas/ai-studio/js/isolado.js`, 43 linhas)

```text
Crie js/50-isolado.js. Ele faz: AI Studio — isolado.js (27/12-A) · A IA ISOLADA, igual ao index sozinho. O app continua com tudo (receitas, terminal, voz, projeto…), mas para a IA vai SÓ: • o seu ⚙️ System prompt; • a conversa — e das mensagens ANTIGAS vai só o texto:.
No app original ele tinha estas funções/partes: forcarLimpo, encurtar, ligar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 10 — `js/55-juridico-motor.js` (era `app/ferramentas/ai-studio/js/juridico-motor.js`, 179 linhas)

```text
Crie js/55-juridico-motor.js. Ele faz: AI Studio — juridico-motor.js (gerado da Oficina SK; + regras regex): o motor do processo da Oficina SK (ler PDF/Word + separar peças, limpar, datar, ordenar). Mesmo código da Oficina, com um "OF" mínimo.
No app original ele tinha estas funções/partes: lerPdf, lerDocx, dataBr, escRe, trecho, organizar, limpar, titulo, paraIA, textoLimpo, paginaHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 11 — `js/60-kits-terminal.js` (era `app/ferramentas/ai-studio/js/kits-terminal.js`, 3 linhas)

```text
Crie js/60-kits-terminal.js. Ele faz: Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message, achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 12 — `js/65-md-vivo.js` (era `app/ferramentas/ai-studio/js/md-vivo.js`, 45 linhas)

```text
Crie js/65-md-vivo.js. Ele faz: 📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini SK) e os blocos de comando ganham ⌨️ Terminal: aperta e vai para o terminal (PC ou Termux); Python roda mesmo sem terminal.
No app original ele tinha estas funções/partes: ESC, mdHtml, inl, fechar, terminal, toast.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 13 — `js/70-modo-juridico.js` (era `app/ferramentas/ai-studio/js/modo-juridico.js`, 277 linhas)

```text
Crie js/70-modo-juridico.js. Ele faz: AI Studio — modo-juridico.js (13/12-A) · ⚖️ MODO JURÍDICO O mesmo jeito do AI Studio (importar → rodar → IA), só que para PROCESSO: 📥 Entrada  — PDF (um ou vários), Word, .txt, imagens, .zip, ou do 🐙 repositório. Páginas que são FOTO: 📷 OCR (lê a imagem) aqui mesmo.
No app original ele tinha estas funções/partes: $id, toast, pausa, pdf, lerArquivo, semTexto, ocrPaginas, tokenGH, doRepositorio, temT, noPC, ehCel, ondeT, ligadoT, esperar, ligarT, PASTA, gravarNoTerminal.
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 14 — `js/75-montar-app.js` (era `app/ferramentas/ai-studio/js/montar-app.js`, 57 linhas)

```text
Crie js/75-montar-app.js. Ele faz: AI Studio — montar-app.js (21/12-X) · 🧱 MONTAR APP: o jeito fácil de usar a receita "Montar modular". 1) jogue os códigos (HTML, JS, zip) e um print, se quiser · 2) escreva o que o app tem que fazer · 3) ▶ Montar. A receita roda no terminal: faz o PLANO com o DESENHO, depois um módulo por vez, com a cara do Caça-Bug (nome em cima, barra de abas embaixo, 📂 importar projeto que chega em todos os módulos).
No app original ele tinha estas funções/partes: $id, esc, aviso, painel, lista, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 15 — `js/80-pacotes.js` (era `app/ferramentas/ai-studio/js/pacotes.js`, 106 linhas)

```text
Crie js/80-pacotes.js. Ele faz: AI Studio — pacotes.js (05/12) 📚 PACOTES DE INSTRUÇÃO que você LIGA quando quer (desligados = não vai nada, não gasta): 🖥 Terminal — a IA já sabe escrever os comandos do jeito que o app roda (Windows no PC, Termux no celular). 📦 Montar projeto — a IA separa o projeto em arquivos, cada um com o nome, pronto para 🧩 Juntar e ▶ Rodar.
No app original ele tinha estas funções/partes: ler, gravar, noPC, tok, toast, textoLigado, painel, pintar, chip, chipSaldo, pausa, garantirTerminal, rodar, salvar, botoes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 16 — `js/85-partes-juntar.js` (era `app/ferramentas/ai-studio/js/partes-juntar.js`, 108 linhas)

```text
Crie js/85-partes-juntar.js. Ele faz: AI Studio — partes-juntar.js · ✂️ DIVIDIR e 🧩 JUNTAR, DENTRO do chat (06/12) Substitui a 🧰 Ferramentas (que abria páginas HTML separadas e ficava branca). Tudo aqui é JS do próprio AI Studio — abre em qualquer lugar. ✂️ Dividir: texto/arquivo grande → partes do tamanho que você escolhe →.
No app original ele tinha estas funções/partes: toast, esc, lerTam, gravarTam, dividir, pCaixa, baixar, copiar, abrir, pintar, digitou, mudou, clique, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 17 — `js/90-pc-acoes.js` (era `app/ferramentas/ai-studio/js/pc-acoes.js`, 116 linhas)

```text
Crie js/90-pc-acoes.js. Ele faz: AI Studio — pc-acoes.js (01/12) ⚡ AÇÕES NO TERMINAL, num toque — o "terminal completo" do Laboratório, dentro do AI Studio: 📱 Celular (Termux): 🧰 Verificar e instalar · 🦙 Ligar Ollama · 🦙 Modelos · 🗣 Voz Francisco · 🧹 Faxina do celular · 📦 Kits 💻 PC: 🧰 Verificar e instalar · 🦙 Ligar Ollama · 🦙 Modelos · 🩺 Saúde do PC · 🧹 Limpar temporários / cache do npm · 📦 Kits.
No app original ele tinha estas funções/partes: $id, toast, pausa, ligado, mandar, escrever, b64, kit, escreverArquivo, precisaLigado, barra.
Ele chamava estes endereços: kits/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 18 — `js/91-pc-extras.js` (era `app/ferramentas/ai-studio/js/pc-extras.js`, 389 linhas)

```text
Crie js/91-pc-extras.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: $id, tokenTerm, virouPC, acharTerminalPC, fim, sondar, esc, lerPref, gravarPref, toast, decodificar, fotoEmTexto, carregarTesseract, ocr, registrar, tabelaDesempenho, vozNatural, limparTexto.
Ele chamava estes endereços: http://127.0.0.1:7790/falar. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 19 — `js/92-ponte-pai.js` (era `app/ferramentas/ai-studio/js/ponte-pai.js`, 28 linhas)

```text
Crie js/92-ponte-pai.js. Ele faz: 🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12 Fala a mesma "língua" do Meu Chat: avisa {labChatPronto:true} quando abre e recebe {labMsg:{texto, juntar}} para pôr o texto na caixa. Também recebe {aisTexto:'...'}.
No app original ele tinha estas funções/partes: colar, avisar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 20 — `js/93-previa-viva.js` (era `app/ferramentas/ai-studio/js/previa-viva.js`, 128 linhas)

```text
Crie js/93-previa-viva.js. Ele faz: AI Studio — previa-viva.js (11/12-A) · 👁 PRÉVIA QUE RODA PROJETO MODULAR Pega TODOS os arquivos do projeto e monta UMA página que roda sozinha: - CSS (com imagens/fontes de dentro), scripts normais, na ordem do index; - módulos (import/export) que chamam outros módulos — inclusive .ts/.tsx/.jsx;.
No app original ele tinha estas funções/partes: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, bin.
Ele chamava estes endereços: dados/x.json. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 21 — `js/94-receitas-guardar.js` (era `app/ferramentas/ai-studio/js/receitas-guardar.js`, 128 linhas)

```text
Crie js/94-receitas-guardar.js. Ele faz: 💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e no Jurídico (15/12) ☁️ Nuvem: um arquivo só (receitas/minhas-receitas.json) no SEU repositório PRIVADO do GitHub (sk-dados), o mesmo do "☁️ Repositório" dos apps. Qualquer app puxa as mesmas receitas. Mandar e puxar SOMAM: nada some. 📋 Copiar · 📤 Compartilhar · ⬇ Baixar: para quando o celular não deixa baixar.
No app original ele tinha estas funções/partes: cfg, salvarCfg, temToken, esc, enc, dec, limpo, juntar, base, lerNuvem, mandarNuvem, auto, copiarTexto, copiarVelho, baixar, compartilhar, painel, nomeArq.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 22 — `js/95-receitas-leitor.js` (era `app/ferramentas/ai-studio/js/receitas-leitor.js`, 113 linhas)

```text
Crie js/95-receitas-leitor.js. Ele faz: receitas-leitor.js (13/12-A) · 📜 lê receita de QUALQUER jeito que a IA mandar Aceita: o .json do AI Studio · JSON "torto" da Monica/Claude (com ```json, comentários, vírgula sobrando, aspas curvas, {"receitas":[…]}, "script"/ "codigo"/"content" no lugar de "code") · texto com vários ```python ··· ```.
No app original ele tinha estas funções/partes: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 23 — `js/96-receitas-prontas.js` (era `app/ferramentas/ai-studio/js/receitas-prontas.js`, 15 linhas)

```text
Crie js/96-receitas-prontas.js. Ele faz: AI Studio — receitas-prontas.js (13/12): as receitas que já vêm dentro.
No app original ele tinha estas funções/partes: escolher, abrir_pasta, garantir, limpar, trecho, data_br, pedir_chave, http, escolher_modelo, perguntar_ia, pegar_projeto, linha_de, padrao, existe, sec, roda.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 24 — `js/97-receitas.js` (era `app/ferramentas/ai-studio/js/receitas.js`, 431 linhas)

```text
Crie js/97-receitas.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: $id, toast, esc, pausa, ler, gravar, tipoDe, ehJsDePagina, nomeDe, noPC, temTerminal, ehCel, ligado, ligarTerminal, precisa, linhaInstalar, comandoDe, caixaSaida.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 25 — `js/98-repo-ais.js` (era `app/ferramentas/ai-studio/js/repo-ais.js`, 26 linhas)

```text
Crie js/98-repo-ais.js. Ele faz: AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda o backup (conversas, memória, abas de código, ajustes — SEM as chaves); 📋 mostra só a lista; ⬇ traz o que você escolher e junta aqui.
No app original ele tinha estas funções/partes: dia.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 26 — `js/98-rodar-projeto.js` (era `app/ferramentas/ai-studio/js/rodar-projeto.js`, 261 linhas)

```text
Crie js/98-rodar-projeto.js. Ele faz: ▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12) Um lugar só para jogar o código MODULAR (um .zip, vários arquivos ou uma pasta) e: • ▶ SERVIR (abrir rodando, como na Replit): - no PC: os arquivos vão para C:\Mini-SK\NOME e abrem pelo próprio programa (não precisa de Python);.
No app original ele tinha estas funções/partes: toast, pausa, termuxLigado, _pausa, _aviso, _grande, nomeProj, esc, b64u8, ler, cacaBug, doCacaBug, juntar, achar, dataUri, cssCom, servirPC, servirTermux.
O original usava as bibliotecas react, react-dom: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: kits/servir.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 27 — `js/98-saldo-comum.js` (era `app/ferramentas/ai-studio/js/saldo-comum.js`, 98 linhas)

```text
Crie js/98-saldo-comum.js. Ele faz: 💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12) - Você coloca QUANTO DE CRÉDITO pôs em cada IA (ex.: US$ 5 no Claude). - A cada resposta: quanto custou (pelos tokens que a própria IA informa) e QUANTO AINDA RESTA. - 🔄 "Buscar preços de hoje": pega a tabela pública do OpenRouter (sem chave). Se não der, usa a tabela daqui.
No app original ele tinha estas funções/partes: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc, painel, pintar.
Ele chamava estes endereços: https://openrouter.ai/api/v1/models. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 28 — `js/98-sk-repo.js` (era `app/ferramentas/ai-studio/js/sk-repo.js`, 90 linhas)

```text
Crie js/98-sk-repo.js. Ele faz: ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do GitHub UMA vez, e: • ⬆ Mandar: guarda uma cópia (backup ou projeto) num repositório PRIVADO seu (sk-dados), numa pasta por app; • 📋 A lista: aparece só o NOME, o tamanho — nada é baixado, nada fica guardado no aparelho;.
No app original ele tinha estas funções/partes: ler, gravar, esc, tam, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar, msg, lista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 29 — `js/98-tela-compacta.js` (era `app/ferramentas/ai-studio/js/tela-compacta.js`, 26 linhas)

```text
Crie js/98-tela-compacta.js. Ele faz: AI Studio — tela-compacta.js (06/12-J) Mais espaço para ver a conversa no celular: - a linha de opções (🌐 Web · 🔊 Ler · 🔀 Proxy · 🌡 criatividade · 📏 tamanho) fica escondida atrás do botão ⚙️ ao lado do ✂️ (toca e aparece; toca de novo e some). Lembra a escolha.
No app original ele tinha estas funções/partes: aberto, aplicar, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 30 — `js/98-terminal-chat.js` (era `app/ferramentas/ai-studio/js/terminal-chat.js`, 72 linhas)

```text
Crie js/98-terminal-chat.js. Ele faz: AI Studio — terminal-chat.js (06/12-I) · ⌨️ TERMINAL NO CHAT (liga e desliga) Ligado: o terminal (Termux no celular / cmd no PC) abre embaixo do chat e cada código de comando que a IA mandar ganha o botão ▶ Rodar no terminal. Depois, ↩ Saída manda o que apareceu no terminal de volta para a caixa do chat.
No app original ele tinha estas funções/partes: $id, toast, ligadoModo, comandos, rodar, enfeitar, aplicar, trocar, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 31 — `js/98-terminal-claro.js` (era `app/ferramentas/ai-studio/js/terminal-claro.js`, 23 linhas)

```text
Crie js/98-terminal-claro.js. Ele faz: AI Studio — terminal-claro.js (21/12-X) 1) No tema CLARO o terminal fica claro também (antes era sempre preto). 2) Botão ⤢ no terminal: tela cheia / metade (no celular, a metade era pouco).
No app original ele tinha estas funções/partes: botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 32 — `js/98-voz-ais.js` (era `app/ferramentas/ai-studio/js/voz-ais.js`, 21 linhas)

```text
Crie js/98-voz-ais.js. Ele faz: AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat. Usa a IA escolhida aqui, o SEU System prompt, a voz do ⏱ (Francisco/Francisca) e mede o 💳 gasto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 33 — `js/98-voz-conversa.js` (era `app/ferramentas/ai-studio/js/voz-conversa.js`, 202 linhas)

```text
Crie js/98-voz-conversa.js. Ele faz: 🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12) Igual ao do jurídico: botão grandão com as ondas; você fala, ela responde FALANDO (a voz natural do app: Francisco/Francisca ou a melhor do aparelho) e volta a escutar sozinha. Só para quando você diz "pode parar", "chega", "tchau" — ou toca em ⏹.
No app original ele tinha estas funções/partes: cfg, gravar, usarGravador, esc, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar, sistema, mudar, bolha, mini.
Ele chamava estes endereços: https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 34 — `js/98-zip-indice.js` (era `app/ferramentas/ai-studio/js/zip-indice.js`, 50 linhas)

```text
Crie js/98-zip-indice.js. Ele faz: 📑 Índice do zip — AI Studio (04/12) Antes de mandar um projeto .zip para a IA, mostra a lista dos arquivos com o tamanho (em tokens) e você marca só o que precisa. Mandar menos = gastar menos. Também dá para mandar só o índice (a árvore) e pedir os arquivos depois.
No app original ele tinha estas funções/partes: tok, visiveis, total, pintar, fim.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 35 — `js/98-juntar.js` (era `app/ferramentas/ai-studio/kits/juntar.py`, 67 linhas)

```text
Crie js/98-juntar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: juntar, ler, css, img.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 36 — `js/98-organizar.js` (era `app/ferramentas/ai-studio/kits/organizar.py`, 466 linhas)

```text
Crie js/98-organizar.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: tipo_de, humano, onde, prioridade, ler_log, gravar_log, dentro, mover, resumo_hash, examinar, separar, arrumar_download, desfazer, revisar_info, apagar_copias, Pagina, log_message, responder.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 37 — `js/98-servir.js` (era `app/ferramentas/ai-studio/kits/servir.py`, 119 linhas)

```text
Crie js/98-servir.js. Ele faz: -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head, end_headers, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 38 — `js/98-voz-francisco.js` (era `app/ferramentas/ai-studio/kits/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 39 — `js/98-segredos.js` (era `app/ferramentas/ai-studio/lib/segredos.js`, 47 linhas)

```text
Crie js/98-segredos.js. Ele faz: 🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat, na IA nem na nuvem. Usado pelo Meu Chat e pelo SK Jurídico HTML. - ehSecreta(chave): true se for a chave "service_role", "sb_secret_…", token "sbp_…" etc. (A palavra "service_role" fica ESCONDIDA dentro da chave eyJ…: é preciso abrir a chave para ver.).
No app original ele tinha estas funções/partes: papelJwt, achar, tampar, ehSecreta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 40 — `js/98-analisador-corretor.js` (era `app/ferramentas/analisador-corretor.js`, 3 linhas)

```text
Crie js/98-analisador-corretor.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 1 (2).html.
No app original ele tinha estas funções/partes: exemplo, inputs, escolhe.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models/gemini-pro:generateContent?key=${this.aiKey}, https://api.openai.com/v1/chat/completions, https://api.groq.com/openai/v1/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 41 — `js/98-analisador-projeto.js` (era `app/ferramentas/analisador-projeto.js`, 3 linhas)

```text
Crie js/98-analisador-projeto.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: AnalisadorProjeto-1.html.
No app original ele tinha estas funções/partes: analyze, runAnalysis, detectRoot, buildStats, buildTree, extBadge, printTree, buildPlano, buildCommands, buildFilesContent, detectTechs, describeStructure, getKeyFiles, guessFunction, getDeps, getScripts, getObservations, copyEl.
Ele chamava estes endereços: https://registry.npmjs.org/${pkg}/latest. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 42 — `js/98-analisador-universal.js` (era `app/ferramentas/analisador-universal.js`, 3 linhas)

```text
Crie js/98-analisador-universal.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: handleFileInput, importZip, handleFolderInput, tryDecodeText, renderTree, buildTree, renderNode, countFiles, toggleFolder, expandAll, collapseAll, filterFiles, getFileIcon, formatSize, openFile, closeTab, renderTabs, renderEditor.
O original usava as bibliotecas @capacitor/cli: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 43 — `js/98-backup-pc.js` (era `app/ferramentas/backup-pc.js`, 3 linhas)

```text
Crie js/98-backup-pc.js. Ele faz: Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório.
No app original ele tinha estas funções/partes: desligar, rol, humano, log, paresTodos, parGuardar, parApagar, permissao, pintarEscolhas, escolher, listar, lerRegistro, gravarRegistro, existeNoDestino, calcular, copiarUm, executar, olhar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 44 — `js/98-banco-neon.js` (era `app/ferramentas/banco-neon.js`, 3 linhas)

```text
Crie js/98-banco-neon.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
No app original ele tinha estas funções/partes: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, mostrarModelo, traduzir, listar, grade, cel, nomeSeguro, ver, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 45 — `js/98-caca-sql.js` (era `app/ferramentas/caca-sql.js`, 3 linhas)

```text
Crie js/98-caca-sql.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: caca-sql.html.
No app original ele tinha estas funções/partes: processarZip, criarBloco, copiar, escapar, escaparHTML, mostrarStatus, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 46 — `js/98-catalogador.js` (era `app/ferramentas/catalogador.js`, 3 linhas)

```text
Crie js/98-catalogador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Catalogador-de-Codigos.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 47 — `js/98-cesta-ideias.js` (era `app/ferramentas/cesta-ideias.js`, 3 linhas)

```text
Crie js/98-cesta-ideias.js. Ele faz: Ferramenta do Caça-Bug 2.36 (23/12).
No app original ele tinha estas funções/partes: aviso, abrirDB, guardar, ler, salvar, pintarOnde, carregarZip, novoId, porArquivos, tam, pintar, profundidades, blocosJS, tenta, fecha, blocosCSS, blocosMD, blocosDe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 48 — `js/98-chaves.js` (era `app/ferramentas/chaves.js`, 3 linhas)

```text
Crie js/98-chaves.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
No app original ele tinha estas funções/partes: aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar, testar, hoje, baixar, inputs, escolhe.
Ele chamava estes endereços: http://127.0.0.1:, https://corsproxy.io/?. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 49 — `js/98-cirurgiao-juridico.js` (era `app/ferramentas/cirurgiao-juridico.js`, 3 linhas)

```text
Crie js/98-cirurgiao-juridico.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 8 (2).html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 50 — `js/98-cirurgiao.js` (era `app/ferramentas/cirurgiao.js`, 3 linhas)

```text
Crie js/98-cirurgiao.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: esc, fmtB, fmtN, usd, agora, pausa, tokensDe, extDe, decode, pareceBinario, inflate, lerZip, CRC, crc32, escreverZip, baixar, copiar, status.
Ele chamava estes endereços: ${c.base}/models/${encodeURIComponent(c.modelo)}:generateContent, ${c.base}/messages, ${c.base}/chat/completions, https://registry.npmjs.org/, https://registry.npmjs.org/-/v1/search?size=20&text=, https://pypi.org/pypi/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 51 — `js/98-colador-links.js` (era `app/ferramentas/colador-links.js`, 3 linhas)

```text
Crie js/98-colador-links.js. Ele faz: Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório.
No app original ele tinha estas funções/partes: desligar, rol, uid, ler, gravar, nomeLista, nomeDe, pintar, fixar, tirar, mover, recarregar, pintarJanela, iniciar, montar, salvar, daLista, contar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 52 — `js/98-colecionador-comandos.js` (era `app/ferramentas/colecionador-comandos.js`, 3 linhas)

```text
Crie js/98-colecionador-comandos.js. Ele faz: Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório.
No app original ele tinha estas funções/partes: desligar, rol, req, QR8bitByte, QRBitBuffer, QRPolynomial, QRRSBlock, QRCode, esc, semAcento, uid, toast, ler, salvar, copiar, adivinhar, desenharFiltros, desenhar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 53 — `js/98-colecionador-receitas.js` (era `app/ferramentas/colecionador-receitas.js`, 3 linhas)

```text
Crie js/98-colecionador-receitas.js. Ele faz: Ferramenta do Caça-Bug 2.22.
No app original ele tinha estas funções/partes: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar, crc, esc, gravar, aviso, arqDe, trazer, pintar, escolhidas.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 54 — `js/98-comparador-versoes.js` (era `app/ferramentas/comparador-versoes.js`, 3 linhas)

```text
Crie js/98-comparador-versoes.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 5.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 55 — `js/98-conversor-imagem.js` (era `app/ferramentas/conversor-imagem.js`, 3 linhas)

```text
Crie js/98-conversor-imagem.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (conversor imagem.html).
No app original ele tinha estas funções/partes: carregarImagem, setModo, processar, fazerOCR, fazerComprimir, setProgresso, copiarTexto, baixarImagem, limpar, formatBytes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 56 — `js/98-corretor-auto.js` (era `app/ferramentas/corretor-auto.js`, 3 linhas)

```text
Crie js/98-corretor-auto.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Corretor Autom#U00e1tico .html.
No app original ele tinha estas funções/partes: handleFile, generateFixes, generateJSFixes, getData, generateJSONFixes, generateHTMLFixes, displayResults, switchTab, toggleFix, updateSelectedCount, selectAllFixes, deselectAllFixes, selectAutoFixes, applySelectedFixes, displayApplyResults, downloadCorrectedFiles, downloadCorrectionReport, previewFile.
Ele chamava estes endereços: /api/data. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 57 — `js/98-dashboard-projeto.js` (era `app/ferramentas/dashboard-projeto.js`, 3 linhas)

```text
Crie js/98-dashboard-projeto.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Dashboard.html).
No app original ele tinha estas funções/partes: handleFile, analyzeProjectForMonitoring, updateDashboard, switchTab, refreshDashboard.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 58 — `js/98-debug-visual.js` (era `app/ferramentas/debug-visual.js`, 3 linhas)

```text
Crie js/98-debug-visual.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Debug Visual.html).
No app original ele tinha estas funções/partes: handleFile, analyzeProject, analyzeConfig, analyzeDependencies, analyzeEndpoints, analyzeReplitBindings, analyzeErrors, analyzeDataFlow, analyzeSecurity, displayResults, switchTab, calculateHealth, exportReport, downloadFile, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 59 — `js/98-dependencias.js` (era `app/ferramentas/dependencias.js`, 3 linhas)

```text
Crie js/98-dependencias.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 3 (2).html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 60 — `js/98-desembrulhar.js` (era `app/ferramentas/desembrulhar.js`, 3 linhas)

```text
Crie js/98-desembrulhar.js. Ele faz: Ferramenta do Caça-Bug — vinda do Laboratório (16/11).
No app original ele tinha estas funções/partes: ehHTML, pareceB64, deB64, tituloDe, procurarNoJS, andar, procurar, rec, desembrulhar, add, tela, rodar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 61 — `js/98-destravar-html.js` (era `app/ferramentas/destravar-html.js`, 3 linhas)

```text
Crie js/98-destravar-html.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 62 — `js/98-dissecador.js` (era `app/ferramentas/dissecador.js`, 3 linhas)

```text
Crie js/98-dissecador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dissecador.html.
No app original ele tinha estas funções/partes: aviso, baixar, tamanho, tipoDe, quemConversa, topoJ, abrirArquivo, abrirZip, carregar, gerarIndice, palavra, rastrear, dissecar, analisar, pintar, irPara, cabecalho, copiar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 63 — `js/98-dividir-juntar.js` (era `app/ferramentas/dividir-juntar.js`, 3 linhas)

```text
Crie js/98-dividir-juntar.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: dividir-juntar.html.
No app original ele tinha estas funções/partes: baixar, log, ext, b64, norm, lerProjeto, juntar, achar, dataUri, cssDentro, dividir, num, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 64 — `js/98-extrator-regras.js` (era `app/ferramentas/extrator-regras.js`, 3 linhas)

```text
Crie js/98-extrator-regras.js. Ele faz: Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório.
No app original ele tinha estas funções/partes: desligar, rol, nota, tipoSugerido, deCodigo, deJSON, anda, deTexto, ehTitulo, deDocx, lerUm, processar, visiveis, pintar, pega, resumir, levar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 65 — `js/98-faxina-sk.js` (era `app/ferramentas/faxina-sk.js`, 3 linhas)

```text
Crie js/98-faxina-sk.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Faxina-SK (1)_corrigido.html).
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 66 — `js/98-gerador-eas.js` (era `app/ferramentas/gerador-eas.js`, 3 linhas)

```text
Crie js/98-gerador-eas.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: switchTab, autoId, atualizar, importarProjeto, preencherDados, gerarTudo, renderArquivos, copiar, exportarZip, fileIcon, esc, escHtml, loadJSZ.
O original usava as bibliotecas @capacitor/cli: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 67 — `js/98-gerador-relatorio.js` (era `app/ferramentas/gerador-relatorio.js`, 3 linhas)

```text
Crie js/98-gerador-relatorio.js. Ele faz: Ferramenta do Caça-Bug 2.36 (23/12).
No app original ele tinha estas funções/partes: handleFile, getFileType, displayReport, filterFiles, viewFile, analyzeFile, downloadFile, downloadCurrentFile, copyCurrentFile, closeModal, exportReport, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 68 — `js/98-gerar-apk-eas.js` (era `app/ferramentas/gerar-apk-eas.js`, 3 linhas)

```text
Crie js/98-gerar-apk-eas.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (GerarAPK.html).
No app original ele tinha estas funções/partes: loadZip, processZipFile, autoSlug, autoPackage, selectBuild, generateFiles.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 69 — `js/98-iara-mapeador.js` (era `app/ferramentas/iara-mapeador.js`, 3 linhas)

```text
Crie js/98-iara-mapeador.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (map 22 (3) (2).html).
No app original ele tinha estas funções/partes: resizeCanvas, loadFiles, loadZip, loadTarGz, loadTar, isCodeFile, addFile, finishLoading, parseImports, resolveImportedBy, resolveImport, detectCycles, dfs, buildNodes, layoutGraph, simulateForce, draw, drawEdge.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 70 — `js/98-imagem.js` (era `app/ferramentas/imagem.js`, 3 linhas)

```text
Crie js/98-imagem.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
No app original ele tinha estas funções/partes: fmt, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar, trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 71 — `js/98-juntador-plus.js` (era `app/ferramentas/juntador-plus.js`, 3 linhas)

```text
Crie js/98-juntador-plus.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: esc, fmt, ICO, por, adicionar, render, log, pega, resolver, acha, b64, rola, opcoesCor, corrigir, semChiclete, diagnosticar, embutirPagina, abrir.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 72 — `js/98-juntar-mds.js` (era `app/ferramentas/juntar-mds.js`, 3 linhas)

```text
Crie js/98-juntar-mds.js. Ele faz: Ferramenta do Caça-Bug 2.36 (23/12).
No app original ele tinha estas funções/partes: aviso, ler, gravar, tema, ehMd, natural, carregarJSZip, receber, desenhar, ancora, juntar, nomeArq, copiarTexto, montarP.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 73 — `js/98-voz-francisco.js` (era `app/ferramentas/kits/voz-francisco.py`, 134 linhas)

```text
Crie js/98-voz-francisco.js. Ele faz: !/usr/bin/env python3 -*- coding: utf-8 -*-.
No app original ele tinha estas funções/partes: _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 74 — `js/98-laboratorio-html.js` (era `app/ferramentas/laboratorio-html.js`, 3 linhas)

```text
Crie js/98-laboratorio-html.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Laboratorio-HTML (5).html).
No app original ele tinha estas funções/partes: esc, msg, nome, resumo, marcar, naFonte, noPalco, palco, textoLimpo, carregar, montarParaVer, ler, mostrar, destacar, tirarRealce, ligarToque, alvoDe, bloqueia.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/, https://api.anthropic.com/v1/messages. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 75 — `js/98-leitor-backup.js` (era `app/ferramentas/leitor-backup.js`, 3 linhas)

```text
Crie js/98-leitor-backup.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 76 — `js/98-leitor-md.js` (era `app/ferramentas/leitor-md.js`, 3 linhas)

```text
Crie js/98-leitor-md.js. Ele faz: Ferramenta do Caça-Bug 2.31 (17/12).
No app original ele tinha estas funções/partes: ESC, mdHtml, inl, fechar, mostrar, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 77 — `js/98-leitor.js` (era `app/ferramentas/leitor.js`, 3 linhas)

```text
Crie js/98-leitor.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: leitor-universal.html.
No app original ele tinha estas funções/partes: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS, fmtDate, formatBytes, infoBox.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 78 — `js/98-limpa-projeto.js` (era `app/ferramentas/limpa-projeto.js`, 3 linhas)

```text
Crie js/98-limpa-projeto.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: esc, fmt, pausa, indiceZip, u64, bytesDe, analisar, resolver, tentar, pintar, soma.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 79 — `js/98-mapeador.js` (era `app/ferramentas/mapeador.js`, 3 linhas)

```text
Crie js/98-mapeador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: mapeador.html.
No app original ele tinha estas funções/partes: redimensionar, norm, dorme, abrir, lerAliases, tem, importsDe, ehLocal, resolver, classe, icone, cor, selo, montar, arrumar, aplicarFiltro, listar, chipLista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 80 — `js/98-markdown.js` (era `app/ferramentas/markdown.js`, 3 linhas)

```text
Crie js/98-markdown.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
No app original ele tinha estas funções/partes: loadFile, readFile, render, buildTOC, bindCodeCopies, copySection, copySectionMD, extractText, extractMarkdownSection, exportHTML, toggleSearch, clearSearch, doSearch, walkAndHighlight, searchKey, toggleTOC, escapeHTML, escapeAttr.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 81 — `js/98-medidor-imagem.js` (era `app/ferramentas/medidor-imagem.js`, 3 linhas)

```text
Crie js/98-medidor-imagem.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Medidor de Imagem.html).
No app original ele tinha estas funções/partes: fmt, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 82 — `js/98-meu-caminho.js` (era `app/ferramentas/meu-caminho.js`, 3 linhas)

```text
Crie js/98-meu-caminho.js. Ele faz: Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório.
No app original ele tinha estas funções/partes: desligar, rol, pintar, reg, qualProv, cfg, jeito, promptDe, modelo, explicar, perguntar, lista, status, chaveDigitada, naoReconheci, texto, pedido, ics.
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models?key=, https://api.groq.com/openai/v1/models, https://openrouter.ai/api/v1/models, https://generativelanguage.googleapis.com/v1beta/models/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 83 — `js/98-monta-projeto.js` (era `app/ferramentas/monta-projeto.js`, 3 linhas)

```text
Crie js/98-monta-projeto.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: esc, limpa, ehTexto, por, extrair, atual, pintar, mover, renomear, principal, resolver, refsDe, relatorio, b64, dataUrl, embutir, abrirPagina, juntar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 84 — `js/98-montador-universal.js` (era `app/ferramentas/montador-universal.js`, 3 linhas)

```text
Crie js/98-montador-universal.js. Ele faz: Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório.
No app original ele tinha estas funções/partes: desligar, rol.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 85 — `js/98-montador.js` (era `app/ferramentas/montador.js`, 3 linhas)

```text
Crie js/98-montador.js. Ele faz: Ferramenta do Caça-Bug 2.41 (24/12).
No app original ele tinha estas funções/partes: solto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 86 — `js/98-montar.js` (era `app/ferramentas/montar.py`, 81 linhas)

```text
Crie js/98-montar.js. Ele faz: Monta ferramentas/*.js do Caça-Bug a partir dos HTML originais (sem mexer neles). Uso: python3 montar.py   (os originais ficam em /home/claude/cacabug-fontes e /home/claude).
No app original ele tinha estas funções/partes: fim_body, inserir_antes, libs_locais, importFiles.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 87 — `js/98-oficina-v4.js` (era `app/ferramentas/oficina-v4.js`, 3 linhas)

```text
Crie js/98-oficina-v4.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: SK v4.html.
No app original ele tinha estas funções/partes: showSection, showLoader, hideLoader, processZip, loadFromGitHub, renderFileList, checkSingleFileIsDirty, openFile, filterFiles, saveCurrentFileChanges, downloadModifiedZip, setExtractorUrl, fetchViaProxy, runWebExtractor, showExtSubTab, renderExtractorOverview, renderExtractorScripts, renderExtractorText.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 88 — `js/98-playground.js` (era `app/ferramentas/playground.js`, 3 linhas)

```text
Crie js/98-playground.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Playground 10.html.
No app original ele tinha estas funções/partes: App, updateLineNumbers, saveCurrentTab, loadEditorContent, switchTab, updateTabs, switchMode, startQuickEdit, applyQuickEdit, cancelQuickEdit, togglePreviewSize, buildDocument, run, updatePreview, toggleAuto, autoSave, getSnippets, setSnippets.
Ele chamava estes endereços: https://api.openai.com/v1/chat/completions. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 89 — `js/98-porteiro.js` (era `app/ferramentas/porteiro.js`, 3 linhas)

```text
Crie js/98-porteiro.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Porteiro).
Ele chamava estes endereços: https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:11434/api/tags. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 90 — `js/98-preparador.js` (era `app/ferramentas/preparador.js`, 3 linhas)

```text
Crie js/98-preparador.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: preparador.html.
O original usava as bibliotecas electron, path, fs, http: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 91 — `js/98-preparar-prints.js` (era `app/ferramentas/preparar-prints.js`, 3 linhas)

```text
Crie js/98-preparar-prints.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (preparador.html).
No app original ele tinha estas funções/partes: trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64, reduzirTodas, converterBase64, copiarBase64, reduzirImagem, baixarImagem.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 92 — `js/98-procurar.js` (era `app/ferramentas/procurar.js`, 3 linhas)

```text
Crie js/98-procurar.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: procurar-substituir.html.
No app original ele tinha estas funções/partes: trocarAba, preencherAtalho, contarOcorrencias, fazerSubstituicao, copiarResultado, copiarMulti, usarComoEntrada, limparTudo, adicionarPar, removerPar, fazerMultiplo, limparMultiplo, atualizarHistorico, limparHistorico, escapeRegex, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 93 — `js/98-projeto-lab.js` (era `app/ferramentas/projeto-lab.js`, 3 linhas)

```text
Crie js/98-projeto-lab.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: esc, tick, fmtSize, fmtDate, normPath, dirname, basename, extOf, joinPath, hex, inflate, mask, lineFinder, parseLenientJSON, langOf, sniff, zipEntries, parsePax.
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, https://api.anthropic.com/v1/models?limit=100. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 94 — `js/98-pwa-builder.js` (era `app/ferramentas/pwa-builder.js`, 3 linhas)

```text
Crie js/98-pwa-builder.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Pwa 1bu.html).
No app original ele tinha estas funções/partes: toggleProjectOptions, updateIconPreview, generateManifest, generateSW, generateHTML, generateIconBlob, downloadFile, downloadManifest, downloadSW, downloadHTML, generateAll, showOutput, showAlert.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 95 — `js/98-pwa.js` (era `app/ferramentas/pwa.js`, 3 linhas)

```text
Crie js/98-pwa.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Pwa 2 (1).html.
No app original ele tinha estas funções/partes: mostrarToast, mudarAba, mostrarHistorico, fecharModal, API, Auth, carregarTemplate, gerarCodigoCustom, exemplo, corrigirCodigo, refatorarCodigo, validarCodigo, formatarCodigo, analisarCodigo, salvarArquivo, salvarHistorico, carregarHistorico, renderizarHistorico.
O original usava as bibliotecas express: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 96 — `js/98-raio-x-pasta.js` (era `app/ferramentas/raio-x-pasta.js`, 3 linhas)

```text
Crie js/98-raio-x-pasta.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: esc, fmt, pausa, indiceZip, u64, bytesDe, SUSPEITO, montar, somar, linhaArq, pintar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 97 — `js/98-raiox-pacotes.js` (era `app/ferramentas/raiox-pacotes.js`, 3 linhas)

```text
Crie js/98-raiox-pacotes.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 9.html.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 98 — `js/98-raiox-zip.js` (era `app/ferramentas/raiox-zip.js`, 3 linhas)

```text
Crie js/98-raiox-zip.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: raio-x-zip-v25-11-A.html.
No app original ele tinha estas funções/partes: fmtB, u16, bytes, indice, nome, dadosDe, tampar, CRC, crc32, zipar, raioX, status, visitar, inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 99 — `js/98-raiox.js` (era `app/ferramentas/raiox.js`, 3 linhas)

```text
Crie js/98-raiox.js. Ele faz: Ferramenta do Caça-Bug — vinda do Laboratório (16/11).
No app original ele tinha estas funções/partes: mascara, examinar, tam, tem, inflar, textoAscii, examinarExe, busca, temTexto, tela, mostrar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 100 — `js/98-recorta-monta.js` (era `app/ferramentas/recorta-monta.js`, 3 linhas)

```text
Crie js/98-recorta-monta.js. Ele faz: Ferramenta do Caça-Bug 2.36 (23/12).
No app original ele tinha estas funções/partes: aviso, salvarMont, carregarZip, fechaChave, pedacos, add, pintarProj, verArquivo, etiqueta, sugerido, levar, pintarMont, editar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 101 — `js/98-restaurador.js` (era `app/ferramentas/restaurador.js`, 3 linhas)

```text
Crie js/98-restaurador.js. Ele faz: Ferramenta do Caça-Bug 2.9 — veio do AI Studio (estava solta lá, sem falar com nada).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 102 — `js/98-scanner-pro.js` (era `app/ferramentas/scanner-pro.js`, 3 linhas)

```text
Crie js/98-scanner-pro.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: 7.html.
No app original ele tinha estas funções/partes: inputs, escolhe.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 103 — `js/98-sem-chiclete.js` (era `app/ferramentas/sem-chiclete.js`, 3 linhas)

```text
Crie js/98-sem-chiclete.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: rola, esc, analisar, consertar, pintar, baixar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 104 — `js/98-sk-mapa.js` (era `app/ferramentas/sk-mapa.js`, 3 linhas)

```text
Crie js/98-sk-mapa.js. Ele faz: Caça-Bug — SK Mapa 27/12-E.
No app original ele tinha estas funções/partes: desligar, rol, _listar, _falar, Voz, _cabecalhos, do_OPTIONS, _json, _pedido, do_GET, do_POST, _tratar, log_message.
Ele chamava estes endereços: https://api.github.com, https://generativelanguage.googleapis.com/v1beta/models/, https://api.anthropic.com/v1/messages, https://generativelanguage.googleapis.com/v1beta/models?pageSize=200, https://api.anthropic.com/v1/models?limit=100, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 105 — `js/98-testar-ia.js` (era `app/ferramentas/testar-ia.js`, 3 linhas)

```text
Crie js/98-testar-ia.js. Ele faz: Ferramenta do Caça-Bug 2.40 (24/12) — veio do Laboratório.
No app original ele tinha estas funções/partes: desligar, rol, anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, provedorDaChave, chave, mascarar, montarPedido, escolherIA, falarComIA.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 106 — `js/98-triagem.js` (era `app/ferramentas/triagem.js`, 3 linhas)

```text
Crie js/98-triagem.js. Ele faz: Ferramenta do Caça-Bug — gerada a partir do HTML original (não edite aqui; edite o original e rode montar.py).
No app original ele tinha estas funções/partes: renderLista, abrirConversa, conversaAtiva, renderMensagens, enviarMensagem, formatarHora, salvar, extOf, normPath, findPaths, compatible, sniffType, looksWindows, extForType, fnNames, computeSig, jaccard, speakerOf.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 107 — `js/98-tsx-para-html.js` (era `app/ferramentas/tsx-para-html.js`, 3 linhas)

```text
Crie js/98-tsx-para-html.js. Ele faz: Ferramenta do Caça-Bug 2.20 — veio do Mini SK (13/12).
No app original ele tinha estas funções/partes: esc, norm, achar, resolver, ehPacote, pacoteDe, carregarBabel, b64, visita, useSk, createRoot, fazerMapa, usadas, montar, aviso, desc, pulo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 108 — `js/98-um-por-um.js` (era `app/ferramentas/um-por-um.js`, 3 linhas)

```text
Crie js/98-um-por-um.js. Ele faz: Caça-Bug — SK Um por Um 24/12-T.
Ele chamava estes endereços: https://raw.githubusercontent.com/, /proxy/ia, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:7790/ping, http://127.0.0.1:7790/falar, http://127.0.0.1:11434/api/tags, https://api.github.com, dados/x.json, /pc/verificar, http://127.0.0.1:, /pc/preparar-exe. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 109 — `js/98-validador-api.js` (era `app/ferramentas/validador-api.js`, 3 linhas)

```text
Crie js/98-validador-api.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Validador C#U00f3digo e Api.html).
No app original ele tinha estas funções/partes: handleFile, validateCode, detectAPIs, displayResults, switchTab, openApiTest, testAPI, analyzeResponse, closeApiModal, escapeHtml.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 110 — `js/98-virar-app.js` (era `app/ferramentas/virar-app.js`, 3 linhas)

```text
Crie js/98-virar-app.js. Ele faz: Caça-Bug 2.43 — código mandado pelo Maikon em 26/12 (Virar-App.html).
Ele chamava estes endereços: https://api.github.com. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 111 — `js/98-zip.js` (era `app/js/20-zip.js`, 120 linhas)

```text
Crie js/98-zip.js. Ele faz: Caça-Bug — 20-zip.js (o mesmo do Mini SK) Lê e cria arquivos .zip SEM biblioteca externa (funciona offline). Usa o descompactador que já vem no navegador (DecompressionStream).
No app original ele tinha estas funções/partes: CRC_TABLE, crc32, streamThrough, read, write.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 112 — `js/98-projeto.js` (era `app/js/30-projeto.js`, 215 linhas)

```text
Crie js/98-projeto.js. Ele faz: Caça-Bug — 30-projeto.js Projetos: importar (.zip, arquivos soltos ou pasta), guardar no aparelho, escolher o projeto ativo e fazer o DIAGNÓSTICO RÁPIDO: - que tipo de projeto é (Replit, Vite/React, Expo, Capacitor, servidor, PWA);.
No app original ele tinha estas funções/partes: listar, pegar, entradasDe, guardar, escolher, apagar, arquivoZip, semExt, importarArquivos, texto, raizComum, mascara, examinarIndex, diagnostico, tem, consertarCaminhos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 113 — `js/98-ferramentas.js` (era `app/js/40-ferramentas.js`, 241 linhas)

```text
Crie js/98-ferramentas.js. Ele faz: Caça-Bug — 40-ferramentas.js Abre cada ferramenta (Cirurgião, Projeto Lab, Triagem, Perito…) DENTRO do app, sem mexer no jeito delas funcionarem: - entrega o projeto ativo automaticamente (não precisa importar de novo);.
No app original ele tinha estas funções/partes: REG, baixar, tenta, campo, comKit, lista, porId, esperarHub, olha, criarFrame, noFrame, alimentar, abrir, abrirComparacao, guardarRelatorio, entregar, nota, escolherFerramenta.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 114 — `js/98-organizar.js` (era `app/js/45-organizar.js`, 54 linhas)

```text
Crie js/98-organizar.js. Ele faz: Caça-Bug — 45-organizar.js Aba 🗂️ Organizar: pega o projeto em uso (aquela pasta "embolada") e devolve tudo separado — usa js/lib/organizar-core.js.
No app original ele tinha estas funções/partes: montar, analisar, num, zipar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 115 — `js/98-limpo.js` (era `app/js/46-limpo.js`, 92 linhas)

```text
Crie js/98-limpo.js. Ele faz: Caça-Bug 1.4 — 46-limpo.js · 🧼 ZIP LIMPO (16/11) Projeto baixado da Replit vem com tudo: node_modules, .git, .cache, .local, .upm, restos da Replit, logs… e às vezes senhas (.env). Aqui você escolhe o que tirar e o Caça-Bug guarda uma CÓPIA limpa. O original NUNCA muda.
No app original ele tinha estas funções/partes: raizDe, medir, abrir, marcados, conta, gerar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 116 — `js/98-abrir-github.js` (era `app/js/47-abrir-github.js`, 220 linhas)

```text
Crie js/98-abrir-github.js. Ele faz: Caça-Bug 2.0 — 47-abrir-github.js (03/12) ▶ ABRIR O APP: roda um projeto guardado (HTML, como o jurídico) aqui dentro, sem servidor: os arquivos vão para um "disco de mentira" que o service worker entrega (vfs/<projeto>/...). Funciona no celular (página/APK) e no PC.
No app original ele tinha estas funções/partes: tipo, raizDe, escolherIndex, peso, swPronto, abrirApp, ler, mostrar, b64, slug, formGithub, fim, guardarGithub, passo, trabalhar, u8de64, trazerGithub, pintar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 117 — `js/98-repo.js` (era `app/js/48-repo.js`, 19 linhas)

```text
Crie js/98-repo.js. Ele faz: Caça-Bug — 48-repo.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO). ⬆ manda o PROJETO EM USO (.zip, sem senhas .env); 📋 só a lista; ⬇ traz o que escolher e vira projeto aqui.
No app original ele tinha estas funções/partes: dia.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 118 — `js/98-relatorios.js` (era `app/js/50-relatorios.js`, 50 linhas)

```text
Crie js/98-relatorios.js. Ele faz: Caça-Bug — 50-relatorios.js 📋 Relatórios guardados: cada análise fica salva no aparelho, com data, ferramenta e projeto. Não some quando você sai da ferramenta. Abrir · copiar · baixar · mandar (Drive/WhatsApp) · apagar.
No app original ele tinha estas funções/partes: guardar, listar, nomeArq, cabecalho, montar, zipTodos.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 119 — `js/98-comparar.js` (era `app/js/60-comparar.js`, 244 linhas)

```text
Crie js/98-comparar.js. Ele faz: Caça-Bug — 60-comparar.js ⚖️ Comparar versões: escolha 2 ou mais projetos guardados e veja - a tabela de RECURSOS por versão (IA, voz, PDF, Word, DJEN…) ✓ / — - arquivos: só numa, só na outra, mudaram, iguais.
No app original ele tinha estas funções/partes: raizComum, indice, difLinhas, soEm, comparar, textoRelatorio, bloco, montar, html, det, ligar, verDiferenca, mostra.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 120 — `js/98-ia.js` (era `app/js/70-ia.js`, 132 linhas)

```text
Crie js/98-ia.js. Ele faz: Caça-Bug — 70-ia.js · 🤖 IA O MEU CHAT aqui dentro: as suas chaves (Gemini, Groq, OpenRouter…), o 🦙 Ollama sozinho quando estiver ligado (no PC ou no Termux), voz, internet e fotos. Os botões 📎 colocam na caixa do chat o DIAGNÓSTICO, o PLANO, um RELATÓRIO.
No app original ele tinha estas funções/partes: quadro, mandar, esconderChaves, colar, precisaProjeto, CHAT_URL, carregarQuadro, por, trocarChat, acao, escolher, pintar, ajustarAltura, entregarAoChat, montar.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 121 — `js/98-terminal.js` (era `app/js/80-terminal.js`, 505 linhas)

```text
Crie js/98-terminal.js. Ele faz: Caça-Bug 1.4 — 80-terminal.js · 💻 TERMINAL DE VERDADE (16/11) O mesmo terminal do Laboratório (o que não cai): ▶ Ligar tudo · 🚀 Rodar · ⏹ Parar · 🦙 Ollama · 🗣 Voz Francisco · 🧰 Verificar e instalar · 🩺 Terminal parado? + 🔎 Análise (git log/diff, achar lixo, arquivos grandes, pacotes sem uso) e 🧼 Zip limpo.
No app original ele tinha estas funções/partes: espera, status, pst, carregarScript, carregarCss, prepararTela, escreverTela, enviar, tamanho, ligado, conectar, desconectar, copiar, nome, dentro, responder, corpo, andar.
O original usava as bibliotecas http, fs, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: ferramentas/kits/voz-francisco.py. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 122 — `js/98-janela-pc.js` (era `app/js/janela-pc.js`, 20 linhas)

```text
Crie js/98-janela-pc.js. Ele faz: 🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de 📱 cara de celular → 📟 média → 🖥 tela cheia, e voltar. Só aparece no programa .exe.
No app original ele tinha estas funções/partes: ler, por, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 123 — `js/98-chat-oficial.js` (era `app/js/lib/chat-oficial.js`, 3 linhas)

```text
Crie js/98-chat-oficial.js. Ele faz: O chat do Caça-Bug: SK Um por Um 24/12-T (econômico; 👁 mostra o que foi; no PC enxerga o terminal do programa).
Ele chamava estes endereços: https://raw.githubusercontent.com/, /proxy/ia, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:7790/ping, http://127.0.0.1:7790/falar, http://127.0.0.1:11434/api/tags, https://api.github.com, dados/x.json, /pc/verificar, http://127.0.0.1:, /pc/preparar-exe. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 124 — `js/98-expo-core.js` (era `app/js/lib/expo-core.js`, 192 linhas)

```text
Crie js/98-expo-core.js. Ele faz: expo-core.js — ☁️ Consertar um projeto EXPO para gerar APK pelo EAS Usado pelo Caça-Bug (Diagnóstico) e pelo Mini SK (painel ☁️ EAS). Junta o que os geradores antigos faziam separado (app.json, eas.json, autorizações, receita do GitHub) + limpeza da Replit, numa passada só.
No app original ele tinha estas funções/partes: json, raizDe, slugDe, ler, permissoes, tem, consertar, existe, tirarImg, limpa, base.
O original usava as bibliotecas fs: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 125 — `js/98-kits-embutidos.js` (era `app/js/lib/kits-embutidos.js`, 3 linhas)

```text
Crie js/98-kits-embutidos.js. Ele faz: Kits do terminal embutidos (gerado) — funcionam mesmo abrindo o Caça-Bug como arquivo.
No app original ele tinha estas funções/partes: achar_site, porta_da_pasta, abrir_janela, main, Pagina, __init__, send_head, end_headers, log_message, juntar, ler, css, img, tipo_de, humano, onde, prioridade, ler_log.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 126 — `js/98-organizar-core.js` (era `app/js/lib/organizar-core.js`, 347 linhas)

```text
Crie js/98-organizar-core.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: base, dir, ext, norm, slug, chaveConteudo, hash, assuntoDe, incompleto, ehModuloES, sintaxe, conversaColada, tentarConsertar, resumo, cortar, add, analisar, relatorio.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 127 — `js/98-plano-core.js` (era `app/js/lib/plano-core.js`, 171 linhas)

```text
Crie js/98-plano-core.js. Ele é uma parte de logica do app.
No app original ele tinha estas funções/partes: ext, uniq, normRota, arvore, andar, gerar, chave, dedup, temRota, tem, markdown, tab.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 128 — `js/98-sk-repo.js` (era `app/js/lib/sk-repo.js`, 90 linhas)

```text
Crie js/98-sk-repo.js. Ele faz: ☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12) Igual ao da Replit: você põe o token do GitHub UMA vez, e: • ⬆ Mandar: guarda uma cópia (backup ou projeto) num repositório PRIVADO seu (sk-dados), numa pasta por app; • 📋 A lista: aparece só o NOME, o tamanho — nada é baixado, nada fica guardado no aparelho;.
No app original ele tinha estas funções/partes: ler, gravar, esc, tam, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar, msg, lista.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 129 — `js/98-tema.js` (era `app/js/tema.js`, 44 linhas)

```text
Crie js/98-tema.js. Ele faz: 🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Maikon. Escuro (o de sempre) · Claro · Alto contraste (letra bem branca no preto) · Papel (sépia, cansa menos a vista). Cada app diz quais são as cores dele (window.TEMA_APP) e onde fica o botão 🎨. Fica guardado neste aparelho. Não muda nada do projeto, só as cores da tela.
No app original ele tinha estas funções/partes: ler, aplicar, menu, fora, botao.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 130 — `js/98-faxina.js` (era `electron/faxina.cjs`, 153 linhas)

```text
Crie js/98-faxina.js. Ele faz: 🧹 Faxina do computador — SK Jurídico para PC (27/11-X) Tudo em Node, dentro do programa (sem .bat e sem PowerShell). - analisar: espaço livre e o que mais ocupa nas pastas do usuário - repetidos: acha arquivos com o MESMO conteúdo (fica sempre 1 cópia, a mais antiga) e instaladores velhos.
No app original ele tinha estas funções/partes: PASTAS, log, livre, andar, hash, analisar, repetidos, lerIndice, mover, quarentena, devolver, esvaziar, temporarios, backup, fazer, ips, celular.
O original usava as bibliotecas http, fs, path, os, crypto: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: /api/. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 131 — `js/98-ponte.js` (era `electron/ponte.cjs`, 81 linhas)

```text
Crie js/98-ponte.js. Ele faz: Ponte de arquivos do Mini SK — no PC, o próprio programa liga (no celular, roda no Termux). Leva o projeto da árvore para ~/minisk/NOME e traz de volta o que o terminal criou (dist, arquivos novos…). Só o próprio celular enxerga (127.0.0.1) e só quem tem o código entra.
No app original ele tinha estas funções/partes: nomeProj, dentro, responder, corpo, andar.
O original usava as bibliotecas http, fs, path, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 132 — `js/98-terminal.js` (era `electron/terminal.cjs`, 100 linhas)

```text
Crie js/98-terminal.js. Ele faz: Terminal do computador para o Mini SK — fala o mesmo "idioma" do ttyd (o do Termux), então o painel 📱/💻 do Mini SK funciona sem mudar nada. Cada linha que você digita roda como um comando (cmd no Windows). Ctrl+C para o comando que está rodando. "cd" muda de pasta.
No app original ele tinha estas funções/partes: matar, iniciarTerminal, mandar, curto, prompt, trocarLinha, parar, expandir, rodar, tecla.
O original usava as bibliotecas ws, child_process, path, fs, os: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 133 — `js/98-saude.js` (era `electron/saude.cjs`, 159 linhas)

```text
Crie js/98-saude.js. Ele faz: 🩺 Saúde do computador — para o Mini SK para PC. Mostra, em português simples: espaço nos discos, memória, o que está usando as portas, as peças instaladas (Node, npm, Git, Ollama), o tamanho das pastas do Mini SK e o que dá para limpar. Também faz cópia de segurança (backup) dos projetos para outra pasta / HD externo.
No app original ele tinha estas funções/partes: rodar, tamanho, discos, nomesDosProgramas, portas, versao, analisar, apagarConteudo, limpar, backup, fecharPrograma.
O original usava as bibliotecas child_process, os, fs, path: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 134 — `js/98-voz.js` (era `electron/voz.cjs`, 85 linhas)

```text
Crie js/98-voz.js. Ele faz: 🗣 voz.cjs — a voz Francisco GRÁTIS, já DENTRO do programa do PC (não precisa de Python). Liga sozinha junto com o programa, em http://127.0.0.1:7790 — o mesmo endereço do voz-francisco.py, então os apps (Meu Chat, Assistente Jurídico…) usam igualzinho: ⚙️ → Voz → 🗣 Francisco. Usa a voz do Microsoft Edge (pacote msedge-tts). Precisa de internet. Só aceita pedidos deste PC.
No app original ele tinha estas funções/partes: umAudio, falar, vozes, cabecalhos, json, ligar.
O original usava as bibliotecas http, msedge-tts: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 135 — `js/98-preload-nav.js` (era `electron/preload-nav.cjs`, 4 linhas)

```text
Crie js/98-preload-nav.js. Ele faz: 🌐 o Navegador do Mini SK só pode pedir uma coisa ao programa: abrir a página no navegador do Windows.
O original usava as bibliotecas electron: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 136 — `js/98-preload.js` (era `electron/preload.cjs`, 6 linhas)

```text
Crie js/98-preload.js. Ele faz: Conta para o Mini SK que ele está no PC (terminal e ponte já ligados pelo programa).
No app original ele tinha estas funções/partes: arg.
O original usava as bibliotecas electron: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 137 — `js/98-mapa-rotas.js` (era `app/ferramentas/mapa-rotas.js`, 3 linhas)

```text
Crie js/98-mapa-rotas.js. Ele faz: Ferramenta do Caça-Bug 2.30 (16/12).
No app original ele tinha estas funções/partes: pintaTema, limparSegredos, juntar, mostrarArqs, normal, extrair, pegar, esc, situacao, montarMD, pintar, copiar, nomeArq, baixar.
No original isto era SERVIDOR com as rotas GET /api/x. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 138 — `js/98-raiox-projetos.js` (era `app/ferramentas/raiox-projetos.js`, 3 linhas)

```text
Crie js/98-raiox-projetos.js. Ele faz: Ferramenta do Caça-Bug 2.0 — vinda dos códigos do Maikon (caca3, 03/12). Original: Raio-X de Projetos (1).html.
No app original ele tinha estas funções/partes: extOf, isTextPath, stripRoot, newProject, addFile, countLines, projectFromZip, projectFromFolder, projectFromObject, isMap, isMinified, isBuildPath, scan, snippetAt, maskSecret, stripJsonComments, parseJsonLoose, dirOf.
O original usava as bibliotecas @neondatabase/serverless, express, @workspace/db, mammoth, react, vite, path, @replit/vite-plugin-runtime-error-modal: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
No original isto era SERVIDOR com as rotas GET /api/ementas, POST /api/ementas, POST /api/documentos, POST /api/importar, POST /api/ai/stream. Em HTML, troque por funções que guardam no aparelho (APP.guardar) ou que chamam a IA direto.
Ele chamava estes endereços: /api/documentos, /api/ementas/${id}, /api/export/docx, /api/ai/stream. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 139 — `js/98-ai-studio.js` (era `app/ferramentas/ai-studio/index.html`, 1958 linhas)

```text
Crie js/98-ai-studio.js. Ele faz: AI Studio PC — Título.
No app original ele tinha estas funções/partes: desligar, rol, est, uid, isMobile, escapeHtml, copyText, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb, marcarSalvo, save, carregarIdb, saveSoon, load.
Ele usa o que já foi criado em: js/98-segredos.js, js/91-pc-extras.js, js/90-pc-acoes.js, js/98-zip-indice.js, js/92-ponte-pai.js, js/15-baixar-seguro.js, js/93-previa-viva.js, js/98-rodar-projeto.js, js/35-editor-projeto.js, js/45-github-projeto.js, js/30-economico.js, js/98-saldo-comum.js, js/80-pacotes.js, js/98-voz-conversa.js, js/98-voz-ais.js, js/98-sk-repo.js, js/98-repo-ais.js, js/25-conversa-celular.js, js/85-partes-juntar.js, js/20-celular-firme.js, js/98-terminal-chat.js, js/96-receitas-prontas.js, js/95-receitas-leitor.js, js/65-md-vivo.js, js/94-receitas-guardar.js, js/97-receitas.js, js/40-ferramentas-extras.js, js/75-montar-app.js, js/55-juridico-motor.js, js/70-modo-juridico.js, js/98-tela-compacta.js, js/60-kits-terminal.js, js/10-ais-tudo.js, js/98-terminal-claro.js, js/50-isolado.js (pelo APP).
Ele chamava estes endereços: https://api.anthropic.com/v1/messages, http://127.0.0.1:, https://corsproxy.io/?, https://api.anthropic.com/v1/models?limit=100, https://google.serper.dev/search. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 140 — `js/98-um-por-um.js` (era `app/ferramentas/um-por-um/index.html`, 1794 linhas)

```text
Crie js/98-um-por-um.js. Ele faz: SK Um por Um — '+U.esc(cv.titulo)+'.
O original usava as bibliotecas react, react-dom: em HTML puro, use a versão de CDN (ou faça sem ela, se for simples).
Ele chamava estes endereços: https://raw.githubusercontent.com/, /proxy/ia, https://api.groq.com/openai/v1/audio/transcriptions, https://generativelanguage.googleapis.com/v1beta/models/gemini-2.5-flash:generateContent, http://127.0.0.1:7790/ping, http://127.0.0.1:7790/falar, http://127.0.0.1:11434/api/tags, https://api.github.com, dados/x.json, /pc/verificar, http://127.0.0.1:, /pc/preparar-exe. Em HTML, ligue cada um à função equivalente do módulo certo.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 141 — `js/98-app.js` (era `app/index.html`, 165 linhas)

```text
Crie js/98-app.js. Ele faz: Caça-Bug.
No app original ele tinha estas funções/partes: desligar, rol.
Ele usa o que já foi criado em: js/98-zip.js, js/98-projeto.js, js/98-cirurgiao.js, js/98-projeto-lab.js, js/98-analisador-universal.js, js/98-triagem.js, js/98-gerador-eas.js, js/98-raiox.js, js/98-desembrulhar.js, js/98-scanner-pro.js, js/98-analisador-corretor.js, js/98-corretor-auto.js, js/98-cirurgiao-juridico.js, js/98-dependencias.js, js/98-mapeador.js, js/98-dissecador.js, js/98-raiox-projetos.js, js/98-analisador-projeto.js, js/98-comparador-versoes.js, js/98-catalogador.js, js/98-raiox-zip.js, js/98-raiox-pacotes.js, js/98-leitor.js, js/98-dividir-juntar.js, js/98-procurar.js, js/98-preparador.js, js/98-pwa.js, js/98-oficina-v4.js, js/98-caca-sql.js, js/98-playground.js, js/98-chaves.js, js/98-banco-neon.js, js/98-leitor-backup.js, js/98-restaurador.js, js/98-markdown.js, js/98-imagem.js, js/98-tsx-para-html.js, js/98-monta-projeto.js, js/98-juntador-plus.js, js/98-sem-chiclete.js, js/98-destravar-html.js, js/98-limpa-projeto.js, js/98-raio-x-pasta.js, js/98-colecionador-receitas.js, js/98-validador-api.js, js/98-iara-mapeador.js, js/98-debug-visual.js, js/98-dashboard-projeto.js, js/98-porteiro.js, js/98-faxina-sk.js, js/98-gerar-apk-eas.js, js/98-laboratorio-html.js, js/98-virar-app.js, js/98-pwa-builder.js, js/98-preparar-prints.js, js/98-conversor-imagem.js, js/98-medidor-imagem.js, js/98-mapa-rotas.js, js/98-um-por-um.js, js/98-sk-mapa.js, js/98-leitor-md.js, js/98-cesta-ideias.js, js/98-montador.js, js/98-colador-links.js, js/98-backup-pc.js, js/98-meu-caminho.js, js/98-testar-ia.js, js/98-colecionador-comandos.js, js/98-montador-universal.js, js/98-extrator-regras.js, js/98-recorta-monta.js, js/98-juntar-mds.js, js/98-gerador-relatorio.js, js/98-ferramentas.js, js/98-relatorios.js, js/98-comparar.js, js/98-plano-core.js, js/98-expo-core.js, js/98-organizar-core.js, js/98-organizar.js, js/98-limpo.js, js/98-abrir-github.js, js/98-sk-repo.js, js/98-repo.js, js/98-ia.js, js/98-kits-embutidos.js, js/98-terminal.js, js/98-tema.js, js/98-janela-pc.js (pelo APP).
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 142 — `js/98-navegador.js` (era `electron/navegador.html`, 71 linhas)

```text
Crie js/98-navegador.js. Ele faz: 🌐 Navegador — Mini SK.
No app original ele tinha estas funções/partes: historico, guardar, arrumar, botoes.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 143 — `js/98-inicio.js` (era `index.html`, 81 linhas)

```text
Crie js/98-inicio.js. Ele faz: cacabug-pc (7) — cacabug-pc (7).
No app original ele tinha estas funções/partes: rec, esc, card, show.
Registre com APP.registrar({ nome, icone, abrir }). Devolva só o arquivo completo.
```

### Passo 144 — `js/99-app.js` e conferir

```text
Crie js/99-app.js: ele olha APP.modulos e monta o menu/abas com um botão para cada módulo. Depois, me mande o index.html atualizado com todos os <script src="js/…"> na ordem certa: js/00-core.js, js/10-ais-tudo.js, js/15-baixar-seguro.js, js/20-celular-firme.js, js/25-conversa-celular.js, js/30-economico.js, js/35-editor-projeto.js, js/40-ferramentas-extras.js, js/45-github-projeto.js, js/50-isolado.js, js/55-juridico-motor.js, js/60-kits-terminal.js, js/65-md-vivo.js, js/70-modo-juridico.js, js/75-montar-app.js, js/80-pacotes.js, js/85-partes-juntar.js, js/90-pc-acoes.js, js/91-pc-extras.js, js/92-ponte-pai.js, js/93-previa-viva.js, js/94-receitas-guardar.js, js/95-receitas-leitor.js, js/96-receitas-prontas.js, js/97-receitas.js, js/98-repo-ais.js, js/98-rodar-projeto.js, js/98-saldo-comum.js, js/98-sk-repo.js, js/98-tela-compacta.js, js/98-terminal-chat.js, js/98-terminal-claro.js, js/98-voz-ais.js, js/98-voz-conversa.js, js/98-zip-indice.js, js/98-juntar.js, js/98-organizar.js, js/98-servir.js, js/98-voz-francisco.js, js/98-segredos.js, js/98-analisador-corretor.js, js/98-analisador-projeto.js, js/98-analisador-universal.js, js/98-backup-pc.js, js/98-banco-neon.js, js/98-caca-sql.js, js/98-catalogador.js, js/98-cesta-ideias.js, js/98-chaves.js, js/98-cirurgiao-juridico.js, js/98-cirurgiao.js, js/98-colador-links.js, js/98-colecionador-comandos.js, js/98-colecionador-receitas.js, js/98-comparador-versoes.js, js/98-conversor-imagem.js, js/98-corretor-auto.js, js/98-dashboard-projeto.js, js/98-debug-visual.js, js/98-dependencias.js, js/98-desembrulhar.js, js/98-destravar-html.js, js/98-dissecador.js, js/98-dividir-juntar.js, js/98-extrator-regras.js, js/98-faxina-sk.js, js/98-gerador-eas.js, js/98-gerador-relatorio.js, js/98-gerar-apk-eas.js, js/98-iara-mapeador.js, js/98-imagem.js, js/98-juntador-plus.js, js/98-juntar-mds.js, js/98-voz-francisco.js, js/98-laboratorio-html.js, js/98-leitor-backup.js, js/98-leitor-md.js, js/98-leitor.js, js/98-limpa-projeto.js, js/98-mapeador.js, js/98-markdown.js, js/98-medidor-imagem.js, js/98-meu-caminho.js, js/98-monta-projeto.js, js/98-montador-universal.js, js/98-montador.js, js/98-montar.js, js/98-oficina-v4.js, js/98-playground.js, js/98-porteiro.js, js/98-preparador.js, js/98-preparar-prints.js, js/98-procurar.js, js/98-projeto-lab.js, js/98-pwa-builder.js, js/98-pwa.js, js/98-raio-x-pasta.js, js/98-raiox-pacotes.js, js/98-raiox-zip.js, js/98-raiox.js, js/98-recorta-monta.js, js/98-restaurador.js, js/98-scanner-pro.js, js/98-sem-chiclete.js, js/98-sk-mapa.js, js/98-testar-ia.js, js/98-triagem.js, js/98-tsx-para-html.js, js/98-um-por-um.js, js/98-validador-api.js, js/98-virar-app.js, js/98-zip.js, js/98-projeto.js, js/98-ferramentas.js, js/98-organizar.js, js/98-limpo.js, js/98-abrir-github.js, js/98-repo.js, js/98-relatorios.js, js/98-comparar.js, js/98-ia.js, js/98-terminal.js, js/98-janela-pc.js, js/98-chat-oficial.js, js/98-expo-core.js, js/98-kits-embutidos.js, js/98-organizar-core.js, js/98-plano-core.js, js/98-sk-repo.js, js/98-tema.js, js/98-faxina.js, js/98-ponte.js, js/98-terminal.js, js/98-saude.js, js/98-voz.js, js/98-preload-nav.js, js/98-preload.js, js/98-mapa-rotas.js, js/98-raiox-projetos.js, js/98-ai-studio.js, js/98-um-por-um.js, js/98-app.js, js/98-navegador.js, js/98-inicio.js, js/99-app.js.
```

## 5. Conferir no final

- [ ] Abrir o index.html na prévia: aparece a tela sem erro (▤ console vazio)?
- [ ] Cada botão abre a sua parte?
- [ ] Fechar e abrir de novo: os dados continuam?
- [ ] Nada com "replit", "REPL_", "@workspace" no código (🏗️ Preparar confere).
- [ ] 📱 PWA → deixar instalável; 📦 APK ou 🖥️ .exe.
