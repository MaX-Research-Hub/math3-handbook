---
title: Le relazioni di ortogonalità
source: content/A8-representations-of-finite-groups/03-characters-orthogonality/03-chor-orthogonality.md
source_hash: "fa703a9d"
translator: agent
reviewed_by: ""
---

I caratteri irriducibili di $S_3$ sono $1$, $\operatorname{sgn}$ e il carattere $2, 0, -1$ del piano. Pesiamo ogni classe con la sua dimensione, $1, 3, 2$, e moltiplichiamo le righe a due a due. Allora $1 \cdot 1 + 3 \cdot (-1) + 2 \cdot 1 = 0$, e $1 \cdot 2 + 3 \cdot 0 + 2 \cdot (-1) = 0$. Questa sezione spiega perché si ottengono questi zeri.

## Il prodotto scalare

::: definition def:chor-inner-product (Prodotto scalare delle funzioni di classe)
Il **prodotto scalare dei caratteri**, e più in generale di funzioni di classe $\varphi, \psi \in \mathcal{C}(G)$, è
$$ \langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_{g \in G}\varphi(g)\overline{\psi(g)}. $$
:::

::: lean def:chor-inner-product
:::

È un prodotto scalare hermitiano su $\mathcal{C}(G)$, poiché $\langle \varphi, \varphi \rangle = \frac{1}{|G|}\sum_g |\varphi(g)|^2 > 0$ per $\varphi \ne 0$. È lineare nel primo argomento e lineare coniugato nel secondo. Nella @def:cip-hermitian-inner-product l'argomento lineare è il secondo, quindi $\langle \varphi, \psi \rangle$ qui è $\langle \psi, \varphi \rangle$ lì. Con le classi $C_1, \dots, C_r$ e indicando con $\varphi(C)$ il valore su $C$,
$$ \langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_{k=1}^{r}|C_k|\,\varphi(C_k)\overline{\psi(C_k)}. $$
Per un carattere $\psi$ si ha $\overline{\psi(g)} = \psi(g^{-1})$ per la @prop:chor-basic, quindi $\langle \varphi, \psi \rangle = \frac{1}{|G|}\sum_g \varphi(g)\psi(g^{-1})$, una formula senza coniugati.

## Ortonormalità

::: theorem thm:chor-orthogonality (Relazioni di ortogonalità)
Siano $\chi$ e $\psi$ i caratteri delle rappresentazioni irriducibili $V$ e $W$ di $G$. Allora $\langle \chi, \chi \rangle = 1$, e $\langle \chi, \psi \rangle = 0$ quando $V$ e $W$ non sono equivalenti. Queste sono le **relazioni di ortogonalità**.
:::

::: proof
Siano $\rho$ e $\sigma$ le matrici di $V$ e $W$ in basi fissate, di gradi $n$ e $m$. Per un'applicazione lineare $X: V \to W$, poniamo
$$ X^{\circ} = \frac{1}{|G|}\sum_{g \in G}\sigma(g)X\rho(g)^{-1}. $$
Per $h \in G$, $\sigma(h)X^{\circ}\rho(h)^{-1} = \frac{1}{|G|}\sum_g \sigma(hg)X\rho(hg)^{-1} = X^{\circ}$, poiché $hg$ percorre $G$ al variare di $g$. Quindi $X^{\circ}$ è un'applicazione equivariante. Per il @thm:rgal-modules, $V$ e $W$ sono $\mathbb{C}[G]$-moduli semplici, e $X^{\circ}$ è un omomorfismo di moduli.

Supponiamo che $V$ e $W$ non siano equivalenti. Allora $X^{\circ} = 0$ per il lemma di Schur, il @thm:ssm-schur. Prendiamo per $X$ la matrice elementare $E_{kj}$, con $1$ nella posizione $(k, j)$ e $0$ altrove. L'elemento $(i, l)$ di $X^{\circ}$ dà
$$ \frac{1}{|G|}\sum_{g}\sigma(g)_{ik}\,\rho(g^{-1})_{jl} = 0 \quad \text{per ogni } i, k, j, l. $$
Poniamo $k = i$ e $l = j$, e sommiamo su $i$ e $j$. Il primo membro diventa $\frac{1}{|G|}\sum_g \psi(g)\chi(g^{-1}) = \langle \psi, \chi \rangle$. Quindi $\langle \psi, \chi \rangle = 0$, e il suo coniugato $\langle \chi, \psi \rangle$ è anch'esso $0$.

