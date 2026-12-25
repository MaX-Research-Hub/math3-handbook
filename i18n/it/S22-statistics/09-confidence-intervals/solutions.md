---
title: Soluzioni
source: content/S22-statistics/09-confidence-intervals/solutions.md
source_hash: "52bc83f1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cfi-estimate
1. $1.96\sqrt{\frac{0.25 \cdot 0.75}{400}} \approx 1.96 \cdot 0.0217 \approx 0.042$, circa 4.2 punti percentuali.
2. Non copre la distorsione del campione: le persone in centro a mezzogiorno non sono un campione casuale di tutte le persone. Il margine copre solo l'errore casuale di un campione casuale.
3. $1.96 \cdot \frac{10}{\sqrt{100}} = 1.96$.
:::

::: answer chk:cfi-proportion
1. Il margine è $1.96\sqrt{\frac{0.6 \cdot 0.4}{500}} \approx 0.043$, quindi l'intervallo va da 0.557 a 0.643.
2. $\hat{p}$ è il centro, $\frac{0.42 + 0.48}{2} = 0.45$, e il margine è metà della lunghezza, 0.03.
3. Sì. Il campione ha $500 \cdot 0.6 = 300$ successi e 200 insuccessi, tutti e due più di 10.
:::

::: answer chk:cfi-meaning
1. Ciascuno sbaglia con probabilità 0.10, quindi circa $200 \cdot 0.10 = 20$.
2. «Ho una confidenza del 95% che $p$ è compreso tra 0.30 e 0.38.» Questo significa che il metodo fornisce un intervallo corretto nel 95% di tutti i campioni. L'intervallo è fisso, quindi contiene $p$ oppure non lo contiene.
3. $\operatorname{SE} \approx \sqrt{\frac{0.25}{400}} = 0.025$, e $2.576 \cdot 0.025 \approx 0.064$. L'intervallo va da 0.436 a 0.564.
:::

::: answer chk:cfi-difference
1. L'errore standard è $\sqrt{\frac{0.30 \cdot 0.70}{400} + \frac{0.20 \cdot 0.80}{400}} \approx 0.0304$, e il margine è $1.96 \cdot 0.0304 \approx 0.060$. L'intervallo è $0.10 \pm 0.060$, da 0.040 a 0.160.
2. No. Tutti i valori nell'intervallo sono positivi, quindi i dati mostrano che la proporzione di chi suona uno strumento è maggiore tra le ragazze.
3. Si sommano le varianze, non gli errori standard. L'errore standard è la radice quadrata della somma delle varianze, e $\sqrt{a^2 + b^2} < a + b$ per $a, b > 0$.
:::

::: answer chk:cfi-size
1. $\left(\frac{1.96}{0.04}\right)^2 = 2401$, quindi $n = 2401$.
2. $1.96 \cdot \sqrt{\frac{0.25}{2401}} = \frac{1.96}{2 \cdot 49} = 0.02$, quindi 2 punti.
3. $0.3 \cdot 0.7 = 0.21 < 0.25$.
:::

::: answer chk:cfi-mean
1. $\operatorname{SE} = \frac{5}{10} = 0.5$, e l'intervallo è $40 \pm 0.98$, da 39.02 a 40.98.
2. Con 4 gradi di libertà, $t^{*} = 2.776$. Il margine è $2.776 \cdot \frac{2}{\sqrt5} \approx 2.48$, quindi l'intervallo va da 9.52 a 14.48.
3. In un campione piccolo $s$ può essere molto minore di $\sigma$. La curva $t$ ha code più spesse per tenere conto di questo, quindi la sua area centrale $C$ richiede estremi più lontani.
:::

## Esercizi

::: solution exr:cfi-margin
L'errore standard stimato è $\sqrt{\frac{0.3 \cdot 0.7}{200}} \approx 0.032$. Il margine è $1.96 \cdot 0.032 \approx 0.064$. L'intervallo va da 0.236 a 0.364.
:::

::: solution exr:cfi-read
L'intervallo va da 0.37 a 0.45, e $\hat{p} = 0.41$.
:::

::: solution exr:cfi-levels
$\operatorname{SE} = \sqrt{\frac{0.64 \cdot 0.36}{900}} = \frac{0.48}{30} = 0.016$. Al 90%: $1.645 \cdot 0.016 \approx 0.026$. Al 99%: $2.576 \cdot 0.016 \approx 0.041$.
:::

::: solution exr:cfi-mean-large
$\operatorname{SE} = \frac{15}{15} = 1$ g, quindi l'intervallo è $1003 \pm 1.96$, da 1001.04 a 1004.96 g.
:::

::: solution exr:cfi-size-4
$\left(\frac{1.96}{0.08}\right)^2 = 600.25$, quindi $n = 601$.
:::

::: solution exr:cfi-t-small
Con 9 gradi di libertà, $t^{*} = 2.262$. Il margine è $2.262 \cdot \frac{3}{\sqrt{10}} \approx 2.15$, quindi l'intervallo va da 17.85 a 22.15.
:::

