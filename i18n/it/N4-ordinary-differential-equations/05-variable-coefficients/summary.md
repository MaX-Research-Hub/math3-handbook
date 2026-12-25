---
title: Riepilogo
source: content/N4-ordinary-differential-equations/05-variable-coefficients/summary.md
source_hash: "7d8e30ae"
translator: agent
reviewed_by: ""
---

- Un sistema lineare $\mathbf{x}' = A(t)\mathbf{x} + \mathbf{b}(t)$ a coefficienti continui su un intervallo $J$ ha una e una sola soluzione su tutto $J$ per ogni dato iniziale, con la stima @eq:lvar-bound (@thm:lvar-global). All'interno di $J$ non ci sono esplosioni.
- Le soluzioni del sistema omogeneo formano uno spazio di dimensione $n$, e il valore in un istante è un isomorfismo su $\mathbb{R}^n$ (@thm:lvar-dimension). Una base è un sistema fondamentale, e la matrice principale $\Phi(t, s) = X(t) X(s)^{-1}$ porta lo stato all'istante $s$ nello stato all'istante $t$ (@def:lvar-fundamental-matrix, @prop:lvar-principal). In generale $\Phi(t, s) \ne \exp \int_s^t A$ (@ex:lvar-noncommuting).
- Il wronskiano $W = \det X$ soddisfa la formula di Abel $W(t) = W(s) \exp \int_s^t \operatorname{tr} A$ (@thm:lvar-abel). Per $y'' + py' + qy = 0$ si ha $W = C e^{-\int p}$. Il wronskiano di $n$ soluzioni è sempre nullo oppure non è mai nullo (@prop:lvar-wronskian-zero).
- La variazione delle costanti dà la soluzione del sistema forzato come $\mathbf{x}_p(t) = \int_{t_0}^t \Phi(t, s) \mathbf{b}(s) \, ds$ (@thm:lvar-variation). Per un'equazione del secondo ordine questo è l'integrale con nucleo $G(t, s)$ dell'@eq:lvar-green.
- Una soluzione senza zeri ne fornisce una seconda mediante riduzione d'ordine (@prop:lvar-reduction). L'equazione di Eulero-Cauchy $t^2 y'' + a t y' + b y = 0$ ha come soluzioni $t^r$ per le radici di $r(r - 1) + ar + b = 0$, con $\ln t$ per una radice doppia e $\cos(\beta \ln t)$, $\sin(\beta \ln t)$ per radici complesse (@prop:lvar-euler-cauchy).
- Per una matrice di periodo $T$, la matrice di monodromia $M = \Phi(T, 0)$ fa avanzare ogni soluzione di un periodo (@def:lvar-monodromy). Ogni matrice invertibile ha un logaritmo complesso (@lem:lvar-log), e il teorema di Floquet scrive $\Phi(t) = P(t) e^{tB}$ con $P$ di periodo $T$ (@thm:lvar-floquet).
- Gli autovalori di $M$ sono i moltiplicatori di Floquet, con prodotto $\exp \int_0^T \operatorname{tr} A$ (@def:lvar-floquet-multiplier). Determinano la stabilità come gli autovalori di $e^{TA}$ per una matrice costante (@prop:lvar-multiplier-stability), ma gli autovalori delle matrici congelate $A(t)$ non lo fanno (@ex:lvar-frozen).
- Per l'equazione di Hill $y'' + Q(t) y = 0$ le soluzioni sono limitate quando $|\operatorname{tr} M| < 2$ e alcune crescono quando $|\operatorname{tr} M| > 2$ (@thm:lvar-hill). Il diagramma di stabilità dell'equazione di Mathieu ha lingue di instabilità in $a = k^2$, che spiegano la risonanza parametrica e il pendolo invertito stabile (@fig:lvar-mathieu-chart).
