---
title: Basi ortogonali
source: content/A2-advanced-linear-algebra/10-forms/02-form-orthogonal-bases.md
source_hash: "cbd41909"
translator: agent
reviewed_by: ""
---

## Il teorema

Una base $v_1, \dots, v_n$ è ortogonale per $B$ quando $B(v_i, v_j) = 0$ per $i \neq j$. Allora la matrice di $B$ è diagonale e, con $x$ e $y$ come coordinate,
$$ B(u, v) = d_1x_1y_1 + \dots + d_nx_ny_n, \qquad d_k = B(v_k, v_k) . $$
Solo una forma simmetrica può avere una base di questo tipo, perché una matrice diagonale è simmetrica.

::: theorem thm:form-orthogonal-basis (Basi ortogonali)
Sia $F$ un campo con $1 + 1 \neq 0$ e sia $B$ una forma bilineare simmetrica su uno spazio a dimensione finita $V$ su $F$. Allora $V$ ammette una base ortogonale per $B$. In termini di matrici: ogni matrice simmetrica su $F$ è congruente a una matrice diagonale.
:::

::: proof
Procediamo per induzione su $n = \dim V$. Per $n = 1$ non c'è nulla da dimostrare. Se $B = 0$, ogni base è ortogonale. Altrimenti esiste un vettore $v$ con $B(v, v) \neq 0$. Per vederlo, prendiamo $u$ e $w$ con $B(u, w) \neq 0$. Se $B(u, u)$ e $B(w, w)$ sono entrambi nulli, allora
$$ B(u + w, u + w) = B(u, u) + 2B(u, w) + B(w, w) = 2B(u, w) \neq 0 , $$
perché $2 \neq 0$ in $F$. Poniamo $v_1 = v$ e $d_1 = B(v_1, v_1)$. Ogni $u$ in $V$ si scompone come
$$ u = \frac{B(v_1, u)}{d_1}v_1 + \left(u - \frac{B(v_1, u)}{d_1}v_1\right) , $$
e la seconda parte appartiene a $W = \{ w : B(v_1, w) = 0 \}$. Quindi $V = \operatorname{span}(v_1) \oplus W$ e $\dim W = n - 1$. Per induzione $W$ ha una base ortogonale $v_2, \dots, v_n$ per $B$ ristretta a $W$. Ciascuno di essi è ortogonale a $v_1$, quindi $v_1, \dots, v_n$ è una base ortogonale di $V$.
:::

::: lean thm:form-orthogonal-basis
:::

La condizione $1 + 1 \neq 0$ dice che la caratteristica di $F$ non è 2 (@def:fld-characteristic). È necessaria. Su $\mathbb{F}_2$ la forma $B(x, y) = x_1y_2 + x_2y_1$ ha $B(x, x) = 2x_1x_2 = 0$ per ogni $x$. Una base ortogonale darebbe una matrice diagonale a diagonale nulla, quindi $B = 0$, il che è falso.

Su $\mathbb{C}$ possiamo fare un passo in più. Sostituiamo ogni $v_k$ per cui $d_k \neq 0$ con $v_k/\sqrt{d_k}$. Allora la matrice diventa $\operatorname{diag}(1, \dots, 1, 0, \dots, 0)$, con $r$ uni per il rango $r$. Quindi due matrici simmetriche complesse sono congruenti esattamente quando hanno lo stesso rango. Su $\mathbb{R}$ solo i numeri positivi hanno radici quadrate, e il massimo che si può ottenere sono elementi $1$, $-1$ e $0$. La @sec:form-inertia mostra che i loro numeri non dipendono dalla base.

## Eliminazione simmetrica

La dimostrazione è un algoritmo e in termini di matrici è l'eliminazione di Gauss applicata su entrambi i lati. Supponiamo che $a_{11} \neq 0$. Sottrarre $a_{i1}/a_{11}$ volte la riga 1 alla riga $i$ corrisponde al prodotto $E^{\mathsf T}A$ con una matrice elementare $E$. La stessa operazione sulle colonne dà $E^{\mathsf T}AE$, che è congruente ad $A$ e simmetrica. Dopo questo passo per ogni $i > 1$ la prima riga e la prima colonna sono nulle tranne che in $a_{11}$. A questo punto si ripete sul blocco in basso a destra. Un pivot nullo richiede una delle due correzioni seguenti. Se un elemento diagonale successivo è non nullo, si scambiano i due vettori di base. Se sono tutti nulli ma qualche $a_{kj}$ è diverso da $0$, si sostituisce $v_k$ con $v_k + v_j$, come nella dimostrazione, e il nuovo pivot è $2a_{kj}$.

