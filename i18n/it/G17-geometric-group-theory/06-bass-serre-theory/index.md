---
title: "Teoria di Bass-Serre"
source: content/G17-geometric-group-theory/06-bass-serre-theory/index.md
source_hash: "594d0cfe"
translator: agent
reviewed_by: ""
---

Nella @fig:bsth-opening tre gruppi agiscono su alberi e i grafi quoziente, sotto gli alberi, sono piccoli. Il grafo quoziente da solo non restituisce il gruppo. Ma se scriviamo anche gli stabilizzatori dei suoi vertici e lati, allora riotteniamo tutto il gruppo.

::: figure fig:bsth-opening {fig=g17-bsth-opening width=1.0}
Tre gruppi agiscono su alberi. Sotto ogni albero c'è il suo grafo quoziente. Per $D_\infty$ i vertici vuoti sono i punti medi dei lati originali.
:::

La teoria dà forme normali per gli amalgami e per i gruppi $BS(m, n)$, e descrive i loro sottogruppi. Con l'albero del Capitolo 5 dimostra il teorema di Stallings: un gruppo finitamente generato con più di un'estremità si spezza su un gruppo finito. Alla fine incontriamo gruppi che non si spezzano affatto.

## Obiettivi

Dopo questo capitolo potrai:

- determinare il grafo quoziente e gli stabilizzatori di un'azione su un albero;
- stabilire con le forme normali e con il lemma di Britton se una parola è $1$;
- scrivere un gruppo che agisce su un albero come amalgama, estensione HNN o grafo di gruppi;
- scrivere una matrice di $SL(2, \mathbb{Z})$ come parola in due generatori di ordine finito;
- dimostrare che un gruppo fissa un vertice di ogni albero.

## Prerequisiti

Servono gli alberi e gli alberi massimali (@def:svk-graph, @def:svk-maximal-tree), gli amalgami (@def:svk-amalgam), le presentazioni (@def:pres-presentation) e i gruppi della @sec:wmet-gallery. La Sezione 6.7 usa i tagli e l'albero strutturale del Capitolo 5 (@thm:gend-structure-tree). Come sempre, i gruppi agiscono a sinistra e $[x, y] = xyx^{-1}y^{-1}$.
