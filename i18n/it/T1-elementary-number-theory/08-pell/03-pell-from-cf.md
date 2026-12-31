---
title: Soluzioni dalle frazioni continue
source: content/T1-elementary-number-theory/08-pell/03-pell-from-cf.md
source_hash: "7293abeb"
translator: agent
reviewed_by: ""
---

Per ogni soluzione positiva, $x/y$ è una buona approssimazione di $\sqrt d$. Questa sezione mostra che le soluzioni sono esattamente alcune convergenti di $\sqrt d$, e che una soluzione esiste sempre.

## Ogni soluzione è una convergente

::: lemma lem:pell-convergent (Le soluzioni sono convergenti)
Se $x, y \geq 1$ e $x^2 - d y^2 = \pm 1$, allora $x/y$ è una convergente $p_n/q_n$ di $\sqrt d$, con $x = p_n$ e $y = q_n$.
:::

::: proof
Poiché $d \geq 2$ e $y \geq 1$, si ha $x^2 \geq d y^2 - 1 \geq y^2$, quindi $x \geq y$. Allora $x + y\sqrt d \geq y(1 + \sqrt 2) > 2y$, e
$$
\left| \frac{x}{y} - \sqrt d \right| = \frac{1}{y(x + y\sqrt d)} < \frac{1}{2y^2} .
$$
Per il criterio di Legendre (@thm:cfr-legendre-criterion), $x/y$ è una convergente. Ogni divisore comune di $x$ e $y$ divide $x^2 - d y^2 = \pm 1$, quindi $x/y$ è ridotta ai minimi termini, come $p_n/q_n$. Tutti e due i denominatori sono positivi, quindi $x = p_n$ e $y = q_n$.
:::

## Quali convergenti sono soluzioni

Sviluppa $\sqrt d$ con la ricorrenza tra interi della @prop:cfr-sqrt-algorithm, partendo da $P_0 = 0$ e $Q_0 = 1$. I quozienti completi sono $x_n = (P_n + \sqrt d)/Q_n$, e il periodo ha lunghezza $k$. Il valore di $p_n^2 - d q_n^2$ si legge dalla tabella.

::: lemma lem:pell-norm-q (Le norme delle convergenti)
Per ogni $n \geq 0$, $p_n^2 - d q_n^2 = (-1)^{n+1} Q_{n+1}$.
:::

::: proof
Per il @thm:cfr-recurrence, $\sqrt d = (x_{n+1} p_n + p_{n-1})/(x_{n+1} q_n + q_{n-1})$. Scrivi $P = P_{n+1}$ e $Q = Q_{n+1}$, poni $x_{n+1} = (P + \sqrt d)/Q$, ed elimina i denominatori:
$$
d q_n + (P q_n + Q q_{n-1}) \sqrt d = (P p_n + Q p_{n-1}) + p_n \sqrt d .
$$
Poiché $\sqrt d$ è irrazionale, $d q_n = P p_n + Q p_{n-1}$ e $p_n = P q_n + Q q_{n-1}$. Quindi
$$
p_n^2 - d q_n^2 = p_n (P q_n + Q q_{n-1}) - q_n (P p_n + Q p_{n-1}) = Q (p_n q_{n-1} - p_{n-1} q_n) ,
$$
e $p_n q_{n-1} - p_{n-1} q_n = (-1)^{n-1}$ per la @prop:cfr-determinant.
:::

::: lemma lem:pell-q-one (Quando $Q_j = 1$)
Per $j \geq 1$ si ha $Q_j > 0$, e $Q_j = 1$ esattamente quando $k$ divide $j$.
:::

::: proof
Per la @sec:cfr-periodic, $x_1 = 1/(\sqrt d - a_0)$ ha uno sviluppo puramente periodico. Lo stesso vale per ogni $x_j$ successivo, e per la @prop:cfr-galois ogni $x_j$ con $j \geq 1$ è ridotto. Un $x_j$ ridotto soddisfa $x_j - x_j' = 2\sqrt d/Q_j > 0$, quindi $Q_j > 0$. Se $Q_j = 1$, allora $-1 < x_j' = P_j - \sqrt d < 0$ impone $P_j = a_0$, quindi $x_j = a_0 + \sqrt d = 2a_0 + (x_0 - a_0)$. Allora $x_j$ e $x_0$ hanno gli stessi quozienti parziali dopo il primo, quindi $a_{j+i} = a_i$ per ogni $i \geq 1$, e $k$ divide $j$. Viceversa $x_k = a_0 + \sqrt d$ per la @sec:cfr-periodic, quindi $Q_k = 1$, e per periodicità lo stesso vale a ogni multiplo di $k$.
:::

