---
title: Soluzioni
source: content/G2-classical-geometry/06-conics-quadrics/solutions.md
source_hash: "f87a31dc"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cnq-conics
1. $a = 5$, $b = 3$, quindi $e = \sqrt{1 - 9/25} = 4/5$. I fuochi sono $(\pm 4, 0)$ e le direttrici sono $x = \pm 25/4$.
2. Il piano è meno ripido delle generatrici del cono, poiché $60° > 45°$. Quindi la sezione è un'ellisse, con $e = \cos 60° / \cos 45° = 1/\sqrt2$.
3. $a = 3$ e $c = 5$, quindi $b^2 = 16$ e l'iperbole è $x^2/9 - y^2/16 = 1$.
:::

::: answer chk:cnq-matrices
1. $\hat A$ ha righe $(0, 1, -2)$, $(1, 0, 3)$ e $(-2, 3, -1)$.
2. Sì: $\det \hat A = -\det A = 0$. La conica è $(x + 2y - 1)(x + 2y + 1)$, due rette parallele.
3. Non cambia, poiché la matrice $\hat M$ di una traslazione ha $\det \hat M = 1$.
:::

::: answer chk:cnq-euclidean
1. $\operatorname{tr} A = 0$, $\det A = -1/4$ e $\det \hat A = 1/4$.
2. $\lambda = \pm 1/2$ e $k = -1$, quindi $x^2/2 - y^2/2 - 1$, con $a = b = \sqrt2$.
3. $\operatorname{tr} A = 1$ e $\det \hat A = -1/4$, quindi $p^2 = 1/4$ e $p = 1/2$.
:::

::: answer chk:cnq-affine
1. $\det A = -3$ e $\det \hat A = 3 \ne 0$: un'iperbole.
2. $\det A = 0$ e $\det \hat A = -1/4 \ne 0$: una parabola.
3. L'ellisse immaginaria e le due rette parallele immaginarie non hanno punti reali. Il punto ne ha esattamente uno.
:::

::: answer chk:cnq-quadrics
1. È $x^2 + y^2 - (z + 1)^2 + 1$, un iperboloide a due falde.
2. Le rette $x = 1$, $z = y$ e $y = 1$, $z = x$.
3. Righe 2, 3 e 8, dove $\hat A$ ha un numero pari di autovalori negativi e nessuno nullo.
:::

::: answer chk:cnq-five-points
1. $A P + b = (2, 4)$, quindi la retta tangente è $2(x - 2) + 4(y - 1) = 0$, ovvero $x + 2y = 4$.
2. Sì, $y(y - 1)$. Non ci sono quattro punti su una retta, quindi è unica. È degenere, poiché tre punti stanno su $y = 0$.
3. $x(x - 1)$, $y(y - 1)$ e $(x - y)(x + y - 1)$.
:::

::: answer chk:cnq-compute
1. Tutti gli elementi diagonali sono $0$, quindi somma la riga e la colonna $2$ alla riga e alla colonna $1$. Questo dà le righe $(2, 1)$ e $(1, 0)$. Il pivot $2$ è positivo, e eliminando la sua riga e la sua colonna resta $-1/2$. La segnatura è $(1, 1)$.
2. $A$ ha segnatura $(0, 2)$, quindi il programma cambia i segni e trova $(2, 0)$ e $(2, 1)$: un'ellisse.
3. $\alpha = 1$, $\beta = 0$, $\gamma = -1$, e $\beta^2 - \alpha \gamma = 1 > 0$. La retta incontra la parabola nei due punti $(\pm 1, 1)$.
:::

## Esercizi

::: solution exr:cnq-type-ellipse
$A$ ha righe $(3, 1)$ e $(1, 3)$, con autovalori $4$ su $(1, 1)/\sqrt2$ e $2$ su $(1, -1)/\sqrt2$. In queste coordinate la conica è $4 s_1^2 + 2 s_2^2 = 1$, un'ellisse con centro $0$. I suoi assi sono le rette $y = x$ e $y = -x$, con semiassi $1/2$ lungo $y = x$ e $1/\sqrt2$ lungo $y = -x$.
:::

