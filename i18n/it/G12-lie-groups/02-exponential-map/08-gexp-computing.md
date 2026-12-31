---
title: Calcolare con le parentesi
source: content/G12-lie-groups/02-exponential-map/08-gexp-computing.md
source_hash: "709700fc"
translator: agent
reviewed_by: ""
---

Il numero di parole nella serie di Dynkin cresce rapidamente con il grado. Una ricorsione sul grado richiede molte meno parentesi.

::: proposition prop:gexp-recursion (Una ricorsione per le parti) {lean="none: the statement uses the parts of the Baker, Campbell and Hausdorff series, which this library has not defined yet"}
Sia $\kappa(z) = \frac{z}{2} \coth \frac{z}{2} = \sum_{p \ge 0} b_{2p} z^{2p} = 1 + \frac{z^2}{12} - \frac{z^4}{720} + \frac{z^6}{30240} - \cdots$. Per $s$ piccolo la curva $Z(s) = (sX) * (sY)$ risolve
$$ Z' = \kappa(\operatorname{ad} Z)(X + Y) + \tfrac{1}{2} [X - Y, Z] , \qquad Z(0) = 0 . $$ {#eq:gexp-ode}
Quindi $Z_1 = X + Y$, e per $n \ge 1$
$$ (n + 1) Z_{n + 1} = \tfrac{1}{2} [X - Y, Z_n] + \sum_{p \ge 1} b_{2p} T_{2p, n} , \qquad T_{j, n} = \sum_{k = 1}^{n} [Z_k, T_{j - 1, n - k}] , $$ {#eq:gexp-recursion}
con $T_{0, 0} = X + Y$ e $T_{0, n} = 0$ per $n \ge 1$. Qui $T_{j, n} = 0$ per $n < j$.
:::

::: proof
Sia $A = \operatorname{ad} Z(s)$ e $g(s) = \exp Z(s)$. Nella dimostrazione del @thm:gexp-bch-integral, $\frac{e^A - 1}{A} Z' = X + e^{s \operatorname{ad} X} Y$. Poiché $e^{-s \operatorname{ad} Y} Y = Y$, l'ultimo termine è $\operatorname{Ad}(g) Y = e^A Y$. Quindi
$$ Z' = \frac{A}{e^A - 1} X + \frac{A}{1 - e^{-A}} Y = \big( \kappa(A) - \tfrac{1}{2} A \big) X + \big( \kappa(A) + \tfrac{1}{2} A \big) Y , $$
che è l'@eq:gexp-ode. Poni $Z = \sum s^n Z_n$. Allora $T_{j, n}$ è il coefficiente di $s^n$ in $(\operatorname{ad} Z)^j (X + Y)$, e il coefficiente di $s^n$ nell'@eq:gexp-ode è l'@eq:gexp-recursion.
:::

::: algorithm alg:gexp-bch (Le parti di $X * Y$ per grado)
In ingresso: la parentesi di $\mathfrak{g}$, gli elementi $X$ e $Y$, un grado $N$.

1. Calcola $b_0, b_2, \dots$ dividendo la serie di $\cosh \frac{z}{2}$ per quella di $\frac{2}{z} \sinh \frac{z}{2}$.
2. Per $n = 1, \dots, N - 1$ calcola $T_{j, n}$ per $1 \le j \le n$, e poi $Z_{n + 1}$ con l'@eq:gexp-recursion.

In uscita: $Z_1, \dots, Z_N$, dopo circa $N^3/6$ parentesi. Per $C(|X| + |Y|) < \ln 2$ l'errore della somma è al più la stima dell'@eq:gexp-remainder.
:::

```go file=examples/G12/bch/bch.go region=parts
// Parts returns Z[1], ..., Z[n], the homogeneous parts of X * Y. T[j][m] is the part of degree m+1 of
// (ad Z)^j (X + Y).
func Parts(br Bracket, x, y Vec, n int) []Vec {
    b, zero := CothCoefficients(n), make(Vec, len(x))
    d, z := Comb(1, x, -1, y), make([]Vec, n+1)
    z[0], z[1] = zero, Comb(1, x, 1, y)
    T := [][]Vec{{z[1]}}
    for m := 1; m < n; m++ {
        T[0] = append(T[0], zero)
        T = append(T, make([]Vec, m))
        next := Comb(0.5, br(d, z[m]), 0, zero)
        for j := 1; j <= m; j++ {
            t := zero
            for k := 1; k <= m-j+1; k++ {
                t = Comb(1, t, 1, br(z[k], T[j-1][m-k]))
            }
            T[j] = append(T[j], t)
            next = Comb(1, next, b[j], t)
        }
        z[m+1] = Comb(1/float64(m+1), next, 0, zero)
    }
    return z
}
```

La parentesi è un argomento della funzione, quindi lo stesso codice funziona sia per il prodotto vettoriale sia per matrici. I test confrontano $Z_2$, $Z_3$ e $Z_4$ con l'@eq:gexp-low per $200$ coppie di matrici casuali. Per due rotazioni di $90^\circ$ gli errori dopo i gradi $3$, $6$ e $12$ sono $0.0599$, $0.0040$ e $0.000020$, benché la somma degli angoli sia ben superiore a $\ln 2$.

::: algorithm alg:gexp-dexp (La derivata di exp e la sua inversa)
In ingresso: la matrice $A$ di $\operatorname{ad} X$ in una base, e un vettore $v$.

1. Scegli il più piccolo $m \ge 0$ per cui $A/2^m$ ha norma per righe al più $\frac{1}{2}$. Somma la serie di $\beta$ e di $e^{-z}$ in $A/2^m$ fino al grado $18$.
2. Raddoppia $m$ volte: $\beta(2B) = \frac{1}{2}(I + e^{-B}) \beta(B)$ e $e^{-2B} = (e^{-B})^2$.
3. Risolvi $\beta(A) x = v$ per eliminazione. Se un pivot è $0$ a meno degli arrotondamenti, segnala che $\exp$ non è un diffeomorfismo locale in $X$.

In uscita: $\beta(A)$, e la velocità $x = X'$ per cui $\exp X(t)$ ha velocità a sinistra $v$.
:::

La formula per $\beta(2B)$ è l'identità $1 - e^{-2z} = (1 + e^{-z})(1 - e^{-z})$. Su $100$ matrici casuali il risultato coincide con un rapporto incrementale di $e^{X(t)}$ a meno di $10^{-8}$.

## Metodi di spezzamento

Siano $A, B \in \mathfrak{g}$. Supponi che $\exp(tA)$ e $\exp(tB)$ abbiano forme chiuse, ma che $\exp(t(A + B))$ non ne abbia. Un metodo di spezzatura prende $n$ passi di lunghezza $h = \frac{1}{n}$ e usa uno dei prodotti
$$ P_h = \exp(hA) \exp(hB) , \qquad S_h = \exp(\tfrac{h}{2} A) \exp(hB) \exp(\tfrac{h}{2} A) $$ {#eq:gexp-splitting}
in ogni passo. Le potenze $P_h^n$ tendono a $\exp(A + B)$. Per matrici questa è la [[lie-product-formula|formula prodotto di Lie]] (@eq:lgp-lie-product). La proposizione seguente lo dimostra per ogni gruppo di Lie e ne dà la velocità.

::: proposition prop:gexp-splitting (L'errore di un metodo di spezzatura) {lean="none: the statement uses the logarithm of a matrix, which Mathlib does not have"}
Per $h = \frac{1}{n}$ e $n \to \infty$,
$$ \log P_h^n = A + B + \tfrac{h}{2} [A, B] + O(h^2) , \qquad \log S_h^n = A + B - \tfrac{h^2}{24} [A, [A, B]] - \tfrac{h^2}{12} [B, [A, B]] + O(h^4) , $$
dove $\log$ è il vettore $n \log P_h$, oppure $n \log S_h$, la cui immagine con $\exp$ è la potenza.
:::

::: proof
Per l'@eq:gexp-low, $\log P_h = h(A + B) + \frac{h^2}{2} [A, B] + O(h^3)$. Poiché $(\exp V)^n = \exp(nV)$, moltiplica per $n = \frac{1}{h}$. Per $S_h$ usa l'@eq:gexp-low due volte, prima per $\frac{h}{2} A$ e $hB$, e poi per il risultato e $\frac{h}{2} A$. I termini di grado $2$ si cancellano, e quelli di grado $3$ danno la formula. Per l'@exr:gexp-symmetric non esiste termine di grado $4$.
:::

Quindi il secondo metodo, che costa quasi lo stesso, ha un errore dell'ordine di $h^2$ al posto di $h$. Prendi le due rotazioni di $90^\circ$ per $\exp A$ e $\exp B$. Dopo $1$, $2$, $4$, $8$ e $16$ passi il primo metodo si discosta dalla rotazione $\exp(A + B)$ di $62.35^\circ$, $29.18^\circ$, $14.34^\circ$, $7.14^\circ$ e $3.57^\circ$. Il secondo si discosta di $18.63^\circ$, $4.38^\circ$, $1.08^\circ$, $0.27^\circ$ e $0.07^\circ$ (@fig:gexp-splitting).

::: figure fig:gexp-splitting {fig=g12-gexp-splitting width=0.85}
L'angolo tra il risultato di un metodo di spezzatura e $\exp(A + B)$, in funzione del numero $n$ di passi, con scale logaritmiche. Le linee pallide hanno pendenze $-1$ e $-2$, che i due errori raggiungono per $n$ grande.
:::

::: check chk:gexp-computing
1. Trova $Z_3$ dall'@eq:gexp-recursion con $n = 2$. Perché $T_{2, 2} = 0$?
2. Quanto vale $\log P_h^n$ se $[A, B] = 0$?
3. Il primo metodo ha errore $3.57^\circ$ per $n = 16$. Quanti passi servono per circa $0.5^\circ$, e quanti ne servono al secondo metodo?
:::
