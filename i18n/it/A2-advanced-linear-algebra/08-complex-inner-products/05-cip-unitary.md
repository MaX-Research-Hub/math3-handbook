---
title: Operatori unitari
source: content/A2-advanced-linear-algebra/08-complex-inner-products/05-cip-unitary.md
source_hash: "effac30d"
translator: agent
reviewed_by: ""
---

Le [[orthogonal-matrix|matrici ortogonali]] di A1 conservano lunghezze e angoli. Su $\mathbb{C}$ la stessa idea porta agli operatori unitari, le simmetrie di uno spazio vettoriale complesso con prodotto scalare. In meccanica quantistica un sistema chiuso si muove nel tempo per mezzo di un operatore unitario, e la trasformata di Fourier è unitaria.

## Sei verifiche equivalenti

::: definition def:cip-unitary (Operatore unitario)
Sia $V$ uno spazio vettoriale complesso con prodotto scalare di dimensione finita. Un operatore $U$ su $V$ è un **operatore unitario** quando $\langle Uu, Uv \rangle = \langle u, v \rangle$ per ogni $u$ e $v$ in $V$. Una matrice quadrata complessa $U$ è una **matrice unitaria** quando $U^*U = I$.
:::

::: lean def:cip-unitary
:::

Per il teorema seguente, un operatore è unitario se e solo se la sua matrice in una base ortonormale è unitaria.

::: theorem thm:cip-unitary-equivalent (Verifiche per un operatore unitario)
Sia $U$ un operatore su uno spazio vettoriale complesso con prodotto scalare $V$ di dimensione finita $n$. Sono equivalenti:

1. $U$ è unitario: $\langle Uu, Uv \rangle = \langle u, v \rangle$ per ogni $u$ e $v$;
2. $\lVert Uv \rVert = \lVert v \rVert$ per ogni $v$;
3. $U^*U = I$;
4. $U$ è invertibile e $U^{-1} = U^*$;
5. $U$ trasforma ogni base ortonormale di $V$ in una base ortonormale;
6. la matrice di $U$ in una certa base ortonormale ha colonne ortonormali.
:::

::: proof
(1) implica (2): basta porre $u = v$. (2) implica (1) per l'identità di polarizzazione, come la @sec:cip-orthonormal ha mostrato dopo la @prop:cip-polarization.

(1) implica (3): per ogni $u$ e $v$,
$$ \langle U^*Uu, v \rangle = \langle Uu, Uv \rangle = \langle u, v \rangle , $$
per l'@eq:cip-adjoint con $w = Uu$. Quindi $\langle (U^*U - I)u, v \rangle = 0$ per ogni $v$, e $U^*Uu = u$. (3) implica (1): $\langle Uu, Uv \rangle = \langle U^*Uu, v \rangle = \langle u, v \rangle$.

(3) e (4) sono equivalenti perché $V$ ha dimensione finita: se $U^*U = I$, allora $U$ è iniettiva, quindi $U$ è invertibile, e $U^* = U^*UU^{-1} = U^{-1}$.

(1) implica (5): se $e_1, \dots, e_n$ è ortonormale, allora $\langle Ue_j, Ue_k \rangle = \langle e_j, e_k \rangle$, quindi $Ue_1, \dots, Ue_n$ è una lista ortonormale di $n$ vettori, che è una base.

(5) implica (6): fissiamo una base ortonormale $e_1, \dots, e_n$. La colonna $k$ della matrice di $U$ contiene le coordinate di $Ue_k$. Per l'@eq:cip-parseval il prodotto scalare di due colonne è uguale al prodotto scalare dei due vettori $Ue_j$ e $Ue_k$, che vale 1 oppure 0.

(6) implica (3): sia $M$ la matrice di $U$ in una base ortonormale, con colonne ortonormali. L'elemento $(j, k)$ di $M^*M$ è il prodotto scalare delle colonne $j$ e $k$, quindi $M^*M = I$. Per la @sec:cip-adjoint la matrice di $U^*$ nella stessa base è $M^*$, quindi la matrice di $U^*U$ è $M^*M = I$, e $U^*U = I$.
:::

::: lean thm:cip-unitary-equivalent
:::

La verifica 6 è quella da usare per una matrice. La verifica 2 dice che $U$ conserva le distanze, e la verifica 4 fa sì che l'inversa non costi nulla.

