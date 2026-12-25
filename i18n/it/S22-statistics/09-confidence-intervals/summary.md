---
title: Riepilogo
source: content/S22-statistics/09-confidence-intervals/summary.md
source_hash: "b5a4918a"
translator: agent
reviewed_by: ""
---

1. Una stima puntuale è un singolo numero che stima un parametro. Il margine d'errore al 95% è $1.96\operatorname{SE}$ e una stima viene riportata come «stima $\pm$ margine».
2. Una statistica è una stima non distorta quando il suo valore atteso è il parametro. $\hat{p}$, $\bar{x}$ e $s^2$ con il divisore $n - 1$ sono stime non distorte; $s$ invece è distorta.
3. Il margine d'errore copre solo l'errore casuale di un campione casuale. Non copre la distorsione.
4. $x$ è entro $m$ da $p$ esattamente quando $p$ è entro $m$ da $x$. Quindi se $\hat{p}$ è entro $1.96\operatorname{SE}$ da $p$ nel 95% di tutti i campioni, l'intervallo $\hat{p} \pm 1.96\operatorname{SE}$ contiene $p$ nel 95% di tutti i campioni.
5. Un intervallo di confidenza deriva da un metodo che fornisce un intervallo contenente il parametro in una proporzione nota $C$ di tutti i campioni. $C$ è il livello di confidenza.
6. L'intervallo al 95% per una proporzione è $\hat{p} \pm 1.96\sqrt{\frac{\hat{p}(1 - \hat{p})}{n}}$. Richiede almeno 10 successi e 10 insuccessi.
7. «Confidenza del 95%» è un'affermazione sul metodo. Un intervallo calcolato contiene $p$ oppure non lo contiene. Non è una promessa sul campione successivo.
8. Il valore critico $z^{*}$ ha area $C$ tra $-z^{*}$ e $z^{*}$: 1.645 per il 90%, 1.960 per il 95% e 2.576 per il 99%. Un livello più alto dà un intervallo più lungo.
9. $p(1 - p) \le \frac14$, quindi $n \ge \left(\frac{z^{*}}{2m}\right)^2$ dà un margine di al massimo $m$ per ogni $p$. Per il 95% e 3 punti percentuali, $n = 1068$.
10. L'intervallo per una media è $\bar{x} \pm z^{*}\frac{s}{\sqrt{n}}$ per campioni grandi. Per campioni piccoli da una popolazione normale, usa $t^{*}$ con $n - 1$ gradi di libertà.
11. Per campioni indipendenti le varianze si sommano, quindi $\operatorname{SE}(\hat{p}_1 - \hat{p}_2) = \sqrt{\frac{p_1(1 - p_1)}{n_1} + \frac{p_2(1 - p_2)}{n_2}}$. Confronta due proporzioni con l'intervallo per la differenza, non con la sovrapposizione di due intervalli.

## Simboli

| Simbolo | Significato | Sezione |
|---|---|---|
| $z^{*}$ | il valore critico per il livello $C$, con area $C$ tra $-z^{*}$ e $z^{*}$ sotto la curva normale standard | @sec:cfi-meaning |
| $t^{*}$ | il valore critico della distribuzione $t$ per il livello $C$ | @sec:cfi-mean |
