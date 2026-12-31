---
title: Grafi orientati euleriani e successioni di de Bruijn
source: content/D3-graph-theory/09-directed-graphs/06-dig-de-bruijn.md
source_hash: "5ea674cd"
translator: agent
reviewed_by: ""
---

La serratura di una porta si apre quando le ultime quattro cifre digitate sono il codice. Un ladro che digita tutti i $10^4$ codici uno dopo l'altro ha bisogno di $40000$ tasti. Una successione più breve può contenere ogni codice come quattro cifre consecutive? La risposta viene dal teorema di Eulero per i grafi orientati.

## Circuiti euleriani

In questa sezione un grafo orientato può avere [lacci]{.idx}, archi $vv$ da un vertice a se stesso. Un laccio aggiunge 1 al grado uscente e 1 al grado entrante del suo vertice.

::: definition def:dig-eulerian (Grafo orientato euleriano)
Un [circuito euleriano]{.idx} di un grafo orientato $D$ è una passeggiata orientata chiusa che usa ogni arco di $D$ esattamente una volta. Il grafo $D$ è un **grafo orientato euleriano** se ha un circuito euleriano.
:::

::: lean def:dig-eulerian
:::

Il [grafo sottostante]{.idx} di $D$ dimentica le direzioni degli archi e i lacci.

::: theorem thm:dig-euler-directed (Teorema di Eulero per i grafi orientati) {lean="none: the Digraph library of Mathlib has no walks and no Euler circuits"}
Sia $D$ un grafo orientato con almeno un arco, il cui grafo sottostante è connesso. Allora $D$ ha un circuito euleriano se e solo se $\deg^{+}(v) = \deg^{-}(v)$ per ogni vertice $v$.
:::

::: proof
Un circuito euleriano entra e esce da ogni vertice lo stesso numero di volte, quindi la condizione è necessaria. Per il viceversa seguiamo la dimostrazione del @thm:euler-trail, con una variante. Inizia una passeggiata da un vertice $v$ con un arco e procedi lungo un arco non ancora usato finché ce n'è uno. Quando la passeggiata arriva in un vertice $w \ne v$, ha usato un arco in più entrante in $w$ che uscente da $w$. Poiché $\deg^{+}(w) = \deg^{-}(w)$, esiste un arco non ancora usato uscente da $w$. Quindi la passeggiata può fermarsi solo in $v$, ed è una passeggiata chiusa $C$. Gli archi fuori da $C$ soddisfano di nuovo $\deg^{+} = \deg^{-}$ in ogni vertice. Ogni componente di ciò che resta ha un circuito euleriano per induzione sul numero di archi, e condivide un vertice con $C$, poiché il grafo sottostante è connesso. Incolla questi circuiti in $C$ come in D1.
:::

Un $D$ connesso con $\deg^{+} = \deg^{-}$ ovunque è fortemente connesso, poiché ogni arco appartiene al circuito euleriano. La dimostrazione è l'algoritmo di Hierholzer. La funzione `EulerCircuit` in `examples/D3/digraph` lo esegue con una pila: avanza lungo archi non ancora usati e, quando è bloccata, sposta il vertice nel circuito e torna indietro.

```go file=examples/D3/digraph/digraph.go region=euler
next := make([]int, n) // out[v][next[v]] is the first arc at v not used yet
stack := []int{start}
var circuit []int
for len(stack) > 0 {
    v := stack[len(stack)-1]
    if next[v] < len(out[v]) { // go on along an unused arc
        stack = append(stack, out[v][next[v]])
        next[v]++
    } else { // v is stuck: it is the next vertex of the circuit, read backwards
        circuit = append(circuit, v)
        stack = stack[:len(stack)-1]
    }
}
slices.Reverse(circuit)
```

Il circuito risulta a ritroso: un vertice viene scritto quando nessun arco uscente non ancora usato parte da esso, e ciò accade per ultimo per il primo vertice.

## Successioni di de Bruijn

Fissa un alfabeto di $k \ge 2$ lettere $0, 1, \dots, k - 1$ e una lunghezza $n \ge 2$.

