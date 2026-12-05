# Monitoramento da Floresta

Jogo educativo gratuito para estudantes do ensino fundamental, médio e da graduação. Você é analista ambiental e procura desmatamento em imagens de sensoriamento remoto.

**Jogar:** https://murilohenderson.github.io/monitoramento-da-floresta/

Todo o cenário, os satélites, as instituições e os dados do jogo são fictícios e simplificados. As imagens são geradas por código e não representam desmatamento real.

## Requisitos

- Computador com teclado e mouse (não há controles para celular).
- Navegador atualizado com WebGL (Chrome, Edge ou Firefox).

## Tutorial

1. Clique em **Novo jogo**. Você começa sentado na sua mesa.
2. Aperte **E** ou clique no seu monitor para abrir o painel.
3. No mapa, quadrados marcam até 6 focos: começam azuis e ficam vermelhos conforme o tempo passa. Clique em um quadradinho.
4. Clique na área derrubada para confirmar. Quanto antes, mais créditos.
5. Use os créditos no telefone para pedir satélites, radares e equipe.

### Controles

| Tecla | Ação |
|---|---|
| Arrastar, setas ou WASD | Olhar ao redor |
| Clique no vazio / Esc | Prender e soltar o mouse |
| E ou clique no monitor | Abrir o painel |
| T ou clique no telefone | Ligar |
| G ou clique na agenda | Números e fichas |
| Clique em um colega | Pedir uma dica |
| Ctrl | Voltar ao mapa (no painel) |

### El Niño

Há três eventos por partida, nos dias 25, 50 e 85, na ordem da tabela.

| Ordem | Tipo | Duração | Efeito |
|---|---|---|---|
| 1º | Seca | 10 dias | Mais focos de queimada e cicatrizes antigas no Norte e no Nordeste |
| 2º | Nuvens | 15 dias | Grande frente de nuvens no Sul |
| 3º | Os dois | 20 dias | Os efeitos acima ao mesmo tempo |

### Regras

| Situação | Efeito |
|---|---|
| Passagem do tempo | 1 dia a cada 6 segundos, somente com o painel aberto e sem ficha aberta |
| Alertas no mapa | A cada 17 dias: quadrados 3×3, 4×4, 5×5, 6×6 e 7×7; do dia 86, só o estado; do dia 103, só a região |
| Vitória | Chegar ao dia 120, ou aos 15 minutos de partida, com menos de 10 perdas |
| Detecção | 200 créditos menos 5 por dia de idade do foco (mínimo 30) |
| Alarme falso | −15 créditos |
| Foco com 60 dias | Vira pasto e conta como perdido |
| 10 perdidos | Fim de jogo |
| História final | Animação conforme o dano que mais escapou (fogo, mineração, corte raso ou corte seletivo) ou a vitória |
| Fase | Sobe a cada 4 detecções |
| Classificação correta (satélite de 10 m) | +80 créditos |
| Pergunta de ficha | +20 créditos, uma vez por ficha |

Com o avanço das fases, os focos surgem com mais frequência e crescem mais rápido. A partir da fase 2 aparecem nuvens pequenas; a partir da fase 3, queimadas antigas que podem confundir.

### Leitura das imagens

| Satélite | Imagem | Desmatamento |
|---|---|---|
| Jabuti (inicial) | Blocos grandes | Vermelho (destaque, não é a cor real) |
| Arara | Blocos médios | Vermelho (destaque) |
| Gavião | Pixels finos | Marrom de solo exposto |
| Onça (10 m) | Com textura | Cor natural; permite classificar |

Nos satélites iniciais, um tom fraco indica pixel derrubado só em parte. Lavoura colhida, rio e queimada antiga geram alarme falso.

Se o mapa ficar sem nenhuma área, surge uma nova leva de 1 a 5 de uma vez: quanto mais rápidas as detecções anteriores, mais áreas.

Em computadores fracos, escolha **Qualidade gráfica: Baixa** no menu. Sem escolha salva, o jogo reduz a qualidade sozinho quando detecta pouca memória ou lentidão na sala.

O jogo tem efeitos sonoros e sons de chuva e fogo durante os eventos. Use o botão **Som** (menu ou painel) ou a tecla **M** para desligar.

### Telefone

Os números estão na agenda amarela, à esquerda do seu teclado. O telefone vermelho fica à direita. Cada categoria é liberada em ordem.

| Número | Contato | Item | Créditos | Prazo (dias) |
|---|---|---|---|---|
| 022 | Instituto Internacional de Observação do Espaço | Satélite Arara | 900 | 3 |
| 022 | Instituto Internacional de Observação do Espaço | Visão Ampla: 4 quadrados por imagem, em tamanho menor | 1400 | 3 |
| 033 | Agência Suprema de Satélites Orbitais | Satélite Gavião | 2400 | 5 |
| 033 | Agência Suprema de Satélites Orbitais | Satélite Onça (10 m) | 3500 | 6 |
| 011 | Recrutamento | Estagiário: área 2×2 a cada 15 dias | 600 | 2 |
| 011 | Recrutamento | Analista: área 2×1 a cada 20 dias | 1700 | 4 |
| 011 | Recrutamento | Especialista: ponto exato a cada 30 dias | 3000 | 6 |
| 044 | Central Mundial de Radares | Radar Morcego | 1100 | 3 |
| 044 | Central Mundial de Radares | Radar Coruja | 2200 | 5 |

### Nebulosidade extrema

A partir do dia 15 podem surgir grandes frentes de nuvens, que duram de 45 a 64 dias e se deslocam por rotas diferentes. Elas cobrem cerca de 80% das áreas atingidas; com o radar Morcego, 62%; com o Coruja, 45%.

### Fichas

Explicam corte raso, lavoura, queimada, rios, mineração, corte seletivo, resolução, radar, NDVI e série temporal. Abrem durante o jogo e ficam guardadas junto da agenda.

## Para professores

- Uma partida curta (cerca de 15 minutos) permite discutir resolução espacial, alarme falso e detecção precoce.
- Perguntas para a turma: por que a mesma área parece diferente em cada satélite? O que diferencia lavoura de desmatamento? Como as nuvens afetam o monitoramento?
- O jogo simplifica o sensoriamento remoto. A cor vermelha é um recurso didático, e os nomes dos satélites e os prazos são inventados.

## Salvamento e privacidade

O progresso é salvo no próprio navegador (`localStorage`), a cada poucos segundos e ao fechar a página. Limpar os dados do navegador ou trocar de computador apaga o acesso ao progresso. O jogo não tem cadastro e não envia dados.

## Problemas comuns

| Problema | Solução |
|---|---|
| Travando | No menu, escolha qualidade gráfica **Baixa** |
| Tela da sala preta | Atualize o navegador e ative a aceleração de hardware |
| "Continuar" desativado | Não há jogo salvo neste navegador, ou a partida terminou |
| Teclas não respondem | Clique na tela do jogo |
| O dia não avança | Abra o painel, feche fichas e conclua ou pule o tutorial |

## Autoria e licença

Criado por Murilo Henderson Costa. Todos os direitos reservados, exceto componentes de terceiros listados em [CREDITOS.md](CREDITOS.md).
