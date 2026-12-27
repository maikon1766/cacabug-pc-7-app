# 🐞 Caça-Bug — versão 2.40 (24/12)

**Novo na 2.40 — tudo num lugar só:** as ferramentas boas do Laboratório vieram para cá (🧩 Extrator de Regras, 🧩 Montador Universal, 📒 Colecionador de Comandos, 🧪 Testar IA, 🌱 Meu Caminho, 💾 Backup do PC, 🔗 Colador de Links). Todas recebem o projeto e rolam sem travar. Pode apagar o Laboratório.


**Novo na 2.39:** 🔁 Um por Um 24/12-M: ✂️ separa o HTML que sai do ⚛️ TSX → HTML e 🧱 modulariza com o molde pronto (que recebe projetos). Caminho: ⚛️ TSX → HTML → "Guardar como projeto" → 🔁 Um por Um → 🧰 Kit.


**Novo na 2.38:** 🔁 Um por Um 24/12-L com 🧰 Kit (TSX→JS sem IA e 🧱 modularizar no padrão Caça-Bug).


**Novo na 2.37:** 🔁 Um por Um 24/12-K (mais econômico, 👁 Testar código, projeto por link público, terminal que mostra o projeto aqui dentro).


**Novo na 2.36:** 🔁 Um por Um 22/12-J (o seu chat de trabalho, com backup de tudo), 🧺 Cesta de Ideias (▶ Testar, 🧩 Pedaços, 🧪 Sintaxe), ✂️ Recorta e Monta, 📚 Juntar MDs, 📋 Gerador de Relatório. Toda ferramenta que abre .zip agora **recebe o projeto sozinha**.


**Novo na 2.35:** ⚡ AI Studio 18/12-U (sem as abas de baixo; terminal branco no tema claro e botão ⤢ de tela cheia).
**Novo na 2.34:** ⚡ AI Studio 17/12-T: no celular tem abas embaixo (💬 Chat · 💻 Projeto · ⌨️ Terminal · 🧠 Cérebro · ⚙️ Ajustes); 📄 Leitores PDF/Word no terminal; receita que lê PDF/Word instala sozinha o que falta; .md juntos viram uma página para baixar.
**Novo na 2.33:** o 🔁 Um por Um dentro do Caça-Bug do PC enxerga o terminal do programa: aparecem 🧰 O que está instalado e 📦 Gerar .exe, e a Monica funciona na 🤖 IA.
**Novo na 2.32:** ⚡ AI Studio 17/12-S dentro do chat econômico: o `.md` vira página, comando tem ⌨️ Terminal, e o ▶ Rodar projeto aceita .md/.tsx/.jsx. 🔁 Um por Um atualizado (16/12-D).
- **💬 Chat oficial no PC não pede mais Termux:** dentro do programa ele usa o terminal e a ponte do próprio Caça-Bug. E saiu a "tela firme" dele (não trava a rolagem).
- **📑 Leitor MD** (🧰 Ferramentas → 🔍 Entender): os manuais .md aparecem arrumados, igual no Mini SK; nos blocos de comando, **⌨️ Terminal** manda para o 💻 Terminal do Caça-Bug. Recebe o projeto sozinho.

# 🐞 Caça-Bug — versão 2.30 (16/12)
Feito em cima da SUA 2.25 (a que funciona no celular e no PC). Nada do que funcionava foi tirado.
- **🧭 Caçador de Rotas** (🧰 Ferramentas → 🔍 Entender o projeto): recebe o projeto sozinho e tira TODAS as rotas /api (dos manuais .md e do código), em ordem; mostra as que a tela chama e o servidor não tem; apaga chaves e senhas; divide em partes para a IA.
- **🔁 Um por Um** (🧰 Ferramentas → 💬 IA e código): converte o projeto arquivo por arquivo com a IA (mapa de quem usa quem, secador para os grandes, prévia com os erros e as rotas, pacote para o Claude). No PC usa o terminal do Caça-Bug.
- **⚡ AI Studio novo (15/12-R)** dentro: 📜 Receitas com **💾 Guardar / ☁️ Nuvem** (copiar, compartilhar, baixar e guardar no seu GitHub privado — puxa as mesmas em qualquer app); receita **🧹 Tirar repetidos** (só apaga se digitar APAGAR); ▶ Rodar não fica mais pedindo Termux à toa.
- **💻 Terminal do PC:** `set X=…` agora vale para as próximas linhas (as receitas precisam), e `cd pasta && comando` vai inteiro para o Windows.

# 🐞 Caça-Bug — versão 2.1 (04/12)
- **🤖 IA agora é o AI Studio** (o Meu Chat, que não estava funcionando, saiu). Econômico, com as suas chaves (Claude, Gemini, Groq, OpenRouter, Monica no PC), Ollama, voz, ⚖️ regras e 📌 mini resumo.
- **Claude 5.5 (Haiku) não dá mais o erro 400 de "temperature":** se o modelo recusar, o AI Studio manda de novo sem ela, sozinho, e lembra.
- **📑 Índice do zip:** ao anexar um projeto .zip no AI Studio, aparece a lista dos arquivos com o tamanho de cada um. Você marca só o que a IA precisa ler (ou manda só o índice). Mais barato.
- Os 📎 do Caça-Bug (Diagnóstico, Plano, Relatório, Arquivo) põem o texto direto na caixa do AI Studio.

# 🐞 Caça-Bug — versão 2.0 (03/12)

**Novo na 2.0:**
- **🧰 Ferramentas: de 8 para 29**, separadas por assunto e com busca. Entraram os seus códigos que estavam perdidos:
  - 🐞 *Achar e consertar erros:* Scanner Pro, Analisador + Corretor, Corretor Automático, Cirurgião Jurídico, Dependências (npm, pnpm, yarn, pip).
  - 🔍 *Entender o projeto:* Mapeador, Dissecador, Raio-X de Projetos, Analisador de Projeto, Comparador de Versões, Catalogador de Códigos.
  - 📂 *Arquivos e zip:* Raio-X de ZIP, Raio-X de Pacotes (APK/.exe), Leitor Universal, Dividir e Juntar, Procurar e Substituir.
  - 🚀 *Preparar e publicar:* Preparador Universal, PWA Corrector, SK Oficina v4.
  - 🗄️ *Banco:* Caça Esquema SQL. · 💬 *IA e código:* Playground IA.
- **Uma conversa com a outra:** as ferramentas recebem o projeto em uso sozinhas. E quando uma ferramenta gera um **.zip** (ex.: o Preparador, o Corretor), o Caça-Bug pergunta se quer guardar como projeto — aí ele segue para a próxima ferramenta.
- **▶ Abrir o app** (em 📁 Projetos): roda o projeto aqui dentro, sem servidor — inclusive o **jurídico HTML**. Funciona na página publicada, no APK e no PC.
- **☁️ GitHub** (em 📁 Projetos): guarda o projeto num repositório seu, **privado**, como cópia de segurança. Cada envio vira uma versão. Nunca manda node_modules, .git, restos da Replit nem senhas (.env). O token fica só no aparelho.
- **Versão de PC:** motor novo (o mesmo do jurídico de PC): ponte das IAs (Monica e outras que o navegador bloqueia), terminal, faxina, e não "abre e fecha".

Ficaram de fora (já existe coisa melhor dentro): Cirurgião 2.0 e 3.0 (o 4.5 já está), Gerador APK (= Gerador EAS), e as cópias mais velhas do Raio-X, do Preparador e do Caça SQL.

# 🐞 Caça-Bug — versão 1.4 (16/11)

**Novo na 1.4:**
- **💻 Terminal** (aba nova, embaixo): o terminal de verdade, o mesmo do Laboratório — celular (Termux) e computador (Caça-Bug PC, liga sozinho).
  ▶ Ligar tudo · 🚀 Rodar o projeto · ⏹ Parar · 🦙 Ollama · 🗣 Voz Francisco · 🧰 Verificar e instalar o que falta · 🩺 Terminal parado? · ⬆ Mandar / ⬇ Trazer (o que volta fica numa CÓPIA) · 👁 Ver o projeto rodando aqui dentro.
- **🔎 Análise do projeto** (no Terminal): histórico do git (log, o que mudou, diff), o que pesa, arquivos grandes, restos da Replit, logs, senhas esquecidas (só mostra o nome do arquivo), pacotes sem uso (depcheck), desatualizados, falhas (npm audit), testes.
- **🚀 Publicar** (no Terminal): ▲ Vercel ou ◆ Netlify — cria o arquivo certo (vercel.json / netlify.toml) e manda o comando. Na 1ª vez pede para entrar na sua conta. Serve para site/app de TELA; projeto com servidor próprio (como o jurídico) vai para um VPS.
- **🧼 Zip limpo** (no Terminal e no 🩺 Diagnóstico): projeto baixado da Replit → tira node_modules, .git, .cache/.local/.upm/.replit, dist, logs e .env — numa CÓPIA, com um LIMPEZA.md dizendo o que saiu. Não precisa do terminal.
- Versão de computador: **Caça-Bug PC** (porta 7710 — abre junto com o Mini SK, o Laboratório e o Laboratório 2).

# 🐞 Caça-Bug — versão 1.3 (31/10)

**Mudou na 1.3:** nova aba **🤖 IA** (embaixo, a última): é o **Meu Chat aqui dentro** — as suas chaves (Gemini, Groq, OpenRouter…), o **🦙 Ollama** (aparece sozinho quando está ligado, no PC ou no Termux), 🎤 voz, 🌐 internet e 📷 fotos.
- **📎 Diagnóstico / 📎 Plano / 📎 Um relatório / 📎 Um arquivo** colocam o texto na caixa do chat, já com a pergunta "o que está errado e como conserto?". É só tocar em ➤.
- No 🩺 Diagnóstico e no 📋 Plano tem **🤖 Perguntar à IA**; nos 📋 Relatórios, o botão **🤖 IA**.
- As chaves: ⚙️ do chat → 🔐 Cofre (traga o arquivo do cofre). No PC, para o Ollama atender: `setx OLLAMA_ORIGINS "*"` no Prompt de Comando e reabrir o Ollama.
- Para virar programa de PC: no Mini SK, 📦 / 🚀 Publicar → .exe (igual aos outros), ou abra no Edge e "Instalar este site como aplicativo".

**Mudou na 1.2:** entraram as suas ferramentas que funcionam — **Projeto Lab** (o "raio-x" bom, com Comparar A × B), **Analisador Universal**, **Gerador EAS**, **Limpador de Processos** e **AI Code Studio** (chat com Gemini).
**Mudou na 1.1:** saiu o Raio-X que não funcionava no celular e saiu a leitura em voz alta do Caça-Bug. O Comparar ganhou a diferença linha por linha.

App separado, só para **achar e entender erros**: projetos do Replit, versões antigas, e também a perícia de documentos.
Funciona sozinho (não depende do Mini SK). Abre pelo **index.html**, funciona **sem internet** e pode virar **APK** pelo botão 📦 APK do Mini SK.

## As 5 abas (embaixo)

| Aba | O que faz |
|---|---|
| 📁 **Projetos** | Importa um **.zip**, arquivos soltos ou uma **pasta**. Fica guardado no aparelho. Cada versão que você importar vira um projeto separado. Dá para renomear, baixar o .zip e mandar para o Drive. |
| 🩺 **Diagnóstico** | Em segundos diz: que tipo de projeto é, **quais apps tem dentro** (a pasta `artifacts/` do Replit), se tem **site pronto** (dist), se **abre pelo index** e por quê, o **lacre** do terminal real, se **precisa de servidor** e se tem **chave/senha esquecida** no código. |
| 🧰 **Ferramentas** | 8 ferramentas **inteiras** dentro do app: 🩻 Cirurgião · 🔬 Projeto Lab · 🔧 Analisador Universal · 🧩 Triagem · 📱 Gerador EAS · 🧹 Limpador de Processos · 💬 AI Code Studio · 🕵️ Perito. As 5 primeiras **recebem o projeto sozinhas**. |
| ⚖️ **Comparar** | Marque 2 ou mais versões. Mostra a **tabela de recursos** (IA, voz, PDF, Word, DJEN, BCB…) com ✓ por versão, e o que **uma tem e a outra não**: funções, telas, rotas e arquivos. **Toque num arquivo que mudou** para ver a diferença **linha por linha** (verde = linha nova, vermelho = linha que saiu). O botão **🔬 Abrir as 2 no Projeto Lab** leva as duas versões para o Comparar A × B dele. |
| 📋 **Relatórios** | Tudo que você guardar com **📌 Guardar relatório** fica aqui, com data. Abrir, copiar, baixar, mandar para o Drive. "Baixar todos" junta num .zip. |

## Consertos automáticos
- **🔧 Consertar caminhos** (no Diagnóstico): troca `/assets/...` por `./assets/...`, que é o motivo mais comum de um site "rodar no Netlify mas não abrir pelo index". Faz numa **cópia** — o original fica intacto.

## O que foi conferido
Testado num navegador Chromium, abrindo pelo index (como arquivo):
- importar .zip, diagnóstico, conserto de caminhos (o conteúdo do zip consertado foi conferido);
- Cirurgião, Projeto Lab, Analisador Universal, Triagem e Gerador EAS recebendo o projeto sozinhos (o Gerador EAS leu nome, versão, conta Expo e App ID);
- Projeto Lab comparando duas versões (A × B);
- detecção "🚨 Replit" do Cirurgião e o relatório dele guardado;
- comparação de duas versões, a diferença linha por linha e o relatório guardado e baixado.

**Ainda não foi testado num celular de verdade.**

## Bônus (defeitos das ferramentas antigas que foram corrigidos AQUI dentro)
- Triagem **não baixava nada** fora do site onde foi feita. Aqui baixa.
- Triagem: o aviso "conversa de exemplo" **nunca sumia**. Aqui some.
- Leitor de .zip e comparador de texto vão **junto** (pasta `lib/`): não precisam de internet.

## O que ficou de fora (e por quê)
- **Analisador de Projeto APK** (analisador_apk): é de mentira — sorteia o resultado (`Math.random`), não lê o arquivo.
- **Juntador, Organizador de Documentos, Comunicações DJEN, Calculadora**: são ferramentas de trabalho jurídico, não de caçar erro — ficam para o Jurídico novo.
- **Playground (Teste.html)** e **Configuração do APK (21.html)**: o primeiro depende do Supabase; o segundo só gera um manifesto simples (o Gerador EAS já faz mais).
- O Limpador e o AI Code Studio continuam com o botão de voz deles **desligado de fábrica** (só fala se você ligar).

## Próximas partes (uma de cada vez)
1. **⚙️ Configurar para APK (EAS)**: importar o projeto → nome, conta (owner), slug, projectId → baixar `app.json` e `eas.json` certos (junta os geradores que você tem).
2. **🐙 Mandar para o GitHub** (projeto ou relatórios).
3. **Mandar para o Mini SK** um projeto consertado.

## Para quem for mexer no código
- `js/00-core.js` e `js/20-zip.js` são a mesma base do Mini SK.
- Cada ferramenta está em `ferramentas/*.js`, gerada a partir do HTML original por `ferramentas/montar.py`. Para atualizar uma ferramenta: troque o HTML original e rode o montar de novo.
- Para acrescentar ferramenta nova: um arquivo em `ferramentas/` que faça `CB_FERRAMENTAS.push({ id, nome, icone, desc, alimenta, html })` e, dentro do HTML, `window.__hub = { abrir(arquivoZip), relatorio() }`.
- Licenças das bibliotecas em `lib/` (JSZip: MIT/GPLv3; jsdiff: BSD).

## 📲 Instalar como app (09/10/2026)
Agora vem pronto: `manifest.json`, `sw.js` e ícones. Suba a pasta no Netlify/GitHub Pages, abra no Chrome → menu → **Instalar app**. Não precisa configurar nada.

## 📋 Plano completo (09/10/2026)
No 🩺 Diagnóstico, botão **📋 Gerar o plano completo**: telas, rotas do backend, o que o app pede ao servidor, **o que falta no backend**, banco, variáveis de ambiente (só nomes), roteiro para sair da Replit. Baixar como PLANO.md, guardar como relatório ou copiar para a IA. Sem IA, sem internet.

## ☁️ Consertar para o EAS (09/10/2026)
No 🩺 Diagnóstico de um projeto **Expo**, aparece o cartão **☁️ Consertar para o EAS**. Você preenche os dados da SUA conta (nome, conta do Expo, slug, projectId, pacote, versão — já vêm preenchidos com o que o projeto tem) e toca em **🔧 Consertar**. Ele:
- tira a Replit (.replit, .replit-artifact, scripts com pnpm/$PORT, pacotes @replit) e os arquivos SECRETOS (.env, credentials.json, keystore);
- acerta app.json (conta, projectId, pacote, versão, imagens que faltam), eas.json (perfil preview = APK) e package.json;
- descobre as **autorizações do Android** que o app usa (microfone, câmera, localização…);
- põe a receita do GitHub `.github/workflows/eas-build.yml`;
- avisa o que ainda depende da Replit (ex.: EXPO_PUBLIC_DOMAIN …replit.app);
- devolve **um zip só** (⬇ Baixar) ou guarda como cópia. O original fica intacto.
O **token NÃO entra** em nenhum arquivo: vai só no cofre do GitHub (Settings → Secrets → Actions → EXPO_TOKEN) ou pelo painel ☁️ EAS do Mini SK.
Peça compartilhada com o Mini SK: `js/lib/expo-core.js`. Conferido com o DevMobile.

