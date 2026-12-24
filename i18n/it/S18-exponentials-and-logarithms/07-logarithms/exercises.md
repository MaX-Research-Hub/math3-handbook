---
title: Esercizi
source: content/S18-exponentials-and-logarithms/07-logarithms/exercises.md
source_hash: "a73589ee"
translator: agent
reviewed_by: ""
---

::: exercise exr:logd-compute {level=1}
Calcola dalla definizione: $\log_2 64$, $\log_5 \frac{1}{125}$, $\log 10^7$, $\log_4 2$, $\log_9 27$ e $\log_{1/2} 16$.
:::

::: exercise exr:logd-forms {level=1}
Scrivi ogni uguaglianza con una potenza in forma logaritmica, e ogni uguaglianza con un logaritmo in forma di potenza: $7^2 = 49$, $2^{-5} = \frac{1}{32}$, $100^{1/2} = 10$, $\log_3 243 = 5$, $\log 0.1 = -1$ e $\ln 1 = 0$.
:::

::: exercise exr:logd-solve {level=1}
Risolvi ogni equazione: $\log_3 x = 5$, $\log_x 81 = 4$, $\log_2 (x + 1) = 3$, $\log_6 (2x) = 0$ e $2^x = 7$.
:::

::: exercise exr:logd-search {level=1}
Usa una calcolatrice e la ricerca della @sec:logd-question per trovare la soluzione di $3^x = 20$ con due decimali. Confronta con il valore di $\frac{\log 20}{\log 3}$ sulla calcolatrice. Il Capitolo 8 dimostra che questo quoziente è $\log_3 20$.
:::

::: exercise exr:logd-digits {level=1}
Sapendo che $\log 2 \approx 0.30103$, $\log 5 \approx 0.69897$ e $\log 7 \approx 0.84510$, trova il numero di cifre di $2^{64}$, $5^{100}$ e $7^{20}$. Usa l'@ex:logd-power-digits come modello.
:::

::: exercise exr:logd-domain {level=1}
Determina il dominio e l'asintoto verticale di $y = \log_2 (x + 4)$, $y = \log (5 - x)$ e $y = \ln (2x - 6)$.
:::

::: exercise exr:logd-bounds {level=2}
Dimostra che $2 < \log_3 10 < 2.1$. Usa $3^2 < 10$ e $3^{21} = 10\,460\,353\,203$ con la @prop:logd-estimate.
:::

::: exercise exr:logd-compare-logs {level=2}
Senza calcolatrice, metti in ordine i numeri $\log_2 10$, $\log_3 25$ e $3$. Poi metti in ordine $\log_2 3$, $\log_3 2$ e $1$.
:::

::: exercise exr:logd-irrational-log2 {level=2}
Dimostra che $\log 2$ non è una frazione. Segui la dimostrazione della @prop:logd-irrational.
:::

::: exercise exr:logd-irrational-more {level=2}
Dimostra che $\log_2 5$ e $\log_3 2$ non sono frazioni. $\log_4 8$ è una frazione?
:::

::: exercise exr:logd-slope-three {level=2}
Usa la @prop:logd-slope con $b = 3$ e $k = 10$. Calcola $h$ e trova un intervallo per la pendenza della corda di $y = 3^x$ da $(0, 1)$ a $(h, 3^h)$. Verifica con una calcolatrice. Qual è la pendenza di $y = 10^x$ in $(0, 1)$?
:::

::: exercise exr:logd-inverse {level=2}
Sia $f(x) = 3 \cdot 2^x - 1$. Determina l'immagine di $f$. Trova l'inversa $f^{-1}$, con il suo dominio, e verifica che $f\left(f^{-1}(y)\right) = y$.
:::

::: exercise exr:logd-bacteria {level=2}
Una coltura di batteri raddoppia ogni 20 minuti. Dopo quanti minuti sarà 1000 volte più grande? Scrivi la risposta con un logaritmo. Usa $2^9 < 1000 < 2^{10}$ per stringerla tra due numeri interi di minuti.
:::

::: exercise exr:logd-first-digit {level=3}
Sia $n \ge 1$ un numero intero, e sia $f$ la parte decimale di $\log n$, in modo che $\log n = k + f$ con $k$ intero e $0 \le f < 1$. Dimostra che la prima cifra di $n$ è la cifra $d$ tale che $\log d \le f < \log (d + 1)$. Usa questo fatto e $\log 2^{100} = 30.103$ per trovare la prima cifra di $2^{100}$.
:::

::: exercise exr:logd-not-power {level=3}
Sia $n \ge 2$ un numero intero. Dimostra che $\log_2 n$ è una frazione esattamente quando $n$ è una potenza di 2.
:::

::: exercise exr:logd-slower {level=3}
Dimostra che $\log_2 x < x$ per ogni $x > 0$. Prima dimostra che $2^x > x$ per ogni $x$ reale, usando la disuguaglianza di Bernoulli per la parte intera di $x$.
:::

## Parliamone

1. Un amico dice: «Un logaritmo è una potenza.» Ha ragione? Spiega la differenza tra una potenza e un esponente con l'esempio $\log_2 8 = 3$.
2. Perché una calcolatrice ha un tasto per $\log$ e uno per $\ln$, ma non uno per ogni base? Come faresti a trovare $\log_7 100$ senza un tasto per la base 7?
3. I terremoti, l'intensità del suono e l'acidità dell'acqua si misurano su scale di logaritmi decimali. Trova una di queste scale e spiega che cosa significa un passo di 1 su quella scala.
4. Progetto: elenca le coppie $(p, q)$ con $q \le 60$ per cui $3^q$ e $2^p$ sono vicine. Quali frazioni $\frac{p}{q}$ si avvicinano di più a $\log_2 3$? Spiega perché la musica usa 12 note e perché alcune teorie musicali dividono l'ottava in 53 passi.
