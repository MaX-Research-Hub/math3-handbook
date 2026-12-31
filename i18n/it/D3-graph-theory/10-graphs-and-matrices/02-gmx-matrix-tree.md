---
title: Il teorema matrice-albero
source: content/D3-graph-theory/10-graphs-and-matrices/02-gmx-matrix-tree.md
source_hash: "1619538f"
translator: agent
reviewed_by: ""
---

In D1 abbiamo enunciato senza dimostrazione che il numero di alberi ricoprenti di un grafo è un minore della sua matrice laplaciana (@thm:tree-matrix-tree). La dimostrazione richiede una formula per il determinante di un prodotto di due matrici rettangolari.

## La formula di Cauchy-Binet

Sia $M$ una matrice $k \times m$ e $N$ una matrice $m \times k$. Allora $MN$ è quadrata di ordine $k$. Per un insieme $S \subseteq \{1, \dots, m\}$ con $|S| = k$, sia $M_S$ la matrice quadrata formata dalle colonne di $M$ in $S$, e $N^S$ la matrice quadrata formata dalle righe di $N$ in $S$, ciascuna in ordine crescente. La **formula di Cauchy-Binet** esprime $\det(MN)$ con questi minori.

::: theorem thm:gmx-cauchy-binet (La formula di Cauchy-Binet) {lean="none: the Cauchy-Binet formula is not in Mathlib; the proof is long"}
Sia $M$ una matrice $k \times m$ e $N$ una matrice $m \times k$. Allora
$$ \det(MN) = \sum_{S} \det(M_S) \det(N^S) , $$ {#eq:gmx-cauchy-binet}
dove la somma è estesa agli insiemi $S \subseteq \{1, \dots, m\}$ di cardinalità $k$. Se $k > m$, la somma è vuota e $\det(MN) = 0$.
:::

::: proof
Per la formula con permutazioni (@thm:det-formula),
$$ \det(MN) = \sum_{\sigma} \operatorname{sgn}\sigma \prod_{i=1}^{k} \sum_{j=1}^{m} M_{ij} N_{j\sigma(i)} = \sum_{f} \Big( \prod_{i=1}^{k} M_{i f(i)} \Big) \sum_{\sigma} \operatorname{sgn}\sigma \prod_{i=1}^{k} N_{f(i)\sigma(i)} , $$
dove $f$ varia su tutte le applicazioni da $\{1, \dots, k\}$ a $\{1, \dots, m\}$. La somma interna è il determinante della matrice con le righe $f(1), \dots, f(k)$ di $N$. Se $f$ non è iniettiva, questa matrice ha due righe uguali e il suo determinante è 0. Una $f$ iniettiva con immagine $S = \{s_1 < \dots < s_k\}$ è $f(i) = s_{\pi(i)}$ per una permutazione $\pi$, e la somma interna è $\operatorname{sgn}\pi \det(N^S)$. Per $S$ fissato, la somma di $\operatorname{sgn}\pi \prod_i M_{i s_{\pi(i)}}$ su tutte le $\pi$ è $\det(M_S)$. Questo dà l'@eq:gmx-cauchy-binet. Se $k > m$, nessuna applicazione è iniettiva, ed entrambi i membri sono 0.
:::

Per $k = m$ la formula è la regola del prodotto $\det(MN) = \det M \det N$ (@thm:det-product).

## Minori della matrice di incidenza

In questa sezione e nella successiva, un grafo può avere archi multipli, ma nessun laccio. Allora $a_{ij}$ è il numero di archi che uniscono $i$ e $j$, e la dimostrazione di $L = B^{\mathsf T}B$ in A1 funziona senza modifiche. Fissa una direzione su ogni arco e sia $B$ la matrice di incidenza. Per un vertice $v$, sia $B_v$ la matrice $B$ con la colonna di $v$ eliminata. Per un insieme $F$ di $n - 1$ archi, sia $B_v[F]$ la matrice quadrata formata dalle righe di $B_v$ in $F$.

::: proposition prop:gmx-incidence-minors (I minori della matrice di incidenza) {lean="none: needs the minors of the incidence matrix and spanning trees; the proof is long"}
Sia $F$ un insieme di $n - 1$ archi di $G$. Se $F$ è l'insieme degli archi di un albero ricoprente, allora $\det B_v[F] = \pm 1$. Altrimenti $\det B_v[F] = 0$.
:::

::: proof
Supponi che $F$ non sia un albero ricoprente. Allora il grafo $(V, F)$ non è connesso, poiché $n - 1$ archi che collegano tutti gli $n$ vertici formano un albero (@thm:tree-characterizations). Sia $C$ una componente connessa di $(V, F)$ che non contiene $v$. Ogni arco di $F$ ha entrambi gli estremi in $C$ oppure nessuna estremità in $C$. Quindi in ogni riga di $B_v[F]$ la somma degli elementi nelle colonne di $C$ è $1 - 1 = 0$ oppure $0$. La somma delle colonne di $C$ è il vettore nullo, e $\det B_v[F] = 0$.

Supponi che $F$ sia un albero ricoprente $T$. Procediamo per induzione su $n$; per $n = 1$ la matrice è vuota e il suo determinante è 1. Per $n \ge 2$ l'albero ha due foglie, quindi ha una foglia $u \ne v$. La colonna di $u$ in $B_v[F]$ ha un solo elemento non nullo, $\pm 1$, nella riga dell'arco $e$ in $u$. Sviluppa lungo questa colonna (@prop:cofactor-expansion). Ciò che resta è la matrice $B_v[F \setminus e]$ dell'albero $T - u$, con la colonna di $u$ eliminata. Per induzione il suo determinante è $\pm 1$.
:::

## Il teorema

Scrivi $\tau(G)$ per il **numero di alberi ricoprenti** di $G$, come in D1. Sia $L_v$ la matrice laplaciana $L$ con la riga e la colonna di $v$ eliminate. Il **teorema matrice-albero** di Kirchhoff [@kirchhoff1847] afferma che $\det L_v = \tau(G)$.

::: theorem thm:gmx-matrix-tree (Il teorema matrice-albero) {lean="none: the matrix-tree theorem is not in Mathlib, and it rests on the Cauchy-Binet formula"}
Sia $G$ un grafo, eventualmente con archi multipli, e sia $L$ la sua matrice laplaciana.

1. $\tau(G) = \det L_v$ per ogni vertice $v$.
2. Ogni cofattore di $L$ è uguale a $\tau(G)$.
:::

::: proof
1. L'elemento $(i, j)$ di $B^{\mathsf T}B$ è il prodotto delle colonne $i$ e $j$ di $B$. Quindi togliere la colonna $v$ da $B$ elimina la riga e la colonna $v$ da $L$, e $L_v = B_v^{\mathsf T}B_v$. Applica il @thm:gmx-cauchy-binet con $M = B_v^{\mathsf T}$ e $N = B_v$, con $k = n - 1$ e $m$ il numero di archi. Qui $M_F = B_v[F]^{\mathsf T}$ e $N^F = B_v[F]$, quindi
$$ \det L_v = \sum_{F} \det\big(B_v[F]\big)^2 . $$
Per la @prop:gmx-incidence-minors ogni termine è 1 per un albero ricoprente e 0 altrimenti. Questo dimostra il @thm:tree-matrix-tree di D1.
2. Se $G$ non è connesso, allora $L$ ha rango al più $n - 2$ per il @thm:laplacian-components. Quindi ogni minore di ordine $n - 1$ è 0, e così pure $\tau(G)$. Se $G$ è connesso, lo spazio nullo di $L$ è generato da $\mathbf{1}$. Per la @prop:adjugate, $L \operatorname{adj}L = (\operatorname{adj}L) L = (\det L)I = 0$. Quindi ogni colonna di $\operatorname{adj}L$ appartiene allo spazio nullo di $L$, e lo stesso vale per ogni riga, poiché $L$ è simmetrica. Una matrice le cui righe e colonne sono tutte vettori costanti ha tutti gli elementi uguali. Gli elementi sulla diagonale sono i numeri $\det L_v = \tau(G)$.
:::

La @fig:gmx-cauchy-binet mostra la somma della dimostrazione per il grafo $K_4$ senza un arco.

::: figure fig:gmx-cauchy-binet {fig=d3-gmx-cauchy-binet width=0.8}
I dieci insiemi di tre archi di $K_4$ senza l'arco $34$, cioè i termini della somma nella dimostrazione del @thm:gmx-matrix-tree. Gli otto alberi ricoprenti, a colori, aggiungono 1 ciascuno. I due insiemi in grigio contengono un triangolo e lasciano un vertice isolato, e aggiungono 0. Quindi $\tau = 8$.
:::

Gli autovalori di $L$ danno lo stesso numero.

::: theorem thm:gmx-laplacian-eigenvalues-trees (Alberi dallo spettro laplaciano) {lean="none: rests on the matrix-tree theorem"}
Sia $G$ un grafo con autovalori laplaciani $0 = \mu_1 \le \mu_2 \le \dots \le \mu_n$. Allora
$$ \tau(G) = \frac{1}{n}\, \mu_2 \mu_3 \cdots \mu_n . $$
:::

::: proof
Per la @prop:eig-charpoly-coefficients il coefficiente di $x$ in $\det(xI - L)$ è $(-1)^{n-1} s_{n-1}$, dove $s_{n-1}$ è la somma dei minori principali di ordine $n - 1$. Questi sono gli $n$ numeri $\det L_v$, quindi $s_{n-1} = n\,\tau(G)$. D'altra parte $\det(xI - L) = x(x - \mu_2) \cdots (x - \mu_n)$, e il coefficiente di $x$ è $(-1)^{n-1} \mu_2 \cdots \mu_n$.
:::

::: corollary cor:gmx-cayley-third (Di nuovo la formula di Cayley) {lean="none: rests on the matrix-tree theorem"}
$\tau(K_n) = n^{n-2}$.
:::

::: proof
$K_n$ è $(n-1)$-regolare, quindi $\mu_i = n - 1 - \lambda_i$. Per la @prop:gmx-spectra-examples questo vale $0$ una volta e $n$ con molteplicità $n - 1$. Quindi $\tau(K_n) = n^{n-1}/n$.
:::

In D1 abbiamo dimostrato la formula di Cayley con un conteggio (@thm:cayley-formula). Qui viene dall'algebra lineare. L'ipercubo $Q_d$ è $d$-regolare, quindi i suoi autovalori laplaciani sono $2i$ con molteplicità $\binom{d}{i}$. Poiché $\sum_{i \ge 1} \binom{d}{i} = 2^d - 1$,
$$ \tau(Q_d) = \frac{1}{2^d} \prod_{i=1}^{d} (2i)^{\binom{d}{i}} = 2^{2^d - d - 1} \prod_{i=1}^{d} i^{\binom{d}{i}} . $$
Per $d = 3$ ottieni $2^4 \cdot 2^3 \cdot 3 = 384$, il numero trovato in D1.

## Calcolo del numero di alberi

L'eliminazione di Gauss calcola $\det L_v$ in circa $n^3$ operazioni, ma sui razionali le frazioni crescono. Il metodo di E. H. Bareiss resta tra i numeri interi. Il passo $k$ sostituisce ogni elemento $m_{ij}$ con $i, j > k$ con $(m_{kk} m_{ij} - m_{ik} m_{kj})/p$, dove $p$ è il pivot del passo $k - 1$. La divisione è esatta: dopo il passo $k$ l'elemento $m_{ij}$ è il minore della matrice originale con le righe $1, \dots, k, i$ e le colonne $1, \dots, k, j$. Questa è un'identità di Sylvester, che usiamo senza dimostrazione. Quindi nessun numero è più grande di un minore.

::: algorithm alg:gmx-tree-count (Il numero di alberi ricoprenti con eliminazione senza frazioni)
Input: un grafo $G$ con $n \ge 2$ vertici.

1. sia $M$ la matrice laplaciana con l'ultima riga e l'ultima colonna eliminate, di ordine $n - 1$, e sia $p = 1$
2. per $k = 1, \dots, n - 2$: se $m_{kk} = 0$, scambia la riga $k$ con una riga successiva che ha un elemento non nullo nella colonna $k$, oppure restituisci 0 se non esiste; per ogni $i, j > k$ sostituisci $m_{ij}$ con $(m_{kk} m_{ij} - m_{ik} m_{kj})/p$; sia $p = m_{kk}$
3. restituisci $m_{n-1, n-1}$, cambiandone il segno una volta per ogni scambio
:::

La funzione `TreeCount` in `examples/D3/spectral` costruisce la matrice e chiama `Det`, il cui ciclo è questo:

```go file=examples/D3/spectral/spectral.go region=bareiss
for k := 0; k < n-1; k++ {
    if m[k][k].Sign() == 0 { // swap in a row below with a nonzero entry in column k
        p := k + 1
        for p < n && m[p][k].Sign() == 0 {
            p++
        }
        if p == n {
            return new(big.Int)
        }
        m[k], m[p] = m[p], m[k]
        sign = -sign
    }
    for i := k + 1; i < n; i++ {
        for j := k + 1; j < n; j++ {
            // m[i][j] = (m[k][k] m[i][j] - m[i][k] m[k][j]) / prev, and prev divides exactly
            m[i][j].Mul(m[i][j], m[k][k])
            m[i][j].Sub(m[i][j], t.Mul(m[i][k], m[k][j]))
            m[i][j].Quo(m[i][j], prev)
        }
    }
    prev = m[k][k]
}
```

Lavora con `big.Int`, poiché $\tau(G)$ supera presto la dimensione di una parola della macchina. I test lo confrontano con la formula di Cayley, con le formule per $K_{p,q}$ e $Q_d$, e con un conteggio degli insiemi aciclici di $n - 1$ archi in grafi casuali.

::: check chk:gmx-matrix-tree
1. La stella $K_{1,3}$ ha spettro laplaciano $0, 1, 1, 4$. Che cosa dà il @thm:gmx-laplacian-eigenvalues-trees?
2. Usa il @thm:gmx-laplacian-eigenvalues-trees per dimostrare che $\tau(G) = 0$ quando $G$ non è connesso.
3. Trova $\tau(C_5)$ come $\det L_5$.
:::