## 🗂️ Organizar (09/10/2026)
Nova aba **🗂️ Organizar**, para pasta embolada (cópias, versões, .md com vários códigos colados):
- corta os .md/.txt em peças (cada página HTML, cada código "===== NOME =====", cada SQL);
- joga fora cópias iguais; agrupa versões e escolhe a **melhor** (sem erro, mais completa);
- confere erro de escrita de cada .js e **conserta sozinho** os simples (barra faltando no comentário, aspas com barra dobrada, **texto de conversa colado no meio** — "ADICIONAR NO…", "Copiar"). Só aceita o conserto se o arquivo passar a funcionar; o original fica em 3-VERSOES-ANTIGAS;
- lê cada index.html: o que ele chama, o que **não existe**, o que está em outra pasta e os **módulos soltos** que ninguém chama;
- monta **1-MONTADO/** (index + melhor versão de tudo + soltos ligados), **2-MELHORES/<assunto>/**, **3-VERSOES-ANTIGAS/**, **4-INCOMPLETOS/**, **5-TEXTO-DE-CONVERSA/** e **ORGANIZACAO.md**.
Peça: `js/lib/organizar-core.js`. Conferido com a pasta "1.zip" (Hub Jurídico): a pasta MONTADO abre e os 9 módulos carregam (só falta o editor.js, que não existe em lugar nenhum).
# 📚 Inventário dos códigos
Gerado em 27/12/2026, 14:38:58 pelo Mini SK — 141 código(s), 134 grupo(s).

## Quem faz o quê
- **🤖 IA**: app/ferramentas/ai-studio/index.html, app/ferramentas/ai-studio/js/receitas-prontas.js, app/ferramentas/ai-studio/js/saldo-comum.js, app/ferramentas/ai-studio/js/voz-conversa.js, app/ferramentas/analisador-corretor.js, app/ferramentas/chaves.js, app/ferramentas/cirurgiao.js, app/ferramentas/laboratorio-html.js, app/ferramentas/meu-caminho.js, app/ferramentas/playground.js, app/ferramentas/porteiro.js, app/ferramentas/procurar.js, app/ferramentas/projeto-lab.js, app/ferramentas/sk-mapa.js, app/ferramentas/testar-ia.js, app/ferramentas/um-por-um.js ⭐, app/ferramentas/um-por-um/index.html, app/js/lib/chat-oficial.js
- **🔊 Fala (TTS)**: app/ferramentas/ai-studio/index.html, app/ferramentas/ai-studio/js/ais-tudo.js, app/ferramentas/ai-studio/js/kits-terminal.js, app/ferramentas/ai-studio/js/pc-acoes.js, app/ferramentas/ai-studio/js/pc-extras.js, app/ferramentas/ai-studio/js/receitas.js, app/ferramentas/catalogador.js, app/ferramentas/cirurgiao.js, app/ferramentas/raiox.js, app/ferramentas/sk-mapa.js, app/ferramentas/um-por-um.js ⭐, app/ferramentas/um-por-um/index.html, app/js/60-comparar.js, app/js/80-terminal.js, app/js/lib/chat-oficial.js, app/js/lib/organizar-core.js
- **🎤 Ditado**: app/ferramentas/ai-studio/index.html, app/ferramentas/ai-studio/js/voz-conversa.js, app/ferramentas/banco-neon.js, app/ferramentas/catalogador.js, app/ferramentas/cesta-ideias.js, app/ferramentas/colecionador-comandos.js, app/ferramentas/playground.js, app/ferramentas/raiox.js, app/ferramentas/sk-mapa.js, app/ferramentas/um-por-um.js ⭐, app/ferramentas/um-por-um/index.html, app/js/60-comparar.js, app/js/lib/chat-oficial.js, app/js/lib/organizar-core.js
- **🗜 ZIP**: app/ferramentas/ai-studio/index.html, app/ferramentas/ai-studio/js/ais-tudo.js, app/ferramentas/ai-studio/js/editor-projeto.js, app/ferramentas/ai-studio/js/ferramentas-extras.js, app/ferramentas/ai-studio/js/github-projeto.js, app/ferramentas/ai-studio/js/juridico-motor.js, app/ferramentas/ai-studio/js/modo-juridico.js, app/ferramentas/ai-studio/js/receitas-prontas.js, app/ferramentas/ai-studio/js/receitas.js, app/ferramentas/ai-studio/js/rodar-projeto.js, app/ferramentas/ai-studio/lib/jszip.min.js ⭐, app/ferramentas/analisador-corretor.js, app/ferramentas/analisador-projeto.js, app/ferramentas/analisador-universal.js, app/ferramentas/caca-sql.js, app/ferramentas/catalogador.js, app/ferramentas/cesta-ideias.js, app/ferramentas/cirurgiao-juridico.js, app/ferramentas/cirurgiao.js, app/ferramentas/colecionador-receitas.js, app/ferramentas/comparador-versoes.js, app/ferramentas/corretor-auto.js, app/ferramentas/dashboard-projeto.js, app/ferramentas/debug-visual.js, app/ferramentas/dependencias.js, app/ferramentas/desembrulhar.js, app/ferramentas/destravar-html.js, app/ferramentas/dissecador.js, app/ferramentas/dividir-juntar.js, app/ferramentas/extrator-regras.js, app/ferramentas/faxina-sk.js, app/ferramentas/gerador-eas.js, app/ferramentas/gerador-relatorio.js, app/ferramentas/gerar-apk-eas.js, app/ferramentas/iara-mapeador.js, app/ferramentas/juntador-plus.js, app/ferramentas/juntar-mds.js, app/ferramentas/laboratorio-html.js, app/ferramentas/leitor-md.js, app/ferramentas/lib/jszip.min.js, app/ferramentas/limpa-projeto.js, app/ferramentas/mapa-rotas.js, app/ferramentas/mapeador.js, app/ferramentas/meu-caminho.js, app/ferramentas/monta-projeto.js, app/ferramentas/montador-universal.js, app/ferramentas/montador.js, app/ferramentas/oficina-v4.js, app/ferramentas/porteiro.js, app/ferramentas/preparador.js, app/ferramentas/projeto-lab.js, app/ferramentas/raio-x-pasta.js, app/ferramentas/raiox-pacotes.js, app/ferramentas/raiox-projetos.js, app/ferramentas/raiox-zip.js, app/ferramentas/raiox.js, app/ferramentas/recorta-monta.js, app/ferramentas/restaurador.js, app/ferramentas/scanner-pro.js, app/ferramentas/sem-chiclete.js, app/ferramentas/sk-mapa.js, app/ferramentas/triagem.js, app/ferramentas/tsx-para-html.js, app/ferramentas/um-por-um.js ⭐, app/ferramentas/um-por-um/index.html, app/ferramentas/validador-api.js, app/ferramentas/virar-app.js, app/js/20-zip.js, app/js/30-projeto.js, app/js/40-ferramentas.js, app/js/45-organizar.js, app/js/47-abrir-github.js, app/js/48-repo.js, app/js/50-relatorios.js, app/js/60-comparar.js, app/js/99-app.js, app/js/lib/chat-oficial.js, app/js/lib/organizar-core.js, app/lib/jszip.min.js, app/service-worker.js, service-worker.js ⭐
- **💾 Salva no aparelho**: app/ferramentas/ai-studio/index.html, app/ferramentas/ai-studio/js/ais-tudo.js, app/ferramentas/ai-studio/js/conversa-celular.js, app/ferramentas/ai-studio/js/economico.js, app/ferramentas/ai-studio/js/ferramentas-extras.js, app/ferramentas/ai-studio/js/github-projeto.js, app/ferramentas/ai-studio/js/modo-juridico.js, app/ferramentas/ai-studio/js/pacotes.js, app/ferramentas/ai-studio/js/partes-juntar.js, app/ferramentas/ai-studio/js/pc-extras.js, app/ferramentas/ai-studio/js/previa-viva.js, app/ferramentas/ai-studio/js/receitas-guardar.js, app/ferramentas/ai-studio/js/receitas.js, app/ferramentas/ai-studio/js/saldo-comum.js, app/ferramentas/ai-studio/js/sk-repo.js ⭐, app/ferramentas/ai-studio/js/tela-compacta.js, app/ferramentas/ai-studio/js/terminal-chat.js, app/ferramentas/ai-studio/js/terminal-claro.js, app/ferramentas/ai-studio/js/voz-conversa.js, app/ferramentas/analisador-corretor.js, app/ferramentas/backup-pc.js, app/ferramentas/banco-neon.js, app/ferramentas/catalogador.js, app/ferramentas/cesta-ideias.js, app/ferramentas/chaves.js, app/ferramentas/cirurgiao-juridico.js, app/ferramentas/cirurgiao.js, app/ferramentas/colador-links.js, app/ferramentas/colecionador-comandos.js, app/ferramentas/colecionador-receitas.js, app/ferramentas/debug-visual.js, app/ferramentas/extrator-regras.js, app/ferramentas/faxina-sk.js, app/ferramentas/imagem.js, app/ferramentas/juntar-mds.js, app/ferramentas/laboratorio-html.js, app/ferramentas/mapa-rotas.js, app/ferramentas/meu-caminho.js, app/ferramentas/montador-universal.js, app/ferramentas/montador.js, app/ferramentas/oficina-v4.js, app/ferramentas/playground.js, app/ferramentas/porteiro.js, app/ferramentas/projeto-lab.js, app/ferramentas/pwa.js, app/ferramentas/raiox-projetos.js, app/ferramentas/recorta-monta.js, app/ferramentas/sk-mapa.js, app/ferramentas/testar-ia.js, app/ferramentas/triagem.js, app/ferramentas/um-por-um.js ⭐, app/ferramentas/um-por-um/index.html, app/ferramentas/virar-app.js, app/index.html, app/js/00-core.js, app/js/60-comparar.js, app/js/80-terminal.js, app/js/janela-pc.js, app/js/lib/chat-oficial.js, app/js/lib/organizar-core.js, app/js/lib/sk-repo.js, app/js/tema.js, electron/navegador.html, index.html
- **📂 Abre arquivos**: app/ferramentas/ai-studio/index.html, app/ferramentas/ai-studio/js/modo-juridico.js, app/ferramentas/ai-studio/js/montar-app.js, app/ferramentas/ai-studio/js/receitas.js, app/ferramentas/ai-studio/js/rodar-projeto.js, app/ferramentas/ai-studio/js/voz-conversa.js, app/ferramentas/ai-studio/lib/jszip.min.js ⭐, app/ferramentas/analisador-universal.js, app/ferramentas/catalogador.js, app/ferramentas/cirurgiao.js, app/ferramentas/comparador-versoes.js, app/ferramentas/conversor-imagem.js, app/ferramentas/destravar-html.js, app/ferramentas/faxina-sk.js, app/ferramentas/iara-mapeador.js, app/ferramentas/imagem.js, app/ferramentas/laboratorio-html.js, app/ferramentas/leitor-backup.js ⭐, app/ferramentas/leitor.js, app/ferramentas/lib/jszip.min.js, app/ferramentas/markdown.js, app/ferramentas/montador-universal.js, app/ferramentas/montador.js, app/ferramentas/playground.js, app/ferramentas/porteiro.js, app/ferramentas/preparador.js, app/ferramentas/preparar-prints.js, app/ferramentas/raiox-pacotes.js, app/ferramentas/raiox.js, app/ferramentas/restaurador.js, app/ferramentas/sk-mapa.js, app/ferramentas/um-por-um.js ⭐, app/ferramentas/um-por-um/index.html, app/ferramentas/virar-app.js, app/index.html, app/js/00-core.js, app/js/70-ia.js, app/js/lib/chat-oficial.js, app/lib/jszip.min.js
- **🐙 GitHub**: app/ferramentas/ai-studio/js/github-projeto.js, app/ferramentas/ai-studio/js/modo-juridico.js, app/ferramentas/ai-studio/js/receitas-guardar.js, app/ferramentas/ai-studio/js/sk-repo.js ⭐, app/ferramentas/faxina-sk.js, app/ferramentas/sk-mapa.js, app/ferramentas/um-por-um.js ⭐, app/ferramentas/um-por-um/index.html, app/ferramentas/virar-app.js, app/js/47-abrir-github.js, app/js/lib/chat-oficial.js, app/js/lib/sk-repo.js
- **📝 Word**: app/ferramentas/ai-studio/js/juridico-motor.js, app/ferramentas/ai-studio/js/kits-terminal.js, app/ferramentas/ai-studio/js/modo-juridico.js, app/ferramentas/ai-studio/js/pc-acoes.js, app/ferramentas/ai-studio/js/receitas-prontas.js, app/ferramentas/ai-studio/js/receitas.js, app/ferramentas/catalogador.js, app/ferramentas/cirurgiao.js, app/ferramentas/extrator-regras.js, app/ferramentas/faxina-sk.js, app/ferramentas/laboratorio-html.js, app/ferramentas/montador-universal.js, app/ferramentas/projeto-lab.js, app/ferramentas/raiox-projetos.js, app/ferramentas/raiox.js, app/ferramentas/restaurador.js, app/ferramentas/testar-ia.js, app/js/60-comparar.js, app/js/70-ia.js, app/js/99-app.js, app/js/lib/kits-embutidos.js
- **🔎 OCR**: app/ferramentas/ai-studio/js/modo-juridico.js, app/ferramentas/ai-studio/js/pc-extras.js, app/ferramentas/cirurgiao.js, app/ferramentas/conversor-imagem.js, app/ferramentas/imagem.js, app/ferramentas/raiox.js, app/ferramentas/triagem.js, app/js/60-comparar.js
- **🧮 Cálculo judicial**: app/ferramentas/ai-studio/js/receitas-prontas.js, app/ferramentas/banco-neon.js
- **📲 Instalável (PWA)**: app/ferramentas/ai-studio/js/receitas-prontas.js, app/ferramentas/analisador-universal.js, app/ferramentas/catalogador.js, app/ferramentas/cesta-ideias.js, app/ferramentas/colador-links.js, app/ferramentas/destravar-html.js, app/ferramentas/dividir-juntar.js, app/ferramentas/faxina-sk.js, app/ferramentas/laboratorio-html.js, app/ferramentas/pwa-builder.js, app/ferramentas/sk-mapa.js, app/ferramentas/virar-app.js, app/index.html, app/js/30-projeto.js, app/js/47-abrir-github.js, app/js/60-comparar.js, app/js/lib/kits-embutidos.js, app/js/lib/organizar-core.js, app/service-worker.js, index.html, service-worker.js ⭐
- **📷 Câmera**: app/ferramentas/ai-studio/js/voz-conversa.js, app/ferramentas/catalogador.js, app/ferramentas/sk-mapa.js, app/ferramentas/um-por-um.js ⭐, app/ferramentas/um-por-um/index.html, app/js/60-comparar.js, app/js/lib/chat-oficial.js, app/js/lib/expo-core.js
- **☁️ Banco online**: app/ferramentas/ai-studio/lib/segredos.js, app/ferramentas/analisador-projeto.js, app/ferramentas/banco-neon.js, app/ferramentas/caca-sql.js, app/ferramentas/catalogador.js, app/ferramentas/cirurgiao.js, app/ferramentas/faxina-sk.js, app/ferramentas/laboratorio-html.js, app/ferramentas/mapa-rotas.js, app/ferramentas/porteiro.js, app/ferramentas/projeto-lab.js, app/ferramentas/raiox-projetos.js, app/ferramentas/raiox-zip.js, app/ferramentas/raiox.js, app/ferramentas/restaurador.js, app/ferramentas/sk-mapa.js, app/js/60-comparar.js, app/js/lib/organizar-core.js, app/js/lib/plano-core.js
- **📄 PDF**: app/ferramentas/catalogador.js, app/ferramentas/cirurgiao.js, app/ferramentas/iara-mapeador.js, app/ferramentas/meu-caminho.js, app/ferramentas/montador-universal.js, app/ferramentas/raiox.js, app/ferramentas/testar-ia.js, app/ferramentas/triagem.js, app/js/60-comparar.js
- **🗺 Gráficos**: app/ferramentas/catalogador.js, app/ferramentas/cirurgiao.js, app/ferramentas/triagem.js
- **⚖️ DJEN/CNJ/tribunal**: app/ferramentas/oficina-v4.js, app/ferramentas/raiox.js, app/ferramentas/testar-ia.js, app/js/60-comparar.js
- **🌐 Pesquisa na internet**: electron/navegador.html

## Cada código

### abrir github

**app/js/47-abrir-github.js** — 18.9 KB, 220 linhas, 20 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 🐙 GitHub, 📲 Instalável (PWA)
- Fala com: api.github.com, github.com
- Algumas funções: tipo, raizDe, escolherIndex, peso, swPronto, abrirApp, ler, mostrar, b64, gh, slug, formGithub, fim, guardarGithub, passo
- 🚨 Tem marca da Replit (pode parar fora de lá).

### acorn min

**app/lib/acorn.min.js** — 125.2 KB, 11 linhas, 64 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: _e, L, O, A, v, G, ze, M, B, Ae, Ot, Bt, Ne, Ut, ce

### ai studio baixar seguro js a todo baixar do app passa por aqui

**app/ferramentas/ai-studio/js/baixar-seguro.js** — 2.5 KB, 29 linhas, 1 funções
- O que faz: "AI Studio — baixar-seguro.js (11/12-A): todo "baixar" do app passa por aqui."
- Algumas funções: fim

### ai studio ferramentas extras js g as ferramentas soltas agora vêm den

**app/ferramentas/ai-studio/js/ferramentas-extras.js** — 140.5 KB, 30 linhas, 107 funções
- O que faz: "AI Studio — ferramentas-extras.js (10/12-G): as ferramentas soltas agora vêm DEN" — botões: ' + t.nome + '
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip, Tailwind
- Fala com: cdnjs.cloudflare.com, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: $, aviso, MONT, salvarMont, carregarZip, fechaChave, pedacos, add, pintarProj, verArquivo, etiqueta, sugerido, levar, pintarMont, editar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### ai studio github projeto js projeto do github igual ao do meu

**app/ferramentas/ai-studio/js/github-projeto.js** — 16.3 KB, 132 linhas, 21 funções
- O que faz: "AI Studio — github-projeto.js (10/12): 🐙 PROJETO DO GITHUB, igual ao ☁️ do Meu"
- Usa: 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Fala com: api.github.com
- Algumas funções: T, esc, token, gh, janela, pedirToken, abrir, pintar, arvoreDe, blob, baixarArq, tam, menuRepo, pintar, trazer

### ai studio isolado js a a ia isolada igual ao index sozinho

**app/ferramentas/ai-studio/js/isolado.js** — 2.6 KB, 43 linhas, 3 funções
- O que faz: "AI Studio — isolado.js (27/12-A) · A IA ISOLADA, igual ao index sozinho."
- Algumas funções: forcarLimpo, encurtar, ligar

### ai studio montar app js x montar app o jeito fácil de usar a rec

**app/ferramentas/ai-studio/js/montar-app.js** — 5.6 KB, 57 linhas, 6 funções
- O que faz: "AI Studio — montar-app.js (21/12-X) · 🧱 MONTAR APP: o jeito fácil de usar a rec"
- Usa: 📂 Abre arquivos
- Algumas funções: $id, esc, aviso, painel, lista, botao

### ai studio pacotes js

**app/ferramentas/ai-studio/js/pacotes.js** — 10.8 KB, 106 linhas, 16 funções
- O que faz: "AI Studio — pacotes.js (05/12)"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, gravar, noPC, tok, toast, textoLigado, painel, pintar, chip, chipSaldo, pausa, garantirTerminal, rodar, salvar, botoes

### ai studio pc

**app/ferramentas/ai-studio/index.html** — 123.6 KB, 1958 linhas, 183 funções
- O que faz: "AI Studio PC" — telas/seções: 🤖 AI Studio PC v27/12-A · 💻 Editor · 🧠 Cérebro ( 0 ) · ⚙️ Configurações · ＋ Novo Chat — botões: ☰ · 🔄 · ＋ · 💻 · 🧠 · 🧩 · ⌨️ · ⏱ · ⚙️ · ⋯
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip, React
- Fala com: api.openai.com, api.groq.com, openrouter.ai, api.deepseek.com, api.mistral.ai, api.x.ai, api.perplexity.ai, openapi.monica.im, generativelanguage.googleapis.com, api.anthropic.com, corsproxy.io, google.serper.dev, unpkg.com
- Algumas funções: desligar, rol, $, est, uid, isMobile, escapeHtml, copyText, S, activeConv, MODULE_Storage, pacote, idb, salvarIdb, lerIdb
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

### ai studio pc acoes js

**app/ferramentas/ai-studio/js/pc-acoes.js** — 10.6 KB, 116 linhas, 13 funções
- O que faz: "AI Studio — pc-acoes.js (01/12)"
- Usa: 🔊 Fala (TTS), 📝 Word
- Algumas funções: $id, toast, pausa, PC, ligado, mandar, escrever, b64, kit, escreverArquivo, precisaLigado, barra, bt

### ai studio repo ais js o repositório do github como banco sk repo

**app/ferramentas/ai-studio/js/repo-ais.js** — 1.7 KB, 26 linhas, 1 funções
- O que faz: "AI Studio — repo-ais.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO)"
- Algumas funções: dia

### ai studio tela compacta js j

**app/ferramentas/ai-studio/js/tela-compacta.js** — 1.7 KB, 26 linhas, 3 funções
- O que faz: "AI Studio — tela-compacta.js (06/12-J)"
- Usa: 💾 Salva no aparelho
- Algumas funções: aberto, aplicar, botao

### ai studio terminal claro js x

**app/ferramentas/ai-studio/js/terminal-claro.js** — 1.6 KB, 23 linhas, 1 funções
- O que faz: "AI Studio — terminal-claro.js (21/12-X)"
- Usa: 💾 Salva no aparelho
- Algumas funções: botao

### ai studio voz ais js liga o conversar por voz sk voz neste chat

**app/ferramentas/ai-studio/js/voz-ais.js** — 981 B, 21 linhas, 0 funções
- O que faz: "AI Studio — voz-ais.js (05/12): liga o 🎙 Conversar por voz (SK_VOZ) neste chat."

### ais tudo

**app/ferramentas/ai-studio/js/ais-tudo.js** — 11.7 KB, 119 linhas, 21 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: $id, toast, pausa, PCX, NO_PC, K, lerTema, aplicarTema, botaoTema, escolher, projeto, b64, ponte, mandar, garantir

### analisador automático debugger visual

**app/ferramentas/debug-visual.js** — 37.7 KB, 3 linhas, 15 funções
- O que faz: "Analisador Automático + Debugger Visual" — telas/seções: 🔍 Analisador Automático + Debugger Visual · 📊 Resumo da Análise · 🎯 Problemas Críticos Encontrados · 📦 Dependências Detectadas · ⚠️ Todos os Problemas Encontrados — botões: Selecionar ZIP · 📊 Visão Geral · ⚠️ Problemas · 🔌 Endpoints · 🔗 Vínculos Replit · 🔍 Debugger Visual · 📋 Relatório · 📝 Markdown · 📊 JSON · 🌐 HTML
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: handleFile, analyzeProject, analyzeConfig, analyzeDependencies, analyzeEndpoints, analyzeReplitBindings, analyzeErrors, analyzeDataFlow, analyzeSecurity, displayResults, switchTab, calculateHealth, exportReport, downloadFile, escapeHtml
- 🚨 Tem marca da Replit (pode parar fora de lá).

### analisador corretor automático

**app/ferramentas/analisador-corretor.js** — 38.2 KB, 3 linhas, 3 funções
- O que faz: "Analisador + Corretor Automático" — telas/seções: 🔧 Analisador + Corretor Automático (SEM SLICE!) · 📁 Carregar Projeto · 📊 Informações · 📊 Estatísticas · 🔎 Filtros — botões: 📁 Upload · 🔍 Análise · 💡 Soluções · 🤖 Auto-Fix · 🧠 IA · 💾 Exportar · 🔍 Analisar TUDO · 🗑️ Limpar · Todos · 🔴 Crítico
- Usa: 🤖 IA, 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Fala com: api.anthropic.com, generativelanguage.googleapis.com, api.openai.com, api.groq.com
- Algumas funções: exemplo, inputs, escolhe

### analisador de projeto

**app/ferramentas/analisador-projeto.js** — 21.1 KB, 3 linhas, 22 funções
- O que faz: "Analisador de Projeto" — telas/seções: 🔍 Analisador de Projeto · Clique ou arraste o ZIP aqui · 📊 Resumo · 🌳 Estrutura de Arquivos · 📋 PLANO DO PROJETO — botões: 📋 Copiar · ⬇ .md · ⬇ .bat
- Usa: 🗜 ZIP, ☁️ Banco online
- Bibliotecas: JSZip, Tailwind
- Fala com: registry.npmjs.org
- Algumas funções: analyze, runAnalysis, detectRoot, buildStats, buildTree, extBadge, printTree, buildPlano, buildCommands, buildFilesContent, detectTechs, describeStructure, getKeyFiles, guessFunction, getDeps
- 🚨 Tem marca da Replit (pode parar fora de lá).

### analisador universal de projetos

**app/ferramentas/analisador-universal.js** — 43.5 KB, 3 linhas, 45 funções
- O que faz: "🔧 Analisador Universal de Projetos" — telas/seções: Analisador Universal de Projetos · Analisador Universal · Diagnóstico · Gerar Arquivos · Exportar — botões: 📂 Importar ZIP · 📁 Importar Pasta · 💾 Exportar ZIP · ▼ Expandir · ▶ Recolher · 🔍 Filtrar · ⚡ Analisar · 💾 Salvar · 🧹 Limpar Replit · \n ⚙️ Ver arquivos para gerar → \n
- Usa: 🗜 ZIP, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: handleFileInput, importZip, handleFolderInput, tryDecodeText, renderTree, buildTree, renderNode, countFiles, toggleFolder, expandAll, collapseAll, filterFiles, getFileIcon, formatSize, openFile
- 🚨 Tem marca da Replit (pode parar fora de lá).

### app

**app/js/99-app.js** — 22.1 KB, 221 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🗜 ZIP
- Fala com: expo.dev
- Algumas funções: $, irPara, telaProjetos, escolherArquivos, prepararEas, v, telaDiagnostico, textoDiag, iniciar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### backup para o hd

**app/ferramentas/backup-pc.js** — 19.9 KB, 3 linhas, 22 funções
- O que faz: "Backup para o HD" — telas/seções: Como funciona · 1 · O que copiar → para onde · 2 · Copiando · ⭐ Backups salvos (para repetir com 1 toque) · 📜 Relatório — botões: 📂 Escolher pasta · 📂 Escolher no HD · 🔍 Ver o que vai copiar · ⏹ Parar · ⬇ Baixar o relatório · 💾 Copiar para o HD · ▶ Fazer de novo · ✕
- Usa: 💾 Salva no aparelho
- Algumas funções: desligar, rol, $, humano, log, db, paresTodos, parGuardar, parApagar, permissao, pintarEscolhas, escolher, listar, lerRegistro, gravarRegistro

### banco de dados neon

**app/ferramentas/banco-neon.js** — 54.4 KB, 3 linhas, 43 funções
- O que faz: "Banco de Dados (Neon)" — telas/seções: 🗄 Banco de Dados (Neon) v27/11 · ✋ Esse comando muda ou apaga dados — botões: 🔌 Conectar · ⟳ · ⬇ Baixar tudo (backup) · 🔎 Reconhecer · 📐 Baixar o formato (esquema) · 🤖 Mandar o esquema para a IA · 🤖 Mandar TUDO (dados) para a IA · ◀ · ▶ · ⬇ CSV (Excel)
- Usa: 🎤 Ditado, 🧮 Cálculo judicial, ☁️ Banco online, 💾 Salva no aparelho
- Fala com: cdn.jsdelivr.net
- Algumas funções: vazio, quando, txtHtml, colunas, parse, pareceComando, media, deTabelas, detectar, formatoMarkdown, $, E, mostrarModelo, st, traduzir
- 🚨 Tem marca da Replit (pode parar fora de lá).

### caça bug

**app/index.html** — 12.4 KB, 165 linhas, 2 funções
- O que faz: "Caça-Bug" — botões: nenhum projeto · ← Voltar · 📥 Projeto · 💬 Chat · 💻 Terminal · 📌 Guardar · 📁 Projetos · 🩺 Diagnóstico · 🗂️ Organizar · 🧰 Ferramentas
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Algumas funções: desligar, rol
- 📎 Depende de arquivos .js separados (precisa deles junto).

### caça bug repo js o repositório do github como banco sk repo

**app/js/48-repo.js** — 1.3 KB, 19 linhas, 1 funções
- O que faz: "Caça-Bug — 48-repo.js (05/12): ☁️ o repositório do GitHub como banco (SK_REPO)."
- Usa: 🗜 ZIP
- Algumas funções: dia

### caça bug service worker deixa instalar como app e abrir sem internet

**app/sw.js** — 1.7 KB, 36 linhas, 0 funções
- O que faz: "Caça-Bug — service worker: deixa instalar como app e abrir sem internet."

### caça esquema sql

**app/ferramentas/caca-sql.js** — 10.7 KB, 3 linhas, 8 funções
- O que faz: "🔍 Caça Esquema SQL" — telas/seções: 🔍 Caça Esquema SQL · 📄 ${caminho} — botões: 🗑️ Limpar e tentar outro ZIP · \n 📋 Copiar tudo\n
- Usa: 🗜 ZIP, ☁️ Banco online
- Bibliotecas: JSZip
- Algumas funções: processarZip, criarBloco, copiar, escapar, escaparHTML, mostrarStatus, inputs, escolhe

### cacabug pc

**index.html** — 6.2 KB, 81 linhas, 4 funções
- O que faz: "cacabug-pc (7)" — telas/seções: cacabug-pc (7) — botões: 📥 Instalar app
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Algumas funções: rec, esc, card, show

### catalogador de códigos

**app/ferramentas/catalogador.js** — 121.7 KB, 3 linhas, 118 funções
- O que faz: "Catalogador de Códigos" — telas/seções: 🗂️ Catalogador de Códigos · 📦 1 · Colocar os códigos · 🔎 2 · O que tem aqui · 📄 3 · Plano (.md) — botões: 🧹 Começar de novo · ⬇ Baixar plano .md · 📋 Copiar tudo · 👀 Ver aqui · ' + esc(r) + ' (' + n + ')
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera, 📲 Instalável (PWA), 🗺 Gráficos
- Bibliotecas: jsPDF, pdf.js, JSZip, mammoth, CodeMirror, Firebase
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### celular firme

**app/ferramentas/ai-studio/js/celular-firme.js** — 3.5 KB, 61 linhas, 3 funções
- O que faz: "========================================================================="
- Algumas funções: estreito, arrumar, iniciar

### cesta de ideias

**app/ferramentas/cesta-ideias.js** — 50.1 KB, 3 linhas, 54 funções
- O que faz: "Cesta de Ideias" — telas/seções: 🧺 Cesta de Ideias · 🎯 O app que eu quero · 🧩 Os códigos de onde tirar as ideias · 💾 Guardar e continuar depois · 📲 Virar app (PWA) — botões: 🎤 · 📱 Celular (APK/PWA) · 💻 PC (programa) · 📱💻 Os dois · 📎 Pôr códigos · 📋 Colar um código · 👁 Ver o pedido · 📦 Baixar pacote para o Claude · ⋯ · ✕
- Usa: 🎤 Ditado, 🗜 ZIP, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Bibliotecas: pdf.js, JSZip, React, Tailwind
- Fala com: cdn.jsdelivr.net
- Algumas funções: $, aviso, abrirDB, guardar, ler, salvar, pintarOnde, carregarZip, novoId, porArquivos, tam, pintar, profundidades, blocosJS, tenta

### cirurgião de código

**app/ferramentas/cirurgiao.js** — 219.3 KB, 3 linhas, 172 funções
- O que faz: "Cirurgião de Código 4.5" — telas/seções: 🩺 Cirurgião 4.5 · Abrir projeto · Resumo · Arquivos do projeto · Como usar — botões: ↩️ Devolver ao Mini SK · 📂 Abrir · 📂 Arquivos · 🔎 Detectar · 📄 Código · 🔀 Comparar · 📦 Dependências · 🧱 Recriar · 🤖 IA · 💾 Notas e Memória
- Usa: 🤖 IA, 🔊 Fala (TTS), 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 🗺 Gráficos
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, Chart.js, Tailwind, Bootstrap, highlight.js, Monaco, Supabase, Firebase
- Fala com: cdn.jsdelivr.net, unpkg.com, api.groq.com, generativelanguage.googleapis.com, api.openai.com, api.anthropic.com, openrouter.ai, openapi.monica.im, api.deepseek.com, api.x.ai, api.perplexity.ai, registry.npmjs.org, www.npmjs.com, esm.sh, pypi.org
- Algumas funções: $, $$, esc, fmtB, fmtN, usd, agora, pausa, tokensDe, extDe, decode, pareceBinario, inflate, lerZip, CRC
- 🚨 Tem marca da Replit (pode parar fora de lá).

### cirurgião jurídico correto

**app/ferramentas/cirurgiao-juridico.js** — 28.3 KB, 3 linhas, 2 funções
- O que faz: "Cirurgião Jurídico - Correto" — telas/seções: ⚖️ Cirurgião Jurídico - Correto · 📥 Importar Projetos · Projeto A · Projeto B · 🐛 Detectar Bugs (Projeto A) — botões: 📥 Importar · 🐛 Bugs · 🔍 Comparar · 🔎 Pesquisar · 📊 Estrutura · 📋 Arquivos · 🔍 Ocultos · 🗑️ Limpar Tudo · 🔍 Escanear TUDO · 💡 Soluções
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: inputs, escolhe

### colador de links

**app/ferramentas/colador-links.js** — 61.8 KB, 3 linhas, 42 funções
- O que faz: "Colador de Links" — telas/seções: 🔗 Colador de Links · ➕ Adicionar link · 📋 Seus links · 🧪 Meus Códigos · ➕ Guardar um código — botões: 📂 · 📋 · ↗ · ⛶ · ✕ · ← Anterior · Próximo → · 📌 Fixar como aba · 🔗 Links · 🧪 Códigos
- Usa: 💾 Salva no aparelho, 📲 Instalável (PWA)
- Fala com: bucolic-babka-4c12ea.netlify.app, hilarious-profiterole-c0c785.netlify.app, iridescent-speculoos-1db22c.netlify.app, phenomenal-caramel-18cdfe.netlify.app, bejewelled-bienenstitch-3f78dd.netlify.app, claude.ai, maikonadvogadomg-alt.github.io, jorgecaldeira62-gif.github.io, monica.im
- Algumas funções: desligar, rol, uid, ler, gravar, nomeLista, nomeDe, pintar, ir, fixar, tirar, mover, recarregar, pintarJanela, iniciar

### colecionador de comandos

**app/ferramentas/colecionador-comandos.js** — 66.3 KB, 3 linhas, 39 funções
- O que faz: "Colecionador de Comandos" — telas/seções: Comando · 📥 Colar resposta da IA · 📱 Passar para outro aparelho · ' + esc(i.titulo) + ' ' + esc(ONDE[i.onde] || ONDE.outro) + ' — botões: 🎤 · 📥 Colar resposta da IA · ＋ Novo · 💾 Guardar cópia · 📂 Abrir cópia · ＋ Mais um passo (comando seguinte) · Cancelar · ✅ Salvar · 📋 Colar do celular · ✂️ Separar os comandos
- Usa: 🎤 Ditado, 💾 Salva no aparelho
- Fala com: www.d-project.com, www.opensource.org, www.denso-wave.com, ollama.com
- Algumas funções: desligar, rol, req, QR8bitByte, QRBitBuffer, QRPolynomial, QRRSBlock, QRCode, $, esc, semAcento, uid, toast, ler, salvar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### colecionador de receitas

**app/ferramentas/colecionador-receitas.js** — 21.5 KB, 3 linhas, 19 funções
- O que faz: "Colecionador de Receitas" — telas/seções: 📜 Colecionador de Receitas — botões: 🌓 · ⬆ Trazer o que colei · ⬇ Pacote para o AI Studio (.json) · 🗜 Todas como arquivos (.zip) · ☑ Marcar todas · 📋 Copiar o pedido · ✏ Nome · 📋 · ⬇ · 🗑
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Algumas funções: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar, crc, esc, gravar, aviso, arqDe

### comparador de versões

**app/ferramentas/comparador-versoes.js** — 115.9 KB, 3 linhas, 115 funções
- O que faz: "Comparador de Versões" — telas/seções: ⚖️ Comparador de Versões · 1 · Escolher as duas versões · 2 · Quem é cada versão · 3 · O que mudou · Diferença — botões: ⬇ Baixar o relatório (.md)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### comparar

**app/js/60-comparar.js** — 16.0 KB, 244 linhas, 13 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, ⚖️ DJEN/CNJ/tribunal, ☁️ Banco online, 💾 Salva no aparelho, 📷 Câmera, 📲 Instalável (PWA)
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, Firebase
- Algumas funções: raizComum, indice, difLinhas, soEm, comparar, textoRelatorio, bloco, montar, html, det, ligar, verDiferenca, mostra
- 🚨 Tem marca da Replit (pode parar fora de lá).

### conversa celular

**app/ferramentas/ai-studio/js/conversa-celular.js** — 6.5 KB, 86 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: nomeDo, embrulhar, encurtar, botao, comecar

### conversar por voz comum ao ai studio e ao chat oficial

**app/ferramentas/ai-studio/js/voz-conversa.js** — 20.2 KB, 202 linhas, 29 funções
- O que faz: "🎙 CONVERSAR POR VOZ — comum ao ⚡ AI Studio e ao 💬 Chat oficial (05/12)"
- Usa: 🤖 IA, 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Fala com: api.groq.com, generativelanguage.googleapis.com
- Algumas funções: cfg, gravar, usarGravador, esc, SK, ehCaca, PCx, ACOES, saldoTexto, transcrever, escutar, fim, nivel, mandar, instalar

### conversor de imagem econômico

**app/ferramentas/conversor-imagem.js** — 14.9 KB, 3 linhas, 10 funções
- O que faz: "Conversor de Imagem Econômico" — telas/seções: 🖼️ Conversor de Imagem Econômico · 📁 1. Escolha a imagem · ⚙️ 2. Escolha o modo · 🚀 3. Processar · ✅ 4. Resultado — botões: 📝 Extrair Texto (OCR) · 🗜️ Comprimir Imagem · ✨ Ambos · \n ▶ Processar Imagem\n · 🗑️ Limpar · 📋 Copiar Texto · ⬇️ Baixar Imagem
- Usa: 🔎 OCR, 📂 Abre arquivos
- Bibliotecas: Tesseract
- Fala com: cdn.jsdelivr.net
- Algumas funções: carregarImagem, setModo, processar, fazerOCR, fazerComprimir, setProgresso, copiarTexto, baixarImagem, limpar, formatBytes

### core

**app/js/00-core.js** — 9.0 KB, 151 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho, 📂 Abre arquivos
- Algumas funções: modal, done, openDB, tx, reqP

### corretor automático inteligente

**app/ferramentas/corretor-auto.js** — 33.0 KB, 3 linhas, 22 funções
- O que faz: "Corretor Automático Inteligente" — telas/seções: 🔧 Corretor Automático Inteligente · 📊 Resumo de Correções · 🎯 Prioridade de Correção · 🔧 Todas as Correções Sugeridas · ✅ Aplicar Correções — botões: Selecionar ZIP · 📊 Visão Geral · 🔧 Correções · ✅ Aplicar Fixes · 👁️ Pré-visualização · ✅ Selecionar Tudo · ❌ Desselecionar Tudo · 🤖 Apenas Auto-fix · 🚀 Aplicar Selecionadas · \n ⬇️ Baixar ZIP com Correções\n
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: handleFile, generateFixes, generateJSFixes, getData, getData, generateJSONFixes, generateHTMLFixes, displayResults, switchTab, toggleFix, updateSelectedCount, selectAllFixes, deselectAllFixes, selectAutoFixes, applySelectedFixes
- 🚨 Tem marca da Replit (pode parar fora de lá).

### dashboard de monitoramento projeto jurídico

**app/ferramentas/dashboard-projeto.js** — 31.2 KB, 3 linhas, 5 funções
- O que faz: "Dashboard de Monitoramento - Projeto Jurídico" — telas/seções: 📊 Dashboard de Monitoramento — botões: \n 🔄 Atualizar\n · Selecionar ZIP · 📊 Visão Geral · ⚡ Performance · ❤️ Saúde · ⚠️ Alertas · 📈 Timeline · 📉 Analytics
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: handleFile, analyzeProjectForMonitoring, updateDashboard, switchTab, refreshDashboard

### desembrulhar

**app/ferramentas/desembrulhar.js** — 23.1 KB, 3 linhas, 14 funções
- O que faz: "Desembrulhar" — telas/seções: ' + LB.esc(titulo) + ' · ' + esc(x.nome) + ' · ✅ Achei ' + achados.length + ' código(s) dentro de ' + esc(nome) + ' — botões: Cancelar · OK · ' + LB.esc(sim || 'Sim') + ' · Usar um .html do projeto escolhido · Fechar · ➕ Abrir todos como projeto · ⬇ Baixar todos (.zip) · 👁 ver · ⬇
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: P, ehHTML, pareceB64, deB64, tituloDe, procurarNoJS, op, andar, procurar, rec, desembrulhar, add, tela, rodar

### destravar html

**app/ferramentas/destravar-html.js** — 107.8 KB, 3 linhas, 106 funções
- O que faz: "🔓 Destravar HTML" — telas/seções: 🔓 Destravar HTML — botões: 📥 Escolher HTML ou ZIP · 🧹 Limpar o cache daqui · ⬇ Baixar ' + saida.nome + ' · 📤 Mandar (WhatsApp, Arquivos…)
- Usa: 🗜 ZIP, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

### detector unificador de dependências

**app/ferramentas/dependencias.js** — 33.2 KB, 3 linhas, 2 funções
- O que faz: "Detector + Unificador de Dependências" — telas/seções: 📦 Detector + Unificador de Dependências · 📁 Carregar Projeto · 📊 Informações · 🔍 Dependências Encontradas · 🔗 Unificar Dependências — botões: 📁 Upload · 🔍 Detectar · 🔗 Unificar · 🔄 Converter · 💾 Exportar · 🔍 Detectar Dependências · 🗑️ Limpar · 🔗 Unificar Agora · npm · pnpm
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: inputs, escolhe

### diff min

**app/lib/diff.min.js** — 17.1 KB, 1 linhas, 38 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Algumas funções: t, d, w, e, i, L, f, n, c, x, p, m, C, n, o

### dissecador de código

**app/ferramentas/dissecador.js** — 28.2 KB, 3 linhas, 26 funções
- O que faz: "🔬 Dissecador de Código" — telas/seções: 🔬 Dissecador de Código · ' + E(titulo) + ' · 📋 Índice · 🧩 Blocos · ' + E(b.titulo) + ' L' + b.ini + '–L' + b.fim + ' — botões: Usar este código · 💾 Baixar análise · 🗜 Baixar blocos (ZIP) · 🗑 Outro arquivo · 📂 Escolher outro arquivo deste ZIP · 📋 Copiar · 💾 Salvar · 🤖 Explicar
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, E, aviso, baixar, tamanho, tipoDe, quemConversa, topoJ, abrirArquivo, abrirZip, carregar, gerarIndice, palavra, rastrear, dissecar

### dividir e juntar

**app/ferramentas/dividir-juntar.js** — 17.5 KB, 3 linhas, 16 funções
- O que faz: "✂️ Dividir e Juntar" — telas/seções: ✂️ Dividir e 🧩 Juntar · 🧩 Juntar um projeto num HTML único · ✂️ Dividir um HTML grande em pedaços · 📄 Cortar arquivo grande em partes · 🔗 Juntar partes num arquivo só — botões: 🧩 Projeto → 1 HTML · ✂️ 1 HTML → projeto · 📄 Arquivo grande → partes · 🔗 Partes → 1 arquivo · 📂 Escolher ZIP ou arquivos · 📂 Escolher o HTML · 📂 Escolher arquivo · 📂 Escolher partes ou ZIP
- Usa: 🗜 ZIP, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Algumas funções: $, E, baixar, log, ext, b64, norm, lerProjeto, juntar, achar, dataUri, cssDentro, dividir, num, inputs

### e titulo r nome

**app/ferramentas/ai-studio/js/juridico-motor.js** — 14.1 KB, 179 linhas, 12 funções
- O que faz: "' + e(titulo(r, nome)) + '"
- Usa: 📝 Word, 🗜 ZIP
- Bibliotecas: pdf.js, JSZip
- Fala com: cdn.jsdelivr.net, cdnjs.cloudflare.com
- Algumas funções: lerPdf, lerDocx, dataBr, fd, escRe, trecho, organizar, limpar, titulo, paraIA, textoLimpo, paginaHtml

### editor projeto terminal ai studio

**app/ferramentas/ai-studio/js/editor-projeto.js** — 16.1 KB, 183 linhas, 21 funções
- O que faz: "💻 Editor ↔ Projeto ↔ Terminal — AI Studio (04/12)"
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, toast, _pausa, _aviso, _grande, langDe, tirarPastaDeFora, lerArquivos, doCacaBug, carregarNoEditor, projetoDasAbas, rodar, baixarZip, noTerminal, trazerDoPC

### expo core

**app/js/lib/expo-core.js** — 13.9 KB, 192 linhas, 11 funções
- O que faz: "========================================================================="
- Usa: 📷 Câmera
- Fala com: expo.dev, u.expo.dev
- Algumas funções: json, raizDe, slugDe, ler, permissoes, tem, consertar, existe, tirarImg, limpa, base
- 🚨 Tem marca da Replit (pode parar fora de lá).

### extrator de regras

**app/ferramentas/extrator-regras.js** — 19.2 KB, 3 linhas, 19 funções
- O que faz: "Extrator de Regras" — telas/seções: 🧩 Extrator de Regras · ' + (k + 1) + '. ' + E(i.titulo) + ' — botões: 📂 Escolher arquivos · ☑ Marcar todos · ⬇ Baixar o índice (.md) · 🤖 Resumir os marcados · ➕ Levar os marcados para o jurídico · 🤖 Resumir · ↩ Original · ➕ Levar
- Usa: 📝 Word, 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: desligar, rol, $, E, nota, tipoSugerido, deCodigo, deJSON, anda, deTexto, ehTitulo, deDocx, lerUm, processar, visiveis

### faxina sk

**app/ferramentas/faxina-sk.js** — 431.7 KB, 3 linhas, 379 funções
- O que faz: "🧹 Faxina SK" — telas/seções: O que eu reconheci · Leitor Universal de Arquivos · Arraste seu arquivo aqui ou clique para selecionar · 📝 System Prompt · 💻 ${esc(tab.name || 'código_' + ti)} ${lang} — botões: 📱 Celular · ⌨️ Terminal · ♻️ Backup · 🧩 Projeto · 🎯 Ver e mudar · ☁️ Repositório · 🔐 Cofre · ⬇ Baixar tudo (.zip com as pastas) · 🤖 Mandar tudo para a IA (conversa) · ⬇
- Usa: 📝 Word, 🗜 ZIP, 🐙 GitHub, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### ferramentas

**app/js/40-ferramentas.js** — 18.4 KB, 241 linhas, 29 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP
- Algumas funções: REG, baixar, tenta, campo, comKit, lista, porId, esperarHub, olha, criarFrame, noFrame, alimentar, abrir, abrirComparacao, guardarRelatorio

### gerador de apk eas config

**app/ferramentas/gerar-apk-eas.js** — 18.6 KB, 3 linhas, 6 funções
- O que faz: "Gerador de APK — EAS Config" — telas/seções: Gerador de Config EAS · \n 1. Importar Projeto (ZIP)\n · \n 2. Configurar seu App\n · \n 3. Tipo de Build\n · ✅ Arquivos gerados! — botões: \n ⚡ Gerar Arquivos e Baixar ZIP\n
- Usa: 🗜 ZIP
- Bibliotecas: JSZip, Tailwind
- Fala com: cdn.tailwindcss.com, expo.dev
- Algumas funções: loadZip, processZipFile, autoSlug, autoPackage, selectBuild, generateFiles

### gerador de relatório extrator de arquivos

**app/ferramentas/gerador-relatorio.js** — 24.2 KB, 3 linhas, 12 funções
- O que faz: "Gerador de Relatório + Extrator de Arquivos" — telas/seções: 📋 Gerador de Relatório + Extrator de Arquivos · Arquivo · ❌ Erro ao processar · 📊 Estatísticas Gerais · 📁 Arquivos — botões: Selecionar ZIP · ✕ · ⬇️ Baixar Arquivo · 📋 Copiar Código · Fechar · 📊 Exportar Relatório · 👁️ · ⬇️ · 🔍
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: handleFile, getFileType, displayReport, filterFiles, viewFile, analyzeFile, downloadFile, downloadCurrentFile, copyCurrentFile, closeModal, exportReport, escapeHtml
- 🚨 Tem marca da Replit (pode parar fora de lá).

### gerador eas build

**app/ferramentas/gerador-eas.js** — 27.8 KB, 3 linhas, 13 funções
- O que faz: "📱 Gerador EAS Build" — telas/seções: 📱 Gerador de Configuração EAS Build · 👤 Dados da Conta · 📱 Configurações do App · 🔑 Token (onde colocar) · 🔄 GitHub Actions — botões: ⚡ Gerar automaticamente · ⚡ Gerar Todos os Arquivos → · 💾 Baixar ZIP com todos os arquivos · Ver configurações → · 📋 Copiar
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: switchTab, autoId, atualizar, importarProjeto, preencherDados, gerarTudo, renderArquivos, copiar, exportarZip, fileIcon, esc, escHtml, loadJSZ

### gerenciador de chaves

**app/ferramentas/chaves.js** — 17.6 KB, 3 linhas, 20 funções
- O que faz: "Gerenciador de Chaves" — telas/seções: 🔑 Gerenciador de Chaves 27/11 · Minhas chaves · ' + E(i.nome) + ' — botões: 🔓 Abrir · 👁 · 💾 Guardar · Limpar · ⬇ JSON · ⬇ Markdown · ⬇ HTML · ⬆ Trazer de um arquivo · Salvar senha · 📋 Copiar
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: corsproxy.io, generativelanguage.googleapis.com, api.groq.com, api.openai.com, openrouter.ai, openapi.monica.im, api.perplexity.ai
- Algumas funções: $, E, aviso, b64, de64, chaveDe, ler, gravar, abrir, inicio, esconder, nomeTipo, pintar, limpar, buscar

### guardar e puxar as receitas igual no ai studio no caça bug no mini sk e n

**app/ferramentas/ai-studio/js/receitas-guardar.js** — 11.2 KB, 128 linhas, 21 funções
- O que faz: "💾 GUARDAR E PUXAR AS RECEITAS — igual no AI Studio, no Caça-Bug, no Mini SK e n"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: cfg, salvarCfg, temToken, esc, enc, dec, limpo, juntar, gh, base, lerNuvem, mandarNuvem, auto, copiarTexto, copiarVelho

### ia

**app/js/70-ia.js** — 11.3 KB, 132 linhas, 15 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 📂 Abre arquivos
- Algumas funções: quadro, mandar, esconderChaves, colar, precisaProjeto, CHAT_URL, carregarQuadro, por, trocarChat, acao, escolher, pintar, ajustarAltura, entregarAoChat, montar

### iara mapeador profissional de dependências

**app/ferramentas/iara-mapeador.js** — 31.4 KB, 3 linhas, 32 funções
- O que faz: "Iara 2.0 - Mapeador Profissional de Dependências" — telas/seções: 🕸️ Iara 2.0 — Mapeador Profissional · 📂 Nenhum arquivo carregado · 📄 Arquivo · 📥 Importa (${file.imports.length}) · 📤 Importado por (${file.importedBy.length}) — botões: 🔄 Reorganizar · 📋 Painel · 📊 Relatório · 💾 Baixar · 📈 Estatísticas · 🗑️ Limpar
- Usa: 📄 PDF, 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: jsPDF, pdf.js, JSZip
- Fala com: cdnjs.cloudflare.com
- Algumas funções: resizeCanvas, loadFiles, loadZip, loadTarGz, loadTar, isCodeFile, addFile, finishLoading, parseImports, resolveImportedBy, resolveImport, detectCycles, dfs, buildNodes, layoutGraph

### índice do zip ai studio

**app/ferramentas/ai-studio/js/zip-indice.js** — 5.2 KB, 50 linhas, 5 funções
- O que faz: "📑 Índice do zip — AI Studio (04/12)"
- Algumas funções: tok, visiveis, total, pintar, fim

### janela do pc igual ao mini sk para pc um botão para a janela ir de

**app/js/janela-pc.js** — 1.7 KB, 20 linhas, 3 funções
- O que faz: "🖥 JANELA DO PC (18/11) — igual ao Mini SK para PC: um botão para a janela ir de"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, por, botao

### jszip min (3 versões)

**app/ferramentas/ai-studio/lib/jszip.min.js** ⭐ mais completa — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**app/ferramentas/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

**app/lib/jszip.min.js** — 95.3 KB, 13 linhas, 96 funções
- O que faz: (sem títulos nem botões: provavelmente é só lógica, um módulo .js)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

### juntador de projetos plus

**app/ferramentas/juntador-plus.js** — 31.4 KB, 3 linhas, 21 funções
- O que faz: "Juntador de Projetos — Plus" — telas/seções: 🔧 Juntador de Projetos — Plus · 📁 1. Adicione os arquivos do projeto · ⚙️ 2. Opções de junção · 🚀 3. Juntar tudo · 🔍 Página por página: estica ou trava? — botões: ⚡ Juntar Arquivos · 🔍 O que estica / trava · 🗑️ Limpar · 🧪 Testar agora (abre e mostra os erros) · 👁 Prévia · ⬇️ Baixar HTML Unificado · 📋 Copiar Código · 📤 Enviar · ⭐ Principal · ↑
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, esc, fmt, ICO, por, adicionar, render, log, pega, resolver, acha, b64, rola, opcoesCor, corrigir

### juntar mds

**app/ferramentas/juntar-mds.js** — 15.1 KB, 3 linhas, 15 funções
- O que faz: "Juntar MDs" — telas/seções: 📚 Juntar MDs num só · 1. Escolha os arquivos · 2. Como juntar · 3. Pronto · 🗂 Projeto inteiro (pasta grande, até 10 GB) — pelo Termux — botões: 🌓 · 🗑 Limpar lista · ⬇ Baixar o MD único · 📋 Copiar · 📤 Compartilhar · 📋 Copiar comando · 📋 Copiar comando do Termux · 📋 Copiar comando do PC · ▲ · ▼
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: $, aviso, ler, gravar, tema, ehMd, natural, carregarJSZip, receber, desenhar, ancora, juntar, nomeArq, copiarTexto, montarP

### kits do terminal embutidos gerado funcionam mesmo abrindo o caça bug como ar

**app/js/lib/kits-embutidos.js** — 47.6 KB, 3 linhas, 16 funções
- O que faz: "Kits do terminal embutidos (gerado) — funcionam mesmo abrindo o Caça-Bug como ar"
- Usa: 📝 Word, 📲 Instalável (PWA)
- Algumas funções: $, H, esc, data, aviso, api, acompanhar, pintar, resumo, quemFica, repetidos, rodape, grandes, apks, download
- 🚨 Tem marca da Replit (pode parar fora de lá).

### kits do terminal meu chat voz servir juntar dividir faxina embutidos

**app/ferramentas/ai-studio/js/kits-terminal.js** — 49.1 KB, 3 linhas, 16 funções
- O que faz: "Kits do terminal (Meu Chat): voz, servir, juntar, dividir, faxina — embutidos */"
- Usa: 🔊 Fala (TTS), 📝 Word
- Algumas funções: $, H, esc, data, aviso, api, acompanhar, pintar, resumo, quemFica, repetidos, rodape, grandes, apks, download
- 🚨 Tem marca da Replit (pode parar fora de lá).

