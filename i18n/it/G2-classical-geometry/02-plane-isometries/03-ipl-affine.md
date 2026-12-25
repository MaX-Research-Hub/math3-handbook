---
title: Le isometrie come trasformazioni affini
source: content/G2-classical-geometry/02-plane-isometries/03-ipl-affine.md
source_hash: "2e99e4b7"
translator: agent
reviewed_by: ""
---

Le applicazioni $x \mapsto Ax + b$, con una matrice $A$ e un vettore $b$, sono le trasformazioni affini del piano; il Capitolo 5 le studia. Mostriamo ora che ogni isometria è un'applicazione di questo tipo, con una matrice ortogonale $A$.

::: theorem thm:ipl-affine (Le isometrie sono affini)
Un'applicazione $f \colon \mathbb{R}^2 \to \mathbb{R}^2$ è un'isometria esattamente quando $f(x) = Ax + b$ per una [[orthogonal-matrix|matrice ortogonale]] $A$ e un vettore $b$. La coppia $(A, b)$ è unica: $b = f(O)$, e le colonne di $A$ sono $f(1, 0) - b$ e $f(0, 1) - b$.
:::

::: proof
Se $A$ è ortogonale, allora $\lVert (Ax + b) - (Ay + b) \rVert = \lVert A(x - y) \rVert = \lVert x - y \rVert$, quindi $x \mapsto Ax + b$ è un'isometria.

Viceversa, sia $f$ un'isometria, sia $b = f(O)$ e $g(x) = f(x) - b$. Allora $g$ è un'isometria con $g(O) = O$, quindi $\lVert g(x) \rVert = \lVert x \rVert$ per ogni $x$. Da
$$\lVert g(x) - g(y) \rVert^2 = \lVert g(x) \rVert^2 - 2\, g(x) \cdot g(y) + \lVert g(y) \rVert^2$$
e dalla stessa equazione senza $g$, ricaviamo $g(x) \cdot g(y) = x \cdot y$. Sia $\mathbf{e}_1 = (1, 0)$ e $\mathbf{e}_2 = (0, 1)$. I vettori $g(\mathbf{e}_1)$ e $g(\mathbf{e}_2)$ sono ortonormali, quindi la matrice $A$ con queste colonne è ortogonale. Le coordinate di $g(x)$ in questa base sono $g(x) \cdot g(\mathbf{e}_i) = x \cdot \mathbf{e}_i = x_i$. Quindi $g(x) = x_1 g(\mathbf{e}_1) + x_2 g(\mathbf{e}_2) = Ax$, e $f(x) = Ax + b$. Le formule per $b$ e per le colonne mostrano che la coppia è unica.
:::

::: lean thm:ipl-affine
:::

Nella dimostrazione il lavoro lo ha fatto il prodotto scalare. Stanisław Mazur e Stanisław Ulam dimostrarono nel 1932 che un'isometria di uno spazio normato reale su un altro è affine, senza alcun prodotto scalare [@mazurulam1932].

::: definition def:ipl-orthogonal-group (Gruppi ortogonali)
Il **gruppo ortogonale** $O(2)$ è l'insieme delle matrici ortogonali $2 \times 2$, con il prodotto tra matrici. Il **gruppo ortogonale speciale** $SO(2)$ è il suo sottogruppo delle matrici con determinante $1$.
:::

::: lean def:ipl-orthogonal-group
:::

Questi sono gruppi: il prodotto di due matrici ortogonali è ortogonale, e l'inversa di $A$ è $A^{\mathsf{T}}$. Poiché $\det(A^{\mathsf{T}} A) = 1$, il determinante di una matrice ortogonale è $1$ oppure $-1$. Per un angolo $\varphi$ sia
$$S_\varphi = \begin{pmatrix} \cos 2\varphi & \sin 2\varphi \\ \sin 2\varphi & -\cos 2\varphi \end{pmatrix}.$$

::: proposition prop:ipl-o2 (Gli elementi di O(2))
Ogni elemento di $SO(2)$ è una matrice di rotazione $R_\theta$. Ogni elemento di $O(2)$ con determinante $-1$ è una matrice $S_\varphi$, e $x \mapsto S_\varphi x$ è la riflessione rispetto alla retta per $O$ con direzione $(\cos\varphi, \sin\varphi)$.
:::

