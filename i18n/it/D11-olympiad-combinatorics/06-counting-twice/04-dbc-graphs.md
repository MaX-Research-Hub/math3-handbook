---
title: Il conteggio nei grafi
source: content/D11-olympiad-combinatorics/06-counting-twice/04-dbc-graphs.md
source_hash: "9bf9753d"
translator: agent
reviewed_by: ""
---

Un grafo è un sistema di insiemi i cui insiemi sono i suoi archi, ciascuno di cardinalità 2. Il lemma delle strette di mano (@thm:handshake) è l'@eq:dbc-rows-columns per questo sistema: la somma dei gradi è il doppio del numero di archi. Questa sezione conta la configurazione appena più grande, un cammino con due archi.

## Ciliegie

In un grafo semplice, una ciliegia è un cammino $u - v - w$ con due archi $uv$ e $vw$, dove $u \ne w$. Il vertice $v$ è il suo centro, e $\{u, w\}$ è la sua coppia di estremi. L'ordine di $u$ e $w$ non conta, quindi $u - v - w$ e $w - v - u$ sono la stessa ciliegia. La @fig:dbc-cherries conta le ciliegie di un grafo in due modi.

::: figure fig:dbc-cherries {fig=d11-dbc-cherries}
Primo riquadro: un grafo su sei vertici, ogni vertice contrassegnato con $\binom{\deg(v)}{2}$, il numero di ciliegie con centro $v$. La ciliegia $1 - 0 - 5$ è più spessa. La somma delle etichette è $6 + 3 + 3 + 3 + 3 + 1 = 19$. Secondo riquadro: lo stesso grafo, con la coppia $\{1, 3\}$ e i suoi tre vicini comuni $0$, $2$ e $4$. Questa coppia dà gli estremi di tre ciliegie. Anche la somma dei vicini comuni di tutte le 15 coppie è 19.
:::

