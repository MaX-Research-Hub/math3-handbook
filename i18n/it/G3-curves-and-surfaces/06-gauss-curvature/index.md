---
title: "Curvatura gaussiana e curvatura media"
source: content/G3-curves-and-surfaces/06-gauss-curvature/index.md
source_hash: "64920aa4"
translator: agent
reviewed_by: ""
---

L'operatore di forma del Capitolo 5 è un'applicazione autoaggiunta di ogni piano tangente. I suoi due autovalori, le curvature principali, descrivono come si piega la superficie in due direzioni. Due loro funzioni simmetriche sono spesso più utili della coppia: il [[determinant|determinante]] $K = k_1k_2$ e metà della [[trace|traccia]] $H = (k_1 + k_2)/2$. Sono lisce dove le curvature principali non lo sono, e i loro segni indicano la forma della superficie vicino a un punto. La @fig:gcv-opening mostra una gobba con $K > 0$ sulla calotta e $K < 0$ sulla falda.

::: figure fig:gcv-opening {fig=g3-gcv-opening width=0.75}
La gobba $z = 1.8\,e^{-x^2 - y^2}$. I due colori mostrano il segno della curvatura gaussiana. Sulla calotta è positiva e i punti sono ellittici. Sulla falda è negativa e i punti sono iperbolici. Sulla circonferenza dove si incontrano (spessa) $K = 0$, e i punti sono parabolici.
:::

Il numero $K$ è la curvatura gaussiana e $H$ è la curvatura media. Gauss definì $K$ in modo diverso, come rapporto tra l'area spazzata dalle normali sulla sfera unitaria e l'area sulla superficie. Questo capitolo dimostra che le due definizioni coincidono. La curvatura media misura come varia l'area di una superficie quando si muove lungo le sue normali, e la formula di Steiner per le superfici parallele rende precisa questa frase. L'ultima sezione definisce tutte e due le curvature per una maglia di triangoli, che è il modo in cui un computer memorizza una superficie, e misura quanto bene approssimano quelle lisce.

## Obiettivi

Dopo questo capitolo saprai:

- definire la curvatura gaussiana e la curvatura media, calcolarle in una carta a partire dalle due forme fondamentali, e ricavarne le curvature principali;
- calcolare $K$ e $H$ per grafici e per superfici di rotazione, e usare il segno di $K$ per descrivere la superficie vicino a un punto;
- dimostrare che $K$ è il limite del rapporto tra l'area dell'immagine di Gauss e l'area, e calcolare curvature totali;
- dimostrare che ogni superficie compatta ha un punto ellittico, e concludere che nessuna superficie compatta ha $K \le 0$ oppure $H = 0$ in tutti i punti;
- calcolare le curvature di una superficie parallela e usare la formula di Steiner per l'area e il volume di un tubo;
- calcolare il difetto angolare e la formula della cotangente su una maglia triangolare, e misurare la loro velocità di convergenza.

## Che cosa ti serve

Ti servono l'operatore di forma (@def:gmap-shape-operator), la seconda forma fondamentale (@def:gmap-second-form), le curvature principali (@def:gmap-principal-curvatures) e le formule dell'@eq:gmap-det-trace del Capitolo 5, e l'area di una regione (@def:ffm-area) del Capitolo 4. Da N2 ti serve la [[hessian-matrix|matrice hessiana]] con il criterio della derivata seconda (@thm:second-derivative-test-rn), gli [[compact-set|insiemi compatti]] con il teorema di Weierstrass (@thm:extreme-value-rn) e il teorema del cambio di variabili (@thm:change-of-variables). Da A1 ti servono il [[determinant|determinante]], la [[trace|traccia]] e il [[characteristic-polynomial|polinomio caratteristico]] di una matrice $2 \times 2$.
