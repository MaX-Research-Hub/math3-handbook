---
title: Regole interpolatorie
source: content/C1-numerical-analysis/06-quadrature/02-qdr-interpolatory.md
source_hash: "5073933e"
translator: agent
reviewed_by: ""
---

N1 trovò le regole dei trapezi e di Simpson integrando una retta e una parabola che passano per valori di $f$. L'idea si estende a un numero qualsiasi di punti: sostituisci $f$ con il suo polinomio interpolatore e integra esattamente quest'ultimo.

## Regole di quadratura e loro grado

Sia $I(f) = \int_a^b f(x) \, dx$. Una regola di quadratura con $n$ nodi è una formula
$$ Q_n(f) = \sum_{j = 1}^{n} w_j \, f(x_j) $$ {#eq:qdr-rule}
con nodi distinti $x_j \in [a, b]$ e pesi reali $w_j$. Il suo errore è $E(f) = I(f) - Q_n(f)$. Sia $I$ sia $Q_n$ sono lineari in $f$, quindi $E$ è lineare.

::: definition def:qdr-degree-exactness (Grado di esattezza)
Una regola $Q_n$ è esatta per $f$ se $Q_n(f) = I(f)$. Il **grado di esattezza** di $Q_n$ è il più grande $d$ tale che $Q_n$ sia esatta per ogni polinomio di grado al più $d$.
:::

::: lean def:qdr-degree-exactness
:::

Per linearità, il grado è almeno $d$ se e solo se $Q_n$ è esatta per $1, x, \dots, x^{d}$. La regola dei trapezi $\frac{b - a}{2}(f(a) + f(b))$ è esatta per $1$ e $x$ ma non per $x^{2}$, quindi il suo grado è 1. La regola di Simpson ha grado 3, come N1 ha mostrato (@eq:num-simpson-panel). Un caso contrario: la regola $f(0) + f(1)$ su $[0, 1]$ dà $2$ per $f = 1$, quindi non è esatta nemmeno per le costanti e non ha un grado di esattezza.

Assegnati i nodi, i pesi che rendono il grado il più grande possibile si ricavano dall'interpolazione. Sia $\ell_j$ la base lagrangiana dei nodi, con $\ell_j(x_i) = \delta_{ij}$, e sia $p = \sum_j f(x_j) \ell_j$ l'interpolante di grado al più $n - 1$. Allora
$$ \int_a^b p(x) \, dx = \sum_{j = 1}^{n} f(x_j) \int_a^b \ell_j(x) \, dx . $$
La regola con pesi $w_j = \int_a^b \ell_j$ è la regola interpolatoria dei nodi.

::: proposition prop:qdr-interpolatory (Regole interpolatorie)
Una regola con $n$ nodi distinti ha grado di esattezza almeno $n - 1$ se e solo se i suoi pesi sono $w_j = \int_a^b \ell_j(x) \, dx$.
:::

::: proof
Se il grado è almeno $n - 1$, applica la regola a $\ell_j$, che ha grado $n - 1$: $\int_a^b \ell_j = Q_n(\ell_j) = \sum_i w_i \ell_j(x_i) = w_j$. Viceversa, sia $w_j = \int \ell_j$ e sia $q$ un polinomio di grado al più $n - 1$. Allora $q = \sum_j q(x_j) \ell_j$, poiché entrambi i membri interpolano $q$ negli $n$ nodi, quindi $Q_n(q) = \sum_j q(x_j) \int \ell_j = \int q$.
:::

::: lean prop:qdr-interpolatory
:::

L'errore di una regola interpolatoria segue dall'errore di interpolazione, il @thm:itp-error: se $f \in C^{n}[a, b]$ e $\lvert f^{(n)} \rvert \le M_n$, allora
$$ \lvert E(f) \rvert = \Bigl\lvert \int_a^b (f - p) \Bigr\rvert \le \frac{M_n}{n!} \int_a^b \lvert \ell(x) \rvert \, dx , $$ {#eq:qdr-interpolatory-error}
con il polinomio nodale $\ell(x) = \prod_j (x - x_j)$ della @def:itp-node-polynomial. La @sec:qdr-peano fornisce costanti migliori.

## Formule di Newton-Cotes

::: definition def:qdr-newton-cotes (Formule di Newton-Cotes)
Sia $n \ge 1$ e $h = (b - a)/n$. La **formula di Newton-Cotes** chiusa con $n + 1$ nodi è la regola interpolatoria con i nodi equispaziati $a + jh$, $j = 0, \dots, n$. La formula di Newton-Cotes aperta con $n - 1$ nodi è la regola interpolatoria con i nodi interni $a + jh$, $j = 1, \dots, n - 1$.
:::

::: lean def:qdr-newton-cotes
:::

La sostituzione $x = a + th$ mostra che i pesi chiusi sono $h \alpha_j$ con numeri $\alpha_j$ che dipendono solo da $n$. Risolvono le equazioni dei momenti $\sum_{j = 0}^{n} \alpha_j \, j^{k} = n^{k + 1}/(k + 1)$ per $k = 0, \dots, n$. La funzione Go imposta queste equazioni in aritmetica esatta con i razionali usando `math/big` e le risolve per eliminazione, quindi i pesi risultano come frazioni:

```go file=examples/C1/quad/quad.go region=newton-cotes
m := n + 1
A := make([][]*big.Rat, m) // the rows k = 0, ..., n of the system, with the right side in column m
for k := range A {
    A[k] = make([]*big.Rat, m+1)
    for j := 0; j < m; j++ {
        A[k][j] = new(big.Rat).SetInt(new(big.Int).Exp(big.NewInt(int64(j)), big.NewInt(int64(k)), nil))
    }
    nk := new(big.Int).Exp(big.NewInt(int64(n)), big.NewInt(int64(k+1)), nil)
    A[k][m] = new(big.Rat).SetFrac(nk, big.NewInt(int64(k+1)))
}
```

Le prime regole sono:

| $n$ | $\alpha_0, \dots, \alpha_n$ | nome | grado |
| --- | --- | --- | --- |
| 1 | $\frac{1}{2}, \frac{1}{2}$ | trapezi | 1 |
| 2 | $\frac{1}{3}, \frac{4}{3}, \frac{1}{3}$ | Simpson | 3 |
| 3 | $\frac{3}{8}, \frac{9}{8}, \frac{9}{8}, \frac{3}{8}$ | Simpson $\frac{3}{8}$ | 3 |
| 4 | $\frac{14}{45}, \frac{64}{45}, \frac{8}{15}, \frac{64}{45}, \frac{14}{45}$ | Boole | 5 |

Il grado è $n$ per $n$ dispari e $n + 1$ per $n$ pari. La regola è simmetrica rispetto al punto medio $c$ di $[a, b]$, quindi per $n$ pari dà 0 per la funzione dispari $(x - c)^{n + 1}$, come fa l'integrale. La regola di Simpson con tre nodi ha lo stesso grado della regola $\frac{3}{8}$ con quattro, quindi si usano le regole pari. La regola aperta più semplice è la regola del punto medio $(b - a) f(\frac{a + b}{2})$, con $n = 2$.

## Pesi negativi

La @fig:qdr-newton-cotes-weights mostra i pesi per $n = 2, \dots, 12$. Fino a $n = 7$ sono positivi. Per $n = 8$ tre pesi sono negativi, $\alpha_2 = \alpha_6 = -\frac{3712}{14175}$ e $\alpha_4 = -\frac{3632}{2835}$, e da $n = 10$ in poi i pesi hanno segni alterni e crescono.

::: figure fig:qdr-newton-cotes-weights {fig=c1-qdr-newton-cotes-weights width=0.95}
Pesi $\alpha_j/n$ delle regole chiuse di Newton-Cotes su $[0, 1]$ per $n = 2$ fino a $12$, disegnate come barre nei nodi $j/n$; in ogni riga sommano a 1. I pesi negativi sono in colore. Compaiono per la prima volta per $n = 8$, e per $n = 12$ i pesi maggiori sono circa $\pm 1.4$, per cui la somma dei loro valori assoluti è $7.5$.
:::

Perché i pesi negativi sono dannosi? Se ogni valore $f(x_j)$ ha un errore $\varepsilon_j$ con $\lvert \varepsilon_j \rvert \le \varepsilon$, di arrotondamento o di misura, la regola varia di $\sum_j w_j \varepsilon_j$, che può essere grande fino a $\varepsilon \sum_j \lvert w_j \rvert$. Per pesi positivi $\sum_j \lvert w_j \rvert = \sum_j w_j = b - a$, il valore più piccolo possibile. Per $n = 12$ il fattore è $7.5 (b - a)$ e cresce esponenzialmente con $n$ [@davis1984]. La stessa somma compare nell'errore per una $f$ regolare: se $q$ è un polinomio qualsiasi di grado al più $d$, il grado della regola, allora
$$ \lvert E(f) \rvert = \lvert E(f - q) \rvert \le \Bigl( b - a + \sum_j \lvert w_j \rvert \Bigr) \max_{[a, b]} \lvert f - q \rvert . $$ {#eq:qdr-lebesgue-bound}
Con pesi grandi, una buona approssimazione polinomiale non garantisce un errore piccolo. Per la funzione di Runge $1/(1 + 25 x^{2})$ su $[-1, 1]$, le differenze $Q - I$ delle regole di Newton-Cotes chiuse per $n = 2, 4, 8, 12, 16, 20$ sono $0.81$, $-0.075$, $-0.25$, $-0.61$, $-1.8$ e $-5.9$. Le regole divergono, come fanno gli interpolanti equispaziati del Capitolo 3.

Il rimedio è tenere basso il grado e usare molti pannelli. Le regole composte di N1, la regola dei trapezi $T_n$ e la regola di Simpson $S_n$, applicano una regola di grado fisso su ciascuno di $n$ piccoli pannelli. I loro pesi sono positivi e i loro errori decrescono come $h^{2}$ e $h^{4}$. La @sec:qdr-euler-maclaurin mostra come alzare l'ordine della regola dei trapezi senza nuovi pesi. La @sec:qdr-gauss mostra come alzare il grado di una singola regola mantenendo tutti i pesi positivi, spostando i nodi.

::: pitfall pit:qdr-high-order-newton-cotes
Una tabella dei pesi di Newton-Cotes per $n = 10$ sembra un progresso rispetto alla regola di Simpson, dato che il suo grado è 11. In pratica la regola amplifica gli errori di arrotondamento e dei dati, e per funzioni come quella di Runge non converge. Usa regole composte di basso grado, oppure le regole di Gauss o di Clenshaw-Curtis, i cui pesi sono tutti positivi.
:::

::: check chk:qdr-interpolatory
1. Usa le equazioni dei momenti per trovare i pesi $\alpha_0, \alpha_1, \alpha_2, \alpha_3$ della regola chiusa con $n = 3$.
2. Dimostra che $\sum_j w_j = b - a$ per ogni regola di grado almeno 0.
3. I valori di $f$ portano errori al più $10^{-10}$. Stima l'errore che ne risulta per la regola chiusa con $n = 12$ su $[0, 1]$, e per la regola di Simpson.
:::
