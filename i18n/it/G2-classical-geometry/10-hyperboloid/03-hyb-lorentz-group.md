---
title: Il gruppo di Lorentz
source: content/G2-classical-geometry/10-hyperboloid/03-hyb-lorentz-group.md
source_hash: "2e4ee4ff"
translator: agent
reviewed_by: ""
---

I moti della sfera sono le matrici ortogonali. I moti di $\mathbf{H}^2$ sono le matrici che conservano la forma di Lorentz e la falda superiore. In questa sezione lo dimostriamo e scriviamo ogni moto come prodotto di riflessioni, come nella @sec:sph-isometries.

::: definition def:hyb-lorentz-group (Gruppo di Lorentz)
Il **gruppo di Lorentz** $\mathrm{O}(2,1)$ è l'insieme delle matrici reali $3 \times 3$ $A$ tali che $A^{\mathsf{T}} J A = J$. Il suo sottoinsieme $\mathrm{O}^+(2,1)$ è formato dalle matrici $A$ di $\mathrm{O}(2,1)$ con $A(\mathbf{H}^2) = \mathbf{H}^2$.
:::

::: lean def:hyb-lorentz-group
:::

La condizione dice che $\langle A x, A y \rangle = \langle x, y \rangle$ per ogni $x$ e $y$. Ne segue che $\det A = \pm 1$ e $A^{-1} = J A^{\mathsf{T}} J$, quindi $\mathrm{O}(2,1)$ è un sottogruppo di $\mathrm{GL}(3, \mathbb{R})$ (@def:grp-general-linear). Una matrice appartiene a questo gruppo esattamente quando le sue colonne $c_i$ soddisfano $\langle c_i, c_j \rangle = \langle e_i, e_j \rangle$.

::: lemma lem:hyb-keep-sheet (Conservare la falda) {lean="none: this library has not stated it yet"}
Sia $A$ una matrice di $\mathrm{O}(2,1)$. Se $A$ manda un punto di $\mathbf{H}^2$ in $\mathbf{H}^2$, allora $A(\mathbf{H}^2) = \mathbf{H}^2$. Quindi $A$ appartiene a $\mathrm{O}^+(2,1)$ esattamente quando $a_{33} > 0$.
:::

::: proof
Siano $p$ e $A p$ elementi di $\mathbf{H}^2$, e sia $x$ un elemento di $\mathbf{H}^2$. Allora $\langle A x, A x \rangle = -1$ e $\langle A x, A p \rangle = \langle x, p \rangle < 0$. Per il punto 2 del @thm:hyb-reverse-cauchy-schwarz, $A x$ appartiene a $\mathbf{H}^2$. Lo stesso vale per $A^{-1}$. Per l'ultima affermazione, prendiamo $p = e_3$, la cui immagine ha ultima coordinata $a_{33}$.
:::

Due famiglie servono da esempio:
$$R_\theta = \begin{pmatrix} \cos \theta & -\sin \theta & 0 \\ \sin \theta & \cos \theta & 0 \\ 0 & 0 & 1 \end{pmatrix}, \qquad B_t = \begin{pmatrix} \cosh t & 0 & \sinh t \\ 0 & 1 & 0 \\ \sinh t & 0 & \cosh t \end{pmatrix}.$$
Le colonne di $B_t$ soddisfano $\langle c_1, c_1 \rangle = \cosh^2 t - \sinh^2 t = 1$, $\langle c_3, c_3 \rangle = -1$ e $\langle c_1, c_3 \rangle = 0$, quindi $B_t$ appartiene a $\mathrm{O}^+(2,1)$. Manda $e_3$ in $p(t)$, e le formule di addizione danno $B_s B_t = B_{s + t}$. In fisica $B_t$ si chiama boost.

