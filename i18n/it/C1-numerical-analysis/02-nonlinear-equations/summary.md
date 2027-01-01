---
title: Riepilogo
source: content/C1-numerical-analysis/02-nonlinear-equations/summary.md
source_hash: "25d7032f"
translator: agent
reviewed_by: ""
---

- La bisezione dimezza un intervallo di ricerca a ogni passo. La regula falsi prende lo zero della corda, mantiene fisso un estremo per una funzione convessa, e converge linearmente con il tasso dell'@eq:nle-falsi-rate (@prop:nle-regula-falsi-linear); il metodo dell'Illinois elimina l'estremo fisso.
- Un'iterazione di punto fisso con $g'(p) = \dots = g^{(q - 1)}(p) = 0 \ne g^{(q)}(p)$ ha ordine $q$ e costante asintotica dell'errore $\lvert g^{(q)}(p) \rvert / q!$ (@def:nle-superlinear, @thm:nle-fixed-point-order).
- Il processo $\Delta^2$ di Aitken fa convergere più in fretta una successione lineare (@prop:nle-aitken), e il metodo di Steffensen ha ordine 2 senza derivate (@thm:nle-steffensen).
- Il metodo di Newton soddisfa $e_{n + 1} = f''(\xi_n) e_n^2 / (2 f'(x_n))$ (@thm:nle-newton-local), converge monotonicamente con le condizioni di segno di Fourier (@prop:nle-newton-convex), ed è lineare con tasso $(m - 1)/m$ in uno zero di molteplicità $m$ (@prop:nle-multiple-root).
- Il metodo delle secanti ha ordine $\phi$ (@thm:nle-secant-order) e supera il metodo di Newton quando $f'$ costa più di $0.44$ volte $f$ (@eq:nle-cost).
- Il metodo di Brent mantiene un intervallo di ricerca e sceglie tra bisezione, metodo delle secanti e interpolazione quadratica inversa (@eq:nle-iqi); non è mai molto più lento della bisezione.
- Il metodo di Newton con il metodo di Horner trova gli zeri di un polinomio uno alla volta; la deflazione in avanti è stabile quando si comincia dalle radici piccole (@eq:nle-deflate).
- Una contrazione di $\mathbb{R}^n$ in una qualche norma ha un punto fisso (@prop:nle-contraction-rn). Il metodo di Newton per sistemi risolve l'@eq:nle-newton-system a ogni passo e converge quadraticamente vicino a uno zero con jacobiana invertibile (@thm:nle-newton-system).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\hat{x}_{n}$ | il valore di Aitken di $x_n, x_{n + 1}, x_{n + 2}$ | @sec:nle-fixed-point |
| $\phi$ | la sezione aurea $(1 + \sqrt{5})/2$, l'ordine del metodo delle secanti | @sec:nle-secant |
| $J_{\mathbf{f}}(\mathbf{x})$ | la matrice jacobiana di $\mathbf{f}$ in $\mathbf{x}$ | @sec:nle-systems |
