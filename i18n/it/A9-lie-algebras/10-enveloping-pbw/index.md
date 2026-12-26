---
title: L'algebra inviluppante universale e il teorema PBW
source: content/A9-lie-algebras/10-enveloping-pbw/index.md
source_hash: "bb9c8be7"
translator: agent
reviewed_by: ""
---

In un'algebra di Lie $L$ c'è una parentesi $[x, y]$ ma non un prodotto $xy$. Su un modulo di $L$ gli elementi agiscono tramite applicazioni lineari, e queste si possono moltiplicare. Questo capitolo costruisce un'algebra associativa $U(L)$ che racchiude i prodotti di tutti i moduli in una volta sola (@fig:pbw-opening).

::: figure fig:pbw-opening {fig=a9-pbw-opening width=0.95}
Due quozienti dell'algebra tensoriale $T(L)$. A sinistra la relazione $xy = yx$ dà l'algebra simmetrica $S(L)$, i polinomi. A destra la relazione $xy = yx + [x, y]$ dà l'algebra inviluppante universale $U(L)$. Per $\mathfrak{sl}_2$ entrambe hanno lo stesso numero di monomi di base in ogni grado.
:::

Il teorema di Poincaré, Birkhoff e Witt dice che $U(L)$ è grande quanto può essere. Ha una base di monomi ordinati, come un'algebra di polinomi, benché il suo prodotto non sia commutativo.

## Obiettivi

Dopo questo capitolo saprai:

- definire l'algebra inviluppante universale $U(L)$, dimostrarne la proprietà universale, e trasformare i moduli su $L$ in moduli sinistri su $U(L)$ e viceversa;
- filtrare un'algebra, trovare la sua algebra graduata associata, e confrontare $\operatorname{gr} U(L)$ con l'algebra simmetrica $S(L)$;
- dimostrare il teorema di Poincaré-Birkhoff-Witt su un campo qualsiasi e in qualsiasi dimensione;
- portare un elemento di $U(\mathfrak{sl}_2)$ nella base $f^a h^b e^c$, e dimostrare che il centro di $U(\mathfrak{sl}_2)$ è un anello di polinomi in una variabile;
- costruire l'algebra di Lie libera su un insieme, e trovare le dimensioni delle sue parti omogenee mediante la formula di Witt;
- presentare un'algebra di Lie tramite generatori e relazioni;
- trovare nuovi elementi centrali di $U(\mathfrak{sl}_2)$ in caratteristica $p$.

## Prerequisiti

Dal Capitolo 1 servono [[lie-subalgebra|sottoalgebre]], [[lie-ideal|ideali]] e [[quotient-lie-algebra|quozienti]], [[lie-algebra-homomorphism|omomorfismi]], [[lie-module|moduli]] e l'applicazione $\operatorname{ad} x$. Dal Capitolo 2 servono i moduli $V(m)$ di $\mathfrak{sl}_2$ e l'operatore $c$. Da «Moduli» servono [[left-module|moduli sinistri]] e l'[[weyl-algebra|algebra di Weyl]] (Capitolo 1) e il prodotto tensoriale di due algebre (Capitolo 5). Dal Capitolo 8 di «Moduli» servono l'[[tensor-algebra|algebra tensoriale]], l'[[free-algebra|algebra libera]] e l'[[symmetric-algebra|algebra simmetrica]]. La Sezione 10.7 riprende le [[group-presentation|presentazioni]] di gruppi da «Gruppi», Capitolo 11.

## Convenzioni

In questo capitolo $k$ è un campo qualsiasi, e una sezione dice quando le serve qualcosa in più. Qui un'algebra di Lie può avere dimensione infinita, perché le algebre di Lie libere della Sezione 10.6 ce l'hanno. Un'algebra è un'algebra associativa su $k$ con un elemento identità $1$, e un omomorfismo di algebre manda $1$ in $1$. Scriviamo $[a, b] = ab - ba$ in ogni algebra associativa. Per la @prop:lalg-associative così l'algebra diventa un'algebra di Lie.