### laboratório html

**app/ferramentas/laboratorio-html.js** — 447.6 KB, 3 linhas, 350 funções
- O que faz: "🧪 Laboratório HTML" — telas/seções: Jogue aqui o seu projeto · ♻️ Restaurador Universal v21/11-A · O que eu reconheci · Leitor Universal de Arquivos · Arraste seu arquivo aqui ou clique para selecionar — botões: ↩ Desfazer · 📥 Abrir · ➕ · ⬇ ZIP · 📤 · 🗑 · 🎯 Ver e mudar · 🔧 Consertar · ⚛️ React · 🔎 Procurar e trocar
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip, React, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com, api.groq.com, openrouter.ai, api.openai.com, api.deepseek.com, api.mistral.ai, api.perplexity.ai, api.x.ai, generativelanguage.googleapis.com, api.anthropic.com, laboratorio-html.local
- Algumas funções: $, esc, msg, nome, resumo, marcar, naFonte, noPalco, palco, textoLimpo, carregar, montarParaVer, ler, mostrar, destacar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### leitor md

**app/ferramentas/leitor-md.js** — 7.9 KB, 3 linhas, 6 funções
- O que faz: "Leitor MD" — botões: 📂 Abrir .md (ou o .zip do projeto) · 📋 Copiar o texto · 📋 · ⌨️ Terminal
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: ESC, mdHtml, inl, fechar, mostrar, juntar

