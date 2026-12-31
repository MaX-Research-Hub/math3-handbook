---
title: Alberi ricoprenti
source: content/D1-discrete-mathematics/11-trees/03-spanning-trees.md
source_hash: "154b7fa4"
translator: agent
reviewed_by: ""
---

Ogni grafo connesso contiene un albero che raggiunge tutti i suoi vertici. Questa sezione lo dimostra in due modi e mostra come trasformare un albero così in un altro.

::: definition def:spanning-tree (Albero ricoprente)
Un **albero ricoprente** di un grafo $G$ è un sottografo di $G$ che è un albero e contiene tutti i vertici di $G$.
:::

::: lean def:spanning-tree
:::

::: theorem thm:spanning-tree-exists (Esistenza degli alberi ricoprenti)
Un grafo ha un albero ricoprente se e solo se è connesso.
:::

::: proof
Un albero ricoprente è connesso e contiene tutti i vertici, quindi una passeggiata tra due vertici dell'albero è una passeggiata in $G$. Quindi un grafo con un albero ricoprente è connesso.

Sia $G$ connesso. Finché il grafo ha un ciclo, togli un arco di un ciclo. L'arco tolto non è un ponte (@prop:conn-bridge-cycle), quindi il grafo resta connesso. Il processo termina, poiché ci sono solo $m$ archi, e finisce con un grafo connesso su tutti i vertici e senza cicli.
:::

::: lean thm:spanning-tree-exists
:::

Una seconda dimostrazione costruisce direttamente l'albero. Esegui la visita in ampiezza da un vertice $s$ (@alg:bfs). Ogni vertice $v \ne s$ riceve un genitore, e gli $n - 1$ archi dai vertici ai loro genitori formano un sottografo $T$. Seguendo i genitori da $v$ si torna a $s$, poiché ogni passo diminuisce la distanza di 1. Quindi $T$ è connesso, con $n$ vertici e $n - 1$ archi, ed è un albero per il @thm:tree-characterizations. La visita in profondità dà un albero ricoprente nello stesso modo. La @fig:spanning-tree mostra che i due alberi possono essere diversi.

::: figure fig:spanning-tree {fig=d1-spanning-tree width=0.75}
Due alberi ricoprenti del cubo $Q_3$, colorati, con gli altri archi in grigio. Nel primo riquadro: l'albero della visita in ampiezza da $s$. Nel secondo: l'albero della visita in profondità da $s$, che è un cammino attraverso tutti e otto i vertici.
:::

Per un grafo non connesso, lo stesso ragionamento dà una [foresta ricoprente]{.idx}: un albero ricoprente in ogni componente connessa. La ricerca di `Components` in `examples/D1/bfs` ne trova una.

## Scambio di archi

Un grafo ha in generale molti alberi ricoprenti. Il fatto successivo mostra come passare da uno all'altro, un arco alla volta, ed è lo strumento per la sezione seguente.

::: proposition prop:tree-exchange (Scambio di archi)
Sia $T$ un albero ricoprente di $G$ e sia $e = uv$ un arco di $G$ che non appartiene a $T$. Allora $T + e$ ha esattamente un ciclo, formato da $e$ e dal cammino da $u$ a $v$ in $T$. Per ogni arco $f$ di questo ciclo, $T + e - f$ è un albero ricoprente di $G$.
:::

::: proof
Un ciclo di $T + e$ deve usare $e$, poiché $T$ non ne ha alcuno. Il resto del ciclo è un cammino da $v$ a $u$ in $T$ e, per il @thm:tree-characterizations, ce n'è esattamente uno. Sia $f$ un arco di questo ciclo. Allora $f$ non è un ponte di $T + e$ (@prop:conn-bridge-cycle), quindi $T + e - f$ è connesso. Ha $n$ vertici e $n - 1$ archi, quindi è un albero.
:::

::: lean prop:tree-exchange
:::

## Quanti?

Il numero degli alberi ricoprenti di $G$ si scrive $\tau(G)$. Un albero ha un solo albero ricoprente, sé stesso. In $C_n$ gli alberi ricoprenti sono $C_n$ con un arco tolto, quindi $\tau(C_n) = n$. La @sec:cayley-formula dimostra che $\tau(K_n) = n^{n-2}$.

::: example ex:tree-count-small (Alberi ricoprenti di un grafo piccolo)
Sia $G$ il grafo $K_4$ con un arco $xy$ tolto. Un albero ricoprente ha 3 dei 5 archi e ci sono $\binom{5}{3} = 10$ insiemi di 3 archi. Un insieme non funziona esattamente quando contiene un triangolo. $G$ ha due triangoli e ciascuno è un insieme di 3 archi. Quindi $\tau(G) = 10 - 2 = 8$.
:::

::: check chk:tree-spanning
1. Quanti alberi ricoprenti ha $K_{1,n}$? E il grafo formato da due triangoli con un vertice in comune?
2. Un grafo connesso ha 10 vertici e 14 archi. Quanti archi si devono togliere per ottenere un albero ricoprente?
3. Nella @fig:spanning-tree, trova un arco $e$ fuori dal primo albero e il ciclo che chiude. Quali archi $f$ si possono togliere in cambio?
:::
