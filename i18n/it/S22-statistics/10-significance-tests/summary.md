---
title: Riepilogo
source: content/S22-statistics/10-significance-tests/summary.md
source_hash: "7266af9a"
translator: agent
reviewed_by: ""
---

1. Un test parte da un'ipotesi nulla $H_0$, che afferma che agisce solo il caso, e da un'ipotesi alternativa $H_a$. Entrambe riguardano la popolazione e sono fissate prima di vedere i dati.
2. Una statistica del test misura quanto i dati si allontanano da ciò che prevede $H_0$. Nel test del tè con 8 tazze, una persona che indovina individua tutte e 4 le tazze con il latte versato per primo con probabilità $\frac{1}{70}$.
3. Il valore p è la probabilità di ottenere un risultato estremo almeno quanto il nostro, se l'ipotesi nulla è vera. Non è la probabilità che $H_0$ sia vera.
4. Un risultato è statisticamente significativo al livello $\alpha$ quando il suo valore p è inferiore ad $\alpha$. Il livello abituale 0.05 è un'abitudine che risale a Fisher.
5. Per una proporzione, $z = \frac{\hat{p} - p_0}{\sqrt{p_0(1 - p_0)/n}}$; per una media, $z = \frac{\bar{x} - \mu_0}{s/\sqrt{n}}$. Per $n$ grande il valore p è $1 - \Phi(z)$ oppure $\Phi(z)$ per un test unilaterale e $2\bigl(1 - \Phi(|z|)\bigr)$ per un test bilaterale.
6. Un test bilaterale al livello del 5% rifiuta $\mu_0$ esattamente quando $\mu_0$ è fuori dall'intervallo al 95% $\bar{x} \pm 1.96\operatorname{SE}$. Per una proporzione la corrispondenza è stretta ma non esatta.
7. Un errore di tipo I rifiuta un'$H_0$ vera, e la sua probabilità è $\alpha$. Un errore di tipo II mantiene un'$H_0$ falsa. La potenza è la probabilità di rifiutare $H_0$ per un dato valore del parametro, e cresce con $n$.
8. Con un campione grande ogni piccola differenza è significativa. Riporta l'entità di un effetto con un intervallo di confidenza.
9. Con $k$ test indipendenti al livello $\alpha$ e ogni $H_0$ vera, la probabilità di almeno un risultato significativo è $1 - (1 - \alpha)^k$, circa 0.64 per 20 test al livello 0.05.
10. Un test misura solo l'errore casuale. Non ripara un campione distorto, e non individua la causa di una differenza.

## Simboli

| Simbolo | Significato | Sezione |
|---|---|---|
| $H_0$ | l'ipotesi nulla di un test | @sec:tst-hypotheses |
| $H_a$ | l'ipotesi alternativa di un test | @sec:tst-hypotheses |
| $\alpha$ | il livello di significatività di un test | @sec:tst-pvalue |
