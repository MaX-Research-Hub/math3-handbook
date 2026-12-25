---
title: Diagrammi a punti
source: content/S13-data-and-chance/02-dot-plots-histograms/01-dph-dot-plots.md
source_hash: "2e387412"
translator: agent
reviewed_by: ""
---

Mai chiede ai 24 alunni della sua classe: «Quanti libri avete letto il mese scorso?». Le risposte sono numeri interi da 0 a 6. Mai traccia una retta dei numeri da 0 a 6 e per ogni alunno mette un punto sopra la risposta. Quando due alunni danno la stessa risposta, il secondo punto va sopra il primo. I punti si impilano in colonne, nella @fig:dph-dot.

::: figure fig:dph-dot {fig=s13-dph-dot width=0.85}
I libri letti da 24 alunni il mese scorso. A sinistra: un diagramma a punti, un punto per ogni alunno. A destra: la tabella delle frequenze degli stessi dati. L'altezza di ogni colonna è la frequenza nella tabella.
:::

## Costruire un diagramma a punti

::: definition def:dph-dot-plot (Diagramma a punti) {lean="none: the school name for a picture of numerical data with one dot for each data value above its place on a number line"}
Un **diagramma a punti** di dati quantitativi è una retta dei numeri con un punto per ogni dato, disegnato sopra il posto del suo valore. I punti relativi a valori uguali stanno in una colonna, uno sopra l'altro, a intervalli uguali.
:::

Un diagramma a punti conserva tutti i dati. Nella @fig:dph-dot puoi contare i 24 punti e puoi leggere che 7 alunni hanno letto 2 libri e che un alunno ha letto 6 libri.

::: proposition prop:dph-same (Un diagramma a punti e una tabella delle frequenze contengono le stesse informazioni)
Da un diagramma a punti possiamo scrivere la tabella delle frequenze dei suoi dati, e dalla tabella delle frequenze possiamo costruire il diagramma a punti. Il numero dei punti è il numero dei dati.
:::

::: proof
In un diagramma a punti, la colonna sopra un valore ha un punto per ogni dato ad esso uguale. Quindi il numero di punti nella colonna è la frequenza del valore, e possiamo scrivere la tabella. Nel senso opposto, la tabella dà la frequenza $f$ di ogni valore, e noi disegniamo una colonna di $f$ punti sopra di esso. Ogni dato dà esattamente un punto, quindi il numero dei punti è il numero dei dati.
:::

Quindi il diagramma a punti e la tabella delle frequenze sono due forme degli stessi dati. Il diagramma a punti mostra i dati a colpo d'occhio. La tabella è più facile da usare per i calcoli.

::: example ex:dph-draw (Gol in partite di calcio)
I numeri di gol in 15 partite sono 2, 0, 3, 1, 1, 4, 2, 2, 0, 1, 2, 3, 1, 2, 7. Costruisci un diagramma a punti.

Passo 1. Trova il valore minimo e il valore massimo: 0 e 7. Traccia una retta dei numeri da 0 a 7 con intervalli uguali.

Passo 2. Conta ogni valore: 0 gol due volte, 1 gol quattro volte, 2 gol cinque volte, 3 gol due volte, 4 gol una volta e 7 gol una volta. Non ci sono partite con 5 o 6 gol.

Passo 3. Disegna una colonna di punti per ogni valore: 2, 4, 5, 2, 1, 0, 0 e 1 punti sopra 0 a 7.

Passo 4. Controlla: $2 + 4 + 5 + 2 + 1 + 1 = 15$, il numero delle partite.
:::

I posti vuoti sopra 5 e 6 sono importanti. Un diagramma a punti conserva la scala della retta dei numeri, quindi mostra che la partita con 7 gol è lontana dalle altre.

::: example ex:dph-not-dot (Un controesempio: un diagramma a punti di nomi)
Kim costruisce un diagramma a punti dei colori preferiti della sua classe, con i colori lungo una retta nell'ordine rosso, blu, verde, giallo. Questo è un'immagine di conteggi, come un diagramma a barre. Ma non è un diagramma a punti nel nostro senso, perché l'ordine e le distanze sulla retta non significano nulla. Mai potrebbe mettere il verde per primo, e nulla cambierebbe. Un diagramma a punti è per dati quantitativi, dove la retta è una retta dei numeri.
:::

::: pitfall pit:dph-uneven (Colonne con intervalli non uniformi)
Ben disegna i punti di alcune colonne vicini e di altre distanti. Allora una colonna di 4 punti può sembrare più alta di una colonna di 5. Ogni punto di un diagramma a punti deve occupare lo stesso intervallo in altezza, così che le altezze delle colonne siano proporzionali alle frequenze. La carta quadrettata aiuta: un punto per ogni quadratino.
:::

::: check chk:dph-dot-plots
1. Costruisci un diagramma a punti dei numeri 3, 5, 4, 3, 6, 3, 4, 8, 5, 3.
2. Nella @fig:dph-dot, quanti alunni hanno letto almeno 4 libri?
3. Un diagramma a punti ha colonne di 1, 3, 6, 2 e 3 punti. Quanti dati mostra?
4. Perché un diagramma a punti non è una buona scelta per le altezze di 30 alunni, misurate al centimetro?
:::
