---
title: Ciò che il clustering non può fare
source: content/C5-data-analysis/07-k-means/07-kmc-limits.md
source_hash: "5136dd11"
translator: agent
reviewed_by: ""
---

La @sec:kmc-opening ha detto che il clustering non ha una risposta giusta. Kleinberg ha trasformato questo fatto in un teorema [@kleinberg2002].

## Teorema di impossibilità di Kleinberg

Sia $S$ un insieme di $n \ge 2$ punti. Una funzione di distanza su $S$ assegna a ogni coppia $i \ne j$ un numero $d(i, j) = d(j, i) > 0$, con $d(i, i) = 0$. Non è necessario che soddisfi la disuguaglianza triangolare. Una funzione di clustering $f$ associa a ogni funzione di distanza $d$ su $S$ una partizione $f(d)$ di $S$. Kleinberg chiese tre proprietà.

1. Invarianza di scala: $f(\alpha d) = f(d)$ per ogni $d$ e ogni $\alpha > 0$. Le unità della distanza non contano.
2. Ricchezza: ogni partizione di $S$ è $f(d)$ per un certo $d$. Nessuna partizione è esclusa a priori, incluso il numero di cluster.
3. Coerenza: sia $\Gamma = f(d)$ e sia $d'$ tale che $d'(i, j) \le d(i, j)$ per $i$ e $j$ nello stesso cluster di $\Gamma$, e $d'(i, j) \ge d(i, j)$ per $i$ e $j$ in cluster diversi. Allora $f(d') = \Gamma$. Stringere i cluster e allontanarli tra loro non li cambia.

::: theorem thm:kmc-kleinberg (Kleinberg)
Per $n \ge 2$, nessuna funzione di clustering su un insieme di $n$ punti è invariante di scala, ricca e coerente.
:::

::: lean thm:kmc-kleinberg
:::

Enunciamo il teorema senza dimostrazione, e l'@exr:kmc-kleinberg segue la dimostrazione. Kleinberg mostra che con il collegamento singolo e tre regole per fermare le unioni, due qualsiasi delle proprietà possono valere insieme. Fermarsi a $k$ cluster dà invarianza di scala e coerenza, ma non ricchezza, poiché il numero di cluster è fisso. Unire solo le coppie più vicine di un valore fisso $r$ dà ricchezza e coerenza, ma non invarianza di scala. Unire solo le coppie più vicine di $\alpha$ volte la distanza massima dà invarianza di scala e ricchezza, ma non coerenza.

Quindi ogni metodo rinuncia a una proprietà. Il k-means con un $k$ fisso non è ricco, e Kleinberg mostra inoltre che in generale non è coerente: allontanare i cluster può cambiare la partizione ottimale.

## Il k-means vuole cluster tondi

La distorsione del k-means segue dalla @prop:kmc-voronoi. Una partizione ottimale è la partizione di Voronoi delle sue medie, quindi i cluster sono separati da iperpiani e ogni cluster sta in una cella convessa. Cluster che si avvolgono l'uno nell'altro non possono comparire. La @fig:kmc-rings mostra due anelli, di 150 punti ciascuno, attorno a un centro. Il k-means con $k = 2$ taglia il piano con una retta passante per il centro, e ogni cluster prende metà di ogni anello.

::: figure fig:kmc-rings {fig=c5-kmc-rings width=0.95}
Due anelli di 150 punti ciascuno, di raggi 1 e 3, con rumore normale di deviazione standard 0.1 sul raggio. Nel primo riquadro: il k-means con $k = 2$ (il migliore di 20 esecuzioni) divide il piano in una metà sinistra e una destra, e i suoi due centri sono i punti grandi. L'indice di Rand aggiustato rispetto agli anelli è $-0.0012$. Nel secondo riquadro: il collegamento singolo tagliato a due cluster trova i due anelli, con indice 1.
:::

Questo non è un fallimento della ricerca. Le due metà hanno $W = 1005.77$, e i due anelli hanno un $W$ maggiore, poiché l'anello esterno ha una grande dispersione attorno alla sua media. Quindi è il problema del k-means stesso a preferire le metà. Il collegamento singolo trova gli anelli, poiché l'arco più lungo dell'albero ricoprente minimo, di lunghezza 1.4506, unisce gli anelli, e il successivo per lunghezza è 0.5145. Ma il collegamento singolo fallirebbe su due anelli uniti da pochi punti, per l'effetto concatenazione della @sec:kmc-hierarchical.

La somma dei quadrati ha una seconda distorsione. Conta ogni punto allo stesso modo, quindi un gruppo grande con grande dispersione paga molto di più di un gruppo piccolo e compatto. Quando i gruppi differiscono molto per dimensione o dispersione, il k-means spesso divide il gruppo grande e unisce il gruppo piccolo a una sua parte. I gruppi allungati falliscono nello stesso modo, come le strisce della @fig:kmc-linkage mostrarono per il collegamento di Ward.

Il Capitolo 8 di questo volume adatta una mistura di distribuzioni normali, in cui ogni cluster ha la propria dimensione, media e covarianza. L'algoritmo di Lloyd è il suo limite quando tutte le covarianze sono $\sigma^2 I$ con lo stesso piccolo $\sigma$. Il Capitolo 9 raggruppa i punti con gli autovettori di un grafo dei primi vicini, e trova gli anelli.

::: check chk:kmc-limits
1. Dimostra che fermare il collegamento singolo a $k$ cluster è invariante di scala.
2. Una partizione del k-means può avere due cluster i cui inviluppi convessi si sovrappongono? Usa la @prop:kmc-voronoi per una partizione ottimale.
3. Perché un $k$ fisso rende una funzione di clustering non ricca quando $n \ge 2$?
:::
