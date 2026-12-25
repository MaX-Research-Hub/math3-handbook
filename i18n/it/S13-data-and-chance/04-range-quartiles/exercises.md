---
title: Esercizi
source: content/S13-data-and-chance/04-range-quartiles/exercises.md
source_hash: "e4dd9387"
translator: agent
reviewed_by: ""
---

::: exercise exr:spr-range-find {level=1}
Trova il campo di variazione di 34, 18, 52, 27, 45.
:::

::: exercise exr:spr-quart-odd {level=1}
Trova la mediana, i quartili e lo scarto interquartile di 1, 3, 4, 6, 7, 9, 12.
:::

::: exercise exr:spr-quart-even {level=1}
Trova la mediana, i quartili e lo scarto interquartile di 5, 8, 9, 12, 14, 15, 18, 21.
:::

::: exercise exr:spr-unsorted {level=1}
Trova il campo di variazione, la mediana e i quartili di 17, 4, 9, 12, 6, 20, 15, 11, 8, 3.
:::

::: exercise exr:spr-mad-small {level=1}
Trova lo scarto medio assoluto di 3, 5, 6, 9, 12.
:::

::: exercise exr:spr-bonus {level=1}
I voti di una verifica hanno campo di variazione 35 e scarto interquartile 14.

1. Ogni alunno riceve un bonus di 5 punti. Trova il nuovo campo di variazione e il nuovo scarto interquartile.
2. L'insegnante invece raddoppia ogni voto. Trova il nuovo campo di variazione e il nuovo scarto interquartile.
:::

::: exercise exr:spr-which-more {level=1}
Il gruppo A ha i valori 10, 11, 12, 12, 13, 14 e il gruppo B ha i valori 6, 9, 12, 12, 15, 18. Trova la media e il campo di variazione di ogni gruppo. Quale gruppo è più disperso?
:::

::: exercise exr:spr-make {level=2}
Scrivi una lista di 5 numeri interi con campo di variazione 10 e mediana 7.
:::

::: exercise exr:spr-same-range {level=2}
Scrivi due liste di 8 valori, entrambe con campo di variazione 20. La prima lista deve avere scarto interquartile 2, e la seconda uno scarto interquartile maggiore di 15.
:::

::: exercise exr:spr-table {level=2}
I numeri di scarpa di 20 alunni sono: 35: 3 alunni, 36: 4, 37: 6, 38: 5, 39: 2. Trova il campo di variazione, la mediana, i quartili e lo scarto interquartile.
:::

::: exercise exr:spr-outlier-effect {level=2}
I dati sono 12, 15, 16, 18, 19, 21, 22, 25.

1. Trova la media, il campo di variazione e lo scarto interquartile.
2. Per un errore di battitura, 25 è diventato 61. Trova i tre numeri per i dati sbagliati.
3. Quale dei tre è cambiato? Spiega con le proposizioni di questo capitolo.
:::

::: exercise exr:spr-players {level=2}
Kim ha fatto 8, 10, 12, 10, 10 punti in cinque partite, e Ben ha fatto 2, 18, 6, 14, 10 punti. Trova la media e lo scarto medio assoluto di ogni giocatore. Chi dei due è più regolare?
:::

::: exercise exr:spr-five {level=2}
Per alcuni dati, il valore minimo è 12, $Q_1 = 20$, la mediana è 25, $Q_3 = 31$ e il valore massimo è 48.

1. Trova il campo di variazione e lo scarto interquartile.
2. Circa quale frazione dei dati è compresa tra 20 e 31? Circa quale frazione è sopra 31?
3. Il quarto superiore dei dati è più disperso del quarto inferiore?
:::

::: exercise exr:spr-fourth {level=2}
Tre pacchi hanno masse di 3 kg, 7 kg e 8 kg. Con un quarto pacco, il campo di variazione delle quattro masse è 9 kg. Trova la massa del quarto pacco. Perché esiste una sola risposta?
:::

::: exercise exr:spr-mad-shift {level=2}
Trova lo scarto medio assoluto di 2, 4, 6, 8, 10 e poi di 6, 8, 10, 12, 14. Spiega perché aggiungere lo stesso numero a ogni valore non cambia mai lo scarto medio assoluto.
:::

::: exercise exr:spr-choose {level=2}
Quale indice di dispersione sceglieresti in ogni caso? Spiega perché.

1. I prezzi delle case in una città, insieme alla loro mediana.
2. I voti di una verifica senza valori anomali, insieme alla loro media.
3. Un'idea rapida di quanto cambia la temperatura durante una giornata.
:::

::: exercise exr:spr-quarter {level=2}
Kim dice: «Esattamente un quarto dei dati è sotto il quartile inferiore.» Verifica la sua affermazione con 1, 2, 3, 4, 5, 6, 7. Perché il libro dice «circa un quarto»?
:::

::: exercise exr:spr-quartile-shift {level=3}
Dimostra che aggiungere lo stesso numero $k$ a ogni valore dei dati aggiunge $k$ a entrambi i quartili. Poi dimostra che lo scarto interquartile non cambia.
:::

::: exercise exr:spr-small-n {level=3}
La @prop:spr-iqr-resists richiede $n \geq 6$. Trova 5 dati in cui aumentare il valore massimo cambia il quartile superiore. Poi spiega perché con 6 valori basta.
:::

::: exercise exr:spr-two-values {level=3}
I dati hanno $p$ valori uguali ad $a$ e $q$ valori uguali a $b$, con $a < b$. Dimostra che lo scarto medio assoluto è $\dfrac{2 \times p \times q \times (b - a)}{(p + q) \times (p + q)}$. Con $p + q = 10$ e $b - a = 1$, quale $p$ lo rende massimo?
:::

## Parliamone

- Due classi hanno la stessa media nei voti. Che cos'altro vorresti sapere prima di dire che hanno avuto lo stesso successo?
- Spiega a un amico come trovare i quartili con un numero dispari e con un numero pari di valori, con un esempio per ciascuno.
- Perché la mediana va bene insieme allo scarto interquartile, e la media insieme allo scarto medio assoluto?
- Piccolo progetto: misura il tempo che 12 compagni impiegano per un'attività semplice, come scrivere l'alfabeto. Trova il campo di variazione, i quartili e lo scarto interquartile, e di' che cosa ti dicono.
