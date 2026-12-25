---
title: Le coniche nel piano
source: content/G2-classical-geometry/06-conics-quadrics/01-cnq-conics.md
source_hash: "041b83ce"
translator: agent
reviewed_by: ""
---

A scuola si definisce l'[[ellipse|ellisse]] con due fuochi, la [[parabola|parabola]] con un fuoco e una direttrice e l'[[hyperbola|iperbole]] di nuovo con due fuochi. Una sola definizione le comprende tutte e tre. Usa un punto, una retta e un rapporto.

::: definition def:cnq-conic-focus (Conica con fuoco e direttrice)
Sia $F$ un punto del piano, sia $d$ una retta che non contiene $F$ e sia $e > 0$. L'insieme dei punti $P$ tali che
$$ |PF| = e \cdot \operatorname{dist}(P, d) $$
è la conica di fuoco $F$, direttrice $d$ ed eccentricità $e$.
:::

::: lean def:cnq-conic-focus
:::

::: definition def:cnq-eccentricity (Eccentricità e tipo)
La conica della @def:cnq-conic-focus è un'ellisse quando $e < 1$, una parabola quando $e = 1$ e un'iperbole quando $e > 1$. Il numero $e$ è la sua [[eccentricity|eccentricità]].
:::

::: lean def:cnq-eccentricity
:::

La @fig:cnq-focus-directrix mostra una conica per ogni tipo con lo stesso fuoco e la stessa direttrice.

::: figure fig:cnq-focus-directrix {fig=g2-cnq-focus-directrix}
Tre coniche con fuoco $F$ e direttrice $d$. (a) L'ellisse con $e = 1/2$. (b) La parabola con $e = 1$. (c) L'iperbole con $e = 2$, con entrambi i rami. In ogni punto $P$ segnato, il segmento $PF$ è lungo $e$ volte il segmento da $P$ a $d$.
:::

## Le equazioni

