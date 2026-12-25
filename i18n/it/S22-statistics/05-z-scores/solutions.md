---
title: Soluzioni
source: content/S22-statistics/05-z-scores/solutions.md
source_hash: "1897c93e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:zsc-scores
(a) $\frac{58 - 52}{4} = 1.5$ e $\frac{47 - 52}{4} = -1.25$. (b) $52 - 2.5 \times 4 = 42$ kg.
:::

::: answer chk:zsc-change
(a) Il cambio è $y = 100x$, quindi per la @prop:zsc-change la media è 250 cm e la deviazione standard è 40 cm. (b) Il fattore 100 è positivo, quindi il punteggio z resta 1.2.
:::

::: answer chk:zsc-percents
(a) $z = \frac{52 - 60}{5} = -1.6$, e $\Phi(-1.6) = 1 - 0.9452 = 0.0548$, circa 5.5%. (b) I punteggi z sono $-0.4$ e 1.6. L'area è $0.9452 - (1 - 0.6554) = 0.6006$, circa 60%.
:::

::: answer chk:zsc-percentiles
(a) Il 95° percentile è $500 + 1.645 \times 100 = 664.5$. Per la @prop:zsc-normal-percentile, punto 2, il 5° percentile è $500 - 164.5 = 335.5$. (b) I quartili sono $500 \pm 0.674 \times 100$, cioè 432.6 e 567.4. Lo scarto interquartile è $1.349 \times 100 = 134.9$.
:::

::: answer chk:zsc-checking
(a) $\Phi(z_1) = \frac{0.5}{8} = 0.0625$. La tabella dà $\Phi(1.5) = 0.9332$ e $\Phi(1.6) = 0.9452$, e $1 - 0.0625 = 0.9375$ è compreso tra questi valori. Quindi $z_1 \approx -1.53$ e $z_8 \approx 1.53$. (b) Per la regola di S13, $Q_1 = 2$, la mediana è 3 e $Q_3 = 6.5$. I valori normali sono $5 - 0.674 \times 4.74 = 1.8$, 5 e $5 + 0.674 \times 4.74 = 8.2$. La mediana è 2 sotto la media, e le due metà del diagramma a scatola hanno lunghezze 1 e 3.5. La lista ha una coda lunga a destra e non è vicina alla normale.
:::

## Esercizi

::: solution exr:zsc-compute
(a) $\frac{50 - 40}{5} = 2$, $\frac{32.5 - 40}{5} = -1.5$, e 40 ha punteggio z pari a 0. (b) $40 - 1.2 \times 5 = 34$ e $40 + 2.4 \times 5 = 52$.
:::

::: solution exr:zsc-five
La media è $\frac{40}{5} = 8$. I quadrati degli scarti sono 16, 4, 0, 4, 16, con somma 40, quindi $\sigma = \sqrt{8} \approx 2.83$. I punteggi z sono circa $-1.41$, $-0.71$, 0, 0.71, 1.41. Vengono a coppie $\pm z$, quindi la loro somma è 0.
:::

::: solution exr:zsc-iq-style
(a) $z = -1$: $\Phi(-1) = 1 - 0.8413 = 0.1587$, circa 15.9%. (b) $z = 2$: $1 - 0.9772 = 0.0228$, circa 2.3%. (c) $z = \pm 1$: $2 \times 0.8413 - 1 = 0.6826$, circa 68.3%.
:::

::: solution exr:zsc-rank
Il rango è $\frac{18}{25} = 72\%$, quindi Minh si trova al 72° percentile. Questo non dice nulla sui punti di Minh. Dice che il 72% della classe ha avuto meno punti.
:::

::: solution exr:zsc-backwards
(a) $\Phi(0.8) = 0.7881$ e $\Phi(0.9) = 0.8159$. Il valore 0.80 si trova a $\frac{0.0119}{0.0278} = 0.43$ del percorso, quindi $z \approx 0.84$. (b) 0.95 è compreso tra $\Phi(1.6) = 0.9452$ e $\Phi(1.7) = 0.9554$, a $\frac{0.0048}{0.0102} = 0.47$ del percorso, quindi $z \approx 1.65$. Il valore aggiuntivo della @sec:nor-areas dà 1.645. (c) Per la @prop:zsc-normal-percentile, punto 2, $z_{10} = -z_{90} \approx -1.28$.
:::

::: solution exr:zsc-inches
(a) Il cambio è $y = \frac{x}{2.54}$, quindi la media è $\frac{165}{2.54} = 64.96$ pollici e la deviazione standard è $\frac{8}{2.54} = 3.15$ pollici. (b) In centimetri, $\frac{181 - 165}{8} = 2$. In pollici, $\frac{71.26 - 64.96}{3.15} = 2$. Il fattore è positivo, quindi la @prop:zsc-change dà lo stesso punteggio z.
:::

::: solution exr:zsc-saved
(a) Il cambio è $y = -x + 30$. La media è $-20 + 30 = 10$ minuti e la deviazione standard è $|-1| \times 4 = 4$ minuti. (b) Il tempo necessario ha punteggio z pari a $\frac{26 - 20}{4} = 1.5$. Il tempo risparmiato è 4 minuti, con punteggio z pari a $\frac{4 - 10}{4} = -1.5$.
:::

