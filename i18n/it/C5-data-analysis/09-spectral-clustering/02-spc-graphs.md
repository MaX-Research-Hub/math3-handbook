---
title: Grafi di similarità
source: content/C5-data-analysis/09-spectral-clustering/02-spc-graphs.md
source_hash: "66a9cec7"
translator: agent
reviewed_by: ""
---

Il clustering spettrale lavora su un grafo. Quando i dati sono punti $x_1, \dots, x_n$ in $\mathbb{R}^p$, il primo passo è costruire un grafo i cui archi collegano punti simili. Questa sezione presenta i tre grafi abituali e le quantità che serviranno nelle sezioni successive.

## Pesi, gradi e volumi

::: definition def:spc-similarity-graph (Grafo di similarità)
Un **grafo di similarità** sui vertici $V = \{1, \dots, n\}$ è una matrice simmetrica $W = (w_{ij})$ con $w_{ij} \ge 0$ e $w_{ii} = 0$. I vertici $i$ e $j$ sono uniti da un arco di peso $w_{ij}$ quando $w_{ij} > 0$. Il grado di $i$ è $d_i = \sum_j w_{ij}$ e $D = \operatorname{diag}(d_1, \dots, d_n)$. Per insiemi $A, B \subseteq V$,
$$ w(A, B) = \sum_{i \in A} \sum_{j \in B} w_{ij}, \qquad \operatorname{vol} A = \sum_{i \in A} d_i = w(A, V) . $$
:::

::: lean def:spc-similarity-graph
:::

Un grafo non pesato è il caso $w_{ij} \in \{0, 1\}$ e allora $W$ è la matrice di adiacenza e $d_i$ è il numero di vicini. Il volume misura la dimensione di un insieme attraverso i suoi archi, non attraverso i suoi vertici. $\operatorname{vol} V = \sum_i d_i$ è il doppio del peso totale degli archi e $w(A, A)$ conta due volte ogni arco interno ad $A$. Per il complementare $\bar A = V \setminus A$ vale $\operatorname{vol} A = w(A, A) + w(A, \bar A)$. Il peso $w(A, \bar A)$ è il taglio fra $A$ e $\bar A$. Supponi $d_i > 0$ per ogni $i$, poiché un vertice senza archi non ha posto in alcun gruppo.

Il capitolo usa tre modi per trasformare le distanze in pesi. Ognuno richiede una scala, e nessuna regola fissa la scala.

1. Il grafo degli $\varepsilon$-intorni unisce $i$ e $j$ con peso 1 quando $\lVert x_i - x_j \rVert \le \varepsilon$.
2. Il grafo dei $k$ primi vicini unisce $i$ e $j$ con peso 1 quando $j$ è fra i $k$ punti più vicini a $i$, oppure $i$ è fra i $k$ punti più vicini a $j$. Il grafo dei $k$ primi vicini reciproci lo richiede in entrambi i sensi.
3. Il grafo gaussiano unisce tutte le coppie, con $w_{ij} = \exp(-\lVert x_i - x_j \rVert^2 / (2 \sigma^2))$.

La regola «oppure» rende simmetrico il grafo dei $k$ primi vicini, poiché la relazione «$j$ è fra i $k$ più vicini a $i$» non lo è. In quel grafo ogni vertice ha grado almeno $k$, quindi nessun vertice è isolato. Il grafo gaussiano ha $n(n - 1)/2$ archi, ma i pesi delle coppie lontane sono piccolissimi. La distanza euclidea è la scelta abituale, dopo aver standardizzato le variabili quando le loro unità sono diverse (@sec:dmx-scaling).

::: algorithm alg:spc-graph (Il grafo dei $k$ primi vicini)
1. per $i = 1, \dots, n$: $N_i \leftarrow$ gli indici $j \ne i$ con $\lVert x_i - x_j \rVert$ minore, in caso di parità si preferisce l'indice minore
2. per ogni $i$ e ogni $j \in N_i$:
3. | se il grafo è reciproco e $i \notin N_j$: salta $j$
4. | $w_{ij} \leftarrow 1$, $w_{ji} \leftarrow 1$
5. restituisci $W$
:::

La riga 1 costa $O(n^2 p)$ operazioni per le distanze e $O(n^2 \log n)$ per gli ordinamenti. Un k-d tree trova i vicini più velocemente in bassa dimensione, ma le immagini delle cifre hanno $p = 64$, dove gli alberi aiutano poco. La funzione `KNN` del pacchetto `spectral` conserva il grafo come liste di vicini, per cui i passaggi successivi costano $O(nk)$ per prodotto con $W$.

