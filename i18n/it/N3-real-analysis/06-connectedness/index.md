---
title: Connessione
source: content/N3-real-analysis/06-connectedness/index.md
source_hash: "9e204352"
translator: agent
reviewed_by: ""
---

Il teorema dei valori intermedi didi N1 dice che una funzione continua su un intervallo assume ogni valore compreso tra due dei suoi valori. La sua dimostrazione usava la completezza di $\mathbb{R}$, e non vale su un insieme con un buco, come $[0, 1] \cup [2, 3]$. Questo capitolo individua la proprietà dell'intervallo che sta alla base del teorema. Uno spazio è connesso quando non si spezza in due insiemi aperti non vuoti e disgiunti, come nella @fig:mcon-opening.

::: figure fig:mcon-opening {fig=n3-mcon-opening width=1}
A sinistra, un insieme connesso $A$ del piano. A destra, un insieme $B$ formato da due pezzi. I dischi tratteggiati $U$ e $V$ sono aperti e disgiunti, e ciascuno contiene un pezzo, quindi separano $B$, e $B$ non è connesso.
:::

Gli insiemi connessi di $\mathbb{R}$ sono gli intervalli, e le applicazioni continue mandano insiemi connessi in insiemi connessi. Insieme, questi due fatti danno il teorema dei valori intermedi in ogni spazio metrico. Ogni spazio si scompone nelle sue parti connesse più grandi, le componenti. In $\mathbb{Q}$, nell'insieme di Cantor e in $\mathbb{Q}_p$ queste parti sono punti singoli.

Una seconda forma della proprietà chiede che due punti qualsiasi siano uniti da un cammino, una funzione continua da $[0, 1]$. Questa forma è più forte, e le due forme coincidono per gli aperti di $\mathbb{R}^n$. Il capitolo si chiude con alcuni usi: la connessione distingue spazi come $\mathbb{R}$ e $\mathbb{R}^2$, oppure le lettere T, O e X, che nessun omeomorfismo può far coincidere.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un insieme è connesso, e trovare una separazione di un insieme che non lo è;
- dimostrare che gli insiemi connessi di $\mathbb{R}$ sono gli intervalli, e dedurne il teorema dei valori intermedi;
- usare immagini, unioni con un punto comune e chiusure per mostrare che degli insiemi sono connessi;
- trovare le componenti di un insieme, e le ε-componenti di un insieme finito con un programma;
- distinguere insiemi connessi e insiemi connessi per cammini, con la curva seno del topologo come esempio;
- usare la connessione e i punti di taglio per mostrare che due spazi non sono omeomorfi.

## Prerequisiti

Dal Capitolo 2 servono gli insiemi aperti e chiusi, la chiusura e gli insiemi aperti di un sottospazio (@def:mtop-open-set, @def:mtop-closed-set, @def:mtop-closure, @thm:mtop-closure-limits, @prop:mtop-relatively-open). Dal Capitolo 4 servono gli insiemi compatti e l'insieme di Cantor (@def:cpt-compact, @thm:cpt-cantor-set). Dal Capitolo 5 servono le applicazioni continue e gli omeomorfismi (@def:mcont-continuous, @thm:mcont-open-preimage, @def:mcont-homeomorphism, @def:mcont-topological-property). daDa N1 servono l'estremo superiore, gli intervalli e il teorema dei valori intermedi (@def:reals-supremum, @def:reals-interval, @thm:intermediate-value).
