---
title: "Risolvere un'equazione: bisezione, metodo di Newton e punti fissi"
source: content/C1-numerical-analysis/02-nonlinear-equations/index.md
source_hash: "6ca4219c"
translator: agent
reviewed_by: ""
---

Nel 1669 Newton risolse $x^3 - 2x - 5 = 0$ con un metodo che, nella sua forma moderna, sostituisce la curva con la sua tangente a ogni passo. La @fig:nle-opening confronta il suo metodo con la bisezione sulla stessa equazione.

::: figure fig:nle-opening {fig=c1-nle-opening width=0.9}
Il metodo di Newton e la bisezione su $x^3 - 2x - 5 = 0$. Le tangenti da $x_0 = 3$ danno $x_1 = 2.36$ e $x_3 = 2.0951$, entro $6 \cdot 10^{-4}$ dalla radice $p = 2.0945515$. Dopo quattro dimezzamenti gli intervalli della bisezione hanno ancora lunghezza $0.0625$.
:::

La bisezione è sicura e lenta; il metodo di Newton è veloce vicino alla radice ma può fallire se ne parte lontano. Questo capitolo misura la velocità di questi metodi con il loro ordine e costruisce metodi che sono sia sicuri sia veloci. Tratta la regula falsi, l'iterazione di punto fisso con l'accelerazione di Aitken, il metodo di Newton e il metodo delle secanti, e il metodo di Brent, che è la scelta standard nelle librerie. Le ultime due sezioni trovano le radici dei polinomi e risolvono sistemi di equazioni.

Tutte le esecuzioni usano l'equazione di Newton quando possibile, con la radice $p = 2.0945514815423265$ in doppia precisione. I programmi sono in `examples/C1/roots/`.

## Obiettivi

Dopo questo capitolo potrai:

- trovare una radice con la bisezione, la regula falsi e il metodo dell'Illinois, e scegliere un criterio di arresto;
- determinare l'ordine e la costante asintotica dell'errore di un'iterazione di punto fisso dalle derivate della sua funzione;
- accelerare un'iterazione lineare con il processo $\Delta^2$ di Aitken e il metodo di Steffensen;
- dimostrare la convergenza quadratica locale del metodo di Newton e trattare una radice multipla;
- dimostrare che il metodo delle secanti ha ordine $\phi = (1 + \sqrt{5})/2$, e confrontarne il costo con il metodo di Newton;
- spiegare come il metodo di Brent combina bisezione, metodo delle secanti e interpolazione inversa quadratica;
- trovare le radici di un polinomio con il metodo di Newton e la deflazione in un ordine stabile;
- risolvere un sistema di equazioni non lineari con il metodo di Newton e limitarne l'errore.

## Prerequisiti

Da N1 ti servono la [[bisection-method|bisezione]] con la sua velocità di convergenza e il suo limite in virgola mobile (@prop:bisection-rate, @prop:num-bisection-rounding), l'[[order-of-convergence|ordine di convergenza]] (@def:order-of-convergence), le [[contraction|contrazioni]] e i loro [[fixed-point|punti fissi]] (@thm:contraction-fixed-point), e il [[newton-method|metodo di Newton]] (@thm:newton-quadratic). Da N2 ti servono la [[jacobian-matrix|matrice jacobiana]] e la [[mean-value-inequality|disuguaglianza del valor medio]]. Dal Capitolo 1 ti servono il metodo di Horner (@sec:flp-horner) e il condizionamento di una radice (@eq:flp-root-shift).
