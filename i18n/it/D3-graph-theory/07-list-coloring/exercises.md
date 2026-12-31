---
title: Esercizi
source: content/D3-graph-theory/07-list-coloring/exercises.md
source_hash: "52ce73f7"
translator: agent
reviewed_by: ""
---

::: exercise exr:lcol-small {level=1 compute=true}
Trova il numero di scelta del cammino $P_4$, della stella $K_{1,4}$, dei cicli $C_4$ e $C_5$, del grafo completo $K_4$ e della ruota $W_4$ con quattro vertici sul bordo. Verifica i tuoi valori con `Choosable` in `examples/D3/listcolor`, con liste prese tra i colori $1, \dots, 5$.
:::

::: exercise exr:lcol-c4-lists {level=1}
Dai ai vertici del 4-ciclo $v_1 v_2 v_3 v_4$, nell'ordine, le liste $\{1, 2\}$, $\{2, 3\}$, $\{3, 4\}$, $\{4, 1\}$. Trova tutte le $L$-colorazioni.
:::

::: exercise exr:lcol-kernel-small {level=1}
Il grafo orientato $D$ ha i vertici $1, \dots, 5$ e gli archi $12$, $23$, $34$, $45$, $51$ e $13$. Trova tutti i nuclei di $D$. Il ciclo orientato di lunghezza 5 senza l'arco $13$ ha un nucleo?
:::

::: exercise exr:lcol-k33 {level=2}
Dimostra che $\operatorname{ch}(K_{3,3}) = 3$. Siano $A$ e $B$ i due lati, con liste di dimensione 3. Considera prima il caso in cui due liste di $A$ condividono un colore.
:::

::: exercise exr:lcol-k24 {level=2 compute=true}
Dimostra che $\operatorname{ch}(K_{2,4}) = 3$. Usa le liste della @sec:lcol-two-choosable per la stima dal basso e il numero di scelta per la stima dall\'alto. Poi verifica con `BadLists` che $K_{2,3}$ non ha liste cattive di dimensione 2.
:::

::: exercise exr:lcol-trees {level=2}
Dimostra che ogni albero con almeno un arco ha numero di scelta 2. Quali foreste sono 1-selezionabili?
:::

::: exercise exr:lcol-planar-bipartite {level=2}
Completa la dimostrazione del @cor:lcol-planar-bipartite.

1. Sia $G$ un grafo in cui ogni insieme $S$ di archi tocca almeno $|S|/2$ vertici. Costruisci un grafo bipartito con gli archi di $G$ su un lato e due copie di ogni vertice sull'altro lato. Usa il @thm:hall per mostrare che $G$ ha un'orientazione con tutti i gradi uscenti al più 2.
2. Dimostra che ogni sottografo euleriano di un'orientazione di un grafo bipartito ha un numero pari di archi.
:::

::: exercise exr:lcol-acyclic-kernel {level=2}
Sia $D$ un grafo orientato senza cicli orientati.

1. Dimostra che $D$ ha un vertice con grado uscente 0.
2. Dimostra che $D$ ha un nucleo. Parti dai vertici di grado uscente 0, e toglili insieme ai vertici da cui parte un arco verso di loro.
3. Deduci che $D$ è perfetta rispetto ai nuclei, e che il @thm:lcol-kernel-coloring contiene la stima golosa $\operatorname{ch}(G) \le \operatorname{col}(G)$.
:::

::: exercise exr:lcol-even-cycle-kernel {level=3}
Orienta un ciclo pari $C_{2n}$ lungo il ciclo. Dimostra che questa orientazione è perfetta rispetto ai nuclei, e deduci dal @thm:lcol-kernel-coloring una seconda dimostrazione del fatto che i cicli pari sono 2-selezionabili. Perché l'argomento non funziona per i cicli dispari?
:::

::: exercise exr:lcol-precolor {level=3}
Sia $G$ un grafo planare con liste di dimensione 5, e sia $v$ un vertice. Usa il @thm:lcol-thomassen per mostrare che ogni colore di $L(v)$ si estende a una $L$-colorazione di $G$. Poi sia $uv$ un arco, e dimostra che due colori diversi qualsiasi, uno da $L(u)$ e uno da $L(v)$, si estendono.
:::

::: exercise exr:lcol-many-sides {level=3}
Sia $k \ge 2$. Dimostra che $K_{k, k^k}$ non è $k$-selezionabile. Dai ai $k$ vertici del lato piccolo liste disgiunte $A_1, \dots, A_k$ di dimensione $k$, e dai a ogni vertice del lato grande uno dei $k^k$ insiemi che contengono esattamente un colore di ogni $A_i$.
:::

::: exercise exr:lcol-thomassen-paper {level=4}
Leggi l'articolo di Thomassen [@thomassen1994]. È breve. Confronta la sua dimostrazione con quella del @thm:lcol-thomassen, e spiega come riduce un grafo piano generale a una quasi-triangolazione.
:::

::: exercise exr:lcol-voigt-paper {level=4}
Leggi l'articolo di Voigt [@voigt1993]. Descrivi il suo grafo, conta i suoi vertici, e confrontalo con il grafo $H$ della @sec:lcol-voigt.
:::

::: exercise exr:lcol-galvin-paper {level=4}
Leggi l'articolo di Galvin [@galvin1995]. Spiega come la sua dimostrazione usa gli accoppiamenti stabili, e come si estende ai multigrafi bipartiti.
:::

::: exercise exr:lcol-alon-tarsi-paper {level=4}
Leggi Alon e Tarsi [@alon1992]. Enuncia il risultato sui polinomi che la loro dimostrazione usa, e spiega perché porta al @thm:lcol-alon-tarsi.
:::
