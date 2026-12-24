---
title: Soluzioni
source: content/S18-exponentials-and-logarithms/11-log-scales/solutions.md
source_hash: "404a2bc8"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lsc-orders
1. $\log 2500 \approx 3.40$, quindi 3. $\log 0.004 \approx -2.40$, quindi $-2$. $\log(8 \cdot 10^{-5}) \approx -4.10$, quindi $-4$.
2. $5 \log 100 = 10$ cm, e $5 \log 10 = 5$ cm.
3. $\sqrt{4 \cdot 400} = 40$ e $\sqrt{2 \cdot 50} = 10$.
4. Sì, perché $2.5 < \sqrt{10} \approx 3.16$.
:::

::: answer chk:lsc-decibels
1. 30 dB, $10 \log 50 \approx 17$ dB e $-30$ dB.
2. $10^{-12} \cdot 10^{4.5} \approx 3.2 \cdot 10^{-8}\ \mathrm{W/m^2}$.
3. $55 - 10 \log 3 \approx 50$ dB.
4. L'intensità si divide per 16, quindi il livello è $90 - 10 \log 16 \approx 78$ dB.
:::

::: answer chk:lsc-ph
1. 4, e $-\log(3 \cdot 10^{-9}) \approx 8.5$.
2. $10^{-6.5} \approx 3.2 \cdot 10^{-7}$ mol/L.
3. L'aceto ne ha una concentrazione $10^{6.6 - 2.4} = 10^{4.2} \approx 16\,000$ volte più grande.
4. $\mathrm{pH} = 14 - 3 = 11$, quindi è basico.
:::

::: answer chk:lsc-earthquakes
1. $\log \frac{25}{0.001} = \log 25\,000 \approx 4.4$.
2. Il rapporto tra le ampiezze è $10^2 = 100$, e il rapporto tra le energie è $10^3 = 1000$.
3. Circa 32, poiché $10^{1.5} \approx 31.6$.
4. Di $\frac{1}{1.5} = \frac23 \approx 0.67$.
:::

::: answer chk:lsc-stars-music
1. Vega, per un fattore $10^{0.4 \cdot 5} = 100$.
2. Venere è più luminosa per un fattore $10^{0.4 \cdot 3.1} \approx 17$.
3. $12 \log_2 1.5 \approx 7.02$, circa 7 semitoni.
4. $440 \cdot 2^{3/12} \approx 523$ Hz.
:::

## Esercizi

::: solution exr:lsc-orders
I logaritmi sono circa 2.65, $-1.15$, 5.51, 23.78 e $\log 86\,400 \approx 4.94$. Quindi gli ordini sono 3, $-1$, 6, 24 e 5. Gli esponenti nella notazione scientifica sono 2, $-2$, 5, 23 e 4. Differiscono in tutti e cinque i casi, perché i primi fattori 4.5, 7, 3.2, 6 e 8.64 sono tutti maggiori di 3.16.
:::

::: solution exr:lsc-place
A $10 \log x$ cm: 3.01 cm, 13.01 cm, 26.99 cm e $-5.23$ cm. La distanza da 2 a 500 è $10 \log 250 \approx 23.98$ cm.
:::

::: solution exr:lsc-db-ratios
30 dB, circa 7.0 dB, $-20$ dB e circa $-6.0$ dB. Inoltre, $10^{1.3} \approx 20$, $10^{2.7} \approx 500$ e $10^{-2} = 0.01$.
:::

::: solution exr:lsc-levels
$10^{-12} \cdot 10^{7.5} \approx 3.2 \cdot 10^{-5}\ \mathrm{W/m^2}$. Inoltre, $10 \log(3 \cdot 10^7) \approx 74.8$ dB.
:::

::: solution exr:lsc-ph-values
I valori di pH sono 3, circa 3.7 e circa 8.2. Inoltre, $10^{-4.5} \approx 3.2 \cdot 10^{-5}$ mol/L e $10^{-9}$ mol/L.
:::

