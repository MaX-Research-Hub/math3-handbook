---
title: Grafici e forma locale
source: content/G3-curves-and-surfaces/06-gauss-curvature/02-gcv-graphs.md
source_hash: "0d325618"
translator: agent
reviewed_by: ""
---

Vicino a ogni punto una superficie è un grafico sopra il suo piano tangente (@prop:rsf-local-graph). Così le formule per un grafico descrivono tutte le superfici vicino a un punto e, in un punto critico dell'altezza, hanno una forma breve.

## Le curvature di un grafico

::: proposition prop:gcv-graph (Curvature di un grafico)
Sia $h$ una funzione liscia su un insieme aperto di $\mathbb{R}^2$, e sia $\mathbf{x}(u, v) = (u, v, h(u, v))$ con la normale della carta $\mathbf{N} = (-h_u, -h_v, 1)/w$, dove $w = \sqrt{1 + h_u^2 + h_v^2}$. Allora
$$ K = \frac{h_{uu}h_{vv} - h_{uv}^2}{w^4} , \qquad H = \frac{(1 + h_v^2)\,h_{uu} - 2h_uh_v\,h_{uv} + (1 + h_u^2)\,h_{vv}}{2w^3} . $$ {#eq:gcv-graph}
In un [[critical-point-rn|punto critico]] di $h$, $K$ è il [[determinant|determinante]] della [[hessian-matrix|matrice hessiana]] di $h$, e $H$ è la metà della sua traccia.
:::

::: proof
Da $\mathbf{x}_u = (1, 0, h_u)$ e $\mathbf{x}_v = (0, 1, h_v)$ otteniamo $E = 1 + h_u^2$, $F = h_uh_v$, $G = 1 + h_v^2$, e $EG - F^2 = 1 + h_u^2 + h_v^2 = w^2$. Per l'@exr:gmap-graph, $e = h_{uu}/w$, $f = h_{uv}/w$ e $g = h_{vv}/w$. Sostituiamo questi valori nell'@eq:gcv-formulas. In un punto critico $h_u = h_v = 0$ e $w = 1$.
:::

::: lean prop:gcv-graph
:::

La @fig:gcv-graph mostra il grafico di $h(x, y) = x^2/2 - y^2/2 + x^3/3$. La sua matrice hessiana è $\operatorname{diag}(1 + 2x, -1)$, quindi $K = -(1 + 2x)/w^4$. L'origine è un punto critico con $K = -1$. La superficie incontra il piano tangente $z = 0$ nell'origine secondo una curva, e lì vicino le curve di livello di $h$ assomigliano a quelle della sua parte quadratica.

::: figure fig:gcv-graph {fig=g3-gcv-graph width=1.0}
A sinistra: il grafico di $h(x, y) = x^2/2 - y^2/2 + x^3/3$, e la curva in cui incontra il suo piano tangente $z = 0$ nell'origine (spessa). A destra: le curve di livello $h = c$ (linea continua) e quelle della parte quadratica $x^2/2 - y^2/2$ (tratteggiate), per $c = 0, \pm 0.15, \pm 0.3$. Vicino al punto critico coincidono al secondo ordine.
:::

## La forma locale

Il segno di $K$ decide da quale lato del piano tangente sta la superficie vicino a un punto. La @fig:gcv-three-shapes mostra i tre casi.

::: figure fig:gcv-three-shapes {fig=g3-gcv-three-shapes width=1.0}
Tre grafici con il piano tangente $z = 0$ nell'origine. A sinistra: il paraboloide $z = (x^2 + y^2)/2$, con $K = 1$, sta da un solo lato. Al centro: la sella $z = (x^2 - y^2)/2$, con $K = -1$, sta su tutti e due i lati. A destra: il cilindro $z = x^2/2$, con $K = 0$, tocca il piano lungo una retta.
:::

::: theorem thm:gcv-local-shape (Il segno di K e il piano tangente)
Sia $\mathbf{p}$ un punto di $S$, e sia $P = \mathbf{p} + T_{\mathbf{p}}S$ il piano tangente in $\mathbf{p}$.

1. Se $K(\mathbf{p}) > 0$, allora $\mathbf{p}$ ha un intorno $V$ in $S$ tale che tutti i punti di $V$ diversi da $\mathbf{p}$ stanno strettamente da un lato di $P$. È il lato verso cui punta $\mathbf{N}(\mathbf{p})$ quando $H(\mathbf{p}) > 0$, e l'altro lato quando $H(\mathbf{p}) < 0$.
2. Se $K(\mathbf{p}) < 0$, allora ogni intorno di $\mathbf{p}$ in $S$ ha punti strettamente su tutti e due i lati di $P$.
:::

::: proof
Scegliamo le coordinate come nella @prop:gmap-height, con $\mathbf{p} = \mathbf{0}$, $T_{\mathbf{p}}S$ il piano $xy$ e $\mathbf{N}(\mathbf{p}) = (0, 0, 1)$. Vicino a $\mathbf{p}$ la superficie è un grafico $z = h(x, y)$ con $h(0, 0) = 0$ e $\nabla h(0, 0) = \mathbf{0}$. Un punto $(x, y, h(x, y))$ sta dal lato di $\mathbf{N}(\mathbf{p})$ quando $h(x, y) > 0$. Per la @prop:gcv-graph, la matrice hessiana $\operatorname{Hess} h(0, 0)$ ha determinante $K(\mathbf{p})$ e traccia $2H(\mathbf{p})$.

Se $K(\mathbf{p}) > 0$, tutti e due gli autovalori della matrice hessiana hanno lo stesso segno, quello di $H(\mathbf{p})$. Quindi la matrice hessiana è definita positiva quando $H(\mathbf{p}) > 0$, e per il @thm:second-derivative-test-rn la funzione $h$ ha un minimo locale stretto, uguale a $0$, nell'origine. Allora $h > 0$ vicino all'origine, tranne nell'origine stessa. Quando $H(\mathbf{p}) < 0$ la matrice hessiana è definita negativa, e nello stesso modo $h < 0$ vicino all'origine.

Se $K(\mathbf{p}) < 0$, gli autovalori hanno segni opposti e la matrice hessiana è indefinita. Per la parte 3 del @thm:second-derivative-test-rn esistono direzioni lungo cui $h > 0$ e direzioni lungo cui $h < 0$, in punti vicini quanto vogliamo all'origine.
:::

Il teorema non dice nulla quando $K(\mathbf{p}) = 0$, e tutti i casi si presentano. La superficie $z = x^4 + y^4$ ha un punto piano nell'origine e sta sopra il suo piano tangente. La superficie $z = y^2 + x^3$ ha un punto parabolico nell'origine, e assume tutti e due i segni sull'asse $x$. La sella della scimmia $z = x^3 - 3xy^2$ della @fig:gmap-monkey ha un punto piano e assume tutti e due i segni in sei settori. Il cilindro della @fig:gcv-three-shapes sta da un lato e tocca il suo piano tangente lungo tutta una retta.

Un punto di $S$ dove $K > 0$ è ellittico, e lì vicino $S$ assomiglia a una calotta. Così una superficie con $K > 0$ in tutti i punti si piega ovunque dalla stessa parte, come una sfera. Una superficie con $K < 0$ in tutti i punti è una sella in ogni punto. Non contiene calotte, e quindi in nessun punto può toccare un piano restando da un solo lato.

::: check chk:gcv-graphs
1. Calcola $K$ e $H$ del grafico $z = x^2 + xy + 2y^2$ nell'origine, e stabilisci da quale lato del suo piano tangente sta vicino all'origine.
2. Dimostra che $(\pi/2, \pi/2)$ e $(0, 0)$ sono punti critici di $h(x, y) = \sin x \sin y$, e calcola $K$ nei due punti del suo grafico.
:::
