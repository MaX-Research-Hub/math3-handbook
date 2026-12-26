---
title: Riepilogo
source: content/N8-fourier-analysis/02-convergence-summability/summary.md
source_hash: "882fc559"
translator: agent
reviewed_by: ""
---

- Le somme parziali di una serie di Fourier sono $S_N f = D_N * f$, con il nucleo di Dirichlet $D_N(t) = \frac{\sin ((N + \frac12) t)}{\sin (t/2)}$ (@def:fejr-dirichlet-kernel, @prop:fejr-dirichlet-formula). Le loro costanti di Lebesgue $L_N$, le medie di $|D_N|$, crescono come $\frac{4}{\pi^2} \log N$, e $L_{10} = 2.2234$ (@eq:fejr-lebesgue-bounds).
- La convergenza in un punto dipende solo da $f$ vicino al punto (@prop:fejr-localization). Il criterio di Dini (@thm:fejr-dini) e il criterio di Dirichlet e Jordan per la variazione limitata (@thm:fejr-jordan) danno la convergenza, nei salti alla media dei due limiti laterali.
- Un buon nucleo ha media $1$, medie limitate di $|K_n|$, e massa che lascia ogni intorno di $0$ (@def:fejr-good-kernel). La convoluzione con buoni nuclei converge uniformemente per $f$ continua, in $L^p$ per $f \in L^p$, e in ogni punto di continuità di una $f$ limitata (@thm:fejr-good-kernel).
- Le medie di Fejér $\sigma_N f$, le medie di Cesàro delle somme parziali, sono $F_N * f$, con il nucleo di Fejér, non negativo, $F_N(t) = \frac{1}{N + 1} \frac{\sin^2 ((N + 1) t/2)}{\sin^2 (t/2)}$ (@def:fejr-fejer-kernel, @prop:fejr-fejer-formula).
- Teorema di Fejér: le medie di Fejér di una funzione continua le convergono uniformemente (@thm:fejr-fejer). Quindi i polinomi trigonometrici sono densi, e una funzione continua è determinata dai suoi coefficienti. Le medie convergono in ogni punto di Lebesgue, quindi quasi ovunque (@cor:fejr-lebesgue-points).
- Le medie di Abel di una serie di Fourier sono il suo integrale di Poisson, $P_r$ è un buon nucleo, e quindi l'integrale di Poisson risolve il problema di Dirichlet sul disco (@prop:fejr-poisson-good, @cor:fejr-dirichlet-problem). Una serie sommabile secondo Cesàro è sommabile secondo Abel con la stessa somma (@prop:fejr-cesaro-abel).
- Le somme parziali dell'onda quadra superano il livello dell'onda: i loro massimi tendono a $\frac{2}{\pi} \operatorname{Si}(\pi) = 1.17898$, nei punti $\frac{\pi}{N + 1}$ (@thm:fejr-gibbs). L'eccesso è circa il $9$ percento del salto in ogni salto di una funzione liscia a tratti, e le medie di Fejér non hanno eccesso.
- I blocchi $2 \sin (m\theta) \sum_{k \le n} \frac{\sin k\theta}{k}$ con strisce disgiunte danno una funzione continua la cui serie di Fourier diverge in $0$ (@thm:fejr-divergent). La funzione integrabile di Kolmogorov ha una serie che diverge quasi ovunque, e Carleson dimostrò la convergenza quasi ovunque per $L^2$ (@rem:fejr-kolmogorov, @rem:fejr-carleson).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $D_n$ | il nucleo di Dirichlet di ordine $n$, la somma di $e^{ikt}$ per $\lvert k \rvert \le n$ | @sec:fejr-dirichlet |
| $L_n$ | la costante di Lebesgue $L_n$ di ordine $n$, la media di $\lvert D_n \rvert$ sulla circonferenza | @sec:fejr-dirichlet |
| $F_n$ | il nucleo di Fejér di ordine $n$, la media di $D_0, \dots, D_n$ | @sec:fejr-fejer |
| $\sigma_N f$ | la $N$-esima media di Fejér di $f$, la media delle somme parziali $S_0 f, \dots, S_N f$ | @sec:fejr-fejer |
| $\operatorname{Si}$ | il seno integrale, $\operatorname{Si}(x)$ l'integrale di $\sin(t)/t$ da 0 a $x$ | @sec:fejr-gibbs |
