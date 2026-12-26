---
title: Prodotti non associativi
source: content/A9-lie-algebras/01-lie-algebras/01-lalg-opening.md
source_hash: "ad8e2e74"
translator: agent
reviewed_by: ""
---

## Il prodotto vettoriale

Il prodotto vettoriale della @def:cross-product prende due vettori di $\mathbb{R}^3$ e ne produce un terzo. Per la @prop:cross-rules è bilineare e anticommutativo: $\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$, e in particolare $\mathbf{u} \times \mathbf{u} = \mathbf{0}$. Sulla base standard dà
$$ \mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{e}_3, \qquad \mathbf{e}_2 \times \mathbf{e}_3 = \mathbf{e}_1, \qquad \mathbf{e}_3 \times \mathbf{e}_1 = \mathbf{e}_2 . $$ {#eq:lalg-cross-basis}

Ma $\mathbf{e}_1 \times (\mathbf{e}_1 \times \mathbf{e}_2) = -\mathbf{e}_2$, mentre $(\mathbf{e}_1 \times \mathbf{e}_1) \times \mathbf{e}_2 = \mathbf{0}$. Quindi il prodotto non è associativo.

Una regola più debole vale comunque. A1 dimostra che $\mathbf{u} \times (\mathbf{v} \times \mathbf{w}) = (\mathbf{u} \cdot \mathbf{w})\mathbf{v} - (\mathbf{u} \cdot \mathbf{v})\mathbf{w}$ nell'@exr:double-cross. Scrivi questa formula tre volte, spostando le lettere in ciclo, e somma. I sei termini a destra si cancellano a coppie, poiché il prodotto scalare è simmetrico. Quindi
$$ \mathbf{u} \times (\mathbf{v} \times \mathbf{w}) + \mathbf{v} \times (\mathbf{w} \times \mathbf{u}) + \mathbf{w} \times (\mathbf{u} \times \mathbf{v}) = \mathbf{0} . $$ {#eq:lalg-cross-jacobi}

Questa è l'identità di Jacobi.

## Il commutatore di due matrici

Per matrici $n \times n$ $X$ e $Y$ su un campo, poni $[X, Y] = XY - YX$. Questo prodotto è bilineare, con $[X, X] = 0$ e $[Y, X] = -[X, Y]$. Anche l'identità di Jacobi vale. Espandi $[X, [Y, Z]] = XYZ - XZY - YZX + ZYX$ e le sue due permutazioni cicliche: ciascuna delle sei parole in $X$, $Y$, $Z$ compare una volta con ciascun segno, quindi la somma è $0$. Anche questo prodotto non è associativo. Prendi
$$ e = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}, \qquad h = \begin{bmatrix} 1 & 0 \\ 0 & -1 \end{bmatrix}, \qquad f = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix} . $$ {#eq:lalg-efh}
Allora $[e, f] = h$ e $[e, h] = -2e$. Quindi $[e, [e, f]] = -2e$, mentre $[[e, e], f] = 0$. Le matrici $e$, $h$, $f$ generano le matrici di traccia $0$.

## Piccole rotazioni

Sia
$$ L_1 = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & -1 \\ 0 & 1 & 0 \end{bmatrix}, \qquad L_2 = \begin{bmatrix} 0 & 0 & 1 \\ 0 & 0 & 0 \\ -1 & 0 & 0 \end{bmatrix}, \qquad L_3 = \begin{bmatrix} 0 & -1 & 0 \\ 1 & 0 & 0 \\ 0 & 0 & 0 \end{bmatrix} . $$ {#eq:lalg-l-matrices}
Sul piano della seconda e della terza coordinata, $L_1$ agisce come la matrice $J$ dell'@ex:dyn-exp-examples, e annulla $\mathbf{e}_1$. Quindi l'esponenziale di matrice (@def:matrix-exponential) $e^{tL_1}$ è la rotazione di angolo $t$ attorno all'asse $x$. Allo stesso modo $e^{tL_2}$ e $e^{tL_3}$ ruotano attorno agli assi $y$ e $z$. Un prodotto dà $L_1 L_2 = E_{21}$ e $L_2 L_1 = E_{12}$, dove $E_{ij}$ è la matrice con $1$ in posizione $(i, j)$ e $0$ altrove. Quindi $[L_1, L_2] = E_{21} - E_{12} = L_3$, e allo stesso modo $[L_2, L_3] = L_1$ e $[L_3, L_1] = L_2$. Queste sono le regole dell'@eq:lalg-cross-basis del prodotto vettoriale, con $L_i$ al posto di $\mathbf{e}_i$.

Confronta ora i due ordini di due piccole rotazioni. Moltiplica le serie di $e^{tX}$ e $e^{tY}$ e tieni i termini fino a $t^2$:
$$ e^{tX} e^{tY} = I + t(X + Y) + t^2 \left( \tfrac12 X^2 + XY + \tfrac12 Y^2 \right) + t^3 (\dots) . $$
Il prodotto $e^{tY} e^{tX}$ ha gli stessi termini con $YX$ al posto di $XY$. Quindi la differenza è $t^2 [X, Y]$ più termini d'ordine $t^3$. Per $X = L_1$ e $Y = L_2$ il primo termine è $t^2 L_3$, il primo passo di una rotazione attorno all'asse $z$, come mostra la @fig:lalg-opening. La Sezione 1.8 controlla i termini d'ordine $t^3$ (@prop:lalg-group-commutator).

## La domanda di questo volume

Tre prodotti hanno mostrato le stesse due regole. La Sezione 1.2 le prende come assiomi. Quali spazi di matrici sono chiusi rispetto al commutatore? Quali di essi non si possono spezzare in spazi più piccoli, e come si decompongono gli altri? Il Capitolo 9 risponde su $\mathbb{C}$. Elenca le algebre di Lie semplici di dimensione finita, e le algebre classiche riempiono le sue quattro famiglie infinite.

::: check chk:lalg-opening
1. Calcola $\mathbf{e}_2 \times (\mathbf{e}_2 \times \mathbf{e}_3)$ e $(\mathbf{e}_2 \times \mathbf{e}_2) \times \mathbf{e}_3$.
2. Per le matrici dell'@eq:lalg-efh, calcola $[h, f]$.
3. Il prodotto $XY + YX$ di due matrici quadrate è anticommutativo?
:::