::: check chk:cip-unitary
La matrice $\frac{1}{\sqrt2}\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$ è unitaria? Usa la verifica 6.
:::

I prodotti e le inverse degli operatori unitari sono unitari, perché $(UV)^*UV = V^*U^*UV = V^*V = I$ e $(U^{-1})^* = (U^*)^* = U$. Quindi le matrici unitarie $n \times n$ formano un gruppo, il [gruppo unitario]{.idx} $\mathrm{U}(n)$. Per $n = 1$ è la circonferenza goniometrica. Una matrice unitaria reale è una matrice ortogonale (@def:orthogonal-matrix, A1). La verifica 3 dà $|\det U|^2 = 1$.

## Autovalori sulla circonferenza goniometrica

Sia $Uv = \lambda v$ con $v \neq 0$. Allora $\lVert v \rVert = \lVert Uv \rVert = |\lambda|\,\lVert v \rVert$, quindi $|\lambda| = 1$. Ogni autovalore di un operatore unitario sta sulla circonferenza goniometrica. La @fig:cip-unitary-spectrum lo mostra per una matrice unitaria casuale di ordine 10 e per la matrice di Fourier della @sec:cip-fourier.

::: figure fig:cip-unitary-spectrum {fig=a2-cip-unitary-spectrum width=0.95}
Gli autovalori di due matrici unitarie, disegnati nel piano complesso con la circonferenza goniometrica. A sinistra: una matrice unitaria casuale di ordine 10 ha dieci autovalori (colorati), tutti sulla circonferenza. A destra: la matrice di Fourier di ordine 8 ha come autovalori solo $1$, $-1$, $i$ e $-i$, con le molteplicità scritte accanto, perché la sua quarta potenza è $I$.
:::

Gli autovettori relativi ad autovalori diversi sono ortogonali. Sia $Uu = \lambda u$ e $Uv = \mu v$ con $\lambda \neq \mu$. Allora
$$ \langle u, v \rangle = \langle Uu, Uv \rangle = \overline{\lambda}\mu\,\langle u, v \rangle . $$
Poiché $|\lambda| = 1$, si ha $\overline{\lambda} = 1/\lambda$, quindi $\overline{\lambda}\mu = \mu/\lambda \neq 1$. Quindi $\langle u, v \rangle = 0$.

::: example ex:cip-rotation (Una rotazione su $\mathbb{C}$)
La rotazione $R = \begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}$ è ortogonale, quindi è unitaria. Per $0 < \theta < \pi$ non ha autovettori reali, perché ruota ogni retta di $\mathbb{R}^2$. Su $\mathbb{C}$ ne ha due:
$$ R\begin{pmatrix} 1 \\ -i \end{pmatrix} = \begin{pmatrix} \cos\theta + i\sin\theta \\ \sin\theta - i\cos\theta \end{pmatrix} = e^{i\theta}\begin{pmatrix} 1 \\ -i \end{pmatrix}, \qquad R\begin{pmatrix} 1 \\ i \end{pmatrix} = e^{-i\theta}\begin{pmatrix} 1 \\ i \end{pmatrix} . $$
Gli autovettori sono ortogonali: $\langle (1, -i), (1, i) \rangle = 1 + i^2 = 0$. Nella base ortonormale $(1, \mp i)/\sqrt2$ la rotazione è diagonale.
:::

Per il teorema spettrale del Capitolo 9, ogni operatore unitario ammette una base ortonormale di autovettori. Su $\mathbb{R}$ ciò non vale, come mostra la rotazione.

## Equivalenza unitaria

Sia $T$ un operatore su $V$ con matrice $A$ in una base ortonormale $e_1, \dots, e_n$. In una seconda base ortonormale $f_1, \dots, f_n$ ha matrice $B = P^{-1}AP$, dove la colonna $k$ di $P$ contiene le coordinate di $f_k$ nella base $e$. Le colonne di $P$ sono ortonormali per l'@eq:cip-parseval, quindi $P$ è unitaria e
$$ B = P^*AP . $$ {#eq:cip-unitary-equivalence}
Due matrici legate in questo modo sono [unitariamente equivalenti]{.idx}. L'equivalenza unitaria conserva la trasposta coniugata, $B^* = P^*A^*P$, mentre la semplice similitudine no. Il Capitolo 9 mostra che una matrice è unitariamente equivalente a una matrice diagonale se e solo se $A^*A = AA^*$.
