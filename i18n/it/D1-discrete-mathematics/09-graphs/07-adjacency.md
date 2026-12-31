---
title: I grafi nel computer
source: content/D1-discrete-mathematics/09-graphs/07-adjacency.md
source_hash: "f739b1d6"
translator: agent
reviewed_by: ""
---

Gli algoritmi dei prossimi cinque capitoli leggono un grafo, guardano i vicini di un vertice e chiedono se due vertici sono adiacenti. Questa sezione dà due modi di memorizzare un grafo e confronta i loro costi. Poi presenta il tipo di grafo che i programmi dei Capitoli 9-14 condividono.

## Liste e tabelle

Numeriamo i vertici $0, 1, \dots, n - 1$, come fa un programma. Il primo modo di memorizzare il grafo conserva, per ogni vertice, la lista dei suoi vicini.

::: definition def:adjacency-list (Liste di adiacenza)
La **lista di adiacenza** di un vertice $v$ è una lista dei vicini di $v$ in un qualche ordine. Un grafo è memorizzato per liste di adiacenza quando esiste una lista così fatta per ogni vertice.
:::

::: lean def:adjacency-list
:::

Ogni arco $uv$ compare due volte, una volta nella lista di $u$ e una volta nella lista di $v$. Per il @thm:handshake, le liste contengono insieme $\sum_v \deg v = 2m$ voci. Il secondo modo è una tabella con $n$ righe e $n$ colonne, con un 1 in riga $u$ e colonna $v$ quando $uv$ è un arco e uno 0 quando non lo è. La chiamiamo [tabella di adiacenza]{.idx}. La tabella è simmetrica, poiché $uv$ e $vu$ sono lo stesso arco, e la sua diagonale è 0, poiché non ci sono lacci. La somma della riga $v$ è $\deg v$. La @fig:adjacency mostra entrambi i modi per il grafo dell'@ex:graph-small.

::: figure fig:adjacency {fig=d1-adjacency width=1.0}
Nel primo riquadro: il grafo con i vertici da 1 a 5 e gli archi $12$, $13$, $23$, $34$, $45$. Nel secondo: le sue liste di adiacenza. Nel terzo: la sua tabella di adiacenza, con una cella colorata per ogni 1. Le somme di riga $2, 2, 3, 2, 1$ sono i gradi e le lunghezze delle liste.
:::

I due modi richiedono quantità diverse di memoria e tempo. La tabella seguente conta i passi per un grafo con $n$ vertici e $m$ archi.

| Compito | Liste di adiacenza | Tabella di adiacenza |
|---|---|---|
| memoria | $n + 2m$ | $n^2$ |
| $uv$ è un arco? | fino a $\deg u$ passi | 1 passo |
| elencare i vicini di $v$ | $\deg v$ passi | $n$ passi |
| visitare tutti gli archi | $n + 2m$ passi | $n^2$ passi |

I grafi che incontriamo in pratica sono spesso [radi]{.idx}: $m$ è molto più piccolo di $n^2$. Una carta stradale di un paese con un milione di incroci ha circa due o tre milioni di strade, perché poche strade si incontrano in un incrocio. Le sue liste contengono pochi milioni di voci, e la sua tabella conterrebbe $10^{12}$ voci. Gli algoritmi dei Capitoli 10-12 visitano ogni vertice e ogni arco un numero fisso di volte, quindi con le liste richiedono un tempo proporzionale a $n + m$. La tabella è meglio per un grafo [denso]{.idx}, con $m$ vicino a $\binom{n}{2}$, e per un programma che pone molte domande «$uv$ è un arco?».

## Il tipo di grafo

I programmi dei Capitoli 9-14 condividono un tipo di grafo, in `examples/D1/graphs`. Memorizza le liste di adiacenza e il numero di archi. La funzione `AddEdge` rifiuta un laccio, un arco già presente e un vertice inesistente, quindi un `Graph` è sempre un grafo semplice.

```go file=examples/D1/graphs/graphs.go region=type
// Graph is a simple graph: no loops and no multiple edges.
type Graph struct {
    adj [][]int // adj[v] lists the neighbours of v
    m   int     // the number of edges
}

// New returns the graph with the vertices 0, ..., n-1 and no edges.
func New(n int) *Graph {
    return &Graph{adj: make([][]int, n)}
}

// AddEdge adds the edge {u, v}. It refuses a loop, an edge that is already
// there and a vertex that does not exist, so the graph stays simple.
func (g *Graph) AddEdge(u, v int) error {
    switch {
    case u < 0 || v < 0 || u >= len(g.adj) || v >= len(g.adj):
        return fmt.Errorf("edge %d %d: no such vertex", u, v)
    case u == v:
        return fmt.Errorf("edge %d %d: a loop", u, v)
    case g.HasEdge(u, v):
        return fmt.Errorf("edge %d %d: already there", u, v)
    }
    g.adj[u] = append(g.adj[u], v) // the edge goes in both lists
    g.adj[v] = append(g.adj[v], u)
    g.m++
    return nil
}

```