::: solution exr:lsc-tomato
Il succo di pomodoro, per un fattore $10^{6.6 - 4.2} = 10^{2.4} \approx 250$.
:::

::: solution exr:lsc-quakes
La differenza è 1.5. Il rapporto tra le ampiezze è $10^{1.5} \approx 32$, e il rapporto tra le energie è $10^{2.25} \approx 180$.
:::

::: solution exr:lsc-star-ratios
$10^{0.4 \cdot 5} = 100$. Venere è più luminosa di Sirio per un fattore $10^{0.4 \cdot 3.1} \approx 17$.
:::

::: solution exr:lsc-choir
10 cantanti aggiungono 10 dB, e 100 cantanti aggiungono 20 dB. Un coro di 50 dà $70 + 10 \log 50 \approx 87$ dB. L'intensità è 50 volte più grande, ma l'orecchio giudica il rapporto, e il livello cresce solo di 17 dB.
:::

::: solution exr:lsc-distance
A 20 m la distanza è 10 volte più grande, quindi il livello è $100 - 20 = 80$ dB. A 8 m il fattore è 4, quindi $100 - 10 \log 16 \approx 88$ dB. Il livello è 80 dB a 20 m.
:::

::: solution exr:lsc-safe
Ogni 3 dB dimezza il tempo, e $L - 85$ dB corrisponde a $\frac{L - 85}{3}$ passi di questo tipo. A 100 dB, $t = 8 \cdot 2^{-5} = 0.25$ h, cioè 15 minuti. A 94 dB, $t = 8 \cdot 2^{-3} = 1$ h. Per 2 minuti, risolvi l'[[exponential-equation|equazione esponenziale]] $\frac{1}{30} = 8 \cdot 2^{-(L - 85)/3}$: $L = 85 + 3 \log_2 240 \approx 108.7$ dB.
:::

::: solution exr:lsc-dilute
Per alzare il pH di 1, il volume deve essere 10 volte più grande: aggiungi 9 litri. Per alzarlo di 2, il volume deve essere 100 litri: aggiungi 99 litri.
:::

::: solution exr:lsc-mix
I 2 litri contengono $0.001 + 0.00001 = 0.00101$ mol, quindi $[\mathrm{H}^+] = 0.000505$ mol/L e $\mathrm{pH} \approx 3.3$.
:::

::: solution exr:lsc-energy
1. Da $\log E = 1.5M + 4.8$, la magnitudo cresce di $\frac{\log 2}{1.5} \approx 0.2$, e di $\frac{3}{1.5} = 2$.
2. $10^{1.5 \cdot 2} = 1000$ terremoti.
:::

::: solution exr:lsc-cents
$1200 \log_2 1.25 \approx 386$ cent, circa 14 cent in meno dei 400 cent di 4 semitoni. Da 440 Hz a 1000 Hz ci sono $12 \log_2 \frac{1000}{440} \approx 14.2$ semitoni.
:::

::: solution exr:lsc-mean
Suggerimento: sviluppa $(\sqrt{a} - \sqrt{b})^2 \ge 0$. Il punto medio su una scala logaritmica non si trova mai a destra del punto medio su una retta ordinaria.
:::

::: solution exr:lsc-quake-law
Suggerimento: per il punto 1, scendi di un passo da 1500. Per il punto 2, moltiplica il fattore $\frac{1}{10}$, che riguarda il numero dei terremoti, per il fattore $10^{1.5}$, che riguarda l'energia di ciascuno. Vince la classe più alta.
:::

::: solution exr:lsc-weak-acid
Suggerimento: l'acqua fornisce $10^{-7}$ mol/L di ioni idrogeno, dieci volte la quantità dell'acido. La formula dà $[\mathrm{H}^+] \approx 1.05 \cdot 10^{-7}$ mol/L.
:::