::: definition def:dig-de-bruijn-graph (Grafo di de Bruijn e successione di de Bruijn)
Una **successione di de Bruijn** per $k$ e $n$ è una successione ciclica di $k^n$ lettere in cui ogni parola di lunghezza $n$ compare esattamente una volta come $n$ lettere consecutive, leggendo anche oltre la fine, da capo. Il **grafo di de Bruijn** $B(k, n)$ ha come vertici le $k^{n-1}$ parole di lunghezza $n - 1$. Per ogni parola $a_1 a_2 \dots a_n$ di lunghezza $n$ esso ha l'arco da $a_1 \dots a_{n-1}$ a $a_2 \dots a_n$.
:::

::: lean def:dig-de-bruijn-graph
:::

Quindi un arco toglie la prima lettera della sua coda e aggiunge una lettera in fondo. Ogni vertice ha grado uscente $k$, un arco per ogni lettera aggiunta, e grado entrante $k$, un arco per ogni lettera tolta. Il grafo ha $k^n$ archi, uno per ogni parola di lunghezza $n$. Le parole $0 \dots 0$ e $(k-1) \dots (k-1)$ portano lacci. La @fig:dig-de-bruijn mostra $B(2, 3)$.

::: theorem thm:dig-de-bruijn (Esistenza delle successioni di de Bruijn) {lean="none: rests on Euler's theorem for directed graphs"}
Per ogni $k \ge 2$ e $n \ge 2$ esiste una successione di de Bruijn per $k$ e $n$.
:::

::: proof
Il grafo sottostante di $B(k, n)$ è connesso: da una parola $x$ si raggiunge una parola $y$ in $n - 1$ passi, aggiungendo le lettere di $y$ una alla volta. Ogni vertice ha $\deg^{+} = \deg^{-} = k$. Quindi $B(k, n)$ ha un circuito euleriano $e_1, e_2, \dots, e_N$ con $N = k^n$ per il @thm:dig-euler-directed. Sia $x_i$ l'ultima lettera della parola di $e_i$. La testa di $e_i$ è la coda di $e_{i+1}$, quindi la parola di $e_{i+1}$ è la parola di $e_i$ priva della sua prima lettera, seguita da $x_{i+1}$. Per induzione, la parola di $e_i$ è $x_{i-n+1} \dots x_{i-1} x_i$, con gli indici presi modulo $N$. Ogni parola di lunghezza $n$ è la parola di esattamente un arco, quindi compare esattamente una volta nella successione ciclica $x_1, \dots, x_N$.
:::

N. G. de Bruijn contò queste successioni nel 1946 [@debruijn1946]. Per $k = 2$ ce ne sono $2^{2^{n-1} - n}$, a meno di rotazione. Il Capitolo 10 conta i circuiti euleriani di un grafo orientato con il teorema BEST e ottiene il numero $(k!)^{k^{n-1}} / k^n$ per ogni $k$. La funzione `DeBruijn` legge la successione dal circuito:

```go file=examples/D3/digraph/digraph.go region=debruijn
circuit := EulerCircuit(DeBruijnGraph(k, n), 0)
seq := make([]int, 0, len(circuit)-1)
for _, v := range circuit[1:] {
    seq = append(seq, v%k) // the letter that the arc into v adds
}
```

Per la serratura, una successione di de Bruijn per $k = 10$ e $n = 4$ ha $10^4$ cifre. Digitandola con le sue prime tre cifre ripetute in fondo, si provano tutti i codici con $10003$ tasti. Nessuna successione fa meglio, poiché ogni tasto dopo i primi tre completa al più un nuovo codice.

::: figure fig:dig-de-bruijn {fig=d3-dig-de-bruijn width=0.62}
Il grafo di de Bruijn $B(2, 3)$. I suoi vertici sono le quattro parole di lunghezza 2, e i suoi otto archi sono le parole di lunghezza 3, con lacci in $00$ e $11$. I numeri sugli archi forniscono un circuito euleriano da $00$. Le ultime lettere degli archi, in quest'ordine, danno la successione di de Bruijn $0\,1\,0\,1\,1\,1\,0\,0$, che `DeBruijn(2, 3)` restituisce.
:::

::: check chk:dig-de-bruijn
1. Verifica che ogni parola binaria di lunghezza 3 compaia una volta nella successione ciclica $0\,0\,0\,1\,0\,1\,1\,1$.
2. Quanti vertici e archi ha $B(3, 2)$?
3. Un grafo orientato ha gli archi $12$, $23$, $31$, $14$ e $41$. Ammette un circuito euleriano?
:::
