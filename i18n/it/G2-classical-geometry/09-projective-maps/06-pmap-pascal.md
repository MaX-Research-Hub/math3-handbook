---
title: Polari e i teoremi di Pascal e Brianchon
source: content/G2-classical-geometry/09-projective-maps/06-pmap-pascal.md
source_hash: "5f528089"
translator: agent
reviewed_by: ""
---

Una conica dà un'applicazione dai punti alle rette. Con essa, le rette tangenti a una conica diventano una conica del piano duale, e ogni teorema sui punti di una conica dà un teorema sulle sue rette tangenti. In questa sezione $F$ è un campo con $1 + 1 \ne 0$ e $C = C_S$ è una conica proiettiva.

::: definition def:pmap-polar (Polare)
La **polare** del punto $P = [p]$ rispetto a $C_S$ è la retta di coordinate $[Sp]$. È l'insieme dei punti $[x]$ tali che $p^{\mathsf T} S x = 0$.
:::

::: lean def:pmap-polar
:::

Poiché $S$ è invertibile, ogni retta è la polare di un solo punto: la retta $[l]$ è la polare di $[S^{-1} l]$.

::: proposition prop:pmap-polar-symmetry (Polari e rette tangenti) {lean="none: this library has not stated it yet"}
1. Il punto $Q$ appartiene alla polare di $P$ se e solo se $P$ appartiene alla polare di $Q$.
2. Se $P$ appartiene a $C$, la sua polare incontra $C$ solo in $P$, e ogni altra retta per $P$ incontra $C$ in un secondo punto. Quindi la polare di $P$ è la retta tangente in $P$.
3. Se $P$ non appartiene a $C$ e la sua polare incontra $C$ in $T_1$ e $T_2$, allora $PT_1$ e $PT_2$ sono le rette tangenti in $T_1$ e $T_2$.
:::

::: proof
Il punto 1 vale perché $S$ è simmetrica: $p^{\mathsf T} S q = q^{\mathsf T} S p$.

Per il punto 2, sia $Q = [q] \ne P$. I punti della retta $PQ$ diversi da $P$ sono $[\lambda p + q]$, e
$$(\lambda p + q)^{\mathsf T} S (\lambda p + q) = 2\lambda\, p^{\mathsf T} S q + q^{\mathsf T} S q,$$
poiché $p^{\mathsf T} S p = 0$. Se $p^{\mathsf T} S q \ne 0$, un valore di $\lambda$ dà un secondo punto di $C$. Se $p^{\mathsf T} S q = 0$, la retta $PQ$ è la polare di $P$. Allora $q^{\mathsf T} S q \ne 0$. Altrimenti la forma si annulla sul piano $U$ generato da $p$ e $q$, quindi $U$ è contenuto nel proprio spazio ortogonale $U^{\perp}$, che ha dimensione $1$. Quindi la polare incontra $C$ solo in $P$.

Per il punto 3, $T_1$ appartiene alla polare di $P$, quindi per il punto 1, $P$ appartiene alla polare di $T_1$. Questa è la retta tangente in $T_1$ per il punto 2. Lo stesso vale per $T_2$.
:::

Per la circonferenza unitaria, con $S = \operatorname{diag}(1, 1, -1)$, la polare del punto $(p_1, p_2)$ è la retta $p_1 x + p_2 y = 1$. Per un punto esterno alla circonferenza è la retta $T_1T_2$ della @fig:pmap-polar. Per un punto sulla circonferenza è la retta tangente, come dice il punto 2. Per il centro è la retta all'infinito.

::: figure fig:pmap-polar {fig=g2-pmap-polar width=0.55}
La polare di un punto $P$ esterno a una circonferenza. Le due rette tangenti da $P$ toccano la circonferenza in $T_1$ e $T_2$, e la polare di $P$ è la retta $T_1T_2$.
:::

Sei punti distinti $A, B, C, D, E, F$ di una conica, presi in quest'ordine, formano un esagono, come nella @fig:pmap-pascal, con lati $AB$, $BC$, $CD$, $DE$, $EF$ e $FA$. I lati $AB$ e $DE$ sono opposti, così come $BC$ ed $EF$, e $CD$ e $FA$. Due lati opposti sono rette distinte, perché una retta incontra una conica in al massimo due punti.

::: theorem thm:pmap-pascal (Teorema di Pascal) {lean="none: the proof is long and is left to a later pass"}
Siano $A, B, C, D, E, F$ sei punti distinti di una conica proiettiva. Allora i punti $X = AB \cap DE$, $Y = BC \cap EF$ e $Z = CD \cap FA$ sono allineati.
:::

