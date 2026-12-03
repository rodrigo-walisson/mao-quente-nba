# mao-quente-nba

# A "mão quente" existe? Uma análise de lances livres da NBA

Acertar um lance livre aumenta a chance de acertar o próximo? Muita gente no basquete acredita que sim. Neste projeto, testei essa ideia com dados reais.

## Tese
Um jogador tem mais chance de acertar um lance livre logo depois de acertar o anterior do que depois de errar, dentro do mesmo jogo.

## Método
- Modelei os lances como uma **cadeia de Markov**, com dois estados: acerto e erro.
- Calculei duas chances: **A**, acertar depois de um acerto, e **B**, acertar depois de um erro.
- Para saber se a diferença entre A e B é real ou sorte, simulei **1.000 jogadores sem memória**, com o mesmo aproveitamento e a mesma quantidade de lances, e comparei.

## Resultados

| Jogador | A | B | Diferença |
| --- | --- | --- | --- |
| Kobe Bryant | 84,2% | 83,7% | +0,6 |
| Dwight Howard | 57,6% | 53,7% | +3,9 |

- **Kobe Bryant:** sem sinal de mão quente.
- **Dwight Howard:** a diferença ficou acima de tudo o que o acaso produziu nas 1.000 simulações. Mas ela pode vir da mão quente **ou** de noites boas e ruins, e os dados sozinhos não separam as duas explicações.

## Conclusão
A mão quente não vale como regra geral. Eu achava que ela existia, e os dados mostraram outra coisa.

## Dados
Dataset "NBA Free Throws" (2006–2016), de sebastianmantey, disponível no Kaggle.

## Ferramentas
Python, pandas e kagglehub. A contagem de transições e as simulações foram escritas do zero.
