---
title: Uno zero in alto
source: content/S2-adding-and-subtracting/06-columns/04-zeros-on-top.md
source_hash: "7c5f1371"
translator: agent
reviewed_by: ""
---

Il libro di Lan ha 403 pagine. Lei ne ha lette 168. Quante pagine deve ancora leggere? Dobbiamo calcolare $403 - 168$.

Guarda prima le unità. Ci sono 3 unità e devi toglierne 8. Quindi devi scomporre una decina. Ma 403 ha 0 decine. Non c'è nessuna decina da scomporre.

Allora spostati di un posto a sinistra. Costruisci 403 con i blocchi, come nella @fig:col-zero-blocks (a). Cambia un centinaio con dieci decine, come in (b). Ora ci sono 3 centinaia, 10 decine e 3 unità. Adesso c'è una decina da scomporre. Cambiala con dieci unità, come in (c). Ora ci sono 3 centinaia, 9 decine e 13 unità. È ancora 403.

::: figure fig:col-zero-blocks {fig=s2-col-zero-blocks width=0.9}
403 prima di togliere 168. (a) 4 piastre, nessuna barra e 3 cubetti. (b) Una piastra ora è dieci barre (bianche). (c) Una barra ora è dieci cubetti (bianchi): 3 piastre, 9 barre e 13 cubetti.
:::

Ora in ogni posto ce n'è abbastanza. Unità: $13 - 8 = 5$. Decine: $9 - 6 = 3$. Centinaia: $3 - 1 = 2$. Quindi $403 - 168 = 235$ e Lan deve leggere 235 pagine.

La @fig:col-zero-written (a) mostra gli stessi passaggi in colonna. Il 4 viene cancellato e diventa 3. Lo 0 viene cancellato e diventa 9, perché prima è diventato 10 decine e poi ha dato una decina alle unità. Il 3 viene cancellato e diventa 13.

::: figure fig:col-zero-written {fig=s2-col-zero-written width=0.6}
$403 - 168$ in colonna. (a) A destra: 3 centinaia, 9 decine e 13 unità, e la risposta è 235. (b) Il lavoro di Kim: ha scritto 10 sopra lo 0, e la risposta 245 è sbagliata.
:::

::: proposition prop:col-zero-on-top (Uno zero in alto)
Se devi scomporre una decina, ma nel numero di sopra la cifra delle decine è 0, scomponi prima un centinaio. Le 0 decine diventano 10 decine. Poi scomponi una di queste: la cifra delle centinaia scende di uno, lo 0 diventa 9 e le unità ricevono 10 in più.
:::

::: proof (Perché funziona)
Un centinaio è dieci decine e una decina è dieci unità (@prop:break-a-hundred). Quindi i due cambi non modificano il numero di sopra. Un centinaio è diventato 9 decine e 10 unità, e $90 + 10 = 100$.
:::

::: example ex:col-five-hundred (Cinquecento meno)
Quanto fa $500 - 237$? Unità: 0 è minore di 7. Anche le decine sono 0, quindi scomponi prima un centinaio. 500 diventa 4 centinaia, 9 decine e 10 unità. Unità: $10 - 7 = 3$. Decine: $9 - 3 = 6$. Centinaia: $4 - 2 = 2$. Quindi $500 - 237 = 263$. Verifica: $263 + 237 = 500$.
:::

::: example ex:col-from-thousand (Mille meno)
Quanto fa $1000 - 365$? Puoi scomporre il migliaio, poi un centinaio, poi una decina. Ma c'è un modo più veloce. 1000 è uno in più di 999. E $999 - 365$ non richiede cambi: $9 - 5 = 4$, $9 - 6 = 3$ e $9 - 3 = 6$, quindi fa 634. Poi rimetti l'uno: $1000 - 365 = 635$. Verifica: $635 + 365 = 1000$.
:::

::: pitfall pit:col-ten-not-nine (Dieci decine, poi nove)
Kim calcola $403 - 168$, come nella @fig:col-zero-written (b). Scompone un centinaio e scrive 10 sopra lo 0. Poi scompone una decina e scrive 13 sopra il 3. Ma non trasforma il 10 in 9. Quindi calcola $10 - 6 = 4$ nelle decine e ottiene 245. La verifica mostra l'errore: $245 + 168 = 413$, non 403. Quando una decina va alle unità, le 10 decine diventano 9 decine.
:::

::: check chk:col-zero-on-top
1. Calcola $605 - 248$.
2. Calcola $700 - 456$.
3. Calcola $1000 - 528$ nel modo veloce.
:::
