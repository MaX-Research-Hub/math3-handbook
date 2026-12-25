---
title: La classificazione euclidea
source: content/G2-classical-geometry/06-conics-quadrics/03-cnq-euclidean.md
source_hash: "d0686ec1"
translator: agent
reviewed_by: ""
---

Nell'@ex:sym-ellipse di A1, una rotazione trasforma $5x^2 + 4xy + 2y^2 = 6$ in un'ellisse senza termine $xy$. Lì il centro della conica era $0$. Ora ammettiamo termini lineari. Un'isometria del piano è $x \mapsto R x + t$ con una matrice ortogonale $R$ (@thm:ipl-affine). Essa cambia le matrici di una conica secondo l'@eq:cnq-change, con $M = R$.

::: theorem thm:cnq-euclidean-normal-form (Forma normale euclidea) {lean="none: the proof needs the spectral theorem for symmetric matrices, and it is long"}
Per ogni conica $q$ esiste un'isometria che, a meno di un fattore non nullo, porta $q$ a una delle seguenti coniche, con $a \ge b > 0$ e $p > 0$.

| Forma normale | Nome | Forma normale | Nome |
| --- | --- | --- | --- |
| $x^2/a^2 + y^2/b^2 - 1$ | ellisse | $x^2/a^2 + y^2/b^2$ | punto |
| $x^2/a^2 + y^2/b^2 + 1$ | ellisse immaginaria | $x^2/a^2 - y^2/b^2$ | due rette incidenti |
| $x^2/a^2 - y^2/b^2 - 1$ | iperbole | $x^2 - a^2$ | due rette parallele |
| $y^2 - 2 p x$ | parabola | $x^2 + a^2$ | due rette parallele immaginarie |
| | | $x^2$ | retta doppia |

Per l'iperbole la condizione $a \ge b$ non è richiesta. Per il punto e le rette incidenti $b = 1$.
:::

::: proof
Per il teorema spettrale (@thm:spectral-real) esiste una matrice ortogonale $R$ tale che $R^{\mathsf T} A R = \operatorname{diag}(\lambda_1, \lambda_2)$. Possiamo assumere $\det R = 1$, cambiando il segno di una colonna. Dopo la rotazione $x = R x'$,
$$ q = \lambda_1 x_1^2 + \lambda_2 x_2^2 + 2 b_1' x_1 + 2 b_2' x_2 + c , $$
dove omettiamo gli apici su $x$. Poiché $A \ne 0$, almeno un $\lambda_k$ non è nullo. Sia $\lambda_1 \ne 0$.

Se anche $\lambda_2 \ne 0$, la traslazione $x_k \mapsto x_k - b_k' / \lambda_k$ completa entrambi i quadrati e dà $\lambda_1 x_1^2 + \lambda_2 x_2^2 + k$. Moltiplichiamo $q$ per $\pm 1/|k|$ quando $k \ne 0$. Se $\lambda_1$ e $\lambda_2$ hanno lo stesso segno, si ottiene l'ellisse, l'ellisse immaginaria o il punto. Se hanno segni opposti, si ottiene l'iperbole, dopo uno scambio degli assi, o le rette incidenti. Lo scambio è una rotazione di $\pi/2$, e permette anche di avere $a \ge b$.

