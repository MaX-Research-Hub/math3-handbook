---
title: Riepilogo
source: content/D3-graph-theory/09-directed-graphs/summary.md
source_hash: "dd4857c6"
translator: agent
reviewed_by: ""
---

- Un grafo orientato privo di cicli orientati è aciclico, esattamente quando ha un ordine topologico. L'algoritmo di Kahn toglie le sorgenti una alla volta.
- Le componenti forti formano una partizione dei vertici e la condensazione è aciclica. L'algoritmo di Tarjan trova le componenti con una sola visita in profondità.
- Robbins: un grafo con almeno due vertici ha un'orientazione forte se e solo se è 2-connesso per archi.
- Un torneo è un'orientazione di $K_n$. È transitivo se e solo se è aciclico, se e solo se i suoi punteggi sono $0, 1, \dots, n - 1$.
- Rédei: ogni torneo ha un cammino hamiltoniano, e l'inserimento binario ne trova uno con circa $n \log_2 n$ partite. Camion: un torneo con almeno tre vertici ha un ciclo hamiltoniano se e solo se è forte. Moon: in un torneo forte ogni vertice appartiene a cicli di tutte le lunghezze da 3 a $n$.
- Landau: un vertice di punteggio massimo è un re. Gli interi $s_1 \le \dots \le s_n$ sono una successione di punteggi se e solo se $s_1 + \dots + s_k \ge \binom{k}{2}$ per ogni $k$, con uguaglianza per $k = n$.
- Gallai-Roy: ogni orientazione $D$ di $G$ soddisfa $\ell(D) \ge \chi(G) - 1$, e qualche orientazione raggiunge l'uguaglianza. La ricorrenza $a(G) = a(G - e) + a(G / e)$ per le orientazioni acicliche dimostra il teorema di Stanley.
- Un grafo orientato il cui grafo sottostante è connesso ha un circuito euleriano se e solo se $\deg^{+}(v) = \deg^{-}(v)$ in ogni vertice. Un circuito euleriano di $B(k, n)$ fornisce una successione di de Bruijn.
- Un grafo orientato aciclico ha esattamente un nucleo, e Richardson estende l'esistenza ai grafi privi di cicli orientati dispari. Chvátal-Lovász: ogni grafo orientato ha un seminucleo.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\deg^{+}(v)$ | il grado uscente di $v$ | @sec:dig-basics |
| $\deg^{-}(v)$ | il grado entrante di $v$ | @sec:dig-basics |
| $s(v)$ | il punteggio di $v$ in un torneo | @sec:dig-tournaments |
| $\ell(D)$ | la lunghezza massima di un cammino orientato di $D$, in archi | @sec:dig-gallai-roy |
| $B(k, n)$ | il grafo di de Bruijn | @sec:dig-de-bruijn |