::: lemma lem:hyb-transitive (Il gruppo porta ogni punto in ogni punto) {lean="none: the proof is long and is left to a later pass"}
Il gruppo $\mathrm{O}^+(2,1)$ agisce su $\mathbf{H}^2$ (@def:act-action), e l'orbita di $e_3$ è tutto $\mathbf{H}^2$. Lo stabilizzatore di $e_3$ è il gruppo delle matrici a blocchi $\operatorname{diag}(Q, 1)$ con $Q$ in $\mathrm{O}(2)$.
:::

::: proof
Sia $x$ un elemento di $\mathbf{H}^2$ e sia $r = d(e_3, x)$, quindi $x_3 = \cosh r$ e $(x_1, x_2) = \sinh r \, (\cos \phi, \sin \phi)$ per un angolo $\phi$. Allora $x = R_\phi B_r e_3$. Se $A e_3 = e_3$, allora per $y$ in $e_3^{\perp}$, $\langle A y, e_3 \rangle = \langle A y, A e_3 \rangle = 0$. Quindi $A$ manda il piano $x_3 = 0$ in sé stesso, dove la forma è il prodotto scalare, e vi agisce tramite una matrice ortogonale $Q$ (@def:orthogonal-matrix).
:::

## Isometrie

::: definition def:hyb-isometry (Isometria iperbolica)
Un'**isometria iperbolica** è un'applicazione $f : \mathbf{H}^2 \to \mathbf{H}^2$ tale che $d(f(x), f(y)) = d(x, y)$ per ogni $x$ e $y$.
:::

::: lean def:hyb-isometry
:::

Poiché $\cosh$ è iniettiva su $[0, \infty)$, un'applicazione $f$ è un'isometria esattamente quando conserva la forma di ogni coppia di punti. Ogni matrice di $\mathrm{O}^+(2,1)$ ne definisce una.

::: definition def:hyb-reflection (Riflessione iperbolica)
Sia $n$ una normale unitaria. La **riflessione iperbolica** rispetto a $L_n$ è l'applicazione
$$r_n(x) = x - 2 \langle x, n \rangle n.$$
:::

::: lean def:hyb-reflection
:::

Questa è la @def:sph-reflection con la forma di Lorentz al posto del prodotto scalare. La sua matrice è $I - 2 n n^{\mathsf{T}} J$, come per una riflessione di Householder (@def:householder-reflection). Sviluppiamo per verificare che conserva la forma:
$$\langle r_n x, r_n y \rangle = \langle x, y \rangle - 4 \langle x, n \rangle \langle y, n \rangle + 4 \langle x, n \rangle \langle y, n \rangle \langle n, n \rangle = \langle x, y \rangle.$$
Fissa $n^{\perp}$ e quindi i punti di $L_n$, e appartiene a $\mathrm{O}^+(2,1)$ per il @lem:hyb-keep-sheet. Manda $n$ in $-n$, quindi $r_n^2 = I$ e $\det r_n = -1$.

::: lemma lem:hyb-swap (La riflessione che scambia due punti) {lean="none: this library has not stated it yet"}
Siano $x \ne y$ punti di $\mathbf{H}^2$. Allora $x - y$ è di tipo spazio, e per $n = (x - y) / \sqrt{\langle x - y, x - y \rangle}$ la riflessione $r_n$ scambia $x$ e $y$. Un punto $z$ soddisfa $d(z, x) = d(z, y)$ esattamente quando appartiene a $L_n$.
:::

::: proof
Abbiamo $\langle x - y, x - y \rangle = -2 - 2 \langle x, y \rangle = 2(\cosh d(x, y) - 1) > 0$, e $\langle x, x - y \rangle$ è la metà di questo numero. Quindi $2 \langle x, n \rangle n = x - y$ e $r_n(x) = y$. Poiché $r_n^2 = I$, si ha anche $r_n(y) = x$. Infine $d(z, x) = d(z, y)$ significa $\langle z, x - y \rangle = 0$.
:::

Quindi $L_n$ è l'asse del segmento da $x$ a $y$ (@fig:hyb-reflection).

