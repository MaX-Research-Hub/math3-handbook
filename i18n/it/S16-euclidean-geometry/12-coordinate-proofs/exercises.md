---
title: Esercizi
source: content/S16-euclidean-geometry/12-coordinate-proofs/exercises.md
source_hash: "f7ce5967"
translator: agent
reviewed_by: ""
---

::: exercise exr:cop-midpoints {level=1}
Sia $A = (-2, 3)$ e $B = (6, -1)$.

(a) Trova il punto medio di $AB$.

(b) Trova la lunghezza $AB$.

(c) Trova il punto $P$ del segmento $AB$ tale che $AP : PB = 1 : 3$.
:::

::: exercise exr:cop-slopes-classify {level=1}
Di' se le due rette sono parallele, perpendicolari o nessuna delle due cose.

(a) $y = 3x - 2$ e $6x - 2y = 7$.

(b) $y = -\frac14 x + 1$ e $y = 4x$.

(c) $2x + 3y = 6$ e $3x - 2y = 1$.

(d) $y = 2x$ e $y = -2x$.
:::

::: exercise exr:cop-circle-centre {level=1}
(a) Scrivi l'equazione della circonferenza di centro $(-1, 2)$ e raggio 3.

(b) Trova il centro e il raggio della circonferenza $x^2 + y^2 - 10y = 0$.

(c) Il punto $(4, 1)$ è interno alla circonferenza, sta sulla circonferenza o è esterno alla circonferenza $x^2 + y^2 - 4x + 2y - 4 = 0$?
:::

::: exercise exr:cop-right-check {level=1}
Mostra in due modi che il triangolo di vertici $(1, 1)$, $(5, 3)$ e $(3, 7)$ ha un angolo retto: una volta con l'inverso del teorema di Pitagora e una volta con i coefficienti angolari. Il triangolo è anche isoscele?
:::

::: exercise exr:cop-tangent-line {level=1}
Trova la tangente alla circonferenza $x^2 + y^2 = 25$ nel punto $(3, -4)$ e nel punto $(-5, 0)$.
:::

::: exercise exr:cop-centroid-numbers {level=1}
(a) Trova il baricentro del triangolo di vertici $(0, 0)$, $(6, 0)$ e $(0, 9)$.

(b) Un triangolo $ABC$ ha $A = (2, 5)$, $B = (-1, 1)$ e baricentro $G = (1, 2)$. Trova $C$.
:::

::: exercise exr:cop-parallelogram-fourth {level=2}
I punti $A = (1, 2)$, $B = (5, 3)$ e $C = (6, 7)$ sono tre vertici di un parallelogramma $ABCD$. Trova $D$ e verifica la tua risposta con i coefficienti angolari.
:::

::: exercise exr:cop-rhombus-diagonals {level=2}
Dimostra con le coordinate che le diagonali di un rombo sono perpendicolari. Usa la collocazione dell'@ex:cop-parallelogram con $a^2 = b^2 + c^2$.
:::

::: exercise exr:cop-rectangle-diagonals {level=2}
Dimostra con le coordinate che un parallelogramma con diagonali uguali è un rettangolo.
:::

::: exercise exr:cop-parallelogram-law {level=2}
Dimostra che in ogni parallelogramma $ABCD$
$$ AC^2 + BD^2 = 2\,AB^2 + 2\,AD^2 . $$
Poi dimostralo in un secondo modo, con il @thm:cop-apollonius nel triangolo $ABD$.
:::

::: exercise exr:cop-isosceles-medians {level=2}
Dimostra con le coordinate che in un triangolo $ABC$ con $AB = AC$ le mediane da $B$ e da $C$ sono uguali. Perché puoi usare qui la collocazione $A = (0, 2h)$, $B = (-2b, 0)$, $C = (2b, 0)$, quando il @pit:cop-special-position sconsiglia di farlo?
:::

::: exercise exr:cop-perp-bisector-equation {level=2}
Trova l'equazione dell'asse del segmento da $A = (1, 2)$ a $B = (5, 4)$ in due modi: con il punto medio e il coefficiente angolare, e dalla condizione $PA^2 = PB^2$ per $P = (x, y)$.
:::

::: exercise exr:cop-centres-numbers {level=2}
Per il triangolo $A = (0, 4)$, $B = (-2, 0)$, $C = (6, 0)$, trova l'ortocentro $H$, il circocentro $O$ e il baricentro $G$ con le formule della @sec:cop-centres. Verifica che $OA = OB = OC$ e che $G$ divide $HO$ nel rapporto $2 : 1$.
:::

::: exercise exr:cop-enlargement {level=2}
Sia $E$ la dilatazione $(x, y) \mapsto (3x, 3y)$ della @prop:cop-enlargement.

(a) Trova l'immagine della retta $y = 2x + 1$.

(b) Trova l'immagine della circonferenza $x^2 + y^2 = 4$.
:::

::: exercise exr:cop-line-circle {level=2}
(a) Trova i punti comuni della circonferenza $x^2 + y^2 = 10$ e della retta $y = 2x - 5$.

(b) Per quali valori di $k$ la retta $y = 2x + k$ è tangente alla circonferenza $x^2 + y^2 = 5$? Verifica la tua risposta con la distanza dal centro alla retta.
:::

::: exercise exr:cop-trapezoid-midsegment {level=2}
Un trapezio $ABCD$ ha $AB \parallel DC$. Siano $M$ e $N$ i punti medi di $AD$ e $BC$. Dimostra con le coordinate che $MN \parallel AB$ e $MN = \frac12 (AB + DC)$. Quante lettere richiede il tua collocazione?
:::