::: algorithm alg:form-inertia (Eliminazione simmetrica)
1. ingressi: una matrice simmetrica $A$ di dimensione $n \times n$ su un campo con $1 + 1 \neq 0$
2. $P \leftarrow I$
3. per $k = 1, \dots, n$:
4. | se $a_{kk} = 0$ e $a_{jj} \neq 0$ per un certo $j > k$: scambia $v_k$ e $v_j$
5. | altrimenti se $a_{kk} = 0$ e $a_{kj} \neq 0$ per un certo $j > k$: $v_k \leftarrow v_k + v_j$
6. | se $a_{kk} \neq 0$:
7. | | per $i = k + 1, \dots, n$: $v_i \leftarrow v_i - (a_{ik}/a_{kk})v_k$
8. restituisci $d = (a_{11}, \dots, a_{nn})$ e $P$
:::

Ogni passo su un vettore della base agisce su $A$ con la stessa operazione su righe e colonne, e su $P$ con l'operazione sulle colonne. Alla fine si ha $P^{\mathsf T}AP = \operatorname{diag}(d)$. Il costo è di $O(n^3)$ operazioni in $F$. Quando non è necessaria alcuna correzione, questa è la scomposizione $A = LDL^{\mathsf T}$ con $L = P^{-1}$ triangolare inferiore. Per una matrice $A$ definita positiva i pivot sono positivi e $LD^{1/2}$ è il fattore di Cholesky di A1 (@alg:cholesky).

Il pacchetto Go `forms` funziona su ogni campo del pacchetto `field` del Capitolo 1, quindi lo stesso codice funziona su $\mathbb{Q}$ con frazioni esatte e su $\mathbb{F}_p$.

```go file=examples/A2/forms/forms.go region=inertia
for k := 0; k < n; k++ {
    if f.IsZero(b[k][k]) {
        j := k + 1 // look for a later nonzero diagonal entry
        for j < n && f.IsZero(b[j][j]) {
            j++
        }
        if j < n {
            swap(b, p, k, j)
        } else {
            j = k + 1 // look for a nonzero entry in row k
            for j < n && f.IsZero(b[k][j]) {
                j++
            }
            if j == n {
                continue // v_k is orthogonal to v_k, ..., v_n
            }
            addMultiple(f, b, p, k, j, f.One()) // b_kk becomes 2 b_kj
            if f.IsZero(b[k][k]) {
                return nil, nil, ErrCharTwo
            }
        }
    }
    inv := f.Inv(b[k][k])
    for i := k + 1; i < n; i++ {
        if !f.IsZero(b[i][k]) {
            addMultiple(f, b, p, i, k, f.Neg(f.Mul(b[i][k], inv)))
        }
    }
}
```

In caratteristica 2 il passo «$v_k \leftarrow v_k + v_j$» dà il pivot $2a_{kj} = 0$ e la funzione restituisce `ErrCharTwo`. I test verificano $P^{\mathsf T}AP = \operatorname{diag}(d)$ per matrici casuali su $\mathbb{Q}$, $\mathbb{F}_5$ e $\mathbb{F}_7$, con molti elementi diagonali nulli.

::: example ex:form-elimination (Eliminazione simmetrica a mano)
Sia $A = \begin{pmatrix} 1 & 2 & 3 \\ 2 & 4 & 5 \\ 3 & 5 & 6 \end{pmatrix}$ su $\mathbb{Q}$. Il primo pivot è 1. Eliminare la riga e la colonna 1 lascia il blocco $\begin{pmatrix} 0 & -1 \\ -1 & -3 \end{pmatrix}$. Il suo primo elemento diagonale è 0 e il secondo è $-3$, quindi scambiamo $v_2$ e $v_3$. Questo dà $\begin{pmatrix} -3 & -1 \\ -1 & 0 \end{pmatrix}$, e un ulteriore passo lascia $0 - (-1)^2/(-3) = \frac13$. Quindi $d = (1, -3, \frac13)$. Verifica: il prodotto $1 \cdot (-3) \cdot \frac13 = -1$ è $\det A$, come deve essere, poiché qui $\det P = \pm1$. La @fig:form-elimination mostra i passi.
:::

::: figure fig:form-elimination {fig=a2-form-elimination width=0.95}
Eliminazione simmetrica sulla matrice dell'@ex:form-elimination. Ogni passo esegue un'operazione di riga e la stessa operazione di colonna, quindi ogni matrice della riga è simmetrica e congruente ad $A$. A colori: il pivot del passo. In grigio: gli elementi che il passo annulla. La diagonale dell'ultima matrice è $(1, -3, \frac13)$.
:::

::: check chk:form-orthogonal-bases
Trova una base ortogonale di $\mathbb{R}^2$ per la forma $Q(x) = x_1^2 + 6x_1x_2 + 5x_2^2$, e la matrice diagonale in quella base.
:::