::: solution exr:cfi-true-false
(a) Errato. L'intervallo riguarda la proporzione di tutti gli elettori, e una volta calcolato non c'è più niente di casuale. (b) Corretto. (c) Errato. Il prossimo sondaggio varia attorno a $p$, non attorno a questo intervallo. (d) Errato. L'intervallo contiene valori superiori a 0.5, come 0.51, quindi non lo dimostra.
:::

::: solution exr:cfi-90-size
$\left(\frac{1.645}{0.06}\right)^2 \approx 751.7$, quindi $n = 752$. Sono 316 persone in meno rispetto al 95%.
:::

::: solution exr:cfi-halve
Per dimezzare il margine serve un campione quattro volte più grande: 2400 persone per 2 punti, e 9600 persone per 1 punto.
:::

::: solution exr:cfi-small-t
Con 19 gradi di libertà, $t^{*} = 2.093$, e il margine è $2.093 \cdot \frac{6}{\sqrt{20}} \approx 2.81$: da 49.19 a 54.81 minuti. Con $z^{*}$ il margine è circa 2.63. Riporta l'intervallo $t$: con 20 corridori, $s$ non è un valore affidabile di $\sigma$, e l'intervallo con $z^{*}$ promette troppo.
:::

::: solution exr:cfi-mean-size
$\sqrt{n} \ge \frac{1.96 \cdot 12}{2} = 11.76$, quindi $n \ge 138.3$, e lo studio deve misurare 139 adulti.
:::

::: solution exr:cfi-count-misses
I campioni sono indipendenti, quindi la probabilità è $0.95^{20} \approx 0.358$. In circa il 64% delle classi così almeno un intervallo sbaglia.
:::

::: solution exr:cfi-bias
I lettori che votano si sono scelti da soli, quindi non sono un campione casuale di nessuna popolazione. Il margine d'errore misura solo l'errore casuale di un campione casuale. La distorsione di un campione auto-selezionato può essere molto superiore a 0.8 punti, e nessuna formula la misura.
:::

::: solution exr:cfi-unbiased-small
Qui $\mu = 3$ e $\sigma^2 = \frac{4 + 0 + 4}{3} = \frac83$. Per un campione $(a, b)$ di dimensione 2, $s^2 = \frac{(a - b)^2}{2}$. I campioni $(1, 1)$, $(3, 3)$, $(5, 5)$ danno 0. I quattro campioni in cui $a$ e $b$ differiscono di 2 danno 2. I due campioni $(1, 5)$ e $(5, 1)$ danno 8. La media è $\frac{4 \cdot 2 + 2 \cdot 8}{9} = \frac{24}{9} = \frac83$.
:::

::: solution exr:cfi-spreadsheet-99
Solo la cella CX1 cambia: scrivi 2.576 al posto di 1.96. Circa il 99% degli intervalli dovrebbe contenere 0.4, un po' meno perché il margine usa $\hat{p}$.
:::

::: solution exr:cfi-diff-hospital
Le proporzioni sono $\hat{p}_A = \frac{30}{200} = 0.15$ e $\hat{p}_B = \frac{33}{300} = 0.11$. L'errore standard della differenza è $\sqrt{\frac{0.15 \cdot 0.85}{200} + \frac{0.11 \cdot 0.89}{300}} \approx 0.0310$, e il margine è $1.96 \cdot 0.0310 \approx 0.061$. L'intervallo è $0.04 \pm 0.061$, da $-0.021$ a 0.101. Contiene 0, quindi i dati non mostrano una differenza.
:::

::: hint exr:cfi-divisor-n
$v = \frac{n - 1}{n}s^2$, quindi $E(v) = \frac{n - 1}{n}\sigma^2$ e la distorsione è $-\frac{\sigma^2}{n}$. Tende a 0 al crescere di $n$.
:::

::: hint exr:cfi-quarter-check
$(2p - 1)^2 = 4p^2 - 4p + 1 = 1 - 4p(1 - p)$. Quindi $\sqrt{\hat{p}(1 - \hat{p})} \le \frac12$, e $1.96 \cdot \frac12 = 0.98$.
:::

::: hint exr:cfi-length
L'intervallo va da $\hat{p} - m$ a $\hat{p} + m$, quindi la sua lunghezza è $2m$. Poi usa $\sqrt{4n} = 2\sqrt{n}$.
:::

::: hint exr:cfi-both
La probabilità è $0.95 \cdot 0.95 = 0.9025$. Per una probabilità di 0.95, ciascun livello $C$ deve soddisfare $C^2 = 0.95$, quindi $C = \sqrt{0.95} \approx 0.975$.
:::

::: hint exr:cfi-zero
$\hat{p}(1 - \hat{p}) = 0$, quindi il margine è 0 e l'intervallo è il singolo punto 0. Dice che $p = 0$ con un livello di confidenza del 95% dopo sole 20 estrazioni. La regola dei 10 successi e 10 insuccessi non è soddisfatta qui: il campione non ha successi.
:::

::: hint exr:cfi-overlap
Sia $d = |\hat{p}_1 - \hat{p}_2|$. Gli intervalli non si sovrappongono quando $d > m_1 + m_2$. Il margine della differenza è $\sqrt{m_1^2 + m_2^2}$. Eleva al quadrato entrambi i membri per dimostrare che $\sqrt{m_1^2 + m_2^2} \le m_1 + m_2$.
:::