Metti il fuoco in $F = (0, 0)$ e la direttrice in $x = -p$ con $p > 0$. Elevando al quadrato la condizione si ottiene $x^2 + y^2 = e^2 (x + p)^2$, cioè
$$ (1 - e^2) x^2 - 2 e^2 p x + y^2 = e^2 p^2 . $$ {#eq:cnq-focus-equation}
Per $e = 1$ questa è $y^2 = 2p(x + p/2)$, una parabola con vertice in $(-p/2, 0)$, a metà strada tra il fuoco e la direttrice. Per $e \ne 1$ completa il quadrato in $x$. Con $x_0 = e^2 p / (1 - e^2)$ e $a = e p / |1 - e^2|$, l'equazione diventa
$$ \frac{(x - x_0)^2}{a^2} + \frac{y^2}{a^2 (1 - e^2)} = 1 . $$
Se $e < 1$, poni $b^2 = a^2 (1 - e^2)$. Allora la conica è l'ellisse $X^2/a^2 + y^2/b^2 = 1$ nella coordinata $X = x - x_0$. Se $e > 1$, poni $b^2 = a^2 (e^2 - 1)$. Allora la conica è l'iperbole $X^2/a^2 - y^2/b^2 = 1$.

Nella coordinata $X$ il fuoco è il punto $X = -x_0$, alla distanza $|x_0| = e a$ dal centro, e la direttrice è la retta alla distanza $|x_0 + p| = a / e$. Le equazioni sono simmetriche rispetto a $X \mapsto -X$, quindi la riflessione dà un secondo fuoco e una seconda direttrice. Otteniamo così le forme standard:

- l'ellisse $x^2/a^2 + y^2/b^2 = 1$ con $a > b > 0$ ha $e = \sqrt{1 - b^2/a^2}$, i fuochi $(\pm e a, 0)$ e le direttrici $x = \pm a / e$;
- l'iperbole $x^2/a^2 - y^2/b^2 = 1$ ha $e = \sqrt{1 + b^2/a^2}$, i fuochi $(\pm e a, 0)$ e le direttrici $x = \pm a / e$;
- la parabola $y^2 = 2 p x$ ha $e = 1$, il fuoco $(p/2, 0)$ e la direttrice $x = -p/2$.

Ogni passaggio si può invertire, quindi ogni curva di questo elenco è la conica della @def:cnq-conic-focus con questi dati. Una circonferenza è il caso limite $e \to 0$, con la direttrice sempre più lontana. Non è una conica nel senso della @def:cnq-conic-focus, ma è un'ellisse nel senso delle sezioni successive.

## Due fuochi

::: theorem thm:cnq-two-foci (Definizioni con due fuochi) {lean="none: the proof is long and is left to a later pass"}
Siano $F_1 \ne F_2$ punti con $|F_1 F_2| = 2c$ e sia $a > 0$.

1. Se $a > c$, l'insieme dei punti $P$ tali che $|PF_1| + |PF_2| = 2a$ è l'ellisse di fuochi $F_1$, $F_2$ ed eccentricità $c/a$.
2. Se $a < c$, l'insieme dei punti $P$ tali che $\bigl| |PF_1| - |PF_2| \bigr| = 2a$ è l'iperbole di fuochi $F_1$, $F_2$ ed eccentricità $c/a$.
:::

::: proof
Prendiamo $F_1 = (c, 0)$ e $F_2 = (-c, 0)$, e poniamo $e = c/a$. Per un punto qualsiasi $P = (x, y)$,
$$ |PF_2|^2 - |PF_1|^2 = (x + c)^2 - (x - c)^2 = 4 c x . $$
Nel punto 1 poni $|PF_1| + |PF_2| = 2a$. Dividendo per la somma si ottiene $|PF_2| - |PF_1| = 2 c x / a = 2 e x$, quindi $|PF_1| = a - e x$. Eleviamo al quadrato:
$$ x^2 - 2 c x + c^2 + y^2 = a^2 - 2 a e x + e^2 x^2 . $$
Poiché $a e = c$, i termini in $x$ si semplificano e resta $(1 - e^2) x^2 + y^2 = a^2 - c^2$. Questa è $x^2/a^2 + y^2/b^2 = 1$ con $b^2 = a^2 - c^2$. Viceversa, un punto di questa ellisse ha $|x| \le a < a/e$, quindi la sua distanza dalla direttrice $x = a/e$ è $a/e - x$. Quindi $|PF_1| = e (a/e - x) = a - e x$ e nello stesso modo $|PF_2| = a + e x$. La somma è $2a$.

Il punto 2 è lo stesso calcolo con $|PF_1| = |e x - a|$ e $|PF_2| = |e x + a|$, e con $b^2 = c^2 - a^2$.
:::

## Sfere di Dandelin

Sia $K$ il cono doppio $x^2 + y^2 = z^2 \tan^2 \alpha$ in $\mathbb{R}^3$, con vertice $V = 0$, l'asse $z$ come asse e semiapertura $\alpha$, $0 < \alpha < \pi/2$. Sia $\Pi$ un piano che non contiene $V$ e sia $\beta \in [0, \pi/2]$ l'angolo tra $\Pi$ e l'asse. Una **sfera di Dandelin** di $K$ e $\Pi$ è una sfera che tocca $K$ lungo una circonferenza e tocca $\Pi$ in un punto.

::: theorem thm:cnq-dandelin (Teorema di Dandelin) {lean="none: the statement uses cones and Dandelin spheres, which this library has not defined yet"}
Esiste una sfera di Dandelin $S$ di $K$ e $\Pi$. Questa sfera tocca $\Pi$ in $F$ e tocca $K$ lungo una circonferenza contenuta nel piano $\sigma$.

1. Se $\beta = \pi/2$, la sezione $\Pi \cap K$ è una circonferenza di centro $F$.
2. Se $\beta < \pi/2$, la sezione $\Pi \cap K$ è la conica di fuoco $F$, direttrice $d = \Pi \cap \sigma$ ed eccentricità $e = \cos\beta / \cos\alpha$.
:::

::: proof
Sia $O = (0, 0, t)$ il centro di $S$. Le generatrici del cono formano l'angolo $\alpha$ con l'asse, quindi una sfera di centro $O$ tocca $K$ esattamente quando il suo raggio è $r = |t| \sin\alpha$. Scriviamo $\Pi$ come $n \cdot x = h$, con $n$ versore normale e $h > 0$. Allora $n \cdot (0, 0, 1) = \pm \sin\beta$, e possiamo capovolgere la figura in modo che il segno sia $+$. La distanza da $O$ a $\Pi$ è $|t \sin\beta - h|$, e $t = h / (\sin\alpha + \sin\beta) > 0$ la rende uguale a $t \sin\alpha = r$. Quindi $S$ esiste.

La sfera tocca il cono nei punti alla distanza $t \cos\alpha$ da $V$ sulle generatrici di $K$, quindi $\sigma$ è il piano $z = t \cos^2\alpha$. Per un punto qualsiasi $P = (x, y, z)$,
$$ |PO|^2 - r^2 - \frac{(z - t\cos^2\alpha)^2}{\cos^2\alpha} = x^2 + y^2 - z^2 \tan^2\alpha , $$ {#eq:cnq-dandelin-identity}
poiché i termini in $tz$ e in $t^2$ si semplificano. Quindi $P \in K$ esattamente quando $|PO|^2 - r^2 = h_P^2 / \cos^2\alpha$, dove $h_P = |z - t \cos^2\alpha|$ è la distanza da $P$ a $\sigma$.

Ora sia $P \in \Pi$. Il segmento $OF$ è perpendicolare a $\Pi$, quindi $|PO|^2 - r^2 = |PO|^2 - |OF|^2 = |PF|^2$. Se $\beta = \pi/2$, il piano $\Pi$ è parallelo a $\sigma$ e $h_P$ è lo stesso per tutti i punti $P \in \Pi$. Quindi $\Pi \cap K$ è una circonferenza di centro $F$. Se $\beta < \pi/2$, i piani $\Pi$ e $\sigma$ si incontrano nella retta $d$ e formano l'angolo $\pi/2 - \beta$, poiché $\sigma$ è perpendicolare all'asse. Quindi $h_P = \operatorname{dist}(P, d) \cos\beta$, e $P \in K$ esattamente quando $|PF| = (\cos\beta / \cos\alpha) \operatorname{dist}(P, d)$.
:::

La @fig:cnq-dandelin mostra l'idea che sta dietro la dimostrazione. Per $P \in \Pi \cap K$, la generatrice $VP$ del cono tocca $S$ in un punto $Q$ della circonferenza in $\sigma$. I segmenti $PF$ e $PQ$ sono due segmenti di tangente condotti da $P$ a $S$, quindi hanno la stessa lunghezza. È ciò che dice l'@eq:cnq-dandelin-identity.

::: figure fig:cnq-dandelin {fig=g2-cnq-dandelin width=0.62}
Una sfera di Dandelin. La sfera tocca il cono lungo una circonferenza contenuta nel piano $\sigma$ e tocca il piano secante nel fuoco $F$. La retta $d$ dove i due piani si incontrano è la direttrice. Per un punto $P$ della sezione, i segmenti di tangente $PF$ e $PQ$ hanno la stessa lunghezza.
:::

L'eccentricità $\cos\beta / \cos\alpha$ è minore di $1$ quando il piano è meno ripido delle generatrici del cono ($\beta > \alpha$), e allora $\Pi$ taglia solo una delle due metà di $K$ secondo un'ellisse. È $1$ quando $\Pi$ è parallelo a una generatrice del cono e maggiore di $1$ quando $\Pi$ è più ripido. Sono i casi della @fig:cnq-opening. Per un'ellisse esiste una seconda sfera di Dandelin dall'altra parte di $\Pi$, che dà il secondo fuoco (@exr:cnq-two-spheres).

## La proprietà di riflessione

Una retta tangente a una conica è una retta che la incontra in un punto contato due volte. La @sec:cnq-five-points precisa questa idea (@def:cnq-tangent). Qui usiamo un fatto. Sia $q$ un polinomio di grado $2$ il cui insieme degli zeri è la conica. Se $q$ è positivo su una retta per un punto $P$ della conica, tranne che in $P$, allora la retta è la tangente in $P$. Infatti $t \mapsto q(P + t v)$ è un polinomio di grado al massimo $2$ che vale $0$ per $t = 0$ ed è positivo altrove, quindi $t = 0$ è una radice doppia.

::: proposition prop:cnq-reflective (Proprietà di riflessione) {lean="none: the proof is long and is left to a later pass"}
1. Sia $P$ un punto di un'ellisse di fuochi $F_1$ e $F_2$. La tangente in $P$ forma angoli uguali con $PF_1$ e $PF_2$.
2. Sia $P$ un punto di una parabola di fuoco $F$ e direttrice $d$, e sia $D$ il piede della perpendicolare da $P$ a $d$. La tangente in $P$ divide a metà l'angolo $FPD$.
:::

::: proof
Per il punto 1, sia $\ell$ la retta per $P$ che forma angoli uguali con $PF_1$ e $PF_2$ e sta all'esterno dell'angolo $F_1 P F_2$. Sia $F_2'$ il simmetrico di $F_2$ rispetto a $\ell$. Allora $F_1$, $P$, $F_2'$ sono allineati, per la legge della riflessione. Per $X \in \ell$ con $X \ne P$,
$$ |XF_1| + |XF_2| = |XF_1| + |XF_2'| > |F_1 F_2'| = |PF_1| + |PF_2| = 2a $$
per la disuguaglianza triangolare. Ora poni $g(X) = x^2/a^2 + y^2/b^2 - 1$ nelle coordinate standard. Se $g(X) \le 0$, la semiretta da $F_1$ per $X$ esce dalla regione convessa $g \le 0$ in un punto $Y$ dell'ellisse, con $X$ sul segmento $F_1 Y$. Allora $|XF_1| + |XF_2| \le |XF_1| + |XY| + |YF_2| = 2a$. Quindi $g > 0$ su $\ell$ tranne che in $P$, e $\ell$ è la tangente in $P$.

Per il punto 2, sia $\ell$ la bisettrice dell'angolo $FPD$. Poiché $|PF| = |PD|$, la riflessione rispetto a $\ell$ scambia $F$ e $D$. Per $X \in \ell$ con $X \ne P$ si ha $|XF| = |XD| > \operatorname{dist}(X, d)$, poiché $XD$ non è perpendicolare a $d$. Quindi $q(X) = |XF|^2 - \operatorname{dist}(X, d)^2$, un polinomio di grado $2$, è positivo su $\ell$ tranne che in $P$.
:::

Quindi un raggio di luce che parte da un fuoco di uno specchio ellittico va all'altro fuoco, e i raggi paralleli all'asse di uno specchio parabolico si incontrano nel fuoco. La @fig:cnq-reflective mostra entrambi i casi. Anche l'iperbole ha una proprietà di riflessione (@exr:cnq-hyperbola-reflect).

::: figure fig:cnq-reflective {fig=g2-cnq-reflective}
La proprietà di riflessione. (a) In un punto $P$ di un'ellisse, la tangente forma angoli uguali con $PF_1$ e $PF_2$. (b) In un punto $P$ di una parabola, la tangente forma angoli uguali con $PF$ e con il raggio che arriva in $P$ parallelo all'asse.
:::

::: check chk:cnq-conics
1. Trova l'eccentricità, i fuochi e le direttrici dell'ellisse $x^2/25 + y^2/9 = 1$.
2. Un piano forma un angolo di $60°$ con l'asse di un cono di semiapertura $45°$. Qual è il tipo della sezione?
3. Trova l'equazione dell'iperbole di fuochi $(\pm 5, 0)$ e $\bigl| |PF_1| - |PF_2| \bigr| = 6$.
:::
