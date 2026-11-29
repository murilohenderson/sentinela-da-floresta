# Monitoramento da Floresta

Jogo educativo gratuito para estudantes do ensino fundamental, médio e da graduação. Você é analista ambiental e procura desmatamento em imagens de sensoriamento remoto.

**Jogar:** https://[murilohenderson.github.io/sentinela-da-floresta/](https://murilohenderson.github.io/sentinela-da-floresta/)

Todo o cenário, os satélites, as instituições e os dados do jogo são fictícios e simplificados. As imagens são geradas por código e não representam desmatamento real.

## Requisitos

- Computador com teclado e mouse (não há controles para celular).
- Navegador atualizado com WebGL (Chrome, Edge ou Firefox).

## Como jogar

1. Clique em **Novo jogo**. Você começa na sala, de costas para a porta.
2. Vá até a sua cadeira (a vermelha da esquerda, na mesa do centro), aperte **E** para sentar e **E** de novo para abrir o painel.
3. No mapa, os quadrados brancos indicam os 6 focos mais recentes. Clique em um quadradinho.
4. Clique na área derrubada para confirmar. Quanto antes, mais créditos.
5. Use os créditos no telefone para pedir satélites, radares e equipe.

### Controles

| Tecla | Ação |
|---|---|
| WASD ou setas | Andar |
| Mouse | Clique para olhar livremente (Esc solta) ou arraste |
| Espaço | Pular |
| E | Sentar, usar, ler |
| Shift | Levantar |
| Ctrl | No painel, voltar ao mapa |
| Esc | Sair do painel ou fechar janelas |

### Regras

| Situação | Efeito |
|---|---|
| Passagem do tempo | 1 dia a cada 6 segundos, somente com o painel aberto e sem ficha aberta |
| Detecção | 200 créditos menos 5 por dia de idade do foco (mínimo 30) |
| Alarme falso | −15 créditos |
| Foco com 60 dias | Vira pasto e conta como perdido |
| 15 perdidos | Fim de jogo |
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

### Telefone

Os números estão na agenda, na estante perto da janela. O telefone vermelho fica no fundo da sala. Cada categoria é liberada em ordem.

| Número | Contato | Item | Créditos | Prazo (dias) |
|---|---|---|---|---|
| 022 | Instituto Internacional de Observação do Espaço | Satélite Arara | 300 | 3 |
| 033 | Agência Suprema de Satélites Orbitais | Satélite Gavião | 900 | 5 |
| 033 | Agência Suprema de Satélites Orbitais | Satélite Onça (10 m) | 1500 | 6 |
| 011 | Recrutamento | Estagiário: área 2×2 a cada 15 dias | 200 | 2 |
| 011 | Recrutamento | Analista: área 2×1 a cada 20 dias | 600 | 4 |
| 011 | Recrutamento | Especialista: ponto exato a cada 30 dias | 1200 | 6 |
| 044 | Central Mundial de Radares | Radar Morcego | 400 | 3 |
| 044 | Central Mundial de Radares | Radar Coruja | 800 | 5 |

### Nebulosidade extrema

A partir do dia 15 podem surgir grandes frentes de nuvens, que duram de 45 a 64 dias e se deslocam por rotas diferentes. Elas cobrem cerca de 80% das áreas atingidas; com o radar Morcego, 62%; com o Coruja, 45%.

### Fichas

Explicam corte raso, lavoura, queimada, rios, mineração, corte seletivo, resolução, radar, NDVI e série temporal. Abrem durante o jogo ou pelo quadro branco (ficha do dia) e ficam guardadas na estante.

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
