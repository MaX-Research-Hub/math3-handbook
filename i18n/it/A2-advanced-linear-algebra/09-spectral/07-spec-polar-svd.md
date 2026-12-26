---
title: La decomposizione polare e la SVD di un operatore
source: content/A2-advanced-linear-algebra/09-spectral/07-spec-polar-svd.md
source_hash: "c371d278"
translator: agent
reviewed_by: ""
---

Ogni numero complesso ha la forma polare $z = e^{i\theta}|z|$, con $|z| = \sqrt{\overline{z}z}$. Il primo fattore ha modulo 1 e il secondo è almeno 0. Per gli operatori, gli operatori unitari hanno il ruolo della circonferenza goniometrica e gli operatori positivi quello dei numeri almeno 0. Ci si aspetta quindi che $T = U\sqrt{T^*T}$, e questo vale.

## La decomposizione polare

::: definition def:spec-polar (Decomposizione polare)
Una **decomposizione polare** di un operatore $T$ su uno spazio con prodotto scalare di dimensione finita è una fattorizzazione $T = UP$ con $U$ unitario e $P$ positivo.
:::

::: lean def:spec-polar
:::

::: theorem thm:spec-polar (Decomposizione polare) {lean="none: Mathlib has no polar decomposition of an operator"}
Ogni operatore $T$ su uno spazio con prodotto scalare complesso $V$ di dimensione finita ammette una decomposizione polare $T = U\sqrt{T^*T}$. In ogni decomposizione polare $T = UP$ il fattore $P$ è $\sqrt{T^*T}$. Se $T$ è invertibile, allora anche $U$ è unico.
:::

::: proof
L'operatore $T^*T$ è positivo per il @thm:spec-square-root, quindi $P = \sqrt{T^*T}$ esiste. Per ogni $v$,
$$ \lVert Pv \rVert^2 = \langle v, P^2v \rangle = \langle v, T^*Tv \rangle = \lVert Tv \rVert^2 . $$ {#eq:spec-polar-norm}
Definiamo $S$ da $\operatorname{range} P$ in $\operatorname{range} T$ ponendo $S(Pv) = Tv$. Se $Pv = Pw$, allora $\lVert T(v - w) \rVert = \lVert P(v - w) \rVert = 0$ per l'@eq:spec-polar-norm, quindi $Tv = Tw$ e $S$ è ben definita. L'applicazione $S$ è lineare, suriettiva e conserva le lunghezze per l'@eq:spec-polar-norm. Le due immagini hanno quindi la stessa dimensione, e lo stesso vale per i loro complementi ortogonali. Sia $S'$ un'applicazione che manda una base ortonormale di $(\operatorname{range} P)^\perp$ in una di $(\operatorname{range} T)^\perp$. Poniamo $U = S$ su $\operatorname{range} P$ e $U = S'$ sul suo complemento. Allora $U$ conserva la lunghezza di ciascuna delle due parti ortogonali di un vettore e le manda in vettori ortogonali. Quindi $U$ conserva le lunghezze ed è unitario per il @thm:cip-unitary-equivalent. Inoltre $UPv = S(Pv) = Tv$ per ogni $v$.

Se $T = UP$ con $U$ unitario e $P$ positivo, allora $T^*T = PU^*UP = P^2$. Quindi $P$ è la radice quadrata positiva di $T^*T$, che è unica per il @thm:spec-square-root. Se $T$ è invertibile, allora $P$ è invertibile per l'@eq:spec-polar-norm, e $U = TP^{-1}$.
:::

La stessa dimostrazione funziona su $\mathbb{R}$, con un $U$ ortogonale. Quando $T$ non è invertibile, il fattore $U$ è libero su $(\operatorname{range} P)^\perp$, quindi non è unico (@exr:spec-polar-unique).

::: example ex:spec-polar-shear (La decomposizione polare di uno scorrimento)
Sia $T = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$. Allora $T^{\mathsf T}T = \begin{pmatrix} 1 & 2 \\ 2 & 5 \end{pmatrix}$, e si verifica che $P = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ 1 & 3 \end{pmatrix}$ è positivo con $P^2 = T^{\mathsf T}T$. Quindi $P = \sqrt{T^{\mathsf T}T}$ e
$$ U = TP^{-1} = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}\frac{1}{\sqrt2}\begin{pmatrix} 3 & -1 \\ -1 & 1 \end{pmatrix} = \frac{1}{\sqrt2}\begin{pmatrix} 1 & 1 \\ -1 & 1 \end{pmatrix} . $$
Lo scorrimento è una dilatazione $P$ lungo due rette ortogonali, seguita da una rotazione $U$ di $-45$ gradi. Gli autovalori di $P$ sono $\sqrt2 + 1$ e $\sqrt2 - 1$.
:::

La @fig:spec-polar mostra i due passi.

::: figure fig:spec-polar {fig=a2-spec-polar width=0.95}
La decomposizione polare $T = UP$ dello scorrimento $T = \begin{pmatrix} 1 & 2 \\ 0 & 1 \end{pmatrix}$. A sinistra: la circonferenza goniometrica con gli autovettori ortonormali $e_1$ ed $e_2$ di $P$. Al centro: $P$ dilata $e_1$ del fattore $\sqrt2 + 1$ e contrae $e_2$ del fattore $\sqrt2 - 1$. A destra: $U$ ruota l'ellisse di $-45$ gradi, e il risultato è l'immagine della circonferenza tramite $T$.
:::

## La decomposizione ai valori singolari

La decomposizione polare e il teorema spettrale per $P$ insieme danno la decomposizione ai valori singolari, in una forma senza coordinate.

