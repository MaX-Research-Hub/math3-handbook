---
title: "Misure prodotto e teorema di Fubini-Tonelli"
source: content/N6-measure/07-fubini-tonelli/index.md
source_hash: "f7026be6"
translator: agent
reviewed_by: ""
---

Come si trova l'area di una regione del piano? Si taglia con rette verticali, si misura la lunghezza di ogni taglio e si sommano le lunghezze. La @fig:fub-opening lo fa per un disco con un foro decentrato. La lunghezza $m(E_x)$ del taglio in $x$ è una funzione di $x$, e l'area di $E$ è l'integrale di questa funzione. I tagli orizzontali devono dare la stessa area. N2 lo ha dimostrato per gli integrali di Riemann su un rettangolo (@thm:fubini-box). Questo capitolo lo dimostra per due misure σ-finite qualsiasi, e mostra quando si può cambiare l'ordine di due integrali.

::: figure fig:fub-opening {fig=n6-fub-opening width=0.95}
A sinistra: l'insieme $E$, il disco unitario meno il disco aperto di raggio $0.7$ centrato in $(0.25, 0)$. Il suo taglio verticale in $x' = -0.7$ è un intervallo, mentre il taglio in $x = 0.4$ è formato da due intervalli, sopra e sotto il foro. A destra: la lunghezza $m(E_x)$ del taglio in $x$, per $-1 \le x \le 1$. L'area sotto questo grafico è l'area di $E$, $\pi (1 - 0.49) = 0.51 \pi \approx 1.602$.
:::

Prima diciamo quali sottoinsiemi di un prodotto $X \times Y$ possiamo misurare e mostriamo che le loro sezioni sono misurabili (@sec:fub-rectangles). Poi le lunghezze delle sezioni definiscono una misura su $X \times Y$, la misura prodotto (@sec:fub-product-measure). Il teorema di Tonelli scambia l'ordine di due integrali di una funzione $f \ge 0$ (@sec:fub-tonelli) e il teorema di Fubini fa lo stesso per una $f$ integrabile (@sec:fub-fubini). Tre esempi mostrano che le condizioni sono necessarie (@sec:fub-counterexamples). Tra le applicazioni ci sono la formula a strati, la convoluzione e l'integrale di $e^{-x^2}$ (@sec:fub-uses). Le ultime due sezioni danno a P1 le successioni infinite di variabili indipendenti e la legge forte dei grandi numeri (@sec:fub-link-p1, @sec:fub-strong-law).

## Obiettivi

Dopo questo capitolo potrai:

- trovare le sezioni di un insieme e di una funzione, e dimostrare che sono misurabili;
- costruire la misura prodotto di due misure σ-finite, e dire perché è unica;
- cambiare l'ordine di integrazione con il teorema di Tonelli per $f \ge 0$ e con il teorema di Fubini per $f$ integrabile;
- dare esempi in cui i due integrali iterati differiscono, e dire quale condizione non è soddisfatta;
- usare la formula a strati e la convoluzione;
- costruire variabili casuali indipendenti dalle cifre binarie di un numero uniforme, e dimostrare la legge forte dei grandi numeri.

## Prerequisiti

Dal Capitolo 2 servono le misure σ-finite, il teorema π-λ e l'unicità delle misure (@def:salg-measure, @thm:salg-pi-lambda, @prop:salg-sigma-finite-uniqueness). Dal Capitolo 3 servono la misura di Lebesgue su $\mathbb{R}^n$ e i quantili (@thm:omeas-translation-unique, @prop:omeas-quantile). Dai Capitoli 4, 5 e 6 servono le funzioni misurabili e le loro approssimazioni a gradini (@thm:mfn-simple-approx), l'integrale (@def:lint-nonnegative, @def:lint-integral), il teorema della convergenza monotona (@thm:mct-monotone) e il primo lemma di Borel-Cantelli (@prop:mct-borel-cantelli). Da P1 servono le variabili casuali indipendenti e la disuguaglianza di Chebyshev (@def:independent-random-variables, @thm:chebyshev-inequality).
