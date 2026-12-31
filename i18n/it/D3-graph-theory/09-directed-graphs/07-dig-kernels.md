---
title: Nuclei e seminuclei
source: content/D3-graph-theory/09-directed-graphs/07-dig-kernels.md
source_hash: "d1da09d3"
translator: agent
reviewed_by: ""
---

Nel Capitolo 7 abbiamo usato i nuclei per colorare grafi con liste. Ricorda (@def:lcol-kernel) che un nucleo di un grafo orientato $D$ è un insieme indipendente $K$ tale che ogni vertice esterno a $K$ ha un arco verso $K$. Non ogni grafo orientato ne ha uno: il ciclo orientato di lunghezza 3 non ne ha nessuno. Questa sezione trova i nuclei nei grafi orientati aciclici e dimostra che una forma più debole di nucleo esiste sempre.

## Nuclei dei grafi aciclici

Un insieme $K$ è un nucleo esattamente quando ogni vertice $v$ soddisfa la regola
$$ v \in K \iff \text{nessun arco va da } v \text{ a } K . $$ {#eq:dig-kernel-rule}
Infatti la prima implicazione dice che $K$ è indipendente, e quella inversa dice che ogni vertice esterno a $K$ ha un arco verso $K$.

::: proposition prop:dig-acyclic-kernel (I grafi orientati aciclici ne hanno uno solo) {lean="none: the Digraph library of Mathlib has no kernels and no cycles"}
Ogni grafo orientato aciclico ha esattamente un nucleo.
:::

::: proof
Prendi un ordine topologico $v_1, \dots, v_n$ per il @thm:dig-topological-order, così ogni arco uscente da $v_i$ termina in un vertice successivo. Decidi nell'ordine $v_n, v_{n-1}, \dots, v_1$ con l'@eq:dig-kernel-rule. Quando si arriva a $v_i$, tutte le teste degli archi uscenti da $v_i$ sono già stati decisi, quindi la regola stabilisce se $v_i \in K$. L'insieme costruito in questo modo soddisfa la regola in ogni vertice, quindi è un nucleo. Ogni nucleo soddisfa la regola, quindi è costruito nello stesso modo, e il nucleo è unico.
:::

In particolare ogni pozzo appartiene al nucleo. La funzione `AcyclicKernel` in `examples/D3/digraph` segue la dimostrazione. M. Richardson estese l'esistenza a una classe molto più ampia nel 1953 [@richardson1953]. Enunciamo il suo teorema senza dimostrazione. L'@exr:dig-richardson-strong dimostra il caso di un grafo forte.

::: theorem thm:dig-richardson (Teorema di Richardson) {lean="none: Richardson's theorem is not in Mathlib; the proof is long"}
Ogni grafo orientato privo di cicli orientati di lunghezza dispari ha un nucleo.
:::

Il ciclo orientato di lunghezza 3 mostra che i cicli dispari devono essere esclusi. In un torneo un nucleo è un solo vertice, battuto da tutti gli altri, quindi la maggior parte dei tornei non ha nucleo.

## Seminuclei

Un nucleo richiede che ogni vertice esterno raggiunga $K$ in un passo. Se si ammettono due passi, ogni grafo orientato ha un insieme di questo tipo. V. Chvátal e L. Lovász lo dimostrarono in un articolo di una pagina [@chvatal1974].

::: definition def:dig-semi-kernel (Seminucleo)
Un **seminucleo** di un grafo orientato $D$ è un insieme indipendente $S$ tale che ogni vertice esterno a $S$ raggiunge $S$ lungo un cammino orientato di lunghezza al più 2.
:::

::: lean def:dig-semi-kernel
:::

Ogni nucleo è un seminucleo. Chvátal e Lovász usarono gli archi in senso opposto, con cammini da $S$ agli altri vertici. Le due forme sono lo stesso teorema, applicato a $D$ e a $D$ con tutti gli archi invertiti.

::: theorem thm:dig-semi-kernel (Chvátal e Lovász) {lean="none: Mathlib has no semi-kernels; the proof is long"}
Ogni grafo orientato ha un seminucleo.
:::

::: proof
Procediamo per induzione sul numero di vertici. Il grafo vuoto ha il seminucleo vuoto. Sia $D$ un grafo con un vertice $x$. Sia $D'$ il grafo $D$ privo di $x$ e di ogni vertice $u$ che ha un arco $ux$. Per induzione $D'$ ha un seminucleo $S'$. Si distinguono due casi.

Caso 1: nessun arco va da $x$ a $S'$. Sia $S = S' \cup \{x\}$. Nessun arco va da $S'$ a $x$, poiché le code degli archi entranti in $x$ non sono in $D'$. Quindi $S$ è indipendente. Un vertice di $D'$ raggiunge $S'$ in al più due passi, e un vertice tolto $u$ ha l'arco $ux$ verso $S$.

Caso 2: qualche arco va da $x$ a un vertice $y \in S'$. Sia $S = S'$. Allora $x$ raggiunge $S$ in un passo, e ogni vertice tolto $u$ lo raggiunge in due passi, lungo $u \to x \to y$. I vertici di $D'$ raggiungono $S'$ come prima.

In entrambi i casi $S$ è un seminucleo di $D$.
:::

L'induzione è un algoritmo. Prendi il più piccolo vertice $x$ rimasto, togli $x$ e le code degli archi entranti in $x$, e ripeti. Poi decidi i vertici presi, partendo dall'ultimo: $x$ entra in $S$ a meno che non abbia un arco verso $S$. Questo è `SemiKernel` in `examples/D3/digraph`:

```go file=examples/D3/digraph/digraph.go region=semikernel
gone := make([]bool, n)
var taken []int
for x := range n {
    if gone[x] {
        continue
    }
    taken = append(taken, x)
    gone[x] = true
    for _, u := range into[x] { // the vertices with an arc into x
        gone[u] = true
    }
}
in := make([]bool, n)
for i := len(taken) - 1; i >= 0; i-- {
    x := taken[i]
    // x joins S unless x has an arc into S; no arc of S enters x, since those tails were removed with x
    in[x] = !slices.ContainsFunc(out[x], func(w int) bool { return in[w] })
}
```

In un torneo un insieme indipendente ha un solo vertice. Quindi un seminucleo è un vertice $w$ che tutti gli altri vertici raggiungono in al più due passi. Inverti tutti gli archi, e $w$ diventa un vertice che raggiunge ogni altro vertice in al più due passi, un re. Quindi il @thm:dig-semi-kernel fornisce una seconda dimostrazione che ogni torneo ha un re, anche se non dice quale vertice.

::: check chk:dig-kernels
1. Trova il nucleo del cammino orientato $1 \to 2 \to 3 \to 4 \to 5$.
2. Trova un seminucleo del ciclo orientato $1 \to 2 \to 3 \to 1$. È unico?
3. Perché il nucleo di un grafo orientato aciclico non è vuoto quando il grafo ha un vertice?
:::
