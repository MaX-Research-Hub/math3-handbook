---
title: Riepilogo
source: content/D1-discrete-mathematics/11-trees/summary.md
source_hash: "a1c8b0ad"
translator: agent
reviewed_by: ""
---

- Un albero è un grafo connesso privo di cicli, e una foresta è un grafo privo di cicli (@def:tree, @def:forest). Una foresta con $n$ vertici e $c$ componenti ha $n - c$ archi.
- Sei descrizioni di un albero sono equivalenti: connesso e aciclico; cammini unici; connesso con $n - 1$ archi; aciclico con $n - 1$ archi; connesso con ogni arco ponte; aciclico e ogni nuovo arco chiude un ciclo (@thm:tree-characterizations).
- Un albero con almeno 2 vertici ha almeno 2 foglie (@def:leaf, @prop:tree-two-leaves). Togliendo una foglia resta un albero, e questo è il passo dell'induzione sugli alberi.
- Ogni grafo connesso ha un albero ricoprente (@def:spanning-tree, @thm:spanning-tree-exists). Un arco fuori da un albero ricoprente chiude un ciclo, e ogni arco di questo ciclo si può togliere in cambio.
- Un arco di peso minimo di un taglio appartiene a un albero ricoprente di peso minimo (@def:minimum-spanning-tree, @thm:cut-property). L'algoritmo di Kruskal prende gli archi dal più leggero al più pesante e conserva quelli che non chiudono alcun ciclo (@thm:kruskal-correct). Union-find con unione per dimensione e compressione dei cammini rende veloce il test (@alg:union-find). L'algoritmo di Prim fa crescere un albero usando un heap (@alg:prim).
- Un albero con radice ha un genitore per ogni vertice tranne la radice (@def:rooted-tree). Gli alberi binari con $n$ vertici sono contati dal numero di Catalan $C_n$, e un albero binario con $n$ vertici ha altezza almeno $\log_2(n + 1) - 1$.
- Il codice di Prüfer è una parola di lunghezza $n - 2$ in cui ogni vertice $v$ compare $\deg v - 1$ volte (@def:pruefer-code, @prop:tree-code-degree). È una biiezione, quindi ci sono $n^{n-2}$ alberi su $n$ vertici etichettati (@thm:cayley-formula).
- Il teorema matrice-albero conta gli alberi ricoprenti di un grafo qualsiasi con un determinante della sua matrice laplaciana.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\tau(G)$ | il numero di alberi ricoprenti di un grafo $G$ | @sec:spanning-trees |
