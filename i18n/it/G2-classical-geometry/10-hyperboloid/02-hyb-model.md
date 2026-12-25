---
title: Il modello dell'iperboloide
source: content/G2-classical-geometry/10-hyperboloid/02-hyb-model.md
source_hash: "22b556b2"
translator: agent
reviewed_by: ""
---

La sfera unitaria è l'insieme dei vettori con $x \cdot x = 1$. Il suo cugino per la forma di Lorentz è l'insieme con $\langle x, x \rangle = -1$. Questo insieme ha due falde e ne teniamo una.

::: definition def:hyb-hyperboloid (Modello dell'iperboloide)
Il **modello dell'iperboloide** del piano iperbolico è l'insieme
$$\mathbf{H}^2 = \{ x \in \mathbb{R}^3 : \langle x, x \rangle = -1, \ x_3 > 0 \},$$
con la distanza della @def:hyb-distance e le rette della @def:hyb-line.
:::

::: lean def:hyb-hyperboloid
:::

Sopra ogni punto $(x_1, x_2)$ del piano si trova esattamente un punto $(x_1, x_2, \sqrt{1 + x_1^2 + x_2^2})$ di $\mathbf{H}^2$. Il punto più basso $e_3 = (0, 0, 1)$ svolge il ruolo dell'origine.

## Distanza

Siano $x$ e $y$ punti di $\mathbf{H}^2$. Per il @thm:hyb-reverse-cauchy-schwarz, $\langle x, y \rangle^2 \ge 1$ e $\langle x, y \rangle < 0$, quindi $-\langle x, y \rangle \ge 1$. La funzione $\cosh$ manda $[0, \infty)$ su $[1, \infty)$ ed è crescente (@def:cosh). La sua inversa è $\operatorname{arcosh}$.

::: definition def:hyb-distance (Distanza)
La distanza di due punti $x$ e $y$ di $\mathbf{H}^2$ è il numero $d(x, y) \ge 0$ tale che
$$\cosh d(x, y) = -\langle x, y \rangle.$$
:::

::: lean def:hyb-distance
:::

La distanza è $0$ esattamente quando vale l'uguaglianza nel @thm:hyb-reverse-cauchy-schwarz. Allora $y = a x$, e le condizioni $\langle y, y \rangle = -1$ e $y_3 > 0$ obbligano $a = 1$. La disuguaglianza triangolare è il @thm:hyb-triangle-inequality qui sotto.

::: example ex:hyb-distance (Punti lungo un ramo)
Sia $p(t) = (\sinh t, 0, \cosh t)$, un punto di $\mathbf{H}^2$ per ogni numero reale $t$. Allora
$$-\langle p(s), p(t) \rangle = \cosh s \cosh t - \sinh s \sinh t = \cosh(t - s),$$
quindi $d(p(s), p(t)) = |t - s|$. Il ramo della @fig:hyb-light-cone è percorso con velocità $1$.
:::

## Rette

Sulla sfera una circonferenza massima è tagliata da un piano per $0$. Qui facciamo lo stesso con le rette.

::: definition def:hyb-line (Retta iperbolica)
Una **retta iperbolica** è un insieme non vuoto $\mathbf{H}^2 \cap W$, dove $W$ è un piano per $0$.
:::

::: lean def:hyb-line
:::

Un piano per $0$ è $\{ x : a \cdot x = 0 \}$ per un certo $a \ne 0$. Posto $n = J a$, il piano è $n^{\perp}$, e chiamiamo $n$ una normale della retta $\mathbf{H}^2 \cap n^{\perp}$.

::: proposition prop:hyb-line-normal (Normali delle rette) {lean="none: this library has not stated it yet"}
Sia $n \ne 0$. Il piano $n^{\perp}$ incontra $\mathbf{H}^2$ se e solo se $n$ è di tipo spazio.
:::

::: proof
Se $n^{\perp}$ contiene un punto $x$ di $\mathbf{H}^2$, allora $n$ appartiene a $x^{\perp}$, e $n$ è di tipo spazio per il @lem:hyb-complement. Viceversa, sia $n$ di tipo spazio. Una base ortogonale di $n^{\perp}$ (@thm:form-orthogonal-basis), insieme a $n$, è una base ortogonale di $\mathbb{R}^3$. Per la legge di Sylvester contiene un vettore $v$ con $\langle v, v \rangle < 0$, e $v \ne n$. Un multiplo di $v$ è un punto di $\mathbf{H}^2$ in $n^{\perp}$.
:::

D'ora in poi una normale è una normale unitaria, con $\langle n, n \rangle = 1$. È determinata a meno di segno, e scriviamo $L_n$ per la retta con normale $n$ (@fig:hyb-lines).

::: figure fig:hyb-lines {fig=g2-hyb-lines width=0.72}
Il piano con normale $m = (\cosh 0.6, 0, \sinh 0.6)$ taglia la falda in una retta iperbolica per $p = (\sinh 0.6, 0, \cosh 0.6)$. La normale si trova all'esterno del cono di luce. In senso euclideo non è perpendicolare al piano.
:::

Sia $p$ un punto di $L_n$. La retta $n^{\perp} \cap p^{\perp}$ contiene un vettore $u$ con $\langle u, u \rangle = 1$, per il @lem:hyb-complement, e $p$ e $u$ generano $n^{\perp}$. Un vettore $a p + b u$ appartiene a $\mathbf{H}^2$ quando $b^2 - a^2 = -1$ e $a > 0$, per il punto 2 del @thm:hyb-reverse-cauchy-schwarz. Quindi
$$L_n = \{ \gamma(t) = \cosh t \, p + \sinh t \, u : t \in \mathbb{R} \},$$
e come nell'@ex:hyb-distance, $d(\gamma(s), \gamma(t)) = |t - s|$. Ogni retta è una copia di $\mathbb{R}$.

::: proposition prop:hyb-unique-line (La retta per due punti) {lean="none: this library has not stated it yet"}
Per due punti distinti $x$ e $y$ di $\mathbf{H}^2$ passa esattamente una retta iperbolica. Una sua normale è $J(x \times y)$, scalata in modo che $\langle n, n \rangle = 1$.
:::

::: proof
I punti non sono multipli l'uno dell'altro, quindi generano un piano per $0$. Per $n = J(x \times y)$ si ha $\langle n, x \rangle = (x \times y) \cdot x = 0$, e allo stesso modo $\langle n, y \rangle = 0$. Il prodotto vettoriale non è $0$ (@def:cross-product).
:::

## Angoli e disuguaglianza triangolare

Siano $x \ne y$ punti alla distanza $a$. Il vettore $x + \langle x, y \rangle y$ appartiene a $y^{\perp}$, e la sua forma con sé stesso è $\langle x, y \rangle^2 - 1 = \sinh^2 a$. Quindi
$$x = \cosh a \, y + \sinh a \, u$$
per un versore $u$ di $y^{\perp}$, la direzione da $y$ a $x$. Su $y^{\perp}$ la forma è un prodotto scalare.

::: definition def:hyb-angle (Angolo)
Siano $x$ e $z$ punti diversi da $y$, con direzioni $u$ e $v$ da $y$. L'angolo in $y$ tra i segmenti verso $x$ e verso $z$ è il numero $\theta$ in $[0, \pi]$ con $\cos \theta = \langle u, v \rangle$.
:::

::: lean def:hyb-angle
:::

::: theorem thm:hyb-triangle-inequality (Disuguaglianza triangolare) {lean="none: the proof is long and is left to a later pass"}
Per punti $x$, $y$, $z$ di $\mathbf{H}^2$ con $a = d(y, x)$, $b = d(y, z)$ e l'angolo $\theta$ in $y$,
$$\cosh d(x, z) = \cosh a \cosh b - \sinh a \sinh b \cos \theta.$$
Quindi $d(x, z) \le d(x, y) + d(y, z)$, con uguaglianza esattamente quando $y$ appartiene alla retta per $x$ e $z$ e sta fra loro.
:::

::: proof
Per $a, b > 0$ scriviamo $x = \cosh a \, y + \sinh a \, u$ e $z = \cosh b \, y + \sinh b \, v$. Poiché $u$ e $v$ appartengono a $y^{\perp}$, il prodotto $-\langle x, z \rangle$ è il membro di destra. Ora $\langle u, v \rangle \ge -1$, con uguaglianza solo per $v = -u$. Quindi $\cosh d(x, z) \le \cosh(a + b)$. L'uguaglianza mette $x$ e $z$ sulla retta $\cosh t \, y + \sinh t \, u$, in $t = a$ e $t = -b$.
:::

Quindi $d$ è una metrica. La formula è il teorema del coseno iperbolico, alla base della @sec:hyb-trigonometry.

::: check chk:hyb-model
1. Trova il punto di $\mathbf{H}^2$ sopra $(0, 1)$ e la sua distanza da $e_3$.
2. Trova una normale unitaria della retta per $e_3$ e $(\sinh 1, 0, \cosh 1)$.
3. $(0, 0, 1)$ è la normale di una retta iperbolica? E $(1, 1, 1)$?
:::
