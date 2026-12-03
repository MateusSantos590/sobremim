# Luz de Leitura

Uma sala escura e um único abajur aceso. O fundo é noite: quase preto, com leve viés verde, para o olho descansar e o conteúdo acender sozinho. Cada cor entra como uma luz que alguém acendeu de propósito.

**Cor como significado.** Verde-limão é ação e crescimento: só aparece no que pede clique ou marca progresso. Âmbar é a luz quente da leitura e mede as notas. Cada estante tem sua cor: azul para ideias (razão, confiança), violeta para fé e mistério (introspecção), verde para código e mente (evolução).

**Duas vozes tipográficas.** Uma sans precisa (Geist) fala como dados e código. Uma serifa itálica (Instrument Serif) fala como literatura. O site alterna as duas, como quem passa o dia com números e a noite com livros. A mono marca rótulos, como notas de margem.

**Movimento com causa.** Nada se mexe à toa. Linhas se desenham ao carregar, um traço de luz contorna o que está sob o mouse, a linha do tempo se preenche conforme a rolagem. O movimento confirma atenção, e quem pede menos movimento recebe a página parada.

**Ofício.** Cada alinhamento, raio e atraso foi ajustado à mão, com o cuidado de quem refaz uma página até ela parecer inevitável.

## Estrutura (v1.0, refino editorial)

1. **Topo**: nome, frase em serifa, uma linha de apoio, dois botões e o retrato. Logo abaixo, a assinatura: as 54 lombadas da estante, cada uma abre a ficha do livro.
2. **Agora**: quatro células com o que estou lendo, ouvindo, assistindo e tocando. O "lendo agora" vem sozinho do livro com nota `null`.
3. **Sobre**: título à esquerda, parágrafo à direita, três respostas lado a lado (Quem sou, O que faço, O que busco). Nada escondido atrás de abas.
4. **Livros**: filtro por estante, contador e grade de capas sem moldura em volta.
5. **Gostos**: linha do tempo que se acende com a rolagem.
6. **Hobbies**: as cordas que tocam e o terminal que responde.
7. **Contato**: uma pergunta grande e um botão.

**Regras de acabamento.** Toda cor e fonte nasce de um token em `:root`. Rótulos usam a sans, um passo menor, sem caixa-alta espaçada; a mono fica só para dados (notas, contagens, terminal). Um botão primário (verde-limão) e um secundário (contorno). Raios: 999px em botões, 14px em blocos, 6px em capas. Movimento só com `transform` e `opacity`, e quem pede menos movimento recebe a página parada.
