# Sentinela da Floresta

Jogo educativo gratuito para estudantes do ensino fundamental, médio e da graduação. Você é analista ambiental e procura desmatamento em imagens de satélite antes que a área vire pasto. O jogo acompanha, de forma simplificada, a história do PRODES, o programa do INPE que mede o desmatamento no Brasil.

**Jogar:** [https://murilohenderson.github.io/sentinela-da-floresta/](https://murilohenderson.github.io/sentinela-da-floresta/)

Os satélites, radares e projetos do INPE citados são reais; as empresas do telefone, os preços, os prazos e os números da partida são fictícios e simplificados. As imagens são geradas por código e não mostram desmatamento real.

## Requisitos

- Computador com teclado e mouse.
- Navegador atualizado com WebGL (Chrome, Edge ou Firefox).
- Qualquer notebook recente com vídeo integrado deve bastar. O jogo detecta computador fraco: começa na qualidade Baixa quando a placa de vídeo é fraca e, se a sala travar, baixa a qualidade sozinho e, por último, fecha as persianas. Escolher a qualidade no menu desliga esse ajuste automático.

## Antes de jogar

Na primeira vez, o jogo pede que você assista ao **tutorial animado** (cerca de 2 minutos). Ele usa a tela real do jogo, com um cursor mostrando cada passo. Dá para pular passos ou ir direto a um deles pelos botões no topo. No fim aparece o tutorial escrito.

## Como jogar

1. Você começa sentado na sua mesa. Aperte **E** ou clique no monitor do mapa para abrir o painel.
2. No mapa, cada **quadrado colorido** é uma pista: há desmatamento em algum ponto dentro dele. O quadrado começa azul e fica vermelho conforme o prazo acaba.
3. Clique em um quadradinho dentro da pista para abrir a imagem de satélite.
4. Clique na área desmatada para confirmar. Quanto antes, mais créditos.
5. Se errar, um cartão explica o que você clicou e por que não era desmatamento.
6. Use os créditos no telefone para pedir satélites melhores, radares, Visão Ampla e equipe.

### Controles

| Tecla ou ação | Função |
|---|---|
| Arrastar o mouse | Olhar ao redor na sala |
| WASD | Andar pela sala |
| Shift | Correr |
| Espaço | Pular (na sala); nas cenas, passa para a próxima parte |
| E ou clique no monitor | Abrir o painel (só sentado) |
| T ou clique no telefone | Ligar (só sentado) |
| G ou clique na agenda | Números e fichas (só sentado) |
| Clique em um colega | Pedir uma dica |
| Clique no quadro de avisos | Ver os créditos do jogo; o post-it amarelo muda a cada etapa e no El Niño |
| Clique em quem anda pela sala | Chamar: a pessoa para, olha e acena |
| Correr e esbarrar em alguém sentado | A cadeira gira, a pessoa olha para você e volta ao trabalho |
| E ou clique perto da impressora | Imprime uma folha com a logo do INPE |
| Clique no globo, no alto da estante | O globo gira e mostra a órbita de um satélite |
| Clique no garrafão do bebedouro | Sobe uma leva de bolhas (elas também sobem sozinhas de vez em quando) |
| Clique no janelão do fundo | Abre ou fecha as persianas (fechadas, o jogo fica mais leve) |
| Botão Pular | Pula a cena inteira |
| Ctrl | Voltar ao mapa e fechar avisos |
| Esc | Sair do painel, desligar o telefone, fechar a agenda |
| M | Ligar ou desligar o som |

Longe da cadeira, E, T e G não funcionam: volte para a sua mesa.

## Etapas do PRODES

O mapa cresce seguindo a história real do monitoramento. Cada etapa abre com uma pequena animação. As áreas liberadas seguem os limites aproximados dos biomas (IBGE), e não dos estados: Mato Grosso, por exemplo, tem parte na Amazônia, parte no Cerrado e parte no Pantanal.

| Dia | Etapa | O que muda |
|---|---|---|
| 1 | PRODES Amazônia (1988) | Só o bioma Amazônia |
| 30 | PRODES Cerrado (2018) | Entra o Cerrado |
| 60 | Novos biomas (2022) | Entram a Mata Atlântica, o Pampa e o Pantanal |
| 85 | PRODES Caatinga (2022) | O mapa mostra o Brasil inteiro |
| 115 | Hoje: classificação | O INPE libera o CBERS-4A (CBERS-4A, 2 m) e você passa a dizer o tipo de cada desmatamento |

Na vida real, Mata Atlântica, Pampa, Pantanal e Caatinga entraram juntos no PRODES em 2022. O jogo separa a Caatinga em outra etapa só para liberar a dificuldade aos poucos.

Se houver um evento climático no dia de uma expansão, ela acontece quando o evento terminar.

Cada bioma tem cores próprias. No Cerrado, na Caatinga e no Pampa, a vegetação natural confunde mais: capim seco, mata cinza na seca e campo aberto podem parecer solo exposto.

## Regras

| Situação | Efeito |
|---|---|
| Passagem do tempo | 1 dia a cada 6 segundos, só com o painel aberto. O tempo para no menu, no caderno, em fichas, avisos e fora do painel |
| Duração | Até o dia 150 ou 20 minutos de jogo |
| Vitória | Chegar ao fim com menos de 10 áreas perdidas |
| Derrota | 10 áreas perdidas. Uma história final mostra o que aconteceu |
| Pistas | Todo desmatamento tem pista. O quadrado cresce a cada 17 dias: 3×3, 4×4, 5×5 e, no máximo, 6×6 |
| Áreas ao mesmo tempo | No máximo 6 pistas e 8 áreas (só passa de 6 quando duas áreas caem na mesma pista) |
| Mapa limpo | Após 2 segundos surgem de 1 a 4 áreas novas: 4 sem erros desde a última leva; cada alarme falso tira 1 |
| Ritmo | Quem acha as áreas muito rápido recebe mais alertas e mais áreas ao mesmo tempo (até 14 áreas e 9 pistas); ao ficar mais devagar, o jogo volta ao normal |
| Detecção | 200 créditos menos 5 por dia de idade da área (mínimo 30) |
| Alarme falso | −40 créditos e 1 dia perdido (o desmatamento avança) |
| Classificação correta | +80 créditos |
| Pergunta de ficha | +20 créditos, uma vez por ficha |

### Prazo para perder uma área

| Etapa | Prazo | Tempo real |
|---|---|---|
| PRODES Amazônia | 50 dias | 5 min |
| PRODES Cerrado | 42 dias | 4 min 12 s |
| Novos biomas | 36 dias | 3 min 36 s |
| PRODES Caatinga | 32 dias | 3 min 12 s |
| Classificação | 28 dias | 2 min 48 s |

No El Niño, o prazo das áreas novas é 3 dias menor.

## Leitura das imagens

A imagem aberta é um recorte de cerca de 3 km × 3 km. Os satélites são inspirados em satélites reais e cada um vê esse recorte na sua resolução (os desenhos são simplificados, mas as proporções são coerentes):

| No jogo | Satélite real | Resolução | Pixels no recorte | Desmatamento |
|---|---|---|---|---|
| MODIS (inicial) | MODIS (NASA) | 250 m | 12 × 12 | Vermelho: destaque do sistema |
| Amazonia-1 | Amazonia-1 (INPE) | 60 m | 50 × 50 | Vermelho, com contorno melhor |
| Landsat | Landsat 8/9 (NASA/USGS) | 30 m | 100 × 100 | Solo exposto, cor natural; estradas visíveis |
| CBERS-4A | CBERS-4A, câmera WPM (INPE/China) | 2 m | detalhe total | Cor natural; permite classificar |

Queimadas aparecem em tom escuro arroxeado, como nas imagens reais.

Nos dois primeiros satélites, vermelho fraco indica que só parte do pixel foi derrubada. Lavoura colhida (bordas retas), rio (faixa comprida e cheia de curvas), cidade, pasto antigo e cicatriz de queimada antiga geram alarme falso.

Com o Satélite CBERS-4A, depois de confirmar uma área, escolha o tipo: **corte raso**, **mineração**, **corte seletivo** ou **queimada recente**.

## Telefone

Os números estão na agenda amarela, à esquerda do teclado. O telefone vermelho fica à direita. Cada categoria é liberada em ordem: o jogo avisa "primeiro compre: X". Pedidos feitos durante o El Niño só são entregues quando ele acabar.

| Número | Contato | Item | Créditos | Prazo (dias) |
|---|---|---|---|---|
| 011 | Recrutamento | Estagiário: marca área 2×2 a cada 15 dias | 600 | 2 |
| 011 | Recrutamento | Analista: marca área 2×1 a cada 20 dias | 1700 | 4 |
| 011 | Recrutamento | Especialista: marca o quadradinho exato a cada 30 dias | 3000 | 6 |
| 022 | Instituto Internacional de Observação do Espaço | Amazonia-1 | 900 | 3 |
| 022 | Instituto Internacional de Observação do Espaço | Visão Ampla 2×1 (2 quadrados por imagem) | 900 | 3 |
| 022 | Instituto Internacional de Observação do Espaço | Visão Ampla 2×2 (4 quadrados por imagem) | 1700 | 4 |
| 033 | Agência Suprema de Satélites Orbitais | Landsat | 2400 | 5 |
| 044 | Central Mundial de Radares | Radar Sentinel-1 | 1100 | 3 |
| 044 | Central Mundial de Radares | Radar ALOS-2 | 2200 | 5 |

O CBERS-4A não se compra: é liberado na etapa final. A Visão Ampla cobre uma área maior, mas tudo aparece menor; um botão no painel alterna entre 1 e vários quadrados.

## Clima

### Denúncias do Ibama

Nos dias 45, 92 e 105 o telefone toca: é um agente do Ibama repassando uma denúncia recebida pela Linha Verde (fumaça, motosserra e rio barrento, nesta ordem). Uma denúncia nunca acontece durante o El Niño nem nos 4 dias antes dele; se cair num evento climático, a ligação espera ele acabar. E o El Niño também espera: só começa depois que a denúncia em andamento for confirmada ou perdida. O painel fecha, você atende e a fala aparece letra por letra. A denúncia vira uma área grande no mapa (7 × 7 quadrados), com borda tracejada e ☎ no canto. Prazo curto; confirmada a tempo, vale +100 créditos de bônus e mostra a notícia da operação: o Ibama chega, embarga a área e apreende as máquinas.

### El Niño

Dois eventos por partida, sempre na mesma ordem. Um aviso aparece 3 dias antes, lembrando de contratar pessoas e melhorar os equipamentos.

| Dia | Tipo | Duração | Efeito |
|---|---|---|---|
| 25 | Seca | 10 dias | Queimadas e cicatrizes antigas no Norte e no Nordeste; fumaça sobre parte da Amazônia |
| 70 | Nuvens | 15 dias | Grande frente de nuvens no Sul |

Durante o El Niño não aparece nenhuma novidade: equipamentos e pessoas que chegarem, fichas novas e cenas de projetos esperam o evento acabar. A cena do Programa Queimadas passa junto com o primeiro aviso, 3 dias antes. Durante o El Niño, surgem alertas mais rápido, as manchas crescem mais depressa, os prazos ficam 3 dias menores e os radares enxergam menos.

### Nebulosidade extrema

Fora do El Niño também passam frentes de nuvens, de 28 a 42 dias. Elas andam pelo mapa e mudam de forma: às vezes em linha, às vezes se dividindo em duas, às vezes se espalhando. Elas só aparecem sobre a parte do mapa já liberada. Onde há nuvem não dá para confirmar nada. Os radares Sentinel-1 e ALOS-2 enxergam através de parte delas.

## Fechamento do ano e troféus

Cada vez que o PRODES se expande para novos biomas (dias 30, 60 e 85), fecha o "ano" da etapa anterior. Aparece um relatório com as áreas alertadas, os km² alertados, os alarmes falsos, as áreas e os km² desmatados sem alerta e as queimadas. É nesse momento que você ganha o troféu da etapa.

| Troféu | Exemplo | Critério na etapa |
|---|---|---|
| Ouro | "domina o PRODES Amazônia" | 3 ou mais áreas alertadas, 80% de acerto e nenhuma perdida |
| Prata | "avançado no PRODES Cerrado" | 2 ou mais áreas, 60% de acerto e no máximo 1 perdida |
| Bronze | "concluiu o PRODES Novos biomas" | Pelo menos 1 área alertada |

Acerto = áreas alertadas ÷ (áreas alertadas + alarmes falsos). São três troféus: PRODES Amazônia, PRODES Cerrado e Novos biomas. Os melhores ficam na prateleira da estante, na sala, mesmo entre partidas.

Ao vencer o jogo, aparece o relatório final: cada etapa conquistada acende no mapa, uma de cada vez (Amazônia, Cerrado, Novos biomas e Caatinga), com seus números e medalhas. No fim vem o **Troféu Sentinela da Floresta**, o troféu máximo, com as estatísticas da partida inteira. Ele também fica na estante.

## Caderno e fichas

O botão **Caderno**, embaixo do painel, mostra as fichas já desbloqueadas (as outras aparecem trancadas) e as melhores medalhas. As fichas explicam corte raso, lavoura, cicatriz de queimada, mineração, corte seletivo, queimada recente, rios, alarme falso, resolução, radar, DETER, PRODES, TerraClass e Programa Queimadas, em linguagem para o ensino fundamental e médio.

### Aprender com os erros

- **Todo alarme falso** abre a ficha do assunto, com a pergunta que vale créditos.
- Fichas e avisos só fecham depois de **3 segundos** (novidades, 5 segundos), para dar tempo de ler.
- Ao **errar a classificação**, o jogo mostra lado a lado a área de verdade e um exemplo do tipo que você marcou, com um botão para a ficha certa.
- No fim, depois do troféu, a página **Para revisar** lista as confusões e os erros mais comuns da partida.

## Para professores

- Uma partida (cerca de 15 minutos de painel aberto) permite discutir resolução, alarme falso, detecção precoce, nuvens e diferenças entre biomas.
- Perguntas para a turma: por que a mesma área parece diferente em cada satélite? O que diferencia lavoura de desmatamento? Por que o Cerrado e a Caatinga são mais difíceis de analisar que a Amazônia? Como as nuvens atrapalham o monitoramento?
- O cartão de erro e o caderno ajudam a revisar os conceitos depois da partida.
- O jogo simplifica o sensoriamento remoto. A cor vermelha dos primeiros satélites é um recurso didático. Os satélites e radares são reais, mas as empresas do telefone, os preços e os prazos são inventados.

## Salvamento e privacidade

O progresso e os troféus são salvos no próprio navegador (`localStorage`). Limpar os dados do navegador ou trocar de computador apaga o progresso. O jogo não tem cadastro e não envia dados.

## Problemas comuns

| Problema | Solução |
|---|---|
| Travando | No menu, escolha qualidade gráfica **Baixa** e feche as persianas clicando no janelão do fundo |
| Tela da sala preta | Atualize o navegador e ative a aceleração de hardware |
| "Novo jogo" pede o tutorial | Assista (ou pule) o tutorial uma vez |
| "Continuar" desativado | Não há jogo salvo neste navegador, ou a partida terminou |
| E, T ou G não funcionam | Volte e sente na sua cadeira |
| Teclas não respondem | Clique na tela do jogo |
| O dia não avança | Abra o painel e feche fichas e avisos |

## Créditos

**Realização:** Coordenação Espacial da Amazônia (COEAM) e INPE Amazônia.

**Em desenvolvimento pelos PIBICs:** Murilo Henderson Costa, Kaio Ângelo Lima de Melo e Antônio Leandro Dos Santos Freitas.

Todos os direitos reservados, exceto componentes de terceiros listados em [CREDITOS.md](CREDITOS.md).

## Cenas educativas

Na primeira vez que cada tipo de desmatamento (corte raso, corte seletivo, queimada, mineração) é confirmado com o CBERS-4A, e na primeira vez que aparece cada projeto do INPE (DETER na primeira confirmação, PRODES e TerraClass no primeiro fechamento de ano, Programa Queimadas no primeiro El Niño), passa uma cena curta e depois a ficha com pergunta. O fechamento do ano mostra o antes e depois de uma área perdida.

Quando chega um satélite (Amazonia-1, Landsat, CBERS-4A) ou um radar (Sentinel-1, ALOS-2), passa uma cena curta com o equipamento real: quem fez, quando foi lançado, o tamanho do pixel e para que serve.

Nas cenas, **Espaço** passa para a próxima parte; no último quadro, fecha a cena. O botão **Pular** fecha a cena inteira.

## O que o jogo ensina

| No jogo | Projeto real do INPE |
|---|---|
| Alerta no mapa | DETER: aviso rápido para a fiscalização |
| Fechamento do ano | PRODES: a conta oficial do desmatamento anual |
| Destino das áreas perdidas (pasto) | TerraClass: o que a área desmatada virou |
| Focos na seca do El Niño | Programa Queimadas: focos de calor por satélite |
| Classificação com o CBERS-4A | Classes do DETER desde 2015 |

No alarme falso, o cartão também lembra de olhar o contexto: o corte raso quase sempre tem uma estrada de terra chegando até ele.
