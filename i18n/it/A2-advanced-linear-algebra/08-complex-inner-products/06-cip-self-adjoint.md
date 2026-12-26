---
title: Operatori autoaggiunti
source: content/A2-advanced-linear-algebra/08-complex-inner-products/06-cip-self-adjoint.md
source_hash: "6e897beb"
translator: agent
reviewed_by: ""
---

Un numero complesso $z$ è reale quando $\overline{z} = z$. Per gli operatori l'aggiunta ha il ruolo del coniugato, quindi gli operatori con $T^* = T$ dovrebbero comportarsi come numeri reali. Ed è così: i loro autovalori sono reali, e ogni operatore si spezza in una «parte reale» e in una «parte immaginaria», fatte con operatori di questo tipo. A1 ha dimostrato la forma reale per le [[symmetric-matrix|matrici simmetriche]] (@thm:symmetric-real-eigenvalues).

## La definizione

::: definition def:cip-self-adjoint (Operatore autoaggiunto)
Un operatore $T$ su uno spazio con prodotto scalare complesso di dimensione finita è **autoaggiunto** quando $T^* = T$, cioè quando $\langle Tu, v \rangle = \langle u, Tv \rangle$ per ogni $u$ e $v$. Una matrice quadrata complessa $A$ con $A^* = A$ è una **matrice hermitiana**.
:::

::: lean def:cip-self-adjoint
:::

Per la @sec:cip-adjoint, un operatore è autoaggiunto se e solo se la sua matrice in una base ortonormale è hermitiana. Una matrice hermitiana ha diagonale reale, e $a_{jk} = \overline{a_{kj}}$. L'applicazione $-iD$ dell'@ex:cip-derivative è autoaggiunta.

::: example ex:cip-hermitian-2 (Una matrice hermitiana di ordine 2)
Sia $A = \begin{pmatrix} 2 & 1 - i \\ 1 + i & 3 \end{pmatrix}$. Il polinomio caratteristico è
$$ (2 - \lambda)(3 - \lambda) - (1 - i)(1 + i) = \lambda^2 - 5\lambda + 6 - 2 = (\lambda - 1)(\lambda - 4) , $$
quindi gli autovalori sono 1 e 4, entrambi reali. Gli autovettori $u = (i - 1, 1)$ e $v = (1 - i, 2)$ sono ortogonali:
$$ \langle u, v \rangle = \overline{(i - 1)}\,(1 - i) + \overline{1} \cdot 2 = (-1 - i)(1 - i) + 2 = -2 + 2 = 0 . $$
:::

## Autovalori reali

La parte 2 del teorema seguente vale solo su $\mathbb{C}$.

::: theorem thm:cip-self-adjoint-real (Gli operatori autoaggiunti sono reali)
Sia $T$ un operatore su uno spazio con prodotto scalare complesso $V$ di dimensione finita.

1. Se $T$ è autoaggiunto, allora $\langle v, Tv \rangle$ è reale per ogni $v$, ogni autovalore di $T$ è reale, e gli autovettori di $T$ relativi ad autovalori diversi sono ortogonali.
2. Se $\langle v, Tv \rangle$ è reale per ogni $v$, allora $T$ è autoaggiunto.
:::

::: proof
Parte 1. Per ogni $v$, $\overline{\langle v, Tv \rangle} = \langle Tv, v \rangle = \langle v, Tv \rangle$, quindi $\langle v, Tv \rangle$ è reale. Se $Tv = \lambda v$ con $v \neq 0$, allora $\langle v, Tv \rangle = \lambda\lVert v \rVert^2$. Questo numero e $\lVert v \rVert^2 > 0$ sono reali, quindi $\lambda$ è reale. Sia $Tu = \lambda u$ e $Tv = \mu v$ con $\lambda \neq \mu$, entrambi reali. Allora
$$ \lambda\langle u, v \rangle = \overline{\lambda}\langle u, v \rangle = \langle Tu, v \rangle = \langle u, Tv \rangle = \mu\langle u, v \rangle , $$
quindi $(\lambda - \mu)\langle u, v \rangle = 0$, e $\langle u, v \rangle = 0$.

