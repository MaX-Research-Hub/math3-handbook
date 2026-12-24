---
title: "Come fece Gauss a sommare 1 + 2 + ... + 100?"
source: content/S20-sequences-and-series/03-gauss-sum/index.md
source_hash: "76448820"
translator: agent
reviewed_by: ""
---

Un insegnante chiede a una classe di sommare tutti i numeri interi da 1 a 100. Quasi tutti gli alunni cominciano con $1 + 2 = 3$, poi $3 + 3 = 6$, poi $6 + 4 = 10$, e hanno bisogno di 99 addizioni. Una storia racconta che un ragazzo, Carl Friedrich Gauss, scrisse la risposta 5050 dopo pochi secondi. Come si può trovare la somma così in fretta?

::: figure fig:gau-opening {fig=s20-gau-opening width=1}
I numeri da 1 a 100 in fila. Il primo e l'ultimo numero formano una coppia, il secondo e il penultimo formano una coppia, e così via. Ognuna delle 50 coppie dà 101.
:::

Il trucco sta nella @fig:gau-opening. Non sommiamo i numeri nel loro ordine. Sommiamoli a coppie partendo dai due estremi: $1 + 100 = 101$, $2 + 99 = 101$, $3 + 98 = 101$, e così via, fino a $50 + 51 = 101$. Ci sono 50 coppie, quindi la somma è $50 \cdot 101 = 5050$. In questo capitolo facciamo funzionare il trucco per ogni progressione aritmetica. Lo usiamo per i sedili di un teatro, per una pietra che cade e per le strette di mano, e lo usiamo al contrario per trovare quanti termini danno una data somma.

::: note {for=teachers}
La @sec:gau-story racconta l'aneddoto scolastico di Gauss con la sua fonte più antica, e trasforma il trucco delle coppie nel metodo delle due righe, che funziona anche con un numero dispari di termini. La @sec:gau-triangular dimostra con l'algebra e con dei disegni la formula $\frac{n(n + 1)}{2}$ per i numeri triangolari di S8. La @sec:gau-arith-series definisce la somma dei primi $n$ termini di una successione e dimostra le due formule per una serie aritmetica. Mostra anche che le somme di una progressione aritmetica seguono una regola di secondo grado. La @sec:gau-odd somma i numeri dispari e i numeri pari. La @sec:gau-backwards trova il numero di termini a partire dalla somma, con un'equazione di secondo grado. L'errore tipico del capitolo è contare i termini sbagliando di uno: chiedi agli studenti di dire ad alta voce il numero di termini prima di usare una formula.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. sommare i numeri interi da 1 a $n$, con un disegno e con una formula;
2. trovare la somma dei primi $n$ termini di una progressione aritmetica, a partire dal primo e dall'ultimo termine o dal primo termine e dalla ragione;
3. contare i termini di una progressione aritmetica senza sbagliare di uno;
4. sommare i numeri dispari e i numeri pari, e spiegare i risultati con dei disegni;
5. trovare il numero di termini che dà una somma nota, con un'equazione di secondo grado.

## Che cosa ti serve

Da S8, Capitolo 2, ti servono i [[triangle-number|numeri triangolari]] e i [[square-number|numeri quadrati]]. Da S15 ti serve risolvere un'[[quadratic-equation|equazione di secondo grado]], con la [[quadratic-formula|formula risolutiva]] quando non si può scomporre. Dal Capitolo 2 ti servono le [[arithmetic-sequence|progressioni aritmetiche]], la loro [[common-difference|ragione]] $d$ e la formula $a_n = a_1 + (n - 1)d$ per i loro termini.
