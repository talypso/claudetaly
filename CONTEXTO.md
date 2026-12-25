# CONTEXTO: Colinhas Clínicas UBS

Documento para continuar o projeto no Claude Code. Versão atual: **UBS_TS_v22.html** (23/12/2026).

## 1. Objetivo

Ferramenta de "colinha" clínica em um único arquivo HTML, usada no navegador durante a consulta. O médico clica em chips (botões de texto) e a ferramenta monta o texto do prontuário. O texto é copiado para o e-SUS APS (CEC). A meta é atender rápido e sem complicação na UBS, com texto padronizado e bem escrito.

Funciona offline, sem servidor e sem login. Não salva nem envia dados de paciente.

## 2. Público

- Usuário principal: médico de UBS (atenção primária, SUS, Brasil). Ele mesmo testa e pede as mudanças.
- Uso futuro possível: colegas da rede (ver Publicação nas pendências).
- Todo o texto da interface e do prontuário é em português do Brasil.

## 3. Estrutura do arquivo final

`UBS_TS_vNN.html` é um hub com barra lateral. Cada página roda num iframe, guardado como JSON em `const PAGES = {...}`:

| Página | Chave | Função |
|---|---|---|
| SOAP | soap | Montagem do S, O, A e P por chips, modelos prontos (⚡ Modelos), condutas por problema, aba Exames (pedido), Encaminhar, Atestados, fichas de medicamentos, cartão 🫀 de risco CV |
| Avaliador Clínico | avaliador | Interpretação de exames laboratoriais, TFG (CKD-EPI 2021), módulos Mulher/Gineco (anticoncepção OMS, TH) e Reumato, cartão 📎 para importar laudo em PDF/texto (pdf.js embutido) |
| Saúde da Mulher | saudedamulher | Rastreios (mama, colo do útero) e textos da consulta ginecológica |
| Alto Custo | altocusto | LMEs (7 modelos), preenchidas com dados do risco CV e dos exames |
| REMUME | remume | Lista municipal de medicamentos e Farmácia Popular; envia prescrição para o P |

As páginas conversam com o hub por `postMessage` com o campo `ubs`: `pac`, `inserir`, `med`, `reset`, `resetAll`, `atalho`, `tfg`, `labsCV`, `riscoCV`, `exAltura`, `exPlano`, `exNomes`, `pedirPac`. O hub guarda `tfg`, `labsCV` e `riscoCV` num cache e reenvia quando um iframe recarrega.

## 4. Arquivos de origem e função de cada um

Pasta de trabalho original: `/home/claude/v9`. O build é `bash build.sh`, que roda `build_soap.py` e depois `build_hub.py`.

### Build
| Arquivo | Função |
|---|---|
| build.sh | Roda os dois scripts de build |
| build_soap.py | Monta `soap.html` a partir de faixas de linhas de `/home/claude/ubs7/soap.html` mais os JS abaixo. Monta também `EXAMES_HTML` (de exames_embed.html, com texto_limpo.js e fill.js injetados) e aplica layout13.py |
| build_hub.py | Monta o hub final `UBS_TS_v22.html` (título "Colinhas Clínicas v22"): barra lateral, relay de mensagens, cache, atalhos. Injeta risco_cv.js e texto_limpo.js no Avaliador, texto_limpo.js nas demais páginas e o snippet de atalhos Alt+1..5 nas páginas que não são a SOAP |
| layout13.py | Ajustes de layout aplicados ao soap.html (estrutura da v13) |
| ed*.py | Scripts de edição pontual de versões antigas (v12 a v14). Histórico, não fazem parte do build |

**Ordem de inclusão dos JS na SOAP:** texto_limpo.js, remume_data.js, fp_data.js, fichas_data.js, fichas_ui.js, risco_cv.js, soap_data.js, soap_engine.js, (JS de encaminhamento), soap_tail.js, risco_soap.js, just_builder.js.

