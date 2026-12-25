---
title: Posizioni più grandi
source: content/S4-big-numbers/03-rounding-big-numbers/03-rnd4-big.md
source_hash: "a8836f12"
translator: agent
reviewed_by: ""
---

La regola della cifra successiva vale per ogni posizione. Per arrotondare alla decina di migliaia più vicina, guarda la cifra delle migliaia. Per arrotondare al centinaio di migliaia più vicino, guarda la cifra delle decine di migliaia. Per arrotondare al milione più vicino, guarda la cifra delle centinaia di migliaia.

## Un numero, molte risposte

La risposta dipende dalla posizione a cui arrotondi. La @fig:s4-rnd4-places arrotonda $24\,873$ a quattro posizioni diverse. In ogni riga, la cifra colorata è quella da guardare.

::: figure fig:s4-rnd4-places {fig=s4-rnd4-places width=1}
$24\,873$ arrotondato alla decina, al centinaio, al migliaio e alla decina di migliaia più vicini. La cifra colorata è quella subito dopo la posizione di arrotondamento.
:::

Alla decina più vicina, guarda la cifra delle unità, 3: arrotonda per difetto a $24\,870$. Al centinaio più vicino, guarda la cifra delle decine, 7: arrotonda per eccesso a $24\,900$. Al migliaio più vicino, guarda la cifra delle centinaia, 8: arrotonda per eccesso a $25\,000$. Alla decina di migliaia più vicina, guarda la cifra delle migliaia, 4: arrotonda per difetto a $20\,000$.

Più grande è la posizione, più semplice è il numero arrotondato, e più può essere lontano dal numero esatto. $24\,870$ è solo 3 in più di $24\,873$, ma $20\,000$ è 4873 in meno.

## Sulla linea dei numeri

La @fig:s4-rnd4-big mostra tre numeri su linee dei numeri con passi più grandi. Tutto funziona come prima: solo i numeri agli estremi sono più grandi.

::: figure fig:s4-rnd4-big {fig=s4-rnd4-big width=1}
(a) $24\,873$ è tra $20\,000$ e $30\,000$, più vicino a $20\,000$. (b) $658\,300$ è tra $600\,000$ e $700\,000$, più vicino a $700\,000$. (c) $3\,040\,500$ è tra $3\,000\,000$ e $4\,000\,000$, più vicino a $3\,000\,000$.
:::

In (a), $24\,873$ è prima del punto medio, $25\,000$, quindi alla decina di migliaia più vicina si arrotonda a $20\,000$. In (b), $658\,300$ è dopo il punto medio, $650\,000$. La sua cifra delle decine di migliaia è 5, quindi al centinaio di migliaia più vicino si arrotonda per eccesso a $700\,000$. In (c), la cifra delle centinaia di migliaia di $3\,040\,500$ è 0, quindi al milione più vicino si arrotonda per difetto a $3\,000\,000$.

::: example ex:rnd4-city (Una città)
Una città ha $3\,040\,500$ abitanti. Arrotonda questo numero al centinaio di migliaia più vicino e alla decina di migliaia più vicina.

*Risposta.* Al centinaio di migliaia più vicino, guarda la cifra delle decine di migliaia. È 4, quindi arrotonda per difetto: $3\,000\,000$. Alla decina di migliaia più vicina, guarda la cifra delle migliaia. È 0, quindi arrotonda per difetto: $3\,040\,000$.
:::

Quando il numero arrotondato ha molti zeri, spesso usiamo le parole al posto degli zeri: $3\,000\,000$ è 3 milioni, e $25\,000$ è 25 mila.

::: pitfall pit:rnd4-wrong-digit (Trova la cifra giusta)
Kim arrotonda $648\,300$ al centinaio di migliaia più vicino. Vede l'8, che è grande, e arrotonda per eccesso a $700\,000$. Ma la cifra da guardare è quella subito dopo la posizione di arrotondamento: il 4 al posto delle decine di migliaia. Quindi arrotonda per difetto: $600\,000$.
:::

::: check chk:rnd4-big
1. Arrotonda $46\,512$ alla decina di migliaia più vicina.
2. Arrotonda $350\,000$ e $349\,999$ al centinaio di migliaia più vicino.
3. Arrotonda $5\,505\,000$ al milione più vicino.
:::