::: solution exr:cnq-ecc-axes
$e = \sqrt{1 - b^2/a^2} = \sqrt{1 - 25/169} = 12/13$, e i fuochi $(\pm e a, 0) = (\pm 12, 0)$ distano $24$ tra loro. $e = 1/2$ esattamente quando $b^2 / a^2 = 3/4$, cioè quando $b = (\sqrt3/2) a$.
:::

::: solution exr:cnq-parabola-matrix
La conica è $q = x^2 + 2x - y$, quindi $A = \operatorname{diag}(1, 0)$, $b = (1, -1/2)$ e $c = 0$. $\hat A$ ha righe $(1, 0, 1)$, $(0, 0, -1/2)$ e $(1, -1/2, 0)$. $\det A = 0$ e $\det \hat A = -1/4$. $A$ ha segnatura $(1, 0)$, e $\hat A$ ha segnatura $(2, 1)$, poiché $\det \hat A < 0$ e $a_{11} > 0$. Questa è la parabola della tabella.
:::

::: solution exr:cnq-degenerate-family
$\hat A$ ha righe $(1, 0, 1)$, $(0, -1, 0)$, $(1, 0, t)$, e $\det \hat A = 1 - t$. Quindi la conica è degenere per $t = 1$, quando diventa $(x + 1)^2 - y^2 = (x + 1 - y)(x + 1 + y)$: le rette $y = x + 1$ e $y = -x - 1$, che si intersecano in $(-1, 0)$.
:::

::: solution exr:cnq-normal-form
$A$ ha righe $(1, 2)$ e $(2, 1)$, con autovalori $3$ su $(1, 1)/\sqrt2$ e $-1$ su $(1, -1)/\sqrt2$. Il centro risolve $A t = (3, 3)$, quindi $t = (1, 1)$, e $q(t) = 2$. Quindi $q = 3 s_1^2 - s_2^2 + 2$. Moltiplica per $-1/2$ e scambia gli assi: la forma normale è $x^2/2 - y^2/(2/3) - 1$, un'iperbole con centro in $(1, 1)$ e asse focale lungo $(1, -1)$. Verifica: $\operatorname{tr} A = 2 = 3 - 1$, $\det A = -3$ e $\det \hat A = -6$, quindi $k = -6 / -3 = 2$.
:::

::: solution exr:cnq-five-concrete
Scrivi $q = a x^2 + h xy + a' y^2 + d x + e y + c$. Il punto $(0, 0)$ dà $c = 0$, poi $(1, 0)$ dà $d = -a$ e $(0, 1)$ dà $e = -a'$. I punti $(2, 1)$ e $(1, 2)$ danno $2a + 2h = 0$ e $2a' + 2h = 0$. Quindi $a = a' = -h$, e con $a = 1$ la conica è $x^2 - xy + y^2 - x - y$. Ha $\det A = 3/4 > 0$ e $\det \hat A = -3/4$, di segno opposto a $a_{11}$, quindi è un'ellisse.
:::

::: solution exr:cnq-hyperboloid-lines
Qui $w = (1, 1)$, $z = 1$ e $J w = (-1, 1)$, quindi $u_\pm = ((1, 1) \pm (-1, 1))/2$, cioè $u_+ = (0, 1)$ e $u_- = (1, 0)$. Le rette sono $(1, 1 + t, 1 + t)$ e $(1 + t, 1, 1 + t)$. Sulla prima, $1 + (1 + t)^2 - (1 + t)^2 = 1$, e per la seconda è lo stesso con $x$ e $y$ scambiate.
:::

::: solution exr:cnq-hyperbola-reflect
Sia $|PF_1| - |PF_2| = 2a$, sia $\ell$ la bisettrice dell'angolo $F_1 P F_2$, e sia $F_2'$ il simmetrico di $F_2$ rispetto a $\ell$, che sta sul segmento $P F_1$, con $|F_1 F_2'| = 2a$. Per $X \in \ell$ con $X \ne P$, la disuguaglianza triangolare dà $|XF_1| - |XF_2| = |XF_1| - |XF_2'| < 2a$. In coordinate standard, con $F_2 = (c, 0)$, i punti del semipiano $x > 0$ con $|XF_1| - |XF_2| > 2a$ sono quelli con $g = x^2/a^2 - y^2/b^2 - 1 > 0$, per il @thm:cnq-two-foci. Quindi $g \le 0$ su $\ell$ vicino a $P$, e $t = 0$ è una radice doppia di $g(P + t v)$ per $v$ lungo $\ell$. Quindi $\ell$ è la tangente in $P$.
:::