```go file=examples/C5/spectral/graph.go region=spc-graph
nb := Nearest(X, k) // the k nearest of each point, ties to the smaller index
set := make([]map[int]bool, len(X))
for i := range set {
    set[i] = map[int]bool{}
}
for i := range nb {
    for _, j := range nb[i] {
        if mutual && !contains(nb[j], i) {
            continue
        }
        set[i][j], set[j][i] = true, true
    }
}
```

## Tre grafi sugli stessi punti

La @fig:spc-graphs disegna i tre grafi su 60 punti simulati. I punti stanno vicino a due semicirconferenze intrecciate, le lune: 30 punti in $(\cos t, \sin t)$ e 30 in $(1 - \cos t, 0.5 - \sin t)$, con $t$ uniforme su $[0, \pi)$. A ogni coordinata viene poi aggiunta rumore normale con deviazione standard 0.08. Il seme è 20261901.

::: figure fig:spc-graphs {fig=c5-spc-graphs width=0.95}
Tre grafi di similarità sugli stessi 60 punti simulati, 30 su ciascuna luna (seme 20261901). Nel primo riquadro: il grafo degli $\varepsilon$-intorni con $\varepsilon = 0.3$ ha 134 archi e 4 componenti connesse. Nel secondo riquadro: il grafo dei 5 primi vicini ha 175 archi e le sue 2 componenti sono le due lune. Nel terzo riquadro: il grafo gaussiano con $\sigma = 0.1$, con i 137 archi di peso superiore a 0.01 disegnati tanto più scuri quanto più è grande il peso. Il suo grado massimo è 4.2270.
:::

Il grafo degli $\varepsilon$-intorni ha un solo raggio per tutti i punti, e la densità delle lune varia. Con $\varepsilon = 0.2$ ha 81 archi e 16 componenti, 6 delle quali punti isolati. Con $\varepsilon = 0.4$ ha 180 archi e comunque 3 componenti. Il grafo dei $k$ primi vicini si adatta alla densità. Con $k = 3$ ha 109 archi e 4 componenti, con $k = 5$ le sue 2 componenti sono le lune, e con $k = 8$ è connesso con 275 archi. Il grafo reciproco è più rado: con $k = 5$ ha 125 archi e 5 componenti.

Un grafo le cui componenti sono i gruppi veri è il caso ideale della @sec:spc-algorithm. Un grafo che spezza un gruppo in pezzi è peggiore di un grafo connesso con pochi archi fra i gruppi. Lo spettro vede ogni pezzo come un gruppo a sé (@thm:laplacian-components). Scegli quindi una scala abbastanza grande perché ogni gruppo sia connesso. Il resto del capitolo precisa che cosa vuol dire «pochi archi fra i gruppi».

## Gli anelli e le cifre

I due anelli della @fig:kmc-rings hanno ciascuno 150 punti simulati, su circonferenze di raggio 1 e 3 con rumore di deviazione standard 0.1. Il loro grafo dei 10 primi vicini ha 1674 archi e due componenti connesse, i due anelli. Nessun arco unisce gli anelli: due punti di anelli diversi distano almeno 1.4506, mentre il decimo vicino di ogni punto si trova entro 1.0872 da esso.

L'insieme di dati delle cifre contiene 1797 immagini di cifre scritte a mano, ciascuna una griglia di 8 per 8 livelli di grigio da 0 a 16, quindi $p = 64$ [@alpaydin1998]. Le dieci cifre hanno ciascuna fra 174 e 183 immagini. Il grafo dei 10 primi vicini sui livelli di grigio grezzi ha 12339 archi ed è connesso. Quindi nessuna componente dà le classi, e lo spettro deve trovare gruppi uniti da archi. La @sec:spc-algorithm raggruppa questo grafo.

::: check chk:spc-graphs
1. Dimostra che $\sum_i d_i = \operatorname{vol} V = 2 \sum_{i < j} w_{ij}$.
2. Perché ogni vertice del grafo dei $k$ primi vicini ha grado almeno $k$, mentre un vertice del grafo reciproco può avere grado 0?
3. Per il grafo gaussiano, che cosa succede a $W$ per $\sigma \to 0$ e per $\sigma \to \infty$?
:::
