---
title: Quando l'invariante dice tutto
source: content/D11-olympiad-combinatorics/02-invariants/06-ivt-complete.md
source_hash: "b39c1e99"
translator: agent
reviewed_by: ""
---

Un invariante dimostra che alcuni stati non possono essere raggiunti. Non dimostra che gli altri stati lo siano. Due stati con lo stesso valore dell'invariante possono comunque appartenere a componenti diverse del grafo degli stati, e allora c'è un invariante più fine da trovare. Diciamo che un invariante è completo quando dice tutto: due stati con lo stesso valore appartengono sempre alla stessa componente. Per dimostrare che un invariante è completo, bisogna dare delle mosse.

In questa sezione le mosse si possono sempre annullare. Allora il grafo degli stati si spezza in componenti, e «appartiene alla stessa componente» è una [[equivalence-relation|relazione di equivalenza]]. Un invariante è costante su ogni componente, quindi ciascuno dei suoi valori è unione di componenti intere. L'invariante è completo quando ogni valore è esattamente una componente.

## Di nuovo le lampade

Torna alla fila di $n \ge 3$ lampade della Sezione 2, tutte spente all'inizio. Per la @prop:ivt-lamps, uno stato con $c_0 + c_1$ o $c_1 + c_2$ dispari non può essere raggiunto. Il viceversa vale.

