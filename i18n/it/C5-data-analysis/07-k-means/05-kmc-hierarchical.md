---
title: Clustering gerarchico
source: content/C5-data-analysis/07-k-means/05-kmc-hierarchical.md
source_hash: "c090c5f0"
translator: agent
reviewed_by: ""
---

k-means richiede il numero $k$ prima di iniziare, e i suoi risultati per $k = 3$ e $k = 4$ possono non incastrarsi tra loro. Il **clustering gerarchico** costruisce una famiglia di partizioni annidate, una per ogni $k$, in cui ogni partizione deriva dalla successiva più fine unendo due cluster. Studiamo la forma agglomerativa. Parte da $n$ cluster di un punto ciascuno e unisce i due cluster più vicini, $n - 1$ volte, finché non resta un solo cluster.

## Criteri di collegamento

Per unire i cluster più vicini abbiamo bisogno di una dissimilarità $d(A, B)$ tra due cluster, costruita dalle distanze dei loro punti. Scrivi $a = |A|$ e $b = |B|$, e $\bar a$ e $\bar b$ per le medie dei punti di $A$ e $B$.

::: definition def:kmc-linkage (Criteri di collegamento)
Un **criterio di collegamento** fornisce la dissimilarità $d(A, B)$ di due cluster disgiunti e non vuoti. Con $e_{il} = \lVert x_i - x_l \rVert$:

1. collegamento singolo: $d(A, B) = \min \{ e_{il} : i \in A, \; l \in B \}$;
2. collegamento completo: $d(A, B) = \max \{ e_{il} : i \in A, \; l \in B \}$;
3. collegamento medio: $d(A, B) = \frac{1}{ab} \sum_{i \in A} \sum_{l \in B} e_{il}$;
4. collegamento di Ward: $d(A, B) = W(A \cup B) - W(A) - W(B)$, l'aumento della somma dei quadrati entro i cluster quando $A$ e $B$ si uniscono.
:::

::: lean def:kmc-linkage
:::

Il collegamento singolo guarda la coppia più vicina, quindi due cluster sono vicini quando una catena di punti li collega. Il collegamento completo guarda la coppia più lontana, quindi mantiene piccolo il diametro di ogni cluster. Il collegamento medio si colloca tra i due. Il collegamento di Ward prende l'obiettivo di k-means e unisce i due cluster la cui unione fa crescere meno $W$. Ogni unione ha un'altezza, la dissimilarità $d(A, B)$ dei due cluster che unisce.

