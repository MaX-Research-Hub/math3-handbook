---
title: Il lemma delle strette di mano
source: content/D1-discrete-mathematics/09-graphs/03-handshake-lemma.md
source_hash: "1ad71d5f"
translator: agent
reviewed_by: ""
---

Il Capitolo 1 ha contato le strette di mano a un incontro e ha scoperto che la somma dei conteggi è un numero pari. In linguaggio di grafi, le persone sono i vertici, le strette di mano sono gli archi e i conteggi sono i gradi. Questa sezione enuncia il risultato per i grafi, ne trae le conseguenze e poi pone la domanda inversa: quali liste di numeri sono i gradi di un grafo?

## La somma dei gradi

::: theorem thm:handshake (Lemma delle strette di mano)
In ogni grafo $G = (V, E)$,
$$ \sum_{v \in V} \deg(v) = 2 \lvert E \rvert . $$ {#eq:graph-handshake}
:::

::: proof
Conta le coppie $(v, e)$ con $v \in V$, $e \in E$ e $v \in e$, come nella @fig:handshake. Per un vertice fisso $v$ ci sono $\deg(v)$ archi di questo tipo, quindi il numero di coppie è la somma dei gradi. Per un arco fisso $e$ ci sono 2 vertici di questo tipo, i suoi due estremi, quindi il numero di coppie è $2 \lvert E \rvert$. I due conteggi coincidono per il [[double-counting|doppio conteggio]]. Questa è la dimostrazione della @prop:handshake-count con parole diverse.
:::

::: lean thm:handshake
:::

::: figure fig:handshake {fig=d1-handshake width=0.6}
Ogni arco ha due estremi, indicati dai segmenti corti e spessi. Un vertice di grado $d$ porta $d$ estremi, e il numero accanto a ogni vertice è il suo grado. I gradi hanno somma $2 + 3 + 2 + 2 + 4 + 1 = 14$, il doppio del numero 7 degli archi. I due vertici di grado dispari sono cavi.
:::

::: theorem thm:odd-degree-even (I gradi dispari vengono a coppie)
In ogni grafo il numero di vertici di grado dispari è pari.
:::

::: proof
Spezza la somma @eq:graph-handshake nei vertici di grado pari e nei vertici di grado dispari. Il totale è pari, e la parte relativa ai gradi pari è pari, quindi anche la parte relativa ai gradi dispari è pari. Una somma di numeri dispari è pari solo quando ha un numero pari di termini.
:::

::: lean thm:odd-degree-even
:::

Questi due risultati danno test rapidi per stabilire che un grafo non esiste. Un grafo con gradi $3, 3, 3, 3, 3, 3, 3$ avrebbe $21/2$ archi, quindi non esiste un grafo 3-regolare su 7 vertici. In generale, un grafo $k$-regolare su $n$ vertici ha $nk/2$ archi, quindi $nk$ deve essere pari.

::: corollary cor:graph-average-degree (Il grado medio)
Un grafo con $n \ge 1$ vertici e $m$ archi ha grado medio $2m/n$, e $\delta(G) \le 2m/n \le \Delta(G)$.
:::

::: proof
La media degli $n$ gradi è la loro somma divisa per $n$, che è $2m/n$ per il @thm:handshake. Una media è compresa tra il valore minimo e il valore massimo dei numeri.
:::

::: lean cor:graph-average-degree
:::

::: example ex:graph-polyhedron-faces (Vertici di un solido)
Un solido ha 12 vertici e in ogni vertice si incontrano 5 spigoli. Il grafo dei suoi vertici e spigoli è 5-regolare su 12 vertici, quindi ha $12 \cdot 5 / 2 = 30$ spigoli. È l'icosaedro. Un solido con 7 vertici e 3 spigoli in ogni vertice non esiste, per il conteggio qui sopra.
:::

## Sequenze dei gradi

Una lista $(d_1, d_2, \dots, d_n)$ di interi con $d_1 \ge d_2 \ge \dots \ge d_n \ge 0$ è [grafica]{.idx} quando è la sequenza dei gradi di un qualche grafo. Il lemma delle strette di mano dà una condizione: la somma deve essere pari. Una seconda condizione è $d_1 \le n - 1$, poiché un vertice ha al massimo $n - 1$ vicini. Queste due condizioni non bastano. La lista $(3, 3, 1, 1)$ ha somma pari e nessuna voce maggiore di 3, ma non è grafica. I due vertici di grado 3 sono adiacenti a tutti gli altri, quindi ciascuno degli ultimi due vertici ha almeno 2 vicini, non 1.

Havel nel 1955 e Hakimi nel 1962 trovarono un test che funziona sempre [@havel1955; @hakimi1962]. L'idea è di togliere un vertice di grado massimo e di vedere che cosa devono diventare gli altri gradi.

::: theorem thm:graph-havel-hakimi (Havel-Hakimi)
Sia $d_1 \ge d_2 \ge \dots \ge d_n \ge 0$ con $n \ge 2$ e $d_1 \le n - 1$. Sia $d'$ la lista di $n - 1$ numeri che si ottiene da $(d_2, \dots, d_n)$ sottraendo 1 a ciascuna delle prime $d_1$ voci $d_2, \dots, d_{d_1 + 1}$. Allora $d$ è grafica se e solo se $d'$ è grafica.
:::

::: proof
Supponi che $d'$ sia grafica, la sequenza dei gradi di un grafo $H$ sui vertici $v_2, \dots, v_n$, dove $v_i$ ha grado $d_i - 1$ per $2 \le i \le d_1 + 1$ e $d_i$ per $i > d_1 + 1$. Aggiungi un nuovo vertice $v_1$ e collegalo a $v_2, \dots, v_{d_1 + 1}$. Il nuovo grafo ha gradi $d_1, d_2, \dots, d_n$.

Viceversa, supponi che $d$ sia grafica. Tra tutti i grafi sui vertici $v_1, \dots, v_n$ con $\deg(v_i) = d_i$ per ogni $i$, scegli uno, $G$, in cui $v_1$ abbia nell'insieme $S = \{v_2, \dots, v_{d_1 + 1}\}$ il maggior numero possibile di vicini. Mostriamo che $N(v_1) = S$. In caso contrario, poiché $\lvert N(v_1) \rvert = d_1 = \lvert S \rvert$, esiste un vertice $v_i \in S$ che non è vicino di $v_1$ e un vertice $v_j \notin S$, $j \ge 2$, che è vicino di $v_1$. Poiché $i < j$, si ha $d_i \ge d_j$.

Sia $A = N(v_i) \setminus \{v_j\}$ e $B = N(v_j) \setminus \{v_i\}$. Se $v_i v_j$ è un arco, entrambi gli insiemi perdono un elemento, altrimenti nessuno dei due ne perde. In entrambi i casi $\lvert A \rvert - \lvert B \rvert = d_i - d_j \ge 0$. Il vertice $v_1$ sta in $B$ e non in $A$. Un insieme $A$ con almeno tanti elementi quanti $B$ non può essere un sottoinsieme di $B$ quando $B$ contiene un elemento fuori da $A$. Quindi esiste un vertice $w \in A \setminus B$: è adiacente a $v_i$, non adiacente a $v_j$, e diverso da $v_1$ e $v_j$.

Ora togli gli archi $v_1 v_j$ e $v_i w$, e aggiungi gli archi $v_1 v_i$ e $v_j w$. I due nuovi archi non esistevano prima, quindi il risultato è un grafo. Ciascuno dei vertici $v_1, v_i, v_j, w$ perde un arco e ne guadagna uno, quindi tutti i gradi restano invariati. Ma ora $v_1$ ha un vicino in più in $S$. Questo contraddice la scelta di $G$. Quindi $N(v_1) = S$, e $G - v_1$, il grafo senza $v_1$ e i suoi archi, ha sequenza dei gradi $d'$ dopo l'ordinamento.
:::

::: lean thm:graph-havel-hakimi
:::

Il teorema si trasforma in un algoritmo. Ordina la lista, togli la prima voce $k$, sottrai 1 alle successive $k$ voci e ripeti. La lista è grafica quando si arriva a una lista di zeri, e non lo è quando una voce diventa negativa o quando $k$ è maggiore del numero di voci rimaste.

::: algorithm alg:havel-hakimi (Una lista è grafica?)
1. ripeti:
2. $\quad$ ordina la lista in ordine decrescente
3. $\quad$ se la lista è vuota o la sua prima voce è 0, fermati: la lista è grafica
4. $\quad$ togli la prima voce $k$; se restano meno di $k$ voci, fermati: non è grafica
5. $\quad$ sottrai 1 a ciascuna delle prime $k$ voci; se una diventa negativa, fermati: non è grafica
:::

::: lean alg:havel-hakimi
:::

```go file=examples/D1/havelhakimi/havelhakimi.go region=havel-hakimi
for {
    sort.Sort(sort.Reverse(sort.IntSlice(d))) // the largest degree first
    if len(d) == 0 || d[0] == 0 {
        return true // no degree is left: the graph with no edges
    }
    k := d[0]
    d = d[1:] // take away a vertex of the largest degree k
    if k > len(d) {
        return false // too few other vertices
    }
    for i := 0; i < k; i++ {
        d[i]-- // join it to the k vertices of the next largest degrees
        if d[i] < 0 {
            return false
        }
    }
}
```

::: example ex:graph-hh-run (Due esecuzioni)
Prendi $(3, 3, 2, 2, 2)$. Togli 3 e sottrai 1 alle tre voci successive: $(2, 1, 1, 2)$, ordinata $(2, 2, 1, 1)$. Togli 2: $(1, 0, 1)$, ordinata $(1, 1, 0)$. Togli 1: $(0, 0)$. Tutti zeri, quindi la lista è grafica. Ora prendi $(4, 4, 4, 1, 1)$. Togli 4: $(3, 3, 0, 0)$. Togli 3: tre voci devono perdere 1, e due di esse sono 0, quindi ciascuna diventa $-1$. La lista non è grafica.
:::

La funzione `Realize` in `examples/D1/havelhakimi` segue gli stessi passi ma conserva i nomi dei vertici. Ogni passo aggiunge gli archi dal vertice tolto ai $k$ vertici che perdono 1, quindi la prima parte della dimostrazione costruisce il grafo. I test confrontano la risposta con la lista di tutti i grafi per $n \le 6$, e con il test di Erdős e Gallai dell'@exr:graph-erdos-gallai per $n \le 9$.

::: pitfall pit:graph-sort-each-step (Ordina a ogni passo)
Il teorema toglie un vertice di grado massimo e abbassa i più grandi tra i gradi rimasti. Dopo un passo la lista può non essere più ordinata, come $(2, 1, 1, 2)$ qui sopra, e va riordinata. Abbassare le voci sbagliate può trasformare una lista grafica in una lista non grafica.
:::

::: check chk:graph-handshake
1. Un grafo ha gradi $4, 3, 3, 2, 2, 2$. Quanti archi ha?
2. Esiste un grafo con 5 vertici di grado 3 e alcuni vertici di grado 2?
3. Esegui l'@alg:havel-hakimi su $(3, 3, 3, 3)$ e su $(3, 3, 1, 1)$.
:::