### leitor universal de arquivos (2 versões)

**app/ferramentas/leitor-backup.js** ⭐ mais completa — 45.1 KB, 3 linhas, 31 funções
- O que faz: "📂 Leitor Universal de Arquivos" — telas/seções: Leitor Universal de Arquivos · Arraste seu arquivo aqui ou clique para selecionar · 📝 System Prompt · 💻 ${esc(tab.name || 'código_' + ti)} ${lang} · 🔑 Chaves de API — botões: 🔄 Novo arquivo · \n 📁 Selecionar Arquivo\n · 📊 Visão Geral · 💬 Conversas · 💻 Códigos · ⚙️ Configurações · 🧠 Memórias · 📄 Bruto · 📄 TXT · 📝 Markdown
- Usa: 📂 Abre arquivos
- Algumas funções: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS

**app/ferramentas/leitor.js** — 45.1 KB, 3 linhas, 31 funções
- O que faz: "📂 Leitor Universal de Arquivos" — telas/seções: Leitor Universal de Arquivos · Arraste seu arquivo aqui ou clique para selecionar · 📝 System Prompt · 💻 ${esc(tab.name || 'código_' + ti)} ${lang} · 🔑 Chaves de API — botões: 🔄 Novo arquivo · \n 📁 Selecionar Arquivo\n · 📊 Visão Geral · 💬 Conversas · 💻 Códigos · ⚙️ Configurações · 🧠 Memórias · 📄 Bruto · 📄 TXT · 📝 Markdown
- Usa: 📂 Abre arquivos
- Algumas funções: processFile, detectFormat, renderAll, renderAIStudio, renderMsg, renderChatGPT, renderMessages, renderGenericJSON, renderText, renderRaw, showTab, toggleConv, resetApp, esc, escJS

### lib pako min js

**app/lib/pako.min.js** — 44.9 KB, 3 linhas, 49 funções
- O que faz: "lib/pako.min.js */"
- Algumas funções: r, h, c, i, s, o, d, N, O, D, I, U, T, F, L

### limpa projeto

**app/ferramentas/limpa-projeto.js** — 18.7 KB, 3 linhas, 13 funções
- O que faz: "Limpa Projeto" — telas/seções: 🧽 Limpa Projeto · 📦 Baixar o projeto limpo — botões: 📦 Escolher o .zip · 📁 Escolher a pasta · 📦 Baixar o .zip limpo · ☑ todos · ☐ nenhum
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, esc, fmt, pausa, indiceZip, u64, bytesDe, st, analisar, resolver, tentar, pintar, soma
- 🚨 Tem marca da Replit (pode parar fora de lá).

### limpo

**app/js/46-limpo.js** — 6.6 KB, 92 linhas, 6 funções
- O que faz: "========================================================================="
- Algumas funções: raizDe, medir, abrir, marcados, conta, gerar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### mapa de rotas

**app/ferramentas/mapa-rotas.js** — 18.6 KB, 3 linhas, 15 funções
- O que faz: "Mapa de Rotas" — telas/seções: 🧭 Mapa de Rotas 🌙 — botões: 🌙 · ➕ Juntar o que colei · 🧭 Montar o mapa · 🧽 Começar de novo · 📋 Copiar o mapa · 📤 Compartilhar · ⬇ Baixar .md · ✂️ Dividir em partes (para a IA) · 📋 Copiar
- Usa: 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: $, pintaTema, limparSegredos, juntar, mostrarArqs, normal, extrair, pegar, esc, situacao, montarMD, pintar, copiar, nomeArq, baixar

### mapeador de projeto

**app/ferramentas/mapeador.js** — 38.0 KB, 3 linhas, 36 funções
- O que faz: "🗺 Mapeador de Projeto" — botões: 📂 Abrir ZIP ou arquivos · ☰ Arquivos · Todos · JS/TS · HTML · CSS · 📑 Relatório · 🖼 PNG · 🗑 Limpar · ⇅
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, E, redimensionar, norm, dorme, abrir, lerAliases, tem, importsDe, ehLocal, resolver, classe, icone, cor, selo
- 🚨 Tem marca da Replit (pode parar fora de lá).

### md vivo ai studio o md aparece arrumado igual o mini sk e os bl

**app/ferramentas/ai-studio/js/md-vivo.js** — 5.8 KB, 45 linhas, 6 funções
- O que faz: "📑 MD VIVO — AI Studio (17/12): o .md aparece arrumado (igual o Mini SK) e os bl"
- Algumas funções: ESC, mdHtml, inl, fechar, terminal, toast

### medidor de imagem

**app/ferramentas/medidor-imagem.js** — 12.0 KB, 3 linhas, 12 funções
- O que faz: "Medidor de Imagem" — telas/seções: Medidor de Imagem · ' + E(it.nome) + ' — botões: 👁 Ver como a IA recebe (Média) · 👁 Ver na Alta (768) · ✕ Fechar
- Algumas funções: $, E, fmt, kb, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar

### mesa medidor de imagem html preparador pprinfs html conversor html

**app/ferramentas/imagem.js** — 67.6 KB, 3 linhas, 38 funções
- O que faz: "Mesa: Medidor-de-Imagem.html + Preparador-pprinfs.html + Conversor-1.html" — botões: 📤 Pegar texto · 📥 Colar aqui
- Usa: 🔎 OCR, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: Tesseract
- Fala com: cdn.jsdelivr.net
- Algumas funções: $, E, fmt, kb, caber, gemini, claude, openai, abrirImagem, versao, linhas, pintar, trocarAba, adicionarImagens, soltarArquivos

### meu caminho

**app/ferramentas/meu-caminho.js** — 48.7 KB, 3 linhas, 32 funções
- O que faz: "Meu Caminho" — telas/seções: 🗺 Meu roteiro · ' + nome + ' · ✍️ O meu roteiro escrito · 🩺 Consultas · 📌 Próximas — botões: ' + m.icone + ' ' + OF.esc(m.nome) + ' · ' + i + ' · 💾 Guardar o dia · 📋 Copiar a conversa · 📋 Ver outros modelos · 💾 Guardar ⚙️ · ↩️ Voltar ao texto original · 🗑 Apagar esta conversa · ' + x.nome + ' · 🗑
- Usa: 🤖 IA, 📄 PDF, 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: pdf.js, JSZip
- Fala com: cvv.org.br, generativelanguage.googleapis.com, api.groq.com, openrouter.ai
- Algumas funções: desligar, rol, pintar, reg, qualProv, cfg, jeito, promptDe, modelo, explicar, perguntar, lista, status, pintar, chaveDigitada

### modo econômico ai studio

**app/ferramentas/ai-studio/js/economico.js** — 6.0 KB, 76 linhas, 6 funções
- O que faz: "💰 Modo econômico — AI Studio (04/12)"
- Usa: 💾 Salva no aparelho
- Algumas funções: limpo, aplicar, esc, tok, mostrar, botao

### modo juridico

**app/ferramentas/ai-studio/js/modo-juridico.js** — 30.3 KB, 277 linhas, 37 funções
- O que faz: "========================================================================="
- Usa: 📝 Word, 🗜 ZIP, 🔎 OCR, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: pdf.js, JSZip, Tesseract
- Fala com: cdn.jsdelivr.net, api.github.com, github.com
- Algumas funções: $id, E, toast, pausa, pdf, lerArquivo, semTexto, ocrPaginas, tokenGH, gh, doRepositorio, temT, noPC, ehCel, ondeT

### monta projeto

**app/ferramentas/monta-projeto.js** — 27.0 KB, 3 linhas, 25 funções
- O que faz: "Monta Projeto" — telas/seções: 🧩 Monta Projeto · 1. Entrada · 2. Arquivos achados · 3. Relatório · 🧵 Juntar em 1 página (a ordem importa) — botões: 🔍 Achar os arquivos no texto · 📂 Arquivos / .zip / conversa (.md .txt) · 👁 Prévia juntada · ⬇ Baixar a página juntada · 📦 Baixar projeto (.zip) · 📄 Baixar como 1 arquivo .html · 👁 Prévia da página principal · 📤 Enviar (Drive, WhatsApp…) · 👁 Ver · ▶ Abrir
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, esc, limpa, ehTexto, por, extrair, atual, pintar, mover, renomear, principal, resolver, refsDe, relatorio, b64

### montador sk

**app/ferramentas/montador.js** — 135.1 KB, 3 linhas, 144 funções
- O que faz: "Montador SK" — botões: ↩ Voltar atrás · 1 📂 Abrir · 2 🔎 Relatório · 3 🧪 Testar · 4 🧩 Montar · 5 ⬇ Baixar · ⬇ Baixar relatório · Como está · 1️⃣ Tirar as travas · 2️⃣ Tirar travas + casca do Caça-Bug
- Usa: 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: solto, s, u, o, h, A, n, s, n, f, s, n, s, h, i

### montador universal

**app/ferramentas/montador-universal.js** — 182.2 KB, 3 linhas, 142 funções
- O que faz: "Montador Universal" — telas/seções: 🧩 Montador Universal · 1. Arquivo · Regras do modelo · Converter para · 📚 Modelos — botões: 📂 Abrir qualquer arquivo · ✍️ Colar texto · 📁 Itens · 🔢 Linhas · 👁 Original · 🧩 Regras · ✅ Resultado · ⤓ Converter e baixar · 📚 Modelos · ☑ Todos
- Usa: 📄 PDF, 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: pdf.js, JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, cdnjs.cloudflare.com, cdn.jsdelivr.net
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h

### navegador mini sk

**electron/navegador.html** — 5.2 KB, 71 linhas, 5 funções
- O que faz: "🌐 Navegador — Mini SK" — botões: ◀ · ▶ · ↻ · ↗
- Usa: 🌐 Pesquisa na internet, 💾 Salva no aparelho
- Fala com: duckduckgo.com
- Algumas funções: historico, guardar, arrumar, ir, botoes

### organizar

**app/js/45-organizar.js** — 4.7 KB, 54 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP
- Algumas funções: $, montar, analisar, num, zipar

### organizar core

**app/js/lib/organizar-core.js** — 24.1 KB, 347 linhas, 22 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📲 Instalável (PWA)
- Bibliotecas: JSZip, CodeMirror
- Algumas funções: base, dir, ext, norm, slug, chaveConteudo, hash, assuntoDe, incompleto, ehModuloES, sintaxe, conversaColada, tentarConsertar, resumo, cortar

### partes juntar

**app/ferramentas/ai-studio/js/partes-juntar.js** — 10.7 KB, 108 linhas, 15 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: $, toast, esc, lerTam, gravarTam, dividir, pCaixa, baixar, copiar, abrir, pintar, digitou, mudou, clique, botao

### pc extras

**app/ferramentas/ai-studio/js/pc-extras.js** — 34.6 KB, 389 linhas, 44 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 🔎 OCR, 💾 Salva no aparelho
- Bibliotecas: Tesseract
- Fala com: cdn.jsdelivr.net
- Algumas funções: $id, tokenTerm, virouPC, acharTerminalPC, fim, sondar, fim, esc, lerPref, gravarPref, toast, decodificar, fotoEmTexto, carregarTesseract, ocr

### plano core

**app/js/lib/plano-core.js** — 15.1 KB, 171 linhas, 12 funções
- O que faz: "========================================================================="
- Usa: ☁️ Banco online
- Algumas funções: ext, uniq, normRota, arvore, andar, gerar, chave, dedup, temRota, tem, markdown, tab
- 🚨 Tem marca da Replit (pode parar fora de lá).

### playground ia saulo

**app/ferramentas/playground.js** — 48.4 KB, 3 linhas, 55 funções
- O que faz: "Playground IA — Saulo" — telas/seções: 📁 Meus Projetos · 🔑 Configurar IA · Playground IA — Saulo · ⚛️ React Playground — botões: 🌐 HTML · ⚛️ React · 🐍 Python · 📂 · 💾 Salvar · 💾➕ · 📁 · ⬇️ · 📊 · 📋
- Usa: 🤖 IA, 🎤 Ditado, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: React
- Fala com: unpkg.com, cdn.jsdelivr.net, generativelanguage.googleapis.com, api.openai.com
- Algumas funções: App, updateLineNumbers, saveCurrentTab, loadEditorContent, switchTab, updateTabs, switchMode, startQuickEdit, applyQuickEdit, cancelQuickEdit, togglePreviewSize, buildDocument, run, updatePreview, toggleAuto

### ponte com quem abriu o ai studio caça bug jurídico

**app/ferramentas/ai-studio/js/ponte-pai.js** — 1.8 KB, 28 linhas, 2 funções
- O que faz: "🔗 Ponte com quem abriu o AI Studio (Caça-Bug, jurídico…) — 04/12"
- Algumas funções: colar, avisar

### porteiro raio x e testador de apis

**app/ferramentas/porteiro.js** — 149.0 KB, 3 linhas, 147 funções
- O que faz: "Porteiro — Raio-X e Testador de APIs" — telas/seções: 🧪 Testador de APIs · 1. 📂 Projeto · 2. 🔎 O que achei · 🩻 Raio-X do projeto · 3. ▶ Testar — botões: 📁 Escolher uma pasta · 🛣 Rotas do servidor · 📞 Chamadas da tela · ❗ Problemas · 🌐 Sites de fora e chaves · 🏗 Estrutura · 🗄 Banco · 🐞 Erros · 🔧 Replit e Autofix · ▶ Testar TODAS as rotas
- Usa: 🤖 IA, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip, Tailwind, Supabase, Firebase
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, generativelanguage.googleapis.com, api.groq.com, openrouter.ai
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### preparador universal

**app/ferramentas/preparador.js** — 150.0 KB, 3 linhas, 126 funções
- O que faz: "Preparador Universal" — telas/seções: 🧰 Preparador Universal · 1. Importar o projeto · 2. O que tem dentro · Qual app preparar? · 3. Como vai se chamar — botões: ⚙️ Preparar · ⬇ Salvar · 📤 Enviar (Arquivos, Drive, WhatsApp…) · ⬇ Salvar só o site · 📤 Enviar só o site
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### preparar prints para ia

**app/ferramentas/preparar-prints.js** — 25.9 KB, 3 linhas, 14 funções
- O que faz: "Preparar Prints para IA" — telas/seções: 🖼️ Preparar Prints para IA — botões: 🖼️ Juntar tudo em 1 imagem · 🗑️ Limpar · ⬇️ Baixar imagem · 📋 Copiar como código · 📦 Reduzir todas · 💻 Converter para código · 📋 Copiar tudo · ✕ · ⬇️
- Usa: 📂 Abre arquivos
- Algumas funções: trocarAba, adicionarImagens, soltarArquivos, atualizarGrade, removerImagem, limparImagens, gerarMosaico, baixarMosaico, copiarMosaicoBase64, reduzirTodas, converterBase64, copiarBase64, reduzirImagem, baixarImagem

### previa viva

**app/ferramentas/ai-studio/js/previa-viva.js** — 13.4 KB, 128 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Bibliotecas: Tailwind
- Fala com: cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: ext, b64, carregarBabel, montar, dirDe, norm, achar, resolver, dataUri, cssCom, modulo, visita, aviso, achar, bin

### procurar e substituir

**app/ferramentas/procurar.js** — 24.6 KB, 3 linhas, 17 funções
- O que faz: "Procurar e Substituir" — telas/seções: 🔍 Procurar e Substituir — botões: 🔄 Substituir tudo · 🔢 Contar quantas vezes aparece · 🗑️ Limpar tudo · 📋 Copiar código corrigido · ♻️ Usar como nova entrada · ➕ Adicionar mais um par · 🗑️ Limpar · 🗑️ Limpar histórico · ✕
- Usa: 🤖 IA
- Fala com: generativelanguage.googleapis.com, openapi.monica.im
- Algumas funções: trocarAba, preencherAtalho, contarOcorrencias, fazerSubstituicao, copiarResultado, copiarMulti, usarComoEntrada, limparTudo, adicionarPar, removerPar, fazerMultiplo, limparMultiplo, atualizarHistorico, limparHistorico, escapeRegex
- 🚨 Tem marca da Replit (pode parar fora de lá).

### projeto

**app/js/30-projeto.js** — 13.1 KB, 215 linhas, 16 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP, 📲 Instalável (PWA)
- Algumas funções: listar, pegar, entradasDe, guardar, escolher, apagar, arquivoZip, semExt, importarArquivos, texto, raizComum, mascara, examinarIndex, diagnostico, tem
- 🚨 Tem marca da Replit (pode parar fora de lá).

### projeto lab

**app/ferramentas/projeto-lab.js** — 156.9 KB, 3 linhas, 145 funções
- O que faz: "Projeto Lab" — telas/seções: 📂 Carregar projeto · ⚙️ Configurações da IA · 🔬 Projeto Lab — raio-x de projetos · 🧩 O que tem dentro · 👁️ Pastas e arquivos ocultos — botões: 📂 · ✕ · ⇄ · 🤖 IA · ⚙️ · 📊 Resumo · 📁 Arquivos · 🩺 Problemas 0 · 📦 Dependências · 🔌 API
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho
- Bibliotecas: Tailwind
- Fala com: api.openai.com, api.groq.com, openrouter.ai, api.deepseek.com, api.mistral.ai, api.x.ai, generativelanguage.googleapis.com, api.anthropic.com
- Algumas funções: $, esc, tick, R, fmtSize, fmtDate, normPath, dirname, basename, extOf, joinPath, hex, inflate, mask, lineFinder
- 🚨 Tem marca da Replit (pode parar fora de lá).

### pwa builder gerador de instalação

**app/ferramentas/pwa-builder.js** — 29.0 KB, 3 linhas, 13 funções
- O que faz: "🔧 PWA Builder — Gerador de Instalação" — telas/seções: 🔧 PWA Builder · ⚠️ Erro · ${name} — botões: 🔧 Gerar Tudo · 📄 Baixar manifest.json · ⚙️ Baixar service-worker.js · 🌐 Baixar index.html
- Usa: 📲 Instalável (PWA)
- Algumas funções: toggleProjectOptions, updateIconPreview, generateManifest, generateSW, generateHTML, generateIconBlob, downloadFile, downloadManifest, downloadSW, downloadHTML, generateAll, showOutput, showAlert

### pwa corrector simples e funcional

**app/ferramentas/pwa.js** — 24.0 KB, 3 linhas, 25 funções
- O que faz: "PWA Corrector - Simples e Funcional" — telas/seções: ✏️ PWA Corrector - Gerar e Corrigir Código · 📋 Templates Prontos · ⚙️ Gerar Código · Gerar Código Customizado · Corrigir Código — botões: ✏️ Custom · 🔧 Corrigir · 🔄 Refatorar · 🚀 Gerar · ✅ Validar · 🎨 Formatar · 🔍 Analisar · 💾 Salvar · 📋 Copiar · ⬇️ Baixar
- Usa: 💾 Salva no aparelho
- Algumas funções: mostrarToast, mudarAba, mostrarHistorico, fecharModal, carregarTemplate, gerarCodigoCustom, exemplo, corrigirCodigo, refatorarCodigo, validarCodigo, formatarCodigo, analisarCodigo, salvarArquivo, salvarHistorico, carregarHistorico

### raio x

**app/ferramentas/raiox.js** — 32.2 KB, 3 linhas, 13 funções
- O que faz: "Raio-X" — telas/seções: ' + LB.esc(titulo) + ' · 🔍 Raio-X de APK e .EXE — botões: Cancelar · OK · ' + LB.esc(sim || 'Sim') + ' · ⬇ Relatório (.md) · 📋 Copiar relatório · ⬇ Baixar desmontado (.zip) · ➕ Abrir a parte web como projeto · 🤖 Perguntar à IA
- Usa: 🔊 Fala (TTS), 🎤 Ditado, 📄 PDF, 📝 Word, 🗜 ZIP, 🔎 OCR, ⚖️ DJEN/CNJ/tribunal, ☁️ Banco online, 📂 Abre arquivos
- Bibliotecas: jsPDF, pdf.js, JSZip, Tesseract, mammoth, docx, Tailwind, Firebase
- Algumas funções: P, mascara, kb, examinar, tam, tem, inflar, textoAscii, examinarExe, busca, temTexto, tela, mostrar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### raio x da pasta

**app/ferramentas/raio-x-pasta.js** — 20.0 KB, 3 linhas, 14 funções
- O que faz: "Raio-X da Pasta" — telas/seções: 🗂 Raio-X da Pasta · 📦 Levar só o que presta · ' + esc(FONTE.nome) + ' — botões: 📦 Escolher o .zip (qualquer tamanho) · 📁 Escolher a pasta · 📦 Montar o .zip com o que está marcado · ⬇ · ✕ · 👁
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: $, esc, fmt, pausa, indiceZip, u64, bytesDe, SUSPEITO, st, montar, somar, linhaArq, pintar, baixar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### raio x de pacotes

**app/ferramentas/raiox-pacotes.js** — 116.0 KB, 3 linhas, 110 funções
- O que faz: "Raio-X de Pacotes" — telas/seções: 🩻 Raio-X de Pacotes · 📊 Relatório de todas as versões · 🔁 O que mudou de uma para a seguinte · 📂 O que tem dentro — botões: ⬇ Baixar o relatório (.md)
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### raio x de projetos

**app/ferramentas/raiox-projetos.js** — 93.4 KB, 3 linhas, 94 funções
- O que faz: "Raio-X de Projetos" — telas/seções: Raio-X de Projetos · Versão base · Versão para comparar · O que cada aba faz · ' + title + ' — botões: Copiar relatório · Baixar relatório (.md) · Projetos · Diagnóstico · Comparar A × B · Histórico (.git) · Trocar A ↔ B · Carregar exemplo · Projeto A · Projeto B
- Usa: 📝 Word, 🗜 ZIP, ☁️ Banco online, 💾 Salva no aparelho
- Bibliotecas: JSZip, mammoth, Monaco, Supabase, Firebase
- Algumas funções: extOf, isTextPath, stripRoot, newProject, addFile, countLines, projectFromZip, projectFromFolder, projectFromObject, isMap, isMinified, isBuildPath, scan, snippetAt, maskSecret
- 🚨 Tem marca da Replit (pode parar fora de lá).

### raio x de zip

**app/ferramentas/raiox-zip.js** — 20.2 KB, 3 linhas, 16 funções
- O que faz: "Raio-X de ZIP" — telas/seções: 🩻 Raio-X de ZIP · 📋 Plano — botões: 🩻 Fazer o raio-X · ⏹ Parar · Copiar o plano
- Usa: 🗜 ZIP, ☁️ Banco online
- Algumas funções: $, fmtB, u16, bytes, indice, nome, dadosDe, tampar, CRC, crc32, zipar, raioX, status, visitar, inputs
- 🚨 Tem marca da Replit (pode parar fora de lá).

### receitas

**app/ferramentas/ai-studio/js/receitas.js** — 38.2 KB, 431 linhas, 45 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 📝 Word, 🗜 ZIP, 💾 Salva no aparelho, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: cdn.jsdelivr.net
- Algumas funções: $id, toast, esc, pausa, ler, gravar, tipoDe, ehJsDePagina, nomeDe, noPC, temTerminal, ehCel, ligado, ligarTerminal, precisa

### receitas leitor

**app/ferramentas/ai-studio/js/receitas-leitor.js** — 7.2 KB, 113 linhas, 10 funções
- O que faz: "========================================================================="
- Algumas funções: tipo, nomeDe, consertaJSON, deObjeto, deJSON, anda, deBlocos, ler, limpo, juntar

### recorta e monta

**app/ferramentas/recorta-monta.js** — 21.4 KB, 3 linhas, 16 funções
- O que faz: "Recorta e Monta" — telas/seções: ✂️ Recorta e Monta — sem IA, não gasta crédito · Minha montagem — botões: 📚 Projetos (de onde tirar) · 🧩 Minha montagem · 📦 Importar .zip · 📁 Pasta · 📄 Arquivos · ❓ Como usar · ➕ Arquivo novo · 🧱 Começar com index + css + js · ▶ Prévia · ⬇ Baixar .zip
- Usa: 🗜 ZIP, 💾 Salva no aparelho
- Bibliotecas: JSZip
- Algumas funções: $, aviso, MONT, salvarMont, carregarZip, fechaChave, pedacos, add, pintarProj, verArquivo, etiqueta, sugerido, levar, pintarMont, editar

