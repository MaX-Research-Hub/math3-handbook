---
title: Le posizioni dopo la virgola
source: content/S6-decimals-and-percent/02-decimal-places/02-places-after-the-point.md
source_hash: "f1526498"
translator: agent
reviewed_by: ""
---

In S2 e in S4 hai usato una tabella del valore posizionale per i numeri naturali: unità, decine, centinaia, migliaia e così via. Ogni posizione vale 10 volte la posizione alla sua destra. Ora la tabella continua oltre la virgola.

## La tabella da tutte e due le parti della virgola

Guarda la @fig:dpl-chart. La virgola sta dopo le unità. Alla sua destra ci sono i decimi, i centesimi e i millesimi. Le frecce sopra la tabella mostrano che ogni posizione vale 10 volte la posizione alla sua destra, da tutte e due le parti della virgola.

::: figure fig:dpl-chart {fig=s6-dpl-chart width=1}
Una tabella del valore posizionale dalle centinaia ai millesimi, con la virgola dopo le unità. La prima riga contiene 2.345, la seconda contiene 306.07. Le frecce dicono che ogni posizione è 10 volte la posizione alla sua destra.
:::

Nella prima riga, il numero è 2.345. Il 2 vale 2 unità. Il 3 vale 3 decimi, il 4 vale 4 centesimi e il 5 vale 5 millesimi. Nella seconda riga, il numero è 306.07. Ha 3 centinaia, 0 decine, 6 unità, 0 decimi e 7 centesimi.

Le posizioni dopo la virgola hanno nomi che finiscono in «esimi»: decimi, centesimi, millesimi. Le posizioni prima della virgola hanno nomi senza «esimi»: decine, centinaia, migliaia. La posizione delle unità è in mezzo. Non esiste una posizione degli «unesimi».

::: proposition prop:dpl-place-worth (Quanto vale una posizione)
In una tabella del valore posizionale, ogni posizione vale 10 volte la posizione alla sua destra e un decimo della posizione alla sua sinistra. Questo vale prima della virgola e dopo.
:::

::: proof (Perché funziona)
Prima della virgola lo sai già da S2: 10 unità fanno una decina, 10 decine fanno una centinaia. Dopo la virgola, è la regola della @prop:dpl-ten-of-each: 10 millesimi fanno un centesimo, 10 centesimi fanno un decimo, e 10 decimi fanno un'unità. Quindi ogni freccia nella @fig:dpl-chart dice «per 10». Se andiamo nella direzione opposta, da sinistra a destra, ogni posizione è un decimo della posizione che lo precede.
:::

## Le cifre decimali

Una **cifra decimale** è una cifra dopo la virgola. La prima cifra decimale indica i decimi, la seconda i centesimi e la terza i millesimi. Diciamo che un numero decimale «ha 2 cifre decimali» quando ha 2 cifre dopo la virgola.

- 7.5 ha 1 cifra decimale.
- 0.35 ha 2 cifre decimali.
- 2.345 ha 3 cifre decimali.
- 306.07 ha 2 cifre decimali. Lo 0 dopo la virgola conta: è una cifra nella posizione dei decimi.

Il numero di cifre decimali ti dice la grandezza della parte più piccola del numero. Un numero con 2 cifre decimali conta in centesimi. Un numero con 3 cifre decimali conta in millesimi.

::: example ex:dpl-count-places (Contare nella posizione più piccolo)
2.345 ha 3 cifre decimali, quindi conta in millesimi. Un intero è 1000 millesimi, quindi 2 interi sono 2000 millesimi. Il numero è $2000 + 345 = 2345$ millesimi:
$$2.345 = \frac{2345}{1000}.$$
 Allo stesso modo, 306.07 ha 2 cifre decimali, quindi $306.07 = \frac{30607}{100}$.
:::

::: example ex:dpl-read-aloud (Due modi per leggere)
Leggiamo 4.08 come «quattro virgola zero otto». Diciamo ogni cifra dopo la virgola separatamente. Non diciamo «quattro virgola otto»: lo zero va detto. Possiamo anche leggerlo come «quattro e otto centesimi». Il secondo modo dice che cos'è il numero.
:::

::: pitfall pit:dpl-say-digits (Virgola venticinque)
Spesso senti leggere 0.25 «zero virgola venticinque». Attento: «venticinque» fa pensare a 2 decine e 5 unità, e 0.25 sembra più grande di 0.3. Invece il 2 sono 2 decimi e il 5 sono 5 centesimi. È più chiaro leggere «zero virgola due cinque», oppure «venticinque centesimi».
:::

::: check chk:dpl-places
1. In 51.763, quanto vale il 6? Quanto vale il 3?
2. Quante cifre decimali hanno 8.04; 0.5 e 12.300?
3. Scrivi 7.026 come frazione con denominatore 1000.
:::
