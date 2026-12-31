---
title: Riepilogo
source: content/G3-curves-and-surfaces/11-minimal-surfaces/summary.md
source_hash: "7acedc74"
translator: agent
reviewed_by: ""
---

- La variazione normale di una regione con $\varphi$ cambia l'area con velocità $-2\iint H\varphi\sqrt{EG - F^2} \, du \, dv$ (@thm:msf-first-variation). Quindi una superficie è critica per l'area esattamente quando $H = 0$, e queste sono le superfici minime (@def:msf-minimal-surface, @cor:msf-critical). Un grafico $z = h(x, y)$ è minimo esattamente quando $(1 + h_y^2)h_{xx} - 2h_x h_y h_{xy} + (1 + h_x^2)h_{yy} = 0$ (@prop:msf-minimal-equation).
- Il catenoide è l'unica superficie minima di rotazione a parte il piano (@thm:msf-catenoid), e l'elicoide è l'unica superficie minima rigata oltre al piano (@thm:msf-catalan). La superficie di Scherk $z = \log(\cos y/\cos x)$ e la superficie di Enneper sono minime (@def:msf-scherk, @def:msf-enneper).
- In coordinate isoterme $\mathbf{x}_{uu} + \mathbf{x}_{vv} = 2\lambda^2 HN$, quindi una superficie è minima esattamente quando le sue coordinate sono armoniche (@thm:msf-harmonic). Ogni superficie minima ha coordinate isoterme (@thm:msf-isothermal), e nessuna superficie compatta è minima (@thm:msf-no-compact).
- I dati di Weierstrass $(f, g)$ danno la superficie minima $\operatorname{Re}\int \big( \frac12 f(1 - g^2), \frac{i}{2} f(1 + g^2), fg \big) \, dz$, con $\lambda = \frac12\lvert f \rvert(1 + \lvert g \rvert^2)$ e l'applicazione di Gauss $g$ letta con la proiezione stereografica (@thm:msf-weierstrass). I dati $(1, z)$ danno la superficie di Enneper. I dati $(e^{it} f, g)$ danno la famiglia associata, fatta di superfici localmente isometriche con la stessa normale (@prop:msf-associate-family). Il catenoide e l'elicoide sono superfici coniugate.
- Una superficie minima ha $K = -k_1^2 \le 0$ (@prop:msf-nonpositive), e la sua applicazione di Gauss è conforme dove $K \ne 0$ (@thm:msf-gauss-map-conformal). Per i dati di Weierstrass $K = -\big( 4\lvert g' \rvert / (\lvert f \rvert (1 + \lvert g \rvert^2)^2) \big)^2$ (@prop:msf-curvature-data), e la superficie di Enneper ha curvatura totale $-4\pi$ (@prop:msf-enneper-total).
- Ogni curva chiusa semplice di lunghezza finita è il bordo di una superficie minima di tipo disco (@thm:msf-douglas-rado). Due anelli di raggio $1$ a distanza $2c$ sono uniti da due catenoidi per $c < c^* \approx 0.6627$ e da nessuno per $c > c^*$ (@alg:msf-catenoid). Un grafico minimo su tutto il piano è un piano (@thm:msf-bernstein).
- Il metodo di rilassamento risolve l'equazione delle superfici minime su una griglia con un errore dell'ordine di $d^2$ (@alg:msf-relax). Le formule di Weierstrass-Enneper calcolano superfici minime a partire da dati polinomiali (@alg:msf-weierstrass).