::: corollary cor:spec-svd (Decomposizione ai valori singolari di un operatore) {lean="none: Mathlib has no singular value decomposition of an operator"}
Sia $T$ un operatore su uno spazio con prodotto scalare complesso $V$ di dimensione $n$. Esistono basi ortonormali $e_1, \dots, e_n$ e $f_1, \dots, f_n$ di $V$ e numeri $\sigma_1 \ge \dots \ge \sigma_n \ge 0$ tali che
$$ Tv = \sigma_1\langle e_1, v \rangle f_1 + \dots + \sigma_n\langle e_n, v \rangle f_n \quad \text{per ogni } v \text{ in } V . $$
I numeri $\sigma_k$ sono gli autovalori di $\sqrt{T^*T}$, i [[singular-value|valori singolari]] di $T$.
:::

::: proof
Sia $T = UP$ con $P = \sqrt{T^*T}$. Per il @thm:spec-complex, $P$ ha una base ortonormale di autovettori $e_1, \dots, e_n$, con $Pe_k = \sigma_ke_k$ e $\sigma_k \ge 0$ per il @thm:spec-square-root. Ordiniamoli in modo che $\sigma_1 \ge \dots \ge \sigma_n$. Poniamo $f_k = Ue_k$, una base ortonormale perché $U$ è unitario. Allora $v = \sum_k \langle e_k, v \rangle e_k$ e $Tv = UPv = \sum_k \sigma_k\langle e_k, v \rangle f_k$.
:::

In termini di matrici: sia $V$ la matrice che ha per colonne gli $e_k$, sia $W$ quella che ha per colonne gli $f_k$, e sia $\Sigma = \operatorname{diag}(\sigma_1, \dots, \sigma_n)$. Allora $A = W\Sigma V^*$, la forma complessa del @thm:svd. Viceversa, la SVD dà i fattori polari $U = WV^*$ e $P = V\Sigma V^*$. Nell'@ex:spec-polar-shear i valori singolari dello scorrimento sono $\sqrt2 + 1$ e $\sqrt2 - 1$.

## Calcolo del fattore unitario

Higham ha trovato un metodo rapido per calcolare $U$ quando $T$ è invertibile [@higham1986]. Si parte da $X_0 = T$ e si ripete
$$ X_{k+1} = \tfrac12\left(X_k + X_k^{-*}\right) , $$ {#eq:spec-newton}
dove $X^{-*}$ è l'inversa di $X^*$. Per capire perché funziona, scriviamo $T = W\Sigma V^*$. Se $X_k = W\Sigma_kV^*$ con $\Sigma_k$ diagonale e positiva, allora $X_k^{-*} = W\Sigma_k^{-1}V^*$, quindi di nuovo $X_{k+1} = W\Sigma_{k+1}V^*$. Ogni valore singolare segue la regola $s \mapsto \frac12(s + 1/s)$. Questo è il metodo di Newton per l'equazione $s^2 = 1$, e converge a 1 per ogni $s > 0$. Quindi $X_k$ converge a $WV^* = U$. Vicino al limite, il numero di cifre esatte raddoppia a ogni passo.

::: algorithm alg:spec-polar-newton (Iterazione di Newton per la decomposizione polare)
1. ingressi: una matrice invertibile $T$ di dimensione $n \times n$ e una tolleranza $\varepsilon$
2. $X \leftarrow T$
3. ripeti:
4. | $Y \leftarrow \frac12(X + (X^{-1})^*)$
5. | fermati quando $\lVert Y - X \rVert_F \le \varepsilon\lVert Y \rVert_F$
6. | $X \leftarrow Y$
7. $U \leftarrow Y$ e $P \leftarrow U^*T$
8. restituisci $U$ e $P$
:::

Il pacchetto Go `polar` calcola l'inversa di $X$ con l'eliminazione di Gauss-Jordan con pivoting parziale.

```go file=examples/A2/polar/polar.go region=newton
for done := false; !done; {
    if steps == maxSteps {
        return nil, nil, steps, ErrNoConvergence
    }
    y, err := Inverse(x)
    if err != nil {
        return nil, nil, steps, err
    }
    yh := cmat.ConjTranspose(y) // X^{-*}
    next := cmat.Zero(n, n)
    for i := range next {
        for j := range next[i] {
            next[i][j] = (x[i][j] + yh[i][j]) / 2
        }
    }
    done = cmat.Dist(next, x) <= tol*frobenius(next)
    x = next
    steps++
}
```

I test verificano l'@ex:spec-polar-shear, matrici casuali fino all'ordine 20 e l'errore per una matrice singolare. La @fig:spec-newton mostra l'errore a ogni passo.

::: figure fig:spec-newton {fig=a2-spec-newton width=0.95}
L'errore $\lVert X_k - U \rVert_F$ dell'iterazione di Newton (@eq:spec-newton), su scala logaritmica. A colori: lo scorrimento dell'@ex:spec-polar-shear. In nero tratteggiato: una matrice complessa casuale di ordine 6. In grigio: una matrice di ordine 6 con valori singolari da 1 a $10^{-4}$. Il suo primo passo trasforma il valore singolare $10^{-4}$ in circa $10^4/2$, e i passi successivi lo dimezzano soltanto, finché non inizia la fase rapida.
:::

Il rallentamento iniziale della curva grigia ha un rimedio. Higham moltiplica $X_k$ per uno scalare prima di ogni passo, in modo che il suo valore singolare massimo e quello minimo si avvicinino insieme a 1. Con questo riscalamento, il rallentamento iniziale quasi scompare.

::: check chk:spec-polar
Trova la decomposizione polare di $T = \begin{pmatrix} -2 & 0 \\ 0 & 3i \end{pmatrix}$.
:::
