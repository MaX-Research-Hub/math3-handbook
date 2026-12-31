---
title: Riepilogo
source: content/G3-curves-and-surfaces/02-global-plane-curves/summary.md
source_hash: "24bee43d"
translator: agent
reviewed_by: ""
---

- Una curva piana parametrizzata per lunghezza d'arco soddisfa $\mathbf{T}' = \kappa_s J\mathbf{T}$, dove $J$ è la rotazione di $\pi/2$. Con un parametro qualsiasi $\kappa_s = \det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'')/\lVert \boldsymbol{\gamma}' \rVert^3$ (@def:gpc-signed-curvature, @prop:gpc-signed-formula).
- Un campo vettoriale unitario continuo lungo una curva ha una funzione angolo continua, unica a meno di un multiplo di $2\pi$ (@thm:gpc-lifting). La derivata dell'angolo del versore tangente è $\kappa_s$, e $\kappa_s$ determina una curva piana a meno di un moto rigido proprio (@prop:gpc-angle-derivative, @thm:gpc-plane-fundamental).
- L'indice di rotazione di una curva chiusa è la variazione della sua funzione angolo divisa per $2\pi$. È un numero intero, uguale a $\frac{1}{2\pi}\int_0^L \kappa_s\,ds$, e non cambia in un'omotopia regolare (@thm:gpc-rotation-integer, @prop:gpc-homotopy-invariant). Per il teorema di Whitney-Graustein è l'unico invariante dell'omotopia regolare (@thm:gpc-whitney-graustein).
- Una curva chiusa semplice ha indice di rotazione $\pm 1$ (@thm:gpc-hopf). Se ci sono angoli, la somma dell'integrale di $\kappa_s$ e degli angoli esterni è $\pm 2\pi$ (@thm:gpc-hopf-piecewise).
- Una curva chiusa semplice è convessa esattamente quando $\kappa_s$ non cambia segno (@thm:gpc-convex). Una curva chiusa nello spazio ha curvatura totale almeno $2\pi$, con uguaglianza per le curve piane convesse (@thm:gpc-fenchel), e una curva annodata ha curvatura totale maggiore di $4\pi$ (@thm:gpc-fary-milnor).
- Una curva chiusa semplice di lunghezza $L$ racchiude un'area $A \le L^2/4\pi$, con uguaglianza solo per una circonferenza (@thm:gpc-isoperimetric). Il poligono regolare di $n$ lati ha rapporto $\pi/(n\tan(\pi/n))$, che cresce verso $1$ (@prop:gpc-polygons).
- Un ovale di classe $C^3$ ha almeno quattro vertici, cioè punti dove $\kappa_s' = 0$ (@thm:gpc-four-vertex). Ogni funzione continua sulla circonferenza con almeno due massimi locali e due minimi locali è la curvatura di una curva chiusa semplice (@thm:gpc-dahlberg).
- Da punti campionati si ottengono angoli di rotazione, un indice di rotazione, un'area e un rapporto isoperimetrico. L'indice è sbagliato quando la curva ruota di $\pi$ o più tra due campioni (@alg:gpc-angle, @alg:gpc-rotation-index, @alg:gpc-isoperimetric).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\kappa_{s}(s)$ | la curvatura orientata di una curva piana nel parametro $s$ | @sec:gpc-signed |
| $\theta(s)$ | una funzione angolo del versore tangente di una curva piana | @sec:gpc-signed |
