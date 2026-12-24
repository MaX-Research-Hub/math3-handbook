---
title: "Scale che moltiplicano: decibel, pH e magnitudo dei terremoti"
source: content/S18-exponentials-and-logarithms/11-log-scales/index.md
source_hash: "16da8a8b"
translator: agent
reviewed_by: ""
---

Il suono più debole che un orecchio giovane può sentire trasporta circa $10^{-12}$ watt per ogni metro quadrato. Un motore a reazione a 30 m di distanza trasporta circa 10 watt per ogni metro quadrato. Il secondo numero è dieci milioni di milioni di volte il primo. Eppure l'orecchio sente entrambi i suoni, ma nessuno dice «il jet è dieci milioni di milioni di volte più rumoroso». Si dice che il jet ha circa 130 decibel e che un sussurro ne ha circa 30. La @fig:lsc-opening mostra i suoni della vita quotidiana su questa scala.

::: figure fig:lsc-opening {fig=s18-lsc-opening width=1}
Una scala di suoni. Sopra la linea, il livello sonoro in decibel. Sotto, l'intensità in watt per metro quadrato. Ogni passo di 10 dB moltiplica l'intensità per 10, quindi i 130 dB di un jet sono $10^{13}$ volte l'intensità alla soglia dell'udito.
:::

Perché i numeri da 0 a 130 descrivono un intervallo di 13 potenze di 10? La risposta è il [[common-logarithm|logaritmo decimale]]. Il decibel conta i fattori di 10 in un rapporto, e lo fanno anche la scala di acidità, la magnitudo di un terremoto e la magnitudine di una stella. In ciascuna di queste scale, sommare un numero fisso moltiplica la quantità per un fattore fisso. In questo capitolo studiamo queste scale che moltiplicano. Le leggiamo, calcoliamo con esse e impariamo gli errori che la gente commette quando dimentica che la scala è logaritmica.

::: note {for=teachers}
La @sec:lsc-orders definisce l'ordine di grandezza e la scala logaritmica, e dimostra che il punto medio tra due numeri su una scala logaritmica è la loro media geometrica. La @sec:lsc-decibels, la @sec:lsc-ph e la @sec:lsc-earthquakes trattano tre scale con dati reali. Ognuna usa le proprietà dei logaritmi del Capitolo 8 nello stesso modo, così gli studenti possono confrontarle. La @sec:lsc-stars-music aggiunge le magnitudini delle stelle, dove la scala funziona al contrario, e i semitoni della musica, dove la base è 2. Prevedi una lezione per ogni sezione. Un'app per misurare il suono sul telefono, o un po' di cartine indicatrici per il pH, è un buon lavoro in classe.
:::

## Obiettivi

Dopo questo capitolo saprai:

1. trovare l'ordine di grandezza di un numero e mettere numeri su una scala logaritmica;
2. convertire un rapporto di potenze in decibel e viceversa, e trovare il livello di due sorgenti insieme;
3. calcolare il pH di una soluzione dalla sua concentrazione di ioni idrogeno, e viceversa;
4. confrontare due terremoti per l'ampiezza e per l'energia delle loro onde;
5. confrontare la luminosità di due stelle dalle loro magnitudini, e contare i semitoni tra due note.

## Che cosa ti serve

Dal Capitolo 7 ti serve il [[common-logarithm|logaritmo decimale]]: $\log x = \log_{10} x$ è l'esponente $y$ tale che $10^y = x$. Vale anche $10^{\log x} = x$ e $\log 10^y = y$ (@prop:logd-cancel), e la [[log-function|funzione logaritmica]] è crescente (@thm:logd-inverse). Dal Capitolo 8 ti servono le [[laws-of-logarithms|proprietà dei logaritmi]], in particolare $\log(xy) = \log x + \log y$, $\log \frac{x}{y} = \log x - \log y$ e $\log x^r = r \log x$, e il [[change-of-base|cambiamento di base]] per $\log_2$. Ti serve anche la [[scientific-notation|notazione scientifica]], come $3.2 \cdot 10^5$, da S15.
