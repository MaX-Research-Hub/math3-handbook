---
title: "Mettersi in fila: permutazioni e n!"
source: content/S21-counting-and-probability/02-lining-up/index.md
source_hash: "8189baac"
translator: agent
reviewed_by: ""
---

Dieci ospiti vengono a cena. Il padrone di casa mette dieci sedie in fila su un lato di un tavolo lungo. In quanti ordini diversi possono sedersi gli ospiti? Prima di calcolare prova a indovinare: la risposta supera un milione?

::: figure fig:pmn-opening {fig=s21-pmn-opening width=0.85}
Gli ordini di tre ospiti $A$, $B$ e $C$ su tre sedie. La prima sedia ha 3 opzioni, la seconda sedia 2 opzioni e l'ultima sedia 1 opzione. Le 6 foglie danno i 6 ordini.
:::

Cominciamo con tre ospiti, come nella @fig:pmn-opening. La prima sedia ha 3 opzioni. Per ciascuna di esse, restano 2 ospiti per la seconda sedia, e poi 1 ospite per l'ultima sedia. Ci sono quindi $3 \cdot 2 \cdot 1 = 6$ ordini. Con dieci ospiti lo stesso ragionamento dà $10 \cdot 9 \cdot 8 \cdots 2 \cdot 1 = 3\,628\,800$ ordini. Se gli ospiti cambiassero ordine una volta al minuto, giorno e notte, avrebbero bisogno di quasi 7 anni per sedersi in tutti gli ordini possibili.

::: note {for=teachers}
L'intero capitolo è un'applicazione del principio di moltiplicazione del Capitolo 1, il @thm:mpr-product e il @cor:mpr-steps, dove il numero di opzioni diminuisce di uno a ogni passo. La @sec:pmn-orders conta gli ordini di tutti gli oggetti di un insieme. La @sec:pmn-factorial dà il fattoriale, spiega perché $0! = 1$ e tratta il caso di persone che siedono vicine. La @sec:pmn-some conta gli elenchi di alcuni degli oggetti. La @sec:pmn-repeats conta le parole con lettere ripetute, come BANANA, usando etichette sulle lettere uguali. La @sec:pmn-circle conta i modi di sedersi a un tavolo rotondo fissando una persona. L'idea della @sec:pmn-repeats, contare ogni oggetto più volte e poi dividere, è l'idea del Capitolo 3. Vale la pena dedicarle tempo.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. contare gli ordini di $n$ oggetti diversi e calcolare con il fattoriale $n!$;
2. contare gli elenchi di $k$ oggetti diversi scelti tra $n$ oggetti, in ordine;
3. contare le parole formate da lettere ripetute;
4. contare i modi di sedersi intorno a un tavolo rotondo;
5. usare blocchi per oggetti che devono restare insieme, e dire quando un conteggio deve essere diviso.

## Che cosa ti serve

Dal Capitolo 1 ti servono il [[multiplication-principle|principio di moltiplicazione]] per molti passi, il @cor:mpr-steps, il [[addition-principle|principio di addizione]] e le [[letter-string|stringhe]]. Gli elenchi in ordine alfabetico, della @sec:mpr-lists, ti aiutano a verificare un conteggio su un caso piccolo.
