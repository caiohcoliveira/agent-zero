# Progresso / checkpoint

Arquivo de retomada. Cada etapa concluída é commitada e enviada para a branch `claude/mastercard-analytics-video-4cof1t` (PR #1). Se a conexão cair, retome a partir do primeiro item não marcado.

## v1 (concluída)

- [x] Storyline v1 + validação (multiagente; produtos do issuer)
- [x] HTML v1 (`d5fa1df`) + README + checkpoint

## v2 — ajustes da revisão (ver "O que mudou" no `STORYLINE.md`)

- [x] **E1. Storyline v2 + este plano**
- [x] **E2. Sistema visual retrô-moderno / colagem:**
  - papel, contornos, sombras chapadas, meio-tom, stickers, fita;
  - camada futurista (neon, grid, scanlines);
  - aplicado aos componentes.
- [x] **E3. Config v2:**
  - voz desligada por padrão;
  - nova ordem dos casos e novos tempos;
  - nova narração;
  - trilha por cena;
  - hook com os 5 desafios.
- [x] **E4. Easter eggs no ALS e nos embeddings:** atualização do ALS, cosseno, gradiente descendente, InfoNCE.
- [x] **E5. Lights-off:** sem agentes, com easter eggs e mergulho no nó Insights.
- [x] **E6. Insights em escala:**
  - destinos (report, dashboard, qualquer processo);
  - transformers + GPU + vários modelos + perímetro "o dado nunca sai".
- [x] **E7. Cena "Possibilidades":** 3 ondas de modelos → ∞.
- [x] **E8. Clímax** (fórmulas, Otimização, Transformers) **+ fechamento split-flap** (Welcome to…).
- [x] **E9. QA completo + README atualizado.**

**v2 concluída** (`20e1d96`). O roteiro da v2 está no histórico desse commit.

## v3 — reestruturação em 7 tópicos (ver `STORYLINE.md`)

- [x] **S1. Storyline v3 + v3.1:**
  - sessão de 20 min (~9 min de vídeo + 11 min de fala);
  - 4 paradas em loop com cartazes de retomada;
  - temas musicais A e B.

  **Aguardando validação do usuário (estrutura e músicas).**
- [x] **S1b. Dados (v3.2):**
  - bloco JSON `pa-data` no topo do HTML, lido por `src/01-data.js` (acessos seguros e formatação pt-BR);
  - `data/presentation.json` no Git, com os números mascarados.
- [x] **S1c. Respostas (v3.3):**
  - duração por play: abertura ~15s, 2:00, ~2:30, ~1:00;
  - padrões assumidos e campos para completar no JSON (Prática, Lights-off, `other_tracks`).

  Ver "Decisões desta rodada (v3.3)" no `STORYLINE.md`. **Sem perguntas em aberto.**
- [x] **S2. Linha do tempo v3 + músicas:**
  - `src/01-config.js` com 4 plays, 13 cenas casadas aos compassos e 5 paradas;
  - `tools/music.py` gera `src/07-beats.js` (batidas, compassos, envelopes, picos, seções);
  - `src/08-music.js` toca as faixas em sincronia e expõe `BEAT`/`BT` para os visuais;
  - `tools/build.py` embute as músicas (MP3 em `musica/`, fora do Git; sem a pasta, reaproveita as do HTML atual).
- [x] **S3. Player em modo apresentação** (`src/90-player.js`):
  - pré-show, paradas em loop com itens, embarque e setas ignoradas durante o vídeo;
  - teclas 1–7, P, Home/End e barra com estações e paradas;
  - cenas antigas da v2 movidas para `src/legacy/` (referência; fora do build).
- [x] **S4. Camada de batida + estilo + componentes** (`src/09-fx.js`, `src/10-ui.js`):
  - câmera, cores, RGB, linhas de foco e quadros invertidos guiados pela música;
  - traço de tinta fervendo, respingos, grafites e pinceladas;
  - split-flap, mapa, mini-mapa, letreiro de estação, plataforma e cartazes, régua e comprovante.
- [x] **S5. Abertura + Parada 0 + trecho 1** (`src/20-open.js`, `src/21-trecho1.js`): estações 01–03 e Parada 1.
- [x] **S6. Trecho 2** (`src/22-cases.js`, `src/23-scale.js`): 4 cases, estações 05 e 06 e Parada 2.
- [x] **S7. Trecho 3** (`src/24-final.js`): estação 07, clímax, letreiro final e encerramento.
- [x] **S8. QA completo + README:**
  - render de 0–350 s e de todas as paradas e itens, sem exceções e com o console limpo;
  - navegação testada: pré-show → abertura → Parada 0 (10 itens, ←) → embarque, setas ignoradas no vídeo, teclas 1–7, End;
  - corrigido um brilho que travava a abertura;
  - qualidade adaptativa para máquinas sem aceleração de vídeo.

**v3 concluída.** Próximo passo: revisão do usuário. Os materiais pendentes (Practice, Lights-off, demais tracks) entram pelo JSON.

## v4 — revisão do usuário (ver "O que mudou" no `STORYLINE.md`)

Ordem pensada para não haver retrabalho: primeiro o que muda os tempos (a música), depois o que todas as cenas usam, depois cada play, e por último os slides das paradas, que dependem das cenas prontas.

- [x] **E1. Música da estação 04 + linha do tempo:**
  - "Technology" remontada (`tools/edit_tech.py`), com calma → construção → drop por case;
  - cases de 53 a 62 s;
  - abertura de 10 s.
- [x] **E2. Fundações:**
  - batida contida, com picos por cena;
  - legendas de tela e cartões de conexão;
  - textos em português;
  - vagão, trem entre estações e painel "próxima estação".
- [x] **E3. Embarque + Parada 0 clicável.** O player trata clique, ponteiro e teclas nas paradas.
- [x] **E4. Estações 01–03:**
  - pergunta e conclusão na 01;
  - título do gráfico e cartão de conexão na 02;
  - projetos e ML preditivo/prescritivo na 03.
- [x] **E5. Os 4 cases reescritos + estações 05/06** (problema → dados → estratégia → como → solução no drop → impacto).
- [x] **E6. Estação 07, clímax e encerramento** com legendas.
- [x] **E7. Paradas clicáveis:**
  - zoom no cartaz;
  - miniaturas das cenas montadas;
  - popup que fecha.
- [x] **E8. QA:**
  - render de 0 a 461 s e de todas as paradas, sem exceções;
  - testes de clique (mapa, cartaz, miniatura, popup, Esc, setas) e de navegação;
  - README, STORYLINE e PROGRESS atualizados.

**v4 concluída.** Próximo passo: revisão do usuário.

## v5 — riqueza visual e ajustes dos cases (ver "O que mudou" no `STORYLINE.md`)

Ordem: primeiro a base que todas as cenas usam (pintura e luz), depois a personagem e a estação, depois o conteúdo.

- [x] **F1. Acabamento pintado, luz volumétrica, poeira e volume** (`src/12-paint.js`).
- [x] **F2. Personagem 2.5D, ratinho e pombo** (`src/13-people.js`).
- [x] **F3. Estação viva:** plataforma com eventos em paralelo nas paradas, na abertura e no pré-show.
- [x] **F4. Cases:**
  - respiro entre os cases;
  - matriz esparsa → ALS → cosseno nas cestas;
  - embeddings 3D na Manga;
  - analista no Lights-off;
  - Agentes sem restrição nem GPU.
- [x] **F5. Clímax por disciplinas** → "Analytics & Advanced Analytics".
- [x] **F6. QA:**
  - render de 0 a 461 s e de todas as paradas, sem exceções;
  - testes de navegação e de clique;
  - documentação atualizada.

**v5 concluída.** Próximo passo: revisão do usuário.

## v7 — experimento: "cada tela se explica sozinha" (branch `claude/mastercard-analytics-video-experimento`)

Base: roteiro criativo v7, com 4 escolhas da v5.4 mantidas:
- fraude híbrida;
- 8 disciplinas acumulando;
- letreiro WELCOME TO…;
- estação viva nas conversas.

A v5.4 continua intacta em `claude/mastercard-analytics-video-4cof1t`.

- [x] **E1. Base:**
  - música remontada para 9:11 (`tools/edit_music.py`) e batidas reanalisadas;
  - texto nítido depois da pintura (HUD) e roteiro de tela por cena (SAY);
  - linha laranja (LINE), câmera com paralaxe, diagramas nomeados (`src/14-v7.js`);
  - mini-mapa e painel de LED no canto direito.
- [x] **E2. Play 1, Conversa 0 e estações 01–03:**
  - embarque com o bilhete, missão e mapa com 3 capítulos;
  - ponte dos 4 serviços;
  - gráficos com eixo, unidade e base;
  - capabilities, preditivos × prescritivos.
- [x] **E3. Estação 04, os 4 cases, 05 e 06:**
  - explicação por etapa e base da comparação;
  - fraude híbrida;
  - ciclo dos agentes;
  - reuso;
  - pilares-viaduto com `contribution`.
- [x] **E4. Play 4 e conversas:**
  - cidade conectada, disciplinas acumulando, letreiro da v5.4;
  - cartazes legíveis com chamada e "A seguir…";
  - lupa com cenas em loop e catálogo de 20 modelos.
- [x] **E5. QA:**
  - medidor de leitura (`tools/read_check.js`): 72 telas, 0 curtas;
  - render de 0 a 551 s e de todas as conversas, sem exceções;
  - testes de navegação e de clique;
  - documentação reescrita para a v7.

**v7 concluída.**

### v7.1 — pedidos da revisão

- [x] **Músicas mais animadas** (`tools/remix.py`):
  - Technology com bateria, construções, drops com impacto, sidechain e graves;
  - funk e piano com graves, impactos e risers;
  - piano com percussão no clímax.
- [x] **Embarque:** o bilhete grande "DE dados → PARA valor" carimbado volta, como na v5.4, no lugar da linha de trem.
- [x] **QA e folhas de cenas:**
  - varredura sem erros e medidor de leitura (0 curtas);
  - folhas com as fotos de todas as cenas e conversas enviadas ao usuário.

### v7.2 — pedidos da revisão

- [x] **Sem personagem** (com soluções no lugar):
  - embarque com o bilhete sozinho;
  - um trem cruza a ponte da 01 e segue pela cidade da 07;
  - equipe da 05 em ícones planos;
  - fraude contada pela tela, pelo cursor e pelo interruptor, que desliga sozinho. Na festa, a cadeira vazia gira no foco de luz;
  - nenhum `PEOPLE.draw` no filme.
- [x] **Espaço 3D** (`SPACE` em `src/14-v7.js`):
  - campo de partículas com constelações, curva 3D em fita e objetos flutuando;
  - aplicado no mapa do embarque, 01, 02, 03, 04, cases, 05, 06, 07 e clímax;
  - gira com a câmera.
- [x] **Correções:**
  - entrada das conversas em "mergulho no escuro" (sem textos misturados; HUD com transformação/alfa de base);
  - faturamento sem a pincelada e sem o traço sobre os topos (agora um brilho);
  - ícones planos em "Onde aplicamos analytics";
  - embeddings sem moldura, com "um associado" sempre na tela;
  - fluxo da fraude sem rótulos encostando na tela;
  - "rodando sozinha" no lugar do contador de execuções;
  - painéis do clímax recuam na frase-chave.
- [x] **QA:**
  - varredura 0–551 s e conversas sem exceções;
  - medidor de leitura: 72 telas, 0 curtas;
  - navegação e clique ok;
  - folhas de fotos enviadas.

### v7.3 — dados mais anonimizados, aviso e entradas no tempo da música

- [x] **Prática em lorem ipsum:**
  - contribuições e entregas dos pilares;
  - também mascarados: fontes internas, motivos do Brasil, mecânicas de campanha, ferramentas do case Manga e "Mesa de Performance".
- [x] **Aviso de versão mockada:** fica no canto inferior esquerdo, vem de `presentation_context.disclaimer` e some com o campo vazio.
- [x] **Entradas no tempo da música** (`onBeat`, `beatsFrom` em `src/10-ui.js`):
  - **06:** um pilar por batida; grupos de cartões no começo do compasso e um cartão por batida;
  - **05:** nós no começo do compasso e um projeto por batida;
  - **07 e clímax:** painéis e disciplinas nas batidas;
  - **02 e 03:** barras e fachadas nas batidas;
  - a grade cobre a cena inteira, mesmo onde o detector parou.

### v7.4 — trilha da ElevenLabs

- [x] **Parte 1:** funk cinematográfico (versão 2) encaixado: drop em 105,897 s e viradas de estação no tempo forte.
- [x] **Parte 2:** depois do retorno do usuário ("o final muda o ritmo", "não pode mudar de sentido", "eletrônica demais para um evento"):
  - virou uma peça contínua;
  - clímax na IA, 05/06 voltam ao groove de abertura da peça.
- [x] **Parte 3:** final orquestral, opção A sem o coro (Demucs `htdemucs_ft`), com letreiro no acento de 59,81 s.
- [x] **Pipeline:**
  - `tools/eleven_fit.py` encaixa; `tools/music.py` usa a grade exata (`GRID`);
  - `tools/build.py` prefere `musica/parteN.mp3`;
  - o volume é o mesmo da trilha anterior.
- [x] **QA:**
  - varredura 0–551 s sem exceções;
  - medidor de leitura: 72 telas, 0 curtas;
  - navegação, clique e console limpos.

Próximo passo: o usuário compara com a v5.4 e decide qual linha seguir.

## Como retomar numa nova sessão

1. Faça checkout da branch: `claude/mastercard-analytics-video-experimento` (v7) ou `claude/mastercard-analytics-video-4cof1t` (v5.4).
2. Leia este arquivo, o `README.md` da pasta do projeto (arquitetura e contrato de tela) e o `STORYLINE.md`.
3. Continue a partir do primeiro item não marcado. Os parâmetros ficam em `src/01-config.js`; o kit de tela, em `src/14-v7.js`.
4. Rode `./build.sh`, depois `node tools/read_check.js`, e verifique o render da duração inteira sem exceções.
   - Os MP3 não estão no Git (`musica/`). Se não estiverem na máquina, peça os arquivos ao usuário ou extraia-os do HTML publicado.
   - As remontagens saem de `tools/edit_music.py`.
5. Faça commit e push, e marque o item aqui.

### v7.5 — drops naturais

- [x] **Parte 2:** depois do retorno do usuário ("várias vezes esse tipo de interferência"), refeita sem filtros.
  - Nova peça com dinâmica própria: introdução leve, quebra e volta da banda.
  - Montada só com trechos dela (`PARTE2_MAPA`): antes de cada solução, um trecho leve e a banda voltando.
  - Emendas em começo de compasso, sem cliques; trechos contíguos não têm emenda.
- [x] **Parte 3:** "sem fazer o DJ".
  - A opção A toca inteira: original até o coro e, depois, a versão sem coro.
  - Sem cortes, repetições ou cauda; o letreiro acende no acento de 59,97 s.
- [x] **Parte 1:** mantida (a quebra "rádio" antes da parte B funcionou).
- [x] **QA:**
  - varredura sem exceções;
  - medidor de leitura: 72 telas, 0 curtas;
  - navegação, clique e console limpos.

### v7.6 — parte 2 tocada inteira

- [x] **Parte 2:** depois do retorno do usuário ("evite ao máximo as edições artificiais"), a versão B toca inteira, do jeito que foi composta.
  - Sem cortes, repetições, filtros ou silêncios; só o nível (master) e 0,3 s de fade na cauda do acorde final.
  - A tentativa de gerar a parte em 5 trechos com os drops no lugar parou: os créditos da conta acabaram no meio da geração (voltaram 3 de 14 versões), e a versão do case 1 que voltou pôs o drop em 17 s, não em 47 s.
  - A grade (108 BPM, fase 0,01 s) e as seções do arquivo de batidas (17,8 · 195,6 · 240 s) saem da própria peça.
  - O interruptor da automação ficou só com o clique (sem os batimentos do antigo silêncio).
  - `tools/eleven_fit.py`: sem o `PARTE2_MAPA` e sem as funções que ficaram sem uso.
- [x] **Partes 1 e 3:** mantidas.
- [x] **QA:**
  - varredura sem exceções;
  - medidor de leitura: 72 telas, 0 curtas;
  - navegação, clique e console limpos.

### v7.7 — parte 2 com a opção A e parte 3 terminando junto com o vídeo

- [x] **Parte 2:** a opção A, como o usuário pediu, sem nada artificial na música.
  - As 5 versões por trecho tocam como foram compostas (`PARTE2_A` em `tools/eleven_fit.py`). A prévia antiga tinha abafamentos, filtros, pausas inseridas, riser e impacto, compassos repetidos e cortes secos; nada disso ficou.
  - Na música, só o deslocamento de cada versão inteira e o nível por versão. A versão do case 1 termina tocando e some no último compasso.
  - O filme foi reajustado à música:
    - case 1 com 53 s, com a solução no bloco novo da versão;
    - case 2 igual, com a subida na solução;
    - automação com 58 s: o interruptor na pausa composta (36,67) e o neon no drop (37,78);
    - IA com 56 s: a cena começa com o crescendo, o maior drop cai na escala (35,56), e as animações de AVALIAR e QUALIDADE ficaram ~20% mais rápidas;
    - 06: a conclusão no acorde final.
  - Parte 2: 4:42 (antes 5:04).
- [x] **Parte 3:** a música continua inteira; o filme se ajusta a ela.
  - Clímax com 26,4 s: as disciplinas em duas frases da orquestra e a frase-chave no grande prato (48,0 s).
  - Letreiro com 18,6 s: acende no prato da cadência final (67,2 s), e o vídeo termina com a cauda do acorde (71,4 s). Antes ficavam ~3 s de silêncio no fim.
- [x] **QA:**
  - varredura 0–528 s sem exceções;
  - medidor de leitura: 74 telas, 0 curtas;
  - navegação, clique e console limpos;
  - folhas de fotos das cenas reajustadas conferidas;
  - emendas da parte 2 sem cliques e sem silêncio no meio.

### v7.8 — tempos da música e correções visuais

- [x] **Disciplinas (clímax):** entram nos tempos fortes da parte 3, sem mudar a música.
  - Antes, as duas primeiras caíam no crescendo de entrada da orquestra, que não tem ataque.
  - Agora a fileira de cima entra uma por compasso a partir do compasso em que a batida começa (30,0 s), e a de baixo acelera, uma a cada 2 tempos.
  - A frase-chave entra no grande ataque (46,77 s, 1º tempo); antes caía 2 tempos depois, no prato sustentado.
- [x] **Pilares (06):** um cartão a cada 2 tempos (1º e 3º tempos do compasso), os 5 no mesmo ritmo; antes o 5º vinha depois de uma pausa.
- [x] **Principalidade:** o rótulo de um cartão de trás ("outro banco") é recortado pelos cartões da frente; antes aparecia por cima deles.
- [x] **Relatórios automatizados:** a caixa ANTES/DEPOIS mede as etiquetas e cresce para caber "montar o relatório".
- [x] **Para onde a linha segue (07):** o ponto que acompanhava a câmera e parecia preso virou um trem de dois vagões, que puxa a linha laranja pela cidade e freia na estação "?".
- [x] **QA:**
  - varredura sem exceções;
  - medidor de leitura: 77 telas, 0 curtas;
  - navegação, clique e console limpos;
  - folhas de fotos dos pontos corrigidos conferidas.

### v7.9 — ajustes de texto, dashboard real e trens

- [x] **Ponte (01):** "Implementação" virou "Execução" nos vãos, na lista dos 4 serviços, na descrição da estação e no cartaz da Conversa 1. A abertura ("negócio, analytics e implementação") ficou como estava.
- [x] **Relatórios automatizados:** no RESULTADO, um popup sai do monitor com o dashboard enviado ao board e volta para ele no fim.
  - A imagem é o arquivo `dashboard-fraude.png`, ao lado do HTML (campo `dashboard_image` do case "Lights-off"). No Git ela é ilustrativa; na cópia local, basta trocar o arquivo pelo real com o mesmo nome (v7.9.1: arquivo de imagem em vez de embutido no HTML, para a troca ser simples).
  - SOLUÇÃO, RESULTADO e PRÓXIMO PASSO foram redistribuídos para o popup ter ~5 s.
- [x] **Para onde a linha segue (07):** "Automatizar rotinas" vem antes de "Eficiência operacional · e ganho de escala" (que substituiu "Reutilizar ativos"); a grade que cresce virou a arte do ganho de escala.
- [x] **Trens:** o mesmo trem de dois vagões (`sideTrain`) atravessa a ponte e para do lado dos dados, e passa como monotrilho em cima do viaduto dos pilares.
- [x] **QA:**
  - varredura sem exceções;
  - medidor de leitura: 77 telas, 0 curtas;
  - navegação, clique e console limpos;
  - fotos dos trens, do popup (com o arquivo ilustrativo, com outra imagem no lugar e sem arquivo) e da 07 conferidas.

### v7.10 — perguntas da ponte e a recomendação passo a passo

- [x] **Ponte (01):** as perguntas dos cartões viraram "Como recomendar melhor?", "Como medir principalidade?" e "Como ganhar eficiência?" (uma para cada case), em até duas linhas.
- [x] **Cestas de produtos (case 1):** volta a explicação da recomendação da v5 (`src/legacy/13-scene-als.js`, na branch da v5.4), sem mudar nenhum tempo do case.
  - **DADOS:**
    - a matriz clientes × produtos (SKU), esparsa, com ícones;
    - as compras do histórico acendem;
    - a linha de um cliente e a coluna de um produto mostram o que é cada eixo;
    - nas células vazias aparecem "?": sem compra, o sinal é desconhecido;
    - as fichas com os números do histórico ficam ao lado.
  - **COMO FIZEMOS:**
    - R ≈ U · Vᵀ, com os fatores latentes;
    - o BM25 tira peso dos dois produtos mais comprados;
    - o ALS alterna "fixa V → resolve U" e "fixa U → resolve V", com a fórmula e o erro caindo até convergir;
    - resolvida, a matriz inicial volta completa ("lacunas → propensões").
  - **SOLUÇÃO:** no drop, as estrelas das recomendações; em seguida, as cestas e os públicos (entram ~1,6 s depois).
  - Saíram os recibos, a matriz anterior e a similaridade de cosseno.
- [x] **QA:**
  - varredura sem exceções;
  - medidor de leitura: 77 telas, 0 curtas;
  - navegação, clique e console limpos;
  - fotos de cada passo conferidas.

### v7.11 — clusters 3D, agentes e clímax da v5; estação futurista, trem bala e telas mais sóbrias

- [x] **Principalidade (case 2):** os clusters 3D da v5 (`src/legacy/14-scene-embed.js`) no COMO FIZEMOS, nos mesmos tempos:
  - produtos soltos → UMAP (eixos dim 1/2/3 … dim 128) → K-Means com as 4 famílias;
  - "proximidade = afinidade", cos θ alto (CDB e LCI) e baixo (Cashback e Consignado), d_cos;
  - um associado percorre a trilha até o núcleo de principalidade.
- [x] **Agentes de IA (case 4):** GERAR e AVALIAR E CORRIGIR com a animação da v5 (`src/legacy/12-scene-insights.js`):
  - geradores leem o relatório e os painéis e escrevem;
  - o Validador reprova (✕ e o motivo) e os rascunhos voltam pela seta "refazer";
  - saem as versões 2 e o Validador aprova;
  - o Embalador fecha o título, que entra no DESTAQUE do relatório e como faixa no painel;
  - no canto inferior esquerdo fica a pilha de painéis gerados pela automação (a imagem `dashboard_image`, com o contador).
- [x] **Clímax:** 5 cases (Mesa de performance, Prevenção a fraude, Segmentação / Recomendação, Forecast, Pricing / dimensionamento):
  - entram um por compasso e viram 2 tempos depois (frente: case e método; verso: técnicas);
  - a frase-chave segue no grande ataque.
- [x] **Estação das conversas:**
  - futurista, arejada e verde, ao ar livre (cobertura de nervuras brancas e vidro, cidade clara, jardins, árvores, painéis brancos);
  - um trem bala passa ao longe;
  - saíram ratinho, pombo, goteira, luz piscando, papéis voando e grafites.
- [x] **Trem bala:** dois vagões com nariz aerodinâmico em todas as cenas com trem.
- [x] **Telas com gráfico minimalistas:**
  - sem fachos de luz, poeira, partículas, objetos flutuando, fitas 3D, grade neon, rastros e prédios;
  - a cidade só aparece onde o trem passa;
  - barras chapadas e números-manchete sem respingo.
- [x] **Tempos e música:** nenhum tempo de cena mudou; as músicas embutidas são idênticas às da v7.10.
- [x] **QA:**
  - varredura sem exceções (528,14 s);
  - medidor de leitura: 79 telas, 0 curtas;
  - navegação, clique e console limpos;
  - fotos de cada cena, das paradas e dos trens conferidas.

### v7.12 — textos, sem tinta, o eixo da v5 no clímax e ajustes de layout

- [x] **Textos:**
  - saem o "PRÓXIMA PARADA" do letreiro final e o aviso de LED antes das conversas;
  - "Linha Performance Analytics" vira "Performance Analytics" no bilhete, no pré-show e no painel da estação;
  - a frase final vira "Tudo se resume a *Analytics*.".
- [x] **Sem tinta:**
  - os títulos em pincelada viraram faixas lisas;
  - saíram os respingos do letreiro;
  - saiu a textura de pinceladas sobre o quadro (`motion.strokes` = 0; a gradação e o brilho ficam);
  - a coroa da carteira é uma forma limpa.
- [x] **Clímax:** volta o eixo da v5 (`src/legacy/17-scenes-end.js`), escolhido para o grande ataque, junto da frase:
  - 12 técnicas do mais simples ao mais complexo;
  - uma varredura acende cada técnica até o último tempo forte (25,17 s);
  - a música não muda.
- [x] **Relatórios automatizados:** a imagem do dashboard sai do centro.
  - Os painéis saem do monitor e se empilham no canto inferior esquerdo, com o contador.
  - O ANTES × DEPOIS fica compacto, ao lado.
  - A tela não escurece, e o equalizador saiu.
- [x] **Case de IA:** volta o dashboard desenhado da v5 (a imagem fica no case de relatórios).
- [x] **07:** as outras linhas correm alinhadas, paralelas à linha laranja, e sobem a 45° até a estação; o painel 07 do encerramento fica reto.
- [x] **05:** o leque de linhas sai da borda direita do ativo reutilizável, sem passar por cima do ícone.
- [x] **QA:**
  - varredura sem exceções (528,14 s);
  - medidor de leitura: 79 telas, 0 curtas;
  - navegação, clique e console limpos;
  - músicas idênticas às da v7.11.

### v7.13 — estação 02 com receita, projetos e capacidade; HTML pronto para a troca de dados

- [x] **Estação 02:** "faturamento" vira "receita"; as duas telas do Brasil saem.
  - **Projetos:** o número de 2026, a receita por tipo de projeto (só a track × com outras tracks), a % de projetos com outras tracks e a receita por modelo de entrega.
  - **Capacidade:** pessoas por nível (internas e contractors), o total e onde está a maior parte do time.
  - Os dados vêm das chaves novas da seção 2. No JSON público, os valores são fictícios.
- [x] **Clímax:** os cabeçalhos dos 5 cards têm a mesma altura (nome, método, divisória e lista alinhados).
- [x] **Letreiro final:** a borda acompanha o letreiro (sem o espaço do antigo cabeçalho).
- [x] **Pronto para a troca de dados:**
  - LEIA-ME no topo do HTML, logo acima do JSON (passos, regras e o mapa "campo → tela");
  - cases achados pela posição quando o nome muda;
  - imagem do dashboard com nome padrão;
  - nomes longos de pilares encolhem para caber;
  - `tools/build.py` aceita um arquivo de saída.
- [x] **Teste com o JSON novo colado na conversa:** montado fora do repositório.
  - Varredura sem exceções.
  - A estação 02 mostra a receita, os projetos, a parceria com outras tracks e o time com os valores desse JSON (que não vai para o Git).
  - Os cases são achados pela posição.
- [x] **QA:**
  - varredura sem exceções (528,14 s);
  - medidor de leitura: 81 telas, 0 curtas;
  - navegação, clique e console limpos;
  - músicas idênticas.

### v7.14 — "Nossa atuação", projetos com a frente em destaque, time sem contractors, "Para onde vamos"

- [x] **Mapa (abertura e Conversa 0):** o capítulo 1 virou "Nossa atuação". A etiqueta "Cases e resultados" subiu para o espaço livre entre as duas fileiras. O capítulo 3 diz "ESTAÇÃO 07" (singular).
- [x] **Projetos 2026 (estação 02):** o gráfico fica à esquerda e os dados à direita (número de projetos, rosca da parceria, receita por modelo de entrega).
  - **Frente em destaque:** a barra da frente ganha um contorno branco e um cartão diz quanto ela trouxe: "~US$ X em receita de *Tipo* em 2026 (*Y%* do total)".
  - A frente vem do campo opcional `business_scale_AAAA.highlight_project_type`; sem ele, vale a de maior receita. O valor é a participação × `revenue_usd_millions_approx`.
- [x] **Capacidade (estação 02):** só as posições internas (sem contractors). As barras, o total ("N pessoas hoje · em posições internas") e a frase usam os mesmos números.
- [x] **Estação 07:** o título virou "Para onde *vamos*" (e o teaser do mapa, "para onde vamos"). Saíram as linhas coloridas que subiam em curva até a linha laranja.
- [x] **Prática (06):** a conclusão virou "Ao mesmo tempo que traz *governança*, a prática permite a *evolução das técnicas* e da *jornada analytics*."
  - É a única conclusão em 2 linhas. O painel agora cresce para cima, com a base no mesmo lugar das conclusões de 1 linha, e não encosta no aviso do canto. As conclusões de 1 linha ficaram idênticas.
- [x] **LEIA-ME e README:** o campo da frente em destaque e a regra "só posições internas" entraram no mapa "campo → tela".
- [x] **QA:**
  - varredura sem exceções (528,14 s);
  - medidor de leitura: 82 telas, 0 curtas;
  - navegação, clique e console limpos;
  - músicas idênticas;
  - durações das cenas e batidas sem mudança.

### v7.15 — os métodos e as técnicas na estação 03, sem o clímax, parte 3 com 11 compassos a menos

- [x] **Estação 03:** "Modelos *preditivos*: métodos e técnicas" e "Modelos *prescritivos*: métodos e técnicas" no lugar de "antecipam resultados" e "ajudam a escolher ações".
  - 3 cards preditivos (supervisionado, não supervisionado, séries temporais) e 2 prescritivos (otimização, teste A/B), com o desenho do método (veio do antigo clímax), um exemplo e as técnicas.
  - Os cards entram a cada 2 tempos, dentro das mesmas janelas de antes. A estação manteve a duração e a música da parte 1 não mudou.
  - Os textos ficam em `text.methods` (`group` pred/presc). O cartaz 03 da Conversa 1 mostra uma linha por método com a técnica que o representa (`key`).
- [x] **Sem o clímax "Por trás de tudo":** o play 4 virou 07 + letreiro.
  - O slide do clímax saiu do resumo da 07.
- [x] **Parte 3 com 11 compassos a menos (1:11 → 0:45):** o corte da prévia A, aprovado pelo usuário.
  - O piano segue até 22,773 s e emenda, no tempo forte, na volta da orquestra (49,173 s da versão inteira), com 80 ms de transição. Mesmo tom dos dois lados, sem filtros.
  - O corte está em `tools/eleven_fit.py` (`CUT3`), depois da masterização. O resultado bate com a prévia (correlação 0,999).
  - A grade de batidas da parte 3 foi refeita com `tools/music.py`; as das partes 1 e 2 ficaram idênticas.
  - A estação "?" da 07 aparece com a volta da orquestra.
- [x] **Letreiro:** "Tudo se resume a *Analytics*." acende no prato da cadência final, entre o símbolo e o letreiro; o "Obrigado" entra 2 tempos depois.
- [x] **Vídeo:** 8:22 (501,74 s); eram 8:48.
- [x] **QA:**
  - varredura sem exceções (501,74 s);
  - medidor de leitura: 76 telas, 0 curtas (os cards prescritivos entram 1 tempo depois do título, para a leitura não somar);
  - navegação, clique e console limpos; as três faixas carregam;
  - músicas das partes 1 e 2 idênticas; parte 3 = a prévia A aprovada.

### v7.16 — música de fundo nas conversas, em loop

- [x] **Música das conversas (ElevenLabs):** uma balada pop original com violino no lugar da voz (piano, cordas, violão e batida suave), em 4 gerações de 2:30 no fluxo "A Linha · Música das conversas".
  - O pedido era uma versão instrumental de uma música existente. Isso não foi feito: a melodia é protegida e a ElevenLabs não gera a partir de nomes de músicas. A geração descreve só o clima.
  - A geração escolhida é a 4: a de dinâmica mais estável (LRA 2,8 LU) e com o trecho de repetição mais longo.
- [x] **Loop sem fim** na Conversa 0 (mapa da linha) e nas duas baldeações (`CONFIG.audio.pause.stops`).
  - A introdução toca uma vez. Depois o trecho de 30,809 s a 138,777 s (192 tempos, as duas pontas na mesma posição da frase) se repete com 0,3 s de transição linear.
  - O nível fica a ±1 dB da música seguindo, e o laço não depende do atraso do decodificador de MP3.
  - Entra em fade de 2,5 s quando a parada abre e sai em fade de 1,5 s quando o vídeo segue. Continua tocando entre os itens da parada.
  - Fica cerca de 10 dB abaixo do filme (`gain` 0,4), e M silencia. O pré-show e o encerramento seguem sem música: o navegador só libera som depois do primeiro clique, e o encerramento não estava na lista.
  - `tools/pausa.py` escolhe o trecho e instala a geração em `musica/pausa.mp3` (fora do Git). O build embute a faixa como `music-pausa`.
- [x] **QA:**
  - no navegador: entrada, voltas (testadas com um laço curto), saída em fade, M e encerramento sem música, com o console limpo;
  - simulação da emenda: o nível fica a ±1 dB e nenhum ataque novo aparece na transição;
  - as músicas do filme ficam idênticas.

### v7.17 — a música escolhida pelo usuário na abertura, nas conversas e no encerramento

- [x] **A música das conversas é a trilha da abertura** (a parte zero): toca no nível do filme, sem a trilha sintetizada nem os pulsos de 120 BPM.
  - Segue **sem recomeçar** para a Conversa 0 e desce para o fundo em 2 s.
  - Nas duas baldeações e no **encerramento** (depois do letreiro) entra do começo em fade.
  - Sempre em loop sem fim até alguém apertar uma tecla. P (pausa) também para a música da abertura.
- [x] **Música do usuário:** o MP4 enviado (só áudio, AAC, 2:45, −10,5 LUFS) virou `musica/pausa-usuario.mp3`, com o loop da música inteira.
  - O fim tem um fade curto e o começo, 0,5 s de silêncio, então a volta soa como "repetir".
  - Volumes: 0,67 na abertura e 0,22 nas paradas.
  - Fica **só nas cópias locais** (`PA_PAUSA`): o repositório é público. O HTML do Git mantém a música da ElevenLabs no lugar.
- [x] **Ferramentas:** `tools/pausa.py` lê qualquer formato do ffmpeg e tem a opção `--inteira`. Grava o laço e os volumes num JSON ao lado da faixa, e o build leva esses valores no bloco `music-pausa`.
- [x] **QA no navegador** (a cópia local e a do Git):
  - abertura no nível do filme, com a trilha sintetizada muda;
  - na Conversa 0, a mesma volta (sem recomeçar) e o volume descendo;
  - na estação 01, o fade de saída;
  - no encerramento e na Conversa 2, a música em loop;
  - console limpo.- [x] **A pedido do usuário, a música dele vale para todas as versões de apresentação, e a da ElevenLabs sai da versão pública.**
  - O HTML do Git sai sem música das conversas (abertura sintetizada, paradas em silêncio). A gravação é de terceiros e o repositório é público.
  - O build só embute a música das conversas quando ela é pedida (`PA_PAUSA` ou `musica/pausa.mp3`) e nunca reaproveita a do HTML anterior. Assim ela não entra no HTML do Git por acidente.
  - Testado: no HTML do Git, a abertura toca a trilha sintetizada, as paradas ficam sem música e o console fica limpo; nas cópias de apresentação, a música do usuário segue da abertura para a Conversa 0 e repete no encerramento.

### v7.18 — o primeiro drop da música na abertura das portas do trem

- [x] **A abertura começa a música no ponto certo:** o primeiro drop cai exatamente quando as portas do trem abrem (6,0 s, `musicSync` da abertura).
  - Na música do usuário, o drop é o ataque depois da pausa da música (34,85 s), então a abertura começa a música em 28,85 s.
  - Conferido no navegador: no relógio de áudio das faixas do filme, o drop passa pelo tempo 6,000 do vídeo.
- [x] **Pulsos da abertura na grade da música:** antes do drop, só respiração; do drop em diante, pulsos a 112 BPM, ancorados no próprio drop. O 1º tempo forte cai em 6,05 s, com a intensidade cheia da abertura das portas.
- [x] **`tools/pausa.py`:** acha o primeiro drop (a maior subida de nível depois de um trecho baixo) e a grade de tempos a partir dele; `--drop SEGUNDOS` fixa à mão (aqui, 34,85 s, o ataque medido em passos de 5 ms). O build leva `data-drop`, `data-beat0` e `data-beat`.
- [x] A emenda com a Conversa 0, os loops e o encerramento continuam iguais (testados no navegador, console limpo).

### v7.19 — o base64 sai do HTML: HTML + sources.js na mesma pasta

- [x] **HTML editável:** o `performance-analytics.html` fica só com o guia, o JSON de dados, os estilos e a programação das animações (≈ 0,5 MB, sem base64; a linha mais longa tem cerca de 600 caracteres). É o arquivo que outra IA ou uma pessoa edita.
- [x] **`sources.js`** (mesma pasta): `BEATS` (as grades de batida e os envelopes de `src/07-beats.js`) e `PA_MUSIC` (as músicas em MP3/base64, com o laço, os volumes e o drop da música das conversas em `attrs`).
  - O HTML carrega o arquivo com `<script src="sources.js">`, o que funciona em arquivo local (file://).
  - O código lê as músicas por `MUSIC_SRC(id)` no lugar dos antigos blocos `<script id="music-…">`.
- [x] **Sem o `sources.js`:** o vídeo roda em silêncio, com a grade sintetizada, e mostra um aviso no topo ("Falta o arquivo sources.js…"). Testado sem exceções.
- [x] **Imagem do dashboard:** continua um arquivo à parte, na mesma pasta (campo `dashboard_image`; .png ou .jpg).
- [x] **Build:** `tools/build.py` gera o HTML e o `sources.js` juntos. Sem a pasta `musica/`, reaproveita as músicas do `sources.js` anterior, menos a música das conversas.
- [x] **Conjunto de apresentação:** as duas versões (dados mockados e mascarados) ficam na mesma pasta e usam o mesmo `sources.js`, com a música do usuário.
- [x] **QA:**
  - o drop continua caindo nas portas (6,000 s);
  - a emenda com a Conversa 0, os loops e o encerramento funcionam;
  - navegação e clique OK, varredura sem exceções;
  - console limpo.

