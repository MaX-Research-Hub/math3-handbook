---
title: Calcolare le fibre sugli interi
source: content/G13-schemes/04-fibre-products/09-fpr-computing.md
source_hash: "84b0fb43"
translator: agent
reviewed_by: ""
---

## La forma di una fibra

Sia $f \in \mathbb{Z}[x]$ e $X = \operatorname{Spec}\mathbb{Z}[x]/(f)$. La fibra sopra $p$ è $\operatorname{Spec}\mathbb{F}_p[x]/(\bar f)$, con $\bar f$ la riduzione di $f$ modulo $p$. Nella @sec:aff-fibres abbiamo trovato i suoi punti dai fattori irriducibili di $\bar f$. Spesso ci serve solo la forma della fibra: quanti punti hanno campo residuo $\mathbb{F}_{p^d}$ e molteplicità $e$? I punti con valori in $\mathbb{F}_{p^d}$ rispondono a questa domanda senza una fattorizzazione. Gli elementi di $\mathbb{F}_{p^d}$ sono le radici di $x^{p^d} - x$, che non ha radici multiple. Quindi $\gcd(\bar f, x^{p^d} - x)$ è il prodotto dei fattori monici irriducibili distinti di $\bar f$ il cui grado divide $d$.

::: algorithm alg:fpr-fibre (La forma di una fibra)
*Input:* $f \in \mathbb{Z}[x]$ e un numero primo $p$ con $\bar f \ne 0$. *Output:* per ogni $d$ e $e$ il numero $n_{d, e}$ dei punti di $\operatorname{Spec}\mathbb{F}_p[x]/(\bar f)$ con campo residuo $\mathbb{F}_{p^d}$ e molteplicità $e$.

1. Poni $g = \bar f$ e $d = 1$.
2. Se $g$ è costante, fermati. Calcola $x^{p^d}$ modulo $g$ e $h = \gcd(g, x^{p^d} - x)$.
3. Per $e = 1, 2, \dots$, finché $h$ non è costante: sostituisci $g$ con $g/h$, poni $h' = \gcd(g, h)$ e $n_{d, e} = (\deg h - \deg h')/d$, e sostituisci $h$ con $h'$.
4. Aggiungi $1$ a $d$ e torna al passo 2.
:::

*Perché è corretto.* Quando inizia il passo 2, $g$ non ha fattori di grado inferiore a $d$. Quindi $h$ è il prodotto dei fattori distinti di grado $d$. Nel passo 3, dopo $e$ divisioni, $h'$ è il prodotto di quelli che compaiono più di $e$ volte. Quindi $\deg h - \deg h'$ è $d$ volte il numero di quelli che compaiono esattamente $e$ volte. Alla fine del passo 3 tutti i fattori di grado $d$ sono stati rimossi da $g$. Il numero di divisioni è al più $\deg f$ per ogni $d$, e $x^{p^d}$ richiede circa $\log p$ moltiplicazioni modulo $g$ a partire da $x^{p^{d-1}}$.

```go file=examples/G13/fibres/fibres.go region=fibre
g := R.Reduce(f)
x := []int{0, 1}
minusX, frob := []int{0, -1}, x
for d := 1; deg(g) > 0; d++ {
    frob = powMod(R, frob, p, g) // x^(p^d) modulo g
    h := gcd(R, g, R.Add(frob, minusX))
    for e := 1; deg(h) > 0; e++ { // h: the factors of degree d that occur e times or more
        g, _ = R.DivMod(g, h)
        next := gcd(R, g, h)
        if n := (deg(h) - deg(next)) / d; n > 0 {
            out = append(out, Points{Deg: d, Mult: e, N: n})
        }
        h = next
    }
}
```

## Una cubica sopra tutti i primi

Sia $f = x^3 - x - 1$. Il programma dà le fibre nella @fig:fpr-cubic-fibres.

| $p$ | $x^3 - x - 1$ modulo $p$ | la fibra |
| --- | --- | --- |
| $2$ | irriducibile | un punto con campo residuo $\mathbb{F}_8$ |
| $5$ | $(x - 2)(x^2 + 2x + 3)$ | un punto con $\mathbb{F}_5$, un punto con $\mathbb{F}_{25}$ |
| $23$ | $(x - 3)(x - 10)^2$ | due punti con $\mathbb{F}_{23}$, uno dei quali doppio |
| $59$ | $(x - 4)(x - 13)(x - 42)$ | tre punti con $\mathbb{F}_{59}$ |

