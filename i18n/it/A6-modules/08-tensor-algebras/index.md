---
title: Algebre tensoriali, simmetriche ed esterne
source: content/A6-modules/08-tensor-algebras/index.md
source_hash: "316829bf"
translator: agent
reviewed_by: ""
---

Questo capitolo riunisce tutte le potenze tensoriali $M \otimes \dots \otimes M$ di un modulo $M$ in un'unica algebra $T(M)$, il cui prodotto scrive un tensore dopo l'altro. Per $M = R^2$ con base $x, y$, i prodotti sono le parole in $x$ e $y$, e $xy \neq yx$ (@fig:talg-opening). Ponendo $xy = yx$ si ottiene l'anello dei polinomi $R[x, y]$. Ponendo $x^2 = 0$ si ottiene l'algebra esterna, che dà il determinante e gli ideali di Fitting su un anello commutativo qualsiasi. Ponendo $x^2 = q(x)$ si ottengono le algebre di Clifford, tra cui $\mathbb{C}$ e i quaternioni.

::: figure fig:talg-opening {fig=a6-talg-opening width=0.95}
L'algebra tensoriale di $R^2$. La riga $k$ contiene le $2^k$ parole di lunghezza $k$, una base di $T^k(R^2)$. Le frecce mostrano il prodotto $x \cdot yx = xyx$.
:::

## Obiettivi

Dopo questo capitolo saprai:

- usare la proprietà universale dell'algebra tensoriale e dell'algebra libera;
- calcolare in $S(M)$ e $\Lambda(M)$, anche quando $M$ non è libero;
- usare il determinante su un anello commutativo: l'aggiunta, il teorema di Cayley-Hamilton e gli endomorfismi suriettivi;
- calcolare gli ideali di Fitting a partire da una matrice di presentazione;
- calcolare in un'algebra di Clifford.

## Prerequisiti

Servono il [[tensor-product-modules|prodotto tensoriale di moduli]] e le [[algebra-over-ring|algebre]] (@def:tnsm-tensor-product, @def:tnsm-algebra), gli [[polynomial-ring|anelli dei polinomi]] (@prop:pring-universal), le [[module-presentation|matrici di presentazione]] (@def:modh-presentation), l'[[exterior-algebra|algebra esterna]] di uno spazio vettoriale (@thm:wedge-basis), le [[quadratic-form-field|forme quadratiche]], il determinante e l'aggiunta di A1 (@prop:adjugate).
