---
title: Riepilogo
source: content/D3-graph-theory/12-kuratowski/summary.md
source_hash: "ef293ab8"
translator: agent
reviewed_by: ""
---

- Il duale $G^{*}$ di un grafo piano connesso ha un vertice in ogni faccia e un arco che attraversa ogni arco di $G$. Ha $f$ vertici, $m$ archi e $n$ facce, e un ponte di $G$ dà un laccio di $G^{*}$. Una triangolazione piana con $n$ vertici ha $3n - 6$ archi, e per $n \ge 4$ è 3-connessa.
- $H$ è un minore topologico di $G$ se $G$ contiene una suddivisione di $H$, e un minore se $H$ si ottiene per eliminazioni e contrazioni. Un minore topologico è un minore. Per $K_{3,3}$ vale il viceversa, e un minore $K_5$ dà una suddivisione di $K_5$ o di $K_{3,3}$. I grafi planari sono chiusi per minori.
- Teorema di Kuratowski: un grafo è planare se e solo se non contiene suddivisioni di $K_5$ o $K_{3,3}$. Dimostrazione di Thomassen: un controesempio minimo è 3-connesso, esiste un arco $e$ tale che $G/e$ è 3-connesso, e un disegno di $G/e$ si estende a $G$ a meno che appaia un sottografo di Kuratowski. Il teorema di Wagner è lo stesso enunciato con i minori.
- Teorema di Tutte: fissa un ciclo di faccia di un grafo planare 3-connesso su un poligono convesso e metti ogni altro vertice nella media dei suoi vicini. Il sistema lineare ha un'unica soluzione, ed è un disegno convesso. Da questo segue il teorema di Fáry: ogni grafo planare ha un disegno con archi rettilinei.
- Il test di Demoucron, Malgrange e Pertuiset aggiunge un cammino alla volta di un frammento, in una faccia che lo ammette, e preferisce un frammento con una sola faccia ammissibile. Decide la planarità in tempo polinomiale. Togliendo gli archi finché il grafo resta non planare si ottiene un sottografo di Kuratowski come certificato.
- Il teorema dei quattro colori è dimostrato con un insieme inevitabile di configurazioni riducibili. Lo scaricamento parte dalle cariche $\deg(v) - 6$, la cui somma è $-12$. Teorema di Wernicke: una triangolazione con grado minimo 5 ha un arco con gradi 5 e 5, oppure 5 e 6.
- Un sistema di rotazione dà i giri di faccia e il genere $g = (2 - n + m - f)/2$, un intero non negativo. I grafi di genere $g \ge 1$ sono $H(g)$-colorabili, e $K_{H(g)}$ mostra che questa stima è la migliore possibile, per il teorema di Ringel e Youngs. $K_7$ sta sul toro.
- La dimostrazione di Gonthier del teorema dei quattro colori è verificata da Coq. Definisce le carte planari con la formula di Eulero e verifica le configurazioni con un calcolo dentro la dimostrazione.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $G^{*}$ | il duale di un grafo piano $G$, con un vertice in ogni faccia di $G$ e un arco che attraversa ogni arco di $G$ | @sec:kur-plane-graphs |
| $G/e$ | il grafo $G/e$ che si ottiene contraendo l'arco $e$ di $G$ | @sec:kur-kuratowski |
| $\gamma(G)$ | il genere di un grafo connesso $G$, il genere minimo di un sistema di rotazione di $G$ | @sec:kur-heawood |
| $H(g)$ | il numero di Heawood del genere $g$, la parte intera inferiore di $(7 + \sqrt{1 + 48g})/2$ | @sec:kur-heawood |