::: proof
Per il @thm:pmap-conic-normal-form possiamo prendere la conica $xz = y^2$, con i punti $p(s) = [1 : s : s^2]$ per $s \in F$ e $p(\infty) = [0 : 0 : 1]$ della @prop:pmap-conic-parametrization. Una matrice invertibile $2 \times 2$ agisce su $[s:t]$, e quindi su $[s^2 : st : t^2]$ tramite un'applicazione lineare di $F^3$. Questa applicazione è invertibile e manda la conica in sé stessa. Per il @thm:pmap-three-points può portare tre punti qualsiasi della conica in altri tre qualsiasi. Quindi possiamo prendere $A = p(\infty)$, $B = p(0)$ e $C = p(1)$, e $D = p(d)$, $E = p(e)$, $F = p(f)$.

Per $s \ne t$ finiti, la retta per $p(s)$ e $p(t)$ è $[st : -(s + t) : 1]$, e la retta per $p(s)$ e $p(\infty)$ è $[s : -1 : 0]$. Puoi verificare entrambi per sostituzione. Le intersezioni tra lati opposti sono
$$X = [1 : 0 : -de], \quad Y = [e + f - 1 : ef : ef], \quad Z = [1 : f : f + df - d].$$
Sviluppa il determinante della matrice con queste righe lungo la prima riga:
$$1 \cdot \big(ef(f + df - d) - ef \cdot f\big) - de\big((e + f - 1)f - ef\big) = def(f - 1) - def(f - 1) = 0.$$
Quindi $X$, $Y$ e $Z$ sono allineati.
:::

::: figure fig:pmap-pascal {fig=g2-pmap-pascal width=0.85}
Il teorema di Pascal per sei punti su un'ellisse. L'esagono $ABCDEF$ si interseca con sé stesso. Le sue tre coppie di lati opposti si incontrano in $X$, $Y$ e $Z$, che sono allineati.
:::

Chiamiamo il @thm:pmap-pascal **teorema di Pascal**, e la retta per $X$, $Y$ e $Z$ è la retta di Pascal dell'esagono. Pascal trovò il teorema per una circonferenza a sedici anni, e dalla circonferenza lo estese a tutte le coniche per proiezione [@pascal1640]. Se la conica è sostituita da una coppia di rette, con $A$, $C$, $E$ su una retta e $B$, $D$, $F$ sull'altra, lo stesso enunciato è il teorema di Pappo. Lo abbiamo dimostrato nel @thm:rpp-pappus. Su $\mathbb{R}$ lo si ottiene di nuovo dal teorema di Pascal per un limite nell'@exr:pmap-pappus.

Una retta $[l]$ è tangente a $C_S$ quando $l = Sp$ per un punto $[p]$ di $C_S$. Poiché $p = S^{-1}l$, questo significa $l^{\mathsf T} S^{-1} l = 0$. Quindi le rette tangenti a $C_S$ formano la conica $C_{S^{-1}}$ del piano duale. Il duale del teorema di Pascal è ora un teorema a sé stante, disegnato nella @fig:pmap-brianchon.

::: theorem thm:pmap-brianchon (Teorema di Brianchon) {lean="none: the proof needs the theorem of Pascal and duality for conics, which this library has not stated yet"}
Siano $a_1, \dots, a_6$ sei rette tangenti distinte a una conica proiettiva, e sia $V_i = a_i \cap a_{i+1}$, con $a_7 = a_1$. Allora le rette $V_1V_4$, $V_2V_5$ e $V_3V_6$ passano per un punto.
:::

::: proof
Le rette $a_1, \dots, a_6$ sono sei punti della conica $C_{S^{-1}}$ del piano duale. Applichiamo il @thm:pmap-pascal all'esagono $a_1 a_2 \cdots a_6$ in quel piano. I suoi lati sono i punti $V_i$. Le intersezioni tra lati opposti sono le rette $V_1V_4$, $V_2V_5$ e $V_3V_6$, e sono allineate su una retta del piano duale. Cioè passano per un punto.
:::

::: figure fig:pmap-brianchon {fig=g2-pmap-brianchon width=0.6}
Il teorema di Brianchon. Sei rette tangenti a un'ellisse formano un esagono con vertici $V_1, \dots, V_6$. Le tre diagonali $V_1V_4$, $V_2V_5$ e $V_3V_6$ si incontrano in un punto.
:::

Brianchon trovò il suo teorema nel 1806 prendendo la polare della figura di Pascal [@brianchon1806]. Questo avvenne più di 150 anni dopo Pascal, e fu uno dei primi usi della dualità.

::: check chk:pmap-pascal
1. Trova la polare del punto $(0, 3)$ rispetto alla circonferenza unitaria.
2. Per quali punti $P$ la polare di $P$ è la retta all'infinito della carta $z = 1$, per la conica $xz = y^2$?
3. Su $\mathbb{F}_5$, quante liste ordinate di sei punti distinti ha una conica, cioè quanti esagoni?
:::
