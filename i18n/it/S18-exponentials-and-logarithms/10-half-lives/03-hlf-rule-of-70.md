---
title: La regola del 70
source: content/S18-exponentials-and-logarithms/10-half-lives/03-hlf-rule-of-70.md
source_hash: "0685172f"
translator: agent
reviewed_by: ""
---

Chi lavora con il denaro stima il tempo di raddoppio senza calcolatrice: divide 70 per il tasso in percentuale. Al 5% all'anno, $\frac{70}{5} = 14$ anni, e il valore esatto è 14.21 anni. Vediamo perché la regola funziona e quanto può essere grande l'errore.

## Da dove viene il 70

Supponiamo che una quantità cresca del $p$ % in ogni periodo, così che il suo fattore di crescita sia $b = 1 + r$ con $r = \frac{p}{100}$. Per il @thm:hlf-doubling, il suo tempo di raddoppio in periodi è
$$ T = \frac{\ln 2}{\ln(1 + r)}, $$
con il [[natural-log|logaritmo naturale]] $\ln$. Due fatti rendono questa espressione vicina a $\frac{70}{p}$. Primo, $\ln 2 \approx 0.693$. Secondo, $\ln(1 + r) \approx r$ quando $r$ è piccolo. Allora $T \approx \frac{0.693}{r} = \frac{69.3}{p}$, e 70 è un numero tondo vicino a 69.3. Per il secondo fatto serve una disuguaglianza su $e^x$.

::: remark rem:hlf-tangent (Il grafico di e alla x sopra la sua tangente)
Per ogni numero reale $x \ne 0$, $e^x > 1 + x$. Il Capitolo 6 lo ha dimostrato per $x = \pm\frac1k$ con $k$ numero intero (@prop:enum-above). N1, *Analisi*, lo dimostra per ogni $x$, e qui lo diamo per noto.
:::

::: proposition prop:hlf-ln-bounds (Stime per il logaritmo di 1 + r)
Sia $r > -1$ con $r \ne 0$. Allora
$$ \frac{r}{1 + r} < \ln(1 + r) < r. $$
:::

::: proof
Poniamo $x = \ln(1 + r)$, così che $e^x = 1 + r$. Poiché $r \ne 0$, $1 + r \ne 1$, e quindi $x \ne 0$. Per il @rem:hlf-tangent, $e^x > 1 + x$, cioè $1 + r > 1 + \ln(1 + r)$. Quindi $\ln(1 + r) < r$. Poi usiamo il @rem:hlf-tangent con $-x$: $e^{-x} > 1 - x$. Qui $e^{-x} = \frac{1}{1 + r}$, quindi $\frac{1}{1 + r} > 1 - \ln(1 + r)$, e
$$ \ln(1 + r) > 1 - \frac{1}{1 + r} = \frac{r}{1 + r}. $$
:::

La @fig:hlf-ln-bounds mostra i tre grafici.

::: figure fig:hlf-ln-bounds {fig=s18-hlf-ln-bounds width=0.65}
Il grafico di $y = \ln(1 + r)$ (tratto pieno) tra la retta $y = r$ sopra e la curva $y = \frac{r}{1 + r}$ sotto. Tutti e tre passano per $(0, 0)$ con pendenza 1.
:::

## La regola e il suo errore

::: theorem thm:hlf-seventy-bounds (Stime per il tempo di raddoppio)
Una quantità cresce del $p$ % in ogni periodo, con $p > 0$. Il suo tempo di raddoppio $T$, in periodi, soddisfa
$$ \frac{100 \ln 2}{p} < T < \frac{100 \ln 2}{p} + \ln 2. $$
:::

::: proof
Poniamo $r = \frac{p}{100} > 0$. Per la @prop:hlf-ln-bounds, $\frac{r}{1 + r} < \ln(1 + r) < r$, e tutti e tre i numeri sono positivi. I reciproci di numeri positivi seguono l'ordine opposto:
$$ \frac1r < \frac{1}{\ln(1 + r)} < \frac{1 + r}{r} = \frac1r + 1. $$
Moltiplichiamo per $\ln 2 > 0$. Il termine centrale diventa $T$, e $\frac{\ln 2}{r} = \frac{100 \ln 2}{p}$.
:::

::: definition def:hlf-rule-of-70 (La regola del 70)
La **regola del 70** dice: una quantità che cresce del $p$ % in ogni periodo raddoppia dopo circa $\frac{70}{p}$ periodi.
:::

