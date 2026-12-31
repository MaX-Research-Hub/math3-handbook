---
title: Riepilogo
source: content/G3-curves-and-surfaces/06-gauss-curvature/summary.md
source_hash: "acbd4507"
translator: agent
reviewed_by: ""
---

- La curvatura gaussiana è $K = \det W_{\mathbf{p}} = k_1k_2$ e la curvatura media è $H = \frac12\operatorname{tr} W_{\mathbf{p}} = \frac12(k_1 + k_2)$ (@def:gcv-gauss-curvature, @def:gcv-mean-curvature). In una carta $K = (eg - f^2)/(EG - F^2)$ e $H = (eG - 2fF + gE)/(2(EG - F^2))$ (@thm:gcv-formulas). Il segno di $K$ non dipende dalla normale, e le curvature principali sono $H \pm \sqrt{H^2 - K}$ (@prop:gcv-principal-from-kh).
- Un grafico $z = h(u, v)$ ha $K = (h_{uu}h_{vv} - h_{uv}^2)/w^4$ (@prop:gcv-graph). Dove $K > 0$ la superficie sta da una parte del suo piano tangente, e dove $K < 0$ lo attraversa (@thm:gcv-local-shape).
- Una superficie di rotazione con profilo di velocità unitaria ha $K = -\varphi''/\varphi$ (@prop:gcv-revolution). La curvatura totale $\iint K\,dA$ (@def:gcv-total-curvature) di una fascia è $-2\pi(\varphi'(b) - \varphi'(a))$. La sfera ha curvatura totale $4\pi$, e il toro ha $4\pi$ all'esterno, $-4\pi$ all'interno e $0$ in totale (@prop:gcv-torus-total).
- $\mathbf{N}_u \times \mathbf{N}_v = K\,\mathbf{x}_u \times \mathbf{x}_v$ (@lem:gcv-normal-cross), quindi $\lvert K(\mathbf{p}) \rvert$ è il limite del rapporto tra l'area dell'immagine di Gauss e l'area di una regione piccola (@thm:gcv-area-ratio). Questa era la definizione di Gauss.
- Ogni superficie compatta ha un punto con $K > 0$ (@thm:gcv-compact-elliptic). Quindi nessuna superficie compatta ha $K \le 0$ in tutti i punti, e nessuna superficie compatta è minima (@cor:gcv-no-compact-nonpositive, @cor:gcv-no-compact-minimal).
- La superficie parallela $\mathbf{x} + t\mathbf{N}$ (@def:gcv-parallel-surface) ha l'elemento d'area moltiplicato per $1 - 2Ht + Kt^2$ e le curvature principali $k_i/(1 - tk_i)$ (@prop:gcv-parallel). Per una superficie compatta, l'area della superficie parallela e il volume dello strato sono polinomi in $t$ con coefficienti $A$, $\iint H\,dA$ e $\iint K\,dA$: è la formula di Steiner (@thm:gcv-steiner).
- Su una maglia triangolare, il difetto angolare $D_i = 2\pi - \sum\theta_j$ diviso per un terzo dell'area dei triangoli in un vertice approssima $K$ (@def:gcv-angle-defect). Il gradiente dell'area è la formula della cotangente (@prop:gcv-cotangent), e $\mathbf{L}_i/A_i$ approssima $2H\mathbf{N}$. Su maglie regolari del toro tutti e due gli errori diminuiscono come $1/n^2$, ma su maglie irregolari può succedere che non diminuiscano nei singoli vertici (@alg:gcv-discrete).
