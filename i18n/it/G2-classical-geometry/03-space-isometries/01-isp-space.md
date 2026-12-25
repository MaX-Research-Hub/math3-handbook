---
title: Isometrie dello spazio
source: content/G2-classical-geometry/03-space-isometries/01-isp-space.md
source_hash: "b2dd9d73"
translator: agent
reviewed_by: ""
---

Svita una vite con un cacciavite. Ogni punto della vite ruota attorno all'asse e insieme si muove lungo di esso, e la vite non cambia forma. Questo movimento non ha un corrispondente nel piano. In questa sezione troviamo tutte le isometrie dello spazio, e il moto elicoidale è uno dei nuovi tipi.

Un'[isometria dello spazio]{.idx} è un'applicazione $f \colon \mathbb{R}^3 \to \mathbb{R}^3$ con $|f(x) f(y)| = |xy|$ per tutti i punti $x$ e $y$, dove $|xy| = \lVert x - y \rVert$. La definizione è quella della @def:ipl-isometry con $\mathbb{R}^3$ al posto di $\mathbb{R}^2$. Scriviamo $E^3$ per $\mathbb{R}^3$ con questa distanza.

::: definition def:isp-orthogonal (Gruppi ortogonali dello spazio)
$O(3)$ è il gruppo delle matrici ortogonali $3 \times 3$, e $SO(3)$ è il suo sottogruppo delle matrici con determinante $1$. $E(3)$ è il gruppo delle isometrie dello spazio.
:::

::: lean def:isp-orthogonal
:::

Una matrice ortogonale $A$ soddisfa $A^{\mathsf{T}} A = I$, quindi $(\det A)^2 = 1$ e $\det A = \pm 1$.

::: proposition prop:isp-affine (Le isometrie dello spazio sono affini)
Un'applicazione $f \colon \mathbb{R}^3 \to \mathbb{R}^3$ è un'isometria se e solo se $f(x) = Ax + b$ per una matrice $A$ in $O(3)$ e un vettore $b$. La coppia $(A, b)$ è unica.
:::

::: proof
Un'applicazione $x \mapsto Ax + b$ con $A$ ortogonale conserva le distanze, poiché $\lVert Ax - Ay \rVert = \lVert A(x - y) \rVert = \lVert x - y \rVert$.

Viceversa, sia $f$ un'isometria, sia $b = f(0)$ e $g(x) = f(x) - b$. Allora $g$ è un'isometria con $g(0) = 0$, quindi $\lVert g(x) \rVert = \lVert x \rVert$ per ogni $x$. Da
$$\lVert x - y \rVert^2 = \lVert x \rVert^2 - 2\, x \cdot y + \lVert y \rVert^2$$
e dalla stessa identità per $g(x)$ e $g(y)$ si ricava $g(x) \cdot g(y) = x \cdot y$. Quindi $g(\mathbf{e}_1)$, $g(\mathbf{e}_2)$, $g(\mathbf{e}_3)$ sono ortonormali. Sia $A$ la matrice ortogonale con queste colonne, e sia $h = A^{\mathsf{T}} g$. Allora $h$ conserva i prodotti scalari e fissa ogni $\mathbf{e}_i$, quindi $h(x) \cdot \mathbf{e}_i = h(x) \cdot h(\mathbf{e}_i) = x \cdot \mathbf{e}_i$ per ogni $i$. Le coordinate di $h(x)$ e di $x$ coincidono, quindi $h(x) = x$ e $f(x) = Ax + b$. Il vettore $b$ è $f(0)$, e le colonne di $A$ sono $f(\mathbf{e}_i) - b$, quindi la coppia è unica.
:::

::: lean prop:isp-affine
:::

Quindi la regola $(A, b)(A', b') = (AA', Ab' + b)$ del Capitolo 2 vale anche nello spazio, e $E(3)$ è il prodotto semidiretto delle traslazioni e di $O(3)$. Un'isometria è diretta quando $\det A = 1$ ed opposta quando $\det A = -1$, come nella @def:ipl-direct.

## Riflessioni rispetto a piani

Sia $\Pi$ un piano, $P$ un punto di $\Pi$ e $\mathbf{n}$ un vettore normale unitario di $\Pi$. La riflessione rispetto a $\Pi$ è
$$\sigma_\Pi(x) = x - 2 \big( (x - P) \cdot \mathbf{n} \big) \mathbf{n}.$$
La sua parte lineare è la matrice di Householder $I - 2 \mathbf{n} \mathbf{n}^{\mathsf{T}}$ di A1 (@def:householder-reflection), con determinante $-1$. La dimostrazione della @prop:ipl-reflection-facts funziona parola per parola. L'applicazione $\sigma_\Pi$ è un'isometria opposta, fissa esattamente i punti di $\Pi$, e $\sigma_\Pi \sigma_\Pi = \mathrm{id}$. Se $P \ne Q$, i punti con $|xP| = |xQ|$ formano un piano, il piano mediano del segmento $PQ$, e la riflessione rispetto a esso scambia $P$ e $Q$.

::: theorem thm:isp-four-reflections (Teorema delle quattro riflessioni) {lean="none: the proof is long and is left to a later pass"}
Ogni isometria dello spazio è un prodotto di al massimo quattro riflessioni rispetto a piani.
:::

::: proof
Sia $f$ un'isometria e siano $p_0 = 0$, $p_1 = \mathbf{e}_1$, $p_2 = \mathbf{e}_2$, $p_3 = \mathbf{e}_3$. Sia $g_0 = f$. Per $k = 0, 1, 2, 3$, uno dopo l'altro, se $g_k(p_k) = p_k$ poniamo $r_k = \mathrm{id}$. Altrimenti sia $r_k$ la riflessione rispetto al piano mediano di $g_k(p_k)$ e $p_k$. Sia $g_{k+1} = r_k g_k$.

