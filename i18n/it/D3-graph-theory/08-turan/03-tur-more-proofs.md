---
title: Altre due dimostrazioni
source: content/D3-graph-theory/08-turan/03-tur-more-proofs.md
source_hash: "347e6c9e"
translator: agent
reviewed_by: ""
---

Il teorema di Turán dice che un grafo a cui mancano pochi archi ha una clique grande. Passando al complemento, dice che un grafo con pochi archi ha un insieme indipendente grande. Questa sezione dimostra la forma per il complemento con un ordine casuale, e poi dimostra il teorema per la quarta volta con una forma quadratica.

## La stima di Caro-Wei

::: theorem thm:tur-caro-wei (Stima di Caro-Wei)
Ogni grafo $G$ soddisfa
$$ \alpha(G) \ge \sum_{v} \frac{1}{\deg v + 1} . $$
:::

::: lean thm:tur-caro-wei
:::

La somma al secondo membro è la **stima di Caro-Wei** di $G$. Per $K_n$ vale $n \cdot \frac{1}{n} = 1$, e per un grafo senza archi vale $n$: in tutti e due i casi la stima è esatta.

::: proof
Disponi i vertici in un ordine casuale, con tutte le $n!$ disposizioni egualmente probabili. Sia $S$ l'insieme dei vertici che precedono tutti i loro vicini. Se $u$ e $v$ sono adiacenti, uno dei due viene prima, quindi non sono entrambi in $S$. Quindi $S$ è indipendente.

Fissa un vertice $v$. Il vertice $v$ e i suoi $\deg v$ vicini compaiono nell'ordine in una certa successione, e ciascuno di questi $\deg v + 1$ vertici ha la stessa probabilità di essere il primo tra loro. Quindi $v \in S$ con probabilità $1/(\deg v + 1)$. Sia $X_v$ l'indicatrice dell'evento $v \in S$. Per linearità del valore atteso (@thm:linearity-expectation-finite),
$$ \mathbb{E}\,|S| = \sum_v \mathbb{E}\, X_v = \sum_v \frac{1}{\deg v + 1} . $$
Per la @prop:dp-first-moment, qualche ordine dà $|S| \ge \mathbb{E}\,|S|$, e questo $S$ è un insieme indipendente.
:::

La @fig:tur-caro-wei mostra un ordine. La dimostrazione è un algoritmo casuale: la dimensione media del risultato è proprio la stima.

::: figure fig:tur-caro-wei {fig=d3-tur-caro-wei width=0.62}
Un ordine casuale degli otto vertici, indicato dai numeri da 1 a 8. I vertici pieni precedono tutti i loro vicini. Formano un insieme indipendente di dimensione 3, superiore alla stima di Caro-Wei $\frac{137}{60} \approx 2.28$ di questo grafo.
:::

