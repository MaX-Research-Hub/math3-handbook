---
title: Equazioni diofantee
source: content/T1-elementary-number-theory/09-diophantine/index.md
source_hash: "e9f8e991"
translator: agent
reviewed_by: ""
---

La terna $3, 4, 5$ soddisfa $3^2 + 4^2 = 5^2$, e lo fanno anche $5, 12, 13$ e $20, 21, 29$. Sono infinite, e si possono elencare tutte? La @fig:dio-opening rappresenta ogni terna senza fattori comuni con $c \leq 300$. Sono 47 e si distribuiscono nel quarto di disco senza uno schema chiaro. La @sec:dio-pythagoras trova una formula che le produce tutte una volta sola.

::: figure fig:dio-opening {fig=t1-dio-opening width=0.7}
Le soluzioni primitive di $a^2 + b^2 = c^2$ con $c \leq 300$, ognuna disegnata come i due punti $(a, b)$ e $(b, a)$. Una soluzione con ipotenusa $c$ si trova sulla circonferenza tratteggiata di raggio $c$ quando $c$ vale 100, 200 o 300, e tra una circonferenza e l'altra negli altri casi.
:::

Un'equazione da risolvere in interi, o in numeri razionali, è un'equazione diofantea, dal nome di Diofanto di Alessandria. A differenza di un'equazione sui numeri reali, non esiste un metodo generale di risoluzione. Ogni equazione richiede un'idea propria: una fattorizzazione, una congruenza, una stima, oppure un ragionamento che mostra come una soluzione ne darebbe una più piccola. Questo capitolo raccoglie queste idee. Dimostra che $x^4 + y^4 = z^2$ non ha soluzione in interi positivi, trova tutti i punti razionali su una circonferenza e si conclude con la lunga storia dell'ultimo teorema di Fermat.

## Obiettivi

Dopo questo capitolo potrai:

- risolvere un'equazione per fattorizzazione, escluderla con una congruenza o ridurla a un numero finito di casi con una stima;
- scrivere tutte le terne pitagoriche primitive, per fattorizzazione e con le rette per un punto della circonferenza goniometrica;
- fare una dimostrazione per discesa infinita e usarlo per dimostrare che $x^4 + y^4 = z^2$ non ha soluzione positiva;
- trovare tutti i punti razionali di una conica a partire da uno di essi, e verificare $ax^2 + by^2 + cz^2 = 0$ con le condizioni di Legendre;
- risolvere $y^2 = x^3 - 2$ in $\mathbb{Z}[\sqrt{-2}]$ ed escludere $y^2 = x^3 + 7$, ed enunciare la congettura di Catalan e l'ultimo teorema di Fermat.

## Prerequisiti

Da F1 ti servono il [[greatest-common-divisor|massimo comune divisore]], la soluzione di $ax + by = c$ (@prop:div-linear-solvable), le [[congruence|congruenze]] e il [[well-ordering-principle|principio del buon ordinamento]]. Da questo volume ti servono i residui quadratici del Capitolo 3, la legge supplementare per $-1$ (@thm:qres-supplements) e i numeri gaussiani della @sec:sqs-gaussian. Il Capitolo 8 dà l'equazione di Pell per alcuni esercizi.