::: proposition prop:kmc-ward (Il costo di un'unione di Ward)
Siano $A$ e $B$ due cluster disgiunti e non vuoti. Allora
$$ W(A \cup B) - W(A) - W(B) = \frac{a b}{a + b} \, \lVert \bar a - \bar b \rVert^2 . $$ {#eq:kmc-ward}
:::

::: proof
La media di $A \cup B$ è $m = (a \bar a + b \bar b)/(a + b)$. Applica l'@eq:kmc-mean ai punti di $A$ con $c = m$, e a quelli di $B$, e somma:
$$ W(A \cup B) = W(A) + W(B) + a \lVert \bar a - m \rVert^2 + b \lVert \bar b - m \rVert^2 . $$
Qui $\bar a - m = \frac{b}{a + b} (\bar a - \bar b)$ e $\bar b - m = -\frac{a}{a + b} (\bar a - \bar b)$. Quindi gli ultimi due termini sono $\frac{a b^2 + b a^2}{(a + b)^2} \lVert \bar a - \bar b \rVert^2 = \frac{ab}{a + b} \lVert \bar a - \bar b \rVert^2$.
:::

::: lean prop:kmc-ward
:::

Quindi il collegamento di Ward ha bisogno solo delle dimensioni e delle medie. Per due punti è $\frac12 e_{il}^2$. In generale il fattore $ab/(a + b)$ è compreso tra $\frac12 \min(a, b)$ e $\min(a, b)$, quindi un cluster grande paga di più per unirsi rispetto a uno piccolo alla stessa distanza. Le altezze di tutte le unioni danno come somma il $W$ di un solo cluster, il totale $T$ dell'@eq:kmc-total.

## L'aggiornamento di Lance-Williams

Dopo un'unione, un programma ha bisogno della dissimilarità del nuovo cluster da ogni altro cluster. Lance e Williams hanno trovato che i collegamenti comuni la forniscono a partire da tre valori precedenti [@lance1967].

::: theorem thm:kmc-lance-williams (L'aggiornamento di Lance-Williams)
Siano $A$, $B$ e $C$ cluster disgiunti e non vuoti con $a$, $b$ e $c$ punti. Per ogni collegamento della @def:kmc-linkage,
$$ d(A \cup B, C) = \alpha_A \, d(A, C) + \alpha_B \, d(B, C) + \beta \, d(A, B) + \gamma \, \lvert d(A, C) - d(B, C) \rvert , $$ {#eq:kmc-lance-williams}
con i seguenti coefficienti. Collegamento singolo: $\alpha_A = \alpha_B = \frac12$, $\beta = 0$, $\gamma = -\frac12$. Collegamento completo: $\alpha_A = \alpha_B = \frac12$, $\beta = 0$, $\gamma = \frac12$. Collegamento medio: $\alpha_A = \frac{a}{a + b}$, $\alpha_B = \frac{b}{a + b}$, $\beta = \gamma = 0$. Collegamento di Ward: $\alpha_A = \frac{a + c}{a + b + c}$, $\alpha_B = \frac{b + c}{a + b + c}$, $\beta = -\frac{c}{a + b + c}$, $\gamma = 0$.
:::

::: proof
Dimostriamo i casi del collegamento singolo e di Ward, e l'@exr:kmc-lance-williams chiede gli altri due. Scrivi $s = d(A, C)$ e $t = d(B, C)$.

Collegamento singolo: le coppie tra $A \cup B$ e $C$ sono le coppie tra $A$ e $C$ insieme a quelle tra $B$ e $C$. Quindi $d(A \cup B, C) = \min(s, t) = \frac12 s + \frac12 t - \frac12 \lvert s - t \rvert$.

Collegamento di Ward: sia $m$ la media di $A \cup B$ e $\bar c$ quella di $C$. Inserisci $a$ copie di $\bar a$ e $b$ copie di $\bar b$ nell'@eq:kmc-mean, con la media $m$ e il punto $\bar c$. Con il calcolo nella dimostrazione della @prop:kmc-ward questo dà
$$ a \lVert \bar a - \bar c \rVert^2 + b \lVert \bar b - \bar c \rVert^2 = \frac{ab}{a + b} \lVert \bar a - \bar b \rVert^2 + (a + b) \lVert m - \bar c \rVert^2 . $$
Per la @prop:kmc-ward, $(a + c) \, s = a c \lVert \bar a - \bar c \rVert^2$, $(b + c) \, t = b c \lVert \bar b - \bar c \rVert^2$ e $c \, d(A, B) = c \frac{ab}{a + b} \lVert \bar a - \bar b \rVert^2$. Quindi il numeratore del secondo membro dell'@eq:kmc-lance-williams è
$$ (a + c) s + (b + c) t - c \, d(A, B) = c (a + b) \lVert m - \bar c \rVert^2 . $$
Dividendo per $a + b + c$ si ottiene $\frac{(a + b) c}{a + b + c} \lVert m - \bar c \rVert^2 = d(A \cup B, C)$ per la @prop:kmc-ward.
:::

::: lean thm:kmc-lance-williams
:::

L'aggiornamento mostra anche che le altezze non diminuiscono mai. Siano $A$ e $B$ la coppia con la dissimilarità minore, quindi $s, t \ge d(A, B)$. Allora $\min(s, t)$, $\max(s, t)$ e una media pesata di $s$ e $t$ sono almeno $d(A, B)$. Per il collegamento di Ward il secondo membro è almeno $\frac{(a + c) + (b + c) - c}{a + b + c} \, d(A, B) = d(A, B)$. Quindi nessuna unione successiva è più bassa dell'ultima, e le unioni si possono disegnare come un albero con le altezze.

::: algorithm alg:kmc-agglomerative (Clustering agglomerativo con l'aggiornamento di Lance-Williams)
1. rendi attivi i cluster $\{1\}, \dots, \{n\}$, con $d(\{i\}, \{l\}) = e_{il}$, oppure $\frac12 e_{il}^2$ per il collegamento di Ward
2. per $t = 1, \dots, n - 1$:
3. | trova i due cluster attivi $A$ e $B$ con il minor $d(A, B)$
4. | registra l'unione di $A$ e $B$ all'altezza $h_t = d(A, B)$
5. | per ogni altro cluster attivo $C$: calcola $d(A \cup B, C)$ con l'@eq:kmc-lance-williams
6. | sostituisci $A$ e $B$ con il cluster attivo $A \cup B$
7. restituisci le unioni e le loro altezze
:::

La funzione `Agglomerative` del pacchetto `cluster` esegue questi passi, e la funzione `LanceWilliams` esegue il passo 5. La ricerca del passo 3 esamina tutte le coppie, quindi il programma richiede $O(n^3)$ operazioni e $O(n^2)$ di memoria.

```go file=examples/C5/cluster/hier.go region=kmc-lance-williams
switch link {
case Single:
    return 0.5*dAC + 0.5*dBC - 0.5*math.Abs(dAC-dBC)
case Complete:
    return 0.5*dAC + 0.5*dBC + 0.5*math.Abs(dAC-dBC)
case Average:
    return (a*dAC + b*dBC) / (a + b)
default: // Ward, with half squared distances
    return ((a+c)*dAC + (b+c)*dBC - c*dAB) / (a + b + c)
}
```

La partizione in $k$ cluster è lo stato dopo le prime $n - k$ unioni. La @fig:kmc-linkage mostra due strisce lunghe e un gruppo rotondo. Il collegamento singolo segue le catene di punti vicini lungo ogni striscia e trova i tre gruppi. Il collegamento completo e quello di Ward preferiscono cluster compatti, quindi tagliano le strisce in senso trasversale. Le stesse catene sono il punto debole del collegamento singolo quando pochi punti si trovano tra due gruppi. Una loro catena può unire i gruppi in un solo cluster, un effetto chiamato concatenamento.

::: figure fig:kmc-linkage {fig=c5-kmc-linkage width=0.95}
Due strisce di 50 punti ciascuna e un gruppo rotondo di 25 punti, suddivisi in tre cluster dal collegamento singolo (primo riquadro), dal collegamento completo (secondo) e dal collegamento di Ward (terzo). Il collegamento singolo trova i tre gruppi. Gli indici di Rand aggiustati rispetto ai gruppi sono 1, 0.206 e 0.298, e 0.322 per il collegamento medio.
:::

## Collegamento singolo e albero ricoprente minimo

La dissimilarità del collegamento singolo tra due cluster è l'arco più breve tra loro nel grafo completo sui punti, con le distanze $e_{il}$ come pesi. L'algoritmo di Kruskal aggiunge anch'esso a ogni passo l'arco più breve tra due componenti (@alg:kruskal). Gower e Ross hanno notato che i due metodi sono identici [@gower1969].

::: theorem thm:kmc-single-mst (Gower e Ross) {lean="none: Mathlib has no minimum spanning trees and no Kruskal algorithm, so no comparison with the merges of single linkage"}
Supponi che le distanze $e_{il}$ delle coppie di punti siano distinte. Siano $e_1, \dots, e_{n-1}$ gli archi che l'algoritmo di Kruskal aggiunge sul grafo completo sui punti con i pesi $e_{il}$, in quest'ordine. Formano un albero ricoprente minimo $F_{n-1}$ per il @thm:kruskal-correct. Allora l'unione $t$ del collegamento singolo unisce i due cluster che $e_t$ collega, all'altezza della sua lunghezza. Quindi i $k$ cluster del collegamento singolo sono le componenti di $F_{n-1}$ senza i suoi $k - 1$ archi più lunghi.
:::

::: proof
L'algoritmo di Kruskal aggiunge gli archi in ordine di lunghezza. Scrivi $F_t = \{e_1, \dots, e_t\}$. Dimostriamo per induzione su $t$ che dopo $t$ unioni i cluster del collegamento singolo sono le componenti della foresta $F_t$. Per $t = 0$ entrambi sono i punti singoli.

Supponi la tesi per $t - 1$. Il collegamento singolo unisce i due cluster uniti dall'arco più breve $e$ tra due componenti diverse di $F_{t-1}$, all'altezza della sua lunghezza. Per la scelta di $e$, ogni arco più breve di $e$ ha entrambi gli estremi in una componente di $F_{t-1}$. Inoltre $e$ viene dopo $e_{t-1}$: altrimenti l'algoritmo di Kruskal avrebbe incontrato $e$ quando le componenti erano più fini, con i suoi estremi separati, e l'avrebbe aggiunto. Gli archi tra $e_{t-1}$ ed $e$ chiudono cicli in $F_{t-1}$, quindi l'algoritmo li rifiuta e aggiunge $e = e_t$. Quindi i cluster dopo $t$ unioni sono le componenti di $F_t$.

Dopo $n - k$ unioni i cluster sono le componenti di $F_{n-k}$, l'albero $F_{n-1}$ privo dei suoi $k - 1$ archi più lunghi $e_{n-k+1}, \dots, e_{n-1}$.
:::

Quindi il collegamento singolo costa al massimo quanto un albero ricoprente minimo. L'algoritmo di Prim (@alg:prim) sul grafo completo richiede $O(n^2)$ operazioni, e la funzione `MSTCut` lo usa. La @fig:kmc-mst mostra l'albero tagliato.

::: figure fig:kmc-mst {fig=c5-kmc-mst width=0.95}
Trentasei punti, 12 attorno a ciascuno di $(0, 0)$, $(4, 0.5)$ e $(2, 3.5)$. Nel primo riquadro: l'albero ricoprente minimo del grafo completo con le distanze euclidee come pesi. Nel secondo riquadro: i due archi più lunghi, di lunghezze 2.201 e 2.019, sono tratteggiati, e le tre componenti rimaste hanno tre segni diversi. L'arco successivo ha lunghezza 0.934. Le componenti sono i tre gruppi e i tre cluster del collegamento singolo.
:::

## Il dendrogramma

Un **dendrogramma** disegna le unioni come un albero. I punti sono le foglie in basso. L'unione $t$ disegna una barra orizzontale all'altezza $h_t$ che unisce i due sottoalberi. Una linea orizzontale a un'altezza compresa tra $h_{n-k}$ e $h_{n-k+1}$ taglia l'albero nei $k$ cluster. Un lungo tratto verticale vuoto tra due altezze consecutive suggerisce un numero naturale di cluster.

La @fig:kmc-dendrogram mostra il collegamento di Ward sui 150 fiori di iris di Fisher, quattro misure in cm [@fisher1936; @anderson1935]. Le ultime cinque altezze sono 7.33, 11.75, 20.48, 75.65 e 526.42. Il taglio a tre cluster dà la tabella seguente.

| cluster | setosa | versicolor | virginica | dimensione |
| --- | --- | --- | --- | --- |
| 1 | 50 | 0 | 0 | 50 |
| 2 | 0 | 49 | 15 | 64 |
| 3 | 0 | 1 | 35 | 36 |

::: figure fig:kmc-dendrogram {fig=c5-kmc-dendrogram width=0.95}
Il dendrogramma del collegamento di Ward sui 150 fiori di iris. L'asse verticale è la radice quadrata dell'altezza, così che le unioni basse restino visibili. Sotto ogni foglia c'è il segno della sua specie: setosa un punto pieno, versicolor un punto vuoto, virginica una croce. La linea tratteggiata taglia l'albero in tre cluster, di 50, 64 e 36 fiori. La somma delle altezze è 681.37, la somma totale dei quadrati.
:::

Quindi 16 fiori sono collocati male. Gli altri collegamenti ne collocano male 48 (singolo), 24 (completo) e 14 (medio). La migliore di 20 esecuzioni di k-means ne colloca male anch'essa 16, con $W = 78.85$. Il taglio di Ward ha $W = 681.37 - 75.65 - 526.42 = 79.30$. Ogni unione del collegamento di Ward è la migliore al suo passo, ma una serie di unioni, ciascuna la migliore, può non dare la partizione migliore.

::: check chk:kmc-hierarchical
1. Quattro punti sulla retta si trovano in 0, 1, 3 e 7. Esegui a mano il collegamento singolo e quello completo, e fornisci le altezze delle unioni.
2. Due cluster hanno 2 e 3 punti, con le medie $(0, 0)$ e $(5, 0)$. Calcola la dissimilarità di Ward.
3. Per il @thm:kmc-single-mst, qual è l'altezza massima nel dendrogramma del collegamento singolo?
:::