### relatorios

**app/js/50-relatorios.js** — 3.9 KB, 50 linhas, 6 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP
- Algumas funções: guardar, listar, nomeArq, cabecalho, montar, zipTodos

### repositório como banco comum aos apps (2 versões)

**app/ferramentas/ai-studio/js/sk-repo.js** ⭐ mais completa — 9.6 KB, 90 linhas, 17 funções
- O que faz: "☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12)"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: ler, gravar, esc, tam, gh, eu, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar
- 🚨 Tem marca da Replit (pode parar fora de lá).

**app/js/lib/sk-repo.js** — 9.6 KB, 90 linhas, 17 funções
- O que faz: "☁️ REPOSITÓRIO COMO BANCO — comum aos apps (05/12)"
- Usa: 🐙 GitHub, 💾 Salva no aparelho
- Fala com: api.github.com
- Algumas funções: ler, gravar, esc, tam, gh, eu, repoPronto, b64, mandar, listar, trazer, apagar, instalar, painel, pintar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### restaurador universal

**app/ferramentas/restaurador.js** — 148.1 KB, 3 linhas, 131 funções
- O que faz: "Restaurador Universal" — telas/seções: ♻️ Restaurador Universal v21/11-A · O que eu reconheci — botões: 📂 Escolher backups · ⬇ Baixar tudo (.zip com as pastas) · 🤖 Mandar tudo para a IA (conversa) · ⬇ · 📋 Copiar o código · ⛶ Tela cheia · 📋 Copiar · ✕ Fechar
- Usa: 📝 Word, 🗜 ZIP, ☁️ Banco online, 📂 Abre arquivos
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

### rodar meu projeto juntar num html ai studio

**app/ferramentas/ai-studio/js/rodar-projeto.js** — 27.2 KB, 261 linhas, 33 funções
- O que faz: "▶ Rodar meu projeto · 🧩 Juntar num HTML — AI Studio (04/12)"
- Usa: 🗜 ZIP, 📂 Abre arquivos
- Bibliotecas: JSZip
- Algumas funções: toast, pausa, PC, termuxLigado, _pausa, _aviso, _grande, nomeProj, esc, b64u8, ler, cacaBug, doCacaBug, juntar, achar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### s n html body overscroll behavior none body font 15px system ui max width 820px margin auto padding 12px 16px 40px background f6f7f9 color 1d2330 n media prefers color scheme dark body background 0f141b color e6edf3 d background 18202b important tr background 1f2a1f important n d background fff border 1px solid ccd border radius 10px margin 8px padding 8px 10px summary cursor pointer small opacity n pre white space pre wrap overflow wrap anywhere font 13px system ui max height 60vh overflow auto tr background eef8ee border radius 8px padding 8px margin 8px white space normal n av color a16207 input width padding 9px border radius 8px border 1px solid ccd font size 15px n s d peça s em ordem cronológica d página s s n s n q oninput function var v q value tolowercase document queryselectorall d foreach function d var t d textcontent tolowercase d style display v t indexof v none if v t indexof v d open true n h escape cnj or base h escape processo cnj or base len ordem len paginas avis join cards nopen os path join saida processo organizado html w encoding utf write pag nprint npeças achadas em ordem nfor x in ordem print s 24s s fd x data x tipo x pg nif sem texto print atenção d página s sem texto foto escaneada len sem texto nprint ntirei d linha s de rodapé assinatura lista em o que saiu txt o texto do processo não foi cortado len saiu nprint pasta saida nprint processo organizado html abrir e ler com busca nprint para ia md levar para a ia resumir gastando pouco nprint texto limpo txt o processo inteiro limpo em ordem n n resumo com ia grátis nimport urllib request urllib error narq chave os path join os path expanduser sk chave ia ndef pedir chave n k os environ get sk chave ia strip n if not k and os path exists arq chave n k open arq chave encoding utf read strip n if k return k n print npara o resumo preciso de uma chave de ia grátis fica só neste computador em arq chave n print gemini aistudio google com groq console groq com openrouter openrouter ai ou escreva ollama n try n import tkinter as tk n from tkinter import simpledialog n r tk tk r withdraw r attributes topmost true n k simpledialog askstring chave da ia cole a chave gemini groq openrouter ou escreva ollama nfica só neste computador show or n r destroy n except exception n try k input cole a chave aqui e aperte enter ou só enter para pular strip n except exception k n if k n with open arq chave w encoding utf as f f write k n try os chmod arq chave 0o600 n except exception pass n return k ndef http url dados none cab none n req urllib request request url data json dumps dados encode if dados is not none else none headers dict content type application json cab or n with urllib request urlopen req timeout as r return json loads r read decode utf ndef escolher modelo lista prefs n for p in prefs n for m in lista n if p in m return m n return lista if lista else none ndef perguntar ia chave sistema texto n base os environ get sk ia base n if chave startswith aiza and not base n ms http https generativelanguage googleapis com v1beta models key chave get models n nomes m name replace models for m in ms if generatecontent in m get supportedgenerationmethods n mod os environ get sk modelo or escolher modelo n for n in nomes if flash in n and lite not in n or nomes flash n print gemini modelo mod n j http https generativelanguage googleapis com v1beta models mod generatecontent key chave n systeminstruction parts text sistema contents role user parts text texto n return join p get text for p in j candidates content parts n if not base n base https api groq com openai if chave startswith gsk else https openrouter ai api if chave startswith sk or else http localhost if chave lower ollama else https api openai com n cab if chave lower ollama else authorization bearer chave n mod os environ get sk modelo n if not mod n try nomes m id for m in http base models cab cab get data n except exception nomes n mod escolher modelo nomes free 70b versatile llama qwen gpt if openrouter in base else escolher modelo nomes 70b versatile llama qwen gpt n print base split modelo mod n j http base chat completions model mod messages role system content sistema role user content texto cab n return j choices message content nsistema você é assistente de um advogado brasileiro responda em português simples use só o material do processo enviado n não invente fatos datas números de processo nem jurisprudência cite a página entre colchetes ex p n se algo não estiver no material diga não consta no material npedido faça um resumo deste processo com estas partes n n em que pé está situação atual em ou frases n2 linha do tempo data o que aconteceu página n n última decisão e o que ela manda fazer n4 prazos e próximo passo possível deixe claro que o advogado deve conferir o prazo no sistema n n pontos de atenção o que pode dar problema n nmaterial n n nmaterial open os path join saida para ia md encoding utf read nlimpo open os path join saida texto limpo txt encoding utf read nif len material len limpo resumo body font 16px system ui max width 780px margin auto padding 14px 16px white space pre wrap h escape resumo do processo cnj or base n feito por ia a partir do pdf confira as páginas e os prazos no sistema n n resumo n print n n resumo n n print n resumo salvo em resumo ia md e resumo ia html n except urllib error httperror as e n corpo e read decode utf replace n print n a ia recusou str e code corpo n if e code in print a chave pode estar errada para trocar apague o arquivo arq chave e rode de novo n except exception as e n print n não consegui falar com a ia e n a organização ficou pronta o para ia md pode ser colado em qualquer ia nabrir pasta saida nprint pronto n desc escolha o pdf do processo organiza peças datas ordem cronológica limpeza e pede o resumo para uma ia grátis gemini groq openrouter ou ollama em que pé está linha do tempo com páginas última decisão prazos e pontos de atenção a chave é pedida vez e fica só no computador quando 11t20 00z id pr organizar processo nome organizar processo limpar ordem cronológica tipo py code arquivo organizar processo py n organizar processo limpar ordem cronológica escolha o pdf do processo ou vários pdfs docx txt separa cada peça descobre o tipo petição laudo decisão sentença e a data põe em ordem cronológica tira rodapés assinaturas links sem cortar o texto e copia o trecho decisivo de cada peça gera página com busca para ia md para a ia resumir gastando pouco n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re json zipfile datetime html as h npypdf garantir pypdf narqs escolher escolha o processo um ou vários pdfs txt docx processo pdf txt docx todos varios true nif not arqs n cands sorted os path join down a for a in os listdir down if a lower endswith pdf key os path getmtime n if not cands print não achei pdf em down print pronto sys exit n arqs cands print usei o pdf mais novo arqs n ler páginas npaginas arq n texto nfor a in arqs n nome os path basename a n try n if a lower endswith pdf n r pypdf pdfreader a n for i p in enumerate r pages n paginas append arq nome n i texto p extract text or n print lido nome len r pages pág n elif a lower endswith docx n x zipfile zipfile a read word document xml decode utf replace n x re sub r n x x re sub r x n paginas append arq nome n texto h unescape x print lido nome n else n paginas append arq nome n texto open a encoding utf errors replace read print lido nome n except exception as e n print não consegui ler nome str e nif not paginas print nada para ler print pronto sys exit nsem texto p for p in paginas if len p texto strip and n max len paginas nsaiu ndef limpar t n fora n linhas n for l in t splitlines n s l strip n if any r match s for r in lixo or s in repet fora append s continue n linhas append l rstrip n t n join linhas n t re sub r w n w r t palavra quebrada no fim da linha n t re sub r else n lista append i i tipo tipo data dt quem quem pg pg texto limpo trecho trecho tipo limpo strip nordem sorted lista key lambda x x data or datetime datetime x i n salvar nbase os path splitext os path basename arqs nsaida os path join down base organizado os makedirs saida exist ok true nfd lambda d d strftime d m y if d else sem data nwith open os path join saida texto limpo txt w encoding utf as f n for x in ordem f write n n s s s n s fd x data x tipo x pg x texto nwith open os path join saida o que saiu txt w encoding utf as f n f write linhas tiradas rodapés assinaturas links cabeçalhos repetidos n n n join sorted set saiu nmd processo cnj or base índice cronológico n gerado sem ia os trechos abaixo são copiados do processo não são resumo para a ia resuma usando só este material e cite a página entre colchetes n data peça onde s s s fd x data x tipo x pg for x in ordem nfor x in ordem n if x trecho md s s s fd x data x tipo x pg x trecho nopen os path join saida para ia md w encoding utf write n join md ncards nfor x in ordem n cards append s s s s s s n fd x data h escape x tipo h escape x pg h escape x quem if x quem else n trecho decisivo copiado do processo s h escape x trecho replace n if x trecho else n h escape x texto navis d página s sem texto escaneadas foto precisam de ocr s len sem texto join s p d p arq p n for p in sem texto if sem texto else npag s n html body overscroll behavior none body font 15px system ui max width 820px margin auto padding 12px 16px 40px background f6f7f9 color 1d2330 n media prefers color scheme dark body background 0f141b color e6edf3 d background 18202b important tr background 1f2a1f important n d background fff border 1px solid ccd border radius 10px margin 8px padding 8px 10px summary cursor pointer small opacity n pre white space pre wrap overflow wrap anywhere font 13px system ui max height 60vh overflow auto tr background eef8ee border radius 8px padding 8px margin 8px white space normal n av color a16207 input width padding 9px border radius 8px border 1px solid ccd font size 15px n s d peça s em ordem cronológica d página s s n s n q oninput function var v q value tolowercase document queryselectorall d foreach function d var t d textcontent tolowercase d style display v t indexof v none if v t indexof v d open true n h escape cnj or base h escape processo cnj or base len ordem len paginas avis join cards nopen os path join saida processo organizado html w encoding utf write pag nprint npeças achadas em ordem nfor x in ordem print s 24s s fd x data x tipo x pg nif sem texto print atenção d página s sem texto foto escaneada len sem texto nprint ntirei d linha s de rodapé assinatura lista em o que saiu txt o texto do processo não foi cortado len saiu nprint pasta saida nprint processo organizado html abrir e ler com busca nprint para ia md levar para a ia resumir gastando pouco nprint texto limpo txt o processo inteiro limpo em ordem nabrir pasta saida nprint pronto n desc escolha o pdf do processo ou vários pdfs docx txt separa cada peça descobre o tipo petição laudo decisão sentença e a data põe em ordem cronológica tira rodapés assinaturas links sem cortar o texto e copia o trecho decisivo de cada peça gera página com busca para ia md para a ia resumir gastando pouco quando 10t22 00z onde ambos aceita pdf docx txt id pr verificar pc nome verificar o computador tipo py code arquivo verificar pc py n verificar o computador mostra se tem python node npm e git e o espaço livre não muda nada n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport platform nprint verificando o aparelho nprint sistema platform system platform release nprint pasta de downloads down nfor nome cmd in python python node node npm npm git git n cam shutil which cmd or shutil which py if cmd python else none n if not cam n print falta nome continue n try n v subprocess run cam version capture output true text true timeout shell false stdout strip or n except exception as e n v achei mas não respondeu str e n print ok nome ljust v splitlines if v else ntry n t u l shutil disk usage casa n print espaço livre 1f gb de 1f gb l 1e9 t 1e9 nexcept exception pass nprint no que falta dá para instalar de graça nprint node para converter projetos da replit https nodejs org nprint git https git scm com nprint pronto n desc mostra se tem python node npm e git e o espaço livre não muda nada quando 10t22 00z onde pc aceita id pr raio x projeto nome raio x do projeto rotas pontes plano tipo py code arquivo raio x projeto py n raio x do projeto rotas pontes plano escolha o zip da replit mostra as telas o que o app chama no servidor o que está quebrado as pontes para ia modelos antigos e se o plano manual da replit confere com o código gera raio x md para levar à ia n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re zipfile glob ntexto ts tsx js jsx mjs cjs py md json html htm txt vue npular re compile r node modules dist build git cache next coverage attached assets ndef pegar projeto titulo n escolhe o zip ou a pasta do projeto devolve nome caminho texto pasta ou none n z escolher titulo escolha o zip cancelar escolher pasta zip zip n pasta none n if not z n pasta escolher ou escolha a pasta do projeto pasta true n if not z and not pasta n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z n arqs n if z n nome os path splitext os path basename z n with zipfile zipfile z as zz n ns n for n in zz namelist if not n endswith n raiz ns split if ns and all in n and n split ns split for n in ns else n for n in ns n c n len raiz n if c and c lower endswith texto and not pular search c n try arqs c zz read n decode utf replace n except exception pass n else n nome os path basename pasta rstrip n for r ds fs in os walk pasta n for f in fs n c os path relpath os path join r f pasta replace n if c lower endswith texto and not pular search c n try arqs c open os path join r f encoding utf errors replace read n except exception pass n print projeto nome len arqs arquivo s de código texto n return nome arqs z or pasta ndef linha de texto pos return texto count n pos n nimport json html as h nnome a origem pegar projeto raio x do projeto nehserv lambda c bool re search r server api backend functions c or c startswith server index and not c endswith tsx jsx md ncod c t for c t in a items if not c endswith md txt json html htm n telas rotas do app ntelas nfor c t in cod items n if ehserv c continue n for m in re finditer r bpath s s s s t n if not m group startswith api telas append m group c linha de t m start n chamadas do app ao servidor nre ch r fetch s r apirequest s get post put patch delete s s n r apirequest s r axios get post put patch delete s r querykey s s api nchamadas nfor c t in cod items n if ehserv c continue n for r in re ch n for m in re finditer r t chamadas append m group c linha de t m start n rotas do servidor e pontes o servidor chama outro site nservidor pontes nfor c t in cod items n defs m start m group upper m group for m in re finditer r b app router server api r get post put patch delete all s t n defs m start rota m group for m in re finditer r w route s t n for p met rota in defs servidor append met rota c linha de t p n for m in re finditer r https a za z0 d s t n url m group n if re search r localhost example com w3 org schema org github com issues blob url continue n if not re search r fetch axios request https get post url endpoint base t max m start m start re i continue n antes d for d in defs if d s h escape l if l startswith else s h escape l if l startswith else s h escape l for l in md if l nopen os path join saida raio x html w encoding utf write raio x s body font 15px system ui max width 760px margin auto padding 14px 16px overflow wrap anywhere h2 font size 17px margin top 20px border bottom 1px solid ccc s h escape nome corpo nprint nresumo nprint telas d chamadas d rotas no servidor d len set telas len chamadas len servidor nprint chamadas sem rota d pontes d modelos antigos d imports quebrados d len quebradas len pontes sum for m in modelos if m len quebrados nif planos print plano confere d de d itens sum for p in planos if p len planos nprint relatório em saida raio x html para ler raio x md para levar à ia nabrir pasta saida nprint pronto n desc escolha o zip da replit mostra as telas o que o app chama no servidor o que está quebrado as pontes para ia modelos antigos e se o plano manual da replit confere com o código gera raio x md para levar à ia quando 10t22 00z onde ambos aceita zip id pr pasta replit nome raio x da pasta da replit o que presta e o que é lixo tipo py code arquivo pasta replit py n raio x da pasta da replit o que presta e o que é lixo escolha a pasta ou o zip gigante que você baixou da replit mostra quanto é lixo node modules pythonlibs cache acha apks e scripts python que fazem apk as skills e a memória da ia replit md e junta numa linha do tempo todos os textos que você colou para a replit guarda só o essencial num zip pequeno não apaga nada n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport zipfile re datetime html as h nlixo re compile r node modules pythonlibs cache upm pycache npm venv venv site packages git dist build next gradle expo coverage nz escolher escolha o zip baixado da replit cancelar escolher a pasta zip zip npasta none if z else escolher escolha a pasta baixada da replit pasta true nif not z and not pasta n import glob n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z nitens caminho tamanho nif z n zz zipfile zipfile z nome os path splitext os path basename z n for i in zz infolist n if not i is dir itens append i filename i file size n ler lambda c zz read c nelse n nome os path basename pasta rstrip n for r ds fs in os walk pasta n rel os path relpath r pasta replace n if lixo search rel não entra nas pastas de lixo só soma o tamanho n tot n for r2 f2 in os walk r n for f in f2 n try tot os path getsize os path join r2 f n except oserror pass n itens append rel pasta inteira tot ds continue n for f in fs n c os path join r f n try itens append os path relpath c pasta replace os path getsize c n except oserror pass n ler lambda c open os path join pasta c rb read nprint arquivos len itens tamanho total 1f mb sum t for t in itens 1e6 ncat n lixo pode apagar o app baixa de novo lambda c lixo search c n apk exe achados lambda c c lower endswith apk aab exe msi n seus pedidos para a replit textos colados lambda c attached assets in c and c lower endswith txt md n imagens e arquivos que você mandou lambda c attached assets in c n skills instruções da ia lambda c skills in c lower or skill in c lower split n estado do agente da replit lambda c c startswith local agents replit agent or local state in c n manuais memória da ia md lambda c c lower endswith md or c split lower in replit md claude md gemini md agents md n scripts python lambda c c lower endswith py n voz tts lambda c re search r tts voz voice speech c re i n configuração do projeto lambda c c split in replit replit nix package json pyproject toml requirements txt vite config ts tsconfig json capacitor config json buildozer spec n código do app lambda c re search r tsx jsx mjs cjs html css json kt java xml gradle c re i n outros lambda c true ngrupos n for n in cat nfor c t in itens n for n f in cat n if f c grupos n append c t break n scripts que fazem apk nfazapk nfor c t in grupos scripts python n try n s ler c decode utf replace n if re search r apksigner zipalign aapt keystore buildozer androidmanifest apk b jarsigner p4a python for android s re i fazapk append c n except exception pass n linha do tempo dos pedidos o nome tem a hora pasted npedidos nfor c t in grupos seus pedidos para a replit textos colados n m re search r d c n quando datetime datetime fromtimestamp int m group if m else none n try txt ler c decode utf replace n except exception txt n pedidos append quando c txt npedidos sort key lambda x x or datetime datetime x n salvar nsaida os path join down nome raio x replit os makedirs saida exist ok true nmb lambda l sum t for t in l 1e6 nwith open os path join saida pedidos replit md w encoding utf as f n f write o que você pediu para a replit em ordem n n n for q c txt in pedidos f write s s n n s n n q strftime d m y h m if q else sem data c split txt strip nlevar apk exe achados seus pedidos para a replit textos colados skills instruções da ia estado do agente da replit n manuais memória da ia md scripts python voz tts configuração do projeto código do app imagens e arquivos que você mandou ness os path join saida nome essencial zip n pulados nwith zipfile zipfile ess w zipfile zip deflated as out n for g in levar n for c t in grupos g n if c endswith pasta inteira continue n if t 25e6 and not c lower endswith apk exe pulados continue n try out writestr c ler c n n except exception pulados nlinhas nfor g in cat n l grupos g n if not l continue n linhas append s d arquivo s 1f mb h escape g len l mb l n mostrar sorted l key lambda x x if g startswith else l n linhas append join s 0f kb s h escape c t faz apk if c in fazapk else for c t in mostrar if len l len mostrar else npag raio x da pasta n html body overscroll behavior none body font 15px system ui max width 860px margin auto padding 12px 16px 40px overflow wrap anywhere h2 font size 16px margin top 20px small opacity font weight normal li font size 13px n raio x da pasta s 1f mb no total 1f mb é lixo pacotes que o app baixa de novo n s tem só o que importa d arquivos pedidos replit md tem os d textos que você colou para a replit em ordem de data s n h escape nome sum t for t in itens 1e6 mb grupos cat h escape os path basename ess n len pedidos join linhas nopen os path join saida raio x pasta html w encoding utf write pag nprint no que tem na pasta nfor g in cat n if grupos g print 48s 5d arq 1f mb g len grupos g mb grupos g nif fazapk print n scripts que fazem apk fazapk sep n nif grupos apk exe achados print n apk exe dentro da pasta s 0f kb c t for c t in grupos apk exe achados sep n nprint nguardei só o essencial em ess d arquivos s n d grandes demais ficaram de fora pulados if pulados else nprint nada foi apagado a pasta original está intacta nabrir pasta saida nprint pronto n desc escolha a pasta ou o zip gigante que você baixou da replit mostra quanto é lixo node modules pythonlibs cache acha apks e scripts python que fazem apk as skills e a memória da ia replit md e junta numa linha do tempo todos os textos que você colou para a replit guarda só o essencial num zip pequeno não apaga nada quando 10t22 00z onde ambos aceita zip id pr trocar gemini nome trocar o gemini antigo tipo py code arquivo trocar gemini py n trocar o gemini antigo faz uma cópia do projeto trocando modelos velhos gemini pro pelo novo avisa se usa o sdk antigo o original fica intacto n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re zipfile glob ntexto ts tsx js jsx mjs cjs py md json html htm txt vue npular re compile r node modules dist build git cache next coverage attached assets ndef pegar projeto titulo n escolhe o zip ou a pasta do projeto devolve nome caminho texto pasta ou none n z escolher titulo escolha o zip cancelar escolher pasta zip zip n pasta none n if not z n pasta escolher ou escolha a pasta do projeto pasta true n if not z and not pasta n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z n arqs n if z n nome os path splitext os path basename z n with zipfile zipfile z as zz n ns n for n in zz namelist if not n endswith n raiz ns split if ns and all in n and n split ns split for n in ns else n for n in ns n c n len raiz n if c and c lower endswith texto and not pular search c n try arqs c zz read n decode utf replace n except exception pass n else n nome os path basename pasta rstrip n for r ds fs in os walk pasta n for f in fs n c os path relpath os path join r f pasta replace n if c lower endswith texto and not pular search c n try arqs c open os path join r f encoding utf errors replace read n except exception pass n print projeto nome len arqs arquivo s de código texto n return nome arqs z or pasta ndef linha de texto pos return texto count n pos n nnovo gemini flash cmd return subprocess run cmd cwd raiz shell true returncode nif roda npm install no audit no fund print no npm install deu erro veja acima print pronto sys exit n o build da replit às vezes dá erro só na parte do servidor a pasta das telas sai mesmo assim nif build in scripts roda npm run build nelse roda npx yes vite build ncands d for d in os path join raiz dist public os path join raiz dist os path join raiz client dist os path join raiz build if os path exists os path join d index html nif not cands print nnão saiu a pasta com index html o erro está acima print pronto sys exit ndestino os path join down nome html nif os path exists destino shutil rmtree destino nshutil copytree cands destino nprint npronto versão html em destino nprint lembrete o que vinha do servidor da replit banco login api não vem junto nabrir pasta destino nprint pronto n desc escolha o zip da replit ele instala monta e entrega a pasta em html precisa do node quando 10t22 00z onde pc aceita id pr organizar downloads nome organizar a pasta downloads tipo py code arquivo organizar downloads py n organizar a pasta downloads separa os arquivos em pastas pdfs imagens documentos não apaga nada e dá para desfazer n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport json ngrupos n pdfs pdf imagens jpg jpeg png gif webp heic bmp svg n documentos doc docx odt rtf txt md planilhas xls xlsx ods csv n compactados zip rar 7z tar gz programas exe msi apk bat n audio e video mp3 ogg opus m4a wav mp4 mkv webm mov n paginas e codigo html htm js css json py ts tsx n npula crdownload part tmp download npasta escolher qual pasta organizar cancelar downloads pasta true or down nprint organizando pasta nlog n nfor nome in sorted os listdir pasta n cam os path join pasta nome n if not os path isfile cam or nome startswith organizador or nome lower endswith pula continue n ext os path splitext nome lower n grupo next g for g e in grupos items if ext and ext in e split outros n dest dir os path join pasta grupo os makedirs dest dir exist ok true n dest os path join dest dir nome i n while os path exists dest n b e os path splitext nome dest os path join dest dir s d s b i e i n shutil move cam dest log append cam dest n n print grupo os path basename dest nwith open os path join pasta organizador log json w encoding utf as f n json dump log f ensure ascii false indent nprint n d arquivo s guardados em pastas nada foi apagado n nprint para voltar como estava receita desfazer organização nabrir pasta pasta nprint pronto n desc separa os arquivos em pastas pdfs imagens documentos não apaga nada e dá para desfazer quando 10t22 00z onde pc aceita id pr desfazer organizar nome desfazer organização tipo py code arquivo desfazer organizar py n desfazer organização volta os arquivos para onde estavam antes do organizar n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport json npasta escolher qual pasta voltar como era cancelar downloads pasta true or down narq os path join pasta organizador log json nif not os path exists arq n print não achei o registro da organização nesta pasta pasta print pronto sys exit nlog json load open arq encoding utf n nfor orig dest in reversed log n if os path exists dest and not os path exists orig n shutil move dest orig n nfor g in set os path dirname d for d in log n try os rmdir g n except oserror pass nos rename arq arq usado nprint d arquivo s voltaram para o lugar n nprint pronto n desc volta os arquivos para onde estavam antes do organizar quando 10t22 00z onde pc aceita id pr achar repetidos nome achar arquivos repetidos tipo py code arquivo achar repetidos py n achar arquivos repetidos lista os arquivos iguais e quanto espaço dá para liberar não apaga nada n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport hashlib npasta escolher em qual pasta procurar repetidos cancelar downloads pasta true or down nprint procurando repetidos em pasta não apago nada npor tam nfor raiz dirs arqs in os walk pasta n dirs d for d in dirs if not d startswith n for a in arqs n c os path join raiz a n try por tam setdefault os path getsize c append c n except oserror pass ngrupos nfor tam lista in por tam items n if len lista ngrupos sort key lambda x x len x ntotal sum t len g for t g in grupos nlinhas repetidos em s dá para liberar 1f mb pasta total 1e6 nfor t g in grupos n linhas append 2f mb x d t 1e6 len g n linhas c for c in g linhas append nrel os path join pasta repetidos txt nopen rel w encoding utf write n join linhas nprint n join linhas nprint d grupo s de repetidos lista completa em s len grupos rel nprint pronto n desc lista os arquivos iguais e quanto espaço dá para liberar não apaga nada quando 10t22 00z onde ambos aceita id pr juntar pdfs nome juntar pdfs tipo py code arquivo juntar pdfs py n juntar pdfs escolha vários pdfs e eles viram um só na ordem do nome n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport datetime npypdf garantir pypdf narqs escolher escolha os pdfs para juntar na ordem do nome pdf pdf varios true nif not arqs n pj os path join down juntar n os makedirs pj exist ok true n arqs os path join pj a for a in os listdir pj if a lower endswith pdf n if not arqs n print ponha os pdfs na pasta pj e rode de novo print pronto sys exit narqs sorted arqs key lambda c os path basename c lower nw pypdf pdfwriter pags nfor c in arqs n try n r pypdf pdfreader c n for p in r pages w add page p pags n print os path basename c d pág len r pages n except exception as e n print pulei os path basename c str e nsaida os path join os path dirname arqs juntado datetime datetime now strftime y m d h m pdf nwith open saida wb as f w write f nprint njuntei d arquivo s d página s s len arqs pags saida nabrir pasta os path dirname saida nprint pronto n desc escolha vários pdfs e eles viram um só na ordem do nome quando 10t22 00z onde ambos aceita pdf id pr pdf para texto nome pdf para texto tipo py code arquivo pdf para texto py n pdf para texto tira o texto do pdf e salva um txt do lado com o número de cada página n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n npypdf garantir pypdf narq escolher escolha o pdf pdf pdf nif not arq n pdfs sorted os path join down a for a in os listdir down if a lower endswith pdf key os path getmtime n if not pdfs print não achei pdf em down print pronto sys exit n arq pdfs print usei o pdf mais novo arq nr pypdf pdfreader arq partes vazias nfor i p in enumerate r pages n t p extract text or strip n if not t vazias n partes append p d n s i t nsaida os path splitext arq txt nopen saida w encoding utf write n n join partes nprint d página s s len r pages saida nif vazias print atenção d página s sem texto são foto escaneadas precisam de ocr vazias nprint pronto n desc tira o texto do pdf e salva um txt do lado com o número de cada página quando 10t22 00z onde ambos aceita pdf arrumar ferramentas versão pronta function var r id pr arrumar ferramentas nome arrumar ferramentas versão pronta tipo py onde ambos aceita zip desc projeto com muitas ferramentas html ou o que o montar criou tira as igualzinhas fica só a versão mais nova de cada tsx a b c a c dá o nome de dentro ao download e cria a pasta versao pronta limpa index com cartões ferramentas nada é apagado do projeto code arquivo arrumar ferramentas py n arrumar ferramentas versão pronta escolha o zip do projeto com muitas ferramentas html ou o que o montar criou tira as igualzinhas fica só a versão mais nova de cada tsx a b c a c dá o nome de dentro ao download e cria a pasta versao pronta limpa index com cartões ferramentas nada é apagado n feito para o ai studio mini sk rodar funciona sem ia nimport os sys shutil subprocess time nwin os name nt ntry sys stdout reconfigure errors replace sys stderr reconfigure errors replace nexcept exception pass ncasa os path expanduser ndown os environ get sk down or next p for p in os path join casa downloads os path join casa storage downloads sdcard download if os path isdir p casa ndef escolher titulo tipos none varios false pasta false n abre a janelinha do windows para escolher no ai studio do celular usa os arquivos que você escolheu antes de rodar n e os environ get sk escolhidos n if e n import json as j n l j loads e n if pasta return os path dirname l if l else none n if tipos and l n pats p lower for t in tipos for p in t split n l2 x for x in l if in pats or os path splitext x and os path splitext x lower in pats n if l2 l l2 n else return if varios else none n return l if varios else l if l else none n try n import tkinter as tk n from tkinter import filedialog n r tk tk r withdraw r attributes topmost true n if pasta v filedialog askdirectory title titulo initialdir down n elif varios v list filedialog askopenfilenames title titulo initialdir down filetypes tipos or todos n else v filedialog askopenfilename title titulo initialdir down filetypes tipos or todos n r destroy n return v or none n except exception n return none ndef abrir pasta p n try n if win os startfile p n elif shutil which termux open subprocess run termux open p n except exception pass ndef garantir pacote modulo none n try n return import modulo or pacote n except importerror n print instalando pacote só desta vez n subprocess run sys executable m pip install user quiet pacote n return import modulo or pacote n nimport re zipfile glob ntexto ts tsx js jsx mjs cjs py md json html htm txt vue npular re compile r node modules dist build git cache next coverage attached assets ndef pegar projeto titulo n escolhe o zip ou a pasta do projeto devolve nome caminho texto pasta ou none n z escolher titulo escolha o zip cancelar escolher pasta zip zip n pasta none n if not z n pasta escolher ou escolha a pasta do projeto pasta true n if not z and not pasta n zs sorted glob glob os path join down zip key os path getmtime n if not zs print não achei zip em down print pronto sys exit n z zs print usei o zip mais novo z n arqs n if z n nome os path splitext os path basename z n with zipfile zipfile z as zz n ns n for n in zz namelist if not n endswith n raiz ns split if ns and all in n and n split ns split for n in ns else n for n in ns n c n len raiz n if c and c lower endswith texto and not pular search c n try arqs c zz read n decode utf replace n except exception pass n else n nome os path basename pasta rstrip n for r ds fs in os walk pasta n for f in fs n c os path relpath os path join r f pasta replace n if c lower endswith texto and not pular search c n try arqs c open os path join r f encoding utf errors replace read n except exception pass n print projeto nome len arqs arquivo s de código texto n return nome arqs z or pasta ndef linha de texto pos return texto count n pos n nimport json hashlib html as h nnome a origem pegar projeto arrumar ferramentas versão pronta nmolde n n titulo