Per $d = 61$ la tabella della @prop:cfr-sqrt-algorithm ha i denominatori
$$
Q_0, Q_1, \dots, Q_{11} = 1, 12, 3, 4, 9, 5, 5, 9, 4, 3, 12, 1 ,
$$
e le convergenti danno $p_n^2 - 61 q_n^2 = -12, 3, -4, 9, -5, 5, -9, 4, -3, 12, -1$ per $n = 0, \dots, 10$. La coppia $(p_{10}, q_{10}) = (29718, 3805)$ risolve $x^2 - 61 y^2 = -1$.

::: theorem thm:pell-from-cf (Soluzioni dal periodo)
Sia $k$ la lunghezza del periodo di $\sqrt d$. Le soluzioni positive di $x^2 - d y^2 = \pm 1$ sono esattamente le coppie $(p_{jk-1}, q_{jk-1})$ per $j = 1, 2, 3, \dots$, e
$$
p_{jk-1}^2 - d q_{jk-1}^2 = (-1)^{jk} .
$$
:::

::: proof
Per il @lem:pell-convergent ogni soluzione positiva è una coppia $(p_n, q_n)$. Per il @lem:pell-norm-q, $p_n^2 - d q_n^2 = \pm 1$ significa $Q_{n+1} = 1$, poiché $Q_{n+1} > 0$. Per il @lem:pell-q-one ciò accade esattamente quando $n + 1 = jk$, e allora il segno è $(-1)^{n+1} = (-1)^{jk}$.
:::

::: theorem thm:pell-existence (Lagrange)
L'equazione di Pell $x^2 - d y^2 = 1$ ha una soluzione positiva per ogni $d$ positivo che non è un quadrato.
:::

::: proof
Prendi $j = 2$ nel @thm:pell-from-cf: allora $(-1)^{2k} = 1$, quindi $(p_{2k-1}, q_{2k-1})$ risolve l'equazione.
:::

Se $k$ è pari, il primo periodo dà già $p_{k-1}^2 - d q_{k-1}^2 = 1$. Se $k$ è dispari, la fine del primo periodo dà $-1$ e la fine del secondo dà $+1$. Per $d = 61$, con $k = 11$, la convergente $p_{21}/q_{21}$ è $1766319049/226153980$. La @fig:pell-sizes mostra il numero di cifre della soluzione minima per $d \leq 200$.

::: figure fig:pell-sizes {fig=t1-pell-sizes width=0.95}
Il numero di cifre di $x_1$, la soluzione positiva minima di $x^2 - d y^2 = 1$, per i $d \leq 200$ non quadrati. I record sono $d = 61$ con 10 cifre, $d = 109$ con 15 cifre e $d = 181$ con 19 cifre.
:::

::: algorithm alg:pell-fundamental (La soluzione minima dalla frazione continua)
1. dato $d > 0$, non un quadrato
2. calcola $a_0$ e il periodo $a_1, \dots, a_k$ di $\sqrt d$ con la @prop:cfr-sqrt-algorithm
3. se $k$ è dispari, ripeti il periodo una volta, così che abbia $2k$ termini
4. esegui la ricorrenza del @thm:cfr-recurrence fino al penultimo termine
5. restituisci l'ultima convergente $(p, q)$
:::

La funzione Go `Fundamental` usa il pacchetto `contfrac` del Capitolo 7 e gli interi grandi:

```go file=examples/T1/pell/pell.go region=fundamental
// Fundamental returns the fundamental solution (x, y) of x^2 - d y^2 = 1 for
// d > 0 not a square. With k the length of the period of the square root of
// d, it is the convergent p_{k-1}/q_{k-1} if k is even and p_{2k-1}/q_{2k-1}
// if k is odd.
func Fundamental(d int64) (x, y *big.Int) {
    a0, period := contfrac.Sqrt(d)
    k := len(period)
    a := []int64{a0}
    a = append(a, period...)
    if k%2 == 1 {
        a = append(a, period...)
    }
    p, q := contfrac.Convergents(contfrac.Ints(a[:len(a)-1]))
    return p[len(p)-1], q[len(q)-1]
}
```

I test verificano per ogni $d \leq 2000$ che il risultato risolva l'equazione, e controllano i valori per $d = 61$ e $d = 109$.

::: check chk:pell-from-cf
1. Usa $\sqrt 7 = [2; \overline{1, 1, 1, 4}]$ per trovare la soluzione positiva minima di $x^2 - 7y^2 = 1$.
2. Per $d = 13$ il periodo ha lunghezza 5. Quali convergenti risolvono $x^2 - 13y^2 = -1$ e quali risolvono $x^2 - 13 y^2 = 1$?
3. Perché $x^2 - d y^2 = 2$ non si può trattare allo stesso modo con il @lem:pell-convergent?
:::
