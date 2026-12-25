---
title: Soluzioni
source: content/S22-statistics/02-distributions/solutions.md
source_hash: "08c77374"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:dst-variables
1. Il colore è qualitativo, il numero di gol è un conteggio e la massa è una misura.
2. $\frac{6}{40} = 0.15$, $\frac{22}{40} = 0.55$ e $\frac{12}{40} = 0.30$. La somma è $0.15 + 0.55 + 0.30 = 1$.
3. Per esempio, classi che si sovrappongono, così che alcuni valori vengono contati due volte. Una domanda che consente più risposte per persona ha lo stesso effetto.
:::

::: answer chk:dst-density
1. L'ampiezza è 15, quindi l'altezza è $\frac{30}{15} = 2$ per cento per unità.
2. L'area è $2 \cdot 7.5 = 15$, quindi il 15% dei dati.
3. Metà della classe da 60 a 100, se i suoi valori sono distribuiti uniformemente, più tutta la classe da 100 a 170: $0.5 \cdot 20.7 + 6.0 \approx 16.4$%. La percentuale esatta è $\frac{16}{116} \approx 13.8$%.
:::

::: answer chk:dst-shape
1. La maggior parte delle persone sono alunni, con età in un intervallo ristretto, e i pochi insegnanti hanno tra circa 22 e 65 anni. Quindi la distribuzione ha un picco alto alle età degli alunni e una coda lunga a destra. È asimmetrica a destra, con gli insegnanti come secondo gruppo, poco numeroso.
2. $h = 0.25 \cdot 2 + 0.75 \cdot 6 = 0.5 + 4.5 = 5$ per cento per unità.
3. Per esempio, i voti in una prova facile, oppure l'età al decesso in un paese ricco. La maggior parte dei valori è alta e solo alcuni sono molto più bassi.
:::

::: answer chk:dst-mean
1. La media è $\frac{20}{4} = 5$. Gli scarti sono $-2$, $-2$, 0 e 4, e la loro somma è 0.
2. Per la @prop:dst-linear la media dei punteggi è $2.5 \cdot 26 + 5 = 70$.
3. Per la @prop:dst-groups la media è $\frac{12 \cdot 70 + 18 \cdot 60}{30} = \frac{840 + 1080}{30} = 64$.
:::

::: answer chk:dst-centre
1. $S(3) = 1 + 0 + 0 + 5 + 17 = 23$ e $S(7.2) = 5.2 + 4.2 + 4.2 + 0.8 + 12.8 = 27.2$. La mediana 3 dà la somma minore.
2. Un valore aumenta di $d = 50$, quindi per la @prop:dst-move-one la media aumenta di $\frac{50}{50} = 1$. La media corretta è 13.
3. La media è $\frac{9 \cdot 2000 + 20000}{10} = 3800$ e la mediana è 2000. La mediana descrive lo stipendio di una persona tipica: 9 delle 10 persone guadagnano 2000.
:::

## Esercizi

::: solution exr:dst-kinds
(a) Categorica. (b) Un conteggio. (c) Una misura. (d) Categorica: il codice è un nome per un luogo, e una media di codici postali non ha significato.
:::

::: solution exr:dst-rel-freq
$\frac{4}{25} = 0.16$, $\frac{9}{25} = 0.36$, $\frac{8}{25} = 0.32$, $\frac{3}{25} = 0.12$ e $\frac{1}{25} = 0.04$. La somma è 1.
:::

::: solution exr:dst-density-height
$\frac{20}{10} = 2$, $\frac{50}{20} = 2.5$ e $\frac{30}{30} = 1$ per cento per unità. La barra da 10 a 30 è la più alta.
:::

::: solution exr:dst-area-read
L'ampiezza è 3, quindi la percentuale è $3 \cdot 8 = 24$%.
:::

