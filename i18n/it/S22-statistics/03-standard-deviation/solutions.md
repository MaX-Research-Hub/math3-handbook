---
title: Soluzioni
source: content/S22-statistics/03-standard-deviation/solutions.md
source_hash: "1943d5eb"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:sdv-rms
1. I quadrati sono 9, 16, 25 e 0, con media 12.5. La media quadratica è $\sqrt{12.5} \approx 3.54$. La media dei valori assoluti è $\frac{12}{4} = 3$.
2. Ogni quadrato è 49, quindi la media quadratica è 7.
3. La media dei quadrati è 0, quindi ogni quadrato è 0 e ogni numero della lista è 0.
:::

::: answer chk:sdv-sd
1. La media è $\frac{40}{8} = 5$. I quadrati degli scarti sono 9, 1, 1, 1, 0, 0, 4 e 16, con media $\frac{32}{8} = 4$. Quindi $\sigma = 2$.
2. La media dei quadrati è $\frac{730}{5} = 146$ e la media è 12, quindi $\sigma^2 = 146 - 144 = 2$ e $\sigma = \sqrt2 \approx 1.41$.
3. No. La varianza è la media dei quadrati degli scarti, e una media non supera il più grande dei suoi numeri. Quindi $\sigma^2$ è al massimo il più grande dei quadrati degli scarti.
:::

::: answer chk:sdv-change
1. La media è 66 e la deviazione standard resta 8.
2. Un centimetro è 10 mm, quindi la deviazione standard è 42 mm.
3. La media è 5, quindi il valore è $\frac{26}{3} + (5 - 4)^2 = \frac{29}{3}$. Direttamente: $\frac{4 + 0 + 25}{3} = \frac{29}{3}$.
:::

::: answer chk:sdv-chebyshev
1. Gli estremi 30 e 70 distano 2 deviazioni standard dalla media. Al massimo il 25% della lista si trova a 2 o più deviazioni standard di distanza, quindi almeno il 75% si trova strettamente tra 30 e 70.
2. La lista $-3$, 3 e 16 zeri. La sua media è 0, la sua varianza è $\frac{18}{18} = 1$, e $\frac{2}{18} = \frac19$ dei valori si trova a 3 deviazioni standard dalla media.
3. No. Per il @thm:sdv-chebyshev con $k = 2$, al massimo il 25% può farlo.
:::

::: answer chk:sdv-sample
1. La media è 6 e la somma dei quadrati degli scarti è 8. Quindi $\sigma = \sqrt{4} = 2$ e $s = \sqrt{8} \approx 2.83$.
2. La media è 15 e la somma dei quadrati degli scarti è 18. Quindi $\sigma = \sqrt{4.5} \approx 2.12$ e $s = \sqrt6 \approx 2.45$.
3. Per la @prop:sdv-s-sigma, $s = 5 \sqrt{100/99} \approx 5.03$.
:::

## Esercizi

::: solution exr:sdv-rms-list
Entrambe le liste hanno radice quadrata della media dei quadrati pari a 2: $\sqrt{16/4} = 2$. Le medie dei valori assoluti sono 2 e 1. La prima lista ha la media dei valori assoluti maggiore. La seconda lista ha un numero grande, e i quadrati lo pesano di più.
:::

::: solution exr:sdv-small
(a) La media è 5 e $\sigma = 0$. (b) La media è 8, i quadrati degli scarti sono 16, 4, 0, 4 e 16, e $\sigma = \sqrt8 \approx 2.83$. (c) La media è 5 e $\sigma = 5$.
:::

::: solution exr:sdv-guess
Circa 2 anni. Le età coprono circa 5 anni, quindi la distanza tipica dalla media è di qualche anno, e 0.2 anni è troppo piccolo. La deviazione standard non può superare la metà dell'intervallo, 2.5 anni, per l'@exr:sdv-range, quindi 20 anni è impossibile.
:::

::: solution exr:sdv-bonus
(a) La media è 65 e la deviazione standard è 11. (b) La media è 87 e la deviazione standard è $1.5 \cdot 11 = 16.5$. (c) La media è 42 e la deviazione standard è $|-1| \cdot 11 = 11$.
:::

::: solution exr:sdv-cheb-read
Al massimo $\frac19 \approx 11.1$% si trova a 3 o più deviazioni standard di distanza. Con $k = 1.5$, al massimo $\frac{1}{2.25} \approx 44.4$% si trova a 1.5 o più deviazioni standard di distanza, quindi almeno il 55.6% si trova entro 1.5 deviazioni standard.
:::

::: solution exr:sdv-buttons
La media è 4 e la somma dei quadrati degli scarti è 8. Quindi $\sigma = \sqrt{8/3} \approx 1.63$ e $s = \sqrt{8/2} = 2$. Il tasto per $s$ dà il numero maggiore.
:::

::: solution exr:sdv-table
La media è $\frac{0 + 8 + 10 + 6}{20} = 1.2$. La media dei quadrati è $\frac{0 + 8 + 20 + 18}{20} = 2.3$. Quindi $\sigma^2 = 2.3 - 1.44 = 0.86$ e $\sigma \approx 0.93$ bambini.
:::

::: solution exr:sdv-add-mean
La somma diventa $270 + 30 = 300$, quindi la media resta 30. La somma dei quadrati degli scarti resta $9 \cdot 16 = 144$, perché il nuovo valore ha scarto 0. Quindi $\sigma^2 = \frac{144}{10} = 14.4$ e $\sigma \approx 3.79$.
:::

