---
title: Il doppio conteggio e le matrici di incidenza
source: content/D11-olympiad-combinatorics/06-counting-twice/index.md
source_hash: "5b1dd3ff"
translator: agent
reviewed_by: ""
---

Sette punti e sette rette formano il piccolo disegno nel primo riquadro della @fig:dbc-opening. Ogni retta contiene tre punti e ogni punto appartiene a tre rette. Due punti qualsiasi stanno su esattamente una retta: il lato, la mediana o la circonferenza che li unisce. La tabella nel secondo riquadro scrive gli stessi fatti come 0 e 1, una riga per ogni retta e una colonna per ogni punto. La somma per righe è $7 \cdot 3 = 21$, e anche quella per colonne. Ci sono inoltre $\binom{7}{2} = 21$ coppie di punti, e ogni coppia sta su una retta. Quel terzo 21 è un conteggio della stessa tabella, eseguito in modo diverso.

::: figure fig:dbc-opening {fig=d11-dbc-opening}
Primo riquadro: il piano di Fano, con sette punti e sette rette. Le rette sono i tre lati del triangolo, le sue tre mediane e la circonferenza per i punti medi dei lati. Secondo riquadro: la sua matrice di incidenza, una riga per ogni retta e una colonna per ogni punto. Ogni riga e ogni colonna contiene tre 1, e la tabella ne contiene 21.
:::

Il doppio conteggio è apparso nel Capitolo 1 di D1 come metodo per dimostrare identità. A livello olimpico dimostra disuguaglianze. Un membro del conteggio è esatto e l'altro è una stima. Ogni coppia di giudici concorda al massimo $k$ volte. Ogni coppia di punti ha al massimo un vicino comune. Ogni catena contiene al massimo un insieme di una famiglia. Quando mettiamo insieme i due membri, la stima su uno di essi diventa una stima per l'intero problema.

La Sezione 1 richiama il metodo e scrive un sistema di insiemi come tabella di 0 e 1. La Sezione 2 conta coppie all'interno degli insiemi e usa la convessità di $\binom{x}{2}$ per i giudici dell'IMO 1998. La Sezione 3 assegna un peso a ogni casella della tabella, per i punti fissi dell'IMO 1987. La Sezione 4 conta cammini di lunghezza 2 in un grafo e stima il numero di archi di un grafo senza 4-cicli. La Sezione 5 conta catene e circonferenze, per i teoremi di Sperner e di Erdős, Ko e Rado.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere un sistema di insiemi come matrice di incidenza e contarne gli 1 per righe, per colonne e per coppie;
- ricavare i conteggi $nr = mk$ e $\lambda \binom{n}{2} = m \binom{k}{2}$ di un sistema di insiemi e usarli per dimostrare che un sistema non può esistere;
- usare la convessità di $\binom{x}{2}$ per trasformare un conteggio di coppie in una stima, come nel Problema 2 dell'IMO 1998;
- risolvere il Problema 1 dell'IMO 1987 contando le coppie formate da una permutazione e un suo punto fisso, e interpretare il conteggio come un valore atteso;
- contare i cammini di lunghezza 2 di un grafo in due modi e dimostrare la stima di Mantel e la stima per i grafi senza 4-cicli;
- dimostrare la disuguaglianza di LYM con le catene e il teorema di Erdős-Ko-Rado con la circonferenza di Katona.

## Prerequisiti

Ti servono il [[double-counting|doppio conteggio]] dal Capitolo 1 di D1 e i [[binomial-coefficient|coefficienti binomiali]] dal Capitolo 7 di F1. La Sezione 3 usa le [[permutation|permutazioni]], le [[derangement|dismutazioni]] e la [[cycle-decomposition|scomposizione in cicli]] dai Capitoli 2, 5 e 8 di D1, e il [[expectation-finite|valore atteso]] e le [[indicator-variable|variabili indicatrici]] del Capitolo 15 di D1. La Sezione 4 usa il [[vertex-degree|grado]] di un vertice, il lemma delle strette di mano e i [[complete-bipartite-graph|grafi bipartiti completi]] del Capitolo 9 di D1. La Sezione 5 usa l'[[power-set|insieme delle parti]] del Capitolo 4 di F1.