::: solution exr:dst-shape-name
(a) Asimmetrica a destra: la maggior parte delle famiglie guadagna una quantità moderata, e poche guadagnano molto di più. (b) Asimmetrica a sinistra: la maggior parte dei voti è alta e solo alcuni sono bassi. (c) Spesso bimodale, o almeno larga in cima, perché le altezze delle donne e degli uomini hanno centri diversi.
:::

::: solution exr:dst-mean-sigma
$\sum x_i = 40$ e $\bar{x} = 8$. Gli scarti sono $-4$, $-1$, $-1$, 2 e 4, e $\sum (x_i - \bar{x}) = 0$, come afferma la @prop:dst-deviations.
:::

::: solution exr:dst-weighted
$0.2 \cdot 85 + 0.5 \cdot 72 + 0.3 \cdot 64 = 17 + 36 + 19.2 = 72.2$.
:::

::: solution exr:dst-mean-median
La media è $\frac{55}{5} = 11$ e la mediana è 2. La mediana descrive un valore tipico. La media è maggiore di quattro dei cinque valori, a causa del valore anomalo 47.
:::

::: solution exr:dst-unequal
(a) Le densità sono $\frac{6}{5} = 1.2$, $\frac{12}{10} = 1.2$, $\frac{14}{10} = 1.4$, $\frac{26}{20} = 1.3$, $\frac{26}{20} = 1.3$ e $\frac{16}{25} = 0.64$ per cento per anno. Le età sono più concentrate da 15 a 25 anni, anche se le classi da 25 a 65 contengono più persone.

(b) Supponiamo che le età siano distribuite uniformemente all'interno di ogni classe. Da 20 a 25 l'area è $5 \cdot 1.4 = 7$, e da 25 a 30 è $5 \cdot 1.3 = 6.5$. La stima è 13.5%.
:::

::: solution exr:dst-combine
Per la @prop:dst-groups la media è $\frac{30 \cdot 165 + 20 \cdot 158}{50} = \frac{8110}{50} = 162.2$ cm. Il numero 161.5 è la media semplice delle due medie. Assegna ai due gruppi lo stesso peso, ma i maschi sono più delle femmine.
:::

::: solution exr:dst-missing
La somma dei cinque valori è $5 \cdot 12 = 60$. I quattro valori noti danno 49, quindi il quinto valore è 11.
:::

::: solution exr:dst-dev-zero
(a) Gli scarti hanno somma 0, quindi $-3 + 1 + d + 4 - 1 = 0$ e $d = -1$.

(b) Ogni valore è la media più il suo scarto: 7, 11, 9, 14 e 9.
:::

::: solution exr:dst-median-min
(a) $S(0) = 1 + 3 + 8 + 10 = 22$, $S(3) = 2 + 0 + 5 + 7 = 14$, $S(5) = 4 + 2 + 3 + 5 = 14$ e $S(8) = 7 + 5 + 0 + 2 = 14$.

(b) La lista ha quattro valori, quindi per la @prop:dst-median-min la somma è minima esattamente per $3 \leq c \leq 8$. Il suo valore minimo è 14. La mediana 5.5 è uno di questi numeri.
:::

::: solution exr:dst-geyser-mean
I valori centrali sono 42.5, 47.5, ..., 107.5. La stima è $\frac{1 \cdot 42.5 + 15 \cdot 47.5 + \cdots + 1 \cdot 107.5}{299} = \frac{21747.5}{299} \approx 72.7$ minuti. È 0.4 minuti maggiore della media esatta.
:::

::: solution exr:dst-move-one
(a) Il valore cambia di $d = 38 - 83 = -45$, quindi la media cambia di $\frac{-45}{20} = -2.25$. La media corretta è 61.75.

(b) Sì, può accadere. La mediana è la media del 10º e dell'11º valore. Se i valori vicino al centro sono molto distanti, la variazione di un singolo valore può spostare la mediana di più di 2.25. Ma la mediana non può oltrepassare i valori adiacenti al centro, per quanto grande sia l'errore. La media non ha questo limite.
:::

::: hint exr:dst-between-proof
Scrivi la media dei due gruppi come media ponderata con peso $a = \frac{n_A}{n_A + n_B}$.
:::