Dimostriamo per induzione che $g_{k+1}$ fissa $p_0, \ldots, p_k$. Supponiamo che $g_k$ fissi $p_j$ per ogni $j < k$. Allora $|p_j\, g_k(p_k)| = |g_k(p_j)\, g_k(p_k)| = |p_j p_k|$, quindi $p_j$ ha la stessa distanza da $g_k(p_k)$ e da $p_k$. Quindi appartiene allo specchio di $r_k$, e $r_k$ lo fissa. Inoltre $r_k$ porta $g_k(p_k)$ in $p_k$. Quindi $g_{k+1}$ fissa $p_0, \ldots, p_k$.

Ora $g_4 = r_3 r_2 r_1 r_0 f$ fissa $0$ e i tre vettori della base. Per la @prop:isp-affine ha la forma $x \mapsto Ax + b$ con $b = g_4(0) = 0$ e $A \mathbf{e}_i = \mathbf{e}_i$, quindi è l'identità. Quindi $f = r_0 r_1 r_2 r_3$.
:::

La dimostrazione mostra che quattro riflessioni bastano perché quattro punti non complanari determinano un'isometria. Due isometrie che coincidono su quattro punti di questo tipo sono uguali, e la dimostrazione è la stessa.

Un prodotto di $k$ riflessioni ha determinante $(-1)^k$. Quindi un'isometria diretta è un prodotto di $0$, $2$ o $4$ riflessioni, e un'isometria opposta di $1$ o $3$. La @sec:isp-rotations mostra che per alcune isometrie dirette servono tutte e quattro.

## I tipi di isometrie

Sia $\ell$ una retta con un versore direttore $\mathbf{u}$, e sia $P$ un punto di $\ell$. La [rotazione attorno alla retta]{.idx} $\ell$ di angolo $\theta$ fissa ogni punto di $\ell$. In ogni piano perpendicolare a $\ell$ ruota i punti dell'angolo $\theta$ attorno al punto dove il piano incontra $\ell$, in senso antiorario visto dalla punta di $\mathbf{u}$. In una base ortonormale $\mathbf{v}, \mathbf{w}, \mathbf{u}$ con $\mathbf{v} \times \mathbf{w} = \mathbf{u}$, essa è $x \mapsto P + R_{\mathbf{u}, \theta}(x - P)$, dove l'applicazione lineare $R_{\mathbf{u}, \theta}$ ha matrice
$$\begin{pmatrix} \cos\theta & -\sin\theta & 0 \\ \sin\theta & \cos\theta & 0 \\ 0 & 0 & 1 \end{pmatrix}.$$
Questa matrice è ortogonale con determinante $1$, e scriviamo anche $R_{\mathbf{u}, \theta}$ per la matrice della stessa applicazione nella base canonica. La rotazione di angolo $\theta$ attorno a $\mathbf{u}$ è la rotazione di angolo $-\theta$ attorno a $-\mathbf{u}$.

::: definition def:isp-screw (Moto elicoidale)
Un **moto elicoidale** è una rotazione attorno a una retta $\ell$ di angolo $\theta \ne 0$, seguita da una traslazione di un vettore $\mathbf{t} \ne 0$ parallelo a $\ell$. La retta $\ell$ è il suo asse.
:::

::: lean def:isp-screw
:::

::: definition def:isp-rotary-reflection (Rotoriflessione)
Una **rotoriflessione** è una rotazione attorno a una retta $\ell$ di angolo $\theta \ne 0$, seguita dalla riflessione rispetto a un piano $\Pi$ perpendicolare a $\ell$. La rotoriflessione con $\theta = \pi$ è la **simmetria centrale** rispetto al punto $C$ dove $\ell$ incontra $\Pi$, l'applicazione $x \mapsto 2C - x$.
:::

::: lean def:isp-rotary-reflection
:::

Nella seconda definizione le due applicazioni commutano, e allo stesso modo la rotazione e la traslazione nella prima commutano. Per la simmetria centrale, prendiamo $C = 0$ e come $\ell$ l'asse $z$: la rotazione di angolo $\pi$ è $(x, y, z) \mapsto (-x, -y, z)$, e poi la riflessione rispetto al piano $xy$ dà $(-x, -y, -z)$.

Una [glissoriflessione]{.idx sub="in space"} dello spazio è la riflessione rispetto a un piano $\Pi$ seguita da una traslazione di un vettore $\mathbf{t} \ne 0$ parallelo a $\Pi$. La @fig:isp-screw mostra un moto elicoidale e le sue potenze. La figura ruota di $\theta$ e sale di $\mathbf{t}$ a ogni passo, quindi i suoi vertici stanno su eliche attorno all'asse.

::: figure fig:isp-screw {fig=g2-isp-screw width=0.5}
Un triangolo e le sue immagini sotto le potenze $s, s^2, \ldots, s^6$ di un moto elicoidale $s$. Qui $s$ ruota di $\pi/3$ attorno all'asse verticale $\ell$ e sale di un passo fisso. La curva grigia è l'elica di un vertice.
:::

Il @thm:isp-classification alla fine della sezione seguente mostra che l'elenco è completo. Un'isometria diretta dello spazio è l'identità, una traslazione, una rotazione o un moto elicoidale. Un'isometria opposta è una riflessione, una glissoriflessione o una rotoriflessione.

::: check chk:isp-space
1. Trova la riflessione rispetto al piano $x + y + z = 3$ come formula.
2. $(x, y, z) \mapsto (y, x, z)$ è diretta o opposta? Come la chiami?
3. Trova la simmetria centrale rispetto a $C = (1, 2, 3)$, e scrivila come rotoriflessione.
:::
