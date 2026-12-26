---
title: Riepilogo
source: content/N8-fourier-analysis/04-series-at-work/summary.md
source_hash: "d568d774"
translator: agent
reviewed_by: ""
---

- Disuguaglianza di Wirtinger: una funzione continua, di classe $C^1$ a tratti su $\mathbb{T}$ con media $0$ soddisfa $\lVert f \rVert_2 \le \lVert f' \rVert_2$, con uguaglianza solo per $a \cos\theta + b \sin\theta$ (@thm:fwrk-wirtinger). Con estremi nulli su $[0, \pi]$ la funzione estremale è $\sin x$ (@prop:fwrk-wirtinger-interval).
- Una curva chiusa $z$ di periodo $2\pi$ soddisfa $\frac{1}{2\pi} \int |z'|^2 = \sum n^2 |c_n|^2$ e l'area orientata è $\pi \sum n |c_n|^2$ (@prop:fwrk-area). Per una curva percorsa a velocità costante questo dà l'identità di Hurwitz $L^2 - 4\pi A = 4\pi^2 \sum (n^2 - n) |c_n|^2$, e quindi la disuguaglianza isoperimetrica $4\pi A \le L^2$, con uguaglianza solo per le circonferenze (@thm:fwrk-isoperimetric).
- Una successione è uniformemente distribuita modulo $1$ quando ogni intervallo riceve la sua giusta quota di parti frazionarie (@def:fwrk-uniform-distribution). Per il criterio di Weyl basta verificare le onde $e^{2\pi i k x}$ (@thm:fwrk-weyl-criterion). I multipli $n\alpha$ di un irrazionale $\alpha$ lo soddisfano, grazie a una somma geometrica (@thm:fwrk-equidistribution). Weyl dimostrò anche il risultato per $p(n)$ quando un coefficiente del polinomio $p$, diverso da quello costante, è irrazionale (@prop:fwrk-polynomial-sequences).
- La prima cifra $d$ di $2^n$ ha frequenza limite $\log_{10}(1 + \frac1d)$, quindi il $30.1$ per cento delle potenze inizia con $1$ (@cor:fwrk-benford).
- L'equazione del calore sulla circonferenza si risolve moltiplicando i coefficienti per $e^{-n^2 t}$ (@eq:fwrk-heat-series). Per coefficienti sommabili la soluzione è liscia per $t > 0$, assume in modo continuo i valori iniziali, soddisfa il principio del massimo ed è unica (@thm:fwrk-heat).
- La soluzione è $H_t * f$, con il nucleo del calore sulla circonferenza $H_t = \sum e^{-n^2 t} e^{in\theta}$ (@def:fwrk-heat-kernel). La famiglia $(H_t)$ è una famiglia di buoni nuclei per $t \to 0$ (@prop:fwrk-heat-kernel-good), quindi $H_t * f \to f$ per ogni $f$ continua.
- Il nucleo di de la Vallée Poussin $T_N = 2F_{2N+1} - F_N$ lascia intatti i coefficienti con $|n| \le N + 1$ (@def:fwrk-vallee-poussin). In un punto dove $f$ è derivabile, $(T_N * f)'$ cresce al più come $\log N$ (@prop:fwrk-vallee-poussin). Poiché $T_{b^n - 1}$ taglia la serie di Weierstrass dopo il suo termine $n$, la funzione di Weierstrass non ha derivata in nessun punto per un intero $b \ge 2$ e $ab > 1$ (@thm:fwrk-nowhere).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{A}(z)$ | l'area orientata di una curva chiusa $z$, metà dell'integrale di $x y' - y x'$ su un periodo | @sec:fwrk-isoperimetric |
| $H_t$ | il nucleo del calore sulla circonferenza al tempo $t$, la somma di $e^{-n^2 t} e^{i n \theta}$ su tutti gli $n$ | @sec:fwrk-heat-kernel |
| $T_N$ | il nucleo di de la Vallée Poussin $2 F_{2N+1} - F_N$ | @sec:fwrk-nowhere |
