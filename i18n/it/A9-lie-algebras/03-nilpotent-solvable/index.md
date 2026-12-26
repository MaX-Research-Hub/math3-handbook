---
title: Algebre nilpotenti e risolubili, teoremi di Engel e di Lie
source: content/A9-lie-algebras/03-nilpotent-solvable/index.md
source_hash: "5de6f8ae"
translator: agent
reviewed_by: ""
---

Il commutatore di due matrici $3 \times 3$ triangolari superiori ha zeri sulla diagonale. Commutatori successivi spingono gli elementi non nulli verso l'alto, e tre passaggi raggiungono $0$ (@fig:nsol-opening). In questo capitolo trasformiamo questo schema in due definizioni e ci chiediamo se sia sempre dovuto a matrici triangolari.

::: figure fig:nsol-opening {fig=a9-nsol-opening width=0.95}
Le forme di $\mathfrak{b}_3$ e dei termini della sua serie derivata. Le caselle ombreggiate sono gli elementi che possono essere diversi da zero. Ci sono $6$ caselle per $\mathfrak{b}_3$, $3$ caselle sopra la diagonale per $[\mathfrak{b}_3, \mathfrak{b}_3]$, la casella angolare per il termine successivo e nessuna casella alla fine.
:::

Il teorema di Engel afferma che un'algebra di Lie di matrici nilpotenti è strettamente triangolare superiore in una base opportuna. Il teorema di Lie afferma che su $\mathbb{C}$ un'algebra di Lie risolubile di matrici è triangolare superiore in una base opportuna.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare la serie derivata e la serie centrale discendente di un'algebra di Lie di matrici, e decidere se è risolubile o nilpotente;
- dimostrare che le algebre di Lie risolubili sono chiuse rispetto a sottoalgebre, quozienti ed estensioni, e che un'algebra di Lie di dimensione finita ha un radicale;
- dimostrare il teorema di Engel e usarlo per dimostrare che un'algebra di Lie di matrici nilpotenti è strettamente triangolare superiore in una qualche base;
- dimostrare il teorema di Lie su $\mathbb{C}$ mediante il lemma di invarianza, e trovare un autovettore comune di un'algebra risolubile seguendo i passaggi della dimostrazione;
- fornire gli esempi che mostrano dove il teorema di Lie non vale in caratteristica $p$ e su $\mathbb{R}$;
- elencare le algebre di Lie di dimensione $3$ su $\mathbb{C}$ secondo la dimensione dell'algebra derivata;
- dimostrare che $L/\operatorname{Rad} L$ è semisemplice e che un'algebra di Lie semisemplice non ha ideali abeliani non nulli.

## Prerequisiti

Dal Capitolo 1 servono ideali, quozienti e omomorfismi, il centro $Z(L)$, l'algebra derivata $[L, L]$, l'applicazione $\operatorname{ad} x$ e i moduli. Servono inoltre le algebre $\mathfrak{gl}(V)$, $\mathfrak{sl}_2$, $\mathfrak{b}_n$ e $\mathfrak{n}_n$, le algebre di Lie di dimensione $2$ e la semplicità di $\mathfrak{sl}_2$. Da «Gruppi», Capitolo 10, servono la [[derived-series|serie derivata]], i [[solvable-group|gruppi risolubili]], la [[lower-central-series|serie centrale discendente]] e i [[nilpotent-group|gruppi nilpotenti]]. Da «Algebra lineare avanzata» servono le [[flag|bandiere]], i [[invariant-subspace|sottospazi invarianti]] e gli [[triangularizable|operatori triangolarizzabili]] (Capitolo 4), gli [[quotient-space|spazi quoziente]] (Capitolo 2) e gli [[nilpotent-operator|operatori nilpotenti]] (Capitolo 5). Da «Algebra lineare» servono gli [[eigenvector|autovettori]] e la [[trace|traccia]].