Per centri: un vertice $v$ di grado $\deg(v)$ è il centro di una ciliegia per ogni coppia di suoi vicini, quindi di $\binom{\deg(v)}{2}$ ciliegie. Per estremi: una coppia $\{u, w\}$ di vertici distinti dà gli estremi di una ciliegia per ogni vicino comune. Quindi
$$ \sum_{v} \binom{\deg(v)}{2} = \sum_{\{u, w\}} \lvert N(u) \cap N(w) \rvert , $$ {#eq:dbc-cherries}
dove $N(u)$ è l'insieme dei vicini di $u$, e la somma a destra è estesa alle $\binom{n}{2}$ coppie di vertici distinti. È l'@eq:dbc-pairs per il sistema formato dagli insiemi $N(v)$: l'insieme $N(v)$ contiene la coppia $\{u, w\}$ esattamente quando $v$ è un vicino comune.

Il primo membro dell'@eq:dbc-cherries dipende solo dai gradi, e il @lem:dbc-convex ne dà una stima dal basso. Il secondo membro è piccolo quando il grafo non ha cicli piccoli. Le due stime che seguono nascono da questa tensione.

## Nessun triangolo

::: example ex:dbc-mantel (Stima di Mantel)
Un grafo su $n$ vertici senza triangoli ha al più $n^2/4$ archi. Sia $e$ il numero di archi. Se $uv$ è un arco, allora $u$ e $v$ non hanno vicini comuni, perché un vicino comune chiuderebbe un triangolo. Quindi $N(u)$ e $N(v)$ sono disgiunti, e $\deg(u) + \deg(v) \le n$. Somma sugli $e$ archi:
$$ \sum_{uv} \bigl( \deg(u) + \deg(v) \bigr) \le n e . $$
Nel primo membro ogni vertice $v$ compare una volta per ciascuno dei suoi $\deg(v)$ archi, quindi il primo membro è $\sum_v \deg(v)^2$. Per la dimostrazione del @lem:dbc-convex e il lemma delle strette di mano, $\sum_v \deg(v)^2 \ge (\sum_v \deg(v))^2 / n = 4e^2/n$. Quindi $4e^2/n \le ne$, ed $e \le n^2/4$.
:::

La stima è ottimale per $n$ pari. Il grafo bipartito completo $K_{n/2, n/2}$ ha $n^2/4$ archi e nessun triangolo, perché un triangolo richiederebbe un ciclo dispari. L'@exr:dbc-mantel-sharp tratta il caso di $n$ dispari. W. Mantel dimostrò la stima nel 1907. La sua forma generale per grafi senza sottografi completi su $r$ vertici è il teorema di Turán, oggetto del Capitolo 8 di D3.

La dimostrazione contava ogni arco $uv$ con il peso $\deg(u) + \deg(v)$, e poi contava lo stesso totale per vertici. È l'@eq:dbc-swap per la tabella di vertici e archi, con il peso $\deg(v)$ nella casella di un vertice $v$ e di un arco per $v$.

## Nessun 4-ciclo

Un grafo ha un ciclo $u - w - v - w' - u$ di lunghezza 4 esattamente quando due vertici distinti $u$ e $v$ hanno due vicini comuni $w \ne w'$. Quindi un grafo senza 4-cicli ha $\lvert N(u) \cap N(w) \rvert \le 1$ per ogni coppia, e il secondo membro dell'@eq:dbc-cherries è al più $\binom{n}{2}$. Il grafo di Petersen della @fig:dbc-no-c4 è un esempio. Non ha cicli di lunghezza 3 né 4, e le sue 30 ciliegie hanno 30 coppie di estremi diverse.

::: figure fig:dbc-no-c4 {fig=d11-dbc-no-c4}
Il grafo di Petersen: dieci vertici di grado 3, quindici archi, e nessun ciclo di lunghezza 3 o 4. Le sue $10 \binom{3}{2} = 30$ ciliegie hanno estremi in 30 coppie diverse, tra le $\binom{10}{2} = 45$ coppie di vertici. I due vertici contrassegnati non sono adiacenti, e la ciliegia più spessa è l'unica che li unisce.
:::

::: proposition prop:dbc-no-c4 (Grafi senza 4-cicli)
Un grafo su $n$ vertici senza cicli di lunghezza 4 ha al più
$$ \frac{n}{4} \bigl( 1 + \sqrt{4n - 3} \bigr) $$
archi.
:::

::: proof
Sia $e$ il numero di archi, così che il grado medio è $d = 2e/n$ per il lemma delle strette di mano. Due vertici distinti hanno al più un vicino comune, quindi il secondo membro dell'@eq:dbc-cherries è al più $\binom{n}{2}$. Per il @lem:dbc-convex il primo membro è almeno $n \binom{d}{2}$. Così
$$ n \cdot \frac{d (d - 1)}{2} \le \frac{n (n - 1)}{2} , \qquad \text{cioè} \qquad d^2 - d - (n - 1) \le 0 . $$
Le radici di $t^2 - t - (n - 1)$ sono $\frac12 (1 \pm \sqrt{4n - 3})$ e $d$ è compresa tra loro. Quindi $d \le \frac12 (1 + \sqrt{4n - 3})$ ed $e = nd/2$ dà la stima.
:::

Per $n$ grande la stima è circa $\frac12 n^{3/2}$, molto meno degli $n^2/4$ archi che un grafo senza triangoli può avere. Per il grafo di Petersen, $n = 10$ dà la stima $\frac{10}{4}(1 + \sqrt{37}) \approx 17.7$, e il grafo ha 15 archi. I grafi costruiti dai punti e dalle rette di piani finiti, come il piano di Fano della Sezione 1, si avvicinano alla stima per $n$ grande. L'@exr:dbc-bipartite-c4 dimostra una stima analoga per grafi bipartiti, dove il grafo di incidenza del piano di Fano la raggiunge esattamente.

Lo stesso conteggio funziona per altre configurazioni. Se ogni coppia di vertici ha al più $s$ vicini comuni, il secondo membro dell'@eq:dbc-cherries è al più $s \binom{n}{2}$. L'@exr:dbc-imo1989 usa questo fatto con $s = 2$ per punti e circonferenze nel piano. Se la configurazione da evitare è il grafo bipartito completo $K_{t,t}$, allora le coppie diventano insiemi di $t$ vertici, e il conteggio dà la stima di Kővári, Sós e Turán (@exr:dbc-kst).

::: check chk:dbc-graphs
1. Conta le ciliegie del grafo del cubo $Q_3$, che ha 8 vertici, tutti di grado 3, per centri. Poi contale per estremi. Quali coppie di vertici hanno vicini comuni, e quante?
2. Verifica l'@eq:dbc-cherries per il ciclo $C_5$. Quante coppie di vertici non hanno vicini comuni?
3. Calcola la stima della @prop:dbc-no-c4 per $n = 5$, e trova un grafo su 5 vertici con 6 archi e nessun 4-ciclo.
:::