Il controllo di un arco già presente richiede fino a $\deg u$ passi, il che è abbastanza veloce per i grafi di questo libro. Un grafo proviene da un file di testo in un formato semplice. La prima riga dà $n$, e ogni riga successiva dà un arco come due numeri. Una riga che inizia con `#` è un commento. Il cammino $0, 1, 2$ è il file con le tre righe `3`, `0 1` e `1 2`.

::: algorithm alg:graph-type (Leggere un grafo)
1. leggi la prima riga che non è vuota e non è un commento; dà $n$
2. crea $n$ liste di adiacenza vuote
3. per ogni riga successiva che non è vuota e non è un commento:
4. $\quad$ leggi due numeri $u$ e $v$
5. $\quad$ se $u$ o $v$ non è in $\{0, \dots, n - 1\}$, oppure $u = v$, oppure $uv$ è già un arco, fermati con un errore
6. $\quad$ aggiungi $v$ alla lista di $u$ e $u$ alla lista di $v$
:::

::: lean alg:graph-type
:::

La funzione `Read` segue questi passi. Il pacchetto costruisce anche i grafi della @sec:special-graphs, il complementare, i sottografi indotti e la tabella di adiacenza, e `String` scrive un grafo nel formato di testo.

::: pitfall pit:graph-zero-based (I numeri dei vertici partono da 0)
Il testo di questo libro nomina i vertici $1, \dots, n$, e i programmi li nominano $0, \dots, n - 1$. Quando inserisci in un file un grafo del libro, sottrai 1 a ogni nome. Un file che usa il nome $n$ dà l'errore «no such vertex».
:::

::: check chk:graph-adjacency
1. Scrivi le liste di adiacenza e la tabella di adiacenza del ciclo $C_4$ con i vertici $1, 2, 3, 4$ in quest'ordine.
2. Un grafo ha 1000 vertici e 3000 archi. Quante voci contengono insieme le sue liste di adiacenza, e quante celle ha la sua tabella di adiacenza?
3. Come si può leggere il numero di archi dalla tabella di adiacenza?
:::

## Potenze della tabella {#sec:graph-walks-link link=A1}

Questa sezione usa le matrici di A1. La tabella di adiacenza di un grafo è la sua [[adjacency-matrix|matrice di adiacenza]] $A$, e il [[matrix-product|prodotto]] di $A$ con sé stesso conta qualcosa nel grafo. L'elemento $(u, v)$ di $A^2$ è
$$ (A^2)_{uv} = \sum_{w} a_{uw} a_{wv} , $$
e il termine per $w$ è 1 quando $w$ è adiacente sia a $u$ sia a $v$, e 0 altrimenti. Quindi $(A^2)_{uv}$ è il numero di vicini comuni di $u$ e $v$. Per $u = v$ è il numero di vicini di $v$, cioè $\deg v$.

Più in generale, una [passeggiata]{.idx} di lunghezza $k$ è una lista di vertici $v_0, v_1, \dots, v_k$ in cui due vertici consecutivi della lista sono adiacenti. A1 dimostra che $(A^k)_{uv}$ è il numero di passeggiate di lunghezza $k$ da $u$ a $v$, e il Capitolo 10 studia le passeggiate senza matrici. Una passeggiata di lunghezza 3 da $v$ a $v$ è un triangolo passante per $v$, percorso in una delle sue due direzioni. Quindi $(A^3)_{vv}$ è il doppio del numero di triangoli in $v$. Ogni triangolo ha tre vertici, per cui la somma della diagonale di $A^3$ è $6$ volte il numero di triangoli. Per il grafo della @fig:adjacency,
$$ A^2 = \begin{bmatrix} 2 & 1 & 1 & 1 & 0 \\ 1 & 2 & 1 & 1 & 0 \\ 1 & 1 & 3 & 0 & 1 \\ 1 & 1 & 0 & 2 & 0 \\ 0 & 0 & 1 & 0 & 1 \end{bmatrix} , $$
con i gradi sulla diagonale. La diagonale di $A^3$ è $(2, 2, 2, 0, 0)$, con somma $6$, per l'unico triangolo $\{1, 2, 3\}$.
