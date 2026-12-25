---
title: Soluzioni
source: content/G2-classical-geometry/10-hyperboloid/solutions.md
source_hash: "ee209aa1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hyb-lorentz
1. $(1, 1, 2)$ ha valore $-2$ ed è di tipo tempo, $(3, 4, 5)$ ha $0$ ed è di tipo luce, e $(2, 0, 1)$ ha $3$ ed è di tipo spazio.
2. $\langle x, y \rangle = -2$, $\langle x, x \rangle = -1$ e $\langle y, y \rangle = -2$, e $4 \ge 2$.
3. Per esempio $(1, 0, 0)$. È di tipo spazio, poiché $e_3$ è di tipo tempo e la forma è positiva su $e_3^{\perp}$.
:::

::: answer chk:hyb-model
1. $(0, 1, \sqrt{2})$, alla distanza $\operatorname{arcosh} \sqrt{2} \approx 0.881$.
2. $\pm (0, 1, 0)$, che è ortogonale a entrambi i punti e ha $\langle n, n \rangle = 1$.
3. No, $(0, 0, 1)$ è di tipo tempo. Sì, $(1, 1, 1)$ ha $\langle n, n \rangle = 1$.
:::

::: answer chk:hyb-lorentz-group
1. $J^{\mathsf{T}} J J = J$, quindi $J$ appartiene a $\mathrm{O}(2,1)$. Il suo elemento $a_{33} = -1$ è negativa, quindi non appartiene a $\mathrm{O}^+(2,1)$.
2. $\operatorname{diag}(1, -1, 1)$, e il prodotto è $\operatorname{diag}(-1, -1, 1) = R_\pi$.
3. Il vettore $(\sinh 2, 0, \cosh 2 - 1) = 2 \sinh 1 \, (\cosh 1, 0, \sinh 1)$ dà $n = (\cosh 1, 0, \sinh 1)$, a meno del segno.
:::

::: answer chk:hyb-classification
1. $\cosh(\ln 2) = 5/4$, quindi la traccia è $3.5 > 3$. È una traslazione.
2. $\operatorname{diag}(-1, -1, 1) = R_\pi$, con traccia $-1$. È ellittica e fissa $e_3$.
3. La traccia è $3$, e $P_1$ fissa $(-1, 0, 1)$.
:::

::: answer chk:hyb-trigonometry
1. $\cosh c = \cosh^2 1 \approx 2.381$, quindi $c \approx 1.513$. Il valore euclideo è $\sqrt{2} \approx 1.414$.
2. No. La somma degli angoli sarebbe $\pi$, contro il @thm:hyb-angle-sum.
3. Ogni angolo tende a $0$, quindi il difetto tende a $\pi$.
:::

::: answer chk:hyb-parallels
1. $\cosh 1 \approx 1.543 > 1$. Le rette sono ultraparallele, alla distanza $1$.
2. $\langle e_3, n \rangle = -\sinh 2$, quindi la distanza è $2$.
3. $\sin \Pi = 1 / \cosh(\ln 3) = 0.6$, quindi $\Pi = 2 \arctan(1/3) \approx 0.644$.
:::

::: answer chk:hyb-compute
1. $n_1 = (\cosh 1, 0, \sinh 1)$, come nel @chk:hyb-lorentz-group.
2. Il determinante è $1$ e la traccia è $-1$, quindi risulta ellittica.
3. Per punti vicini perde metà delle cifre.
:::

## Esercizi

::: solution exr:hyb-distance-example
I punti sollevati sono $(1, 0, \sqrt{2})$ e $(0, 1, \sqrt{2})$, con $\langle x, y \rangle = -2$. Quindi $d = \operatorname{arcosh} 2 \approx 1.317$.
:::

::: solution exr:hyb-vector-type
$(1, 2, 2)$ ha valore $1$ ed è di tipo spazio. $(2, 1, 3)$ ha $-4$ ed è di tipo tempo, con il punto $(1, 1/2, 3/2)$. $(0, 3, 3)$ è di tipo luce.
:::

