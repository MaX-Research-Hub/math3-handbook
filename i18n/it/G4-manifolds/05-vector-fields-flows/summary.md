---
title: Riepilogo
source: content/G4-manifolds/05-vector-fields-flows/summary.md
source_hash: "3abc3abd"
translator: agent
reviewed_by: ""
---

- Un campo vettoriale su una varietà $M$ assegna un vettore tangente $X_p \in T_pM$ a ogni punto, ed è liscio quando le sue componenti in ogni carta sono lisce (@def:vff-vector-field). Un campo di $\mathbb{R}^N$ tangente a una sottovarietà si restringe a un campo liscio su di essa (@prop:vff-restriction). I campi di rotazione di $S^2$, i campi costanti del toro e il campo @eq:vff-odd-field su ogni sfera dispari $S^{2n - 1}$ sono esempi, e gli ultimi due non hanno zeri (@prop:vff-odd-spheres).
- Un campo liscio agisce sulle funzioni con $(Xf)(p) = X_p f$, e i campi lisci sono esattamente le derivazioni di $C^\infty(M)$ (@prop:vff-derivation).
- Una curva integrale è una curva con $\gamma'(t) = X_{\gamma(t)}$ (@def:vff-integral-curve). In una carta questa è un sistema di equazioni differenziali ordinarie, e ogni punto appartiene a una sola curva integrale massimale (@thm:vff-integral-curves). I paralleli di $S^2$ sono le curve del campo di rotazione. Sul toro le curve di $\partial/\partial u + \alpha \, \partial/\partial v$ sono chiuse per $\alpha$ razionale e dense per $\alpha$ irrazionale (@prop:vff-kronecker). Le curve di $x^2 \, d/dx$ su $\mathbb{R}$ vanno all'infinito in tempo finito.
- Il flusso $\theta(t, p)$ segue la curva massimale per $p$ per il tempo $t$ (@def:vff-flow). Il suo dominio è aperto, $\theta$ è liscia, $\theta_s \circ \theta_t = \theta_{s + t}$, e ogni $\theta_t$ è un diffeomorfismo $M_t \to M_{-t}$ che trasporta $X$ in se stesso (@thm:vff-fundamental-flows). Il flusso del campo di rotazione di $S^2$ è la rotazione $R_t$.
- Un campo è completo quando tutte le sue curve sono definite su $\mathbb{R}$ (@def:vff-complete). I campi a supporto compatto sono completi, quindi ogni campo su una varietà compatta è completo (@thm:vff-compact-complete). Una curva che si arresta in un tempo finito lascia ogni insieme compatto (@prop:vff-escape). I campi completi coincidono con i gruppi a un parametro di diffeomorfismi (@prop:vff-one-parameter).
- I campi $X$ su $M$ e $Y$ su $N$ sono correlati con $F$ quando $dF_p(X_p) = Y_{F(p)}$ (@def:vff-related). Con un diffeomorfismo ogni campo ha un pushforward (@def:vff-pushforward), e campi correlati hanno curve e flussi correlati (@prop:vff-related-flows). La carta stereografica trasporta il campo di rotazione di $S^2$ attorno all'asse $z$ nel campo di rotazione $(-u^2, u^1)$ del piano.
- La parentesi di Lie $[X, Y]f = X(Yf) - Y(Xf)$ è a sua volta un campo vettoriale (@def:vff-lie-bracket), con la formula @eq:vff-bracket-coordinates in coordinate. È bilineare e antisimmetrica, soddisfa l'identità di Jacobi e rispetta i campi correlati (@thm:vff-bracket-jacobi). I campi di rotazione di $S^2$ soddisfano $[L_x, L_y] = -L_z$ e le loro forme cicliche (@prop:vff-rotation-brackets).
- Seguire $X$, $Y$, $-X$ e $-Y$ per il tempo $t$ manca il punto di partenza di uno scarto $t^2 [X, Y] + O(t^3)$ (@prop:vff-bracket-gap). La parentesi di Lie è la derivata di $Y$ lungo il flusso di $X$ (@prop:vff-lie-derivative). Due campi completi hanno flussi che commutano esattamente quando la loro parentesi è $0$ (@thm:vff-commuting-flows).
- Intorno a un punto dove $X_p \ne 0$ esiste una carta in cui $X = \partial/\partial x^1$ (@thm:vff-flow-box). Le coordinate polari sono una carta di questo tipo per il campo di rotazione. Intorno a uno zero, le curve possono formare sorgenti, pozzi, selle o centri (@fig:vff-singular-points).
- I campi tangenti di G3 su una superficie regolare sono i campi vettoriali di questo capitolo, e il teorema di Poincaré e Hopf di G3 conta i loro zeri (@sec:vff-link-g3).
- Al computer, il flusso si calcola con il metodo di Runge-Kutta di ordine $4$ (@alg:vff-flow), e la parentesi di Lie con differenze centrali e con lo scarto di quattro flussi (@alg:vff-bracket).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathfrak{X}(M)$ | lo spazio vettoriale dei campi vettoriali lisci su una varietà $M$ | @sec:vff-fields |
| $\theta_t$ | il flusso di un campo vettoriale al tempo $t$, un'applicazione da $M_t$ a $M_{-t}$ | @sec:vff-flows |
| $F_*X$ | il pushforward del campo vettoriale $X$ con un diffeomorfismo $F$ | @sec:vff-related |
| $[X, Y]$ | la parentesi di Lie di campi vettoriali $X$ e $Y$ | @sec:vff-bracket |