::: proof
La prima colonna di una matrice ortogonale $A$ è un versore $(\cos\theta, \sin\theta)$. La seconda colonna è un versore perpendicolare a esso, quindi è $(-\sin\theta, \cos\theta)$ oppure $(\sin\theta, -\cos\theta)$. Nel primo caso $A = R_\theta$ e $\det A = 1$. Nel secondo caso $\det A = -1$ e $A = S_\varphi$ con $\varphi = \theta/2$. Sia $\mathbf{u} = (\cos\varphi, \sin\varphi)$ e $\mathbf{n} = (-\sin\varphi, \cos\varphi)$. Le formule di duplicazione danno $S_\varphi \mathbf{u} = \mathbf{u}$ e $S_\varphi \mathbf{n} = -\mathbf{n}$. La riflessione rispetto alla retta per $O$ con direzione $\mathbf{u}$ fa lo stesso su $\mathbf{u}$ e $\mathbf{n}$, quindi le due applicazioni lineari coincidono.
:::

::: lean prop:ipl-o2
:::

::: definition def:ipl-euclidean-group (Gruppo euclideo)
Il **gruppo euclideo** $E(2)$ è l'insieme delle isometrie del piano, con la composizione come prodotto.
:::

::: lean def:ipl-euclidean-group
:::

Per il @thm:ipl-three-reflections ogni isometria ha un'inversa che è un'isometria, quindi $E(2)$ è un gruppo. Con il @thm:ipl-affine scriviamo un elemento di $E(2)$ come coppia $(A, b)$. La composizione di $x \mapsto A'x + b'$ e poi $x \mapsto Ax + b$ è $x \mapsto AA'x + (Ab' + b)$, quindi
$$(A, b)(A', b') = (AA', Ab' + b).$$
Questa è la regola del [[semidirect-product|prodotto semidiretto]] di A3.

::: proposition prop:ipl-semidirect (E(2) come prodotto semidiretto) {lean="none: this library has not stated it yet"}
Le traslazioni formano un sottogruppo normale $T$ di $E(2)$, isomorfo a $\mathbb{R}^2$. Le isometrie che fissano $O$ formano un sottogruppo isomorfo a $O(2)$. Il gruppo $E(2)$ è il prodotto semidiretto $\mathbb{R}^2 \rtimes O(2)$, in cui $A$ agisce su $\mathbb{R}^2$ tramite $\mathbf{v} \mapsto A\mathbf{v}$.
:::

::: proof
L'applicazione $(A, b) \mapsto A$ è un omomorfismo da $E(2)$ su $O(2)$, per la regola del prodotto. Il suo nucleo è l'insieme delle coppie $(I, b)$, le traslazioni, quindi $T$ è normale. Le coppie $(A, 0)$ formano un sottogruppo che interseca $T$ solo nell'identità. Ogni coppia è un prodotto $(A, b) = (I, b)(A, 0)$. Per il @thm:sdp-internal-semidirect, $E(2)$ è il prodotto semidiretto di $T$ per questo sottogruppo, con l'azione $(A, 0)(I, \mathbf{v})(A, 0)^{-1} = (I, A\mathbf{v})$.
:::

Il determinante di $A$ divide le isometrie in due tipi.

::: definition def:ipl-direct (Isometrie dirette e opposte)
Un'isometria $x \mapsto Ax + b$ è un'**isometria diretta** quando $\det A = 1$, e un'**isometria opposta** quando $\det A = -1$.
:::

::: lean def:ipl-direct
:::

Una traslazione e una rotazione sono dirette. Una riflessione è opposto: nella dimostrazione della @prop:ipl-reflection-facts la sua parte lineare è una matrice di Householder $I - 2\mathbf{n}\mathbf{n}^{\mathsf{T}}$, con determinante $-1$. Un'isometria diretta conserva l'orientamento di ogni triangolo, mentre un'isometria opposta lo inverte, come nella @fig:ipl-opening.

::: corollary cor:ipl-orientation (Contare le riflessioni) {lean="none: this library has not stated it yet"}
Un prodotto di $k$ riflessioni è diretto quando $k$ è pari e opposto quando $k$ è dispari. Quindi nessuna isometria è contemporaneamente un prodotto di un numero pari e di un numero dispari di riflessioni.
:::

::: proof
L'applicazione $(A, b) \mapsto \det A$ è un omomorfismo da $E(2)$ su $\{1, -1\}$, e manda ogni riflessione in $-1$.
:::

In particolare, una riflessione non è mai un prodotto di due riflessioni, e una rotazione non è mai un prodotto di uno o tre.

::: check chk:ipl-affine
1. Scrivi la rotazione $\rho_{P, \pi/2}$ attorno a $P = (1, 2)$ nella forma $x \mapsto Ax + b$.
2. La matrice con righe $(3/5, 4/5)$ e $(4/5, -3/5)$ appartiene a $SO(2)$? In caso contrario, trova la retta che fa da specchio.
3. Calcola il prodotto $(R_{\pi/2}, (1, 0))(I, (0, 1))$ in $E(2)$.
:::
