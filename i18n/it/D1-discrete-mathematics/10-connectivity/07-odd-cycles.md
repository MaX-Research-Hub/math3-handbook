---
title: Grafi bipartiti e cicli dispari
source: content/D1-discrete-mathematics/10-connectivity/07-odd-cycles.md
source_hash: "e1170422"
translator: agent
reviewed_by: ""
---

Nel Capitolo 9 un grafo è stato chiamato bipartito quando i suoi vertici si dividono in due classi e ogni arco va da una classe all'altra. Per dimostrare che un grafo è bipartito, indica le due classi. Per dimostrare che non lo è, serve un ostacolo, e questa sezione mostra che ne esiste sempre uno facile da indicare: un ciclo di lunghezza dispari.

## Il teorema

Colora di bianco e di nero le due classi di un grafo bipartito. Una passeggiata cambia colore a ogni passo, quindi una passeggiata chiusa ha un numero pari di passi. In particolare, un grafo bipartito non ha cicli dispari. Il viceversa è il teorema di questa sezione.

::: theorem thm:bipartite-odd-cycle (Grafi bipartiti e cicli dispari)
Un grafo è bipartito se e solo se non ha cicli di lunghezza dispari.
:::

::: proof
Abbiamo già dimostrato la condizione necessaria. Per la condizione sufficiente, supponi che $G$ non abbia cicli dispari. Basta dividere ogni componente connessa, poiché le classi delle componenti insieme danno le classi di $G$. Quindi sia $G$ connesso e fissa un vertice $s$. Metti da una parte i vertici $v$ con $d(s, v)$ pari e dall'altra quelli con $d(s, v)$ dispari.

Supponi che un arco $uv$ abbia entrambi gli estremi nella stessa classe, quindi $d(s, u)$ e $d(s, v)$ hanno la stessa parità. Prendi un cammino minimo da $s$ a $u$, l'arco $uv$ e un cammino minimo da $v$ di nuovo a $s$. Questa è una passeggiata chiusa di lunghezza $d(s, u) + 1 + d(s, v)$, che è dispari. Per la @prop:conn-odd-closed-walk essa contiene un ciclo dispari, una contraddizione. Quindi ogni arco unisce le due classi e $G$ è bipartito.
:::

::: lean thm:bipartite-odd-cycle
:::

La dimostrazione è un algoritmo. Esegui una visita in ampiezza da un vertice di ogni componente connessa e assegna a ogni vertice come colore la parità della sua distanza. Poi controlla ogni arco. Se nessun arco unisce due vertici dello stesso colore, la colorazione mostra che $G$ è bipartito. Se un arco $uv$ li unisce, allora $d(s, u) = d(s, v)$, poiché le distanze degli estremi di un arco differiscono al più di 1. Risali l'albero di ricerca da $u$ e da $v$ finché i due cammini non si incontrano in un vertice $w$. I due cammini sull'albero e l'arco $uv$ formano un ciclo di lunghezza $2(d(s, u) - d(s, w)) + 1$, che è dispari. La @fig:odd-cycle-bipartite mostra entrambi i casi.

::: figure fig:odd-cycle-bipartite {fig=d1-odd-cycle-bipartite width=0.75}
Due colori secondo la parità della distanza dal vertice superiore 0, scritti accanto a ogni vertice; i vertici a distanza dispari sono vuoti. Nel primo riquadro: ogni arco unisce un vertice vuoto e uno pieno, quindi il grafo è bipartito. Nel secondo: la corda unisce due vertici a distanza 1 e insieme ai cammini sull'albero verso 0 chiude il ciclo dispari colorato.
:::

La funzione `TwoColour` di `examples/D1/bfs` fa questo. Restituisce o una colorazione con due colori o un ciclo dispari, in tempo proporzionale a $n + m$. Entrambe le risposte possono essere verificate a mano, il che è una buona proprietà di un algoritmo: la risposta porta con sé la propria dimostrazione.

::: example ex:conn-bipartite-tests (Tre grafi)
L'ipercubo $Q_d$ è bipartito: le parole con un numero pari di 1 formano una classe. Il grafo di Petersen non lo è: i suoi cinque vertici esterni formano un ciclo di lunghezza 5. Il ciclo $C_n$ è bipartito esattamente quando $n$ è pari. In generale, un grafo che contiene un ciclo dispari non è bipartito, qualunque altra cosa contenga, poiché un sottografo di un grafo bipartito è bipartito.
:::

::: pitfall pit:conn-odd-closed-walk (Basta una passeggiata chiusa dispari)
Per dimostrare che un grafo non è bipartito puoi indicare qualsiasi passeggiata chiusa di lunghezza dispari, per la @prop:conn-odd-closed-walk. Ma non puoi indicare una passeggiata chiusa di lunghezza pari come prova che un grafo è bipartito: $K_3$ ha la passeggiata chiusa $(1, 2, 1)$ di lunghezza 2 e non è bipartito.
:::

::: check chk:conn-bipartite
1. Il grafo della @fig:walk-trail-path è bipartito? Indica le due classi o un ciclo dispari.
2. $K_4$ senza un arco è bipartito?
3. Un grafo connesso è bipartito. In quanti modi si possono dividere i suoi vertici in due classi?
:::
