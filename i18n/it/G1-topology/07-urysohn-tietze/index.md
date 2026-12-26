---
title: Il lemma di Urysohn e il teorema di prolungamento di Tietze
source: content/G1-topology/07-urysohn-tietze/index.md
source_hash: "01a21253"
translator: agent
reviewed_by: ""
---

In uno spazio metrico una formula dà una funzione continua che vale $0$ su un insieme chiuso e $1$ su un altro. In uno spazio normale non c'è una distanza, ma funzioni di questo tipo ci sono comunque. La @fig:ury-opening ne mostra una, costruita su una griglia di pixel con il metodo di questo capitolo: il colore passa dal bianco sul disco $A$ alla tinta più scura attorno all'insieme $B$.

::: figure fig:ury-opening {fig=g1-ury-opening width=0.95}
Una funzione $f$ con $f = 0$ su un disco $A$ e $f = 1$ su un insieme $B$ formato da un disco piccolo e un anello, prodotta dal programma dell'@alg:ury-dyadic con profondità $3$. Ogni pixel ha il colore del suo valore $k/8$, dal bianco per $0$ alla tinta più scura per $1$. L'insieme $B$ è grigio. Due pixel vicini differiscono al massimo di $1/8$.
:::

Il lemma di Urysohn dice che in uno spazio normale due insiemi chiusi disgiunti hanno una funzione di questo tipo. Trasforma la separazione con aperti in separazione con funzioni, e così porta l'analisi reale nella topologia generale. In questo capitolo ne vengono tre risultati. Il teorema di Tietze prolunga le funzioni reali continue da un insieme chiuso a tutto lo spazio. Le partizioni dell'unità scompongono una funzione in pezzi che stanno sugli insiemi di un ricoprimento aperto finito, e permettono di immergere ogni varietà compatta in qualche $\mathbb{R}^N$. Gli spazi completamente regolari, in cui punti e insiemi chiusi hanno funzioni separanti, sono esattamente i sottospazi dei cubi $[0, 1]^J$.

## Obiettivi

Dopo questo capitolo saprai:

- costruire una funzione continua a partire da una famiglia di aperti uno dentro l'altro, indicizzata dai razionali diadici;
- dimostrare il lemma di Urysohn e il suo inverso;
- prolungare le funzioni continue, limitate o no, definite su un insieme chiuso di uno spazio normale;
- costruire una partizione dell'unità per un ricoprimento aperto finito di uno spazio normale e usarla per immergere una varietà compatta in $\mathbb{R}^N$;
- collocare uno spazio nell'ordine metrizzabile, normale, completamente regolare, regolare, di Hausdorff, con un esempio a ogni passo.

## Prerequisiti

Da N3 ti servono la funzione $d(x, A)/(d(x, A) + d(x, B))$ di uno spazio metrico e la dimostrazione del teorema di Tietze per gli spazi metrici (@prop:mcont-urysohn, @exr:mcont-tietze). Da F3 ti serve il cardinale $\mathfrak{c}$ per un esercizio (@prop:crd-continuum). Dai Capitoli da 1 a 6 ti servono le chiusure, la continuità in un punto, il criterio della sottobase, il lemma di incollamento, le immersioni, i prodotti, gli spazi compatti di Hausdorff e gli spazi normali (@def:tsp-closure, @def:tmap-continuous-at, @prop:tmap-subbasis-test, @thm:tmap-pasting, @def:tmap-embedding, @def:spq-product, @thm:tcpt-homeomorphism, @def:sax-normal, @prop:sax-regular-nbhd).
