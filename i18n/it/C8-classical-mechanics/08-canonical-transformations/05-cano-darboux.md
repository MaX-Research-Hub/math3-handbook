---
title: Il teorema di Darboux
source: content/C8-classical-mechanics/08-canonical-transformations/05-cano-darboux.md
source_hash: "e612aadd"
translator: agent
reviewed_by: ""
---

In un fibrato cotangente le coordinate naturali sono canoniche. Una varietà simplettica come una sfera con la sua forma d'area è data senza queste coordinate. Esistono?

## In un punto

In un singolo punto la questione è di algebra lineare. Per il @thm:form-symplectic-basis lo spazio $T_zN$ con la forma non degenere $\omega_z$ ammette una [[symplectic-basis|base simplettica]] $e_1, \dots, e_n, f_1, \dots, f_n$, con
$$ \omega_z(e_i, e_j) = 0 , \qquad \omega_z(f_i, f_j) = 0 , \qquad \omega_z(e_i, f_j) = \delta_{ij} . $$
L'@alg:form-symplectic-basis ne calcola una. Sia dato un vettore con coordinate $(q, p)$, quindi $w = \sum(q^ie_i + p_if_i)$. In esse $\omega_z = \sum dq^i \wedge dp_i$. In particolare una forma a coefficienti costanti su $\mathbb{R}^{2n}$ ha coordinate canoniche lineari. Per una forma a coefficienti variabili, una carta che è adattata in $z$ in generale non lo è negli altri punti vicini a $z$.

## Nel piano

::: proposition prop:cano-darboux-planar (Coordinate canoniche per una forma d'area)
Sia $f$ una funzione liscia senza zeri su un aperto $U \subseteq \mathbb{R}^2$, e sia $\sigma = f\,dx \wedge dy$. Sia il rettangolo aperto $R = (x_0 - a, x_0 + a) \times (y_0 - b, y_0 + b)$ contenuto in $U$. Allora
$$ X = x , \qquad Y(x, y) = \int_{y_0}^yf(x, s)\,ds $$ {#eq:cano-darboux-planar}
sono coordinate canoniche su $R$: l'applicazione $(X, Y)$ è un diffeomorfismo di $R$ su un aperto, e $dX \wedge dY = \sigma$.
:::

::: lean prop:cano-darboux-planar
:::

Lo dimostri nell'@exr:cano-darboux-planar. L'integrale resta in $R$, ed è proprio per questo che prendiamo un rettangolo. In un generico $U$ il segmento verticale da $(x, y_0)$ a $(x, y)$ può uscire da $U$.

::: example ex:cano-darboux-planar (Strisce di area raddrizzate)
Sia $f = 1 + x^2 + y^2$ sul piano e $y_0 = 0$. Allora $Y = (1 + x^2)y + \frac13y^3$. Nella @fig:cano-darboux-planar le curve $Y = \text{const}$ sono disegnate nel piano di $x$ e $y$. Insieme alle rette $x = \text{const}$ esse dividono il piano in celle di area $\sigma$ uguale a $\frac14$. Nel piano di $X$ e $Y$ queste celle sono quadrati uguali.
:::

::: figure fig:cano-darboux-planar {fig=c8-cano-darboux-planar width=0.95}
Coordinate canoniche per $\sigma = (1 + x^2 + y^2)\,dx \wedge dy$. (a) Le rette $x = \text{const}$ e le curve $Y = \text{const}$ con distanza $\frac12$ tra i valori. (b) La stessa griglia nelle coordinate $X$ e $Y$. La cella colorata ha area $\sigma$ pari a $\frac14$ in (a) e area usuale pari a $\frac14$ in (b).
:::

::: example ex:cano-sphere (L'altezza sulla sfera)
Sulla sfera unitaria si usano la longitudine $\varphi$ e la latitudine $\beta$, con $\lvert\beta\rvert < \pi/2$. La forma d'area per la normale esterna è $\cos\beta\,d\varphi \wedge d\beta$. Con $y_0 = 0$ ottieni $Y = \sin\beta$, cioè l'altezza $z$. Quindi $\sigma = d\varphi \wedge dz$, e la longitudine e l'altezza sono coordinate canoniche lontano dai poli e da un meridiano. Conservano le aree: la zona tra due altezze ha area pari a $2\pi$ volte la differenza delle altezze.
:::

## Il teorema generale

::: theorem thm:cano-darboux (Teorema di Darboux) {lean="none: Mathlib does not have the theorem of Darboux, and the book gives only the idea of the proof here"}
Sia $\omega$ una $2$-forma chiusa e non degenere su una varietà $N$ di dimensione $2n$. Allora ogni punto di $N$ ha un intorno con coordinate canoniche, cioè una carta con $\omega = \sum_i dq^i \wedge dp_i$.
:::

Enunciamo questo teorema, come fa G4 nella @sec:dfm-symplectic, e rimandiamo la dimostrazione completa a G16. Le dimostrazioni si trovano in [@arnold1989, §43] e [@lee2013, Capitolo 22]. L'idea di Moser è breve. Si sceglie una carta in cui il punto è $0$ e $\omega$ in $0$ ha la forma standard $\omega_0 = \sum dq^i \wedge dp_i$, estesa a coefficienti costanti. Si collegano le due forme con $\omega_t = \omega_0 + t(\omega - \omega_0)$. Vicino a $0$ tutte le $\omega_t$ con $0 \le t \le 1$ sono non degeneri. Per il lemma di Poincaré (@thm:drc-poincare-lemma) $\omega - \omega_0 = d\alpha$, e si può scegliere $\alpha = 0$ nel punto $0$. Siano i campi $Z_t$ definiti da $i_{Z_t}\omega_t = -\alpha$. Il flusso di questi campi trasporta $\omega_0$ in $\omega$ vicino a $0$, poiché la variazione di $\omega_t$ in $t$ e la variazione lungo $Z_t$ si cancellano a vicenda. Completi i passaggi nell'@exr:cano-moser.

Tutte e due le ipotesi su $\omega$ sono necessarie. Se $\omega = \sum dq^i \wedge dp_i$ vicino a ogni punto, allora $\omega$ è chiusa e non degenere.

Il teorema ha un aspetto sorprendente. Una [[riemannian-metric|metrica riemanniana]] ha una curvatura, e in generale nessuna carta la rende uguale alla metrica piatta vicino a un punto. Una forma simplettica non ha un invariante di questo tipo locale. Vicino a un punto, tutte le varietà simplettiche della stessa dimensione si somigliano. Le differenze tra loro possono comparire solo su larga scala, per esempio nel volume totale.

::: check chk:cano-darboux
1. Trova coordinate canoniche $(X, Y)$ con $X = r$ per $r\,dr \wedge d\theta$ con $r > 0$, $\lvert\theta\rvert < \pi$. Trova altre in cui $Y = \theta$.
2. Sia $\sigma = (1 + y^2)\,dx \wedge dy$. Trova $(X, Y)$ per la @prop:cano-darboux-planar con $y_0 = 0$.
3. Su $\mathbb{R}^4$ sia $\sigma = (1 + (q^2)^2)\,dq^1 \wedge dp_1 + dq^2 \wedge dp_2$. Perché il @thm:cano-darboux non si applica?
:::
