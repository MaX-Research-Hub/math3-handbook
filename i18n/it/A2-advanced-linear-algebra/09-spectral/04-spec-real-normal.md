---
title: Operatori normali reali
source: content/A2-advanced-linear-algebra/09-spectral/04-spec-real-normal.md
source_hash: "c18d7b0b"
translator: agent
reviewed_by: ""
---

Su uno spazio con prodotto scalare reale l'aggiunta di una matrice è la sua trasposta, e una matrice reale $A$ è normale quando $A^{\mathsf T}A = AA^{\mathsf T}$. Le matrici simmetriche, antisimmetriche e ortogonali sono normali. Una matrice normale reale può avere autovalori fuori dall'asse reale, come una rotazione di un quarto di giro. Allora nessuna base reale la diagonalizza, e la migliore forma reale ha blocchi di ordine 2.

## La forma normale reale

Un numero complesso $a + ib$ agisce sul piano $\mathbb{R}^2 = \mathbb{C}$ per moltiplicazione. Nella base $1, i$ la matrice di questa applicazione è
$$ \begin{pmatrix} a & -b \\ b & a \end{pmatrix} = r\begin{pmatrix} \cos\theta & -\sin\theta \\ \sin\theta & \cos\theta \end{pmatrix}, \qquad a + ib = re^{i\theta} , $$ {#eq:spec-rotation-block}
una rotazione di $\theta$ seguita da una dilatazione di fattore $r$. I suoi autovalori sono $a \pm ib$. Questi blocchi sono i mattoni degli operatori normali reali.

::: corollary cor:spec-real-normal-form (Forma normale reale) {lean="none: the proof needs the complexification of a real normal operator and its pairs of conjugate eigenvalues, and it is long"}
Sia $T$ un operatore normale su uno spazio con prodotto scalare reale $V$ di dimensione finita. Allora $V$ ammette una base ortonormale in cui la matrice di $T$ è a blocchi diagonali. Ogni blocco è un autovalore reale, di ordine 1, oppure un blocco come nell'@eq:spec-rotation-block con $b > 0$, dove $a \pm ib$ sono autovalori di $T$.
:::

::: proof
Procediamo per induzione su $\dim V$. Sia $A$ la matrice di $T$ in una base ortonormale, quindi $A$ è reale e $A^{\mathsf T}A = AA^{\mathsf T}$. Come matrice complessa $A$ è normale, e $A^* = A^{\mathsf T}$.

Supponiamo dapprima che $A$ abbia un autovalore reale $\mu$. Esiste un autovettore reale unitario $u$. Per la @prop:spec-normal-eigen si ha anche $A^{\mathsf T}u = \mu u$. Sia $L = \operatorname{span}(u)$. Per $w$ in $L^\perp$ si ha $\langle u, Aw \rangle = \langle A^{\mathsf T}u, w \rangle = \mu\langle u, w \rangle = 0$, quindi $L^\perp$ è invariante per $A$ e nello stesso modo per $A^{\mathsf T}$. Quindi $T$ ristretto a $L^\perp$ è normale, e l'ipotesi induttiva fornisce una base ortonormale di $L^\perp$ della forma voluta. Basta aggiungere $u$.

Altrimenti sia $\lambda = a + ib$ con $b > 0$ un autovalore di $A$. Poiché $A$ è reale, anche $\overline{\lambda} = a - ib$ è un autovalore. Prendiamo un autovettore $z = x + iy$ per $\overline{\lambda}$, con $x$ e $y$ reali. Allora $\overline{z} = x - iy$ è un autovettore per $\lambda$, e $\lambda \neq \overline{\lambda}$. Per la @prop:spec-normal-eigen, $\langle \overline{z}, z \rangle = 0$, cioè
$$ \sum_j z_j^2 = \lVert x \rVert^2 - \lVert y \rVert^2 + 2i\,\langle x, y \rangle = 0 . $$
Quindi $x \perp y$ e $\lVert x \rVert = \lVert y \rVert$, e possiamo riscalare $z$ in modo che $x$ e $y$ siano versori. Le parti reale e immaginaria di $Az = (a - ib)(x + iy)$ danno $Ax = ax + by$ e $Ay = -bx + ay$. Quindi il piano $P = \operatorname{span}(x, y)$ è invariante, e nella base $x, y$ la matrice di $A$ su $P$ è quella dell'@eq:spec-rotation-block. Per la parte 2 della @prop:spec-normal-eigen, $A^{\mathsf T}z = \lambda z$, quindi $P$ è invariante anche per $A^{\mathsf T}$. Come nel primo caso, $P^\perp$ è invariante per $A$ e per $A^{\mathsf T}$. Applichiamo l'ipotesi induttiva a $P^\perp$.
:::

La @fig:spec-real-block confronta un blocco normale con una matrice che ha gli stessi autovalori ma non è normale.

::: figure fig:spec-real-block {fig=a2-spec-real-block width=0.95}
Otto punti della circonferenza goniometrica (neri) e le loro immagini (a colori) sotto due matrici reali con autovalori $1 \pm i$. A sinistra: il blocco normale $N$ ruota ogni punto di 45 gradi e lo dilata di $\sqrt2$, così la circonferenza va in una circonferenza. A destra: $M$ non è normale, e la circonferenza va in un'ellisse.
:::

## Tre casi particolari

La forma normale reale classifica le matrici reali classiche secondo i loro blocchi.

- Una matrice simmetrica ha autovalori reali, quindi tutti i suoi blocchi hanno ordine 1. Questo è il teorema spettrale di A1.
- Una matrice antisimmetrica ha autovalori immaginari. I suoi blocchi sono 0 e $\begin{pmatrix} 0 & -b \\ b & 0 \end{pmatrix}$.
- Una matrice ortogonale ha autovalori di modulo 1. I suoi blocchi sono $1$, $-1$ e rotazioni di un angolo $\theta$, con $a = \cos\theta$ e $b = \sin\theta$.

::: example ex:spec-cyclic (Uno shift ciclico di $\mathbb{R}^3$)
Sia $C$ l'applicazione che manda $e_1 \mapsto e_2 \mapsto e_3 \mapsto e_1$. È ortogonale, e il suo polinomio caratteristico è $\lambda^3 - 1$, con radici $1$, $e^{2\pi i/3}$ ed $e^{-2\pi i/3}$. Il vettore $u = (1, 1, 1)/\sqrt3$ resta fisso. Il piano $x_1 + x_2 + x_3 = 0$ è ortogonale a $u$, quindi è invariante, e $C$ lo ruota di $2\pi/3$. In una base ortonormale $u, x, y$, con $x$ e $y$ in quel piano, $C$ ha matrice
$$ \begin{pmatrix} 1 & 0 & 0 \\ 0 & -1/2 & -\sqrt3/2 \\ 0 & \sqrt3/2 & -1/2 \end{pmatrix} . $$
Dunque $C$ è una rotazione di 120 gradi attorno alla retta generata da $u$.
:::

Ogni matrice ortogonale $3 \times 3$ con determinante 1 ha autovalore 1, quindi è una rotazione attorno a un asse (@exr:spec-rotation-axis). Questo è il teorema di Eulero sulle rotazioni.

::: check chk:spec-real-normal
Una matrice normale reale $3 \times 3$ ha autovalori $2$ e $1 \pm i$. Scrivi la sua forma normale reale. La matrice è simmetrica, antisimmetrica, ortogonale o nessuna di queste?
:::
