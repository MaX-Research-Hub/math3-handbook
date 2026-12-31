---
title: Convergenti
source: content/T1-elementary-number-theory/07-continued-fractions/02-cfr-convergents.md
source_hash: "4ccfe201"
translator: agent
reviewed_by: ""
---

Interrompendo uno sviluppo si ottiene una successione di frazioni che si avvicinano al numero.

::: definition def:cfr-convergent (Convergente)
Sia $x = [a_0; a_1, a_2, \dots]$ uno sviluppo finito o infinito. Per ogni $n$ per cui esiste $a_n$, il numero $c_n = [a_0; a_1, \dots, a_n]$ è l'$n$-esima **convergente** di $x$.
:::

Per $67/29 = [2; 3, 4, 2]$ le convergenti sono $2$, $2 + \frac13 = \frac73$, $[2; 3, 4] = \frac{30}{13}$ e $\frac{67}{29}$. Calcolarle una per una dall'interno verso l'esterno è lento. Una ricorrenza le dà tutte in una sola passata.

::: theorem thm:cfr-recurrence (La ricorrenza delle convergenti)
Siano $a_0, a_1, \dots$ reali con $a_i \geq 1$ per $i \geq 1$. Poni $p_{-2} = 0$, $p_{-1} = 1$, $q_{-2} = 1$, $q_{-1} = 0$ e per $n \geq 0$
$$
p_n = a_n p_{n-1} + p_{n-2}, \qquad q_n = a_n q_{n-1} + q_{n-2} .
$$
Allora per $n \geq 0$ e ogni reale $t \geq 1$,
$$
[a_0; a_1, \dots, a_{n-1}, t] = \frac{t p_{n-1} + p_{n-2}}{t q_{n-1} + q_{n-2}}, \qquad\text{e in particolare}\qquad [a_0; a_1, \dots, a_n] = \frac{p_n}{q_n} .
$$
:::

::: proof
Procediamo per induzione su $n$. Per $n = 0$ il primo membro è $[t] = t$ e il secondo è $(t \cdot 1 + 0)/(t \cdot 0 + 1) = t$. Supponi valida la formula per $n$. Allora
$$
\begin{aligned} [a_0; \dots, a_n, t] &= [a_0; \dots, a_{n-1}, a_n + 1/t] = \frac{(a_n + 1/t) p_{n-1} + p_{n-2}}{(a_n + 1/t) q_{n-1} + q_{n-2}} \\ &= \frac{p_n + p_{n-1}/t}{q_n + q_{n-1}/t} = \frac{t p_n + p_{n-1}}{t q_n + q_{n-1}} . \end{aligned}
$$
Il caso $t = a_n$ dà $c_n = p_n/q_n$.
:::

La tabella per $67/29$ inizia con le due colonne $n = -2, -1$, e ogni nuova colonna è $a_n$ volte l'ultima più quella precedente:

| $n$ | $-2$ | $-1$ | $0$ | $1$ | $2$ | $3$ |
| --- | --- | --- | --- | --- | --- | --- |
| $a_n$ | | | 2 | 3 | 4 | 2 |
| $p_n$ | 0 | 1 | 2 | 7 | 30 | 67 |
| $q_n$ | 1 | 0 | 1 | 3 | 13 | 29 |

Con $a_n$ interi la ricorrenza è un prodotto di matrici. Il passo da $n - 1$ a $n$ moltiplica a destra per una matrice di determinante $-1$:
$$
\begin{pmatrix} p_n & p_{n-1} \\ q_n & q_{n-1} \end{pmatrix} = \begin{pmatrix} p_{n-1} & p_{n-2} \\ q_{n-1} & q_{n-2} \end{pmatrix} \begin{pmatrix} a_n & 1 \\ 1 & 0 \end{pmatrix} = \begin{pmatrix} a_0 & 1 \\ 1 & 0 \end{pmatrix} \cdots \begin{pmatrix} a_n & 1 \\ 1 & 0 \end{pmatrix} .
$$

