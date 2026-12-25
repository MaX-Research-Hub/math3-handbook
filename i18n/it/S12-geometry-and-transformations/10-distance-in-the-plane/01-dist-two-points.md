---
title: La distanza tra due punti
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/01-dist-two-points.md
source_hash: "73eede20"
translator: agent
reviewed_by: ""
---

In S10 hai trovato la distanza tra due punti su una stessa riga della griglia (@prop:quad-distance). I punti $(a, b)$ e $(c, b)$ stanno su una stessa retta orizzontale, e la loro distanza è $|a - c|$. I punti $(a, b)$ e $(a, d)$ stanno su una stessa retta verticale, e la loro distanza è $|b - d|$. Ora i due punti possono trovarsi in qualsiasi punto del piano.

## Un triangolo rettangolo sulla griglia

Prendi due punti $A(x_1, y_1)$ e $B(x_2, y_2)$. I piccoli numeri 1 e 2 sotto le lettere indicano a quale punto appartiene la coordinata. Muoviti da $A$ lungo la retta orizzontale finché non sei sotto o sopra $B$. Ti fermi nel punto $C(x_2, y_1)$, come nella @fig:dist-legs.

::: figure fig:dist-legs {fig=s12-dist-legs width=0.55}
I punti $A(x_1, y_1)$ e $B(x_2, y_2)$, e il vertice $C(x_2, y_1)$. Il cateto $AC$ è orizzontale e il cateto $CB$ è verticale, quindi l'angolo in $C$ è un angolo retto.
:::

Il segmento $AC$ è orizzontale e il segmento $CB$ è verticale. Quindi il triangolo $ACB$ ha un angolo retto in $C$, e $AB$ è la sua ipotenusa. Per la @prop:quad-distance, i cateti sono
$$
AC = |x_2 - x_1|, \qquad CB = |y_2 - y_1| .
$$
Il teorema di Pitagora dà $AB^2 = AC^2 + CB^2$. Il quadrato di un numero e il quadrato del suo valore assoluto sono uguali, quindi possiamo togliere le barre.

::: theorem thm:dist-formula (La formula della distanza)
La distanza tra i punti $A(x_1, y_1)$ e $B(x_2, y_2)$ è
$$
AB = \sqrt{(x_2 - x_1)^2 + (y_2 - y_1)^2} .
$$
:::

::: proof
Se $x_1 = x_2$ oppure $y_1 = y_2$, i due punti stanno su una stessa riga della griglia. Allora uno dei due quadrati è 0, e la formula dà $|y_2 - y_1|$ oppure $|x_2 - x_1|$, come nella @prop:quad-distance.

Nell'altro caso, il punto $C(x_2, y_1)$ è diverso da $A$ e da $B$. Il segmento $AC$ sta sulla retta orizzontale $y = y_1$, e il segmento $CB$ sta sulla retta verticale $x = x_2$. Queste rette sono perpendicolari, quindi il triangolo $ACB$ ha un angolo retto in $C$. Per la @prop:quad-distance, $AC = |x_2 - x_1|$ e $CB = |y_2 - y_1|$. Per il @thm:pyth-theorem,
$$
AB^2 = |x_2 - x_1|^2 + |y_2 - y_1|^2 = (x_2 - x_1)^2 + (y_2 - y_1)^2 .
$$
La lunghezza $AB$ è positiva, quindi è la radice positiva di questo numero.
:::

La formula è la **formula della distanza**. A parole: sottrai le prime coordinate, sottrai le seconde coordinate, eleva al quadrato le due differenze, somma e prendi la radice. L'ordine dei punti non conta. Per esempio, $(x_1 - x_2)^2 = (x_2 - x_1)^2$, perché un numero e il suo opposto hanno lo stesso quadrato.

::: example ex:dist-first (Le prime distanze)
Trova la distanza tra i punti.

1. $O(0, 0)$ e $P(3, 4)$
2. $A(-4, -3)$ e $B(1, 9)$
3. $K(2, -1)$ e $L(4, 2)$

Soluzione.

1. $OP = \sqrt{(3 - 0)^2 + (4 - 0)^2} = \sqrt{9 + 16} = \sqrt{25} = 5$. Questo risponde alla domanda di S10: il punto $(3, 4)$ dista 5 unità dall'origine.
2. Le differenze sono $1 - (-4) = 5$ e $9 - (-3) = 12$. Quindi $AB = \sqrt{25 + 144} = \sqrt{169} = 13$. La @fig:dist-example mostra il triangolo rettangolo.
3. Le differenze sono $4 - 2 = 2$ e $2 - (-1) = 3$. Quindi $KL = \sqrt{4 + 9} = \sqrt{13} \approx 3.61$. La risposta esatta è $\sqrt{13}$, un numero che non è una frazione.
:::

::: figure fig:dist-example {fig=s12-dist-example width=0.5}
I punti $A(-4, -3)$ e $B(1, 9)$, con il vertice $C(1, -3)$. I cateti sono 5 e 12, e l'ipotenusa è 13.
:::

Ora la domanda del capitolo ha una risposta. Per $H(-3, 1)$ e $S(9, 6)$, le differenze sono $9 - (-3) = 12$ e $6 - 1 = 5$. Quindi $HS = \sqrt{144 + 25} = \sqrt{169} = 13$, e la barca percorre 13 km.

::: pitfall pit:dist-signs (Il quadrato di una differenza negativa)
Uno studente trova la distanza tra $(-2, 5)$ e $(3, -7)$ e scrive $(3 - 2)^2 + (-7 - 5)^2$. La prima differenza è sbagliata: $3 - (-2) = 5$, non 1. Metti ogni coordinata negativa tra parentesi prima di sottrarre. La seconda differenza è $-12$, e il suo quadrato è $(-12)^2 = 144$, non $-144$. Una differenza elevata al quadrato non è mai negativa. La risposta giusta è $\sqrt{25 + 144} = 13$.
:::

## La distanza dall'origine

Quando uno dei punti è l'origine $O(0, 0)$, la formula diventa più breve. La @fig:dist-origin mostra il punto $P(x, y)$ e la sua proiezione $F(x, 0)$ sull'asse $x$.

::: figure fig:dist-origin {fig=s12-dist-origin width=0.45}
Il punto $P(x, y)$, l'origine $O$ e il piede $F(x, 0)$. Il triangolo rettangolo $OFP$ ha cateti $|x|$ e $|y|$, quindi $OP = \sqrt{x^2 + y^2}$.
:::

::: proposition prop:dist-origin (Distanza dall'origine)
La distanza dell'origine $O(0, 0)$ dal punto $P(x, y)$ è
$$
OP = \sqrt{x^2 + y^2} .
$$
:::

::: proof
Metti $A = O$ e $B = P$ nel @thm:dist-formula: $OP = \sqrt{(x - 0)^2 + (y - 0)^2} = \sqrt{x^2 + y^2}$.
:::

Per esempio, il punto $(-5, 12)$ ha distanza $\sqrt{25 + 144} = 13$ dall'origine. Il punto $(1, 1)$ ha distanza $\sqrt{2}$, la diagonale di un quadrato di lato 1 del Capitolo 8.

::: check chk:dist-two-points
1. Calcola la distanza tra $(1, 2)$ e $(9, 17)$.
2. Calcola la distanza tra $(-3, 4)$ e $(2, -8)$.
3. Calcola la distanza dall'origine di $(-6, -8)$ e di $(2, 3)$. Dai risposte esatte.
4. Uno studente dice che la distanza tra $(0, 0)$ e $(2, 2)$ è 4. Spiega l'errore.
:::
