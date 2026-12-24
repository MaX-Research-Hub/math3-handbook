---
title: Soluzioni
source: content/S18-exponentials-and-logarithms/05-compound-interest/solutions.md
source_hash: "5dcd436a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cmpd-yearly
1. $2500 \cdot 1.03^8 \approx 3166.93$.
2. $20\,000 \cdot 1.05^{-6} \approx 14\,924.31$.
3. $(1 + r)^5 = \frac{5000}{4000} = 1.25$, quindi $1 + r = 1.25^{1/5} \approx 1.0456$ e il tasso è circa 4.56%.
4. In ogni anno il conto a interesse composto rende $r$ volte il proprio montante, e per la @prop:cmpd-beats-simple questo montante è maggiore del montante semplice, che è almeno $P$. Il conto a interesse semplice rende solo $rP$. Quindi il conto a interesse composto guadagna di più in ogni anno e il divario aumenta.
:::

::: answer chk:cmpd-periods
1. $8000 \cdot 1.005^{24} \approx 9017.28$.
2. Il tasso per un periodo è 2.5% e 4 anni contengono 8 periodi.
3. Prendi $r = 0.12$, $n = 6$ e $k = 2$ nella @prop:cmpd-split: $1.01^{12} > 1.02^6$. Una calcolatrice dà $1.01^{12} \approx 1.12683$ e $1.02^6 \approx 1.12616$.
4. Per un $s$ piccolo, il quadrato $s^2$ è molto più piccolo di $s$. Per esempio, con $s = 0.01$ si ha $\frac{s^2}{4} = 0.000025$, che è 400 volte più piccolo di $s$.
:::

::: answer chk:cmpd-effective
1. $1.02^4 - 1 \approx 0.0824$, quindi 8.24%.
2. $\left(1 + \frac{0.049}{12}\right)^{12} \approx 1.05012$. Quindi il 4.9% accreditato mensilmente è migliore, ma di poco.
3. $1.015^{12} - 1 \approx 0.1956$, quindi 19.56%.
4. 9 mesi sono $\frac34$ di un anno: $2000 \cdot 1.06^{3/4} \approx 2089.34$.
:::

::: answer chk:cmpd-saving
1. $\frac{3^8 - 1}{3 - 1} = \frac{6560}{2} = 3280$.
2. $500 \cdot \frac{1.03^6 - 1}{0.03} \approx 3234.20$.
3. $R = \frac{4000 \cdot 0.06 \cdot 1.06^3}{1.06^3 - 1} \approx 1496.44$.
4. L'interesse di ogni anno è $r$ volte il debito. Il debito diminuisce, quindi l'interesse diminuisce e una parte maggiore della stessa rata va a ridurre il debito.
:::

::: answer chk:cmpd-depreciation
1. $600 \cdot 0.75^3 = 253.125 \approx 253.13$.
2. $0.88^5 \approx 0.5277$, quindi circa 52.77%.
3. $1000 \cdot 1.02^{-10} \approx 820.35$.
4. $1.1^{10} \approx 2.5937$. Sì, è compreso tra $2.4414$ e $2.6130$. Nota che la @prop:cmpd-split non dimostra questo fatto, poiché 10 non è un multiplo di 4 e 12 non è un multiplo di 10.
:::

## Esercizi

::: solution exr:cmpd-amounts
(a) $3000 \cdot 1.04^6 \approx 3795.96$. (b) $3000 \cdot 1.01^{24} \approx 3809.20$. (c) $3000 \cdot \left(1 + \frac{0.04}{12}\right)^{72} \approx 3812.23$.
:::

::: solution exr:cmpd-present-values
Al 3%: $15\,000 \cdot 1.03^{-10} \approx 11\,161.41$. Al 6%: $15\,000 \cdot 1.06^{-10} \approx 8375.92$. Con il tasso più alto, un capitale iniziale minore cresce fino agli stessi 15 000.
:::

::: solution exr:cmpd-effective-rates
(a) $\left(1 + \frac{0.09}{12}\right)^{12} - 1 \approx 9.381$ %. (b) $1.045^2 - 1 = 9.2025$ %. (c) $1.025^4 - 1 \approx 10.381$ %.
:::

::: solution exr:cmpd-sums
(a) $\frac{1.1^5 - 1}{0.1} = 6.1051$. (b) Con $m = \frac12$ e $n = 10$: $\frac{(1/2)^{10} - 1}{1/2 - 1} = 2 - \frac{1}{2^9} = 1.998046875$.
:::

::: solution exr:cmpd-laptop
I valori sono 1050, 735, 514.50 e 360.15 dopo da 1 a 4 anni. Dopo 5 anni il valore è circa 252.10, quindi scende per la prima volta sotto 300 dopo 5 anni.
:::

::: solution exr:cmpd-simple-compound
Interesse semplice: $5000 \cdot 1.7 = 8500$. Interesse composto: $5000 \cdot 1.07^{10} \approx 9835.76$. L'interesse sugli interessi è circa 1335.76.
:::

