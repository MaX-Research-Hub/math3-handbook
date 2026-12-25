---
title: Riepilogo
source: content/N1-calculus/17-differential-equations/summary.md
source_hash: "31e127bb"
translator: agent
reviewed_by: ""
---

- Un'equazione differenziale del primo ordine è $y' = f(x, y)$ (@def:ode-first-order). Un problema di Cauchy aggiunge la condizione $y(x_0) = y_0$ (@def:solution-ivp). Il campo di direzioni disegna la pendenza $f(x, y)$ in ogni punto, e le soluzioni sono le curve che lo seguono.
- Le soluzioni di $y' = ky$ sono esattamente $Ce^{kx}$ (@thm:exp-ode-unique). Questo dà una crescita esponenziale con tempo di raddoppio $(\ln 2)/k$, e un decadimento con tempo di dimezzamento $(\ln 2)/|k|$.
- Un'equazione a variabili separabili $y' = g(x)h(y)$ con $h(y_0) \ne 0$ si risolve con $\int_{y_0}^y dt/h(t) = \int_{x_0}^x g(t)\,dt$ (@prop:ode-separable). Le soluzioni costanti negli zeri di $h$ si possono perdere. L'equazione logistica $y' = ry(1 - y/K)$ ha le soluzioni a forma di S @eq:ode-logistic-solution, che tendono a $K$.
- Un'equazione lineare $y' + p(x)y = q(x)$ con $p$ e $q$ continue ha fattore integrante $e^{P}$, $P' = p$, ed esattamente una soluzione su tutto l'intervallo per ogni dato iniziale (@thm:linear-first-order).
- Le soluzioni di $y'' + y = 0$ sono esattamente $a \cos x + b \sin x$ con $a = y(0)$ e $b = y'(0)$ (@thm:sin-cos-ode). L'energia $y^2 + (y')^2$ è costante, e l'unicità dimostra di nuovo le formule di addizione.
- Un problema di Cauchy è equivalente a un'equazione integrale (@lem:ode-integral-equation). Se $f$ è continua e soddisfa una condizione di Lipschitz in $y$ (@def:lipschitz), le iterate di Picard convergono all'unica soluzione su un intervallo breve (@thm:picard-lindelof, @thm:gronwall). Senza la condizione di Lipschitz, l'unicità può fallire.
- Il metodo di Eulero segue il campo di direzioni con passi di ampiezza $h$ (@def:euler-method, @alg:euler-method). Il suo errore in un punto fisso è al massimo $\frac{Kh}{2L}(e^{L(x - x_0)} - 1)$ (@prop:euler-method-error), quindi ha ordine 1. Il metodo di Heun (@alg:heun-method) fa la media di due pendenze e ha ordine 2.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $y'$ | la derivata della funzione incognita $y$ in un'equazione $y' = f(x, y)$ | @sec:ode-intro |
| $L$ | una costante di Lipschitz di $f$ in $y$ | @sec:ode-picard |
| $\varphi_n$ | l'iterata di Picard numero $n$ | @sec:ode-picard |
| $h$ | il passo dei metodi di Eulero e di Heun | @sec:ode-euler |
| $y_k$ | l'approssimazione di $y(x_k)$ in $x_k = x_0 + kh$ | @sec:ode-euler |