::: exercise exr:cop-shoelace {level=2}
(a) Usa l'@eq:cop-triangle-area per trovare l'area del triangolo di vertici $(2, 1)$, $(7, 3)$ e $(4, 8)$.

(b) Usa la formula di Gauss dell'area della @sec:cop-choosing per trovare l'area del quadrilatero di vertici $(1, 1)$, $(7, 2)$, $(6, 6)$ e $(2, 5)$, in quest'ordine. Il Capitolo 10 ha trovato quest'area togliendo pezzi da un rettangolo: confronta.
:::

::: exercise exr:cop-thales-converse {level=2}
Dimostra il @cor:cir-semicircle (b) con le coordinate. Sia $A = (-r, 0)$ e $B = (r, 0)$, e sia $P$ un punto con $\angle APB = 90^\circ$. Mostra che $P$ sta sulla circonferenza $x^2 + y^2 = r^2$.
:::

::: exercise exr:cop-outside {level=3}
Siano $A = (x_1, y_1)$ e $B = (x_2, y_2)$ punti distinti, e sia $t > 1$. Sia
$$ P = \bigl( x_1 + t(x_2 - x_1),\ y_1 + t(y_2 - y_1) \bigr) . $$

(a) Mostra che $P$ sta sulla retta $AB$, che $AP = t \cdot AB$ e $BP = (t - 1) \cdot AB$, e che $B$ è compreso tra $A$ e $P$.

(b) Trova il punto $P$ sulla retta per $A = (1, 1)$ e $B = (3, 2)$ tale che $AP = 3\,AB$ e $B$ sia compreso tra $A$ e $P$.
:::

::: exercise exr:cop-varignon-line {level=3}
Nel @thm:cop-varignon, sia $A \ne C$ e $B \ne D$. Mostra che i punti medi $P$, $Q$, $R$ sono allineati esattamente quando le rette $AC$ e $BD$ sono parallele o coincidenti. Fai un esempio di quattro punti $A$, $B$, $C$, $D$, a tre a tre non allineati, per cui questo accade.
:::

::: exercise exr:cop-distance-line {level=3}
(a) Sia $\ell$ la retta $px + qy = r$, con $p$ e $q$ non entrambi nulli. Mostra che il piede della perpendicolare dall'origine $O$ a $\ell$ è
$$ F = \left( \frac{pr}{p^2 + q^2},\ \frac{qr}{p^2 + q^2} \right) , $$
e che la distanza da $O$ a $\ell$ è $\frac{|r|}{\sqrt{p^2 + q^2}}$.

(b) Sposta l'origine per mostrare che la distanza dal punto $(x_0, y_0)$ a $\ell$ è $\frac{|p x_0 + q y_0 - r|}{\sqrt{p^2 + q^2}}$. Verifica il risultato con l'@ex:cop-foot.
:::

::: exercise exr:cop-line-points {level=3}
Sia $\ell$ una retta per $P = (p, q)$. Se $\ell$ ha coefficiente angolare $m$, poni $u = \frac{1}{\sqrt{1 + m^2}}$ e $v = \frac{m}{\sqrt{1 + m^2}}$. Se $\ell$ è verticale, poni $u = 0$ e $v = 1$. Per ogni numero $t$ poni $X_t = (p + tu, q + tv)$. Mostra che $u^2 + v^2 = 1$, che ogni $X_t$ sta su $\ell$ con $P X_t = |t|$, e che ogni punto di $\ell$ è $X_t$ per un unico $t$.
:::

::: exercise exr:cop-euler-isosceles {level=3}
Usa la collocazione $A = (0, a)$, $B = (b, 0)$, $C = (c, 0)$ della @sec:cop-centres. Mostra che $AB = AC$ esattamente quando $b + c = 0$, e che allora $O$, $G$ e $H$ stanno tutti sull'asse $y$. Qual è la retta di Eulero di un triangolo isoscele non equilatero?
:::

::: exercise exr:cop-incentre {level=3}
Siano $A = (0, 0)$, $B = (4, 0)$ e $C = (0, 3)$.

(a) L'incentro $I$ è interno al triangolo ed equidistante dai tre lati. Spiega perché $I = (s, s)$ per un numero $s > 0$, e usa l'@exr:cop-distance-line per trovare $s$.

(b) Verifica che $I = \frac{a A + b B + c C}{a + b + c}$ coordinata per coordinata, dove $a = BC$, $b = CA$ e $c = AB$. Questa formula vale per ogni triangolo. Perché una dimostrazione con le coordinate del @thm:ctr-incentre è lunga?
:::

::: exercise exr:cop-nine-point {level=4}
Usa la collocazione della @sec:cop-centres, e sia $N$ il punto medio di $OH$.

(a) Mostra che $N = \left( \frac{b + c}{4}, \frac{a^2 - bc}{4a} \right)$.

(b) Mostra che $N$ è equidistante dal punto medio $D$ di $BC$, dal piede $(0, 0)$ dell'altezza da $A$, e dal punto medio di $AH$.

(c) Mostra che questa distanza è metà del raggio della circonferenza circoscritta $R = OB$.

(d) Spiega perché (b) e (c) dimostrano che i nove punti dell'@rem:ctr-nine-point stanno sulla circonferenza di centro $N$ e raggio $\frac12 R$.
:::
