---
title: "Calcolo e accessibilità"
source: content/G17-geometric-group-theory/05-ends-of-groups/08-gend-computing.md
source_hash: "4d0adb19"
translator: agent
reviewed_by: ""
---

Un calcolatore vede solo una parte finita di un grafo di Cayley. Che cosa può dire sulle estremità?

::: algorithm alg:gend-components (Contare le parti esterne a una palla)
In ingresso: un insieme finito di generatori, una forma normale per gli elementi e $n < R$. In uscita: il numero $c(n, R)$ delle componenti di $B(R) \setminus B(n)$ che contengono un elemento di lunghezza $R$.

1. Calcola le lunghezze in $B(R)$ con l'@alg:wmet-ball.
2. Per ogni elemento di lunghezza $R$ che non sta ancora in una parte, inizia una nuova parte. Aggiungi i vicini di lunghezza $n + 1, \dots, R$ finché ce ne sono di nuovi.
:::

Sia $c(n)$ il numero delle componenti infinite di $X \setminus B(n)$. Allora $c(n) \leq c(n, R)$ per ogni $R$: da un elemento di lunghezza almeno $R$ in una componente infinita, un cammino più breve verso $1$ resta nella componente finché non supera la lunghezza $R$. Per lo stesso motivo $c(n, R)$ non cresce con $R$. Per $R$ grande i due numeri coincidono. Ogni parte contiene uno degli elementi di lunghezza $n + 1$, che sono in numero finito. Una componente finita non raggiunge la lunghezza $R$, e due elementi nella stessa componente sono uniti da un cammino che sta in qualche $B(R)$. Ma il programma non sa quale $R$ sia abbastanza grande. Quindi $c(n, R) = 1$ dimostra che al più una componente esterna a $B(n)$ è infinita, mentre un valore maggiore non dimostra niente.

| $c(3, R)$ | $R = 4$ | $5$ | $6$ | $7$ | $8$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{Z}^2$ | 16 | 1 | 1 | 1 | 1 |
| $H(\mathbb{Z})$ | 82 | 24 | 1 | 1 | 1 |
| $BS(1, 2)$ | 36 | 1 | 1 | 1 | 1 |
| $L_2$ | 22 | 20 | 13 | 3 | 1 |
| $\mathbb{Z}/2 * \mathbb{Z}/3$ | 6 | 6 | 6 | 6 | 6 |

La @fig:gend-components mostra $c(n)$ per piccoli $n$.

::: figure fig:gend-components {fig=g17-gend-components width=0.8}
Il numero $c(n)$ delle componenti infinite esterne alla palla di raggio $n$ per cinque gruppi. La scala di $c(n)$ è logaritmica. Per $\mathbb{Z}^2$ e $L_2$ il numero è sempre $1$.
:::

::: algorithm alg:gend-narrow (Tagli stretti)
In ingresso: un grafo di Cayley $X$ e $n < R$ con $c(n, R) = c(n) \geq 2$. In uscita: un numero $k_n$.

1. Dividi le componenti infinite di $X \setminus B(n)$ in due classi non vuote. Siano $P$ e $Q$ gli insiemi degli elementi di lunghezza $R$ nelle due classi. Calcola con i flussi il numero massimo di cammini in $B(R)$ da $P$ a $Q$ senza lati in comune.
2. Fai questo per tutte le divisioni e sia $k_n$ il numero più piccolo.
:::

Fai di $P$ una sorgente e di $Q$ un pozzo, e sostituisci ogni lato con due archi opposti di capacità $1$. Allora il teorema del flusso massimo e del taglio minimo (@thm:flw-max-flow-min-cut e @thm:flw-integrality) mostra che il numero nella parte 1 è il minor numero di lati che separano $P$ da $Q$ in $B(R)$ (vedi @exr:flw-menger-undirected). Questo teorema sta nel Capitolo 9 di D12, *Algoritmi*. Solo questo programma lo usa, quindi il resto del capitolo non ha bisogno di D12. Sia $A$ la sponda di $P$. Ogni elemento di lunghezza maggiore di $R$ sta in una delle due classi, e aggiungiamo ad $A$ quelli della prima classe. Ottieni così un taglio di $X$ con lo stesso bordo. Quindi $k \leq k_n$. Viceversa, sia $A$ un taglio di $X$ tale che ogni lato di $\partial A$ abbia un estremo in $B(n)$. Allora ogni componente di $X \setminus B(n)$ sta su una sponda, quindi $A$ dà una divisione e $k_n \leq |\partial A|$. Quindi $k_n = k$ per ogni $n$ sufficientemente grande, ma di nuovo il programma non sa quando. Dimostra che $k \leq k_n$. Nell'@ex:gend-narrow l'altra metà veniva da cammini infiniti senza lati in comune.

