---
title: Il teorema di Taylor
source: content/N1-calculus/09-taylor/index.md
source_hash: "2562e724"
translator: agent
reviewed_by: ""
---

Una calcolatrice deve restituire $\sqrt{1.1}$ oppure $\sin 0.5$, ma il suo hardware sa solo sommare e moltiplicare. Perciò sostituisce la funzione con un polinomio che le è vicino attorno a un punto, e ha bisogno di una stima dell'errore. La retta tangente del Capitolo 7 è un polinomio di questo tipo, di grado 1. In questo capitolo prendiamo polinomi di grado superiore che coincidono con la funzione e con le sue prime $n$ derivate nel punto. La @fig:tay-polys-exp mostra questi polinomi per la funzione esponenziale: al crescere del grado, i polinomi seguono il grafico su un intervallo sempre più ampio.

::: figure fig:tay-polys-exp {fig=n1-taylor-polys-exp width=0.8}
Il grafico di $\exp$ su $[-3, 2.5]$, in nero, e i suoi polinomi di Taylor $T_1, \dots, T_5$ in 0, disegnati a colori. Attorno a 0 tutti sono vicini a $\exp$. Quelli di grado più alto restano vicini su un intervallo più lungo.
:::

Il teorema di Taylor dice di quanto si discosta il polinomio dalla funzione. L'errore ha la forma del termine successivo del polinomio, con la derivata calcolata in un punto incognito compreso tra i due punti. Con questa stima si calcola $e$ con molte cifre decimali usando pochi termini, e si ottiene il criterio della derivata seconda per massimi e minimi. Il capitolo introduce poi la notazione $o$ e $O$ per la grandezza di un errore vicino a un punto e finisce con una funzione liscia che i suoi polinomi di Taylor non descrivono affatto.

## Obiettivi

Dopo questo capitolo saprai:

- calcolare il polinomio di Taylor di una funzione in un punto, a partire dalle derivate o da polinomi noti;
- enunciare e dimostrare il teorema di Taylor con il resto di Lagrange e quello di Cauchy, e stimare l'errore di un'approssimazione;
- stabilire con la derivata seconda e con le derivate superiori se un punto critico è un massimo locale o un minimo locale;
- calcolare con $o$ e $O$ attorno a un punto, e usare la forma di Peano del resto per i limiti;
- spiegare perché una funzione liscia può non essere la somma della sua serie di Taylor.

## Prerequisiti

Ti servono le derivate superiori del Capitolo 7 (@def:higher-derivative e @def:class-ck), l'approssimazione lineare (@prop:linear-approximation), e dal Capitolo 8 il teorema di Lagrange (@thm:mean-value), la sua forma di Cauchy (@thm:cauchy-mean-value) e il segno della derivata (@prop:derivative-sign-monotone). Il numero di Eulero $e$ è definito nel Capitolo 3 (@def:euler-number). Gli esempi usano $\exp$, $\sin$ e $\cos$ con i fatti elencati nella @sec:tay-polynomial, che il Capitolo 16 dimostra.
