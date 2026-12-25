---
title: Esercizi
source: content/S22-statistics/05-z-scores/exercises.md
source_hash: "a9436d78"
translator: agent
reviewed_by: ""
---

::: exercise exr:zsc-compute {level=1}
Una lista ha media 40 e deviazione standard 5.

(a) Trova i punteggi z di 50, 32.5 e 40. (b) Quali valori hanno i punteggi z $-1.2$ e 2.4?
:::

::: exercise exr:zsc-five {level=1}
Trova la media, la deviazione standard e i punteggi z della lista 4, 6, 8, 10, 12. Verifica che la somma dei punteggi z è 0.
:::

::: exercise exr:zsc-iq-style {level=1}
I punteggi di un ampio test seguono una curva normale con media 100 e deviazione standard 15 (numeri inventati). Quale percentuale di punteggi è (a) sotto 85, (b) sopra 130, (c) tra 85 e 115?
:::

::: exercise exr:zsc-rank {level=1}
In una classe di 25 alunni, esattamente 18 hanno meno punti di Minh. Qual è il rango percentile di Minh? Minh ha il 72% dei punti?
:::

::: exercise exr:zsc-backwards {level=1}
Usa la tabella della @sec:nor-areas al contrario. Trova $z$ con (a) $\Phi(z) = 0.80$, (b) $\Phi(z) = 0.95$, (c) $\Phi(z) = 0.10$.
:::

::: exercise exr:zsc-inches {level=2}
Le altezze di un gruppo hanno media 165 cm e deviazione standard 8 cm. Un pollice è 2.54 cm. (a) Trova la media e la deviazione standard in pollici. (b) Trova il punteggio z di 181 cm in entrambe le unità.
:::

::: exercise exr:zsc-saved {level=2}
Per un compito gli alunni impiegano in media 20 minuti, con deviazione standard 4 minuti. Il limite di tempo è 30 minuti, e il tempo risparmiato di ogni alunno è $y = 30 - x$. (a) Trova la media e la deviazione standard dei tempi risparmiati. (b) Un alunno impiega 26 minuti. Trova il punteggio z del tempo impiegato e del tempo risparmiato.
:::

::: exercise exr:zsc-sprint {level=2}
In una giornata sportiva scolastica, Hoa corre 100 metri in 12.1 secondi, dove la media è 12.9 s e la deviazione standard 0.4 s. Hoa salta anche 5.9 m nel salto in lungo, dove la media è 5.2 m e la deviazione standard 0.35 m. In quale gara Hoa ha fatto meglio rispetto agli altri? Tutti i numeri sono inventati.
:::

::: exercise exr:zsc-eggs {level=2}
Le masse delle uova seguono una curva normale con media 60 g e deviazione standard 5 g. (a) Le uova di 63 g o più sono vendute come grandi. Quale percentuale è? (b) Trova il 99° percentile delle masse.
:::

::: exercise exr:zsc-cutoff {level=2}
Un'azienda somministra un test con media 500 e deviazione standard 100, e i punteggi seguono una curva normale. Invita al colloquio il 5% migliore. Quale punteggio deve avere un candidato?
:::

::: exercise exr:zsc-squares {level=2}
Siano $z_1, \dots, z_n$ i punteggi z di una lista. Dimostra che $z_1^2 + z_2^2 + \dots + z_n^2 = n$.
:::

::: exercise exr:zsc-list-percentiles {level=2}
I tempi di svolgimento dei compiti della classe S13 sono 20, 22, 25, 27, 28, 30, 31, 33, 35, 37, 40, 44 minuti. (a) Trova tutti i possibili 75° percentili della lista. Il terzo quartile 36 è uno di questi? (b) Trova il rango percentile di 33.
:::

::: exercise exr:zsc-rank-check {level=2}
Usa i punteggi di matematica della @fig:zsc-opening: 41, 50, 50, 51, 53, 54, 54, 55, 56, 58, 60, 61, 61, 62, 66, 67, 70, 70, 75, 86, con media 60 e deviazione standard 10. (a) Trova i ranghi percentili di 75 e di 50 nella lista. (b) Stimali con la curva normale. (c) Quale stima è peggiore, e perché una lista di 20 valori può non coincidere con la curva?
:::

::: exercise exr:zsc-quartile-test {level=2}
Una lista di 200 valori ha media 50 e deviazione standard 12. I suoi quartili sono 42 e 58 e la sua mediana è 50. La lista è vicina alla normale secondo la verifica dei quartili?
:::

::: exercise exr:zsc-iqr {level=2}
Una lista è vicina alla normale e la sua apertura interquartile è 27. Stima la sua deviazione standard.
:::

::: exercise exr:zsc-plot-points {level=2}
Una lista ha 10 valori. Trova $z_1$, $z_5$ e $z_{10}$ per il suo grafico dei percentili normali.
:::

::: exercise exr:zsc-samuelson {level=3}
Siano $z_1, \dots, z_n$ i punteggi z di una lista con $n \ge 2$ valori. Dimostra che $|z_i| \le \sqrt{n - 1}$ per ogni $i$. Quindi in una lista di 5 valori, nessun valore supera 2 deviazioni standard dalla media.
:::

::: exercise exr:zsc-far-out {level=3}
Tukey usava anche le recinzioni esterne, tre scarti interquartili oltre i quartili. Per una curva normale, dove si trovano le recinzioni esterne, e quale area sta al di fuori?
:::

::: exercise exr:zsc-uniform-plot {level=3}
La lista $1, 2, 3, \dots, 20$ ha lo stesso numero di valori in ogni intervallo di uguale lunghezza. Traccia a mano il suo grafico dei percentili normali. Dove si allontana da una retta, e perché?
:::

::: exercise exr:zsc-probable-error {level=4 source=miller2026q}
McAlister chiamava i quartili di una curva normale «quartile superiore» e «quartile inferiore», e osservava che corrispondono agli errori probabili degli astronomi. Nominò anche gli ottili, che dividono l'area in otto parti uguali. (a) Dimostra che un valore di una lista normale si trova entro un errore probabile $0.6745\sigma$ dalla media con probabilità $\frac12$. (b) Trova gli ottili di una curva normale come $\mu + k\sigma$. (c) Trova lo scarto interquartile e la distanza tra gli ottili esterni in deviazioni standard, e il loro rapporto.
:::

## Parliamone

1. Spiega a un amico la differenza tra «Lan ha ottenuto l'80% dei punti» e «Lan è all'80° percentile». Inventa un test in cui entrambe le affermazioni sono vere per alunni diversi.
2. Perché un punteggio z non ha unità di misura? Perché questo è utile quando si confrontano una corsa e un salto in lungo?
3. Un giornale scrive che metà degli alunni di una città è sotto la media. Quando è vero questo? Usa le parole media, mediana e punteggio z nella risposta.
4. Progetto. Trova una lista reale di almeno 30 valori, per esempio le altezze della tua classe o un insieme di dati dal libro gratuito OpenIntro [@diez2019]. Trova la media, la deviazione standard, la mediana e i quartili. Usa la verifica dei quartili e un grafico dei percentili normali per decidere se la lista è vicina alla normale.