::: solution exr:dst-between-proof
Siano i gruppi con $n_A \geq 1$ e $n_B \geq 1$ membri, e sia $a = \frac{n_A}{n_A + n_B}$, quindi $0 < a < 1$. Per la @prop:dst-groups la media è $\bar{x} = a \bar{x}_A + (1 - a) \bar{x}_B$. Allora $\bar{x} - \bar{x}_A = (1 - a)(\bar{x}_B - \bar{x}_A) \geq 0$ e $\bar{x}_B - \bar{x} = a(\bar{x}_B - \bar{x}_A) \geq 0$. Quindi $\bar{x}_A \leq \bar{x} \leq \bar{x}_B$. Poiché $1 - a > 0$, l'uguaglianza $\bar{x} = \bar{x}_A$ vale esattamente quando $\bar{x}_A = \bar{x}_B$.
:::

::: hint exr:dst-skew-counter
Rifletti la lista del @pit:dst-skew-rule: sostituisci ogni valore $x$ con $3 - x$.
:::

::: solution exr:dst-skew-counter
Prendi 0, 2, 2, 2, 2, 2, 3, 3, 3, 3. La sua coda lunga è a sinistra, allo 0. La sua mediana è la media del 5º e del 6º valore, 2. La sua media è $\frac{0 + 10 + 12}{10} = 2.2$, che è maggiore. La @prop:mid-symmetric riguarda solo dati simmetrici, e questa lista non è simmetrica, quindi non c'è contraddizione.
:::

::: hint exr:dst-resistant-proof
Conta quanti valori della nuova lista sono minori o uguali a $x_{k+2}$, e quanti maggiori o uguali a $x_k$.
:::

::: solution exr:dst-resistant-proof
Nella vecchia lista, i $k + 2$ valori $x_1, \ldots, x_{k+2}$ sono minori o uguali a $x_{k+2}$. La modifica riguarda un valore, quindi almeno $k + 1$ valori della nuova lista sono minori o uguali a $x_{k+2}$. Quindi il $(k+1)$-esimo valore più piccolo della nuova lista, cioè la sua mediana, è minore o uguale a $x_{k+2}$.

Allo stesso modo, i $k + 2$ valori $x_k, \ldots, x_{2k+1}$ della vecchia lista sono maggiori o uguali a $x_k$, quindi almeno $k + 1$ valori della nuova lista sono maggiori o uguali a $x_k$. La nuova lista ha $2k + 1$ valori, quindi il suo $(k+1)$-esimo valore più piccolo è anche il suo $(k+1)$-esimo valore più grande. Quindi la nuova mediana è maggiore o uguale a $x_k$.
:::

::: hint exr:dst-hippel
Trova il 500º e il 501º valore dalle frequenze cumulate. Poi confronta le percentuali sotto la mediana e sopra di essa.
:::

::: solution exr:dst-hippel
(a) L'istogramma ha il suo picco a 1 e 2 e una coda a destra, fino a 6. È asimmetrico a destra.

(b) La media è $\frac{0 \cdot 138 + 1 \cdot 302 + 2 \cdot 298 + 3 \cdot 174 + 4 \cdot 67 + 5 \cdot 18 + 6 \cdot 3}{1000} = \frac{1796}{1000} = 1.796$. Le frequenze cumulate sono 138, 440 e 738, quindi il 500º e il 501º valore sono entrambi 2, e la mediana è 2.

(c) No. La coda è a destra, ma la media è minore della mediana. La mediana è 2, e il 29.8% delle famiglie ha esattamente 2 figli. Sotto la mediana si trova il 44.0% delle famiglie, e sopra di essa solo il 26.2%. Gli scarti hanno somma 0, quindi i molti valori pari a 0 e 1 tirano la media sotto 2, e la breve coda a destra non riesce a riportarla su. I conteggi con pochi valori distinti hanno spesso molti valori uguali alla mediana, e allora la regola può non valere.
:::