**app/ferramentas/ai-studio/js/receitas-prontas.js** — 164.7 KB, 15 linhas, 5 funções
- O que faz: "%s '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:820px;margin:0 auto;padding:12px 16px 40px;background:#f6f7f9;color:#1d2330}'\n '@media(prefers-color-scheme:dark){body{background:#0f141b;color:#e6edf3}.d{background:#18202b!important}.tr{background:#1f2a1f!important}}'\n '.d{background:#fff;border:1px solid #ccd;border-radius:10px;margin:8px 0;padding:8px 10px}summary{cursor:pointer}small{opacity:.7}'\n 'pre{white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.5 system-ui;max-height:60vh;overflow:auto}.tr{background:#eef8ee;border-radius:8px;padding:8px;margin:8px 0;white-space:normal}'\n '.av{color:#a16207}input{width:100%%;padding:9px;border-radius:8px;border:1px solid #ccd;font-size:15px} '\n ' 📂 %s %d peça(s) em ordem cronológica · %d página(s) %s'\n ' %s'\n ' q.oninput=function(){var v=q.value.toLowerCase();document.querySelectorAll(\".d\").forEach(function(d){var t=d.textContent.toLowerCase();d.style.display=!v||t.indexOf(v)>=0?\"\":\"none\";if(v&&t.indexOf(v)>=0)d.open=true})} ') % (\n H.escape(CNJ or base), H.escape(\"Processo \" + (CNJ or base)), len(ordem), len(paginas), avis, \"\".join(cards))\nopen(os.path.join(saida, \"PROCESSO-ORGANIZADO.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nPeças achadas (em ordem):\")\nfor x in ordem: print(\" %s %-24s %s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]))\nif sem_texto: print(\"Atenção: %d página(s) sem texto (foto/escaneada).\" % len(sem_texto))\nprint(\"\\nTirei %d linha(s) de rodapé/assinatura (lista em O-QUE-SAIU.txt). O texto do processo não foi cortado.\" % len(saiu))\nprint(\"Pasta:\", saida)\nprint(\" PROCESSO-ORGANIZADO.html -> abrir e ler (com busca)\")\nprint(\" PARA-IA.md -> levar para a IA resumir gastando pouco\")\nprint(\" TEXTO-LIMPO.txt -> o processo inteiro limpo, em ordem\")\n\n# ---------- 6. resumo com IA (grátis) ----------\nimport urllib.request, urllib.error\nARQ_CHAVE = os.path.join(os.path.expanduser(\"~\"), \".sk_chave_ia\")\ndef pedir_chave():\n k = os.environ.get(\"SK_CHAVE_IA\", \"\").strip()\n if not k and os.path.exists(ARQ_CHAVE):\n k = open(ARQ_CHAVE, encoding=\"utf-8\").read().strip()\n if k: return k\n print(\"\\nPara o RESUMO, preciso de uma chave de IA GRÁTIS (fica só neste computador, em\", ARQ_CHAVE + \").\")\n print(\" Gemini: aistudio.google.com · Groq: console.groq.com · OpenRouter: openrouter.ai · ou escreva ollama\")\n try:\n import tkinter as tk\n from tkinter import simpledialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n k = simpledialog.askstring(\"Chave da IA\", \"Cole a chave (Gemini, Groq, OpenRouter) ou escreva ollama.\\nFica só neste computador.\", show=\"*\") or \"\"\n r.destroy()\n except Exception:\n try: k = input(\"Cole a chave aqui e aperte Enter (ou só Enter para pular): \").strip()\n except Exception: k = \"\"\n if k:\n with open(ARQ_CHAVE, \"w\", encoding=\"utf-8\") as f: f.write(k)\n try: os.chmod(ARQ_CHAVE, 0o600)\n except Exception: pass\n return k\ndef http(url, dados=None, cab=None):\n req = urllib.request.Request(url, data=json.dumps(dados).encode() if dados is not None else None, headers=dict({\"Content-Type\": \"application/json\"}, **(cab or {})))\n with urllib.request.urlopen(req, timeout=180) as r: return json.loads(r.read().decode(\"utf-8\"))\ndef escolher_modelo(lista, prefs):\n for p in prefs:\n for m in lista:\n if p in m: return m\n return lista[0] if lista else None\ndef perguntar_ia(chave, sistema, texto):\n base = os.environ.get(\"SK_IA_BASE\")\n if chave.startswith(\"AIza\") and not base:\n ms = http(\"https://generativelanguage.googleapis.com/v1beta/models?key=\" + chave).get(\"models\", [])\n nomes = [m[\"name\"].replace(\"models/\", \"\") for m in ms if \"generateContent\" in m.get(\"supportedGenerationMethods\", [])]\n mod = os.environ.get(\"SK_MODELO\") or escolher_modelo([n for n in nomes if \"flash\" in n and \"lite\" not in n] or nomes, [\"flash\"])\n print(\"🤖 Gemini, modelo\", mod)\n j = http(\"https://generativelanguage.googleapis.com/v1beta/models/\" + mod + \":generateContent?key=\" + chave,\n {\"systemInstruction\": {\"parts\": [{\"text\": sistema}]}, \"contents\": [{\"role\": \"user\", \"parts\": [{\"text\": texto}]}]})\n return \"\".join(p.get(\"text\", \"\") for p in j[\"candidates\"][0][\"content\"][\"parts\"])\n if not base:\n base = \"https://api.groq.com/openai/v1\" if chave.startswith(\"gsk_\") else \"https://openrouter.ai/api/v1\" if chave.startswith(\"sk-or-\") else \"http://localhost:11434/v1\" if chave.lower() == \"ollama\" else \"https://api.openai.com/v1\"\n cab = {} if chave.lower() == \"ollama\" else {\"Authorization\": \"Bearer \" + chave}\n mod = os.environ.get(\"SK_MODELO\")\n if not mod:\n try: nomes = [m[\"id\"] for m in http(base + \"/models\", cab=cab).get(\"data\", [])]\n except Exception: nomes = []\n mod = escolher_modelo(nomes, [\":free\", \"70b\", \"versatile\", \"llama\", \"qwen\", \"gpt\"]) if \"openrouter\" in base else escolher_modelo(nomes, [\"70b\", \"versatile\", \"llama\", \"qwen\", \"gpt\"])\n print(\"🤖\", base.split(\"/\")[2], \"modelo\", mod)\n j = http(base + \"/chat/completions\", {\"model\": mod, \"messages\": [{\"role\": \"system\", \"content\": sistema}, {\"role\": \"user\", \"content\": texto}]}, cab)\n return j[\"choices\"][0][\"message\"][\"content\"]\nSISTEMA = (\"Você é assistente de um advogado brasileiro. Responda em português simples. Use SÓ o material do processo enviado — \"\n \"não invente fatos, datas, números de processo nem jurisprudência. Cite a página entre colchetes, ex.: [p.12]. \"\n \"Se algo não estiver no material, diga 'não consta no material'.\")\nPEDIDO = (\"Faça um RESUMO deste processo com estas partes:\\n\"\n \"1) EM QUE PÉ ESTÁ (situação atual, em 2 ou 3 frases)\\n2) LINHA DO TEMPO (data — o que aconteceu [página])\\n\"\n \"3) ÚLTIMA DECISÃO e o que ela manda fazer\\n4) PRAZOS E PRÓXIMO PASSO POSSÍVEL (deixe claro que o advogado deve conferir o prazo no sistema)\\n\"\n \"5) PONTOS DE ATENÇÃO (o que pode dar problema)\\n\\nMATERIAL:\\n\\n\")\nmaterial = open(os.path.join(saida, \"PARA-IA.md\"), encoding=\"utf-8\").read()\nlimpo = open(os.path.join(saida, \"TEXTO-LIMPO.txt\"), encoding=\"utf-8\").read()\nif len(material) + len(limpo) Resumo body{font:16px/1.6 system-ui;max-width:780px;margin:0 auto;padding:14px 16px;white-space:pre-wrap} ' + H.escape(\"Resumo do processo \" + (CNJ or base) + \"\\n(Feito por IA a partir do PDF — confira as páginas e os prazos no sistema.)\\n\\n\" + resumo))\n print(\"\\n\" + \"=\" * 60 + \"\\n\" + resumo + \"\\n\" + \"=\" * 60)\n print(\"\\n✅ Resumo salvo em RESUMO-IA.md e RESUMO-IA.html\")\n except urllib.error.HTTPError as e:\n corpo = e.read().decode(\"utf-8\", \"replace\")[:300]\n print(\"\\n❌ A IA recusou (\" + str(e.code) + \"):\", corpo)\n if e.code in (400, 401, 403): print(\" A chave pode estar errada. Para trocar, apague o arquivo\", ARQ_CHAVE, \"e rode de novo.\")\n except Exception as e:\n print(\"\\n❌ Não consegui falar com a IA:\", e, \"\\n A organização ficou pronta; o PARA-IA.md pode ser colado em qualquer IA.\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o PDF do processo: organiza (peças, datas, ordem cronológica, limpeza) e pede o RESUMO para uma IA grátis (Gemini, Groq, OpenRouter ou Ollama): em que pé está, linha do tempo com páginas, última decisão, prazos e pontos de atenção. A chave é pedida 1 vez e fica só no computador.", "quando": "2026-12-11T20:00:00Z"}, {"id": "pr-organizar_processo", "nome": "⚖️ Organizar processo (limpar + ordem cronológica)", "tipo": "py", "code": "# arquivo: organizar_processo.py\n# ⚖️ Organizar processo (limpar + ordem cronológica) — Escolha o PDF do processo (ou vários PDFs/.docx/.txt): separa cada peça, descobre o tipo (petição, laudo, decisão, sentença…) e a data, põe em ORDEM CRONOLÓGICA, tira rodapés/assinaturas/links sem cortar o texto, e copia o trecho decisivo de cada peça. Gera página com busca + PARA-IA.md (para a IA resumir gastando pouco).\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, json, zipfile, datetime, html as H\npypdf = garantir(\"pypdf\")\narqs = escolher(\"Escolha o processo (um ou vários PDFs, .txt, .docx)\", [(\"Processo\", \"*.pdf *.txt *.docx\"), (\"Todos\", \"*.*\")], varios=True)\nif not arqs:\n cands = sorted([os.path.join(DOWN, a) for a in os.listdir(DOWN) if a.lower().endswith(\".pdf\")], key=os.path.getmtime)\n if not cands: print(\"Não achei PDF em\", DOWN); print(\"PRONTO\"); sys.exit()\n arqs = [cands[-1]]; print(\"Usei o PDF mais novo:\", arqs[0])\n# ---------- 1. ler páginas ----------\npaginas = [] # {arq, n, texto}\nfor a in arqs:\n nome = os.path.basename(a)\n try:\n if a.lower().endswith(\".pdf\"):\n r = pypdf.PdfReader(a)\n for i, p in enumerate(r.pages, 1):\n paginas.append({\"arq\": nome, \"n\": i, \"texto\": p.extract_text() or \"\"})\n print(\" lido:\", nome, \"-\", len(r.pages), \"pág.\")\n elif a.lower().endswith(\".docx\"):\n x = zipfile.ZipFile(a).read(\"word/document.xml\").decode(\"utf-8\", \"replace\")\n x = re.sub(r\" \", \"\\n\", x); x = re.sub(r\" ]+>\", \"\", x)\n paginas.append({\"arq\": nome, \"n\": 1, \"texto\": H.unescape(x)}); print(\" lido:\", nome)\n else:\n paginas.append({\"arq\": nome, \"n\": 1, \"texto\": open(a, encoding=\"utf-8\", errors=\"replace\").read()}); print(\" lido:\", nome)\n except Exception as e:\n print(\" ! não consegui ler\", nome, \"-\", str(e)[:80])\nif not paginas: print(\"Nada para ler.\"); print(\"PRONTO\"); sys.exit()\nsem_texto = [p for p in paginas if len(p[\"texto\"].strip()) = 5 and n >= max(3, len(paginas) * 0.4)}\nsaiu = []\ndef limpar(t):\n fora = []\n linhas = []\n for l in t.splitlines():\n s = l.strip()\n if any(r.match(s) for r in LIXO) or s in repet: fora.append(s); continue\n linhas.append(l.rstrip())\n t = \"\\n\".join(linhas)\n t = re.sub(r\"(\\w)-\\n(\\w)\", r\"\\1\\2\", t) # palavra quebrada no fim da linha\n t = re.sub(r\"(? 1 else \"\")\n lista.append({\"i\": i, \"tipo\": tipo, \"data\": dt, \"quem\": quem, \"pg\": pg, \"texto\": limpo, \"trecho\": trecho(tipo, limpo).strip()})\nordem = sorted(lista, key=lambda x: (x[\"data\"] or datetime.datetime(9999, 1, 1), x[\"i\"]))\n# ---------- 5. salvar ----------\nbase = os.path.splitext(os.path.basename(arqs[0]))[0]\nsaida = os.path.join(DOWN, base + \"-organizado\"); os.makedirs(saida, exist_ok=True)\nfd = lambda d: d.strftime(\"%d/%m/%Y\") if d else \"sem data\"\nwith open(os.path.join(saida, \"TEXTO-LIMPO.txt\"), \"w\", encoding=\"utf-8\") as f:\n for x in ordem: f.write(\"\\n\\n==== %s — %s — %s ====\\n%s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"], x[\"texto\"]))\nwith open(os.path.join(saida, \"O-QUE-SAIU.txt\"), \"w\", encoding=\"utf-8\") as f:\n f.write(\"Linhas tiradas (rodapés, assinaturas, links, cabeçalhos repetidos):\\n\\n\" + \"\\n\".join(sorted(set(saiu))))\nmd = [\"# Processo \" + (CNJ or base) + \" — índice cronológico\", \"\",\n \"Gerado sem IA. Os trechos abaixo são COPIADOS do processo (não são resumo). Para a IA: resuma usando só este material e cite a página entre colchetes.\", \"\",\n \"| Data | Peça | Onde |\", \"|---|---|---|\"] + [\"| %s | %s | %s |\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]) for x in ordem] + [\"\"]\nfor x in ordem:\n if x[\"trecho\"]: md += [\"## %s — %s [%s]\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]), x[\"trecho\"], \"\"]\nopen(os.path.join(saida, \"PARA-IA.md\"), \"w\", encoding=\"utf-8\").write(\"\\n\".join(md))\ncards = []\nfor x in ordem:\n cards.append(' %s · %s %s%s %s %s ' % (\n fd(x[\"data\"]), H.escape(x[\"tipo\"]), H.escape(x[\"pg\"]), (\" · \" + H.escape(x[\"quem\"][:50])) if x[\"quem\"] else \"\",\n (' Trecho decisivo (copiado do processo): %s ' % H.escape(x[\"trecho\"]).replace(\"\\n\", \" \")) if x[\"trecho\"] else \"\",\n H.escape(x[\"texto\"])))\navis = (' ⚠️ %d página(s) sem texto (escaneadas/foto) — precisam de OCR: %s ' % (len(sem_texto), \", \".join(\"%s p.%d\" % (p[\"arq\"], p[\"n\"]) for p in sem_texto[:30]))) if sem_texto else \"\"\npag = (' %s '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:820px;margin:0 auto;padding:12px 16px 40px;background:#f6f7f9;color:#1d2330}'\n '@media(prefers-color-scheme:dark){body{background:#0f141b;color:#e6edf3}.d{background:#18202b!important}.tr{background:#1f2a1f!important}}'\n '.d{background:#fff;border:1px solid #ccd;border-radius:10px;margin:8px 0;padding:8px 10px}summary{cursor:pointer}small{opacity:.7}'\n 'pre{white-space:pre-wrap;overflow-wrap:anywhere;font:13px/1.5 system-ui;max-height:60vh;overflow:auto}.tr{background:#eef8ee;border-radius:8px;padding:8px;margin:8px 0;white-space:normal}'\n '.av{color:#a16207}input{width:100%%;padding:9px;border-radius:8px;border:1px solid #ccd;font-size:15px} '\n ' 📂 %s %d peça(s) em ordem cronológica · %d página(s) %s'\n ' %s'\n ' q.oninput=function(){var v=q.value.toLowerCase();document.querySelectorAll(\".d\").forEach(function(d){var t=d.textContent.toLowerCase();d.style.display=!v||t.indexOf(v)>=0?\"\":\"none\";if(v&&t.indexOf(v)>=0)d.open=true})} ') % (\n H.escape(CNJ or base), H.escape(\"Processo \" + (CNJ or base)), len(ordem), len(paginas), avis, \"\".join(cards))\nopen(os.path.join(saida, \"PROCESSO-ORGANIZADO.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nPeças achadas (em ordem):\")\nfor x in ordem: print(\" %s %-24s %s\" % (fd(x[\"data\"]), x[\"tipo\"], x[\"pg\"]))\nif sem_texto: print(\"Atenção: %d página(s) sem texto (foto/escaneada).\" % len(sem_texto))\nprint(\"\\nTirei %d linha(s) de rodapé/assinatura (lista em O-QUE-SAIU.txt). O texto do processo não foi cortado.\" % len(saiu))\nprint(\"Pasta:\", saida)\nprint(\" PROCESSO-ORGANIZADO.html -> abrir e ler (com busca)\")\nprint(\" PARA-IA.md -> levar para a IA resumir gastando pouco\")\nprint(\" TEXTO-LIMPO.txt -> o processo inteiro limpo, em ordem\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o PDF do processo (ou vários PDFs/.docx/.txt): separa cada peça, descobre o tipo (petição, laudo, decisão, sentença…) e a data, põe em ORDEM CRONOLÓGICA, tira rodapés/assinaturas/links sem cortar o texto, e copia o trecho decisivo de cada peça. Gera página com busca + PARA-IA.md (para a IA resumir gastando pouco).", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf,.docx,.txt"}, {"id": "pr-verificar_pc", "nome": "🩺 Verificar o computador", "tipo": "py", "code": "# arquivo: verificar_pc.py\n# 🩺 Verificar o computador — Mostra se tem Python, Node, npm e Git, e o espaço livre. Não muda nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport platform\nprint(\"== Verificando o aparelho ==\")\nprint(\"Sistema:\", platform.system(), platform.release())\nprint(\"Pasta de downloads:\", DOWN)\nfor nome, cmd in [(\"Python\", \"python\"), (\"Node\", \"node\"), (\"npm\", \"npm\"), (\"Git\", \"git\")]:\n cam = shutil.which(cmd) or (shutil.which(\"py\") if cmd == \"python\" else None)\n if not cam:\n print(\" FALTA \", nome); continue\n try:\n v = subprocess.run([cam, \"--version\"], capture_output=True, text=True, timeout=20, shell=False).stdout.strip() or \"?\"\n except Exception as e:\n v = \"achei, mas não respondeu (\" + str(e)[:60] + \")\"\n print(\" OK \", nome.ljust(7), v.splitlines()[0] if v else \"\")\ntry:\n t, u, l = shutil.disk_usage(CASA)\n print(\"Espaço livre: %.1f GB de %.1f GB\" % (l / 1e9, t / 1e9))\nexcept Exception: pass\nprint(\"\\nO que FALTA dá para instalar de graça:\")\nprint(\" Node (para converter projetos da Replit): https://nodejs.org\")\nprint(\" Git: https://git-scm.com\")\nprint(\"PRONTO\")\n", "desc": "Mostra se tem Python, Node, npm e Git, e o espaço livre. Não muda nada.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-raio_x_projeto", "nome": "🔎 Raio-X do projeto (rotas, pontes, plano)", "tipo": "py", "code": "# arquivo: raio_x_projeto.py\n# 🔎 Raio-X do projeto (rotas, pontes, plano) — Escolha o .zip da Replit: mostra as telas, o que o app chama no servidor, o que está quebrado, as \"pontes\" para IA, modelos antigos e se o PLANO/manual da Replit confere com o código. Gera RAIO-X.md para levar à IA.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nimport json, html as H\nnome, A, origem = pegar_projeto(\"Raio-X do projeto\")\nehServ = lambda c: bool(re.search(r\"(^|/)(server|api|backend|functions)/\", c)) or c.startswith((\"server.\", \"index.\")) and not c.endswith((\".tsx\", \".jsx\", \".md\"))\ncod = {c: t for c, t in A.items() if not c.endswith((\".md\", \".txt\", \".json\", \".html\", \".htm\"))}\n# 1) telas (rotas do app)\ntelas = []\nfor c, t in cod.items():\n if ehServ(c): continue\n for m in re.finditer(r\"\"\"\\bpath\\s*[:=]\\s*\\{?\\s*[\"'`](/[^\"'`\\s]*)[\"'`]\"\"\", t):\n if not m.group(1).startswith(\"/api\"): telas.append((m.group(1), c, linha_de(t, m.start())))\n# 2) chamadas do app ao servidor\nRE_CH = [r\"\"\"fetch\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"apiRequest\\(\\s*[\"'`](?:GET|POST|PUT|PATCH|DELETE)[\"'`]\\s*,\\s*[`'\"](/[^`'\"?]*)\"\"\",\n r\"\"\"apiRequest\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"axios\\.(?:get|post|put|patch|delete)\\(\\s*[`'\"](/[^`'\"?]*)\"\"\", r\"\"\"queryKey:\\s*\\[\\s*[`'\"](/api[^`'\"?]*)\"\"\"]\nchamadas = []\nfor c, t in cod.items():\n if ehServ(c): continue\n for r in RE_CH:\n for m in re.finditer(r, t): chamadas.append((m.group(1), c, linha_de(t, m.start())))\n# 3) rotas do servidor e \"pontes\" (o servidor chama outro site)\nservidor, pontes = [], []\nfor c, t in cod.items():\n defs = [(m.start(), m.group(1).upper(), m.group(2)) for m in re.finditer(r\"\"\"\\b(?:app|router|server|api|r)\\.(get|post|put|patch|delete|all)\\(\\s*[\"'`](/[^\"'`]*)\"\"\", t)]\n defs += [(m.start(), \"ROTA\", m.group(1)) for m in re.finditer(r\"\"\"@\\w+\\.route\\(\\s*[\"'](/[^\"']*)\"\"\", t)]\n for p, met, rota in defs: servidor.append((met, rota, c, linha_de(t, p)))\n for m in re.finditer(r\"\"\"https?://[A-Za-z0-9.\\-]+(?::\\d+)?(?:/[^\\s\"'`)<>]*)?\"\"\", t):\n url = m.group(0)\n if re.search(r\"(localhost|127\\.0\\.0\\.1|example\\.com|w3\\.org|schema\\.org|github\\.com/.+/(issues|blob))\", url): continue\n if not re.search(r\"(fetch|axios|request|https?\\.get|post|url|endpoint|base)\", t[max(0, m.start() - 160):m.start()], re.I): continue\n antes = [d for d in defs if d[0] %s \" % H.escape(l[3:]) if l.startswith(\"## \") else \" %s \" % H.escape(l[2:]) if l.startswith(\"# \") else \" %s \" % H.escape(l) for l in md if l)\nopen(os.path.join(saida, \"RAIO-X.html\"), \"w\", encoding=\"utf-8\").write(' Raio-X %s body{font:15px/1.5 system-ui;max-width:760px;margin:0 auto;padding:14px 16px;overflow-wrap:anywhere}h2{font-size:17px;margin-top:20px;border-bottom:1px solid #ccc} %s' % (H.escape(nome), corpo))\nprint(\"\\nResumo:\")\nprint(\" telas: %d | chamadas: %d | rotas no servidor: %d\" % (len(set(telas)), len(chamadas), len(servidor)))\nprint(\" ❌ chamadas sem rota: %d | 🌉 pontes: %d | ⚠️ modelos antigos: %d | ❌ imports quebrados: %d\" % (len(quebradas), len(pontes), sum(1 for m in modelos if m[1]), len(quebrados)))\nif planos: print(\" plano confere: %d de %d itens\" % (sum(1 for p in planos if p[3]), len(planos)))\nprint(\"Relatório em:\", saida, \"(RAIO-X.html para ler, RAIO-X.md para levar à IA)\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha o .zip da Replit: mostra as telas, o que o app chama no servidor, o que está quebrado, as \"pontes\" para IA, modelos antigos e se o PLANO/manual da Replit confere com o código. Gera RAIO-X.md para levar à IA.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".zip"}, {"id": "pr-pasta_replit", "nome": "🗂 Raio-X da pasta da Replit (o que presta e o que é lixo)", "tipo": "py", "code": "# arquivo: pasta_replit.py\n# 🗂 Raio-X da pasta da Replit (o que presta e o que é lixo) — Escolha a pasta ou o .zip gigante que você baixou da Replit: mostra quanto é lixo (node_modules, .pythonlibs, .cache…), acha APKs e scripts Python que fazem APK, as skills e a memória da IA (replit.md), e junta numa linha do tempo TODOS os textos que você colou para a Replit. Guarda só o essencial num .zip pequeno. Não apaga nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport zipfile, re, datetime, html as H\nLIXO = re.compile(r\"(^|/)(node_modules|\\.pythonlibs|\\.cache|\\.upm|__pycache__|\\.npm|\\.venv|venv|site-packages|\\.git|dist|build|\\.next|\\.gradle|\\.expo|coverage)(/|$)\")\nz = escolher(\"Escolha o .zip baixado da Replit (Cancelar = escolher a pasta)\", [(\"ZIP\", \"*.zip\")])\npasta = None if z else escolher(\"Escolha a PASTA baixada da Replit\", pasta=True)\nif not z and not pasta:\n import glob\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\nitens = [] # (caminho, tamanho)\nif z:\n zz = zipfile.ZipFile(z); nome = os.path.splitext(os.path.basename(z))[0]\n for i in zz.infolist():\n if not i.is_dir(): itens.append((i.filename, i.file_size))\n ler = lambda c: zz.read(c)\nelse:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n rel = os.path.relpath(r, pasta).replace(\"\\\\\", \"/\")\n if LIXO.search(rel + \"/\"): # não entra nas pastas de lixo, só soma o tamanho\n tot = 0\n for r2, _, f2 in os.walk(r):\n for f in f2:\n try: tot += os.path.getsize(os.path.join(r2, f))\n except OSError: pass\n itens.append((rel + \"/(pasta inteira)\", tot)); ds[:] = []; continue\n for f in fs:\n c = os.path.join(r, f)\n try: itens.append((os.path.relpath(c, pasta).replace(\"\\\\\", \"/\"), os.path.getsize(c)))\n except OSError: pass\n ler = lambda c: open(os.path.join(pasta, c), \"rb\").read()\nprint(\"Arquivos:\", len(itens), \"| tamanho total: %.1f MB\" % (sum(t for _, t in itens) / 1e6))\nCAT = [\n (\"🗑 Lixo (pode apagar — o app baixa de novo)\", lambda c: LIXO.search(c)),\n (\"📦 APK / EXE achados\", lambda c: c.lower().endswith((\".apk\", \".aab\", \".exe\", \".msi\"))),\n (\"💬 Seus pedidos para a Replit (textos colados)\", lambda c: \"attached_assets/\" in c and c.lower().endswith((\".txt\", \".md\"))),\n (\"🖼 Imagens e arquivos que você mandou\", lambda c: \"attached_assets/\" in c),\n (\"🧠 Skills (instruções da IA)\", lambda c: \"/skills/\" in \"/\" + c.lower() or \"skill\" in c.lower().split(\"/\")[-1]),\n (\"🤖 Estado do agente da Replit\", lambda c: c.startswith((\".local/\", \".agents/\", \".replit-agent\")) or \"/.local/state/\" in c),\n (\"📘 Manuais / memória da IA (.md)\", lambda c: c.lower().endswith(\".md\") or c.split(\"/\")[-1].lower() in (\"replit.md\", \"claude.md\", \"gemini.md\", \"agents.md\")),\n (\"🐍 Scripts Python\", lambda c: c.lower().endswith(\".py\")),\n (\"🗣 Voz / TTS\", lambda c: re.search(r\"tts|voz|voice|speech\", c, re.I)),\n (\"⚙️ Configuração do projeto\", lambda c: c.split(\"/\")[-1] in (\".replit\", \"replit.nix\", \"package.json\", \"pyproject.toml\", \"requirements.txt\", \"vite.config.ts\", \"tsconfig.json\", \"capacitor.config.json\", \"buildozer.spec\")),\n (\"💻 Código do app\", lambda c: re.search(r\"\\.(tsx?|jsx?|mjs|cjs|html?|css|json|kt|java|xml|gradle)$\", c, re.I)),\n (\"❔ Outros\", lambda c: True)]\ngrupos = {n: [] for n, _ in CAT}\nfor c, t in itens:\n for n, f in CAT:\n if f(c): grupos[n].append((c, t)); break\n# scripts que fazem APK\nfazApk = []\nfor c, t in grupos[\"🐍 Scripts Python\"]:\n try:\n s = ler(c).decode(\"utf-8\", \"replace\")\n if re.search(r\"apksigner|zipalign|aapt|keystore|buildozer|AndroidManifest|\\.apk\\b|jarsigner|p4a|python-for-android\", s, re.I): fazApk.append(c)\n except Exception: pass\n# linha do tempo dos pedidos (o nome tem a hora: Pasted-...-1733750000000_...)\npedidos = []\nfor c, t in grupos[\"💬 Seus pedidos para a Replit (textos colados)\"]:\n m = re.search(r\"(1[6-9]\\d{11})\", c)\n quando = datetime.datetime.fromtimestamp(int(m.group(1)) / 1000) if m else None\n try: txt = ler(c).decode(\"utf-8\", \"replace\")\n except Exception: txt = \"\"\n pedidos.append((quando, c, txt))\npedidos.sort(key=lambda x: (x[0] or datetime.datetime(1970, 1, 1), x[1]))\n# ---------- salvar ----------\nsaida = os.path.join(DOWN, nome + \"-raio-x-replit\"); os.makedirs(saida, exist_ok=True)\nmb = lambda l: sum(t for _, t in l) / 1e6\nwith open(os.path.join(saida, \"PEDIDOS-REPLIT.md\"), \"w\", encoding=\"utf-8\") as f:\n f.write(\"# O que você pediu para a Replit (em ordem)\\n\\n\")\n for q, c, txt in pedidos: f.write(\"## %s — %s\\n\\n%s\\n\\n\" % (q.strftime(\"%d/%m/%Y %H:%M\") if q else \"sem data\", c.split(\"/\")[-1], txt.strip()[:20000]))\nLEVAR = [\"📦 APK / EXE achados\", \"💬 Seus pedidos para a Replit (textos colados)\", \"🧠 Skills (instruções da IA)\", \"🤖 Estado do agente da Replit\",\n \"📘 Manuais / memória da IA (.md)\", \"🐍 Scripts Python\", \"🗣 Voz / TTS\", \"⚙️ Configuração do projeto\", \"💻 Código do app\", \"🖼 Imagens e arquivos que você mandou\"]\ness = os.path.join(saida, nome + \"-essencial.zip\"); n = 0; pulados = 0\nwith zipfile.ZipFile(ess, \"w\", zipfile.ZIP_DEFLATED) as out:\n for g in LEVAR:\n for c, t in grupos[g]:\n if c.endswith(\"(pasta inteira)\"): continue\n if t > 25e6 and not c.lower().endswith((\".apk\", \".exe\")): pulados += 1; continue\n try: out.writestr(c, ler(c)); n += 1\n except Exception: pulados += 1\nlinhas = []\nfor g, _ in CAT:\n l = grupos[g]\n if not l: continue\n linhas.append(\" %s %d arquivo(s) · %.1f MB \" % (H.escape(g), len(l), mb(l)))\n mostrar = sorted(l, key=lambda x: -x[1])[:60] if g.startswith(\"🗑\") else l[:200]\n linhas.append(\" \" + \"\".join(\" %s %.0f KB %s \" % (H.escape(c), t / 1024, \" 🔧 faz APK \" if c in fazApk else \"\") for c, t in mostrar) + (\" … \" if len(l) > len(mostrar) else \"\") + \" \")\npag = (' Raio-X da pasta '\n ' html,body{overscroll-behavior:none}body{font:15px/1.5 system-ui;max-width:860px;margin:0 auto;padding:12px 16px 40px;overflow-wrap:anywhere}h2{font-size:16px;margin-top:20px}small{opacity:.65;font-weight:normal}li{font-size:13px} '\n ' 🗂 Raio-X da pasta: %s %.1f MB no total · %.1f MB é lixo (pacotes que o app baixa de novo). '\n ' 📦 %s tem só o que importa (%d arquivos). 💬 PEDIDOS-REPLIT.md tem os %d textos que você colou para a Replit, em ordem de data. %s') % (\n H.escape(nome), sum(t for _, t in itens) / 1e6, mb(grupos[CAT[0][0]]), H.escape(os.path.basename(ess)), n, len(pedidos), \"\".join(linhas))\nopen(os.path.join(saida, \"RAIO-X-PASTA.html\"), \"w\", encoding=\"utf-8\").write(pag)\nprint(\"\\nO que tem na pasta:\")\nfor g, _ in CAT:\n if grupos[g]: print(\" %-48s %5d arq. %8.1f MB\" % (g, len(grupos[g]), mb(grupos[g])))\nif fazApk: print(\"\\n🔧 Scripts que fazem APK:\", *fazApk, sep=\"\\n \")\nif grupos[\"📦 APK / EXE achados\"]: print(\"\\n📦 APK/EXE dentro da pasta:\", *(\"%s (%.0f KB)\" % (c, t / 1024) for c, t in grupos[\"📦 APK / EXE achados\"]), sep=\"\\n \")\nprint(\"\\nGuardei só o essencial em:\", ess, \"(%d arquivos%s)\" % (n, \", %d grandes demais ficaram de fora\" % pulados if pulados else \"\"))\nprint(\"Nada foi apagado. A pasta original está intacta.\")\nabrir_pasta(saida)\nprint(\"PRONTO\")\n", "desc": "Escolha a pasta ou o .zip gigante que você baixou da Replit: mostra quanto é lixo (node_modules, .pythonlibs, .cache…), acha APKs e scripts Python que fazem APK, as skills e a memória da IA (replit.md), e junta numa linha do tempo TODOS os textos que você colou para a Replit. Guarda só o essencial num .zip pequeno. Não apaga nada.", "quando": "2026-12-10T22:40:00Z", "onde": "ambos", "aceita": ".zip"}, {"id": "pr-trocar_gemini", "nome": "🔁 Trocar o Gemini antigo", "tipo": "py", "code": "# arquivo: trocar_gemini.py\n# 🔁 Trocar o Gemini antigo — Faz uma CÓPIA do projeto trocando modelos velhos (gemini-pro, 1.5, 2.0…) pelo novo. Avisa se usa o SDK antigo. O original fica intacto.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nNOVO = \"gemini-3.8-flash\" # >\", cmd); return subprocess.run(cmd, cwd=raiz, shell=True).returncode\nif roda(\"npm install --no-audit --no-fund\") != 0: print(\"\\nO npm install deu erro (veja acima).\"); print(\"PRONTO\"); sys.exit()\n# o build da Replit às vezes dá erro só na parte do servidor; a pasta das telas sai mesmo assim\nif \"build\" in scripts: roda(\"npm run build\")\nelse: roda(\"npx --yes vite build\")\ncands = [d for d in [os.path.join(raiz, \"dist\", \"public\"), os.path.join(raiz, \"dist\"), os.path.join(raiz, \"client\", \"dist\"), os.path.join(raiz, \"build\")] if os.path.exists(os.path.join(d, \"index.html\"))]\nif not cands: print(\"\\nNão saiu a pasta com index.html. O erro está acima.\"); print(\"PRONTO\"); sys.exit()\ndestino = os.path.join(DOWN, nome + \"-html\")\nif os.path.exists(destino): shutil.rmtree(destino)\nshutil.copytree(cands[0], destino)\nprint(\"\\nPronto! Versão HTML em:\", destino)\nprint(\"Lembrete: o que vinha do servidor da Replit (banco, login, /api) não vem junto.\")\nabrir_pasta(destino)\nprint(\"PRONTO\")\n", "desc": "Escolha o .zip da Replit: ele instala, monta e entrega a pasta em HTML. Precisa do Node.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-organizar_downloads", "nome": "🗂 Organizar a pasta Downloads", "tipo": "py", "code": "# arquivo: organizar_downloads.py\n# 🗂 Organizar a pasta Downloads — Separa os arquivos em pastas (PDFs, Imagens, Documentos…). Não apaga nada e dá para desfazer.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport json\nGRUPOS = {\n \"PDFs\": \".pdf\", \"Imagens\": \".jpg .jpeg .png .gif .webp .heic .bmp .svg\",\n \"Documentos\": \".doc .docx .odt .rtf .txt .md\", \"Planilhas\": \".xls .xlsx .ods .csv\",\n \"Compactados\": \".zip .rar .7z .tar .gz\", \"Programas\": \".exe .msi .apk .bat\",\n \"Audio e Video\": \".mp3 .ogg .opus .m4a .wav .mp4 .mkv .webm .mov\",\n \"Paginas e Codigo\": \".html .htm .js .css .json .py .ts .tsx\",\n}\nPULA = (\".crdownload\", \".part\", \".tmp\", \".download\")\npasta = escolher(\"Qual pasta organizar? (Cancelar = Downloads)\", pasta=True) or DOWN\nprint(\"Organizando:\", pasta)\nlog, n = [], 0\nfor nome in sorted(os.listdir(pasta)):\n cam = os.path.join(pasta, nome)\n if not os.path.isfile(cam) or nome.startswith(\"_organizador\") or nome.lower().endswith(PULA): continue\n ext = os.path.splitext(nome)[1].lower()\n grupo = next((g for g, e in GRUPOS.items() if ext and ext in e.split()), \"Outros\")\n dest_dir = os.path.join(pasta, grupo); os.makedirs(dest_dir, exist_ok=True)\n dest = os.path.join(dest_dir, nome); i = 2\n while os.path.exists(dest):\n b, e = os.path.splitext(nome); dest = os.path.join(dest_dir, \"%s (%d)%s\" % (b, i, e)); i += 1\n shutil.move(cam, dest); log.append([cam, dest]); n += 1\n print(\" ->\", grupo + \"/\", os.path.basename(dest))\nwith open(os.path.join(pasta, \"_organizador_log.json\"), \"w\", encoding=\"utf-8\") as f:\n json.dump(log, f, ensure_ascii=False, indent=1)\nprint(\"\\n%d arquivo(s) guardados em pastas. Nada foi apagado.\" % n)\nprint(\"Para voltar como estava: receita 'Desfazer organização'.\")\nabrir_pasta(pasta)\nprint(\"PRONTO\")\n", "desc": "Separa os arquivos em pastas (PDFs, Imagens, Documentos…). Não apaga nada e dá para desfazer.", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-desfazer_organizar", "nome": "↩️ Desfazer organização", "tipo": "py", "code": "# arquivo: desfazer_organizar.py\n# ↩️ Desfazer organização — Volta os arquivos para onde estavam antes do \"Organizar\".\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport json\npasta = escolher(\"Qual pasta voltar como era? (Cancelar = Downloads)\", pasta=True) or DOWN\narq = os.path.join(pasta, \"_organizador_log.json\")\nif not os.path.exists(arq):\n print(\"Não achei o registro da organização nesta pasta:\", pasta); print(\"PRONTO\"); sys.exit()\nlog = json.load(open(arq, encoding=\"utf-8\")); n = 0\nfor orig, dest in reversed(log):\n if os.path.exists(dest) and not os.path.exists(orig):\n shutil.move(dest, orig); n += 1\nfor g in set(os.path.dirname(d) for _, d in log):\n try: os.rmdir(g)\n except OSError: pass\nos.rename(arq, arq + \".usado\")\nprint(\"%d arquivo(s) voltaram para o lugar.\" % n)\nprint(\"PRONTO\")\n", "desc": "Volta os arquivos para onde estavam antes do \"Organizar\".", "quando": "2026-12-10T22:50:00Z", "onde": "pc", "aceita": ""}, {"id": "pr-achar_repetidos", "nome": "👯 Achar arquivos repetidos", "tipo": "py", "code": "# arquivo: achar_repetidos.py\n# 👯 Achar arquivos repetidos — Lista os arquivos iguais e quanto espaço dá para liberar. Não apaga nada.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport hashlib\npasta = escolher(\"Em qual pasta procurar repetidos? (Cancelar = Downloads)\", pasta=True) or DOWN\nprint(\"Procurando repetidos em:\", pasta, \"(não apago nada)\")\npor_tam = {}\nfor raiz, dirs, arqs in os.walk(pasta):\n dirs[:] = [d for d in dirs if not d.startswith(\".\")]\n for a in arqs:\n c = os.path.join(raiz, a)\n try: por_tam.setdefault(os.path.getsize(c), []).append(c)\n except OSError: pass\ngrupos = []\nfor tam, lista in por_tam.items():\n if len(lista) 1]\ngrupos.sort(key=lambda x: -x[0] * (len(x[1]) - 1))\ntotal = sum(t * (len(g) - 1) for t, g in grupos)\nlinhas = [\"REPETIDOS em %s — dá para liberar %.1f MB\" % (pasta, total / 1e6), \"\"]\nfor t, g in grupos:\n linhas.append(\"%.2f MB x%d:\" % (t / 1e6, len(g)))\n linhas += [\" \" + c for c in g]; linhas.append(\"\")\nrel = os.path.join(pasta, \"_repetidos.txt\")\nopen(rel, \"w\", encoding=\"utf-8\").write(\"\\n\".join(linhas))\nprint(\"\\n\".join(linhas[:40]))\nprint(\"%d grupo(s) de repetidos. Lista completa em: %s\" % (len(grupos), rel))\nprint(\"PRONTO\")\n", "desc": "Lista os arquivos iguais e quanto espaço dá para liberar. Não apaga nada.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ""}, {"id": "pr-juntar_pdfs", "nome": "📎 Juntar PDFs", "tipo": "py", "code": "# arquivo: juntar_pdfs.py\n# 📎 Juntar PDFs — Escolha vários PDFs e eles viram um só (na ordem do nome).\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport datetime\npypdf = garantir(\"pypdf\")\narqs = escolher(\"Escolha os PDFs para juntar (na ordem do nome)\", [(\"PDF\", \"*.pdf\")], varios=True)\nif not arqs:\n pj = os.path.join(DOWN, \"Juntar\")\n os.makedirs(pj, exist_ok=True)\n arqs = [os.path.join(pj, a) for a in os.listdir(pj) if a.lower().endswith(\".pdf\")]\n if not arqs:\n print(\"Ponha os PDFs na pasta\", pj, \"e rode de novo.\"); print(\"PRONTO\"); sys.exit()\narqs = sorted(arqs, key=lambda c: os.path.basename(c).lower())\nw = pypdf.PdfWriter(); pags = 0\nfor c in arqs:\n try:\n r = pypdf.PdfReader(c)\n for p in r.pages: w.add_page(p); pags += 1\n print(\" +\", os.path.basename(c), \"(%d pág.)\" % len(r.pages))\n except Exception as e:\n print(\" ! pulei\", os.path.basename(c), \"-\", str(e)[:80])\nsaida = os.path.join(os.path.dirname(arqs[0]), \"juntado_\" + datetime.datetime.now().strftime(\"%Y%m%d_%H%M\") + \".pdf\")\nwith open(saida, \"wb\") as f: w.write(f)\nprint(\"\\nJuntei %d arquivo(s), %d página(s): %s\" % (len(arqs), pags, saida))\nabrir_pasta(os.path.dirname(saida))\nprint(\"PRONTO\")\n", "desc": "Escolha vários PDFs e eles viram um só (na ordem do nome).", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf"}, {"id": "pr-pdf_para_texto", "nome": "📄 PDF para texto", "tipo": "py", "code": "# arquivo: pdf_para_texto.py\n# 📄 PDF para texto — Tira o texto do PDF e salva um .txt do lado, com o número de cada página.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\npypdf = garantir(\"pypdf\")\narq = escolher(\"Escolha o PDF\", [(\"PDF\", \"*.pdf\")])\nif not arq:\n pdfs = sorted([os.path.join(DOWN, a) for a in os.listdir(DOWN) if a.lower().endswith(\".pdf\")], key=os.path.getmtime)\n if not pdfs: print(\"Não achei PDF em\", DOWN); print(\"PRONTO\"); sys.exit()\n arq = pdfs[-1]; print(\"Usei o PDF mais novo:\", arq)\nr = pypdf.PdfReader(arq); partes, vazias = [], 0\nfor i, p in enumerate(r.pages, 1):\n t = (p.extract_text() or \"\").strip()\n if not t: vazias += 1\n partes.append(\"[p. %d]\\n%s\" % (i, t))\nsaida = os.path.splitext(arq)[0] + \".txt\"\nopen(saida, \"w\", encoding=\"utf-8\").write(\"\\n\\n\".join(partes))\nprint(\"%d página(s) -> %s\" % (len(r.pages), saida))\nif vazias: print(\"Atenção: %d página(s) sem texto (são foto/escaneadas — precisam de OCR).\" % vazias)\nprint(\"PRONTO\")\n", "desc": "Tira o texto do PDF e salva um .txt do lado, com o número de cada página.", "quando": "2026-12-10T22:50:00Z", "onde": "ambos", "aceita": ".pdf"}]; /* 15/12: 🧰 Arrumar ferramentas (versão pronta) */ (function(){var r={"id": "pr-arrumar_ferramentas", "nome": "🧰 Arrumar ferramentas (versão pronta)", "tipo": "py", "onde": "ambos", "aceita": ".zip", "desc": "Projeto com muitas ferramentas HTML (ou o que o 🧩 Montar criou): tira as igualzinhas, fica só a versão mais nova de cada (TSX A/B/C → a C), dá o nome de dentro ao \"download (3)\" e cria a pasta versao-pronta/ limpa: index com cartões + ferramentas/. Nada é apagado do projeto.", "code": "# arquivo: arrumar_ferramentas.py\n# 🧰 Arrumar ferramentas (versão pronta) — Escolha o .zip do projeto com muitas ferramentas HTML (ou o que o 🧩 Montar criou): tira as igualzinhas, fica só a versão mais nova de cada (TSX A/B/C → a C), dá o nome de dentro ao \"download (3)\" e cria a pasta versao-pronta/ limpa (index com cartões + ferramentas/). Nada é apagado.\n# Feito para o AI Studio / Mini SK (▶ Rodar). Funciona sem IA.\nimport os, sys, shutil, subprocess, time\nWIN = os.name == \"nt\"\ntry: sys.stdout.reconfigure(errors=\"replace\"); sys.stderr.reconfigure(errors=\"replace\")\nexcept Exception: pass\nCASA = os.path.expanduser(\"~\")\nDOWN = os.environ.get(\"SK_DOWN\") or next((p for p in [os.path.join(CASA, \"Downloads\"), os.path.join(CASA, \"storage\", \"downloads\"), \"/sdcard/Download\"] if os.path.isdir(p)), CASA)\ndef escolher(titulo, tipos=None, varios=False, pasta=False):\n \"\"\"Abre a janelinha do Windows para escolher. No AI Studio do celular, usa os arquivos que você escolheu antes de rodar.\"\"\"\n e = os.environ.get(\"SK_ESCOLHIDOS\")\n if e:\n import json as _j\n l = _j.loads(e)\n if pasta: return os.path.dirname(l[0]) if l else None\n if tipos and l:\n pats = [p.lower() for t in tipos for p in t[1].split()]\n l2 = [x for x in l if \"*.*\" in pats or (os.path.splitext(x)[1] and (\"*\" + os.path.splitext(x)[1].lower()) in pats)]\n if l2: l = l2\n else: return [] if varios else None\n return l if varios else (l[0] if l else None)\n try:\n import tkinter as tk\n from tkinter import filedialog\n r = tk.Tk(); r.withdraw(); r.attributes(\"-topmost\", True)\n if pasta: v = filedialog.askdirectory(title=titulo, initialdir=DOWN)\n elif varios: v = list(filedialog.askopenfilenames(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")]))\n else: v = filedialog.askopenfilename(title=titulo, initialdir=DOWN, filetypes=tipos or [(\"Todos\", \"*.*\")])\n r.destroy()\n return v or None\n except Exception:\n return None\ndef abrir_pasta(p):\n try:\n if WIN: os.startfile(p)\n elif shutil.which(\"termux-open\"): subprocess.run([\"termux-open\", p])\n except Exception: pass\ndef garantir(pacote, modulo=None):\n try:\n return __import__(modulo or pacote)\n except ImportError:\n print(\"Instalando\", pacote, \"(só desta vez)...\")\n subprocess.run([sys.executable, \"-m\", \"pip\", \"install\", \"--user\", \"--quiet\", pacote])\n return __import__(modulo or pacote)\n\nimport re, zipfile, glob\nTEXTO = (\".ts\", \".tsx\", \".js\", \".jsx\", \".mjs\", \".cjs\", \".py\", \".md\", \".json\", \".html\", \".htm\", \".txt\", \".vue\")\nPULAR = re.compile(r\"(^|/)(node_modules|dist|build|\\.git|\\.cache|\\.next|coverage|attached_assets)(/|$)\")\ndef pegar_projeto(titulo):\n \"\"\"Escolhe o .zip (ou a pasta) do projeto. Devolve (nome, {caminho: texto}, pasta_ou_None).\"\"\"\n z = escolher(titulo + \" — escolha o .zip (Cancelar = escolher pasta)\", [(\"ZIP\", \"*.zip\")])\n pasta = None\n if not z:\n pasta = escolher(\"Ou escolha a PASTA do projeto\", pasta=True)\n if not z and not pasta:\n zs = sorted(glob.glob(os.path.join(DOWN, \"*.zip\")), key=os.path.getmtime)\n if not zs: print(\"Não achei .zip em\", DOWN); print(\"PRONTO\"); sys.exit()\n z = zs[-1]; print(\"Usei o .zip mais novo:\", z)\n arqs = {}\n if z:\n nome = os.path.splitext(os.path.basename(z))[0]\n with zipfile.ZipFile(z) as zz:\n ns = [n for n in zz.namelist() if not n.endswith(\"/\")]\n raiz = ns[0].split(\"/\")[0] + \"/\" if ns and all(\"/\" in n and n.split(\"/\")[0] == ns[0].split(\"/\")[0] for n in ns) else \"\"\n for n in ns:\n c = n[len(raiz):]\n if c and c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = zz.read(n).decode(\"utf-8\", \"replace\")\n except Exception: pass\n else:\n nome = os.path.basename(pasta.rstrip(\"/\\\\\"))\n for r, ds, fs in os.walk(pasta):\n for f in fs:\n c = os.path.relpath(os.path.join(r, f), pasta).replace(\"\\\\\", \"/\")\n if c.lower().endswith(TEXTO) and not PULAR.search(c):\n try: arqs[c] = open(os.path.join(r, f), encoding=\"utf-8\", errors=\"replace\").read()\n except Exception: pass\n print(\"Projeto:\", nome, \"-\", len(arqs), \"arquivo(s) de código/texto\")\n return nome, arqs, (z or pasta)\ndef linha_de(texto, pos): return texto.count(\"\\n\", 0, pos) + 1\n\nimport json, hashlib, html as H\nnome, A, origem = pegar_projeto(\"Arrumar ferramentas (versão pronta)\")\nMOLDE = ' \\n \\n __TITULO__"
- Usa: 🤖 IA, 📝 Word, 🗜 ZIP, 🧮 Cálculo judicial, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: generativelanguage.googleapis.com, api.groq.com, openrouter.ai, api.openai.com, nodejs.org, git-scm.com, api.anthropic.com, cdnjs.cloudflare.com
- Algumas funções: esc, pintar, semChiclete, abrir, fechar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### saldo e preço comum ao ai studio e ao meu chat

**app/ferramentas/ai-studio/js/saldo-comum.js** — 9.7 KB, 98 linhas, 17 funções
- O que faz: "💳 SALDO E PREÇO — comum ao AI Studio e ao Meu Chat (05/12)"
- Usa: 🤖 IA, 💾 Salva no aparelho
- Fala com: openrouter.ai
- Algumas funções: ler, gravar, prov, norm, dolar, geminiPago, preco, registrar, fmt, reais, fmtR, restante, linha, atualizarPrecos, esc

### scanner pro detecção completa

**app/ferramentas/scanner-pro.js** — 23.1 KB, 3 linhas, 2 funções
- O que faz: "Scanner Pro - Detecção Completa" — telas/seções: 🔍 Scanner Pro - Detecção Completa (SEM SLICE!) · 📁 Carregar (ZIP/TAR/TGZ/GZ) · 🤖 Auto-Detecção (Top 10 Problemas) · 🔎 Buscar por Nome · 📋 Regras Customizáveis — botões: 📁 Upload · 🤖 Auto-Detect · 🔎 Buscar · 📋 Regras · 🔗 Proxy API · 🔴 Análise Completa · ⚡ Scan Rápido · 🗑️ Limpar · 🔍 Detectar Agora · 🔍 Buscar
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Fala com: api.exemplo.com, cors-anywhere.herokuapp.com, api.allorigins.win, jsonp.afeld.me, thingproxy.freeboard.io
- Algumas funções: inputs, escolhe

### segredos reconhece chaves secretas para elas não irem parar no chat

**app/ferramentas/ai-studio/lib/segredos.js** — 2.5 KB, 47 linhas, 4 funções
- O que faz: "🛡 SEGREDOS (20/11) — reconhece CHAVES SECRETAS para elas não irem parar no chat"
- Usa: ☁️ Banco online
- Algumas funções: papelJwt, achar, tampar, ehSecreta

### sem chiclete tira o esticar sem travar

**app/ferramentas/sem-chiclete.js** — 14.4 KB, 3 linhas, 7 funções
- O que faz: "Sem Chiclete — tira o esticar sem travar" — telas/seções: 🫧 Sem Chiclete — botões: 📂 Escolher o projeto (.zip ou .html) · ✅ Consertar e baixar · 📤 Enviar (Drive, WhatsApp…)
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Algumas funções: rola, $, esc, analisar, consertar, pintar, baixar

### service worker js gerado pelo mini sk em (2 versões)

**service-worker.js** ⭐ mais completa — 8.8 KB, 239 linhas, 0 funções
- O que faz: "service-worker.js — gerado pelo Mini SK em 27/12/2026, 14:38:09"
- Usa: 🗜 ZIP, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- 🚨 Tem marca da Replit (pode parar fora de lá).

**app/service-worker.js** — 7.3 KB, 206 linhas, 0 funções
- O que faz: "service-worker.js — gerado pelo Mini SK em 27/12/2026, 14:37:59"
- Usa: 🗜 ZIP, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- 🚨 Tem marca da Replit (pode parar fora de lá).

### sk mapa

**app/ferramentas/sk-mapa.js** — 216.4 KB, 3 linhas, 222 funções
- O que faz: "🗺 SK Mapa" — telas/seções: Importar · Projetos guardados · Arquivos de ' + E(M.S.nome) + ' · ' + E(p) + ' · ' + E(n.titulo) + ' — botões: 📁 Projeto · ✨ Criar · 🗺 Mapa · 🤖 IA · 📒 Notas · 👁 Prévia · ⌨ Terminal · ⚙️ · 📋 · 🔊 Ouvir
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 🐙 GitHub, ☁️ Banco online, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com, api.groq.com, openrouter.ai, api.deepseek.com, api.openai.com, generativelanguage.googleapis.com, api.anthropic.com
- Algumas funções: desligar, rol, s, u, o, h, A, n, s, n, f, s, n, s, h
- 🚨 Tem marca da Replit (pode parar fora de lá).

### sk oficina jurídica maikon caldeira

**app/ferramentas/oficina-v4.js** — 44.2 KB, 3 linhas, 36 funções
- O que faz: "SK Oficina Jurídica v4 - Maikon Caldeira" — telas/seções: \n SK Oficina Jurídica Unificada v4 \n · Carregar Projeto Local (ZIP ou APK) · 🌐 Baixar Repositório do GitHub · 🔎 Extrator de Sites e Cálculos Jurídicos · \n 📁 Arquivos do Projeto \n 0 \n — botões: 📥 Importar ZIP/APK · 🔎 Extrator Web · 📂 Editor · 🛡️ Scanner · 🔗 Combinar Apps · Baixar e Processar Repositório · Extrair Site · TJMG · STJ · STF
- Usa: 🗜 ZIP, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Bibliotecas: JSZip, Tailwind
- Fala com: cdn.tailwindcss.com, github.com, www.tjmg.jus.br, www.stj.jus.br, www.stf.jus.br, www.calculojuridico.com.br, api.allorigins.win, corsproxy.io, api.codetabs.com, codeload.github.com
- Algumas funções: showSection, showLoader, hideLoader, processZip, loadFromGitHub, renderFileList, checkSingleFileIsDirty, openFile, filterFiles, saveCurrentFileChanges, downloadModifiedZip, setExtractorUrl, fetchViaProxy, runWebExtractor, showExtSubTab
- 🚨 Tem marca da Replit (pode parar fora de lá).

### sk um por um (3 versões)

**app/ferramentas/um-por-um.js** ⭐ mais completa — 490.2 KB, 3 linhas, 400 funções
- O que faz: "SK Um por Um" — telas/seções: 📁 Projeto · '+U.esc(U.proj.nome)+' · '+n+' · '+U.esc(k)+' · 🧭 Mapa — botões: 💾 Salvar · 🌙 · 📁 Projeto · 🧭 Mapa · 🔁 Converter · 👁 Prévia · ⌨️ Terminal · 🧰 Kit · 📒 Receitas · 🤖 IA
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Bibliotecas: JSZip, React, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com, raw.githubusercontent.com, api.groq.com, generativelanguage.googleapis.com, openrouter.ai, api.deepseek.com, api.anthropic.com, api.openai.com, openapi.monica.im, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com, unpkg.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

**app/js/lib/chat-oficial.js** — 490.0 KB, 3 linhas, 400 funções
- O que faz: "SK Um por Um" — telas/seções: 📁 Projeto · '+U.esc(U.proj.nome)+' · '+n+' · '+U.esc(k)+' · 🧭 Mapa — botões: 💾 Salvar · 🌙 · 📁 Projeto · 🧭 Mapa · 🔁 Converter · 👁 Prévia · ⌨️ Terminal · 🧰 Kit · 📒 Receitas · 🤖 IA
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Bibliotecas: JSZip, React, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com, raw.githubusercontent.com, api.groq.com, generativelanguage.googleapis.com, openrouter.ai, api.deepseek.com, api.anthropic.com, api.openai.com, openapi.monica.im, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com, unpkg.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).

