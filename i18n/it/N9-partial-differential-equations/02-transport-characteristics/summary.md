---
title: Riepilogo
source: content/N9-partial-differential-equations/02-transport-characteristics/summary.md
source_hash: "ccad57d4"
translator: agent
reviewed_by: ""
---

- L'equazione $u_t + b \cdot \nabla u = 0$ con $b$ costante dice che una derivata direzionale è $0$. La sua unica soluzione $C^1$ con $u(x, 0) = g(x)$ è $g(x - bt)$ (@prop:pfo-constant). Una sorgente e un'attenuazione danno un integrale lungo la traiettoria (@prop:pfo-source).
- Per un campo $b$ di classe $C^1$ il cui flusso esiste per ogni istante, la soluzione è $u(x, t) = g(\varphi_{-t}(x))$ (@thm:pfo-transport). La soluzione è costante lungo ogni traiettoria del flusso.
- Per $\sum a_i(x, u)u_{x_i} = c(x, u)$ il grafico di una soluzione è formato da curve caratteristiche. Se la superficie dei dati è non caratteristica in un punto, allora esiste una e una sola soluzione vicino a quel punto (@thm:pfo-local).
- L'equazione $u_t + a(u)u_x = 0$ trasporta ciascun valore con velocità $F = a \circ g$. Una soluzione $C^1$ esiste fino a $T = -1/\inf F'$, e per ogni istante se $F' \ge 0$ (@thm:pfo-breaking). Se $g$ è limitata e $0 < T < \infty$, allora $u$ resta limitata ma $u_x$ non è limitata per $t \to T$. Per $u_t + uu_x = 0$ con $g = \frac{1}{1 + x^2}$ vale $T = \frac{8}{3\sqrt3} = 1.5396$.
- La densità di una sostanza che si muove con $b$ è $\rho_0(\varphi_{-t}(x)) \det D\varphi_{-t}(x)$, e la massa di un insieme in moto è costante (@prop:pfo-continuity).
- In una popolazione strutturata per età, le linee di vita sono caratteristiche e le nascite sono dati al bordo. Il tasso di crescita è l'unica radice reale di $\int e^{-ra} \beta(a) S(a) \, da = 1$ (@prop:pfo-population).
- Per $g$ localmente integrabile, $g(x - bt)$ è l'unica soluzione dell'equazione integrata, a meno di un insieme di misura $0$ (@prop:pfo-integrated). Un salto si muove con velocità $b$ e non viene smussato.
- Lo schema upwind prende medie di valori vecchi quando il numero di Courant $\lambda = \frac{b\tau}{h}$ è al più $1$. Allora vale un principio del massimo e il suo errore è al più $\frac12 (1 - \lambda) btMh$ per dati con $|g''| \le M$ (@thm:pfo-upwind). Lo schema esplicito centrato cresce per ogni $\lambda > 0$ (@prop:pfo-centered).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\varphi_t$ | il flusso del campo $b$, per cui $\varphi_t(\xi)$ è la posizione all'istante $t$ della particella che parte da $\xi$ | @sec:pfo-flow |
| $T$ | il tempo di rottura, il più grande $T$ tale che esiste una soluzione $C^1$ per $0 \le t < T$ | @sec:pfo-breaking |
| $J_t$ | il determinante jacobiano $\det D \varphi_t$ del flusso | @sec:pfo-continuity |
| $S(a)$ | la frazione dei neonati che raggiunge l'età $a$ | @sec:pfo-population |
| $R_0$ | il numero medio di nascite prodotte da un neonato nel corso della sua vita | @sec:pfo-population |
| $\lambda$ | il numero di Courant $b \tau/h$ | @sec:pfo-upwind |
| $U_j^k$ | il valore calcolato dallo schema in $x = jh$ e $t = k \tau$ | @sec:pfo-upwind |