::: algorithm alg:tur-caro-wei (L'ordine casuale di Caro-Wei)
Input: un grafo $G$.

1. scegli un ordine $v_1, \dots, v_n$ dei vertici in modo casuale
2. restituisci l'insieme $S$ dei $v_i$ tali che ogni vicino di $v_i$ sia un $v_j$ con $j > i$
:::

In `examples/D3/extremal` la funzione `CaroWei` riceve l'ordine in ingresso:

```go file=examples/D3/extremal/extremal.go region=carowei
var s []int
for _, v := range order {
    first := true
    for _, w := range g.Neighbors(v) {
        if pos[w] < pos[v] {
            first = false
            break
        }
    }
    if first {
        s = append(s, v)
    }
}
```

Il test esegue la funzione su tutte le $n!$ disposizioni di grafi casuali con $n \le 7$. Ogni risultato è un insieme indipendente, e la media di $|S|$ è esattamente uguale alla stima di Caro-Wei, come dice la dimostrazione.

::: corollary cor:tur-independence (Grado medio)
Un grafo con $n$ vertici e grado medio $d$ ha $\alpha(G) \ge \dfrac{n}{d + 1}$.
:::

::: proof
Per Cauchy-Schwarz applicato ai vettori con componenti $(\deg v + 1)^{-1/2}$ e $(\deg v + 1)^{1/2}$,
$$ n^2 \le \sum_v \frac{1}{\deg v + 1} \cdot \sum_v (\deg v + 1) = \sum_v \frac{1}{\deg v + 1} \cdot n(d + 1) . $$
Dividi per $n(d+1)$ e usa il @thm:tur-caro-wei.
:::

::: lean cor:tur-independence
:::

## Turán da Caro-Wei

Sia $G$ un grafo con $n$ vertici, $m$ archi e senza $K_{r+1}$. Il suo complemento $\overline{G}$ ha $\alpha(\overline{G}) = \omega(G) \le r$. Il grado medio di $\overline{G}$ è $n - 1 - d$, dove $d = 2m/n$ è il grado medio di $G$. Per il @cor:tur-independence,
$$ r \ge \alpha(\overline{G}) \ge \frac{n}{n - d} , $$
quindi $n - d \ge n/r$, e $m = nd/2 \le \left(1 - \frac{1}{r}\right) \frac{n^2}{2}$. Questa è la stima del teorema di Turán quando $r$ divide $n$. Per altri valori di $n$ è un po' più debole di $t_r(n)$, ma deriva da un enunciato valido per tutti i grafi, non solo per quelli senza $K_{r+1}$.

## Il teorema di Motzkin-Straus

La quarta dimostrazione trasforma il grafo in una funzione. Sia $G$ un grafo con vertici $1, \dots, n$ e matrice di adiacenza $A$. Sul simplesso
$$ \Delta = \{ x \in \mathbb{R}^n : x_v \ge 0 \text{ per ogni } v, \ x_1 + \dots + x_n = 1 \} $$
considera la forma quadratica
$$ f(x) = \sum_{uv \in E} x_u x_v = \tfrac{1}{2}\, x^{\mathsf{T}} A x . $$
Pensa a $x$ come a un modo di distribuire un'unità di peso tra i vertici; allora $f(x)$ è il peso che gli archi raccolgono.

::: theorem thm:tur-motzkin-straus (Teorema di Motzkin-Straus) {lean="none: an optimization over the simplex; the proof is long"}
Per ogni grafo $G$ con almeno un vertice,
$$ \max_{x \in \Delta} f(x) = \frac{1}{2}\left(1 - \frac{1}{\omega(G)}\right) . $$
:::

La stima dal basso è facile. Metti il peso $1/\omega$ su ogni vertice di una clique massima $K$ e $0$ sugli altri. Allora $f(x) = \binom{\omega}{2} / \omega^2 = \frac{1}{2}(1 - 1/\omega)$. Per la stima dall'alto si sposta il peso tra due vertici non adiacenti, come la simmetrizzazione sposta gli archi (@exr:tur-motzkin-straus).

Ora sia $G$ un grafo senza $K_{r+1}$, quindi $\omega(G) \le r$. Metti il peso $1/n$ su ogni vertice. Allora $f(x) = m/n^2$, e il teorema dà $m/n^2 \le \frac{1}{2}(1 - 1/r)$. Questo è ancora la stima di Turán $m \le (1 - 1/r)\, n^2/2$. Il Capitolo 10 torna a questa forma con gli autovalori di $A$.

::: check chk:tur-more-proofs
1. Calcola la stima di Caro-Wei della stella $K_{1,n}$ e confrontala con $\alpha(K_{1,n})$.
2. Calcola la stima di Caro-Wei di $T_r(n)$ quando $r$ divide $n$. Quanto vale $\alpha(T_r(n))$?
3. Trova un punto $x \in \Delta$ con $f(x) = \frac{1}{4}$ per il 5-ciclo. Esiste un punto con un valore maggiore?
:::
