---
title: La decomposizione polare di un gruppo di matrici
source: content/G12-lie-groups/03-closed-subgroups/08-gsub-polar.md
source_hash: "c6540009"
translator: agent
reviewed_by: ""
---

A2 scrive ogni matrice invertibile in un solo modo come $A = UP$ con $U$ unitaria e $P$ definita positiva (@thm:spec-polar). Per molti gruppi di matrici tutti e due i fattori restano nel gruppo. Allora la topologia del gruppo è quella di un gruppo compatto.

::: theorem thm:gsub-polar (Decomposizione polare di un gruppo di matrici) {lean="none: Mathlib has no polar decomposition of matrices"}
Sia $S$ un insieme di polinomi a coefficienti reali nelle parti reale e immaginaria degli elementi di una matrice $n \times n$. Supponi che $G = \{ A \in GL(n, \mathbb{C}) : p(A) = 0 \text{ per ogni } p \in S \}$ sia un gruppo e che $A^* \in G$ per ogni $A \in G$. Sia
$$ K = G \cap U(n) , \qquad \mathfrak{p} = \{ X \in \mathfrak{g} : X^* = X \} . $$ {#eq:gsub-kp}

1. L'applicazione $K \times \mathfrak{p} \to G$, $(k, X) \mapsto k \, e^X$, è un diffeomorfismo.
2. $K$ è un sottogruppo compatto e nessun sottogruppo più grande di $G$ è compatto. La sua algebra di Lie $\mathfrak{k}$ è formata dalle matrici $X \in \mathfrak{g}$ con $X^* = -X$, e $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$.
:::

::: proof
$G$ è chiuso in $GL(n, \mathbb{C})$, quindi è un gruppo di Lie. Sia $\operatorname{Herm}(n)$ lo spazio vettoriale reale delle matrici hermitiane.

*Passo 1: $G = GL(n, \mathbb{C})$.* Una matrice hermitiana $X$ è $V\operatorname{diag}(a_1, \dots, a_n)V^{-1}$ con $V$ unitaria e $a_i$ reali. Quindi $e^X$ è definita positiva, e ogni $P$ definita positiva è $e^X$ per un unico $X$ hermitiano. Il differenziale di $X \mapsto e^X$ in $X$ manda $Y$ in
$$ \int_0^1 e^{uX} \, Y \, e^{(1-u)X} \, du , $$
come si vede integrando la derivata di $e^{(1-u)X}e^{u(X + sY)}$ rispetto a $u$, dividendo per $s$ e passando al limite per $s \to 0$. Nella base delle colonne di $V$, moltiplica l'elemento $Y_{ij}$ per $\int_0^1 e^{ua_i + (1-u)a_j} \, du > 0$. Quindi è iniettivo, e $X \mapsto e^X$ è un diffeomorfismo da $\operatorname{Herm}(n)$ all'aperto delle matrici definite positive in $\operatorname{Herm}(n)$. L'applicazione $(U, X) \mapsto Ue^X$ è una biiezione $U(n) \times \operatorname{Herm}(n) \to GL(n, \mathbb{C})$ per il @thm:spec-polar. La sua inversa è liscia: da $A = Ue^X$ si ha $A^*A = e^{2X}$, quindi $X$ è una funzione liscia di $A$, e $U = Ae^{-X}$.

*Passo 2: $e^{2X} \in G$ implica $e^{sX} \in G$ per ogni $s$ reale.* Sia $X$ hermitiana, con $V$ e $a_i$ come sopra. Per $p \in S$ gli elementi di $e^{2sX} = V\operatorname{diag}(e^{2sa_i})V^{-1}$ sono combinazioni lineari degli $e^{2sa_i}$, e quindi
$$ p(e^{2sX}) = \sum_j c_j e^{b_js} $$ {#eq:gsub-exp-poly}
con numeri reali distinti $b_1 > b_2 > \cdots$ e coefficienti reali $c_j$. Se $e^{2X} \in G$, allora $e^{2sX} \in G$ per $s = 1, 2, 3, \dots$, e la somma è $0$ per questi valori di $s$. Dividi per $e^{b_1s}$ e fai tendere $s \to \infty$ tra gli interi: $c_1 = 0$. Allo stesso modo tutti i $c_j$ sono $0$. Quindi $p(e^{2sX}) = 0$ per ogni $s$ reale.

*Passo 3: la restrizione a $G$.* Sia $A = Ue^X \in G$ con $U$ unitaria e $X$ hermitiana. Allora $e^{2X} = A^*A \in G$. Per il Passo 2, $e^{sX} \in G$ per ogni $s$. Quindi $X \in \mathfrak{g}$, cioè $X \in \mathfrak{p}$, e $U = Ae^{-X} \in K$. Quindi il diffeomorfismo del Passo 1 manda la sottovarietà chiusa $K \times \mathfrak{p}$ sulla sottovarietà chiusa $G$. È liscio in tutte e due le direzioni come applicazione tra le due (@thm:sie-immersed-smooth). Questa è la parte 1.

*Passo 4: parte 2.* $K$ è chiuso e limitato, quindi è compatto. La sua algebra di Lie è $\mathfrak{g} \cap \mathfrak{u}(n)$. Lo spazio $\mathfrak{g}$ è chiuso rispetto a $X \mapsto X^*$, perché $e^{tX^*} = (e^{tX})^*$. Quindi $X = \frac12(X - X^*) + \frac12(X + X^*)$ dà $\mathfrak{g} = \mathfrak{k} \oplus \mathfrak{p}$. Sia $L \supseteq K$ un sottogruppo compatto di $G$ e $ke^X \in L$ con $k \in K$, $X \in \mathfrak{p}$. Allora $e^X \in L$, e $e^{mX} \in L$ per ogni intero $m$. Se $X$ avesse un autovalore $a \ne 0$, gli autovalori $e^{ma}$ sarebbero illimitati. Quindi $X = 0$, e $L = K$.
:::

Chiamiamo $A = ke^X$ la **decomposizione polare di un gruppo di matrici**. Il gruppo $K$ è un sottogruppo compatto massimale. Lo spazio $\mathfrak{p}$ è uno spazio vettoriale, quindi si può contrarre a $0$. Per il @thm:fgrp-homotopy-invariance i gruppi $G$ e $K$ hanno le stesse componenti e lo stesso gruppo fondamentale.

**Le ipotesi.** Per $GL(n, \mathbb{C})$ prendi $S = \emptyset$. La condizione $\det A \ne 0$ non è un'equazione polinomiale, ma il teorema guarda gli zeri dei polinomi solo tra le matrici invertibili. Per $GL(n, \mathbb{R})$ l'insieme $S$ contiene le parti immaginarie degli elementi. Se $A^{\mathsf{T}}I_{p,q}A = I_{p,q}$, passando alle inverse ottieni $AI_{p,q}A^{\mathsf{T}} = I_{p,q}$. Quindi $O(p, q)$ è chiuso rispetto ad $A \mapsto A^{\mathsf{T}}$. Per $Sp(2n, \mathbb{R})$ vale lo stesso con $J_n^{-1} = -J_n$.

::: example ex:gsub-polar-hypotheses (Gruppi per cui la conclusione non vale)
Il gruppo $\{ 2^mI : m \in \mathbb{Z} \}$ è chiuso e stabile rispetto ad $A \mapsto A^*$. Non è dato da equazioni polinomiali. Qui $K = \{I\}$ e $\mathfrak{p} = 0$, quindi $K \times \mathfrak{p}$ è un singolo punto e la conclusione non vale.

Il gruppo delle matrici $\begin{pmatrix} 1 & x \\ 0 & 1 \end{pmatrix}$ con $x \in \mathbb{R}$ è dato da equazioni polinomiali, ma non è stabile rispetto ad $A \mapsto A^*$. Anche qui $K = \{I\}$ e $\mathfrak{p} = 0$.
:::

| $G$ | $K$ | $\dim \mathfrak{p}$ |
| --- | --- | --- |
| $GL(n, \mathbb{C})$ | $U(n)$ | $n^2$ |
| $SL(n, \mathbb{C})$ | $SU(n)$ | $n^2 - 1$ |
| $GL(n, \mathbb{R})$ | $O(n)$ | $n(n + 1)/2$ |
| $SL(n, \mathbb{R})$ | $SO(n)$ | $n(n + 1)/2 - 1$ |
| $O(p, q)$ | $O(p) \times O(q)$ | $pq$ |

::: corollary cor:gsub-components (Componenti e gruppi fondamentali) {lean="none: the proof needs the polar decomposition of a matrix group, which Mathlib does not have"}
1. Sia $p, q \ge 1$. Allora $O(p, q)$ ha $4$ componenti e $SO(p, q)$ ne ha $2$.
2. $SL(2, \mathbb{R})$ è diffeomorfo a $S^1 \times \mathbb{R}^2$, e $\pi_1(SL(2, \mathbb{R})) \cong \mathbb{Z}$.
:::

::: proof
1\. Sia $A \in O(p, q) \cap O(p + q)$. Da $A^{\mathsf{T}}I_{p,q}A = I_{p,q}$ e $A^{\mathsf{T}} = A^{-1}$ ottieni $I_{p,q}A = AI_{p,q}$. Quindi $A = \operatorname{diag}(B, C)$ con $B \in O(p)$ e $C \in O(q)$, e ogni matrice di questo tipo sta in $K$. $O(p)$ e $O(q)$ hanno due componenti ciascuno, distinte dal determinante. Quindi $O(p) \times O(q)$ ne ha quattro, e il sottogruppo con $\det B\det C = 1$ ne ha due.

2\. $K = SO(2)$ è una circonferenza, e $\mathfrak{p}$ è lo spazio delle matrici simmetriche $2 \times 2$ di traccia $0$, che ha dimensione $2$ (@fig:gsub-polar).
:::

::: figure fig:gsub-polar {fig=g12-gsub-polar width=1.0}
$SL(2, \mathbb{R})$ come prodotto di una circonferenza e di un disco. (a) La matrice $R(\theta)e^X$ è il punto di angolo $\theta$ con $X \in \mathfrak{p}$ disegnato nel disco. Il piano $\mathfrak{p}$ è contratto a un disco aperto, quindi il bordo non sta nel gruppo. La circonferenza centrale è $K = SO(2)$. (b) Un disco: $\mathfrak{p}$ con le coordinate $x, y$ di $X = \begin{pmatrix} x & y \\ y & -x \end{pmatrix}$, e le curve $\operatorname{tr} e^X = 2\cosh\sqrt{x^2 + y^2} = 3$, $6$ e $12$.
:::

::: example ex:gsub-lorentz (Il gruppo di Lorentz)
$SO(1, 3)$ ha $2$ componenti. Un suo sottogruppo compatto massimale è $S(O(1) \times O(3))$, il gruppo delle matrici $\operatorname{diag}(\varepsilon, B)$ con $B \in O(3)$ e $\varepsilon = \det B = \pm 1$. Quindi $B \mapsto \operatorname{diag}(\det B, B)$ è un isomorfismo da $O(3)$ a questo gruppo. Per $B = -I$ l'elemento è $-I$, che inverte tempo e spazio. La componente dell'identità di $SO(1, 3)$ ha il gruppo fondamentale di $SO(3)$, che è $\mathbb{Z}/2$. Lo spazio $\mathfrak{p}$ ha dimensione $3$. È formato dai generatori dei boost, uno per ogni direzione.
:::

::: check chk:gsub-polar
1. Trova la decomposizione polare di $\begin{pmatrix} 0 & 2 \\ 2 & 0 \end{pmatrix}$ in $GL(2, \mathbb{R})$.
2. Dimostra che $SL(n, \mathbb{C})$ è semplicemente connesso.
3. Quale gruppo compatto ha lo stesso gruppo fondamentale di $U(1, 1)$? Trova $\pi_1(U(1, 1))$.
:::
