---
title: "Lo stesso passo: progressioni aritmetiche"
source: content/S20-sequences-and-series/02-arithmetic-sequences/index.md
source_hash: "b35391d5"
translator: agent
reviewed_by: ""
---

Un teatro ha 30 file di sedili. La fila 1, davanti, ha 20 sedili, e ogni fila ha 2 sedili in più rispetto alla fila che la precede. Quanti sedili ha la fila 30? C'è una fila con esattamente 50 sedili? C'è una fila con 51 sedili?

::: figure fig:ari-opening {fig=s20-ari-opening width=1}
Le prime cinque file del teatro, viste dall'alto. Ogni fila ha un sedile in più su ogni lato rispetto alla fila che la precede, quindi le file hanno 20, 22, 24, 26 e 28 sedili.
:::

Potresti contare fila per fila: 20, 22, 24, e così via, per 29 volte. Ma esiste un modo più breve. Per andare dalla fila 1 alla fila 30 facciamo 29 passi, e ogni passo aggiunge 2 sedili. Quindi la fila 30 ha $20 + 29 \cdot 2 = 78$ sedili. In questo capitolo studiamo successioni come questa, in cui ogni termine è il termine precedente più un numero fisso. Sono le successioni più semplici dopo quelle costanti, e sono ovunque: nei sedili, nelle scale, nei calendari, nelle recinzioni e nei risparmi con interesse semplice.

::: note {for=teachers}
La @sec:ari-same-step definisce una progressione aritmetica tramite la sua regola di passo, la verifica con la successione delle differenze e avverte che alcune differenze uguali non dimostrano niente. La @sec:ari-nth-term dimostra la formula $a_n = a_1 + (n - 1)d$ e la usa per trovare termini, verificare numeri e contare i termini di un elenco. Il conteggio $\frac{q - p}{d} + 1$ è il punto principale in cui gli studenti sbagliano di uno. La @sec:ari-graphs dimostra che una successione è aritmetica esattamente quando $a_n = pn + q$, quindi i suoi punti stanno su una retta con pendenza $d$. La @sec:ari-middle dimostra che ogni termine è la media dei suoi vicini, e che $a_m + a_n = a_p + a_q$ quando $m + n = p + q$. Quest'ultimo fatto prepara le somme del Capitolo 3. La @sec:ari-uses applica le idee a bicchieri, interesse semplice, calendari e resti. Ogni enunciato ha una dimostrazione, e le dimostrazioni usano solo l'algebra di S14 e S15.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. stabilire se una successione è aritmetica e trovare la sua ragione;
2. trovare un qualsiasi termine di una progressione aritmetica a partire dal primo termine e dalla ragione, oppure da due suoi termini;
3. stabilire se un numero è un termine e contare i termini di un elenco come $13, 17, 21, \dots, 405$ senza sbagliare di uno;
4. descrivere una progressione aritmetica come funzione lineare di $n$ e leggere $d$ come pendenza del suo grafico;
5. usare il fatto che ogni termine è la media dei suoi vicini e inserire numeri tra due numeri per formare una progressione aritmetica;
6. descrivere pile, scale, calendari e interesse semplice con progressioni aritmetiche.

## Che cosa ti serve

Dal Capitolo 1 ti servono le [[number-sequence|successioni]], i loro [[sequence-term|termini]] $a_1, a_2, a_3, \dots$, la formula per l'[[nth-term|$n$-esimo termine]] e la [[difference-sequence|successione delle differenze]]. Da S8 ti servono la [[step-rule|regola di passo]] e la [[general-rule|regola generale]] di uno schema, e la [[mean|media]] di due numeri. Da S14 ti serve la [[linear-function|funzione lineare]] $f(x) = mx + b$ e la [[slope-of-line|pendenza]] di una retta. Da S9 ti serve l'[[simple-interest|interesse semplice]]. Da S15 ti serve risolvere equazioni di primo e di secondo grado.
