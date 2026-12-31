---
title: Riepilogo
source: content/C8-classical-mechanics/04-small-oscillations/summary.md
source_hash: "f74a5d2c"
translator: agent
reviewed_by: ""
---

- Gli equilibri di un sistema naturale sono i punti critici di $U$ (@prop:sosc-equilibria). Un minimo locale stretto è stabile (@thm:sosc-lagrange-dirichlet). Un punto critico con hessiana definita negativa è instabile (@prop:sosc-maximum-unstable).
- Le parti quadratiche di $T$ e $U$ danno le equazioni lineari $T_0q'' + U_0q = 0$ (@prop:sosc-linearized). Non dimostrano la stabilità.
- Una base rende diagonali tutte e due le parti quadratiche (@thm:sosc-normal-modes). Una radice positiva di $\det(U_0 - \lambda T_0) = 0$ dà un modo normale con $\nu = \sqrt\lambda$, e la radice $0$ dà $a + bt$.
- Due modi con pulsazioni vicine producono battimenti con periodo $2\pi/(\nu_2 - \nu_1)$. I modi di una catena sono onde sinusoidali (@prop:sosc-chain).
- I numeri $\lambda_k$ sono valori min-max di $U_2/T_2$ (@prop:sosc-minmax). Una maggiore rigidità li aumenta (@prop:sosc-stiffer). Un vincolo ne produce di nuovi tra quelli esistenti, e l'uguaglianza è possibile (@prop:sosc-interlace).
- Una forza periodica eccita ogni modo separatamente. Senza attrito non c'è moto periodico in risonanza (@prop:sosc-forced).
- Per un coefficiente periodico è la traccia della matrice di monodromia a decidere, eccetto quando vale $\pm2$ (@prop:sosc-trace). Il pendolo capovolto con un punto di sospensione veloce è stabile nell'equazione lineare vicino alla condizione $d^2\Omega^2 > 2g\ell$, per $d/\ell$ piccolo (@prop:sosc-kapitza).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $T_0$, $U_0$ | le matrici delle parti quadratiche in un equilibrio | @sec:sosc-linearization |
| $T_2$, $U_2$, $L_2$ | le parti quadratiche e la lagrangiana linearizzata | @sec:sosc-linearization |
| $\lambda_k$, $\nu_k$ | le radici dell'@eq:sosc-secular e le pulsazioni proprie | @sec:sosc-normal-modes |
| $s_k$, $y_k$ | le forme e le coordinate normali | @sec:sosc-normal-modes |
| $R(x)$ | il rapporto $U_2(x)/T_2(x)$ | @sec:sosc-rayleigh |
| $\Omega$, $\gamma$, $f$ | la pulsazione di una forza o di un punto di sospensione, l'attrito e la forza | @sec:sosc-forced |
| $c$, $\tau$, $M$ | il coefficiente periodico, il suo periodo e la matrice di monodromia | @sec:sosc-parametric |
| $z$, $d$ | l'altezza del punto di sospensione e la sua ampiezza | @sec:sosc-parametric |
