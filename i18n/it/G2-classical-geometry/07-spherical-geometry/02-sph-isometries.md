---
title: Isometrie della sfera
source: content/G2-classical-geometry/07-spherical-geometry/02-sph-isometries.md
source_hash: "9e1416e3"
translator: agent
reviewed_by: ""
---

Un moto della sfera conserva tutte le distanze. In questa sezione dimostriamo che i moti sono le matrici ortogonali e che ciascuna è un prodotto di al massimo tre riflessioni.

::: definition def:sph-isometry (Isometria della sfera)
Un'**isometria della sfera** è un'applicazione $f : S^2 \to S^2$ tale che $d(f(x), f(y)) = d(x, y)$ per tutti gli $x$ e $y$ di $S^2$.
:::

::: lean def:sph-isometry
:::

Poiché $d(x, y) = \arccos \langle x, y \rangle$ e l'arcocoseno è iniettivo, un'applicazione $f$ della sfera è un'isometria esattamente quando conserva i prodotti scalari: $\langle f(x), f(y) \rangle = \langle x, y \rangle$ per tutti gli $x$ e $y$.

## Riflessioni

Una circonferenza massima $C$ con polo $n$ sta nel piano ortogonale a $n$, e la riflessione di $\mathbb{R}^3$ rispetto a questo piano è la matrice di Householder $I - 2 n n^{\mathsf{T}}$.

::: definition def:sph-reflection (Riflessione rispetto a una circonferenza massima)
La **riflessione rispetto a una circonferenza massima** $C$ con polo $n$ è l'applicazione
$$\sigma_C(x) = x - 2 \langle x, n \rangle n$$
da $S^2$ a $S^2$.
:::

::: lean def:sph-reflection
:::

L'applicazione $\sigma_C$ fissa ogni punto di $C$, e $\sigma_C \circ \sigma_C$ è l'identità. È una matrice ortogonale con determinante $-1$, quindi conserva i prodotti scalari ed è un'isometria. Per l'equatore, $\sigma_C(x_1, x_2, x_3) = (x_1, x_2, -x_3)$.

::: lemma lem:sph-swap (La riflessione che scambia due punti)
Siano $x \ne y$ punti di $S^2$, e sia $C$ la circonferenza massima con polo $n = (x - y)/|x - y|$. Allora $\sigma_C(x) = y$ e $\sigma_C(y) = x$. Un punto $z$ di $S^2$ soddisfa $d(z, x) = d(z, y)$ esattamente quando $z$ sta su $C$.
:::

::: proof
Si ha $\langle x, x - y \rangle = 1 - \langle x, y \rangle$ e $|x - y|^2 = 2 - 2 \langle x, y \rangle$. Quindi $2 \langle x, n \rangle n = 2 (1 - \langle x, y \rangle)(x - y)/|x - y|^2 = x - y$, e $\sigma_C(x) = x - (x - y) = y$. Poiché $\sigma_C$ è la propria inversa, $\sigma_C(y) = x$. Per la seconda affermazione, $d(z, x) = d(z, y)$ vale esattamente quando $\langle z, x \rangle = \langle z, y \rangle$, cioè quando $\langle z, x - y \rangle = 0$.
:::

::: lean lem:sph-swap
:::

## Tutte le isometrie

Ogni matrice ortogonale $A \in \mathrm{O}(3)$ conserva i prodotti scalari, quindi manda la sfera in sé stessa ed è un'isometria. Il viceversa è il teorema principale di questa sezione.

::: theorem thm:sph-isometries (Le isometrie della sfera) {lean="none: the proof is long and is left to a later pass"}
Ogni isometria di $S^2$ è la restrizione di un'unica matrice ortogonale. Le isometrie della sfera formano quindi un gruppo, che è $\mathrm{O}(3)$.
:::

::: proof
Sia $f$ un'isometria e sia $e_1, e_2, e_3$ la base canonica. I vettori $f(e_1), f(e_2), f(e_3)$ sono ortonormali, poiché $f$ conserva i prodotti scalari. Sia $A$ la matrice con queste colonne. Allora $A$ è ortogonale e $A e_i = f(e_i)$.