::: proposition prop:cfr-determinant (L'identità del determinante)
Per $n \geq -1$, $p_n q_{n-1} - p_{n-1} q_n = (-1)^{n-1}$. Per $n \geq 0$, $p_n q_{n-2} - p_{n-2} q_n = (-1)^n a_n$. Se gli $a_n$ sono interi, allora $\gcd(p_n, q_n) = 1$, quindi ogni convergente $p_n/q_n$ è ridotta ai minimi termini, e
$$
\frac{p_n}{q_n} - \frac{p_{n-1}}{q_{n-1}} = \frac{(-1)^{n-1}}{q_n q_{n-1}} \qquad (n \geq 1) .
$$
:::

::: proof
Per $n = -1$, $p_{-1} q_{-2} - p_{-2} q_{-1} = 1 = (-1)^{-2}$. La ricorrenza dà $p_n q_{n-1} - p_{n-1} q_n = (a_n p_{n-1} + p_{n-2}) q_{n-1} - p_{n-1}(a_n q_{n-1} + q_{n-2}) = -(p_{n-1} q_{n-2} - p_{n-2} q_{n-1})$, quindi il segno si inverte a ogni passo. La stessa sostituzione dà $p_n q_{n-2} - p_{n-2} q_n = a_n (p_{n-1} q_{n-2} - p_{n-2} q_{n-1}) = (-1)^n a_n$. Un divisore comune di $p_n$ e $q_n$ divide $\pm 1$. Dividendo la prima identità per $q_n q_{n-1}$ si ottiene l'ultima affermazione.
:::

Per $67/29$ l'identità con $n = 3$ dice $67 \cdot 13 - 30 \cdot 29 = 1$. Questa è l'identità di Bézout per 67 e 29, letta direttamente dalla tabella senza percorrere all'indietro l'algoritmo di Euclide. Quindi $x = 13$, $y = 30$ risolve $67x - 29y = 1$. Poi $x = 13c$, $y = 30c$ risolve $67x - 29y = c$. Se $(x, y)$ è un'altra soluzione, allora $67(x - 13c) = 29(y - 30c)$, quindi $29 \mid x - 13c$ per il lemma di Euclide. Le soluzioni sono quindi $x = 13c + 29t$, $y = 30c + 67t$ con $t \in \mathbb{Z}$.

In generale, se $a/b = [a_0; \dots, a_n]$ è ridotta ai minimi termini, con $b > 0$, allora $p_n = a$, $q_n = b$, e $a q_{n-1} - b p_{n-1} = (-1)^{n-1}$. Le convergenti richiedono presto interi grandi, poiché i $q_n$ crescono almeno tanto rapidamente quanto i numeri di Fibonacci. Il codice Go usa `math/big`.

```go file=examples/T1/contfrac/contfrac.go region=convergents
// Convergents returns the numerators p_n and the denominators q_n of the
// convergents of [a_0; a_1, ...], from p_{-1} = 1, q_{-1} = 0, p_0 = a_0 and
// q_0 = 1 by p_n = a_n p_{n-1} + p_{n-2} and q_n = a_n q_{n-1} + q_{n-2}.
func Convergents(a []*big.Int) (p, q []*big.Int) {
    p0, q0 := big.NewInt(1), big.NewInt(0)
    p1, q1 := new(big.Int).Set(a[0]), big.NewInt(1)
    p, q = []*big.Int{p1}, []*big.Int{q1}
    for _, an := range a[1:] {
        p2 := new(big.Int).Add(new(big.Int).Mul(an, p1), p0)
        q2 := new(big.Int).Add(new(big.Int).Mul(an, q1), q0)
        p0, q0, p1, q1 = p1, q1, p2, q2
        p, q = append(p, p2), append(q, q2)
    }
    return p, q
}
```

::: check chk:cfr-convergents
1. Calcola le convergenti di $[2; 3, 1, 4]$ con la tabella, e verifica l'identità del determinante per $n = 3$.
2. Usa il risultato per risolvere $43x - 19y = 1$.
3. Perché è $q_n \geq q_{n-1}$ per $n \geq 1$, e $q_n > q_{n-1}$ per $n \geq 2$?
:::
