---
title: Riepilogo
source: content/N1-calculus/13-numerical/summary.md
source_hash: "2065b9e2"
translator: agent
reviewed_by: ""
---

- Un numero in virgola mobile ha un numero fisso di cifre binarie e un esponente (@def:num-float). L'arrotondamento al più vicino produce un errore relativo al massimo pari all'unità di arrotondamento $u = 2^{-53}$ (@prop:num-rounding), ma la sottrazione tra numeri vicini fa perdere cifre.
- Il metodo di bisezione trova una radice con la stima $(b - a)/2^{n+1}$ dopo $n$ passi (@prop:bisection-rate). Con errori di arrotondamento $\eta$ nei valori di $f$ e $\lvert f' \rvert \ge \mu$, la precisione raggiungibile è $\eta/\mu$ (@prop:num-bisection-rounding).
- La convergenza di ordine $q$ significa $\lvert e_{n+1} \rvert \le C \lvert e_n \rvert^q$ (@def:order-of-convergence). La convergenza lineare aggiunge un numero fisso di cifre per passo; quella quadratica le raddoppia.
- Una contrazione di un intervallo chiuso ha esattamente un punto fisso, e l'iterazione vi converge da qualsiasi punto iniziale, con stime dell'errore a priori e a posteriori (@thm:contraction-fixed-point). Una stima $\lvert g' \rvert \le L < 1$ garantisce una contrazione (@prop:num-derivative-contraction).
- Il metodo di Newton $x_{n+1} = x_n - f(x_n)/f'(x_n)$ (@def:newton-iteration) converge quadraticamente vicino a una radice semplice, con $\lvert e_{n+1} \rvert \le K e_n^2$ (@thm:newton-quadratic). Lontano dalla radice può entrare in cicli o divergere, e in una radice doppia la convergenza è solo lineare.
- La regola dei trapezi ha la stima dell'errore $(b - a) h^2 M_2/12$ (@thm:trapezoidal-error), e la regola di Simpson, esatta per i polinomi di terzo grado, ha $(b - a) h^4 M_4/180$ (@thm:simpson-error).
- L'errore della regola dei trapezi è $\tfrac{h^2}{12}(f'(b) - f'(a)) + O(h^4)$ (@prop:num-trapezoid-expansion). L'estrapolazione di Richardson lo elimina; applicata ripetutamente dà il metodo di Romberg (@alg:romberg).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\operatorname{fl}(x)$ | il numero in virgola mobile più vicino a $x$ | @sec:num-floating |
| $T_n(f)$ | la regola dei trapezi con $n$ pannelli | @sec:num-quadrature |
| $S_n(f)$ | la regola di Simpson con $n$ pannelli, $n$ pari | @sec:num-quadrature |
| $R(k, j)$ | l'elemento nella riga $k$ e colonna $j$ della tabella di Romberg | @sec:num-richardson |
