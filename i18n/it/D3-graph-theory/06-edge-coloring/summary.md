---
title: Riepilogo
source: content/D3-graph-theory/06-edge-coloring/summary.md
source_hash: "1bfa6bf4"
translator: agent
reviewed_by: ""
---

- Una colorazione propria degli archi di $G$ è una colorazione dei vertici del grafo delle linee $L(G)$, quindi $\chi'(G) = \chi(L(G))$. L'algoritmo goloso dà $\Delta \le \chi' \le 2\Delta - 1$. Il teorema di Menger per gli archi è il teorema di Menger per i vertici in un grafo delle linee.
- Teorema di Kőnig: i grafi bipartiti hanno $\chi' = \Delta$. Un cammino alternato di due colori libera un colore, e la bipartizione tiene il cammino lontano dall'altro estremo dell'arco.
- Teorema di Vizing: i grafi semplici hanno $\chi' \le \Delta + 1$. Il passo di Misra e Gries colora un arco in più con un ventaglio, uno scambio lungo un cammino e una rotazione, e l'intero algoritmo richiede tempo $O(mn)$.
- Un grafo è di classe uno se $\chi' = \Delta$ e di classe due se $\chi' = \Delta + 1$. Un sottografo sovraccarico con lo stesso grado massimo obbliga alla classe due. Il grafo di Petersen è di classe due ed è lo snark più piccolo. Decidere la classe è NP-completo, anche per i grafi cubici.
- I multigrafi senza lacci hanno $\chi' \le \lfloor 3\Delta/2 \rfloor$, per Shannon, e $\chi' \le \Delta + \mu$, per Vizing. Il triangolo di Shannon mostra che la prima stima è la migliore possibile.
- Teorema di Tait: il teorema dei quattro colori vale se e solo se ogni grafo piano cubico senza ponti ha una colorazione di Tait. I colori sono le coppie non nulle di bit, e la somma dei colori di due facce è il colore dell'arco che le separa.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $L(G)$ | il grafo delle linee del grafo $G$ | @sec:ecol-line-graphs |
| $\mu(G)$ | la molteplicità del multigrafo $G$ | @sec:ecol-multigraphs |