### JavaScript da SOAP
| Arquivo | Função |
|---|---|
| texto_limpo.js | Filtro `semTravessao(t)`: troca "—" por ", " (antes de minúscula ou "(") ou por ": ". Mantém "–". Sobrescreve o setter de `value` dos textarea e envolve `navigator.clipboard.writeText`. Não mexe no que o usuário digita |
| soap_data.js | Dados dos chips: queixas, motivos, painéis, antecedentes, exame físico, diagnósticos, plano, `CONDUTAS_PROB` (condutas por problema) |
| soap_engine.js | Motor: `vals(gid)`, geradores `linhasS/O/A/P` (retornam `{k, t}`), `aplicar()`, `montar(letra)`, `congelado[letra]` (linhas editadas à mão), `problemas()`, `PROB_ATIVO`, `probDe()`, abas por queixa (`Q_ATIVA`, `QEXTRA`, `QLIVRE`, `painelQueixaHtml`, `atualizarQueixas`, `novaOcorrencia`, `removerOcorrencia`, `voltarAutomatico`), `textoJustEx` |
| soap_tail.js | `limparSecao`, `limparTudo`, contadores das abas, atalhos Alt+1..5 com selo nas caixas, `PRESETS`, `PRESET_MENU` (5 grupos, 26 modelos), `PRESET_POS`, `marcar()`, prescrição vinda da REMUME |
| fill.js | Janela de preenchimento `abrirPreencher`. Tokens: `___` (campo), `{a\|b}` (escolha), `«Nome»` (rótulo), `[...]` (trecho opcional) |
| fichas_data.js | 58 fichas de medicamentos (HAS, DM, dislipidemia etc.), regras de interação, ajuste renal |
| fichas_ui.js | Interface das fichas, interações, dose sugerida pela TFG |
| risco_cv.js | PREVENT (coeficientes do pacote preventr, validado com o exemplo do artigo: 9,2% / 14,7%), ERG/Framingham (SBC 2017), CKD-EPI 2021, categorias e metas SBC 2025, textos para A e P |
| risco_soap.js | Cartão 🫀 na aba A: preenche com dados do paciente, medicamentos e exames; botões ➕ Na A / No P; envia `riscoCV` |
| just_builder.js | 🧩 Montador de justificativa (Exames e Encaminhar): diagnósticos com CID, objetivo, dados que sustentam, já realizado na APS, texto livre |
| remume_data.js | Lista REMUME |
| fp_data.js | Farmácia Popular (41 itens gratuitos) |

### HTML das páginas
| Arquivo | Função |
|---|---|
| exames_embed.html | Pedido de exames dentro da SOAP (versão em uso) |
| exames.html | Versão antiga da página de exames, avulsa |
| avaliador.html | Fonte do Avaliador = Avaliador da v20 (com laudo e pdf.js) sem as injeções do build. Atenção: ~1,7 MB por causa do pdf.js |
| saudedamulher.html, altocusto.html, remume.html | Fontes das demais páginas |

### Backups e testes
- Backups: `soap_engine.v15/v16b/v18/v20.js`, `soap_tail.v16/v18/v20.js`, `soap_data.v16/v18.js`, `avaliador.v19.html`.
- Testes (Python + Playwright, ficavam em `/tmp`, não estão versionados): `stress.py` (teste de estresse do texto), `jb.py` (montador), `qt.py` (abas de queixa), `rv.py` (risco CV), `t14*.py` a `t19.py` (regressão por versão).

### Documentos no Projeto claude.ai "Ubs-ps code"
| Doc | Conteúdo |
|---|---|
| claude/pendencias-colinha-ubs.md | Estado, decisões e pendências (fonte principal, mantida a cada versão) |
| claude/ideias-futuras-ubs.md | Ideias guardadas, incluindo pré-natal e puericultura (fora da ferramenta) |
| claude/psat-revisado-etapa1.md, claude/revisao-psat-lotes.md | Revisão do PSAT (projeto do pronto-socorro) |
| claude/analise-plataformas-ps.md | Análise de plataformas para o PS |

