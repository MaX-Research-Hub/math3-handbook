---
title: Matrici casuali
source: content/G12-lie-groups/05-haar-measure/07-lhaa-random.md
source_hash: "ca0ae08b"
translator: agent
reviewed_by: ""
---

Come scegli un elemento casuale di $O(n)$ con legge $\mu_{O(n)}$? Le $n^2$ elementi sono dipendenti tra loro. Ma possiamo partire da una matrice senza condizioni.

Un numero normale standard ha densità $\frac{1}{\sqrt{2\pi}}e^{-x^2/2}$ su $\mathbb{R}$. Sia $M$ una matrice reale casuale $n \times n$ i cui elementi sono numeri normali standard indipendenti. Il prodotto delle densità è
$$ (2\pi)^{-n^2/2} \, e^{-|M|^2/2} , \qquad |M|^2 = \sum_{i,j} m_{ij}^2 . $$ {#eq:lhaa-normal}
Dipende solo dalla lunghezza di $M$ in $\mathbb{R}^{n^2}$. La [[qr-factorization|fattorizzazione]] $M = QR$ di una matrice invertibile, con $Q \in O(n)$ e $R$ triangolare superiore con diagonale *positiva*, è il risultato del [[gram-schmidt|processo di Gram e Schmidt]] sulle colonne.

::: proposition prop:lhaa-qr (Gram e Schmidt con elementi normali) {lean="none: Mathlib has the Gram-Schmidt process, but not the law of the factor Q of a random matrix"}
Sia $M$ una matrice casuale $n \times n$ con elementi normali standard indipendenti. Allora $M$ è invertibile con probabilità $1$, e il fattore $Q$ di $M = QR$ con $R$ triangolare superiore con diagonale positiva ha legge $\mu_{O(n)}$.
:::

::: proof
*Invertibile.* Fissa le prime $k - 1$ colonne. Generano un sottospazio di dimensione minore di $n$, un insieme di misura di Lebesgue $0$ in $\mathbb{R}^n$. Quindi la $k$-esima colonna sta in questo sottospazio con probabilità $0$. Per il @thm:fub-tonelli le colonne sono linearmente dipendenti con probabilità $0$.

*Unicità.* Se $QR = Q'R'$, allora $Q'^{-1}Q = R'R^{-1}$ è ortogonale e triangolare superiore con diagonale positiva. La sua inversa è la sua trasposta, quindi è diagonale, e quindi è $I$. Il processo di Gram e Schmidt dà $Q(M)$ con formule continue.

*Invarianza.* Sia $A \in O(n)$. L'applicazione $M \mapsto AM$ conserva la lunghezza di ogni colonna, quindi è ortogonale su $\mathbb{R}^{n^2}$. Conserva la densità dell'@eq:lhaa-normal e la misura di Lebesgue. Quindi $AM$ ha la stessa legge di $M$. Ma $AM = (AQ)R$, quindi $Q(AM) = AQ(M)$ per l'unicità. Quindi $AQ(M)$ ha la stessa legge di $Q(M)$. Questa legge è una misura invariante a sinistra di massa totale $1$ su $O(n)$, quindi è $\mu_{O(n)}$ per il @thm:lhaa-haar.
:::

La stessa dimostrazione funziona per $U(n)$, con parti reali e immaginarie normali indipendenti.

::: pitfall pit:lhaa-sign
Molti programmi restituiscono una fattorizzazione $M = QR$ in cui $R$ ha numeri negativi sulla diagonale. Allora la legge di $Q$ dipende dalla regola per i segni. Per $n = 1$ un programma può sempre restituire $Q = 1$ e $R = M$. Ma $\mu_{O(1)}$ assegna a $1$ e $-1$ probabilità $\frac12$ ciascuno. Per rimediare, moltiplica la $j$-esima colonna di $Q$ per il segno di $r_{jj}$.
:::

::: example ex:lhaa-moments (I primi momenti)
Sia $g$ casuale in $O(n)$ con legge $\mu_{O(n)}$. La sua prima colonna $u$ è uniforme su $S^{n-1}$ (@ex:lhaa-quotients). I numeri $u_1^2, \dots, u_n^2$ hanno somma $1$ e la stessa media, quindi la media di $g_{11}^2$ è $1/n$.

Per la quarta potenza, sia $x \in \mathbb{R}^n$ con elementi normali standard indipendenti, e $r = |x|$. Per il @thm:cvar-polar la direzione $x/r$ è uniforme sulla sfera e indipendente da $r$. Quindi la media di $x_1^4$ è la media di $r^4$ per la media di $u_1^4$. La media di $x_i^2$ è $1$ e quella di $x_i^4$ è $3$. Quindi la media di $r^4 = \sum_{i,j} x_i^2x_j^2$ è $3n + n(n - 1) = n(n + 2)$. Otteniamo
$$ \int_{O(n)} g_{11}^2 \, dg = \frac1n , \qquad \int_{O(n)} g_{11}^4 \, dg = \frac{3}{n(n + 2)} . $$ {#eq:lhaa-moments}
Per $n = 3, 4, 5$ il secondo numero è $\frac15$, $\frac18$, $\frac{3}{35}$. Se $n \ge 2$, la prima colonna di un elemento casuale di $SO(n)$ è anch'essa uniforme, con gli stessi momenti.
:::

La @fig:lhaa-random mostra di nuovo le due leggi della Sezione 5.1.

::: figure fig:lhaa-random {fig=g12-lhaa-random width=1.0}
500 rotazioni casuali come vettori $\theta\mathbf{n}$ nella palla di raggio $\pi$, viste da un lato. (a) Con asse uniforme e un angolo uniforme i punti si addensano al centro. (b) Con la misura di Haar no. La loro densità nella palla è quella della @fig:lhaa-exp.
:::

::: check chk:lhaa-random
1. Calcola la media di $g_{11}g_{12}$ su $O(n)$ per $n \ge 2$. Quale elemento di $O(n)$ aiuta?
2. Supponi che gli elementi di $M$ siano uniformi su $[-1, 1]$ invece che normali. Quale passo della dimostrazione non funziona?
3. Qual è la media di $(\operatorname{tr} g)^2$ su $O(n)$, dai prodotti $g_{ii}g_{jj}$?
:::
