---
title: Cicli dispari e componenti dispari
source: content/D3-graph-theory/02-general-matchings/01-gmat-odd-components.md
source_hash: "a2d12261"
translator: agent
reviewed_by: ""
---

Gli accoppiamenti di D1 esistono in ogni grafo, ma la ricerca dei cammini aumentanti vista lì richiede un grafo bipartito. I cicli dispari ingannano la ricerca, e le componenti dispari bloccano gli accoppiamenti perfetti.

## Accoppiamenti massimi

Ricorda che un [[matching|accoppiamento]] $M$ di $G$ è un insieme di archi senza estremi comuni (@def:matching). Un vertice è coperto da $M$ quando è un estremo di un arco di $M$, e libero altrimenti. Un **accoppiamento massimo** di $G$ è un accoppiamento con il maggior numero di archi. Questo numero è il **numero di accoppiamento** $\nu(G)$. Un accoppiamento massimo può non essere unico, e un accoppiamento a cui non si può aggiungere nessun arco può non essere massimo.

Il teorema di Berge (@thm:berge) vale in ogni grafo: un accoppiamento $M$ è massimo se e solo se $G$ non ha un [[augmenting-path|cammino aumentante]] per $M$. Per trovare un accoppiamento massimo basta trovare cammini aumentanti. In un grafo bipartito la ricerca dell'@alg:bipartite-matching li trova. In un grafo qualsiasi può fallire, come mostra la @fig:gmat-odd-cycle.

::: figure fig:gmat-odd-cycle {fig=d3-gmat-odd-cycle width=0.5}
La ricerca di D1 sul ciclo di lunghezza 5 $r\,a\,b\,c\,d$ con il vertice aggiuntivo $f$ e $M = \{ab, cd\}$. Le frecce mostrano il suo ordine. Raggiunge $d$ per ultimo e si ferma, ma $r\,d\,c\,b\,a\,f$ è un cammino aumentante.
:::

La @fig:gmat-odd-cycle riprende l'esempio del @pit:match-odd-cycles. La ricerca da $r$ visita ogni vertice una volta. Raggiunge $a$ con un arco esterno a $M$, quindi può lasciare $a$ solo lungo l'arco $ab$ di $M$. Il cammino aumentante raggiunge $a$ con l'arco $ba$ di $M$ ed esce lungo $af$. In un grafo bipartito ogni vertice si trova in una posizione pari su ogni cammino alternato da $r$, oppure in una posizione dispari su tutti. Un ciclo dispari che passa per $r$ dà a ciascuno dei suoi vertici entrambe le posizioni. La @sec:gmat-blossom aggiusta la ricerca contraendo i cicli dispari.

## Componenti dispari e difetto

Una **componente dispari** di un grafo $H$ è una [[connected-component|componente]] di $H$ con un numero dispari di vertici, e $\operatorname{odd}(H)$ è il numero di componenti dispari di $H$. D1 ha dimostrato la condizione di Tutte @eq:match-tutte-condition per un grafo con un accoppiamento perfetto: ogni componente dispari di $G - S$ ha un vertice con il compagno in $S$. Lo stesso conteggio dà una stima per ogni accoppiamento.

::: definition def:gmat-deficiency (Difetto)
Per un insieme $S$ di vertici di un grafo $G$, sia $\operatorname{def}_G(S) = \operatorname{odd}(G - S) - \lvert S \rvert$. Il **difetto** di $G$ è
$$ \operatorname{def}(G) = \max_{S \subseteq V(G)} \bigl( \operatorname{odd}(G - S) - \lvert S \rvert \bigr) , $$
dove $S$ varia su tutti gli insiemi di vertici, incluso l'insieme vuoto.
:::

::: lean def:gmat-deficiency
:::

L'insieme vuoto dà $\operatorname{def}(G) \ge \operatorname{odd}(G) \ge 0$. La condizione di Tutte dice che $\operatorname{def}(G) = 0$.

::: proposition prop:gmat-deficiency-parity (Stima con il difetto)
Sia $G$ un grafo con $n$ vertici e sia $S$ un insieme di vertici.

1. $\operatorname{odd}(G - S) - \lvert S \rvert \equiv n \pmod 2$.
2. Ogni accoppiamento di $G$ lascia liberi almeno $\operatorname{odd}(G - S) - \lvert S \rvert$ vertici. Quindi $\nu(G) \le \bigl( n - \operatorname{def}(G) \bigr)/2$.
:::

::: proof
Il numero di vertici è $n = \lvert S \rvert + \sum_K \lvert K \rvert$, sommando sulle componenti $K$ di $G - S$. Modulo 2 la somma è $\operatorname{odd}(G - S)$ e $\lvert S \rvert \equiv -\lvert S \rvert$. Questo dà la prima parte.

Sia $M$ un accoppiamento. Se una componente dispari $K$ è coperta dagli archi di $M$ interni a $K$, allora $\lvert K \rvert$ è pari. Quindi ogni componente dispari ha un vertice che è libero o accoppiato a un vertice esterno a $K$. Quel vertice appartiene a $S$, poiché nessun arco unisce due componenti di $G - S$. Al più $\lvert S \rvert$ componenti dispari hanno un compagno in $S$, quindi almeno $\operatorname{odd}(G - S) - \lvert S \rvert$ di esse contengono un vertice libero. Un accoppiamento copre $2\lvert M \rvert$ vertici, quindi $2\lvert M \rvert \le n - \operatorname{def}_G(S)$ per ogni $S$.
:::

::: lean prop:gmat-deficiency-parity
:::

::: example
Nella @fig:gmat-opening l'insieme $S = \{s, t\}$ dà $\operatorname{odd}(G - S) - \lvert S \rvert = 4 - 2 = 2$. Quindi ogni accoppiamento lascia liberi almeno due studenti e $\nu(G) \le 5$. L'accoppiamento $\{sa, bc, de, tf, hi\}$ ha cinque archi, quindi $\nu(G) = 5$ e $\operatorname{def}(G) = 2$.
:::

La @sec:gmat-tutte-berge dimostra che la stima della proposizione è sempre raggiunta: per un certo insieme $S$ il conteggio è esatto.

::: check chk:gmat-odd-components
1. Calcola $\nu$ e $\operatorname{def}$ della stella $K_{1,3}$ e del cammino $P_5$.
2. Nella @fig:gmat-odd-cycle, quale accoppiamento si ottiene con lo scambio lungo il cammino $r\,d\,c\,b\,a\,f$?
3. Sia $n$ pari. Dimostra che $\operatorname{odd}(G - S)$ e $\lvert S \rvert$ hanno la stessa parità per ogni insieme $S$.
:::
