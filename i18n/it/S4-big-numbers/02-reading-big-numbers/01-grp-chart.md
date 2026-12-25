---
title: La tabella del valore posizionale
source: content/S4-big-numbers/02-reading-big-numbers/01-grp-chart.md
source_hash: "80ea4578"
translator: agent
reviewed_by: ""
---

Ogni cifra di un numero sta in una posizione, e la posizione ti dice quanto vale quella cifra. In S2 hai usato una [[place-value-chart|tabella del valore posizionale]] con tre posizioni: centinaia, decine e unità. Ora la tabella si allarga verso sinistra.

## Quanto vale una cifra?

Guarda il numero 4752 nella @fig:s4-grp-chart-4752 (a). Ha quattro cifre, quindi nella tabella servono quattro posizioni: migliaia, centinaia, decine e unità.

::: figure fig:s4-grp-chart-4752 {fig=s4-grp-chart-4752 width=1}
(a) Il numero 4752 in una tabella del valore posizionale. Sotto ogni cifra c'è il suo valore: 4000, 700, 50 e 2. (b) Il 7 sta al posto delle centinaia, quindi rappresenta 7 piastre da 100.
:::

La cifra 7 sta al posto delle centinaia, quindi vale 7 centinaia. La parte (b) mostra 7 piastre da 100. Quindi il 7 vale $7 \times 100 = 700$.

Allo stesso modo, il 4 sta al posto delle migliaia, quindi vale 4 migliaia, cioè 4000. Il 5 vale 5 decine, cioè 50. Il 2 vale 2 unità, cioè 2.

::: proposition prop:grp-digit-value (Quanto vale una cifra)
Il valore di una cifra è la cifra moltiplicata per il valore della sua posizione. Il numero è la somma dei valori delle sue cifre. Per esempio, in 4752 il 7 vale $7 \times 100 = 700$, e
$$4752 = 4000 + 700 + 50 + 2.$$
:::

::: proof (Perché funziona)
Ogni posizione conta blocchi di una certa grandezza. Il posto delle migliaia conta cubi grandi da 1000, il posto delle centinaia conta piastre da 100, il posto delle decine conta barre da 10, e il posto delle unità conta cubetti. Un 7 al posto delle centinaia significa 7 piastre, e 7 piastre da 100 fanno $7 \times 100$, come nella @fig:s4-grp-chart-4752 (b). Il numero è l'insieme di tutti i blocchi, quindi è la somma dei valori delle cifre.
:::

::: example ex:grp-what-worth (Quanto vale ogni cifra?)
Quanto vale la cifra 3 in 3510? In 1350? In 5103?

*Risposta.* In 3510 il 3 sta al posto delle migliaia, quindi vale 3000. In 1350 il 3 sta al posto delle centinaia, quindi vale 300. In 5103 il 3 sta al posto delle unità, quindi vale 3. La cifra è la stessa, ma la posizione è diversa. Quindi il suo valore non è lo stesso.
:::

::: pitfall pit:grp-digit-or-value (Una cifra e il suo valore)
Ben dice: «Il 7 in 4752 vale 7». Ma il 7 non sta al posto delle unità. Sta al posto delle centinaia, quindi vale 7 centinaia, cioè 700. Guarda sempre la posizione di una cifra prima di dire quanto vale.
:::

## Altre posizioni verso sinistra

Ogni posizione vale 10 volte la posizione alla sua destra. Dieci unità fanno una decina, dieci decine fanno un centinaio, e dieci centinaia fanno un migliaio. Nel Capitolo 1 sei andato oltre: dieci migliaia fanno diecimila, dieci decine di migliaia fanno centomila, e dieci centinaia di migliaia fanno [[million|un milione]]. La @fig:s4-grp-places mostra le posizioni dalle unità ai milioni.

::: figure fig:s4-grp-places {fig=s4-grp-places width=1}
Le posizioni dai milioni alle unità. Ogni passo verso sinistra moltiplica per 10. Tre passi moltiplicano per 1000: un migliaio è 1000 unità, e un milione è 1000 migliaia.
:::

Quindi la tabella può allargarsi verso sinistra quanto vuoi. Una cifra al posto delle decine di migliaia vale tante decine di migliaia.

::: example ex:grp-big-worth (Cifre in un numero grande)
In $5\,384\,926$, quanto valgono le cifre 5, 3 e 8?

*Risposta.* Il numero ha sette cifre. Conta le posizioni da destra: unità, decine, centinaia, migliaia, decine di migliaia, centinaia di migliaia, milioni. Il 5 sta al posto dei milioni, quindi vale $5\,000\,000$. Il 3 sta al posto delle centinaia di migliaia, quindi vale $300\,000$. L'8 sta al posto delle decine di migliaia, quindi vale $80\,000$.
:::

::: check chk:grp-chart
1. In 4752, quanto vale la cifra 5? Quanto vale la cifra 4?
2. Scrivi il valore della cifra 6 in 6081, in $16\,200$ e in $604\,300$.
3. Quale numero ha un 9 che vale 9000: 1940, $19\,400$ o $94\,000$?
:::