::: proposition prop:ivt-lamps-complete (L'invariante delle lampade è completo)
In una fila di $n \ge 3$ lampade, tutte spente all'inizio, con le mosse della @prop:ivt-lamps, uno stato può essere raggiunto se e solo se $c_0 + c_1$ e $c_1 + c_2$ sono entrambi pari. Esistono $2^{n-2}$ stati così.
:::

::: proof
Una mossa fatta due volte non cambia niente, quindi ogni mossa si può annullare. Basta prendere uno stato $s$ con entrambe le somme pari e passare da $s$ allo stato con tutte le lampade spente.

Passa da sinistra a destra. Per $k = 1, 2, \dots, n - 2$ a turno, se la lampada $k$ è accesa, fai la mossa che cambia lo stato delle lampade $k$, $k + 1$, $k + 2$. Così la lampada $k$ si spegne e non tocchi più quelle alla sua sinistra. Dopo la passata le lampade da 1 a $n - 2$ sono spente, e solo le lampade $n - 1$ e $n$ possono essere accese.

Le due somme sono ancora pari. Le lampade $n - 1$ e $n$ hanno numeri consecutivi, quindi appartengono a classi diverse modulo 3. Se una di esse è accesa, un conteggio è 1 e gli altri due sono 0. Se sono entrambe accese, due conteggi sono 1 e il terzo è 0. In ogni caso una delle due somme è dispari. Quindi entrambe le lampade sono spente, e la passata ha raggiunto lo stato con tutte le lampade spente.

Per il conteggio, la passata dice di più. Lo stato raggiunto da tutte spente dipende solo da quali delle $n - 2$ mosse sono state fatte un numero dispari di volte, poiché l'ordine delle mosse non conta. Scelte diverse danno stati diversi, perché la passata da uno stato recupera la scelta: la lampada $k$ è accesa al passo $k$ esattamente quando la mossa $k$ è stata scelta. Quindi ci sono $2^{n-2}$ stati raggiungibili.
:::

L'invariante assume 4 valori, quindi suddivide i $2^n$ stati in 4 classi di $2^{n-2}$ stati ciascuna, e ogni classe è una componente.

## Il gioco dell'8

Il gioco dell'8 è il gioco del 15 su una scacchiera tre per tre, con le tessere da 1 a 8 e uno spazio vuoto. La dimostrazione del @thm:ivt-fifteen funziona su questa scacchiera senza modifiche. Leggi la scacchiera come un elenco di 9 voci con lo spazio vuoto indicato da 9, e sia $d$ la distanza dello spazio vuoto dall'angolo in basso a destra. Allora la parità di $\operatorname{inv} + d$ è un invariante. Divide le $9! = 362880$ disposizioni in due metà di 181 440 ciascuna.

L'invariante è completo? Il grafo degli stati è abbastanza piccolo da poter essere esplorato al calcolatore. Una [[breadth-first-search|visita in ampiezza]] dalla posizione risolta trova ogni posizione raggiungibile, insieme al numero minimo di mosse per ciascuna.

::: algorithm alg:ivt-bfs-states (Visita in ampiezza di un grafo degli stati)
1. Registra lo stato iniziale con distanza 0 e mettilo in una coda
2. Finché la coda non è vuota, prendi lo stato $p$ in testa
3. Per ogni stato $q$ ottenibile da $p$ con una mossa e non ancora registrato, registra $q$ con la distanza di $p$ più 1 e metti $q$ in fondo alla coda
4. Restituisci gli stati registrati con le loro distanze
:::

Il programma examples/D11/puzzle fa questo per il gioco dell'8, con una posizione memorizzata come un array di 9 interi piccoli e 0 per lo spazio vuoto.

```go file=examples/D11/puzzle/puzzle.go region=bfs
dist := map[Position]int{start: 0}
queue := []Position{start}
for len(queue) > 0 {
    p := queue[0]
    queue = queue[1:]
    for _, q := range Moves(p) {
        if _, seen := dist[q]; !seen {
            dist[q] = dist[p] + 1 // q is new: one move further than p
            queue = append(queue, q)
        }
    }
}
return dist
```

La ricerca registra 181 440 posizioni, e i suoi test verificano che il test di parità coincide con la ricerca su tutte le $9!$ disposizioni. Quindi le posizioni risolvibili sono esattamente quelle con $\operatorname{inv} + d$ pari, e l'invariante è completo. L'altra metà è anch'essa una componente: rinominare le tessere 1 e 2 trasforma le mosse di una metà nelle mosse dell'altra. La @fig:ivt-eight-puzzle mostra le due metà e le distanze all'interno della metà risolvibile.

::: figure fig:ivt-eight-puzzle {fig=d11-ivt-eight-puzzle}
Il gioco dell'8. Primo riquadro: le $9!$ disposizioni si dividono in due classi di 181 440, e solo una classe raggiunge la scacchiera risolta. Secondo riquadro: il numero di posizioni risolvibili a ogni distanza dalla scacchiera risolta. La distanza massima è di 31 mosse, e due posizioni ne richiedono tante.
:::

Una ricerca al calcolatore dimostra la completezza per una scacchiera. Per la scacchiera quattro per quattro il grafo degli stati ha $16!/2$, circa $10^{13}$, posizioni in ogni classe, e una dimostrazione richiede mosse che funzionino in generale. Johnson e Story le hanno trovate nel 1879, e l'@exr:ivt-fifteen-solvable le chiede.

## Sassi su una griglia

L'ultimo esempio è il Problema 4 delle Olimpiadi di Matematica degli Stati Uniti del 2015 [@usamo2015]. Chiede il numero di componenti di un grafo degli stati, quindi richiede sia un invariante sia la dimostrazione che l'invariante è completo.

::: example ex:ivt-stones (USAMO 2015, Problema 4)
Steve impila $m \ge 1$ sassi, tutti uguali, sulle caselle di una griglia $n \times n$, e una casella può contenere un numero qualsiasi di sassi. Una mossa sceglie quattro caselle agli angoli di un rettangolo, nelle posizioni $(i, k)$, $(i, l)$, $(j, k)$, $(j, l)$ con $i < j$ e $k < l$. Prende un sasso da ciascuno di due angoli opposti e ne mette uno su ciascuno degli altri due angoli. Due impilamenti sono equivalenti se una successione di mosse conduce dall'uno all'altro. Quanti impilamenti ci sono che non sono equivalenti tra loro?
:::

Una mossa toglie un sasso dalla riga $i$ e ne mette uno nella riga $i$, e lo stesso vale per la riga $j$ e per le colonne $k$ e $l$. Quindi il numero di sassi in ogni riga e in ogni colonna è un invariante. Scrivi $r_1, \dots, r_n$ per le somme di riga e $s_1, \dots, s_n$ per le somme di colonna.

Le somme di riga sono $n$ numeri, ciascuno almeno 0, con somma $m$. Per il metodo stelle e barre, il @thm:stars-and-bars, esistono $\binom{m + n - 1}{n - 1}$ elenchi così, e lo stesso vale per le somme di colonna. Ogni coppia di elenchi si realizza. Scrivi la riga di ogni sasso in un elenco: la riga 1 ripetuta $r_1$ volte, poi la riga 2 ripetuta $r_2$ volte, e così via. Scrivi le colonne nello stesso modo. Metti il $t$-esimo sasso sulla casella data dalla $t$-esima voce di ogni elenco. Quindi l'invariante assume $\binom{m + n - 1}{n - 1}^2$ valori.

Resta da dimostrare che l'invariante è completo. Siano $P$ e $Q$ impilamenti con le stesse somme di riga e di colonna. Scrivi $P(i, k)$ per il numero di sassi sulla casella $(i, k)$, e sia $D = P - Q$, casella per casella. Ogni riga e ogni colonna di $D$ ha somma 0.

Se $D$ non è tutto 0, qualche casella $(i, k)$ ha $D(i, k) > 0$. La riga $i$ di $D$ ha somma 0, quindi ha una casella $(i, l)$ con $D(i, l) < 0$. La colonna $l$ ha somma 0, quindi ha una casella $(j, l)$ con $D(j, l) > 0$. Allora $j \ne i$ e $l \ne k$, e le quattro caselle $(i, k)$, $(i, l)$, $(j, k)$, $(j, l)$ sono gli angoli di un rettangolo. Poiché $P \ge D$ su ogni casella, $P$ ha un sasso su $(i, k)$ e su $(j, l)$. Sposta un sasso da ciascuno di essi a $(i, l)$ e $(j, k)$.

Questa mossa abbassa $D(i, k)$ e $D(j, l)$ di 1, ed entrambi erano positivi. Alza $D(i, l)$ di 1, ed era negativo. Quindi la somma di $\lvert D \rvert$ su tutte le caselle cala di 3 su queste caselle e cresce al più di 1 su $(j, k)$: cala di almeno 2. Ripeti. La somma non può calare all'infinito, quindi dopo un numero finito di mosse $D$ è tutto 0 e $P$ è diventato $Q$.

Quindi la risposta è $\binom{m + n - 1}{n - 1}^2$. La dimostrazione di completezza ha usato una quantità che cala a ogni passo, la somma di $\lvert D \rvert$. Una quantità così è un monovariante, e il Capitolo 3 tratta di questo.

::: check chk:ivt-complete
1. In una fila di 6 lampade, tutte spente all'inizio, riesci a raggiungere lo stato con le lampade 2 e 3 accese? Lo stato con le lampade 1, 2, 4 e 5 accese? Dai le mosse quando puoi.
2. Prendi $m = n = 2$ nel problema dei sassi. Elenca le 9 classi per le loro somme di riga e di colonna.
3. Un gioco dell'8 mostra la scacchiera risolta con le tessere 7 e 8 scambiate. Si può risolvere?
:::
