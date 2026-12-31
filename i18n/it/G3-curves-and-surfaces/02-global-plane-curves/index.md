---
title: "Curve piane nel loro insieme: indice di rotazione, disuguaglianza isoperimetrica e teorema dei quattro vertici"
source: content/G3-curves-and-surfaces/02-global-plane-curves/index.md
source_hash: "ead557b9"
translator: agent
reviewed_by: ""
---

Le tre curve chiuse della @fig:gpc-opening sono un'ellisse, una figura a otto e una limaçon con un laccio interno. Percorri ognuna di esse una volta e osserva la direzione della tangente. Sull'ellisse compie un giro, sulla figura a otto ruota a sinistra e poi a destra della stessa quantità, e sulla limaçon compie due giri. Il numero di giri è l'indice di rotazione della curva. È un numero intero, non cambia quando la curva si deforma passando per curve chiuse regolari e per una curva chiusa semplice vale $\pm 1$.

::: figure fig:gpc-opening {fig=g3-gpc-opening width=1.0}
Un'ellisse, una figura a otto e la limaçon $r = \frac12 + \cos t$, ognuna con il suo versore tangente in alcuni punti. Sotto ogni curva le stesse tangenti partono da un punto, con lunghezze che crescono lungo la curva, e una spirale chiara unisce le punte di tutte le tangenti. La tangente compie un giro sull'ellisse, nessuno in totale sulla figura a otto e due sulla limaçon.
:::

Il Capitolo 1 ha esaminato una curva vicino a un punto. Questo capitolo esamina una curva piana chiusa nel suo insieme. Una curva piana ha una curvatura orientata e il suo integrale su una curva chiusa conta i giri della tangente. Con la curvatura orientata dimostriamo il teorema di Hopf sulla rotazione delle tangenti e un criterio di convessità basato sul segno della curvatura. Vengono poi il limite di Fenchel per la curvatura totale di una curva nello spazio, la disuguaglianza isoperimetrica e il teorema dei quattro vertici. L'ultima sezione calcola indici di rotazione e rapporti isoperimetrici a partire da punti campionati.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare la curvatura orientata di una curva piana con un parametro qualsiasi e ricostruire una curva dalla sua curvatura orientata;
- dimostrare che un campo vettoriale unitario continuo lungo una curva ha una funzione angolo continua;
- definire e calcolare l'indice di rotazione di una curva chiusa e dimostrare che è un numero intero;
- dimostrare il teorema della rotazione delle tangenti con l'applicazione secante, anche per curve con angoli;
- dimostrare che una curva chiusa semplice è convessa esattamente quando la sua curvatura orientata non cambia segno, e che la curvatura totale di una curva chiusa nello spazio è almeno $2\pi$;
- dimostrare la disuguaglianza isoperimetrica $L^2 \ge 4\pi A$ e determinare le curve per cui vale l'uguaglianza;
- dimostrare il teorema dei quattro vertici per gli ovali;
- calcolare indici di rotazione, aree e rapporti isoperimetrici a partire da punti campionati, e indicare quando il calcolo non funziona.

## Che cosa ti serve

Dal Capitolo 1 ti servono la [[curvature|curvatura]] di una curva e la sua formula con un parametro qualsiasi (@eq:scv-kappa-tau-any), i moti rigidi (@def:scv-rigid-motion) e la ricostruzione di una curva dalla sua curvatura. Da N2 ti servono le [[regular-curve|curve regolari]], la [[arc-length|lunghezza d'arco]] e le curve con [[unit-speed|velocità unitaria]], e la curvatura orientata di una curva piana (@eq:cur-signed-curvature). Ti servono anche le [[closed-curve|curve chiuse]] e le [[simple-closed-curve|curve chiuse semplici]], il [[winding-number|numero di avvolgimento]] (@thm:winding-integer), il [[jordan-curve-theorem|teorema di Jordan sulle curve]] (@thm:jordan-curve), il [[greens-theorem|teorema di Green]] e l'area come integrale curvilineo (@prop:area-line-integral), e gli [[convex-set|insiemi convessi]]. Da N1 ti servono il teorema dei valori intermedi (@thm:intermediate-value) e la [[uniform-continuity|continuità uniforme]]. Da A1 ti servono le [[orthogonal-matrix|matrici ortogonali]].
