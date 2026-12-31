---
title: Coperture di archi e identità di Gallai
source: content/D3-graph-theory/02-general-matchings/07-gmat-gallai-identities.md
source_hash: "3ac9d80b"
translator: agent
reviewed_by: ""
---

In un accoppiamento cerchiamo molti archi senza vertici in comune. La domanda duale chiede pochi archi che tocchino tutti i vertici. Gallai dimostrò nel 1959 che un accoppiamento massimo risponde a entrambe le domande [@gallai1959].

::: definition def:gmat-edge-cover (Copertura di archi)
Sia $G$ un grafo senza vertici isolati. Una **copertura di archi** di $G$ è un insieme $L$ di archi tale che ogni vertice di $G$ è un estremo di un arco di $L$. Il numero di copertura di archi $\beta'(G)$ è la cardinalità minima di una copertura di archi.
:::

::: lean def:gmat-edge-cover
:::

Un grafo con un vertice isolato non ha coperture di archi, quindi la definizione lo esclude. Un arco copre due vertici, quindi $\beta'(G) \ge n/2$, con uguaglianza esattamente quando $G$ ha un accoppiamento perfetto. I quattro numeri $\alpha$, $\beta$, $\nu$ e $\beta'$ vanno a coppie, una per i vertici e una per gli archi.

::: theorem thm:gmat-gallai-identities (Identità di Gallai) {lean="none: Mathlib has the first identity as `isIndepSet_compl_iff_isVertexCover`, but has no matching number or edge cover number for the second"}
Per ogni grafo $G$ con $n$ vertici,
$$ \alpha(G) + \beta(G) = n . $$
Se $G$ non ha vertici isolati, allora vale anche
$$ \nu(G) + \beta'(G) = n . $$
:::

::: proof
Un insieme $S$ di vertici è indipendente esattamente quando il suo complemento è una copertura di vertici: un arco senza estremi nel complemento ha entrambi gli estremi in $S$. Quindi l'insieme indipendente massimo e la copertura di vertici minima hanno cardinalità con somma $n$.

Per la seconda identità, sia $M$ un accoppiamento massimo. Ciascuno dei $n - 2\nu$ vertici che $M$ non copre ha un arco, poiché non è isolato. Aggiungi un arco così per ciascuno di essi. Il risultato copre ogni vertice e ha $\nu + (n - 2\nu) = n - \nu$ archi, quindi $\beta' \le n - \nu$.

Viceversa, sia $L$ una copertura di archi minima. Se un arco di $L$ avesse entrambi gli estremi coperti da altri archi di $L$, potremmo toglierlo. Quindi nessun cammino con tre archi appartiene a $L$, e nemmeno un triangolo. Ogni componente del sottografo $(V, L)$ è una stella. Una foresta di stelle con $n$ vertici con $\beta'$ archi ha $n - \beta'$ componenti. Un arco da ogni componente dà un accoppiamento con $n - \beta'$ archi. Quindi $\nu \ge n - \beta'$.
:::

La dimostrazione è un algoritmo. Un accoppiamento massimo dell'@alg:gmat-blossom fornisce una copertura di archi minima con un tempo in più proporzionale a $n + m$. La @fig:gmat-edge-cover mostra il passo.

::: figure fig:gmat-edge-cover {fig=d3-gmat-edge-cover width=0.45}
Un accoppiamento massimo $\{05, 26, 34\}$ lascia scoperto solo il vertice 1. L'arco aggiunto $12$ dà una copertura di archi con $4 = 7 - 3$ archi, e nessun insieme di 3 archi copre i 7 vertici.
:::

In un grafo bipartito il teorema di Kőnig collega le due coppie.

::: proposition prop:gmat-konig-edge-cover (Teorema di Kőnig per le coperture di archi) {lean="none: rests on the Gallai identities and Kőnig's theorem for matchings"}
Se $G$ è bipartito e non ha vertici isolati, allora $\alpha(G) = \beta'(G)$.
:::

::: proof
Per il @thm:konig, $\nu(G) = \beta(G)$. Per il @thm:gmat-gallai-identities, $\alpha = n - \beta = n - \nu = \beta'$.
:::

A parole: in un grafo bipartito senza vertici isolati, l'insieme massimo di vertici a due a due non adiacenti ha la cardinalità dell'insieme minimo di archi che tocca tutti i vertici. Per il ciclo dispari $C_5$ i due numeri differiscono: $\alpha(C_5) = 2$ e $\beta'(C_5) = 3$. In generale la differenza è misurata dal difetto: $\beta'(G) = (n + \operatorname{def}(G))/2$ per il @thm:gmat-tutte-berge.

::: check chk:gmat-gallai-identities
1. Trova $\alpha$, $\beta$, $\nu$ e $\beta'$ per il cammino $P_5$ con 5 vertici.
2. Perché una copertura di archi minima non può contenere un triangolo?
3. Trova $\beta'(K_{1,k})$ e verifica il @thm:gmat-gallai-identities.
:::