L'applicazione $g = A^{-1} \circ f$ è un'isometria di $S^2$ che fissa $e_1$, $e_2$ ed $e_3$. Per $x \in S^2$ e ogni $i$,
$$\langle g(x), e_i \rangle = \langle g(x), g(e_i) \rangle = \langle x, e_i \rangle.$$
Quindi $g(x)$ e $x$ hanno le stesse coordinate, e $g(x) = x$. Quindi $f(x) = A x$ per ogni $x$. La matrice è unica, perché le sue colonne sono $f(e_1)$, $f(e_2)$, $f(e_3)$.
:::

La dimostrazione dà qualcosa di più: un'isometria che fissa tre punti non tutti su una stessa circonferenza massima è l'identità (@exr:sph-fix-three). Le isometrie con determinante $1$ formano il sottogruppo $\mathrm{SO}(3)$ delle rotazioni, che il Capitolo 3 studia in dettaglio. L'applicazione antipodale è la matrice $-I$, con determinante $-1$.

## Tre riflessioni

Il Capitolo 2 dimostra che ogni isometria del piano è un prodotto di al massimo tre riflessioni rispetto a rette. Lo stesso vale sulla sfera, con le circonferenze massime al posto delle rette. La @fig:sph-reflections segue la dimostrazione.

::: theorem thm:sph-three-reflections (Tre riflessioni) {lean="none: the proof needs the isometries of the sphere as orthogonal matrices, which this library has not stated yet"}
Ogni isometria di $S^2$ è un prodotto di al massimo tre riflessioni rispetto a circonferenze massime.
:::

::: proof
Sia $f$ un'isometria. Se $f(e_1) \ne e_1$, sia $\sigma_1$ la riflessione che scambia $f(e_1)$ ed $e_1$, data dal @lem:sph-swap, e sia $f_1 = \sigma_1 \circ f$. Altrimenti sia $f_1 = f$. In entrambi i casi $f_1$ fissa $e_1$.

Allo stesso modo, sia $\sigma_2$ la riflessione che scambia $f_1(e_2)$ ed $e_2$, e sia $f_2 = \sigma_2 \circ f_1$. Il polo di $\sigma_2$ è un multiplo di $f_1(e_2) - e_2$, che è ortogonale ad $e_1$, quindi $f_2$ fissa $e_1$ ed $e_2$.

Il punto $f_2(e_3)$ è un versore ortogonale ad $e_1$ ed $e_2$, quindi è $e_3$ oppure $-e_3$. Per l'unicità nel @thm:sph-isometries, $f_2$ è l'identità oppure la riflessione $\sigma_3$ rispetto all'equatore. Ogni riflessione è la propria inversa, quindi $f = \sigma_1 \circ \sigma_2 \circ f_2$, un prodotto di al massimo tre riflessioni.
:::

::: figure fig:sph-reflections {fig=g2-sph-reflections width=1}
La dimostrazione del @thm:sph-three-reflections per un triangolo $XYZ$ e la sua immagine tramite un'isometria $f$ con determinante $-1$. (a) La riflessione $\sigma_1$ scambia $f(X)$ e $X$. (b) La riflessione $\sigma_2$ fissa $X$ e porta il secondo vertice in $Y$. (c) L'immagine condivide ora il lato $XY$ con $XYZ$, e la riflessione $\sigma_3$ rispetto alla circonferenza massima $XY$ la porta su $XYZ$.
:::

Il determinante di una riflessione è $-1$, quindi un prodotto di $k$ riflessioni ha determinante $(-1)^k$. Una rotazione è quindi un prodotto di zero o due riflessioni, e un'isometria con determinante $-1$ è un prodotto di una o tre riflessioni. Due riflessioni rispetto a circonferenze massime che si intersecano in $\pm u$ con angolo $\theta$ danno la rotazione attorno a $u$ di angolo $2\theta$ (@exr:sph-two-reflections).

::: check chk:sph-isometries
1. Scrivi la riflessione che scambia $(1, 0, 0)$ e $(0, 1, 0)$. Rispetto a quale circonferenza massima è?
2. L'applicazione antipodale è una riflessione rispetto a una circonferenza massima? Di quante riflessioni ha bisogno?
3. Un'isometria fissa $e_1$ ed $e_2$ e non è l'identità. Che cos'è?
:::
