---
title: "Collegamento: Gauss-Bonnet"
source: content/G6-riemann-surfaces/09-uniformization/08-unfm-link-g3.md
source_hash: "75ab878e"
translator: agent
reviewed_by: ""
---

Questa sezione è per chi legge G3. Il resto del volume non la usa.

## Il segno della curvatura {#sec:unfm-link-g3-gauss-bonnet link=G3}

G3 misura la curvatura su superfici con una metrica riemanniana. Per la metrica $\lambda^2 (dx^2 + dy^2)$ la sua curvatura gaussiana è l'@eq:unfm-curvature. È la formula del @thm:egr-isothermal, dove $\lambda$ indica il quadrato del nostro $\lambda$. Il semipiano $H$ con $m_H$ è il piano iperbolico della @def:ccs-hyperbolic-plane, e la sua curvatura $-1$ nella @prop:unfm-hyperbolic-metric è quella del @thm:ccs-hyperbolic-curvature.

Sia $X$ una superficie di Riemann compatta di genere $g$ e sia $m$ una metrica conforme su $X$ con curvatura costante $K$ e area $A > 0$. G3 enuncia il teorema di Gauss-Bonnet globale (@thm:ggb-gauss-bonnet) per le superfici compatte orientate in $\mathbb{R}^3$. Come abbiamo detto nella Sezione 1.9, la stessa formula vale per una metrica su una superficie compatta orientata astratta. Per $m$ dà
$$ K A = \int_X K \, dA = 2 \pi \chi(X) = 2 \pi (2 - 2g) . $$ {#eq:unfm-gauss-bonnet}
Quindi il segno di $K$ è quello di $\chi(X)$: positivo per la sfera, $0$ per i tori e negativo per $g \geq 2$. Questo è coerente con il @thm:unfm-curvature-metric e la @prop:unfm-list. Per $K = -1$ ottieni $A = 2 \pi (2g - 2)$. Quindi l'area della metrica iperbolica è nota prima ancora di avere un poligono per il gruppo. Per $y^2 = x^5 - 1$ è $4 \pi$, e per la quartica di Klein è $8 \pi$.

Per una superficie non compatta l'@eq:unfm-gauss-bonnet può non valere. Il disco ha $\chi = 1$ e curvatura $-1$, e il piano ha $\chi = 1$ e curvatura $0$. Le loro aree sono infinite.
