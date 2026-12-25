---
title: Valori anomali e la regola 1.5 × scarto interquartile
source: content/S13-data-and-chance/05-box-plots/03-box-outliers.md
source_hash: "5a3cd699"
translator: agent
reviewed_by: ""
---

Nel Capitolo 3, un [[outlier|valore anomalo]] era un valore lontano dagli altri valori. Ma quanto lontano è «lontano»? Due persone possono guardare lo stesso diagramma a punti e non essere d'accordo. In questa sezione impariamo una regola che dà a tutti la stessa risposta. Misura la distanza dalla scatola in passi dello scarto interquartile.

## Le soglie

::: definition def:box-fences (Soglie e regola 1.5 × scarto interquartile) {lean="none: the school rule that marks the values more than one and a half interquartile ranges beyond the quartiles"}
Siano $Q_1$ e $Q_3$ i quartili di dati quantitativi, con scarto interquartile $Q_3 - Q_1$. La **soglia** inferiore è $Q_1 - 1.5 \times (Q_3 - Q_1)$, e la soglia superiore è $Q_3 + 1.5 \times (Q_3 - Q_1)$. Per la regola 1.5 × scarto interquartile, un valore sotto la soglia inferiore o sopra la soglia superiore è un valore anomalo.
:::

Lo scarto interquartile si indica spesso con le lettere IQR, dall'inglese *interquartile range*. Quando i dati hanno valori anomali secondo la regola, disegniamo il diagramma a scatola in un modo nuovo. Ogni baffo si ferma all'ultimo valore dentro le soglie, e ogni valore anomalo è un punto separato. Nel disegno finale le soglie non si vedono. La @fig:box-outlier le mostra solo per spiegare la regola.

::: example ex:box-puzzle (Minuti per un rompicapo)
Dodici alunni risolvono lo stesso rompicapo. Impiegano 7, 5, 22, 6, 8, 4, 10, 7, 9, 5, 6 e 8 minuti. Trova i valori anomali con la regola, e disegna il diagramma a scatola.

Passo 1. In ordine: 4, 5, 5, 6, 6, 7, 7, 8, 8, 9, 10, 22.

Passo 2. La mediana è $(7 + 7) \div 2 = 7$. La metà inferiore è 4, 5, 5, 6, 6, 7, quindi $Q_1 = (5 + 6) \div 2 = 5.5$. La metà superiore è 7, 8, 8, 9, 10, 22, quindi $Q_3 = (8 + 9) \div 2 = 8.5$.

Passo 3. Lo scarto interquartile è $8.5 - 5.5 = 3$, e $1.5 \times 3 = 4.5$. La soglia inferiore è $5.5 - 4.5 = 1$, e la soglia superiore è $8.5 + 4.5 = 13$.

Passo 4. Nessun valore è sotto 1. Il valore 22 è sopra 13, quindi è un valore anomalo. Il valore massimo dentro le soglie è 10, quindi il baffo destro si ferma a 10, e 22 si disegna come un punto separato.
:::

::: figure fig:box-outlier {fig=s13-box-outlier width=1}
I tempi del rompicapo di 12 alunni. Le soglie sono 1 e 13 minuti. Il baffo destro si ferma a 10, l'ultimo valore dentro le soglie, e il valore anomalo 22 è un punto separato.
:::

::: example ex:box-not-outlier (Un controesempio: lontano, ma dentro le soglie)
I dati sono 2, 4, 6, 8, 10, 12, 20. In un diagramma a punti, 20 sembra lontano dagli altri. La mediana è 8, $Q_1 = 4$ e $Q_3 = 12$. Lo scarto interquartile è 8, e $1.5 \times 8 = 12$. La soglia superiore è $12 + 12 = 24$. Il valore 20 è sotto 24, quindi non è un valore anomalo secondo la regola.
:::

## La regola non dipende dall'unità

Leo misura i tempi del rompicapo in secondi invece che in minuti. La regola segnalerà altri valori? No.

::: proposition prop:box-units (Un cambio di unità mantiene i valori anomali)
Siano $c > 0$ e $k$ dei numeri. Cambia ogni valore $x$ di alcuni dati in $c \times x + k$. Allora un valore è un valore anomalo dei dati vecchi per la regola 1.5 × scarto interquartile esattamente quando il suo nuovo valore è un valore anomalo dei dati nuovi.
:::

::: proof
Per la @prop:box-scale, usata due volte, i nuovi quartili sono $c \times Q_1 + k$ e $c \times Q_3 + k$. Il nuovo scarto interquartile è $(c \times Q_3 + k) - (c \times Q_1 + k) = c \times (Q_3 - Q_1)$. Quindi la nuova soglia inferiore è $c \times Q_1 + k - 1.5 \times c \times (Q_3 - Q_1)$, che è $c \times L + k$, dove $L$ è la vecchia soglia inferiore. Allo stesso modo, la nuova soglia superiore è $c \times U + k$, dove $U$ è la vecchia soglia superiore. Poiché $c > 0$, si ha $x < L$ esattamente quando $c \times x + k < c \times L + k$. Allo stesso modo, $x > U$ esattamente quando $c \times x + k > c \times U + k$.
:::

Quindi in secondi, 22 minuti diventa 1320 secondi, ed è ancora l'unico valore anomalo. La regola dà la stessa risposta per lunghezze in centimetri o in metri, e per masse in grammi o in chilogrammi.

::: pitfall pit:box-delete (Un valore anomalo non è un errore)
Mai trova il valore anomalo 22 e lo cancella, perché pensa che sia sbagliato. La regola non dice che un valore è sbagliato. Segnala solo i valori da ricontrollare. Se 22 è un errore di battitura per 2, correggilo. Se un alunno ha davvero impiegato 22 minuti, tieni il valore: fa parte dei dati.
:::

::: check chk:box-outliers
1. Alcuni dati hanno $Q_1 = 10$ e $Q_3 = 16$. Trova le due soglie.
2. Per i dati della domanda 1, quali tra i valori 0, 3, 24 e 30 sarebbero valori anomali?
3. Trova le soglie e i valori anomali di 3, 5, 6, 6, 7, 8, 9, 30. Dove si ferma il baffo destro?
4. Lo scarto interquartile di alcuni dati è 0. Quali valori sono anomali secondo la regola?
:::
