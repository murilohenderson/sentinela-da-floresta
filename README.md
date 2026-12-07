# Sentinela da Floresta

Jogo educativo gratuito para estudantes do ensino fundamental, médio e da graduação. Você é analista ambiental e procura desmatamento em imagens de satélite antes que a área vire pasto. O jogo acompanha, de forma simplificada, a história do PRODES, o programa do INPE que mede o desmatamento no Brasil.

**Jogar:** [https://murilohenderson.github.io/monitoramento-da-floresta/](https://murilohenderson.github.io/sentinela-da-floresta/)

O cenário, os satélites, as empresas e os números do jogo são fictícios e simplificados. As imagens são geradas por código e não mostram desmatamento real.

## Requisitos

- Computador com teclado e mouse.
- Navegador atualizado com WebGL (Chrome, Edge ou Firefox).
- Qualquer notebook recente com vídeo integrado deve bastar. Se travar, escolha **Qualidade gráfica: Baixa** no menu.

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
| Espaço | Pular (na sala) |
| E ou clique no monitor | Abrir o painel (só sentado) |
| T ou clique no telefone | Ligar (só sentado) |
| G ou clique na agenda | Números e fichas (só sentado) |
| Clique em um colega | Pedir uma dica |
| Clique no quadro de avisos | Ver os créditos do jogo |
| Ctrl | Voltar ao mapa e fechar avisos |
| Esc | Sair do painel, desligar o telefone, fechar a agenda |
| M | Ligar ou desligar o som |

Longe da cadeira, E, T e G não funcionam: volte para a sua mesa.

## Etapas do PRODES

O mapa cresce seguindo a história real do monitoramento. Cada etapa abre com uma pequena animação.

| Dia | Etapa | O que muda |
|---|---|---|
| 1 | PRODES Amazônia (1988) | Só a Amazônia Legal |
| 30 | PRODES Cerrado (2018) | Entram GO, DF, MS e MG |
| 60 | Novos biomas (2022) | Entram a Mata Atlântica, o Pampa e o Pantanal |
| 85 | PRODES Caatinga (2022) | O mapa mostra o Brasil inteiro |
| 115 | Hoje: classificação | O INPE libera o Satélite Onça (10 m) e você passa a dizer o tipo de cada desmatamento |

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
| Detecção | 200 créditos menos 5 por dia de idade da área (mínimo 30) |
| Alarme falso | −15 créditos |
| Classificação correta (Onça) | +80 créditos |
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

| Satélite | Imagem | Desmatamento |
|---|---|---|
| Jabuti (inicial) | Pixels grandes (borrado) | Vermelho: destaque do sistema, não é a cor real |
| Arara | Pixels médios | Vermelho, com contorno melhor |
| Gavião | Um pixel por quadradinho | Marrom de solo exposto, cor natural |
| Onça (10 m) | Com textura | Cor natural; permite classificar |

Nos dois primeiros satélites, vermelho fraco indica que só parte do pixel foi derrubada. Lavoura colhida (bordas retas), rio (faixa comprida e cheia de curvas), cidade, pasto antigo e cicatriz de queimada antiga geram alarme falso.

Com o Satélite Onça, depois de confirmar uma área, escolha o tipo: **corte raso**, **mineração**, **corte seletivo** ou **queimada recente**.

## Telefone

Os números estão na agenda amarela, à esquerda do teclado. O telefone vermelho fica à direita. Cada categoria é liberada em ordem: o jogo avisa "primeiro compre: X". Pedidos e melhorias chegam mesmo durante eventos climáticos.

| Número | Contato | Item | Créditos | Prazo (dias) |
|---|---|---|---|---|
| 011 | Recrutamento | Estagiário: marca área 2×2 a cada 15 dias | 600 | 2 |
| 011 | Recrutamento | Analista: marca área 2×1 a cada 20 dias | 1700 | 4 |
| 011 | Recrutamento | Especialista: marca o quadradinho exato a cada 30 dias | 3000 | 6 |
| 022 | Instituto Internacional de Observação do Espaço | Satélite Arara | 900 | 3 |
| 022 | Instituto Internacional de Observação do Espaço | Visão Ampla 2×1 (2 quadrados por imagem) | 900 | 3 |
| 022 | Instituto Internacional de Observação do Espaço | Visão Ampla 2×2 (4 quadrados por imagem) | 1700 | 4 |
| 033 | Agência Suprema de Satélites Orbitais | Satélite Gavião | 2400 | 5 |
| 044 | Central Mundial de Radares | Radar Morcego | 1100 | 3 |
| 044 | Central Mundial de Radares | Radar Coruja | 2200 | 5 |

O Satélite Onça não se compra: é liberado na etapa final. A Visão Ampla cobre uma área maior, mas tudo aparece menor; um botão no painel alterna entre 1 e vários quadrados.

## Clima

### El Niño

Três eventos por partida, sempre na mesma ordem. Um aviso aparece 3 dias antes, lembrando de contratar pessoas e melhorar os equipamentos.

| Dia | Tipo | Duração | Efeito |
|---|---|---|---|
| 25 | Seca | 10 dias | Queimadas e cicatrizes antigas no Norte e no Nordeste; fumaça sobre parte da Amazônia |
| 70 | Nuvens | 15 dias | Grande frente de nuvens no Sul |
| 100 | Os dois | 20 dias | Os efeitos acima ao mesmo tempo |

Durante o El Niño, surgem alertas mais rápido, as manchas crescem mais depressa, os prazos ficam 3 dias menores e os radares enxergam menos.

### Nebulosidade extrema

Fora do El Niño também passam frentes de nuvens, de 28 a 42 dias. Elas andam pelo mapa e mudam de forma: às vezes em linha, às vezes se dividindo em duas, às vezes se espalhando. Onde há nuvem não dá para confirmar nada. Os radares Morcego e Coruja enxergam através de parte delas.

## Troféus

No fim de cada etapa você recebe um troféu pelo que fez nela, com a explicação do resultado.

| Troféu | Exemplo | Critério na etapa |
|---|---|---|
| Ouro | "domina o PRODES Amazônia" | 3 ou mais áreas achadas, 80% de acerto e nenhuma perdida |
| Prata | "avançado no PRODES Cerrado" | 2 ou mais áreas, 60% de acerto e no máximo 1 perdida |
| Bronze | "concluiu o PRODES Caatinga" | Pelo menos 1 área achada |

Acerto = áreas achadas ÷ (áreas achadas + alarmes falsos). Se a etapa terminar durante um evento climático, o troféu aparece quando o evento acabar. Os melhores troféus ficam na prateleira da estante, na sala, mesmo entre partidas.

## Caderno e fichas

O botão **Caderno**, embaixo do painel, mostra as fichas já desbloqueadas (as outras aparecem trancadas) e as melhores medalhas. As fichas explicam corte raso, lavoura, cicatriz de queimada, mineração, corte seletivo, queimada recente, rios, alarme falso, resolução e radar, em linguagem para o ensino fundamental e médio.

## Para professores

- Uma partida (cerca de 15 minutos de painel aberto) permite discutir resolução, alarme falso, detecção precoce, nuvens e diferenças entre biomas.
- Perguntas para a turma: por que a mesma área parece diferente em cada satélite? O que diferencia lavoura de desmatamento? Por que o Cerrado e a Caatinga são mais difíceis de analisar que a Amazônia? Como as nuvens atrapalham o monitoramento?
- O cartão de erro e o caderno ajudam a revisar os conceitos depois da partida.
- O jogo simplifica o sensoriamento remoto. A cor vermelha dos primeiros satélites é um recurso didático, e os nomes dos satélites, preços e prazos são inventados.

## Salvamento e privacidade

O progresso e os troféus são salvos no próprio navegador (`localStorage`). Limpar os dados do navegador ou trocar de computador apaga o progresso. O jogo não tem cadastro e não envia dados.

## Problemas comuns

| Problema | Solução |
|---|---|
| Travando | No menu, escolha qualidade gráfica **Baixa** |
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