::: proposition prop:hlf-seventy-error (L'errore della regola del 70)
Una quantità cresce del $p$ % in ogni periodo, con $p \ge 1$. Allora il suo tempo di raddoppio $T$ differisce da $\frac{70}{p}$ di meno di 0.7 periodi.
:::

::: proof
Poniamo $L = \frac{100 \ln 2}{p}$. Per il @thm:hlf-seventy-bounds, $T$ è compreso tra $L$ e $L + \ln 2$. Poiché $100 \ln 2 < 69.32$, si ha $\frac{70}{p} - L > \frac{0.68}{p} > 0$, e poiché $100 \ln 2 > 69.31$, si ha $\frac{70}{p} - L < \frac{0.69}{p} \le 0.69 < \ln 2$ per $p \ge 1$. Quindi anche $\frac{70}{p}$ è compreso tra $L$ e $L + \ln 2$. Due numeri in un intervallo di lunghezza $\ln 2 < 0.7$ differiscono di meno di 0.7.
:::

::: example ex:hlf-prices (Prezzi in aumento)
I prezzi aumentano del 3% all'anno. Dopo quanti anni saranno raddoppiati? E al 10% all'anno?

Al 3%, la regola dà $\frac{70}{3} \approx 23.3$ anni, mentre il valore esatto è $\frac{\ln 2}{\ln 1.03} \approx 23.45$ anni. Al 10%, la regola dà 7 anni, mentre il valore esatto è $\frac{\ln 2}{\ln 1.1} \approx 7.27$ anni. Entrambi gli errori sono minori di 0.7 anni, come afferma la @prop:hlf-seventy-error.
:::

La @fig:hlf-rule-error confronta le regole con il tempo di raddoppio esatto per tassi dal 2% al 20%.

::: figure fig:hlf-rule-error {fig=s18-hlf-rule-error width=0.75}
(a) Il tempo di raddoppio esatto $T$ (punti) e le stime $\frac{70}{p}$ e $\frac{72}{p}$ per i tassi $p = 2, 3, \ldots, 20$ %. (b) Gli errori $\frac{70}{p} - T$ e $\frac{72}{p} - T$ in periodi. La regola del 72 è migliore vicino all'8%, e la regola del 70 è migliore vicino al 2%.
:::

Il centro dell'intervallo è $\frac{69.3}{p} + 0.35$, e per $p = 8$ vale $\frac{72}{8} = 9$. Per questo motivo i banchieri usano spesso la regola del 72, e 72 ha molti divisori. La regola del 72 si trova in un libro di aritmetica che Luca Pacioli stampò a Venezia nel 1494 [@vacca1915].

## Crescita e decadimento continui

Con la [[continuous-compounding|capitalizzazione continua]] al tasso $r$, l'importo è $P e^{rt}$, e $e^{rT} = 2$ dà esattamente $T = \frac{\ln 2}{r}$. Quindi per la crescita continua la regola del 69.3 non ha errore (confronta @exr:enum-doubling-time).

Un decadimento del $p$ % in ogni periodo ha fattore $1 - s$ con $s = \frac{p}{100}$. Usiamo la @prop:hlf-ln-bounds con $r = -s$, e moltiplichiamo per $-1$: $s < -\ln(1 - s) < \frac{s}{1 - s}$. Come nella dimostrazione del @thm:hlf-seventy-bounds, questo dà
$$ \frac{100 \ln 2}{p} - \ln 2 < H < \frac{100 \ln 2}{p}. $$
Quindi la regola del 70 stima anche un tempo di dimezzamento, ma dà un valore un po' troppo grande.

::: pitfall pit:hlf-large-rates (La regola con tassi grandi)
La regola del 70 vale per i tassi piccoli. Il farmaco della @sec:hlf-half-life perde il 30% ogni ora. La regola dà $\frac{70}{30} \approx 2.33$ ore, ma il tempo di dimezzamento è 1.94 ore, un errore del 20%.
:::

::: check chk:hlf-rule-of-70
1. Usa la regola del 70 per stimare il tempo di raddoppio al 2%, al 7% e al 14% all'anno. Poi calcola i valori esatti.
2. Un paese ha una popolazione che cresce dell'1.2% ogni anno. In quanti anni circa raddoppia, se continua così?
3. Quale tasso in percentuale raddoppia una somma in 10 anni, secondo la regola del 70? Secondo la formula esatta?
4. Usa il @thm:hlf-seventy-bounds per dare un intervallo per il tempo di raddoppio al 35%.
:::