Ora sia $W = V$ e $\sigma = \rho$. Per la @prop:ssm-schur-closed, $X^{\circ} = cI$ per un numero $c$, poiché $\mathbb{C}$ è algebricamente chiuso. Ogni termine della media che definisce $X^{\circ}$ ha traccia $\operatorname{tr}X$, quindi $nc = \operatorname{tr}X$. Per $X = E_{kj}$ questo dà $X^{\circ} = \frac{\delta_{kj}}{n}I$, e l'elemento $(i, l)$ si legge
$$ \frac{1}{|G|}\sum_{g}\rho(g)_{ik}\,\rho(g^{-1})_{jl} = \frac{\delta_{kj}\delta_{il}}{n}. $$
Poniamo $k = i$ e $l = j$, e sommiamo su $i$ e $j$. Il primo membro diventa $\langle \chi, \chi \rangle$, e il secondo diventa $\sum_{i, j}\delta_{ij}/n = n/n = 1$.
:::

::: lean thm:chor-orthogonality
:::

La dimostrazione dà qualcosa di più del teorema: anche gli elementi della matrice sono ortogonali. La @fig:chor-orthogonality verifica il teorema per $S_3$. La norma del carattere del piano è $\frac{1}{6}(1 \cdot 4 + 3 \cdot 0 + 2 \cdot 1) = 1$.

::: figure fig:chor-orthogonality {fig=a8-chor-orthogonality width=0.95}
A sinistra: i caratteri irriducibili di $S_3$ come righe sulle classi di $1$, $(1\ 2)$ e $(1\ 2\ 3)$, con le dimensioni delle classi $1, 3, 2$ in alto. A destra: la matrice dei prodotti scalari $\langle \chi_i, \chi_j \rangle$, ciascuno una somma di tre prodotti pesati con le dimensioni delle classi e divisa per $6$. È la matrice identità.
:::

## Molteplicità

La stessa media dà la dimensione di uno spazio di applicazioni equivarianti.

::: proposition prop:chor-hom-dim (Dimensione delle applicazioni equivarianti)
Per rappresentazioni $V$ e $W$ di $G$, $\dim \operatorname{Hom}_G(V, W) = \langle \chi_V, \chi_W \rangle = \langle \chi_W, \chi_V \rangle$.
:::

::: proof
Per una rappresentazione $U$ con matrici $\tau(g)$, poniamo $p = \frac{1}{|G|}\sum_g \tau(g)$. Allora $\tau(h)p = p$ per ogni $h$, quindi $p$ manda $U$ in $U^G$, e $p$ fissa ogni vettore di $U^G$. Quindi $p$ è una proiezione su $U^G$, e $\dim U^G = \operatorname{tr}p = \frac{1}{|G|}\sum_g \chi_U(g)$, la formula del Capitolo 2. Per il @thm:rgal-hom-invariants, $\operatorname{Hom}_G(V, W) = \operatorname{Hom}(V, W)^G$. Per la @prop:chor-constructions il carattere di $\operatorname{Hom}(V, W)$ è $\overline{\chi_V}\chi_W$. Quindi $\dim \operatorname{Hom}_G(V, W) = \frac{1}{|G|}\sum_g \chi_W(g)\overline{\chi_V(g)} = \langle \chi_W, \chi_V \rangle$. Questo è un numero reale, quindi coincide con il suo coniugato $\langle \chi_V, \chi_W \rangle$.
:::

::: lean prop:chor-hom-dim
:::

