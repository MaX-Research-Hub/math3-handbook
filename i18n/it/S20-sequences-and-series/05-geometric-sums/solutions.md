---
title: Soluzioni
source: content/S20-sequences-and-series/05-geometric-sums/solutions.md
source_hash: "bed062e1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:gsm-formula
1. L'ultimo termine è $2 \cdot 5^7$, quindi ci sono 8 termini e la somma è $2 \cdot \frac{5^8 - 1}{4} = 195\,312$.
2. $4 \cdot \frac{3^n - 1}{2} = 4372$ dà $3^n = 2187 = 3^7$, quindi $n = 7$.
3. $S_n = 2\left(2^n - 1\right)$, quindi per la @prop:gsm-sums-rule con $c = 2$ e $r = 2$ si ha $a_1 = 2$ e la ragione è 2.
:::

::: answer chk:gsm-factor
1. $x^4 - 1 = (x - 1)\left(x^3 + x^2 + x + 1\right)$. Inoltre $x^3 + x^2 + x + 1 = x^2(x + 1) + (x + 1)$, quindi $x^4 - 1 = (x - 1)(x + 1)\left(x^2 + 1\right)$.
2. $15 = 3 \cdot 5$, quindi per la @prop:gsm-not-prime sia $2^3 - 1 = 7$ sia $2^5 - 1 = 31$ dividono $2^{15} - 1 = 32\,767$.
3. $a = 2$, $r = -3$, $n = 6$: $2 \cdot \frac{1 - (-3)^6}{1 + 3} = \frac{2(1 - 729)}{4} = -364$.
4. Otto termini con $a = 3^5$ e $r = 3$: $243 \cdot \frac{3^8 - 1}{2} = 243 \cdot 3280 = 797\,040$.
:::

::: answer chk:gsm-savings
1. $n = 20$ trimestri: $250 \cdot \frac{1.01^{20} - 1}{0.01} \approx 5504.75$.
2. $P = \frac{30\,000 \cdot 0.04}{1.04^{10} - 1} \approx 2498.73$.
3. Per $g = i$ il rapporto $q$ vale 1 e il @thm:gsm-sum non contiene una frazione. Ciascuno degli $n$ termini è $D(1 + i)^{n-1}$, quindi il piano vale $nD(1 + i)^{n-1}$.
:::

::: answer chk:gsm-loans
1. $5000 \cdot 1.03^{-4} \approx 4442.44$.
2. $300 \cdot \frac{1 - 1.005^{-60}}{0.005} \approx 15\,517.67$.
3. $P = \frac{9000 \cdot 0.01}{1 - 1.01^{-24}} \approx 423.66$. Prima riga: interessi 90.00, rimborsato 333.66, debito dopo 8666.34.
4. $3547.93 \cdot 1.06^4 \approx 4479.18$, in accordo con la tabella entro gli arrotondamenti.
:::

::: answer chk:gsm-how-long
1. $n = -\frac{\log(1 - \frac{50}{150})}{\log 1.01} \approx 40.7$, quindi 41 rate.
2. L'interesse di un mese è 160, più della rata. Per la @prop:gsm-how-many il debito non scende mai, e cresce.
3. L'offerta B vale $3600 \cdot \frac{1 - 1.04^{-3}}{0.04} \approx 9990.33$ adesso, quindi l'offerta B è un po' più cara.
:::

## Esercizi

::: solution exr:gsm-sums
(a) Otto termini: $5 \cdot \frac{3^8 - 1}{2} = 16\,400$. (b) Sette termini: $\frac{1 - 3^{-7}}{1 - \frac13} = \frac{3}{2} \cdot \frac{2186}{2187} = \frac{1093}{729}$. (c) $1024 = 2 \cdot 2^9$, quindi ci sono 10 termini con $r = -2$: $2 \cdot \frac{1 - (-2)^{10}}{3} = -682$.
:::

::: solution exr:gsm-count-terms
(a) $2916 = 4 \cdot 3^6$, quindi 7 termini e la somma è $4 \cdot \frac{3^7 - 1}{2} = 4372$. (b) $31.25 = 1000 \cdot \left(\frac12\right)^5$, quindi 6 termini e la somma è $2000\left(1 - \frac{1}{64}\right) = 1968.75$.
:::

::: solution exr:gsm-st-ives
$7 + 49 + 343 + 2401 = 7 \cdot \frac{7^4 - 1}{6} = 2800$. È $2801 - 1$: il numero 2801 del papiro è la stessa somma con un termine 1 all'inizio. Se si conta anche l'uomo, il totale è 2801.
:::