## 5. Regras e preferências do usuário

**Forma de trabalhar**
- Ele se preocupa com o custo de tokens: respostas enxutas, sem refazer o que já funciona.
- Para mudanças grandes, propor antes e esperar confirmação. Quando ele diz "pode executar", executar direto.
- Cada entrega é uma versão nova numerada (`UBS_TS_vNN.html`), testada antes de entregar.
- Atualizar `claude/pendencias-colinha-ubs.md` ao fim de cada versão.

**Privacidade**
- Nenhum dado de paciente salvo, enviado ou guardado no projeto. Não guardar laudos com nome de paciente.

**Escopo**
- Pré-natal e puericultura ficam fora da ferramenta (guardados em ideias-futuras-ubs.md).
- Atestados: só os de texto livre (aptidão física e piscina). Afastamento e comparecimento foram removidos porque o e-SUS já tem. Sem cabeçalho, data, validade, "assinatura e carimbo" (o e-SUS/CEC gera).
- Layout: manter a estrutura da v13 (protótipos de três colunas foram rejeitados em 16/12/2026).

**Texto gerado**
- Nenhum travessão "—". Usar ponto, vírgula ou dois-pontos. "–" só em faixa numérica (20–40 mg).
- S sempre numerado, uma queixa por linha: "1. Problema: sintomas…". Problemas primeiro (mesma numeração da A e do P), demandas comuns depois.
- A e P numerados só com 2 ou mais problemas.
- Pactuação na última linha do P. "Explico o quadro clínico… aceita" só em queixa clínica e exame alterado. Demanda administrativa: "Paciente ciente e de acordo com as orientações".
- CID: nunca no S; na mesma linha na A; em linha separada no fim das justificativas.
- Exames trazidos (imagem e laboratório) entram no O, uma linha por área. Data dd/mm/aa.
- Sem sexo marcado, o texto sai no masculino.
- Pedido de exames: nada vem marcado; só entra o que for clicado.
- Justificativa de exames: "Paciente com X. Solicito exames para Y." e CID na linha de baixo.
- Unidade colada ao número quando é porcentagem ("8,2%").
- Modelo que esquecer a opção de um chip com `{a|b}` não deixa a escolha aberta no texto (o trecho some).

## 6. Decisões tomadas e motivos

| Data | Decisão | Motivo |
|---|---|---|
| 16/12 | Manter layout da v13 | Usuário já adaptado; três colunas ficou confuso |
| 18/12 | S numerado por problema | Mesma lógica da A e do P, facilita leitura no prontuário |
| 18/12 | Pactuação diferente para demanda administrativa | "Explico o quadro clínico" não faz sentido em renovação de receita ou atestado |
| 21/12 | Atalhos Alt+1 S, Alt+2 O, Alt+3 A, Alt+4 P, Alt+5 tudo, em qualquer página, com selo na caixa | Copiar para o CEC sem mouse, igual ao arquivo do PS |
| 22/12 | Risco CV: PREVENT para decisão, ERG/Framingham ao lado | PREVENT é a recomendação da SBC 2025; ERG ainda é pedido em protocolos e LME |
| 22/12 | Metas SBC 2025 (LDL / não-HDL): baixo < 115/145, intermediário < 100/130, alto < 70/100, muito alto < 50/80, extremo < 40/70 | Diretriz vigente |
| 22/12 | Rastreio: mamografia 50–74 a cada 2 anos (40–49 sob demanda após orientar); colo: DNA-HPV 25–64 a cada 5 anos se negativo, citopatológico onde ainda não implantado | Diretrizes MS conferidas em 22/12/2026 |
| 23/12 | Queixas em abas, uma por vez, sincronizadas com o "Problema ativo" da A/P; campo ✏️ livre por queixa; linha editada à mão fica no lugar com "↺ Voltar ao automático" | O usuário não sabia em qual queixa clicava e o clique alterava o que ele tinha digitado |
| 23/12 | 🧩 Montador único de justificativa em Exames e Encaminhar | Montar justificativa juntando CID, dados e o que já foi feito na APS |
| 23/12 | Filtro global sem travessão (texto_limpo.js) | Pedido do usuário; garante que nenhum caminho do código gere "—" |
| v20 | Leitor de laudo só para PDF com texto | Sem OCR para manter offline e leve |

