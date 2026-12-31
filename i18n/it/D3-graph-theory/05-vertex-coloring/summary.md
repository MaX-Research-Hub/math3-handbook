---
title: Riepilogo
source: content/D3-graph-theory/05-vertex-coloring/summary.md
source_hash: "ac87a82f"
translator: agent
reviewed_by: ""
---

- Le stime $\omega(G) \le \chi(G)$ e $n/\alpha(G) \le \chi(G) \le \Delta(G) + 1$ vengono da D1. L'ordine con il più piccolo per ultimo dà $\chi(G) \le \operatorname{col}(G) = 1 + \max_H \delta(H)$. I grafi di intervalli hanno $\chi = \omega$, grazie alla colorazione golosa nell'ordine degli estremi sinistri.
- Teorema di Brooks: un grafo connesso che non è completo né un ciclo dispari ha $\chi \le \Delta$. La dimostrazione di Lovász colora per primi due vicini non adiacenti di $x$ e per ultimo $x$.
- Il grafo di Mycielski $M(G)$ ha $\chi(M(G)) = \chi(G) + 1$ e $\omega(M(G)) = \omega(G)$. Esistono quindi grafi privi di triangoli con numero cromatico arbitrario.
- Teorema di Erdős: per ogni $k$ e $g$ esiste un grafo con calibro maggiore di $g$ e $\chi > k$. La dimostrazione elimina un vertice da ogni ciclo breve di un grafo casuale.
- Un grafo $k$-critico ha $\delta \ge k - 1$, nessuna clique separante ed è $(k - 1)$-connesso per archi. L'unione di Hajós mantiene $\chi \ge k$ e costruisce tutti i grafi con $\chi \ge k$.
- Il polinomio cromatico soddisfa $P(G, k) = P(G - e, k) - P(G/e, k)$. È monico di grado $n$, con $-m$ come secondo coefficiente e coefficienti a segno alternato. Gli alberi danno $k(k - 1)^{n-1}$ e i cicli danno $(k - 1)^n + (-1)^n (k - 1)$.
- Un grafo è perfetto se $\chi(H) = \omega(H)$ per ogni sottografo indotto $H$. I grafi bipartiti, i loro complementi e i grafi cordali sono perfetti. Un grafo è cordale se e solo se ha un ordine di eliminazione perfetta, e la visita in ampiezza lessicografica ne trova uno.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{col}(G)$ | il numero di colorazione del grafo $G$ | @sec:vcol-degeneracy |
| $g(G)$ | il calibro del grafo $G$ | @sec:vcol-mycielski |
| $M(G)$ | il grafo di Mycielski di $G$ | @sec:vcol-mycielski |
| $P(G, k)$ | il polinomio cromatico di $G$ in $k$ | @sec:vcol-chromatic-polynomial |