::: solution exr:zsc-sprint
Nello sprint $z = \frac{12.1 - 12.9}{0.4} = -2$, due deviazioni standard sotto la media, cioè più veloce. Nel salto $z = \frac{5.9 - 5.2}{0.35} = 2$, due deviazioni standard sopra la media. Rispetto agli altri, i due risultati sono ugualmente buoni.
:::

::: solution exr:zsc-eggs
(a) $z = \frac{63 - 60}{5} = 0.6$, e $1 - \Phi(0.6) = 1 - 0.7257 = 0.2743$, circa 27%. (b) $60 + 2.326 \times 5 = 71.6$ g.
:::

::: solution exr:zsc-cutoff
La soglia è il 95° percentile, $500 + 1.645 \times 100 = 664.5$. Con punteggi interi, un candidato deve avere 665 o più.
:::

::: solution exr:zsc-squares
I punteggi z hanno media 0, quindi la loro deviazione standard è la radice quadrata di $\frac{1}{n} \sum z_i^2$. Per la @prop:zsc-mean-sd questa deviazione standard è 1. Quindi $\frac{1}{n} \sum z_i^2 = 1$ e $\sum z_i^2 = n$.
:::

::: solution exr:zsc-list-percentiles
(a) Servono almeno 9 valori $\le c$ e almeno 3 valori $\ge c$. Il nono valore è 35 e il decimo è 37. Quindi ogni $c$ da 35 a 37 è un 75° percentile, e 36 è uno di questi. (b) Sette valori sono minori di 33, quindi il rango è $\frac{7}{12} \approx 58\%$.
:::

::: solution exr:zsc-rank-check
(a) 18 punteggi sono minori di 75, quindi il suo rango è 90. Solo 41 è minore di 50, quindi il suo rango è 5. (b) I punteggi z sono 1.5 e $-1$. Le stime sono $100\,\Phi(1.5) = 93.3$ e $100\,\Phi(-1) = 15.9$. (c) La stima per 50 è peggiore. I punteggi 50, 50 e 51 sono molto vicini tra loro, quindi il rango salta da 5 a 50 a 20 a 52. In una lista di 20 valori, ogni valore cambia il rango di 5, e i valori uguali fanno saltare i ranghi.
:::

::: solution exr:zsc-quartile-test
I valori normali sono $50 - 0.674 \times 12 = 41.9$, 50 e $50 + 0.674 \times 12 = 58.1$. La lista ha 42, 50 e 58. Le coppie coincidono entro 0.1, e il diagramma a scatola è simmetrico rispetto alla mediana. Con questa verifica la lista è vicina alla normale.
:::

::: solution exr:zsc-iqr
Per una lista normale lo scarto interquartile è $1.349\sigma$ per la @prop:zsc-normal-box. Quindi $\sigma \approx \frac{27}{1.349} \approx 20$.
:::

::: solution exr:zsc-plot-points
Le aree sono $\frac{0.5}{10} = 0.05$, $\frac{4.5}{10} = 0.45$ e $\frac{9.5}{10} = 0.95$. Quindi $z_{10} = 1.645$ e $z_1 = -1.645$. Per $z_5$, l'area 0.55 è compresa tra $\Phi(0.1) = 0.5398$ e $\Phi(0.2) = 0.5793$, a circa 0.13 del percorso. Quindi $z_5 \approx -0.13$.
:::

::: hint exr:zsc-samuelson
Fissa $i$. Per la @prop:zsc-mean-sd e l'@exr:zsc-squares, gli altri $n - 1$ punteggi z hanno somma $-z_i$ e somma dei quadrati $n - z_i^2$. Per qualsiasi $m$ numeri $a_j$ con media $\bar{a}$, la disuguaglianza $\sum (a_j - \bar{a})^2 \ge 0$ dà $\left(\sum a_j\right)^2 \le m \sum a_j^2$. Usala con $m = n - 1$.
:::

::: hint exr:zsc-far-out
Le recinzioni esterne sono $Q_3 + 3 \cdot \text{IQR}$ e $Q_1 - 3 \cdot \text{IQR}$. Segui la dimostrazione della @prop:zsc-normal-box. Dovresti ottenere $\mu \pm 4.72\sigma$, con circa 2 valori su un milione all'esterno.
:::

::: hint exr:zsc-uniform-plot
I valori aumentano di 1 a ogni passo. Confronta i passi tra $z_i$ contigui al centro e alle estremità. I $z_i$ sono vicini tra loro al centro e distanti alle estremità. Che effetto ha questo sulla pendenza del grafico?
:::

::: hint exr:zsc-probable-error
(a) Usa la @prop:nor-rules, punto 4, con $\Phi(0.6745) = 0.75$. (b) Gli ottili sono il 12.5°, 25°, 50°, 75º e 87.5° percentile. Un computer dà $z_{87.5} = 1.150$. (c) Confronta $2 \times 0.6745$ con $2 \times 1.150$.
:::
