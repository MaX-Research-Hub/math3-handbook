---
title: Riepilogo
source: content/D3-graph-theory/03-factors/summary.md
source_hash: "99276d98"
translator: agent
reviewed_by: ""
---

- Un fattore è un sottografo ricoprente. Un $k$-fattore è $k$-regolare: un 1-fattore è un accoppiamento perfetto e un 2-fattore è un insieme di cicli disgiunti che passano per tutti i vertici. Una fattorizzazione divide gli archi in fattori.
- $K_{2n}$ e ogni grafo bipartito regolare sono 1-fattorizzabili. Un grafo cubico con un ponte non lo è, poiché il ponte appartiene a ogni accoppiamento perfetto.
- Un grafo $r$-regolare, $(r - 1)$-connesso per archi con un numero pari di vertici ha ancora un accoppiamento perfetto quando gli si tolgono $r - 1$ archi qualsiasi. Quindi in un grafo cubico senza ponti ogni arco appartiene a un accoppiamento perfetto.
- Ogni grafo $2k$-regolare è 2-fattorizzabile, grazie a un circuito euleriano e a un accoppiamento perfetto in un grafo bipartito $k$-regolare. Gli zigzag di Walecki scompongono $K_{2k+1}$ in cicli hamiltoniani.
- Ogni grafo connesso privo di artigli con un numero pari di vertici ha un accoppiamento perfetto. I grafi delle linee sono privi di artigli.
- Il gadget di Tutte trasforma un $f$-fattore di $G$ in un accoppiamento perfetto di un grafo più grande $G_f$. Quindi l'algoritmo dei fiori trova gli $f$-fattori e il teorema di Tutte dà il teorema dell'$f$-fattore e la condizione di Erdős e Gallai sulle successioni di gradi.
