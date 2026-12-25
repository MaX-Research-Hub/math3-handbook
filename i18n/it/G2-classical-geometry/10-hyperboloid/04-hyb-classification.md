---
title: Tre tipi di moto
source: content/G2-classical-geometry/10-hyperboloid/04-hyb-classification.md
source_hash: "2d24e1d1"
translator: agent
reviewed_by: ""
---

Una rotazione della sfera fissa un asse. Una matrice $A$ di $\mathrm{O}^+(2,1)$ con $\det A = 1$ fissa anch'essa un vettore. Esistono tre tipi di vettori, quindi ci sono tre tipi di moto. In questa sezione li classifichiamo e mostriamo che la traccia determina il tipo. Le matrici con $\det A = -1$, come le riflessioni, invertono l'orientamento, e le lasciamo da parte.

::: lemma lem:hyb-fixed-vector (Un vettore fisso) {lean="none: this library has not stated it yet"}
Sia $A$ un elemento di $\mathrm{O}^+(2,1)$ con $\det A = 1$. Allora $A m = m$ per un certo $m \ne 0$. Se $A \ne I$, i vettori fissi da $A$ formano una retta per $0$.
:::

::: proof
Poiché $A^{-1} = J A^{\mathsf{T}} J$ e le matrici sono $3 \times 3$,
$$\det(I - A) = \det A \, \det(A^{-1} - I) = \det(A^{\mathsf{T}} - I) = -\det(I - A).$$
Quindi $\det(I - A) = 0$. Ora supponiamo che i vettori fissi formino un piano $W$, sia $m$ un generatore di $W^{\perp}$ e sia $v$ un vettore fuori da $W$. Per $w$ in $W$, $\langle A v - v, w \rangle = \langle A v, A w \rangle - \langle v, w \rangle = 0$, quindi $A v = v + c m$. Se $m$ sta fuori da $W$, prendiamo $v = m$: allora $A m = (1 + c) m$, e $\det A = 1$ dà $c = 0$. Se $m$ appartiene a $W$, allora $m$ è di tipo luce, $\langle v, m \rangle \ne 0$, e $\langle A v, A v \rangle = \langle v, v \rangle$ dà $2 c \langle v, m \rangle = 0$. In entrambi i casi $c = 0$ e $A = I$.
:::

::: definition def:hyb-elliptic (Isometria ellittica)
Sia $A \ne I$ un elemento di $\mathrm{O}^+(2,1)$ con $\det A = 1$. L'isometria $A$ è un'**isometria ellittica** se i suoi vettori fissi sono di tipo tempo.
:::

::: lean def:hyb-elliptic
:::

::: definition def:hyb-parabolic (Isometria parabolica)
Un'isometria $A$ come nella @def:hyb-elliptic è un'**isometria parabolica** se i suoi vettori fissi sono di tipo luce.
:::

::: lean def:hyb-parabolic
:::

::: definition def:hyb-translation (Traslazione iperbolica)
Un'isometria $A$ come nella @def:hyb-elliptic è una **traslazione iperbolica** se i suoi vettori fissi sono di tipo spazio.
:::

::: lean def:hyb-translation
:::

Un'isometria ellittica fissa un punto di $\mathbf{H}^2$, mentre le altre due non ne fissano nessuno. Una traslazione che fissa $m$ manda la retta $L_m$, il suo asse, in sé stessa. Le matrici modello sono $R_\theta$, che fissa $e_3$, $B_t$, che fissa $e_2$ e sposta il suo asse $x_2 = 0$ di $t$, e
$$P_s = \begin{pmatrix} 1 - s^2/2 & -s & -s^2/2 \\ s & 1 & s \\ s^2/2 & s & 1 + s^2/2 \end{pmatrix}.$$
Una verifica diretta mostra che $P_s$ appartiene a $\mathrm{O}^+(2,1)$, che $P_s P_t = P_{s + t}$ e che $P_s$ fissa il vettore di tipo luce $(-1, 0, 1)$.

::: theorem thm:hyb-classification (Classificazione tramite la traccia) {lean="none: the proof is long and is left to a later pass"}
Sia $A \ne I$ un elemento di $\mathrm{O}^+(2,1)$ con $\det A = 1$.

1. $A$ è ellittica esattamente quando $\operatorname{tr} A < 3$. Allora $A$ è coniugata in $\mathrm{O}^+(2,1)$ a $R_\theta$ per un $\theta$ in $(0, 2\pi)$, e $\operatorname{tr} A = 1 + 2 \cos \theta$.
2. $A$ è parabolica esattamente quando $\operatorname{tr} A = 3$. Allora $A$ è coniugata a $P_s$ per un certo $s \ne 0$.
3. $A$ è una traslazione esattamente quando $\operatorname{tr} A > 3$. Allora $A$ è coniugata a $B_t$ per un $t > 0$, e $\operatorname{tr} A = 1 + 2 \cosh t$.
:::

::: proof
La coniugazione conserva la traccia, e le tracce $1 + 2 \cos \theta$, $3$ e $1 + 2 \cosh t$ appartengono agli insiemi disgiunti $[-1, 3)$, $\{3\}$ e $(3, \infty)$. Per il @lem:hyb-fixed-vector ogni $A$ ha esattamente un tipo. Quindi basta dimostrare le affermazioni sul coniugio. Dimostriamo quella ellittica; le altre sono l'@exr:hyb-classification-proof. Scaliamo il vettore fisso fino a un punto $p$ di $\mathbf{H}^2$ e prendiamo $G$ con $G e_3 = p$ (@lem:hyb-transitive). Allora $G^{-1} A G$ fissa $e_3$, quindi è $\operatorname{diag}(Q, 1)$ con $\det Q = 1$. Quindi $Q$ è una rotazione per un qualche $\theta \ne 0$.
:::

La @fig:hyb-types mostra come i tre tipi di moto spostano i punti. Le orbite sotto la famiglia $P_s$ si chiamano orocicli, e le orbite sotto $B_t$ sono le curve a distanza fissa dall'asse.

::: figure fig:hyb-types {fig=g2-hyb-types width=0.95}
Orbite disegnate tramite la proiezione centrale $x \mapsto (x_1 / x_3, x_2 / x_3)$ nel disco unitario. (a) Le rotazioni $R_\theta$: circonferenze intorno al centro. (b) Le applicazioni $P_s$: orocicli, tutti tangenti al bordo nell'immagine di $(-1, 0, 1)$. (c) Le traslazioni $B_t$: l'asse e le curve a distanza fissa dall'asse, che finiscono tutte nelle immagini di $(\pm 1, 0, 1)$.
:::

::: check chk:hyb-classification
1. Trova la traccia di $B_t$ per $t = \ln 2$. Di che tipo è?
2. Calcola il prodotto delle riflessioni con normali $e_1$ ed $e_2$. Di che tipo è e quale punto fissa?
3. Trova la traccia di $P_1$ e un vettore che fissa.
:::
