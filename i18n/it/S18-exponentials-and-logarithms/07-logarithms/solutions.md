---
title: Soluzioni
source: content/S18-exponentials-and-logarithms/07-logarithms/solutions.md
source_hash: "feec6c52"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:logd-question
1. Tra 3 e 4, poiché $3^3 = 27 < 50 < 81 = 3^4$.
2. $x = 3$, $x = -2$ e $x = \frac{1}{2}$.
3. $2^{2.3} \approx 4.92 < 5 < 5.10 \approx 2^{2.35}$, quindi $x \approx 2.3$.
4. Ogni potenza di $\frac{1}{3}$ è positiva, quindi nessuna è 0.
:::

::: answer chk:logd-definition
1. $2$, $-4$, $0$ e $\frac{1}{3}$.
2. $\log_6 216 = 3$, e $4^{1/2} = 2$.
3. $12$ e $-4$, per la @prop:logd-cancel.
4. $x = 5^{-1} = \frac{1}{5}$. Da $x^4 = 16$ e $x > 0$, si ha $x = 2$.
:::

::: answer chk:logd-common-natural
1. $5$, $-3$, $5$ e $0$.
2. $1000 \le 4321 < 10\,000$, quindi $3 \le \log 4321 < 4$, e 4321 ha 4 cifre.
3. $\log 3^{50} = 50 \log 3 \approx 23.86$, quindi $3^{50}$ ha 24 cifre.
4. Maggiore: $e < 10$, quindi $\ln 10 > \ln e = 1 = \log 10$, poiché $\ln$ è crescente.
:::

::: answer chk:logd-graphs
1. Il dominio è formato da tutti gli $x > 0$, l'immagine da tutti i numeri reali, e il punto è $(5, 1)$.
2. $\log_3 10 > \log_3 9 = 2$, e $\log_{1/3} 10 < \log_{1/3} 9 = -2$.
3. Il dominio è $x > -2$, e l'asintoto è $x = -2$.
4. Per $x > 2^{20} = 1\,048\,576$.
:::

::: answer chk:logd-estimate
1. $2^5 > 5^2$, quindi $\frac{5}{2} > \log_2 5$, una stima dall'alto.
2. $10^2 > 3^4$, quindi $\log 3 < \frac{2}{4} = 0.5$.
3. $8 = 2^3$, quindi $\log_2 8 = 3$. Se $\log_2 3 = \frac{p}{q}$, allora $2^p = 3^q$, pari uguale a dispari.
4. Maggiore: $3^{12} = 531\,441 > 524\,288 = 2^{19}$. Dividi per $2^{12}$.
:::

## Esercizi

::: solution exr:logd-compute
$6$, $-3$, $7$, $\frac{1}{2}$, $\frac{3}{2}$ (poiché $9^{3/2} = 27$) e $-4$ (poiché $\left(\frac{1}{2}\right)^{-4} = 16$).
:::

::: solution exr:logd-forms
$\log_7 49 = 2$, $\log_2 \frac{1}{32} = -5$, $\log_{100} 10 = \frac{1}{2}$, $3^5 = 243$, $10^{-1} = 0.1$ ed $e^0 = 1$.
:::

::: solution exr:logd-solve
$x = 3^5 = 243$. Da $x^4 = 81$ e $x > 0$, si ha $x = 3$. Da $x + 1 = 8$, si ha $x = 7$. Da $2x = 6^0 = 1$, si ha $x = \frac{1}{2}$. Infine, $x = \log_2 7 \approx 2.807$.
:::

::: solution exr:logd-search
$3^2 = 9 < 20 < 27 = 3^3$. Poi $3^{2.7} \approx 19.42$ e $3^{2.8} \approx 21.67$, quindi $2.7 < x < 2.8$. Infine $3^{2.72} \approx 19.85$ e $3^{2.73} \approx 20.07$, quindi $2.72 < x < 2.73$. Il rapporto dà $2.7268\ldots$
:::

::: solution exr:logd-digits
$64 \log 2 \approx 19.27$, quindi $2^{64}$ ha 20 cifre. $100 \log 5 \approx 69.90$, quindi $5^{100}$ ha 70 cifre. $20 \log 7 \approx 16.90$, quindi $7^{20}$ ha 17 cifre.
:::

