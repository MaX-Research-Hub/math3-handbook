---
title: Una retta per l'origine
source: content/S9-ratio-and-rate/09-proportional/03-through-the-origin.md
source_hash: "4775538c"
translator: agent
reviewed_by: ""
---

Una coppia di valori $(x, y)$ è un punto su una griglia: vai avanti di $x$ e sali di $y$. Il punto $(0, 0)$, dove si incontrano i due assi, si chiama origine della griglia. Nel Capitolo 4 i punti di un moto a velocità costante stavano su una retta per l'origine. Vale per ogni proporzionalità diretta.

## La retta passa per 0

::: proposition prop:prp-line (Il grafico è una retta per l'origine)
Sia $y = k \times x$, con $k$ maggiore di 0. Allora i punti $(x, y)$ stanno su una retta per l'origine. Per ogni passo di 1 in orizzontale, la retta sale di $k$. La retta passa per il punto $(1, k)$.
:::

::: proof
Per $x = 0$, $y = k \times 0 = 0$, quindi l'origine è sul grafico. Per $x = 1$, $y = k$, quindi $(1, k)$ è sul grafico. Prendiamo due valori qualsiasi $x$ e $x + 1$. I loro valori di $y$ sono $k \times x$ e $k \times x + k$, quindi un passo di 1 in orizzontale fa salire di $k$, da qualunque punto si parta. Allo stesso modo, un passo di $\tfrac{1}{2}$ in orizzontale fa salire di $\tfrac{k}{2}$, e un passo di $h$ in orizzontale fa salire di $k \times h$. Passi orizzontali uguali fanno salire sempre della stessa quantità, quindi il grafico non si piega mai: è una retta.
:::

La @fig:prp-steps mostra i passi per $y = 1.5 \times x$. Ogni passo va di 1 in orizzontale e di 1.5 in verticale, e i passi formano una scala sotto la retta.

::: figure fig:prp-steps {fig=s9-prp-steps width=1}
Il grafico di $y = 1.5 \times x$. A ogni passo di 1 in orizzontale si sale di 1.5. Tutti i passi sono uguali, quindi i punti stanno su un'unica retta per l'origine e per $(1, 1.5)$.
:::

## Leggere $k$ da un grafico

Il punto della retta sopra $x = 1$ è $(1, k)$. Quindi puoi leggere $k$ in corrispondenza di $x = 1$. Quando quel punto è difficile da leggere, prendi un punto qualsiasi $(x, y)$ della retta con $x$ diverso da 0, e dividi: $k = y \div x$.

Più $k$ è grande, più la retta sale a ogni passo in orizzontale. Quindi un $k$ più grande dà una retta più ripida. La @fig:prp-steep mostra tre rette.

::: figure fig:prp-steep {fig=s9-prp-steep width=1}
Tre proporzionalità dirette su una griglia: $y = 0.5 \times x$, $y = x$ e $y = 2 \times x$. Tutte e tre passano per l'origine. Sopra $x = 1$ sono a 0.5, 1 e 2, le tre costanti. Più la costante è grande, più la retta è ripida.
:::

::: example ex:prp-two-cars (Due automobili su un grafico)
La @fig:prp-compare mostra le distanze di due automobili a velocità costante. Quale automobile è più veloce, e di quanto?

L'automobile A passa per il punto $(2, 160)$, quindi la sua costante è $160 \div 2 = 80$: percorre 80 km ogni ora. L'automobile B passa per $(3, 180)$, quindi la sua costante è $180 \div 3 = 60$. L'automobile A è più veloce di $80 - 60 = 20$ km/h. La sua retta è la più ripida.
:::

::: figure fig:prp-compare {fig=s9-prp-compare width=1}
La distanza rispetto al tempo per due automobili a velocità costante. L'automobile A passa per $(2, 160)$ e l'automobile B passa per $(3, 180)$. La retta dell'automobile A è più ripida, quindi l'automobile A è più veloce.
:::

## Ogni retta per l'origine

È vero anche il viceversa: una retta per l'origine è sempre il grafico di una proporzionalità diretta.

::: proposition prop:prp-line-converse (Da una retta per l'origine a una proporzionalità)
Supponiamo che i punti $(x, y)$ di una relazione stiano su una retta per l'origine, diversa dall'asse verticale. Allora $y$ è proporzionale a $x$.
:::

::: proof
La retta non è l'asse verticale, quindi incontra la retta verticale per $x = 1$ in un punto. Chiamiamo quel punto $(1, k)$. Per la @prop:prp-line, il grafico di $y = k \times x$ è una retta per $(0, 0)$ e $(1, k)$. Per due punti dati passa una sola retta. Quindi la retta della relazione è il grafico di $y = k \times x$, e per ogni coppia vale $y = k \times x$. Per la @prop:prp-equation, $y$ è proporzionale a $x$.
:::

::: pitfall pit:prp-straight-not-enough (Una retta non basta)
Una retta che non passa per l'origine non è il grafico di una proporzionalità diretta. Il taxi della @sec:same-ratio-every-time ha i punti $(1, 7)$, $(2, 9)$ e $(3, 11)$. Stanno su una retta, ma la retta incontra l'asse verticale a 5, non a 0. Controlla tutte e due le cose: che sia una retta, e che passi per l'origine.
:::

::: check chk:prp-graph
1. La retta di una proporzionalità diretta passa per $(4, 10)$. Trova $k$, e il valore di $y$ per $x = 6$.
2. Quale retta è più ripida, $y = 3 \times x$ o $y = 2.5 \times x$? Spiega perché.
3. Una retta passa per $(0, 0)$ e $(5, 3)$. Scrivi la sua equazione.
:::