**app/ferramentas/um-por-um/index.html** — 479.0 KB, 1794 linhas, 400 funções
- O que faz: "SK Um por Um" — telas/seções: 📁 Projeto · '+U.esc(U.proj.nome)+' · '+n+' · '+U.esc(k)+' · 🧭 Mapa — botões: 💾 Salvar · 🌙 · 📁 Projeto · 🧭 Mapa · 🔁 Converter · 👁 Prévia · ⌨️ Terminal · 🧰 Kit · 📒 Receitas · 🤖 IA
- Usa: 🤖 IA, 🔊 Fala (TTS), 🎤 Ditado, 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📷 Câmera
- Bibliotecas: JSZip, React, Tailwind
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com, raw.githubusercontent.com, api.groq.com, generativelanguage.googleapis.com, openrouter.ai, api.deepseek.com, api.anthropic.com, api.openai.com, openapi.monica.im, cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com, unpkg.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i
- 🚨 Tem marca da Replit (pode parar fora de lá).
- 📎 Depende de arquivos .js separados (precisa deles junto).

### tema trocar as cores do app o mesmo arquivo em todos os apps do ma

**app/js/tema.js** — 3.6 KB, 44 linhas, 5 funções
- O que faz: "🎨 TEMA — trocar as cores do app (18/11). O mesmo arquivo em todos os apps do Ma"
- Usa: 💾 Salva no aparelho
- Algumas funções: ler, aplicar, menu, fora, botao

