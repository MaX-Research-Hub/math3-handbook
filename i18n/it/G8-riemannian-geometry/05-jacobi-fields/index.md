---
title: Campi di Jacobi e punti coniugati
source: content/G8-riemannian-geometry/05-jacobi-fields/index.md
source_hash: "4f66fd84"
translator: agent
reviewed_by: ""
---

In questo capitolo $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$, quindi la sfera unitaria ha curvatura $+1$. Due persone partono dallo stesso punto e camminano lungo geodetiche le cui direzioni differiscono di un angolo piccolo. Su una sfera si incontrano di nuovo dopo mezzo giro. Su un piano non si incontrano mai e la distanza tra loro cresce come la lunghezza del percorso. Su un piano iperbolico cresce esponenzialmente (@fig:jac-opening).

::: figure fig:jac-opening {fig=g8-jac-opening width=1.0}
Il settore tra due geodetiche con angolo $\varepsilon = \frac{1}{2}$. (a) Sulla sfera unitaria il settore si chiude nel punto antipodale. (b) I settori dei tre modelli di piano, distesi nel piano lungo la loro linea mediana. L'altezza in $r$ è la lunghezza $\frac{1}{2} \sin r$, $\frac{1}{2} r$ oppure $\frac{1}{2} \sinh r$ dell'arco.
:::

Questo capitolo trova l'equazione per la distanza tra geodetiche vicine. È lineare e la curvatura è il suo unico coefficiente. Quindi la curvatura decide se le geodetiche da un punto si ricongiungano, quanto sono grandi le palle e quali metriche coincidono vicino a un punto.

## Obiettivi

Dopo questo capitolo potrai:

- scrivere e risolvere l'equazione di Jacobi negli spazi a curvatura costante e in $\mathbb{C}P^n$;
- calcolare la derivata di $\exp_p$ con campi di Jacobi;
- trovare punti coniugati e le loro molteplicità;
- dimostrare che non ce ne sono se $K \le 0$;
- limitare la densità di volume in coordinate polari con la curvatura di Ricci;
- decidere con il teorema di Cartan se due metriche sono isometriche vicino a due punti;
- trovare i punti focali di una sottovarietà di $\mathbb{R}^n$.

## Prerequisiti

Il Capitolo 2: la derivata covariante lungo una curva (@thm:lcc-along-curve) e il [[parallel-transport|trasporto parallelo]]. Capitolo 3: il flusso geodetico (@thm:rgeo-geodesic-flow), l'applicazione esponenziale (@def:rgeo-exp) e il lemma di Gauss (@thm:rgeo-gauss-lemma). Capitolo 4: il [[riemann-curvature-tensor|tensore di curvatura]] con le sue simmetrie, la [[sectional-curvature|curvatura sezionale]] e la [[ricci-curvature|curvatura di Ricci]]. Da G3: coordinate polari su una superficie (@thm:geo-jacobi-polar). Da G4: flussi e campi di Killing.
