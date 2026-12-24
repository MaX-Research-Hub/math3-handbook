---
title: Esercizi
source: content/S18-exponentials-and-logarithms/08-laws-of-logarithms/exercises.md
source_hash: "2d394954"
translator: agent
reviewed_by: ""
---

::: exercise exr:logl-evaluate {level=1}
Calcola senza calcolatrice: $\log_2 40 - \log_2 5$, $\log_6 4 + \log_6 9$, $\log 25 + \log 4$, $\log_3 54 - \log_3 2$ e $\log_5 \sqrt[4]{125}$.
:::

::: exercise exr:logl-from-two {level=1}
Usa $\log 2 \approx 0.3010$ e $\log 3 \approx 0.4771$, senza calcolatrice, per calcolare $\log 6$, $\log 1.5$, $\log 0.25$, $\log 72$, $\log 5$ e $\log \sqrt{12}$.
:::

::: exercise exr:logl-expand {level=1}
Sviluppa in somme e differenze di logaritmi. Tutte le lettere sono numeri positivi.
1. $\log(100 x^3)$
2. $\log_2 \frac{x}{4y}$
3. $\ln\left(e^2 \sqrt{x}\right)$
4. $\log_3 \frac{x^2 \sqrt[3]{y}}{9 z^4}$
:::

::: exercise exr:logl-combine {level=1}
Scrivi come un solo logaritmo. Tutte le lettere sono numeri positivi.
1. $\log x + 2 \log y - 3 \log z$
2. $\frac12 \log_3 x - \log_3 9$
3. $\ln a - \ln b + 1$
4. $3 \log 2 + \log 5 - 1$
:::

::: exercise exr:logl-calculator {level=1}
Usa una calcolatrice e il cambiamento di base per calcolare $\log_5 17$, $\log_{0.5} 10$ e $\log_{12} 1000$ con tre decimali. Verifica ogni risultato con il tasto $x^y$.
:::

::: exercise exr:logl-swap {level=1}
Calcola senza calcolatrice: $\log_4 64 \cdot \log_{64} 4$, $\log_9 3$, $\log_{1/3} 81$ e $\log_{\sqrt{2}} 8$.
:::

::: exercise exr:logl-true-false {level=1}
Vero o falso per ogni $x > 0$? Dai una dimostrazione o un controesempio.
1. $\log(2x) = 2 \log x$
2. $\log \frac{x}{10} = \log x - 1$
3. $\log(x + 10) = \log x + 1$
4. $\frac12 \log x = \log \sqrt{x}$
5. $\log(x^3) = (\log x)^3$
:::

::: exercise exr:logl-count-digits {level=1}
Usa $\log 2 \approx 0.30103$ e $\log 7 \approx 0.84510$ per determinare il numero di cifre di $7^{40}$ e di $2^{1000}$.
:::

::: exercise exr:logl-paper-rule {level=1}
Costruisci un regolo calcolatore con due strisce di carta quadrettata. Usa 10 cm per un'unità del logaritmo decimale, e segna 1, 1.5, 2, 3, ..., 10 su ogni striscia. Usa il regolo per calcolare $1.5 \cdot 4$, $2.5 \cdot 3$ e $\frac{8}{2.5}$.
:::

::: exercise exr:logl-chain {level=2}
Siano $a$, $b$ e $c$ numeri positivi, tutti diversi da 1. Dimostra che $\log_a b \cdot \log_b c \cdot \log_c a = 1$.
:::

::: exercise exr:logl-power-base {level=2}
Sia $b > 0$ con $b \ne 1$, $x > 0$ e $m \ne 0$. Dimostra che $\log_{b^m} x = \frac{1}{m} \log_b x$. Usa il risultato per calcolare $\log_8 32$ e $\log_{\sqrt{3}} 27$.
:::

::: exercise exr:logl-swap-powers {level=2}
Siano $a$, $c$ e $b$ numeri positivi con $b \ne 1$. Dimostra che $a^{\log_b c} = c^{\log_b a}$. Verifica la regola con $a = 4$, $c = 8$ e $b = 2$.
:::

::: exercise exr:logl-quotient-again {level=2}
Dimostra la proprietà del quoziente a partire dalla proprietà del prodotto e dalla @prop:logl-reciprocal, senza usare le proprietà delle potenze.
:::

::: exercise exr:logl-sum-true {level=2}
Trova tutte le coppie di numeri positivi $a$ e $b$ tali che $\log(a + b) = \log a + \log b$. Dimostra che $a > 1$ e $b > 1$ per ogni coppia, e trovane due.
:::

::: exercise exr:logl-bounds {level=2}
Usa $2^{10} = 1024$ e $2^{13} = 8192$ per dimostrare che $0.3 < \log 2 < \frac{4}{13}$. Usa il cambiamento di base per ottenere una stima di $\log_2 10$.
:::

::: exercise exr:logl-not-fraction {level=3}
Dimostra che $\log_2 3$ non è una frazione $\frac{p}{q}$ di numeri interi. Poi dimostra che $\log 2$ non è una frazione.
:::

::: exercise exr:logl-squares-scale {level=3}
Molti regoli calcolatori hanno una scala A sopra la scala D. La scala A va da 1 a 100 sulla stessa lunghezza per cui la scala D va da 1 a 10. Dimostra che ogni segno $x$ della scala D si trova sotto il segno $x^2$ della scala A. Spiega come trovare $\sqrt{20}$ con le due scale, e perché $\sqrt{2}$ e $\sqrt{20}$ stanno su metà diverse della scala A.
:::

::: exercise exr:logl-product-base {level=3}
Siano $a$, $b$ e $ab$ numeri positivi diversi da 1, e sia $x > 0$ con $x \ne 1$. Dimostra che
$$ \frac{1}{\log_{ab} x} = \frac{1}{\log_a x} + \frac{1}{\log_b x}. $$
Usa il risultato per calcolare $\log_8 x$ sapendo che $\log_2 x = 6$ e $\log_4 x = 3$, e verifica il risultato con il valore di $x$.
:::

## Parliamone

1. Un amico dice: «$\log(a + b) = \log a + \log b$, perché il logaritmo è come moltiplicare per un numero.» Spiega l'errore e indica la proprietà corretta a cui forse pensa il tuo amico.
2. Perché Briggs preferì la base 10 per le sue tavole, e perché i matematici oggi preferiscono la base $e$?
3. Un regolo calcolatore dà solo tre cifre. Era sufficiente per un ingegnere che progettava un ponte? Scopri come gli ingegneri verificavano i loro risultati prima delle calcolatrici.
4. Progetto: costruisci il regolo calcolatore dell'@exr:logl-paper-rule, e fai una gara su dieci prodotti con un amico che usa carta e penna. Chi è più veloce, e chi commette meno errori?