### terminal

**app/js/80-terminal.js** — 52.6 KB, 505 linhas, 52 funções
- O que faz: "========================================================================="
- Usa: 🔊 Fala (TTS), 💾 Salva no aparelho
- Fala com: cdn.jsdelivr.net
- Algumas funções: PC, $, E, espera, status, pst, carregarScript, carregarCss, prepararTela, ir, escreverTela, enviar, tamanho, ligado, conectar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### terminal chat

**app/ferramentas/ai-studio/js/terminal-chat.js** — 5.2 KB, 72 linhas, 9 funções
- O que faz: "========================================================================="
- Usa: 💾 Salva no aparelho
- Algumas funções: $id, toast, ligadoModo, comandos, rodar, enfeitar, aplicar, trocar, botao

### testar ia

**app/ferramentas/testar-ia.js** — 40.2 KB, 3 linhas, 33 funções
- O que faz: "Testar IA" — telas/seções: 🧪 Testar IA — botões: 💾 Salvar chave · 🗑️ Apagar chaves · ➤ Enviar · ⏹ Parar · 🧹 Limpar · ⭐ Guardar pronto
- Usa: 🤖 IA, 📄 PDF, 📝 Word, ⚖️ DJEN/CNJ/tribunal, 💾 Salva no aparelho
- Bibliotecas: pdf.js, mammoth
- Fala com: openrouter.ai, api.perplexity.ai, api.groq.com, api.openai.com, api.x.ai, api.mistral.ai, api.together.xyz, generativelanguage.googleapis.com, api.anthropic.com, cdn.jsdelivr.net, api-publica.datajud.cnj.jus.br
- Algumas funções: desligar, rol, anotar, lerT, gravarT, lerO, gravarO, novoId, agora, json, erro, chaves, provedorDaChave, chave, mascarar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### triagem de código

**app/ferramentas/triagem.js** — 108.6 KB, 3 linhas, 127 funções
- O que faz: "Triagem de Código"
- Usa: 📄 PDF, 🗜 ZIP, 🔎 OCR, 💾 Salva no aparelho, 🗺 Gráficos
- Bibliotecas: pdf.js, JSZip, Tesseract, marked, Chart.js, React, Vue, Bootstrap, highlight.js
- Algumas funções: renderLista, abrirConversa, conversaAtiva, renderMensagens, enviarMensagem, formatarHora, salvar, renderLista, renderMensagens, enviarMensagem, enviarMensagem, formatarHora, renderLista, renderMensagens, enviarMensagem

### tsx para html

**app/ferramentas/tsx-para-html.js** — 27.6 KB, 3 linhas, 20 funções
- O que faz: "TSX para HTML" — telas/seções: ⚛️ TSX → HTML (teste) · Qual tela abrir primeiro? · 📖 Mapa do manual — ' + esc(d.entrada) + ' · 🧭 Telas (ordem do manual) · 🔌 Rotas do servidor (API) — o que cada uma faz — botões: 📂 Escolher arquivos ou o .zip · ⚙️ Converter · ▶ Ver como fica · ⬇ Baixar o .html · 📖 Baixar o manual organizado (.html)
- Usa: 🗜 ZIP
- Bibliotecas: JSZip, Tailwind
- Fala com: cdn.jsdelivr.net, esm.sh, cdn.tailwindcss.com
- Algumas funções: $, esc, norm, achar, resolver, ehPacote, pacoteDe, carregarBabel, b64, visita, useSk, createRoot, fazerMapa, usadas, montar
- 🚨 Tem marca da Replit (pode parar fora de lá).

### validador de código testador de api

**app/ferramentas/validador-api.js** — 26.6 KB, 3 linhas, 10 funções
- O que faz: "Validador de Código + Testador de API" — telas/seções: 🧪 Validador de Código + Testador de API · Testar API · ✅ Validação de Código · 🔌 APIs Detectadas · 📋 Lista de APIs — botões: Selecionar ZIP · ✕ · ✅ Validação · 🔌 APIs Detectadas · 🧪 Testar APIs · \n 🧪 Testar\n · 🚀 Executar Teste
- Usa: 🗜 ZIP
- Bibliotecas: JSZip
- Fala com: api.exemplo.com
- Algumas funções: handleFile, validateCode, detectAPIs, displayResults, switchTab, openApiTest, testAPI, analyzeResponse, closeApiModal, escapeHtml
- 🚨 Tem marca da Replit (pode parar fora de lá).

### virar app pwa instalável

**app/ferramentas/virar-app.js** — 109.2 KB, 3 linhas, 104 funções
- O que faz: "Virar App (PWA instalável)" — botões: ☁️ Publicar e me dar o link · ⬇ Baixar o pacote do app (.zip)
- Usa: 🗜 ZIP, 🐙 GitHub, 💾 Salva no aparelho, 📂 Abre arquivos, 📲 Instalável (PWA)
- Bibliotecas: JSZip
- Fala com: stuartk.com, raw.github.com, github.com, stuk.github.io, api.github.com
- Algumas funções: s, u, o, h, A, n, s, n, f, s, n, s, h, i, i

### visualizador de markdown

**app/ferramentas/markdown.js** — 30.4 KB, 3 linhas, 24 funções
- O que faz: "Visualizador de Markdown" — telas/seções: Visualizador de Markdown · '+escapeHTML(currentFileName||'Documento')+' — botões: 📑 · 🔍 · \n 📂 Abrir \n · \n 💾 Exportar \n · ✕ · 📋 Copiar código · 📋 Seção · 📝 MD · 📋 · 📋 Copiar
- Usa: 📂 Abre arquivos
- Bibliotecas: marked, highlight.js
- Fala com: cdn.jsdelivr.net
- Algumas funções: loadFile, readFile, render, buildTOC, bindCodeCopies, copySection, copySectionMD, extractText, extractMarkdownSection, exportHTML, toggleSearch, clearSearch, doSearch, walkAndHighlight, searchKey

### zip

**app/js/20-zip.js** — 6.6 KB, 120 linhas, 5 funções
- O que faz: "========================================================================="
- Usa: 🗜 ZIP
- Algumas funções: CRC_TABLE, crc32, streamThrough, read, write
