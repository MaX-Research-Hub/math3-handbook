---
title: Soluzioni
source: content/S18-exponentials-and-logarithms/10-half-lives/solutions.md
source_hash: "8deba7ff"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hlf-doubling-time
1. $T = \frac{\log 2}{\log 1.08} \approx 9.01$ anni.
2. Il fattore è 1.3 in 6 anni, quindi $T = \frac{6 \log 2}{\log 1.3} \approx 15.9$ anni.
3. $2^{12/3} = 16$, e $2^{1/3} \approx 1.26$.
4. $8 = 2^3$, quindi tre raddoppi: $Q(t + 3T) = 2^3 Q(t)$.
:::

::: answer chk:hlf-half-life
1. $H = \frac{\log 2}{\log \frac{1}{0.9}} \approx 6.58$ ore.
2. $80 \left(\frac12\right)^{40/8.02} \approx 2.5$ mg.
3. Un giorno sono 6 tempi di dimezzamento: $\frac{1}{64}$.
4. $2 - \frac{1}{2^{n-1}} > 1.99$ quando $2^{n-1} > 100$, quindi da $n = 8$.
:::

::: answer chk:hlf-rule-of-70
1. Regola: 35, 10 e 5 anni. Esatto: 35.0, 10.24 e 5.29 anni.
2. Circa $\frac{70}{1.2} \approx 58$ anni.
3. Regola: 7%. Esatto: $2^{0.1} - 1 \approx 7.18$ %.
4. $1.98 < T < 2.67$. Il valore esatto è 2.31.
:::

::: answer chk:hlf-dating
1. $\frac14 = \left(\frac12\right)^2$, due tempi di dimezzamento: 11 460 anni.
2. $5730 \log_2 1.25 \approx 1840$ anni.
3. $\left(\frac12\right)^{1000/5730} \approx 0.886$.
4. $5730 \log_2 \frac{0.62}{0.60} \approx 270$ anni.
:::

::: answer chk:hlf-semi-log
1. $\log 3 \approx 0.477$ e $\log 30 \approx 1.477$ passi.
2. Il fattore 16 in 5 unità corrisponde a 4 raddoppi, quindi $T = 1.25$ e $Q(t) = 40 \cdot 2^{t/1.25}$.
3. $Q(t) = 1000 \cdot 10^{-0.15t} \approx 1000 \cdot 0.708^t$, e $H = \frac{0.301}{0.15} \approx 2.0$.
4. Per $t$ piccolo il grafico è quasi piatto vicino a $\log 101$, e per $t$ grande si avvicina alla retta $t \log 2$.
:::

## Esercizi

::: solution exr:hlf-compute
1. 3.80 ore. 2. 10.24 ore. 3. 0.63 ore. 4. Tempo di dimezzamento 13.5 ore. 5. Tempo di dimezzamento 3 ore. 6. Tempo di dimezzamento $\frac{\ln 2}{0.1} \approx 6.93$ ore.
:::

::: solution exr:hlf-table
640, 320, 160, 80, 40 e 20 g. La massa è minore di 1 g quando $640 \left(\frac12\right)^{t/3} < 1$, cioè $t > 3 \log_2 640 \approx 28.0$ giorni.
:::

::: solution exr:hlf-forms
$T = \frac{\log 2}{\log 1.26} \approx 3.00$, quindi $Q(t) \approx 5 \cdot 2^{t/3}$. $H = \frac{\log 2}{\log 1.25} \approx 3.11$, quindi $R(t) \approx 80 \left(\frac12\right)^{t/3.11}$.
:::

::: solution exr:hlf-mental
Regola: 70, 20, 10 e 2 anni. Esatto: 69.66, 20.15, 10.24 e 2.31 anni. Al 35% l'errore è del 13%.
:::

::: solution exr:hlf-carbon-quick
5730, 17 190 e 22 920 anni. 11 460 anni sono due tempi di dimezzamento, quindi resta $\frac14$.
:::

::: solution exr:hlf-caffeine
1. $5 \log_2 100 \approx 33.2$ ore dopo le 8:00, cioè circa alle 17:13 del giorno seguente.
2. Alle 23:00 la prima tazza contiene $100 \left(\frac12\right)^3 = 12.5$ mg e la seconda $100 \left(\frac12\right)^2 = 25$ mg. In totale 37.5 mg.
:::