::: solution exr:hyb-reflection-branch
$\langle p(t), n \rangle = \sinh(t - s)$. Per $2 \sinh A \cosh B = \sinh(A + B) + \sinh(A - B)$, la prima coordinata di $r_n p(t)$ è $\sinh t - 2 \sinh(t - s) \cosh s = \sinh(2s - t)$. Allo stesso modo l'ultima è $\cosh(2s - t)$.
:::

::: solution exr:hyb-lightlike-product
Scrivi $\ell = (w, |w|)$ e $\ell' = (w', |w'|)$ con $w, w'$ in $\mathbb{R}^2$. Allora $\langle \ell, \ell' \rangle = w \cdot w' - |w| \, |w'| \le 0$, con uguaglianza esattamente quando $w' = a w$ con $a > 0$.
:::

::: solution exr:hyb-transitive
Qui $\cosh r = \sqrt{3}$, $\sinh r = \sqrt{2}$ e $\phi = \pi / 4$. Quindi $A = R_{\pi/4} B_r$ ha righe $(\sqrt{6}/2, -\sqrt{2}/2, 1)$, $(\sqrt{6}/2, \sqrt{2}/2, 1)$ e $(\sqrt{2}, 0, \sqrt{3})$.
:::

::: solution exr:hyb-translation-distance
$B_t x = (\sinh t \cosh y, \sinh y, \cosh t \cosh y)$, quindi $-\langle x, B_t x \rangle = \cosh t \cosh^2 y - \sinh^2 y$, che è la tesi. I punti dell'asse, $y = 0$, si muovono meno, di $t$.
:::

::: solution exr:hyb-pythagoras-compare
Per il @thm:hyb-pythagoras, $f(c^2) = f(a^2) + f(b^2)$. Poiché $f'(u) = \tanh(\sqrt{u}) / (2 \sqrt{u})$ decresce, $f$ è strettamente concava con $f(0) = 0$. Quindi $f(u + v) < f(u) + f(v)$ per $u, v > 0$. Quindi $f(a^2 + b^2) < f(c^2)$, e $f$ cresce.
:::

::: solution exr:hyb-equilateral
Per l'@ex:hyb-equilateral, $\cosh s / (1 + \cosh s) = 1 / \sqrt{2}$, quindi $\cosh s = 1 + \sqrt{2}$ e $s \approx 1.529$. Il difetto è $\pi / 4$.
:::

::: solution exr:hyb-two-reflections-type
Per la @prop:hyb-two-reflections: $c = \cosh 1$ dà una traslazione di $2$. $c = 0$ dà una rotazione di $\pi$ attorno a $e_3$. $n = (1, 1, 1)$ è una normale unitaria con $c = 1$, quindi il prodotto è parabolico, con il punto ideale comune $(0, 1, 1)$.
:::

::: solution exr:hyb-solve-sss
Il sistema dà $\alpha \approx 0.3295$, $\beta \approx 0.6264$, $\gamma \approx 1.6237$ e il difetto $0.5620$. Gli angoli euclidei sono $0.505$, $0.812$ e $1.823$. Tutti e tre i rapporti $\sin \alpha / \sinh a$ valgono $0.27534$.
:::

::: solution exr:hyb-classification-proof
Un $\ell$ di tipo luce con $\ell_3 > 0$ ha $\langle \ell, e_3 \rangle < 0$, quindi $\langle A \ell, A e_3 \rangle < 0$, e $A \ell$ ha ultima coordinata positiva. Quindi $A$ manda punti ideali in punti ideali.

Traslazione: sia $A m = m$ con $m$ di tipo spazio. Allora $A$ manda in sé $m^{\perp}$ e i suoi due punti ideali $\ell_1, \ell_2$. Se $A \ell_1 = a \ell_2$ e $A \ell_2 = b \ell_1$, allora $a b = 1$ e $\ell_1 + a \ell_2$ è un vettore fisso di tipo tempo (@exr:hyb-lightlike-product). Quindi $A \ell_1 = e^t \ell_1$ e $A \ell_2 = e^{-t} \ell_2$, con $t > 0$ dopo uno scambio. Scaliamo in modo che $\langle \ell_1, \ell_2 \rangle = -2$. La matrice $G$ che manda $e_2$, $(1, 0, 1)$, $(-1, 0, 1)$ in $m$, $\ell_1$, $\ell_2$ conserva la forma su una base e appartiene a $\mathrm{O}^+(2,1)$. Allora $G^{-1} A G$ agisce su questa base come $B_t$.