## 7. Estado atual (v22)

- Todas as funções testadas e passando: problemas numerados, Exames, Novo paciente, fichas/interações/TFG, condutas por problema, risco CV e LME, abas de queixa, linha editada à mão, montador de justificativa, leitor de laudo.
- Teste de estresse: 6.049 cliques em todos os chips e nos 25 modelos, 0 erros de JS. Os 3 defeitos de texto encontrados (modelos rinite, dislipidemia, obesidade) foram corrigidos.
- Sem travessão em nenhuma página nem nas cópias.

### Histórico curto
- v14: barra lateral, Novo paciente global, SOAP orientado por problemas.
- v15: Avaliador Mulher/Gineco e Reumato; fichas lote 1 (30); interações; ajuste renal.
- v16: S numerado; fichas lote 2 (total 58).
- v17: revisão dos textos; 🎯 condutas por problema.
- v18: atalhos Alt+1..5.
- v19: 🫀 risco CV; 14 modelos novos (total 26); atestados enxutos.
- v20: 📎 importar laudo (feito em outra conversa).
- v21: abas por queixa; montador de justificativa; contadores zeram ao limpar.
- v22: sem travessão; teste de estresse; proteção contra escolha aberta.

## 8. Pendências

**Revisão clínica do usuário (o teste confere a forma do texto, não a conduta)**
- Conteúdo das 58 fichas e regras de interação (fichas_data.js).
- Condutas por problema (CONDUTAS_PROB), doses e antibióticos.
- Textos dos 14 modelos da v19.

**Aguardando material do usuário**
- Códigos SIGTAP dos exames ao lado do nome, para achar mais rápido no CEC. Falta uma captura da busca de exames do CEC.
- Protocolos municipais de encaminhamento e de solicitação de exames.

**Guardado para depois**
- Próximos lotes de fichas: saúde mental, tireoide, respiratório, analgésicos/AINE, antibióticos comuns, anticoncepcionais.
- Recolher grupos menos usados de cada queixa em "Mais detalhes".
- Problemas vindos do O (achado sem queixa correspondente).
- Resultado de anticoncepção/TH também na página Saúde da Mulher.
- Trocar o problema de um chip já marcado sem desmarcar.
- Salvar modelos próprios no navegador (sem dado de paciente).
- Publicação: Cloudflare Pages + Cloudflare Access (login por código no e-mail, grátis até 50 usuários).

## 9. Problemas conhecidos e cuidados

- PDF escaneado não é lido no 📎 (sem OCR).
- Os cortes fixos do Avaliador podem divergir dos valores de referência do laudo (ex.: T4 livre, ureia). A avaliar.
- O chip "Joelho" (e outros com lateralidade) abre janela de escolha: comportamento esperado, lembrar disso nos testes automáticos.
- `build_soap.py` depende de faixas de linhas de `/home/claude/ubs7/soap.html`. Mexer nesse arquivo desloca as faixas e quebra o build. Preferir editar os JS separados.
- `avaliador.html` de origem não pode conter as injeções do build (texto_limpo, risco_cv, atalhos), senão elas duplicam.
- O arquivo final tem ~2,4 MB, quase tudo do pdf.js no Avaliador.
- Os scripts de teste ficavam em `/tmp` e não acompanham este pacote. Se precisar, recriar o teste de estresse: abrir o hub no Playwright, clicar cada chip de cada aba preenchendo as janelas, aplicar cada modelo, e procurar no texto: `___`, `{`, `undefined`, `NaN`, espaço duplo, pontuação dupla, palavra repetida, "—", minúscula depois de ponto.