::: solution exr:gsm-annuity-values
(a) $150 \cdot \frac{1.0035^{180} - 1}{0.0035} \approx 37\,523.42$. (b) $1.0035 \cdot 37\,523.42 \approx 37\,654.75$. In tutto Lan versa $180 \cdot 150 = 27\,000$, quindi 10 523.42 di (a) sono interessi.
:::

::: solution exr:gsm-present-values
$2000 \cdot \frac{1 - 1.04^{-8}}{0.04} \approx 13\,465.49$. L'ultima rata da sola vale $2000 \cdot 1.04^{-8} \approx 1461.38$ adesso.
:::

::: solution exr:gsm-loan-payment
$P = \frac{15\,000 \cdot 0.006}{1 - 1.006^{-48}} \approx 360.59$. In tutto le rate sono $48 \cdot 360.59 = 17\,308.32$, quindi gli interessi sono circa 2308.32.
:::

::: solution exr:gsm-table
$P = \frac{6000 \cdot 0.08}{1 - 1.08^{-3}} \approx 2328.20$. Anno 1: interessi 480.00, rimborsato 1848.20, debito 4151.80. Anno 2: interessi 332.14, rimborsato 1996.06, debito 2155.74. Anno 3: interessi 172.46, rimborsato 2155.74, debito 0.00. Le quote rimborsate si moltiplicano ogni anno per 1.08.
:::

::: solution exr:gsm-factor-numbers
(a) $12 = 2 \cdot 6 = 3 \cdot 4 = 4 \cdot 3 = 6 \cdot 2$. Per la @prop:gsm-not-prime, $2^2 - 1 = 3$, $2^3 - 1 = 7$, $2^4 - 1 = 15$ e $2^6 - 1 = 63$ dividono $2^{12} - 1$. (b) $2^{12} - 1 = 4095 = 63 \cdot 65 = 3^2 \cdot 5 \cdot 7 \cdot 13$.
:::

::: solution exr:gsm-find-ratio
$3\left(1 + r + r^2\right) = 39$ dà $r^2 + r - 12 = 0$, quindi $(r - 3)(r + 4) = 0$. Per $r = 3$: $3 + 9 + 27$. Per $r = -4$: $3 - 12 + 48$.
:::

::: solution exr:gsm-from-sums
$S_n = 1 \cdot \left(4^n - 1\right)$, quindi per la @prop:gsm-sums-rule con $c = 1$ e $r = 4$ si ha $a_1 = 3$ e la ragione è 4. Allora $a_6 = 3 \cdot 4^5 = 3072$. Verifica: $S_2 - S_1 = 15 - 3 = 12 = 3 \cdot 4$.
:::

::: solution exr:gsm-divides
Per la @prop:gsm-difference, $x - y$ divide $x^n - y^n$. (a) $7 - 1 = 6$. (b) $11 - 4 = 7$. (c) Per $n$ dispari, $5^n + 1 = 5^n - (-1)^n$, e $5 - (-1) = 6$ lo divide.
:::

::: solution exr:gsm-pension
(a) Il valore attuale della pensione: $1500 \cdot \frac{1 - 1.003^{-240}}{0.003} \approx 256\,361.41$. (b) $P \cdot \frac{1.004^{420} - 1}{0.004} = 256\,361.41$ dà $P \approx 235.86$ al mese.
:::

::: solution exr:gsm-how-long-loan
L'interesse del primo mese è 60. Con 400: $n = -\frac{\log 0.85}{\log 1.005} \approx 32.6$, quindi 33 rate. Con 250: $n = -\frac{\log 0.76}{\log 1.005} \approx 55.0$, quindi 56 rate. All'inizio solo la parte eccedente gli interessi rimborsa il debito: 340 contro 190, quasi il doppio.
:::

::: solution exr:gsm-phone
Le rate valgono $40 \cdot \frac{1 - 1.01^{-24}}{0.01} \approx 849.74$ adesso, meno di 900, quindi conviene pagare a rate. Il totale delle rate è 960, ma questo conto trascura gli interessi che il denaro matura fino alla scadenza di ciascuna rata.
:::

::: hint exr:gsm-perfect
I divisori di $N = 2^{n-1}p$ sono $2^k$ e $2^k p$ per $k = 0, 1, \dots, n - 1$. Sommali tutti con il @thm:gsm-sum e dimostra che il totale è $2N$.
:::

::: hint exr:gsm-weighted-sum
Calcola $T - xT$. Il risultato è una serie geometrica a cui manca un termine. La risposta è $T = \frac{1 - (n + 1)x^n + nx^{n+1}}{(1 - x)^2}$.
:::

::: hint exr:gsm-bound
Ogni rata in più aggiunge un valore attuale positivo. Nel @thm:gsm-present il numero $(1 + i)^{-n}$ è positivo. Un capitale di $\frac{P}{i}$ paga gli interessi $P$ a ogni periodo e non si riduce mai.
:::