Parte 2. Per ogni operatore $S$ e per ogni $u$ e $w$, vale l'identità di polarizzazione per gli operatori:
$$ \langle u, Sw \rangle = \frac14\sum_{k=0}^{3} i^k\,\langle x_k, Sx_k \rangle, \qquad x_k = i^ku + w . $$ {#eq:cip-operator-polarization}
La dimostrazione è quella della @prop:cip-polarization: si sviluppa, si moltiplica per $i^k$ e si somma. Ora applichiamo l'@eq:cip-operator-polarization a $S = T$ e a $S = T^*$. Per ogni $x$, $\langle x, T^*x \rangle = \langle Tx, x \rangle = \overline{\langle x, Tx \rangle} = \langle x, Tx \rangle$, perché $\langle x, Tx \rangle$ è reale. Quindi i due membri destri coincidono, e $\langle u, T^*w \rangle = \langle u, Tw \rangle$ per ogni $u$ e $w$. Quindi $T^* = T$.
:::

::: lean thm:cip-self-adjoint-real
:::

Allo stesso modo, $\langle v, Tv \rangle = 0$ per ogni $v$ dà $T = 0$. Su $\mathbb{R}$ entrambi i fatti non valgono: il quarto di giro $R$ di $\mathbb{R}^2$ soddisfa $\langle v, Rv \rangle = 0$ per ogni $v$.

Nella meccanica quantistica una grandezza misurabile è un operatore autoaggiunto $T$, e la media di molte misure nello stato $v$ è $\langle v, Tv \rangle$. La parte 1 dice che questo numero è reale, come deve essere un numero misurato [@vonneumann1932].

::: check chk:cip-self-adjoint
Quali di queste matrici sono hermitiane? $\begin{pmatrix} 1 & i \\ i & 1 \end{pmatrix}$, $\begin{pmatrix} 0 & i \\ -i & 0 \end{pmatrix}$, $\begin{pmatrix} i & 0 \\ 0 & 1 \end{pmatrix}$.
:::

Il Capitolo 9 mostra che una matrice hermitiana è unitariamente equivalente a una matrice diagonale reale, la forma complessa del @thm:spectral-real.

## Operatori antiautoaggiunti

Un operatore con $T^* = -T$ è [antiautoaggiunto]{.idx}, e una matrice con $A^* = -A$ è [antihermitiana]{.idx}. $T$ è antiautoaggiunto se e solo se $iT$ è autoaggiunto, quindi i suoi autovalori stanno sull'asse immaginario. La derivata $D$ dell'@ex:cip-derivative è antiautoaggiunta, con autovalori $ik$.

## La decomposizione cartesiana

Ogni numero complesso è $z = x + iy$ con $x = (z + \overline{z})/2$ e $y = (z - \overline{z})/(2i)$ reali. Le stesse formule valgono per gli operatori. Sia $T$ un operatore qualsiasi e poniamo
$$ A = \frac{T + T^*}{2}, \qquad B = \frac{T - T^*}{2i} . $$ {#eq:cip-cartesian}
Allora $T = A + iB$, ed entrambe le parti sono autoaggiunte. La decomposizione è unica, poiché $T = A + iB$ dà $T^* = A - iB$. Questa è la [decomposizione cartesiana]{.idx} di $T$. Allo stesso modo, gli operatori unitari hanno il ruolo della circonferenza goniometrica.

Gli autovalori di $T$ non sono somme di quelli di $A$ e $iB$, come mostra la @fig:cip-hermitian-spectrum.

::: figure fig:cip-hermitian-spectrum {fig=a2-cip-hermitian-spectrum width=0.95}
Gli autovalori di una matrice complessa casuale $T$ di ordine 6 e delle sue due parti. A sinistra: i sei autovalori della parte hermitiana $A$ (punti colorati) stanno sull'asse reale, e i sei autovalori della parte antihermitiana $iB$ (anelli) stanno sull'asse immaginario. A destra: gli autovalori di $T = A + iB$ stanno fuori da entrambi gli assi.
:::

## L'immagine numerica

C'è un insieme che le due parti controllano effettivamente. L'[immagine numerica]{.idx} di $T$ è l'insieme $W(T)$ dei numeri $\langle v, Tv \rangle$ per i versori $v$. Poiché $\langle v, Av \rangle$ e $\langle v, Bv \rangle$ sono reali per il @thm:cip-self-adjoint-real,
$$ \operatorname{Re}\langle v, Tv \rangle = \langle v, Av \rangle, \qquad \operatorname{Im}\langle v, Tv \rangle = \langle v, Bv \rangle . $$
Sui versori, $\langle v, Av \rangle$ è il [[rayleigh-quotient|quoziente di Rayleigh]] di A1, con valori compresi tra gli autovalori estremi $a_1 \le a_2$ di $A$. Quindi $W(T)$ è contenuto nel rettangolo $[a_1, a_2] \times [b_1, b_2]$ determinato da $A$ e $B$. Contiene inoltre ogni autovalore di $T$.

::: example ex:cip-cartesian (Una matrice e le sue due parti)
Sia $T = \begin{pmatrix} 1 + i & 2 \\ 0 & 2 - i \end{pmatrix}$, con autovalori $1 + i$ e $2 - i$. Allora
$$ A = \begin{pmatrix} 1 & 1 \\ 1 & 2 \end{pmatrix}, \qquad B = \begin{pmatrix} 1 & -i \\ i & -1 \end{pmatrix} . $$
Gli autovalori di $A$ sono $(3 \mp \sqrt5)/2$, e quelli di $B$ sono $\mp\sqrt2$. La @fig:cip-cartesian disegna $W(T)$, un'ellisse piena con gli autovalori di $T$ come fuochi, che tocca tutti e quattro i lati del rettangolo.
:::

::: figure fig:cip-cartesian {fig=a2-cip-cartesian width=0.8}
L'immagine numerica $W(T)$ (a colori) della matrice $T$ dell'@ex:cip-cartesian. È un'ellisse con gli autovalori $\lambda_1 = 1 + i$ e $\lambda_2 = 2 - i$ di $T$ come fuochi. Il rettangolo tratteggiato ha gli autovalori $a_1$, $a_2$ di $A$ come lati sinistro e destro e gli autovalori $b_1$, $b_2$ di $B$ come lati inferiore e superiore.
:::

Toeplitz [@toeplitz1918] e Hausdorff [@hausdorff1919] dimostrarono che l'immagine numerica di ogni operatore è convessa. L'@exr:cip-numerical-range ti guida attraverso la dimostrazione.