Per il teorema di Maschke (Capitolo 2), ogni rappresentazione $V$ è una somma diretta di rappresentazioni irriducibili. Siano $W_1, \dots, W_k$ irriducibili e a due a due non equivalenti, con caratteri $\chi_1, \dots, \chi_k$, e supponiamo che $V \cong W_1^{a_1} \oplus \dots \oplus W_k^{a_k}$. Allora $\chi_V = a_1\chi_1 + \dots + a_k\chi_k$ per la @prop:chor-constructions.

::: corollary cor:chor-multiplicity (Molteplicità dai caratteri) {lean="none: the proof needs the decomposition of a representation into irreducible ones and the fact that the character determines the representation, which is left to a later pass"}
In questa decomposizione, $a_i = \langle \chi_V, \chi_i \rangle$. Quindi il numero di addendi equivalenti a un'irriducibile $W$ è $\langle \chi_V, \chi_W \rangle$, in ogni decomposizione di $V$.
:::

::: proof
Per il @thm:chor-orthogonality, $\langle \chi_V, \chi_i \rangle = \sum_j a_j\langle \chi_j, \chi_i \rangle = a_i$. Una rappresentazione irriducibile $W$ non equivalente a nessuna delle $W_i$ ha $\langle \chi_V, \chi_W \rangle = 0$, e compare $0$ volte.
:::

Questo numero è la molteplicità di $W$ in $V$, come nella @prop:ssm-isotypic. Qui deriva da una sola somma su $G$.

::: corollary cor:chor-determines (Il carattere determina la rappresentazione) {lean="none: the proof needs the decomposition of a representation into irreducible ones and the fact that the character determines the representation, which is left to a later pass"}
Due rappresentazioni di $G$ con lo stesso carattere sono equivalenti.
:::

::: proof
Siano $V$ e $V'$ due rappresentazioni con lo stesso carattere $\chi$. Per il @cor:chor-multiplicity, ogni irriducibile $W$ compare in entrambe con molteplicità $\langle \chi, \chi_W \rangle$. Quindi entrambe sono equivalenti alla stessa somma diretta di rappresentazioni irriducibili.
:::

Questo risponde alla domanda della Sezione 3.1. Due rappresentazioni di $S_3$ con le stesse tracce sono equivalenti, e la matrice $P$ esiste. Il corollario richiede il campo $\mathbb{C}$: su un campo di caratteristica $p$ la traccia di $I_p$ è $0$, quindi la traccia non può vedere le molteplicità.

::: theorem thm:chor-irreducibility (Criterio di irriducibilità)
Una rappresentazione $V \ne 0$ è irriducibile esattamente quando $\langle \chi_V, \chi_V \rangle = 1$.
:::

::: proof
Con la decomposizione di sopra, $\langle \chi_V, \chi_V \rangle = \sum_{i, j}a_ia_j\langle \chi_i, \chi_j \rangle = a_1^2 + \dots + a_k^2$. Gli $a_i$ sono interi non negativi, non tutti $0$. La somma vale $1$ esattamente quando un $a_i$ è $1$ e gli altri sono $0$, cioè quando $V$ è irriducibile.
:::

::: lean thm:chor-irreducibility
:::

Il piano del quadrato ha il carattere $2, -2, 0, 0, 0$ sulle classi di $1$, $r^2$, $\{r, r^3\}$, $\{s, sr^2\}$ e $\{sr, sr^3\}$ di $D_4$, di dimensioni $1, 1, 2, 2, 2$. La sua norma è $\frac{1}{8}(4 + 4) = 1$, quindi è irriducibile. Il carattere standard di $S_4$ ha norma $\frac{1}{24}(9 + 6 \cdot 1 + 3 \cdot 1 + 0 + 6 \cdot 1) = 1$, quindi anche questo è irriducibile. In generale una norma pari a $2$ significa due addendi non equivalenti, e una norma pari a $4$ significa quattro addendi irriducibili non equivalenti a due a due, oppure un addendo irriducibile che compare due volte.

::: check chk:chor-orthogonality
1. Dimostra che il carattere di $Q_8$ di grado $2$ ha norma $1$.
2. Un carattere ha norma $3$. Che cosa puoi dire della rappresentazione?
3. Quale rappresentazione di $S_3$ ha il carattere $4, 0, -2$?
:::