::: solution exr:sdv-cheb-count
(a) Gli estremi distano 2 deviazioni standard dalla media. Al massimo $\frac14 \cdot 200 = 50$ valori si trovano all'esterno.

(b) La distanza 15 corrisponde a 1.5 deviazioni standard. Al massimo $\frac{200}{2.25} \approx 88.9$ valori, quindi al massimo 88.
:::

::: solution exr:sdv-q-min
Direttamente: $\frac{9 + 25 + 100}{3} = \frac{134}{3}$, $\frac{4 + 0 + 25}{3} = \frac{29}{3}$ e $\frac{9 + 1 + 16}{3} = \frac{26}{3}$. La media è 6 e $\sigma^2 = \frac{26}{3}$. Per la @prop:sdv-min i valori sono $\frac{26}{3} + 36 = \frac{134}{3}$, $\frac{26}{3} + 1 = \frac{29}{3}$ e $\frac{26}{3} + 0$.
:::

::: solution exr:sdv-sample-est
La media è $\frac{785}{5} = 157$ g. Gli scarti sono $-5$, 3, $-10$, 14 e $-2$, e i loro quadrati danno una somma di 334. Quindi $s = \sqrt{334/4} \approx 9.14$ g e $\sigma = \sqrt{334/5} \approx 8.17$ g. La deviazione standard campionaria $s$ stima la deviazione standard del raccolto.
:::

::: solution exr:sdv-ozone-k
Si trova a $\frac{168 - 42.1}{32.8} \approx 3.83$ deviazioni standard sopra la media. Per il @thm:sdv-chebyshev, al massimo la frazione $\frac{1}{3.83^2} \approx 0.068$ delle letture si trova così distante, cioè al massimo $0.068 \cdot 116 \approx 7.9$, quindi al massimo 7 letture. In realtà c'è solo la lettura 168.
:::

::: hint exr:sdv-two-groups
Usa la @prop:sdv-min per ogni classe, prendendo come $c$ la media di tutti i 20 voti.
:::

::: solution exr:sdv-two-groups
La media di tutti i 20 voti è 65 (@prop:dst-groups). Per ogni classe, la @prop:sdv-min dà $\frac{1}{10} \sum (x_i - 65)^2 = 25 + 5^2 = 50$. Quindi la somma per ogni classe è 500, la somma su tutti i 20 voti è 1000, e $\sigma^2 = \frac{1000}{20} = 50$. La deviazione standard è $\sqrt{50} \approx 7.07$, maggiore di 5, perché le due medie sono diverse.
:::

::: hint exr:sdv-range
Usa la @prop:sdv-min prendendo come $c$ il punto medio $\frac{a + b}{2}$.
:::

::: solution exr:sdv-range
Sia $c = \frac{a + b}{2}$. Ogni valore va da $a$ a $b$, quindi $|x_i - c| \leq \frac{b - a}{2}$. Per la @prop:sdv-min, $\sigma^2 \leq \frac1n \sum (x_i - c)^2 \leq \left(\frac{b - a}{2}\right)^2$. Basta prendere le radici quadrate. Per la lista $a$, $b$ la media è $c$ e $\sigma = \frac{b - a}{2}$.
:::

::: hint exr:sdv-sharp
Generalizza la lista $-2$, 0, 0, 0, 0, 0, 0, 2 della Sezione 4.
:::

::: solution exr:sdv-sharp
Sia $n = 2k^2 \geq 2$. Prendi i valori $-k$ e $k$ una volta ciascuno e $n - 2$ zeri. La media è 0 e $\sigma^2 = \frac{k^2 + k^2}{2k^2} = 1$. I valori a distanza almeno $k\sigma = k$ dalla media sono $-k$ e $k$. La loro frazione è $\frac{2}{2k^2} = \frac{1}{k^2}$.
:::

::: hint exr:sdv-largest
Supponiamo che ogni valore disti meno di $\sigma$ dalla media, e calcola la media dei quadrati degli scarti.
:::

::: solution exr:sdv-largest
Se $\sigma = 0$, ogni valore soddisfa $|x_i - \bar{x}| \geq 0 = \sigma$. Sia $\sigma > 0$ e supponiamo che $(x_i - \bar{x})^2 < \sigma^2$ per ogni $i$. Allora la media di questi quadrati è minore di $\sigma^2$. Ma quella media è $\sigma^2$ per definizione: contraddizione.
:::

::: hint exr:sdv-bienayme
Nella dimostrazione del @thm:sdv-chebyshev, sostituisci $k\sigma$ con $t$.
:::

::: solution exr:sdv-bienayme
(a) Sia $m$ il numero di valori che soddisfano $|x_i - \bar{x}| \geq t$. Allora $n\sigma^2 = \sum (x_i - \bar{x})^2 \geq m t^2$, quindi $\frac{m}{n} \leq \frac{\sigma^2}{t^2}$.

(b) Il limite è $\frac{192.3}{900} \approx 0.214$, quindi al massimo $0.214 \cdot 299 \approx 63.9$ attese, cioè al massimo 63. Un'attesa di quel tipo è al massimo 42.3 minuti o almeno 102.3 minuti. Solo l'attesa di 108 minuti è così, quindi ce n'è 1.

(c) Il limite usa solo la media e la deviazione standard. Deve valere anche per una lista con pochi valori molto lontani. Le attese vanno da 43 a 108 minuti, senza una coda lunga, quindi il numero effettivo è molto minore.
:::
