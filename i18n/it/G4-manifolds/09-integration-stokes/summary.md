---
title: Riepilogo
source: content/G4-manifolds/09-integration-stokes/summary.md
source_hash: "4a30f377"
translator: agent
reviewed_by: ""
---

- Un orientamento di una varietà è una scelta continua di un orientamento di ogni spazio tangente (@def:stk-orientation). Un atlante orientato ha transizioni con determinanti jacobiani positivi (@def:stk-oriented-atlas). Le sfere e i tori sono orientabili, ma il nastro di Möbius aperto non lo è (@prop:stk-mobius), e $\mathbb{R}P^n$ è orientabile esattamente quando $n$ è dispari (@prop:stk-projective).
- Una varietà è orientabile se e solo se ammette una forma di volume, cioè una $n$-forma che non è mai $0$ (@thm:stk-volume-form-orientable). Ogni varietà ha un rivestimento doppio degli orientamenti $\widetilde{M}$, che è orientabile (@prop:stk-double-cover). Per $\mathbb{R}P^2$ è $S^2$. Il bordo di una varietà orientata prende l'orientamento con il vettore uscente per primo (@def:stk-boundary-orientation).
- Un'ipersuperficie con una normale unitaria continua è orientabile, e così ogni insieme di livello regolare (@prop:stk-level-set-orientable). Ogni ipersuperficie compatta di $\mathbb{R}^n$ è orientabile (@thm:stk-compact-hypersurface), quindi $\mathbb{R}P^2$ e la bottiglia di Klein non sono ipersuperfici di $\mathbb{R}^3$. Il conteggio $W(x)$ dell'@eq:stk-winding dimostra il teorema di separazione di Jordan-Brouwer (@thm:stk-jordan-brouwer).
- L'integrale di una $n$-forma a supporto compatto su una varietà orientata di dimensione $n$ è una somma di integrali nelle carte con una partizione dell'unità (@def:stk-integral). Non dipende dalle scelte e cambia segno con l'orientamento (@thm:stk-integral-well-defined). Basta una carta che ometta un insieme di misura nulla (@lem:stk-null-sets). La sfera ha area $4\pi$ e il toro $4\pi^2 Rr$.
- Teorema di Stokes: $\int_M d\omega = \int_{\partial M} \omega$ per una $(n-1)$-forma a supporto compatto su una varietà orientata con bordo (@thm:stk-stokes). Una forma esatta ha integrale $0$ su una varietà compatta senza bordo (@prop:stk-exact-zero), e una varietà compatta non ha retrazioni lisce sul bordo (@prop:stk-no-retraction).
- In $\mathbb{R}^2$ e $\mathbb{R}^3$, il teorema di Stokes dà il teorema di Green, il teorema della divergenza e il teorema classico di Stokes (@prop:stk-green, @prop:stk-gauss, @prop:stk-classical-stokes).
- Una varietà riemanniana orientata ha la forma di volume $dV_g$ dell'@eq:stk-volume-chart. La divergenza di un campo vettoriale è definita da $\mathcal{L}_X dV_g = (\operatorname{div} X) \, dV_g$ (@def:stk-divergence), e vale il teorema della divergenza (@thm:stk-divergence), insieme alle identità di Green (@prop:stk-green-identities). Il gruppo $SO(3)$ ha volume $16\sqrt{2}\pi^2$ rispetto alla sua metrica bi-invariante.
- Su una superficie, la forma di connessione di un riferimento soddisfa $d\theta = -K \, dA$ (@eq:stk-connection-curvature). Con il teorema di Stokes questo dà il teorema di Gauss-Bonnet locale di G3.
- Al computer, gli integrali di forme sono somme di integrali nelle carte con regole di Gauss-Legendre (@alg:stk-integrate), e i due membri del teorema di Stokes si possono confrontare (@alg:stk-stokes-check).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\widetilde{M}$ | il rivestimento doppio degli orientamenti di una varietà $M$ | @sec:stk-volume-forms |
| $\int_M \omega$ | l'integrale di una $n$-forma a supporto compatto su una varietà orientata di dimensione $n$ | @sec:stk-integration |
| $dV_g$ | la forma di volume riemanniana di una varietà riemanniana orientata | @sec:stk-riemannian |
| $\operatorname{div} X$ | la divergenza di un campo vettoriale su una varietà riemanniana | @sec:stk-riemannian |