Parabolica: sia $A \ell = \ell$ con $\ell$ di tipo luce. Se $A$ avesse un autovalore diverso da $1$, sia $W$ il piano su cui $A - I$ è invertibile. Da $\langle \ell, A w \rangle = \langle A \ell, A w \rangle = \langle \ell, w \rangle$ si ottiene $W \subseteq \ell^{\perp}$, quindi $W = \ell^{\perp}$ contiene $\ell$, una contraddizione. Quindi la traccia è $3$. Ruotiamo in modo che $\ell = (-1, 0, 1)$. Allora $A e_2 = e_2 + a \ell$ con $a \ne 0$, cioè è $P_a e_2$. Quindi $P_a^{-1} A$ fissa il piano $\ell^{\perp}$, e $A = P_a$ per il @lem:hyb-fixed-vector.
:::

::: solution exr:hyb-ultraparallel-distance
Il vettore $k$ è ortogonale a $m$ e $n$, ed è di tipo spazio. Portiamo $L_k$ sull'asse $L_{e_2}$. Allora $m = \pm (\cosh u, 0, \sinh u)$ e $n = \pm (\cosh v, 0, \sinh v)$, e $\langle p(t), m \rangle = \pm \sinh(t - u)$. Quindi $L_m$ incontra l'asse in $p(u)$ e $L_n$ in $p(v)$, alla distanza $|u - v|$, e $|c| = \cosh(u - v)$. Le rette sono perpendicolari poiché le loro normali sono ortogonali.
:::

::: solution exr:hyb-aaa
Ricaviamo $\cosh c$ dal @thm:hyb-dual-law-cosines. Quindi gli angoli determinano i lati. Portiamo $C$ in $e_3$ e ruotiamo, per il @lem:hyb-transitive, in modo che le semirette da $C$ coincidano. Allora anche $A$ e $B$ coincidono.
:::

::: solution exr:hyb-plane-separation
Se la retta del segmento incontrasse $L_n$ due volte, le due rette coinciderebbero per la @prop:hyb-unique-line. Quindi $\langle \gamma(t), n \rangle$ ha al massimo uno zero, e la tesi segue dal teorema dei valori intermedi. Se $L_n$ non passa per $A$, $B$, $C$ e incontra il segmento $AB$, i segni in $A$ e $B$ sono diversi. Il segno in $C$ è diverso da uno dei due, quindi $L_n$ incontra $AC$ o $BC$.
:::

::: solution exr:hyb-lobachevsky-unit
$\Pi(d) = 2 \arctan e^{-d}$ decresce continuamente da $\pi / 2$ a $0$, e $e^{-d_1 - d_2} = e^{-d_1} e^{-d_2}$. Una lunghezza $x$ nella nuova unità è $k x$ nella nostra, quindi $a^{-x} = e^{-k x}$ e $a = e^k$.
:::

::: solution exr:hyb-circle-length
Prendiamo $\gamma(\phi) = (\sinh r \cos \phi, \sinh r \sin \phi, \cosh r)$, tutta alla distanza $r$ da $e_3$. Allora $\langle \gamma', \gamma' \rangle = \sinh^2 r$, e la lunghezza è $2 \pi \sinh r > 2 \pi r$.
:::

::: solution exr:hyb-stereographic
L'inversa è $(u, v) \mapsto (2u, 2v, 1 + \rho^2) / (1 - \rho^2)$ con $\rho^2 = u^2 + v^2 < 1$. La retta $L_n$ diventa $2 n_1 u + 2 n_2 v = n_3 (1 + \rho^2)$. Per $n_3 = 0$ questa è un diametro. Altrimenti è la circonferenza con centro $(n_1, n_2) / n_3$ e raggio al quadrato $1 / n_3^2$. Il suo centro ha distanza al quadrato $1 + 1/n_3^2$ da $0$, quindi incontra la circonferenza unitaria ad angolo retto. Il Capitolo 11 studia questo modello.
:::