::: hint exr:cnq-two-spheres
La seconda sfera tocca l'altro lato di $\Pi$ in $F_2$ e tocca $K$ lungo una circonferenza $C_2$. Per $P$ sull'ellisse, $|PF_1| = |PQ_1|$ e $|PF_2| = |PQ_2|$, dove $Q_1$, $Q_2$ sono i punti in cui la retta $VP$ incontra $C_1$ e $C_2$, poiché due segmenti di tangente da un punto a una sfera sono uguali. $P$ sta tra $Q_1$ e $Q_2$.
:::

::: hint exr:cnq-invariant-shape
Per l'ellisse $x^2/a^2 + y^2/b^2 - 1$, $\det A = 1/(a^2 b^2)$ e $\det \hat A = -1/(a^2 b^2)$. Usa la @prop:cnq-invariants per l'invarianza. Per l'@ex:cnq-euclidean, $1296 / 36^{3/2} = 6 = 3 \cdot 2$.
:::

::: hint exr:cnq-ruling-meet
Usa le rette per la circonferenza di gola: la retta della prima schiera per $(\cos\varphi, \sin\varphi, 0)$ ha direzione $(-\sin\varphi, \cos\varphi, 1)$, e la retta della seconda ha direzione $(\sin\varphi, -\cos\varphi, 1)$. Cerca un punto comune. La retta della prima schiera per l'angolo $\varphi$ e la retta della seconda per l'angolo $\varphi + \pi$ sono parallele.
:::

::: hint exr:cnq-no-lines
Sostituisci $p + t v$ nell'equazione e guarda il coefficiente di $t^2$. Sull'iperboloide $|z| \ge 1$, quindi una retta con $v_3 \ne 0$ ne esce, e una retta con $v_3 = 0$ richiede $v_1^2 + v_2^2 = 0$. Sul paraboloide il coefficiente $v_1^2 + v_2^2$ deve essere $0$, quindi la retta è verticale.
:::

::: hint exr:cnq-compute-five
Salta le estrazioni con un punto ripetuto. In una prova, circa il $63\%$ delle estrazioni ha dato iperboli, il $27\%$ ellissi e l'$8\%$ coniche degeneri, quasi sempre perché tre punti erano allineati, e nessuna parabola: una parabola richiede $\det A = 0$, un'equazione in più. La retta tangente in $P_1$ ha direzione $J(A P_1 + b)$.
:::

::: hint exr:cnq-cylinder
Ogni sfera di raggio $r$ interna al cilindro lo tocca lungo una circonferenza orizzontale. I due segmenti di tangente da $P$ alle sfere stanno lungo la retta del cilindro per $P$, e la loro somma è la distanza $2r / \sin\beta$ tra le due circonferenze di contatto. L'asse minore è orizzontale, con lunghezza $2r$.
:::

::: hint exr:cnq-apollonius
Per l'ellisse, poni $x = X + a$ in $X^2/a^2 + y^2/b^2 = 1$. Allora $y^2 = (2b^2/a) x - (b^2/a^2) x^2$. Le parole greche parabolē, elleipsis e hyperbolē significano applicazione, difetto ed eccesso.
:::

::: hint exr:cnq-sylvester
Supponi che $\sum_i d_i y_i^2$ abbia $r$ coefficienti positivi e $\sum_i e_i z_i^2$ abbia $r' < r$. Le $r'$ equazioni $z_i = 0$ per gli $e_i$ positivi, insieme alle $y_j = 0$ per gli $n - r$ coefficienti $d_j \le 0$, ammettono una soluzione non nulla, poiché sono $r' + n - r < n$. Valuta entrambe le forme su di essa.
:::