::: solution exr:cmpd-double-rate
$(1 + r)^8 = 2$ dà $1 + r = 2^{1/8} \approx 1.0905$, circa 9.05%. $(1 + r)^{20} = 3$ dà $1 + r = 3^{1/20} \approx 1.0565$, circa 5.65%.
:::

::: solution exr:cmpd-not-multiple
(a) Mensile: $1000 \cdot 1.01^{12} \approx 1126.83$. Giornaliero: $1000 \cdot \left(1 + \frac{0.12}{365}\right)^{365} \approx 1127.47$. (b) La proposizione confronta $n$ con $kn$ per un numero intero $k$. Ma 365 non è un multiplo di 12, quindi nessun $k$ va bene. (c) Prendi $n = 12$, $k = 2$, e poi $n = 365$, $k = 2$. I valori sono circa 1127.16 e 1127.49.
:::

::: solution exr:cmpd-three-offers
A: 7%. B: $\left(1 + \frac{0.068}{12}\right)^{12} - 1 \approx 7.016$ %. C: $\left(1 + \frac{0.0685}{365}\right)^{365} - 1 \approx 7.089$ %. Quindi C è la migliore e A la peggiore, anche se A ha il tasso nominale più alto.
:::

::: solution exr:cmpd-monthly-plan
Usa la @prop:cmpd-savings con i mesi come periodi: $D = 100$, tasso $0.005$ e $n = 60$. Allora $S = 100 \cdot \frac{1.005^{60} - 1}{0.005} \approx 6977.00$. I versamenti ammontano a 6000, quindi l'interesse è circa 977.00.
:::

::: solution exr:cmpd-car-loan
Con i mesi come periodi, $m = 1.005$ e $n = 36$: $R = \frac{15\,000 \cdot 0.005 \cdot 1.005^{36}}{1.005^{36} - 1} \approx 456.33$. Le rate ammontano a circa $36 \cdot 456.33 = 16\,427.88$, quindi l'interesse è circa 1428.
:::

::: solution exr:cmpd-real-growth
In un anno i risparmi si moltiplicano per 1.04 e i prezzi per 1.025. Quindi il valore reale si moltiplica per $\frac{1.04}{1.025} \approx 1.0146$, circa 1.46% all'anno. Dopo 10 anni: $10\,000 \cdot \left(\frac{1.04}{1.025}\right)^{10} \approx 11\,563.64$.
:::

::: solution exr:cmpd-half-value
$0.85^4 \approx 0.522$ e $0.85^5 \approx 0.444$, quindi il valore scende sotto la metà per la prima volta dopo 5 anni. Per esattamente 4 anni serve $(1 - d)^4 = \frac12$, quindi $1 - d = \left(\frac12\right)^{1/4} \approx 0.8409$ e $d \approx 15.91$ %.
:::

::: solution exr:cmpd-start-of-year
Sia $m = 1 + r$. Il deposito all'inizio dell'anno $k$ matura interessi per $n - k + 1$ anni, quindi cresce fino a $D m^{n-k+1}$. La somma è $D(m + m^2 + \dots + m^n) = D m (1 + m + \dots + m^{n-1}) = D(1 + r) \cdot \frac{(1 + r)^n - 1}{r}$ per la @prop:cmpd-sum. Ogni deposito avviene un anno prima rispetto alla @prop:cmpd-savings, quindi il totale è $1 + r$ volte più grande.
:::

::: solution exr:cmpd-two-accounts
B contiene $6000 \cdot 1.06^t$ e A contiene $10\,000 \cdot 1.03^t$. Il loro rapporto è $0.6 \cdot \left(\frac{1.06}{1.03}\right)^t$, e il fattore $\frac{1.06}{1.03} > 1$ lo fa crescere oltre ogni limite, quindi supera 1. Dopo 17 anni B contiene circa 16 156.64 e A circa 16 528.48. Dopo 18 anni B contiene circa 17 126.03 e A circa 17 024.33. Quindi B contiene più di A per la prima volta nell'anno 18.
:::

::: hint exr:cmpd-loan-present
Raccogli il fattore $\frac{R}{m}$ e usa la @prop:cmpd-sum con il fattore $\frac1m$. Poi confronta con la formula per $R$ nella @prop:cmpd-loan.
:::

::: hint exr:cmpd-forever
Scrivi $B_k = \left(L - \frac{R}{r}\right) m^k + \frac{R}{r}$. Il segno di $L - \frac{R}{r}$ determina i tre casi, e $m^k \ge 1 + kr$ per la @prop:dbl-bernoulli. Per il premio serve $\frac{5000}{0.04} = 125\,000$.
:::

::: hint exr:cmpd-ceiling
Dimostra prima che $\left(1 + \frac{r}{n}\right)\left(1 - \frac{r}{n}\right) < 1$, poi eleva alla potenza $n$. Poi usa la @prop:dbl-bernoulli: $\left(1 - \frac{r}{n}\right)^n \ge 1 - r$. Per $r = 0.12$, il limite è $\frac{1}{0.88} \approx 1.13636$.
:::