::: figure fig:hyb-reflection {fig=g2-hyb-reflection width=0.62}
I punti $x = p(1.2)$ e $y = p(-0.4)$ nel piano $x_2 = 0$. Lo specchio della riflessione che li scambia è il piano $\langle v, x - y \rangle = 0$. Interseca il disegno nella retta per $0$ e per il punto medio $m = p(0.4)$, simmetrica della retta di $x - y$ rispetto alla retta di luce $x_3 = x_1$.
:::

::: theorem thm:hyb-isometries (Le isometrie del piano iperbolico) {lean="none: the proof is long and is left to a later pass"}
Per ogni isometria iperbolica $f$ esiste esattamente una matrice $A$ in $\mathrm{O}^+(2,1)$ tale che $f(x) = A x$ per ogni $x$ in $\mathbf{H}^2$. Quindi le isometrie formano un gruppo, isomorfo a $\mathrm{O}^+(2,1)$.
:::

::: proof
Scegliamo tre punti linearmente indipendenti $p_i$ di $\mathbf{H}^2$, come $e_3$, $B_1 e_3$ e $R_{\pi/2} B_1 e_3$. Sia $P$ la matrice che ha per colonne i $p_i$ e $P'$ quella che ha per colonne i $f(p_i)$. Poiché $f$ conserva la forma, $P'^{\mathsf{T}} J P' = P^{\mathsf{T}} J P$, il cui determinante è $-\det(P)^2 \ne 0$. Quindi $P'$ è invertibile. Poniamo $A = P' P^{-1}$. Allora
$$A^{\mathsf{T}} J A = P^{-\mathsf{T}} (P'^{\mathsf{T}} J P') P^{-1} = J,$$
e $A p_1$ appartiene a $\mathbf{H}^2$, quindi $A$ appartiene a $\mathrm{O}^+(2,1)$. L'isometria $g = A^{-1} \circ f$ fissa ogni $p_i$. Per $x$ in $\mathbf{H}^2$, $\langle g(x), p_i \rangle = \langle g(x), g(p_i) \rangle = \langle x, p_i \rangle$ per ogni $i$. La forma è non degenere, quindi $g(x) = x$. Una matrice è determinata dalle immagini di una base, quindi $A$ è unica.
:::

Come sulla sfera (@thm:sph-isometries), il teorema non suppone che $f$ sia lineare.

::: theorem thm:hyb-three-reflections (Tre riflessioni) {lean="none: the proof needs the isometries as matrices of the Lorentz group, which this library has not stated yet"}
Ogni isometria iperbolica è un prodotto di al massimo tre riflessioni iperboliche.
:::

::: proof
Sia $A$ una matrice di $\mathrm{O}^+(2,1)$. Se $A e_3 \ne e_3$, sia $r_1$ la riflessione che scambia $A e_3$ ed $e_3$ (@lem:hyb-swap), altrimenti $r_1 = I$. Allora $r_1 A$ fissa $e_3$, quindi agisce sul piano $x_3 = 0$ tramite una matrice ortogonale $Q$. Una rotazione di questo piano è un prodotto di due riflessioni rispetto a rette per $0$, e la riflessione rispetto alla retta con normale unitaria $(c, s)$ è $r_n$ con $n = (c, s, 0)$. Quindi $r_1 A$ è un prodotto di al massimo due riflessioni, e $A = r_1 (r_1 A)$.
:::

Questa è la dimostrazione del @thm:sph-three-reflections con $e_3$ al posto del polo nord. La @sec:hyb-compute la trasforma in un programma.

::: check chk:hyb-lorentz-group
1. $J$ appartiene a $\mathrm{O}(2,1)$? Appartiene a $\mathrm{O}^+(2,1)$?
2. Scrivi la matrice della riflessione con $n = (0, 1, 0)$ e il suo prodotto con la riflessione con $n = (1, 0, 0)$.
3. Trova la normale unitaria della riflessione che scambia $e_3$ e $(\sinh 2, 0, \cosh 2)$.
:::
