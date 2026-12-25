---
title: Riepilogo
source: content/S22-statistics/07-least-squares-line/summary.md
source_hash: "2e57a982"
translator: agent
reviewed_by: ""
---

1. Per una retta $y = a + bx$, il residuo di un punto è $e_i = y_i - \hat{y}_i$, cioè il valore osservato meno il valore previsto. La somma dei quadrati dei residui $\sum e_i^2$ misura gli errori della retta.
2. Tra tutte le rette orizzontali, $y = \bar{y}$ ha la somma dei quadrati dei residui più piccola, pari a $n\sigma_y^2$.
3. La retta dei minimi quadrati ha pendenza $b = r\frac{\sigma_y}{\sigma_x}$ e passa per il punto delle medie $(\bar{x}, \bar{y})$. In unità di punteggio z prevede $z_y = r z_x$.
4. Quando $|r| < 1$, il valore previsto è più vicino alla media in deviazioni standard, del valore dato. Questo effetto di regressione non richiede una causa. Attribuirgli una causa è la fallacia della regressione.
5. I residui della retta dei minimi quadrati hanno somma 0, hanno correlazione 0 con $x$ e hanno deviazione standard $\sigma_e = \sigma_y\sqrt{1 - r^2}$.
6. La varianza di $y$ si suddivide in varianza delle previsioni e varianza dei residui. La quota delle previsioni è il coefficiente di determinazione $r^2$.
7. Un grafico dei residui mostra i residui in funzione di $x$. Una striscia senza regolarità conferma la retta. Una curva o una dispersione crescente sono un segnale di allarme.
8. Una previsione fuori dall'intervallo dei dati è un'estrapolazione e può essere del tutto sbagliata. Per prevedere $x$ a partire da $y$, usa la seconda retta dei minimi quadrati, non la prima retta risolta rispetto a $x$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\hat{y}$ | il valore di $y$ previsto da una retta | @sec:lsl-residuals |
| $e_i$ | il residuo del punto $(x_i, y_i)$ | @sec:lsl-residuals |
| $\sigma_e$ | la deviazione standard dei residui | @sec:lsl-fit |