::: figure fig:fpr-cubic-fibres {fig=g13-fpr-cubic-fibres width=1.0}
Lo schema $\operatorname{Spec}\mathbb{Z}[x]/(x^3 - x - 1)$ sopra i numeri primi fino a $59$. Un disco è un punto con campo residuo $\mathbb{F}_p$. Un anello con un numero è un punto con campo residuo di quel grado. Sopra $23$ c'è un punto doppio.
:::

In tutte le fibre la somma di grado per molteplicità è $3$. Per una vista geometrica estendiamo la fibra a $\overline{\mathbb{F}}_p$. Allora i gradi residui scompaiono. La fibra geometrica ha tre punti per $p \ne 23$, e non è ridotta per $p = 23$. Una radice doppia di $\bar f$ esiste esattamente quando $p$ divide il discriminante di $f$, che è $4 - 27 = -23$. Il campo $\mathbb{F}_p$ è perfetto, quindi per la @prop:fpr-perfect la fibra è ridotta esattamente quando la fibra geometrica è ridotta. Quindi $23$ è l'unico primo con una fibra non ridotta.

Quale delle tre forme appare sopra un primo $p$? Si può dimostrare che nessuna condizione di congruenza su $p$ risponde a questa domanda; il motivo è che il gruppo di Galois $S_3$ non è abeliano. Qui non lo usiamo. Nell'@exr:fpr-frequencies conti le forme.

## Contare i punti con valori in un anello finito

Per la circonferenza abbiamo chiesto le soluzioni modulo $m$. Questa è una questione su $C(\mathbb{Z}/m)$, non su una fibra. Provare tutte le coppie $(x, y)$ richiede $m^2$ passi. È meglio ordinare per il valore di $x^2$.

::: algorithm alg:fpr-count (Soluzioni di una somma di due quadrati)
*Input:* $m \ge 1$. *Output:* il numero delle coppie $(x, y)$ in $\mathbb{Z}/m$ con $x^2 + y^2 = 1$.

1. Per ogni $s \in \mathbb{Z}/m$ sia $r_s$ il numero degli $x$ con $x^2 = s$. Una passata su tutti gli $x$ dà tutti i valori $r_s$.
2. Restituisci $\sum_s r_s\,r_{1 - s}$.
:::

*Perché è corretto.* Lo schema $C$ è un prodotto fibrato: le coppie di due punti di $\mathbb{A}^1_{\mathbb{Z}}$ per cui $x^2$ e $1 - y^2$ sono uguali. Quindi $C(\mathbb{Z}/m)$ è il prodotto fibrato di due copie dell'insieme $\mathbb{Z}/m$ sopra $\mathbb{Z}/m$ (@eq:fpr-functor), e lo contiamo fibra per fibra. L'algoritmo richiede $2m$ passi.

```go file=examples/G13/fibres/fibres.go region=count
roots := make([]int, m) // roots[s] is the number of x in Z/m with x^2 = s
for x := range m {
    roots[x*x%m]++
}
n := 0
for s := range m {
    n += roots[s] * roots[(1-s+m)%m]
}
return n
```

I numeri sono quelli della tabella nella @sec:fpr-opening. Sia $N(m)$ il numero delle soluzioni modulo $m$. Per il teorema cinese dei resti, $N(mn) = N(m)N(n)$ quando $m$ e $n$ non hanno un fattore comune. Per esempio, $N(12) = N(4)N(3) = 8 \cdot 4 = 32$. Il programma dà anche $N(2^k) = 2^{k + 1}$ per $2 \le k \le 11$.

::: check chk:fpr-computing
1. Applica a mano l'@alg:fpr-fibre a $f = x^4 + 2x^2 + 1$ e $p = 3$.
2. Trova la fibra di $\operatorname{Spec}\mathbb{Z}[x]/(2x - 1)$ sopra $2$ e sopra $3$.
3. Quanti punti con valori in $\mathbb{F}_{125}$ ha la fibra di $\operatorname{Spec}\mathbb{Z}[x]/(x^3 - x - 1)$ sopra $5$? Quanti ne ha con valori in $\mathbb{F}_{25}$?
4. Trova $N(1000)$ dagli enunciati sopra e da $N(5^k) = 5^{k - 1}N(5)$.
:::
