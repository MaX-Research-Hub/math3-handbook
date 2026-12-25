---
title: Esecuzione intrecciata
source: content/F5-computability/06-halting-problem/06-halt-dovetail.md
source_hash: "4dadedbe"
translator: agent
reviewed_by: ""
---

$K$ non è decidibile, ma metà del problema si può calcolare. Il programma universale, eseguito su $(e, e)$, si ferma esattamente quando $e \in K$. Quindi $K$ è il dominio della funzione calcolabile parziale $e \mapsto \Phi(e, e)$, e un programma conferma ogni membro di $K$ in tempo finito, pur non dicendo nulla sugli altri. Questa sezione trasforma le conferme in una lista.

## Eseguire tutti gli ingressi a turno

Prendi un programma $P_e$ e chiedi una lista degli ingressi su cui si ferma, cioè di $W_e$. Il metodo ovvio esegue $P_e$ su $0$, poi su $1$, e così via, e annota ogni ingresso la cui esecuzione si ferma. Fallisce al primo ingresso la cui esecuzione va avanti all'infinito: gli ingressi successivi non vengono mai provati. La soluzione è dare a ogni esecuzione un budget di passi e aumentare i budget a turno.

::: algorithm alg:halt-dovetail (Esecuzione intrecciata)
1. ingressi: un programma $P$ con un ingresso
2. per $s = 0, 1, 2, \dots$:
3. per $x = 0, 1, \dots, s$: se $x$ non è ancora in lista e l'esecuzione di $P$ su $x$ si ferma entro $s - x$ passi, aggiungi $x$ alla lista
:::

Questa è l'**esecuzione intrecciata**: le esecuzioni su tutti gli ingressi avanzano insieme, ciascuna di un passo alla volta. Nella fase $s$ l'algoritmo esegue $P$ su $x$ per $t = s - x$ passi, quindi visita le coppie $(x, t)$ con $x + t = s$, una diagonale alla volta, nell'ordine dei numeri $\pi(t, x)$ del Capitolo 1.

L'algoritmo non si ferma mai; la funzione Go `Dovetail` si ferma dopo un numero dato di fasi. Ogni fase richiede un numero finito di passi, quindi ogni fase viene raggiunta.

::: proposition prop:halt-dovetail (L'esecuzione intrecciata elenca il dominio) {lean="none: the proof is long and is left to a later pass"}
Per ogni programma $P$, l'@alg:halt-dovetail elenca ogni elemento del dominio della funzione calcolata da $P$ esattamente una volta, e nient'altro. Se $P$ si ferma su $x$ dopo $t$ passi, allora $x$ viene elencato nella fase $x + t$.
:::

::: proof
Un ingresso viene elencato solo dopo che un'esecuzione su di esso si ferma, e solo una volta. Se $P$ si ferma su $x$ dopo $t$ passi, un'esecuzione con un budget di $b$ passi si ferma esattamente quando $b \ge t$. Nella fase $s \ge x$ il budget di $x$ è $s - x$, quindi la prima fase in cui $x$ viene elencato è $s = x + t$.
:::

La @fig:halt-dovetail esegue l'algoritmo su HaltsIfEven del Capitolo 1, che si ferma su $x$ esattamente quando $x$ è pari. L'esecuzione su $2i$ richiede $3i + 1$ passi, quindi $2i$ viene elencato nella fase $5i + 1$, e gli ingressi dispari, le cui esecuzioni non finiscono mai, ricevono un budget maggiore a ogni fase e non bloccano nulla. Il test `TestDovetail` controlla i primi dodici risultati.

::: figure fig:halt-dovetail {fig=f5-halt-dovetail width=0.9}
Esecuzione intrecciata di HaltsIfEven per le fasi da $0$ a $11$. La colonna $x$ è l'ingresso e la riga $t$ è il budget di passi, con il tempo che scorre verso il basso. La fase $s$ visita le celle della diagonale $x + t = s$, da $x = 0$ a $x = s$. Una cella riempita segna l'arresto dell'esecuzione su $x$, in $(2i, 3i + 1)$, e dopo di essa la colonna non viene più visitata. Le colonne in grigio sono gli ingressi dispari, le cui esecuzioni non si fermano mai. Gli ingressi $0, 2, 4$ vengono elencati nelle fasi $1, 6, 11$.
:::

Lo stesso algoritmo con $P_x$ eseguito su $x$ al posto di $P$ su $x$ elenca $K$, per la dimostrazione della @prop:halt-dovetail. In $61$ fasi, la funzione `DovetailK` elenca $56$ numeri, tutti fino a $60$ tranne $22$, $30$, $39$, $49$ e $60$, i cui programmi iniziano con il ciclo $\mathrm{dec}(0, 1)$. La lista non è in ordine crescente: $10$ viene prima di $9$. Nessun programma può mettere $K$ in ordine crescente, poiché una lista in ordine crescente decide l'appartenenza: $x \in K$ esattamente quando $x$ appare prima del primo membro maggiore di $x$, e $K$ è infinito.

Un insieme che un algoritmo elenca in questo modo è elencabile nel senso di F2. Il Capitolo 8 mostra che gli insiemi elencabili sono esattamente i domini $W_e$, e che un insieme è decidibile quando esso e il suo complementare sono entrambi elencabili. Quindi nessun algoritmo elenca i programmi che non si fermano mai sul proprio numero.

::: check chk:halt-dovetail
1. A quale fase l'esecuzione intrecciata elenca $x = 6$ per HaltsIfEven? Che cosa succede alla fase $3$?
2. Esegui l'algoritmo su $P_{56} = \mathrm{dec}(1, 1)$: quali ingressi vengono elencati, e in quali fasi?
3. Perché $K$ è infinito? Fai un esempio di famiglia infinita di programmi che si fermano su ogni ingresso.
:::
