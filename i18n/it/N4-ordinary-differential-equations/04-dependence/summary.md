---
title: Riepilogo
source: content/N4-ordinary-differential-equations/04-dependence/summary.md
source_hash: "cadc4b1b"
translator: agent
reviewed_by: ""
---

- La disuguaglianza di Grönwall trasforma $u \le \alpha + \int \beta u$ in una stima senza $u$ a destra (@thm:dep-gronwall). Con un tasso costante $L$ e un errore costante $\varepsilon$ dà $u \le C e^{L(t - t_0)} + (\varepsilon/L)(e^{L(t - t_0)} - 1)$ (@cor:dep-gronwall-affine).
- Due soluzioni di campi vicini restano vicine su intervalli compatti, con la stima @eq:dep-continuous (@thm:dep-continuous). Il flusso è continuo sul suo dominio aperto, e i parametri diventano variabili aggiuntive con derivata nulla (@lem:dep-near, @prop:dep-flow-continuous, @prop:dep-parameters).
- La derivata di una soluzione rispetto al suo valore iniziale risolve l'equazione variazionale $X' = D\mathbf{f}(t, \mathbf{x}(t)) X$, $X(t_0) = I$ (@def:dep-variational). Per un campo di classe $C^1$ il flusso è di classe $C^1$ e la sua derivata è questa $X$ (@thm:dep-differentiable). Lo stesso vale per $C^k$ e per i parametri (@cor:dep-ck, @cor:dep-parameter-derivative).
- Una soluzione di $X' = A(t) X$ soddisfa $\det X(t) = \det X(t_0) \exp\big(\int \operatorname{tr} A\big)$ (@lem:dep-det). Per un flusso questa è la formula di Liouville $\det D\varphi_t = \exp\big(\int_0^t \operatorname{div} \mathbf{f}\big)$ (@thm:dep-liouville), quindi un flusso conserva il volume quando la divergenza è $0$ e lo riduce quando la divergenza è negativa (@prop:dep-volume).
- Un metodo a un passo $\mathbf{y}_{k+1} = \mathbf{y}_k + h\boldsymbol{\Phi}(t_k, \mathbf{y}_k, h)$ ha ordine $p$ quando il suo errore locale è al massimo $Ch^{p+1}$ (@def:dep-increment, @def:dep-order). Il metodo classico di Runge-Kutta ha ordine $4$ (@prop:dep-rk4-order). Con un incremento lipschitziano la disuguaglianza di Grönwall discreta dà la stima dell'errore globale $(Ch^p/\Lambda)(e^{\Lambda(t - t_0)} - 1)$ (@prop:dep-discrete-gronwall, @thm:dep-global-error).
- Una coppia incorporata stima l'errore locale di ogni passo a costo quasi nullo, e un risolutore adattativo accetta o rifiuta il passo e sceglie il passo successivo dalla stima (@def:dep-adaptive, @alg:dep-adaptive). Per un'equazione rigida il passo è limitato dalla stabilità, non dall'accuratezza (@eq:dep-stiff).
- Il sistema di Lorenz ha soluzioni limitate e riduce il volume (@prop:dep-lorenz-bounded), ma la distanza di due soluzioni vicine cresce in media come $e^{0.88t}$ finché non diventa grande quanto le soluzioni (@fig:dep-error-growth). Questa è la dipendenza sensibile dalle condizioni iniziali (@def:dep-sensitive).
