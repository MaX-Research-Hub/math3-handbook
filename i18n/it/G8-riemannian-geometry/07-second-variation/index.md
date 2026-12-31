---
title: La variazione seconda e il teorema di Bonnet-Myers
source: content/G8-riemannian-geometry/07-second-variation/index.md
source_hash: "04fb9ed1"
translator: agent
reviewed_by: ""
---

In questo capitolo $R(X, Y)Z = \nabla_X \nabla_Y Z - \nabla_Y \nabla_X Z - \nabla_{[X, Y]} Z$, quindi la sfera unitaria ha curvatura $+1$. Ogni arco di una circonferenza massima è una geodetica. Ma se è più lungo di metà circonferenza, possiamo spingere il suo punto medio da una parte e diventa più corto (@fig:svar-opening).

::: figure fig:svar-opening {fig=g8-svar-opening width=1.0}
(a) Un arco di lunghezza $L = 4$ sulla sfera unitaria, e tre curve con gli stessi estremi. L'altezza di una curva sopra l'arco è $\varepsilon \sin\frac{\pi t}{L}$, per $\varepsilon = 0.2$, $0.4$ e $0.6$. (b) Le loro lunghezze $3.985$, $3.941$ e $3.872$, sulla curva della lunghezza come funzione di $\varepsilon$. La parabola tratteggiata è il termine del secondo ordine $4 - 0.383 \, \varepsilon^2$.
:::

La variazione prima della lunghezza è $0$ per ogni geodetica. La variazione seconda vede la differenza, e la curvatura positiva la rende negativa. Quindi la curvatura positiva limita la lunghezza delle curve minime, e con questa le dimensioni dello spazio. In questo capitolo dimostriamo il teorema di Bonnet-Myers: una varietà completa con $\operatorname{Ric} \ge (n-1)k > 0$ è compatta, il suo diametro è al più $\pi/\sqrt{k}$, e il suo gruppo fondamentale è finito.

## Obiettivi

Dopo questo capitolo potrai:

- calcolare la variazione seconda dell'energia e della lunghezza, anche per estremi su sottovarietà;
- decidere con i punti coniugati fino a dove una geodetica è minima tra le curve vicine;
- trovare l'indice di una geodetica a partire dai suoi punti coniugati;
- trovare il luogo di taglio di un punto in spazi semplici, e usarlo per descrivere la varietà;
- dimostrare il teorema di Bonnet-Myers e usarlo per escludere metriche;
- dimostrare i teoremi di Synge e Frankel per la curvatura sezionale positiva;
- calcolare l'indice e i punti di taglio con un programma.

## Prerequisiti

Capitolo 2: il [[parallel-transport|trasporto parallelo]]. Capitolo 3: la variazione prima (@thm:rgeo-first-variation) e il lemma di Gauss (@thm:rgeo-gauss-lemma). Capitolo 4: [[sectional-curvature|curvatura sezionale]], [[ricci-curvature|curvatura di Ricci]] e la seconda forma fondamentale (@def:rcur-second-form). Capitolo 5: [[jacobi-field|campi di Jacobi]] e [[conjugate-point-geodesic|punti coniugati]]. Capitolo 6: il [[hopf-rinow-theorem|teorema di Hopf-Rinow]] (@thm:hori-hopf-rinow), i rivestimenti e il laccio minimo di una classe (@thm:hori-closed-geodesic). G5: il gruppo fondamentale e il rivestimento universale.
