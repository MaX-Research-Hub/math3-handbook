---
title: I teoremi di Mantel e di Turán
source: content/D3-graph-theory/08-turan/index.md
source_hash: "fe0cac27"
translator: agent
reviewed_by: ""
---

Quanti archi può avere un grafo con $n$ vertici se non contiene triangoli? Dividi i vertici in due metà e unisci ogni vertice di una metà a ogni vertice dell'altra. Questo grafo ha $n^2/4$ archi e nessun triangolo, e Mantel dimostrò nel 1907 che nessun grafo fa di meglio. Turán pose la stessa domanda per $K_{r+1}$ al posto del triangolo. La risposta è il grafo della @fig:tur-opening e quelli come lui: dividi i vertici in $r$ parti di dimensioni quasi uguali e unisci ogni coppia di vertici in parti diverse.

::: figure fig:tur-opening {fig=d3-tur-opening width=0.42}
Il grafo di Turán $T_3(9)$: tre parti di tre vertici ciascuna, con tutti i 27 archi tra parti diverse. Non contiene $K_4$, e ogni grafo con nove vertici con più archi ne contiene uno.
:::

Questi due teoremi avviano la teoria dei grafi estremali. Per un grafo fissato $H$, il numero estremale $\operatorname{ex}(n, H)$ è il massimo numero di archi di un grafo con $n$ vertici che non contiene una copia di $H$. In questo capitolo calcoliamo $\operatorname{ex}(n, K_{r+1})$ in cinque modi, e poi vediamo che cosa succede vicino ai grafi estremali e per altri grafi $H$. La risposta dipende dal numero cromatico di $H$. Se $\chi(H) \ge 3$, il teorema di Erdős-Stone dà $\operatorname{ex}(n, H)$ a meno di un errore $o(n^2)$. Se $H$ è bipartito, il numero estremale è $o(n^2)$ e il suo ordine esatto è spesso sconosciuto.

## Obiettivi

Dopo questo capitolo potrai:

- dimostrare il teorema di Mantel in tre modi, con il caso di uguaglianza, e contare i triangoli al di sopra della stima;
- calcolare il grafo di Turán $T_r(n)$ e il suo numero di archi $t_r(n)$, e dimostrare il teorema di Turán per induzione e per simmetrizzazione di Zykov;
- dimostrare la disuguaglianza di Caro-Wei con un ordine casuale, e dedurne il teorema di Turán insieme al teorema di Motzkin-Straus;
- dimostrare che un grafo senza triangoli e con grado minimo superiore a $2n/5$ è bipartito;
- stimare $\operatorname{ex}(n, K_{s,t})$ con un doppio conteggio, e costruire grafi senza 4-cicli a partire da un piano proiettivo;
- enunciare il teorema di Erdős-Stone e usarlo per determinare $\operatorname{ex}(n, H)$ a meno di $o(n^2)$.

## Prerequisiti

Da D1 servono [[subgraph|sottografi]], [[clique|clique]] e [[independent-set|insiemi indipendenti]] con $\omega(G)$ e $\alpha(G)$ (@def:col-clique-independent), il complemento di un grafo (@def:complement-graph), [[complete-bipartite-graph|grafi bipartiti completi]] (@def:graph-complete-bipartite) e il criterio del ciclo dispari per i grafi bipartiti (@thm:bipartite-odd-cycle). Servono inoltre l'valore atteso di una variabile casuale, la sua linearità e il principio del primo momento (@thm:linearity-expectation-finite, @prop:dp-first-moment). Da A1 servono la disuguaglianza di Cauchy-Schwarz (@thm:cauchy-schwarz), le forme quadratiche (@def:quadratic-form) e i campi (@def:field). Dal Capitolo 5 servono i grafi privi di triangoli che richiedono molti colori (@cor:vcol-triangle-free) da confrontare con il teorema di stabilità.