::: solution exr:hlf-two-doses
In 3 ore il fattore è $\frac{45}{120} = 0.375$, quindi $H = \frac{3 \log 2}{\log \frac{1}{0.375}} \approx 2.12$ ore. Il fattore orario è $b = 0.375^{1/3} \approx 0.721$, e la dose era $\frac{120}{b} \approx 166$ mg.
:::

::: solution exr:hlf-factor-k
Per la @prop:hlf-base-two, $Q(t + s) = Q(t) \, 2^{s/T}$. Questo è $k \, Q(t)$ esattamente quando $2^{s/T} = k$, cioè $s = T \log_2 k$. Al 6%, $T \approx 11.90$ e $T \log_2 3 \approx 18.9$ anni.
:::

::: solution exr:hlf-transistors
Il fattore è $\frac{5.7 \cdot 10^{10}}{2300} \approx 2.48 \cdot 10^7$. Il suo logaritmo in base 2 è circa 24.6, quindi in 50 anni ci sono stati 24.6 raddoppi, e $T \approx 2.0$ anni.
:::

::: solution exr:hlf-any-interval
Per induzione: $A_1 = D$, e $A_{n+1} = q A_n + D = D(1 + q + \cdots + q^n)$. Moltiplica la somma $S = 1 + q + \cdots + q^{n-1}$ per $1 - q$: i termini si annullano a coppie, e $(1 - q) S = 1 - q^n$. Poiché $q^n > 0$, $A_n < \frac{D}{1 - q}$. Qui $q = 2^{-4/3} \approx 0.397$, e il livello è di circa 166 mg.
:::

::: solution exr:hlf-continuous
$e^{0.02T} = 2$ dà $T = \frac{\ln 2}{0.02} \approx 34.66$ anni. La regola del 70 dà 35 anni, e la regola del 69.3 è esatta.
:::

::: solution exr:hlf-cloth
$5730 \log_2 \frac{1}{0.92} \approx 690$ anni. Con $0.92 \cdot 1.01$ e $\frac{0.92}{1.01}$, le età sono di circa 610 e 770 anni.
:::

::: solution exr:hlf-fit
I logaritmi sono 3.08, 3.28, 3.49, 3.68, 3.90 e 4.10, quasi allineati. Una retta di tendenza per $(0, 3.08)$ e $(5, 4.10)$ ha pendenza $0.204$. Quindi $b \approx 10^{0.204} \approx 1.60$, $N(t) \approx 1200 \cdot 1.60^t$, e $T \approx \frac{0.301}{0.204} \approx 1.48$ ore.
:::

::: solution exr:hlf-half-from-slope
Da 800 a 50 il fattore è $\frac{1}{16}$, quattro dimezzamenti in 12 unità, quindi $H = 3$. Allora $Q(t) = a \left(\frac12\right)^{t/3}$ con $a = 800 \cdot 2^{2/3} \approx 1270$.
:::

::: hint exr:hlf-seventy-two
Con $L = \frac{100 \ln 2}{p}$, dimostra che $L < \frac{72}{p} < L + \ln 2$ quando $\frac{72 - 69.31}{p} < 0.693$. Per la seconda domanda, confronta $\frac{69.3}{p} + 0.35$ con $L$ e con $L + \ln 2$. Si trova tra i due per ogni $p > 0.05$.
:::

::: hint exr:hlf-uranium
Tornare indietro di $t$ milioni di anni moltiplica ogni quantità per $2^{t/H}$. Quindi il rapporto viene moltiplicato per $2^{t/704 - t/4470}$. Risolvi $2^{t/704 - t/4470} = \frac{3}{0.72}$. La risposta è circa 1700 milioni di anni fa.
:::

::: hint exr:hlf-not-converse
Se $n \le t < n + 1$, allora $n + 1 \le t + 1 < n + 2$. Un modello esponenziale è crescente, ma $Q$ è costante in ogni ora. Il teorema afferma che un modello ha un tempo di raddoppio, non che una funzione con un tempo di raddoppio sia un modello.
:::