Il programma trova $k_n = 3$ per $\mathbb{Z}$ con i generatori $1$ e $2$. Trova $2$ per la scala, e $1$ per $F_2$ e $\mathbb{Z}/2 * \mathbb{Z}/3$. Tutti i tagli stretti che passano per un lato si trovano con la dimostrazione del @lem:gend-finitely-many. La ricerca rimuove il lato, prende un cammino più breve tra i suoi estremi e prova ogni lato del cammino.

```go file=examples/G17/ends/ends.go region=cuts
// Cuts restituisce ogni insieme A di vertici con e.U in A e e.V non in A la cui
// bordo ha k archi e le cui due parti sono connesse.
func (g Graph) Cuts(e Edge, k int) [][]bool {
    var found [][]bool
    removed := map[Edge]bool{e.norm(): true}
    var search func()
    search = func() {
        edges, side := g.path(e.U, e.V, removed)
        if side != nil {
            if len(removed) == k && g.connectedSides(side, e.V, removed) && !contains(found, side) {
                found = append(found, side)
            }
            return
        }
        if len(removed) == k {
            return
        }
        for _, f := range edges {
            removed[f] = true
            search()
            delete(removed, f)
        }
    }
    search()
    return found
}
```

Per un grafo finito l'elenco è completo. In una palla $B(R)$ di un grafo di Cayley contiene ogni taglio stretto per $e$ se $R$ è grande, ma può contenere anche tagli della palla che non sono tagli di $X$.

## Gruppi accessibili

Se $G$ ha più di un'estremità, allora agisce su un albero come nel @thm:gend-structure-tree. Gli stabilizzatori dei vertici possono avere di nuovo più di un'estremità, e possiamo tagliarli anche loro. A un certo punto si finisce? Il Capitolo 6 pone la domanda con gli spezzamenti, e noi la poni con i tagli.

::: definition def:gend-accessible (Gruppo accessibile)
Sia $G$ un gruppo finitamente generato con il grafo di Cayley $X$ per un insieme finito di generatori. $G$ è un **gruppo accessibile** se esiste un numero $n$ con questa proprietà. Per due estremità distinte qualsiasi di $X$ esiste un taglio $A$ con $|\partial A| \leq n$ tale che $A$ contiene una delle due estremità e $A^*$ contiene l'altra.
:::

Questo non dipende dall'insieme di generatori. Sia $S'$ un altro insieme, e sia $C$ la lunghezza massima di un elemento di $S'$ rispetto ai generatori vecchi. Sostituisci ogni nuovo lato con un cammino di al più $C$ lati vecchi. Se il nuovo lato esce da $A$, allora il suo cammino contiene un lato di $\partial A$. Ogni vecchio lato sta su al più $2C|S'|$ di questi cammini. Quindi il nuovo bordo di $A$ ha al più $2C|S'|n$ lati.

Un gruppo con al più due estremità è accessibile. $F_2$ e $\mathbb{Z}/2 * \mathbb{Z}/3$ sono accessibili con $n = 1$. Thomassen e Woess hanno dimostrato che $G$ è accessibile esattamente quando il procedimento di taglio finisce: un numero finito di passi porta a gruppi con al più un'estremità [@thomassenwoess1993]. Enunciamo due teoremi di Dunwoody senza dimostrazione.

::: theorem thm:gend-dunwoody (Dunwoody, enunciato)
1. Ogni gruppo finitamente presentato è accessibile [@dunwoody1985].
2. Esiste un gruppo finitamente generato che non è accessibile [@dunwoody1993].
:::

Quindi il gruppo nella parte 2 non ha una presentazione finita. Per ogni $n$ il suo grafo di Cayley ha due estremità che nessun taglio con al più $n$ lati separa.

::: pitfall
Un taglio stretto separa alcune estremità, ma non tutte. Il grafo di $(\mathbb{Z} \times \mathbb{Z}/2) * \mathbb{Z}/2$ è formato da scale unite da lati singoli. Ha tagli con un solo lato, ma le due estremità di una scala ne richiedono due.
:::

::: check chk:gend-computing
1. Il programma dà $c(5, 9) = 4$ per un certo gruppo. Che cosa sai su $c(5)$ e sul numero delle estremità?
2. Perché $c(n, R) = 1$ per una coppia $(n, R)$ non è una dimostrazione che $G$ ha un'estremità?
3. Quale $n$ funziona nella @def:gend-accessible per la scala?
:::
