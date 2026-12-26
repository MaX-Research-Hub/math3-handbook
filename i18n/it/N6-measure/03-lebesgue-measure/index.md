---
title: "Misura esterna e costruzione della misura di Lebesgue"
source: content/N6-measure/03-lebesgue-measure/index.md
source_hash: "40f2be7d"
translator: agent
reviewed_by: ""
---

Quanto è lungo un insieme di numeri reali che non è un intervallo? La @fig:omeas-opening mostra un modo per scoprirlo. L'insieme $E$ è un intervallo con una successione di punti che si addensano verso $0.9$. Ricopriamo $E$ con intervalli aperti e sommiamo le loro lunghezze. Un intervallo dà un totale di $0.80$, due intervalli danno $0.70$ e un ricoprimento che mette un intervallo breve attorno a ogni punto dà $0.41$. Ogni ricoprimento migliore dà un totale minore, e nessun ricoprimento può scendere sotto $0.3$, la lunghezza dell'intervallo. Il totale migliore su tutti i ricoprimenti è la misura esterna di $E$, e questo capitolo la trasforma in misura di Lebesgue.

::: figure fig:omeas-opening {fig=n6-omeas-opening width=0.9}
L'insieme $E = [0.2, 0.5] \cup \{0.9 - 0.3 \cdot 2^{-n} : n \ge 0\} \cup \{0.9\}$ nella riga in basso, e tre ricoprimenti di $E$ con intervalli aperti. Dall'alto, i totali sono $0.8$, $0.7$ e $0.40875$. L'ultimo ricoprimento mette un intervallo di lunghezza $0.04 \cdot 2^{-n}$ attorno a ogni punto $0.9 - 0.3 \cdot 2^{-n}$ per $n \le 5$ e un intervallo di lunghezza $0.01$ attorno al resto. Intervalli più brevi attorno ai punti spingono il totale verso $0.3$.
:::

Il Capitolo 1 ha mostrato che non si può definire una lunghezza su tutti i sottoinsiemi di $\mathbb{R}$, e il Capitolo 2 ha dato il quadro: σ-algebre e misure. Questo capitolo lo riempie. La misura esterna assegna un numero a ogni insieme, ma non è additiva (@sec:omeas-outer). Il criterio di Carathéodory seleziona gli insiemi sui quali è additiva (@sec:omeas-caratheodory), e per gli intervalli questo dà la misura di Lebesgue su una σ-algebra che contiene gli insiemi di Borel (@sec:omeas-lebesgue, @sec:omeas-regularity). La stessa costruzione estende qualsiasi premisura (@sec:omeas-extension), dà una misura per ogni funzione crescente e continua a destra (@sec:omeas-stieltjes) e funziona in $\mathbb{R}^n$ (@sec:omeas-rn). L'ultima sezione dimostra l'esistenza della legge uniforme che P1 ha dato per buona (@sec:omeas-link-p1).

## Obiettivi

Dopo questo capitolo potrai:

- calcolare misure esterne a partire da ricoprimenti, e dimostrare che un intervallo ha misura esterna uguale alla sua lunghezza;
- dimostrare che gli insiemi che soddisfano il criterio di Carathéodory formano una σ-algebrache contiene gli insiemi di Borel;
- stringere un insieme misurabile tra un compatto e un aperto;
- estendere una premisura a una misura, e costruire la misura di Lebesgue-Stieltjes di una funzione crescente e continua a destra;
- contare quadrati diadici per stimare una misura nel piano, e confrontare la misura di Lebesgue con il contenuto di Jordan;
- dimostrare che la misura di Lebesgue è l'unica misura invariante per traslazioni su $\mathbb{R}^n$ con $m([0, 1]^n) = 1$.

## Prerequisiti

Dal Capitolo 2 servono le σ-algebre (@def:salg-sigma-algebra), gli insiemi di Borel (@def:salg-borel), le misure (@def:salg-measure) e la loro continuità lungo successioni monotone (@thm:salg-continuity), e gli insiemi di misura nulla (@def:salg-null-set). Da N3 servono gli insiemi di misura nulla (@def:leb-measure-zero) e il teorema per cui un intervallo non ha misura nulla (@thm:leb-interval-not-null). Servono inoltre l'insieme di Cantor «grasso» (@prop:leb-fat-cantor), l'insieme di Cantor (@def:cpt-cantor-set, @thm:cpt-cantor-set) e la funzione di Cantor (@prop:bv-cantor-function). Da N2 servono il teorema di Heine-Borel (@thm:heine-borel) e il contenuto di Jordan (@def:content-zero, @def:jordan-measurable). L'ultima sezione usa le funzioni di ripartizione e le funzioni quantile di P1 (@def:distribution-function, @def:quantile-function).
