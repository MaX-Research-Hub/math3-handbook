---
title: Grafi orientati e tornei
source: content/D3-graph-theory/09-directed-graphs/index.md
source_hash: "0e9e88f0"
translator: agent
reviewed_by: ""
---

Cinque squadre giocano un girone all'italiana: ogni coppia di squadre gioca una volta e una delle due vince. Disegna una freccia dalla vincitrice alla perdente e ottieni un torneo, come nella @fig:dig-opening. Qual è la squadra migliore? La squadra con più vittorie non deve necessariamente battere tutte le altre. Ma batte direttamente ogni altra squadra, oppure batte una squadra che la batte. Una squadra così è un re, e ogni torneo ne ha uno.

::: figure fig:dig-opening {fig=d3-dig-opening width=0.42}
Un girone all'italiana di cinque squadre. Una freccia va dalla vincitrice alla perdente. La squadra $a$ vince tre partite ed è un re: raggiunge ogni altra squadra seguendo al più due frecce. La squadra $e$ vince una sola partita.
:::

Nel Capitolo 1 abbiamo definito i grafi orientati e li abbiamo usati per trovare cammini disgiunti. Questo capitolo li studia per se stessi. Un grafo orientato privo di cicli orientati ha un ordine lineare in cui tutti gli archi vanno in avanti. Un grafo orientato qualsiasi si scompone in componenti forti, e le componenti formano un grafo orientato privo di cicli orientati. I tornei hanno cammini hamiltoniani, e in un torneo fortemente connesso con $n$ vertici ogni vertice appartiene a cicli orientati di ogni lunghezza da 3 a $n$. Landau determinò quali successioni di vittorie sono possibili. Le lunghezze massime dei cammini orientati, al variare delle orientazioni di un grafo, danno il suo numero cromatico. Il teorema di Eulero per i grafi orientati costruisce le successioni di de Bruijn, e un'induzione trova un insieme di vertici vicino a tutti gli altri in ogni grafo orientato.

## Obiettivi

Dopo questo capitolo potrai:

- trovare un ordine topologico di un grafo orientato privo di cicli orientati, e le componenti forti di un grafo orientato qualsiasi con l'algoritmo di Tarjan;
- dimostrare il teorema di Robbins sulle orientazioni forti;
- dimostrare che ogni torneo ha un cammino hamiltoniano, e che un torneo fortemente connesso con $n$ vertici ha un ciclo di ogni lunghezza da 3 a $n$ passante per ogni vertice;
- dimostrare i teoremi di Landau sui re e sulle successioni di punteggi, e controllare se una successione data lo è;
- dimostrare il teorema di Gallai-Roy e il conteggio di Stanley delle orientazioni acicliche;
- costruire successioni di de Bruijn a partire da circuiti euleriani;
- trovare il nucleo di un grafo orientato privo di cicli orientati, e un seminucleo di un grafo orientato qualsiasi.

## Prerequisiti

Da D1 ti servono [[walk|passeggiate]], [[graph-path|cammini]] e [[graph-cycle|cicli]], la [[depth-first-search|visita in profondità]] (@alg:dfs), i [[bridge|ponti]], i [[eulerian-circuit|circuiti euleriani]] con il teorema di Eulero (@thm:euler-trail), il teorema di Hall (@thm:hall), il [[chromatic-number|numero cromatico]] (@def:chromatic-number) e le [[word|parole]] su un alfabeto. Dal Capitolo 1 ti servono i [[directed-graph|grafi orientati]] con i loro gradi (@def:kcon-directed-graph, @eq:kcon-directed-handshake) e le decomposizioni in orecchie chiuse (@thm:kcon-closed-ears). Dal Capitolo 5 ti servono il polinomio cromatico e il teorema di Stanley (@thm:vcol-stanley). Dal Capitolo 7 ti servono le [[graph-orientation|orientazioni]] (@def:lcol-orientation) e i [[digraph-kernel|nuclei]] (@def:lcol-kernel).