Se $\lambda_2 = 0$, completiamo il quadrato in $x_1$ e otteniamo $\lambda_1 x_1^2 + 2 b_2' x_2 + c'$. Se $b_2' \ne 0$, trasliamo $x_2$ di $c' / (2 b_2')$ per eliminare $c'$. Si ottiene $\lambda_1 x_1^2 + 2 b_2' x_2$. Una rotazione di $\pm\pi/2$ e il fattore $1/\lambda_1$ danno $y^2 - 2 p x$ con $p = |b_2' / \lambda_1|$. Se $b_2' = 0$, si ottiene $\lambda_1 x_1^2 + c'$, che dà le ultime tre forme.
:::

La @fig:cnq-normal-form mostra un esempio. Gli assi di una conica a centro sono i suoi assi principali, gli autovettori di $A$ (@cor:principal-axes).

::: example ex:cnq-euclidean (Una forma normale)
Sia $q = 5x^2 + 4xy + 8y^2 - 18x - 36y + 9$. Qui $A$ ha righe $(5, 2)$ e $(2, 8)$, con autovalori $4$ e $9$ e autovettori unitari $u_1 = (2, -1)/\sqrt5$ e $u_2 = (1, 2)/\sqrt5$. Il centro risolve $A t = (9, 18)$, quindi $t = (1, 2)$, e $q(t) = -36$. Nelle coordinate $x = t + s_1 u_1 + s_2 u_2$,
$$ q = 4 s_1^2 + 9 s_2^2 - 36 , \qquad \text{oppure} \qquad \frac{s_1^2}{9} + \frac{s_2^2}{4} = 1 . $$
Quindi $q$ è un'ellisse con centro $(1, 2)$, semiassi $3$ e $2$, asse maggiore lungo $u_1$ ed eccentricità $\sqrt5/3$.
:::

::: figure fig:cnq-normal-form {fig=g2-cnq-normal-form}
La forma normale euclidea. (a) L'ellisse $5x^2 + 4xy + 8y^2 - 18x - 36y + 9 = 0$ dell'@ex:cnq-euclidean, con centro $(1, 2)$ e assi lungo gli autovettori $u_1$ e $u_2$. (b) La sua forma normale $x^2/9 + y^2/4 = 1$, dopo una traslazione e una rotazione.
:::

## Invarianti

La forma normale di una conica è unica. Per dimostrarlo cerchiamo dei numeri che un'isometria non cambia.

::: proposition prop:cnq-invariants (Invarianti di una conica) {lean="none: the proof needs the Euclidean normal form, which this library has not stated yet"}
Per un'isometria, i numeri $\operatorname{tr} A$, $\det A$ e $\det \hat A$ non cambiano. Per $q \mapsto \lambda q$ vengono moltiplicati rispettivamente per $\lambda$, $\lambda^2$ e $\lambda^3$. In particolare:

1. Se $\det A \ne 0$, la forma normale è $\lambda_1 x^2 + \lambda_2 y^2 + k$, dove $\lambda_1$, $\lambda_2$ sono le radici di $\lambda^2 - (\operatorname{tr} A) \lambda + \det A$ e $k = \det \hat A / \det A$.
2. Se $\det A = 0$ e $\det \hat A \ne 0$, la conica è una parabola con $p^2 = -\det \hat A / (\operatorname{tr} A)^3$.
:::

::: proof
Per un'isometria $x = R x' + t$, l'@eq:cnq-change dà $A' = R^{\mathsf T} A R = R^{-1} A R$. Questa matrice è simile ad $A$, quindi ha la stessa traccia e lo stesso determinante. Inoltre $\det \hat A' = (\det R)^2 \det \hat A = \det \hat A$. Il fattore $\lambda$ moltiplica un determinante $2 \times 2$ per $\lambda^2$ e uno $3 \times 3$ per $\lambda^3$.

Per il punto 1, la forma $\lambda_1 x^2 + \lambda_2 y^2 + k$ ha $\operatorname{tr} A = \lambda_1 + \lambda_2$, $\det A = \lambda_1 \lambda_2$ e $\det \hat A = \lambda_1 \lambda_2 k$. Per il punto 2, la dimostrazione del @thm:cnq-euclidean-normal-form porta $q$ a $\lambda x^2 + 2 \beta y$, senza bisogno di un fattore. La sua matrice ha $\operatorname{tr} A = \lambda$ e $\det \hat A = -\lambda \beta^2$. È la parabola $x^2 = -2(\beta/\lambda) y$, quindi $p^2 = \beta^2 / \lambda^2 = -\det \hat A / (\operatorname{tr} A)^3$.
:::

Quindi gli invarianti determinano la forma normale quando $\det A \ne 0$ e per la parabola. Per le ultime tre forme del @thm:cnq-euclidean-normal-form, la distanza $2a$ tra le due rette la determina. Per esempio, l'ellisse dell'@ex:cnq-euclidean ha $\operatorname{tr} A = 13$, $\det A = 36$ e $\det \hat A = -1296$. Quindi $k = -36$, e $\lambda_1$, $\lambda_2$ sono le radici $4$ e $9$ di $\lambda^2 - 13 \lambda + 36$. I numeri $(\operatorname{tr} A)^2 / \det A$ e $(\det \hat A)^2 / (\det A)^3$ non cambiano per $q \mapsto \lambda q$. Il primo determina il rapporto $\lambda_1 / \lambda_2$, e quindi la forma di una conica a centro a meno di similitudini. Per l'ellisse $x^2/a^2 + y^2/b^2 = 1$ il secondo è $a^2 b^2$, che dà l'area $\pi a b$ (@exr:cnq-invariant-shape).

::: check chk:cnq-euclidean
1. Calcola $\operatorname{tr} A$, $\det A$ e $\det \hat A$ per la conica $xy - 1$.
2. Trova la forma normale euclidea di $xy - 1$.
3. Trova $p$ nella forma normale della parabola $x^2 - y$.
:::
