---
title: Fattori e teorema di Petersen
source: content/D3-graph-theory/03-factors/index.md
source_hash: "29186275"
translator: agent
reviewed_by: ""
---

Sei squadre giocano un torneo. Ogni squadra incontra ogni altra una volta e gioca una partita in ogni turno. Quanti turni servono, e come si organizzano? Ogni turno è un accoppiamento perfetto di $K_6$, e i cinque turni della @fig:fctr-opening usano ogni arco una volta. Un calendario di questo tipo divide gli archi di un grafo in sottografi ricoprenti dello stesso tipo.

::: figure fig:fctr-opening {fig=d3-fctr-opening width=0.5}
Un girone all'italiana per sei squadre. Ogni colore è un turno, un accoppiamento perfetto di $K_6$. Il turno $i$ prende l'arco dal centro $5$ al vertice $i$ e gli archi $\{i - j, i + j\}$ modulo 5 per $j = 1, 2$.
:::

Questo capitolo studia questi sottografi ricoprenti, i fattori. Un 1-fattore è un accoppiamento perfetto e un 2-fattore è un insieme di cicli disgiunti che passano per tutti i vertici. Petersen dimostrò nel 1891 che un grafo cubico privo di ponti ha un 1-fattore e che ogni grafo regolare di grado pari ha un 2-fattore. Noi dimostriamo entrambi i risultati, in forme più forti, e poi il teorema di Sumner sui grafi privi di artigli. Alla fine il gadget di Tutte trasforma la ricerca di un sottografo con gradi assegnati nella ricerca di un accoppiamento perfetto.

## Obiettivi

Dopo questo capitolo potrai:

- dividere $K_{2n}$ e un grafo bipartito regolare in accoppiamenti perfetti;
- dimostrare che un grafo regolare con abbastanza connettività per archi ha un accoppiamento perfetto che contiene, o evita, archi scelti prima;
- trovare un 2-fattore di un grafo regolare di grado pari a partire da un circuito euleriano, e dividere $K_{2k+1}$ in cicli hamiltoniani;
- usare l'artiglio per dimostrare che un grafo ha un accoppiamento perfetto;
- trasformare una questione su un $f$-fattore in una questione su un accoppiamento perfetto e risolverla con l'algoritmo dei fiori.

## Prerequisiti

Da D1 ti servono [[regular-graph|grafi regolari]], [[eulerian-circuit|circuiti euleriani]] (@thm:euler-trail), il teorema di Hall e il @cor:match-regular, il teorema di Petersen (@thm:match-petersen) e il girone all'italiana della @prop:col-round-robin. Dal Capitolo 1 ti serve la [[k-edge-connected-graph|connettività per archi]]. Dal Capitolo 2 ti servono il teorema di Tutte (@thm:gmat-tutte) e l'algoritmo dei fiori (@alg:gmat-blossom).