::: solution exr:logd-domain
$x > -4$, con asintoto $x = -4$. $x < 5$, con asintoto $x = 5$. $x > 3$, con asintoto $x = 3$.
:::

::: solution exr:logd-bounds
$3^2 = 9 < 10 = 10^1$, quindi $\frac{2}{1} < \log_3 10$ per la @prop:logd-estimate. $3^{21} > 10^{10}$, quindi $\frac{21}{10} > \log_3 10$.
:::

::: solution exr:logd-compare-logs
$25 < 27 = 3^3$, quindi $\log_3 25 < 3$, e $10 > 8 = 2^3$, quindi $\log_2 10 > 3$. Quindi $\log_3 25 < 3 < \log_2 10$. Allo stesso modo, $2 < 3$ dà $\log_3 2 < 1 < \log_2 3$.
:::

::: solution exr:logd-irrational-log2
Poiché $1 < 2 < 10$, si ha $0 < \log 2 < 1$. Supponiamo che $\log 2 = \frac{p}{q}$ con $p, q \ge 1$ numeri interi. Per la @prop:logd-estimate, $10^p = 2^q$. Il numero 5 divide $10^p$. Non divide $2^q$, il cui unico fattore primo è 2. Questo è impossibile.
:::

::: solution exr:logd-irrational-more
Se $\log_2 5 = \frac{p}{q}$, allora $p \ge 1$ e $2^p = 5^q$, pari uguale a dispari. Se $\log_3 2 = \frac{p}{q}$, allora $0 < \frac{p}{q} < 1$ e $3^p = 2^q$, dispari uguale a pari. Ma $\log_4 8 = \frac{3}{2}$ è una frazione, poiché $4^{3/2} = 8$.
:::

::: solution exr:logd-slope-three
$c = \ln 3 \approx 1.0986$ e $h = \frac{1}{10c} \approx 0.0910$. La pendenza è compresa tra $1.0986$ e $\frac{10}{9} \cdot 1.0986 \approx 1.2207$. Una calcolatrice dà circa $1.1554$. La pendenza di $10^x$ in $(0, 1)$ è $\ln 10 \approx 2.303$.
:::

::: solution exr:logd-inverse
L'immagine di $2^x$ è l'insieme dei numeri positivi, quindi l'immagine di $f$ è formata da tutti gli $y > -1$. Da $y = 3 \cdot 2^x - 1$ si ricava $2^x = \frac{y + 1}{3}$, quindi $f^{-1}(y) = \log_2 \frac{y + 1}{3}$, con dominio $y > -1$. Inoltre $f\left(f^{-1}(y)\right) = 3 \cdot \frac{y + 1}{3} - 1 = y$.
:::

::: solution exr:logd-bacteria
Dopo $t$ minuti la coltura si è moltiplicata per $2^{t/20}$. Da $2^{t/20} = 1000$ si ricava $t = 20 \log_2 1000 \approx 199.3$. Poiché $9 < \log_2 1000 < 10$, si ha $180 < t < 200$.
:::

::: hint exr:logd-first-digit
Poni $a = 10^f$, quindi $n = a \cdot 10^k$ con $1 \le a < 10$: questa è la notazione scientifica, e la prima cifra di $n$ è la parte intera di $a$. Ora $d \le a < d + 1$ esattamente quando $\log d \le f < \log (d + 1)$. Per $2^{100}$, $f = 0.103 < 0.301 = \log 2$, quindi la prima cifra è 1.
:::

::: hint exr:logd-not-power
Da $\log_2 n = \frac{p}{q}$ si ricava $2^p = n^q$. Scrivi $n = 2^a m$ con $m$ dispari. Se $m > 1$, allora $m$ divide $2^p$, ma l'unico divisore dispari di una potenza di 2 è 1.
:::

::: hint exr:logd-slower
Per $x < 0$, $2^x > 0 > x$. Per $x \ge 0$, sia $n$ la parte intera di $x$, quindi $n \le x < n + 1$. Per la @prop:dbl-bernoulli, $2^x \ge 2^n \ge 1 + n > x$. Poi applica la funzione crescente $\log_2$ a $2^x > x$ per $x > 0$.
:::
