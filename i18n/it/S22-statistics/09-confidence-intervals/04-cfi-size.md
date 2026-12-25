---
title: "Quanto deve essere grande un campione?"
source: content/S22-statistics/09-confidence-intervals/04-cfi-size.md
source_hash: "2699b247"
translator: agent
reviewed_by: ""
---

Prima che un sondaggio inizi, i suoi autori scelgono il margine d'errore che vogliono e poi la dimensione del campione. Un campione più grande costa di più, quindi si vuole il campione più piccolo che sia abbastanza grande. C'è un problema: il margine dipende da $p$, che nessuno conosce ancora.

## Il margine massimo

::: lemma lem:cfi-quarter (Il prodotto di due parti)
Per ogni numero $p$, $p(1 - p) \le \frac14$, con uguaglianza solo per $p = \frac12$.
:::

::: proof
Completiamo il quadrato: $\frac14 - p(1 - p) = p^2 - p + \frac14 = \left(p - \frac12\right)^2$. Un quadrato non è mai negativo, ed è 0 solo quando $p - \frac12 = 0$.
:::

Quindi per ogni $p$, $\sqrt{\frac{p(1 - p)}{n}} \le \sqrt{\frac{1}{4n}} = \frac{1}{2\sqrt{n}}$. Il margine d'errore è massimo quando $p = \frac12$, e un campione abbastanza grande per $p = \frac12$ è abbastanza grande per ogni $p$.

::: theorem thm:cfi-size (La dimensione di un campione)
Sia $z^{*}$ il valore critico per il livello $C$, e sia $m > 0$. Se
$$ n \ge \left(\frac{z^{*}}{2m}\right)^2 , $$
allora $z^{*}\sqrt{\frac{p(1 - p)}{n}} \le m$ per ogni $p$ da 0 a 1. Per $p = \frac12$ la condizione è anche necessaria.
:::

::: proof
Per il @lem:cfi-quarter, $z^{*}\sqrt{\frac{p(1 - p)}{n}} \le \frac{z^{*}}{2\sqrt{n}}$. Da $n \ge \left(\frac{z^{*}}{2m}\right)^2$ si ottiene $\sqrt{n} \ge \frac{z^{*}}{2m}$, perché entrambi i membri sono positivi. Quindi $\frac{z^{*}}{2\sqrt{n}} \le m$. Per $p = \frac12$ il margine è esattamente $\frac{z^{*}}{2\sqrt{n}}$, e $\frac{z^{*}}{2\sqrt{n}} \le m$ riporta a $n \ge \left(\frac{z^{*}}{2m}\right)^2$.
:::

::: example ex:cfi-size-3 (Un margine di 3 punti)
Per il 95% e $m = 0.03$, $\left(\frac{1.96}{0.06}\right)^2 \approx 1067.1$. La dimensione deve essere un numero intero maggiore o uguale a 1067.1, quindi un campione di $n = 1068$ è sufficiente. È per questo che tanti sondaggi intervistano circa 1000 persone e riportano «$\pm$ 3 punti».
:::

La @fig:cfi-size mostra la dimensione necessaria per margini dall'1% al 10%. Per la legge della radice quadrata del Capitolo 8, per dimezzare il margine serve un campione quattro volte più grande. Un margine dell'1% richiede 9604 persone, e un margine del 5% ne richiede solo 385.

::: figure fig:cfi-size {fig=s22-cfi-size width=1}
La dimensione del campione necessaria perché un intervallo al 95% abbia margine d'errore $m$, per ogni $p$. È 9604 per $m = 1\%$, 1068 per $m = 3\%$ e 385 per $m = 5\%$.
:::

::: example ex:cfi-size-99 (Un livello più alto)
Per il 99% e $m = 0.03$, $\left(\frac{2.576}{0.06}\right)^2 \approx 1843.3$, quindi $n = 1844$. Il livello più alto costa 776 persone in più rispetto all'intervallo del 95%.
:::

::: pitfall
La formula del @thm:cfi-size non contiene la dimensione della popolazione. Una città di 20 000 abitanti e un paese di 80 milioni di abitanti hanno bisogno dello stesso campione casuale di 1068 persone per un margine di 3 punti. Molti si aspettano che il paese ne richieda molto di più.
:::

::: check chk:cfi-size
1. Quanto deve essere grande un campione perché il margine d'errore al 95% sia al massimo di 2 punti?
2. Un sondaggio su 2401 persone riporta $\hat{p} = 0.5$. Trova il suo margine d'errore al 95%.
3. Calcola $p(1 - p)$ per $p = 0.3$ e verifica che sia minore di $\frac14$.
:::
