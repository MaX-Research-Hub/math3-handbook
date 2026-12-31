---
title: Riepilogo
source: content/C8-classical-mechanics/11-perturbation-kam/summary.md
source_hash: "00e4d4b8"
translator: agent
reviewed_by: ""
---

- Vicino a un sistema integrabile gli angoli sono veloci e le azioni sono lente: $\varphi' = \nu(I) + O(\varepsilon)$ e $I' = O(\varepsilon)$ (@eq:kam-equations). Le serie di potenze in $\varepsilon$ con frequenze fisse hanno termini secolari che crescono con $t$.
- Il metodo della media sostituisce un'oscillazione veloce con il suo valore medio. Per un singolo angolo veloce l'errore è al più $C\varepsilon$ fino al tempo $T/\varepsilon$ (@thm:kam-averaging). Con più angoli questo è solo un principio, che non vale nelle risonanze (@def:kam-averaging-principle, @ex:kam-averaging-fails).
- Un pendolo con un punto di appoggio che vibra veloce si muove nel potenziale medio $V$. La posizione verticale è un minimo di $V$ esattamente quando $d^2\Omega^2 > 2g\ell$ (@prop:kam-kapitza).
- Se un parametro varia lentamente, l'azione è un invariante adiabatico (@def:kam-adiabatic-invariant, @prop:kam-adiabatic). L'energia non lo è.
- Per eliminare $\varepsilon H_1$ si risolve l'equazione omologica, con i piccoli divisori $\langle z, \nu\rangle$ (@prop:kam-homological).
- I piccoli divisori esistono sempre (@prop:kam-dirichlet), ma per quasi tutti i $\nu$ la condizione diofantea li controlla (@def:kam-diophantine, @prop:kam-diophantine-measure).
- Una serie di Lindstedt corregge la frequenza a ogni ordine (@def:kam-lindstedt-series, @alg:kam-lindstedt). L'oscillatore di Duffing ha $\nu \approx 1 + \frac38\varepsilon A^2$ (@prop:kam-lindstedt-duffing).
- Se $H_0$ è non degenere, per $\varepsilon$ piccolo i tori con frequenze diofantee sopravvivono, e il resto ha misura piccola (@def:kam-nondegenerate, @thm:kam-kam). Il problema di Keplero degenere richiede di più.
- Il rotore a colpi è un'applicazione che conserva l'area (@def:kam-kicked-rotor, @prop:kam-section-area). Le sue circonferenze invarianti sono muri, ed esistono per $K$ piccolo (@thm:kam-twist).
- Vicino a una risonanza il sistema è un pendolo con larghezza $4\sqrt{\varepsilon\lvert c/a\rvert}$ (@prop:kam-resonance-pendulum). Quando questi strati si sovrappongono, il caos su larga scala è probabile.
- Per $n = 2$ i tori dividono la superficie di energia. Per $n \ge 3$ non lo fanno, e la diffusione di Arnold è possibile.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $H_0$, $H_1$ | la parte integrabile di una funzione hamiltoniana, e la perturbazione | @sec:kam-opening |
| $\varepsilon$ | il parametro piccolo | @sec:kam-opening |
| $\bar f$, $\bar g$ | la media di una funzione sul tempo, e sul toro | @sec:kam-averaging |
| $V$ | il potenziale medio del pendolo scosso | @sec:kam-averaging |
| $S$, $h_z$ | la soluzione dell'equazione omologica, e un coefficiente di Fourier | @sec:kam-small-divisors |
| $\lvert z\rvert$ | il più grande $\lvert z_j\rvert$ di un vettore intero | @sec:kam-small-divisors |
| $\gamma$, $\tau$ | le costanti della condizione diofantea | @sec:kam-small-divisors |
| $\nu_*$, $I_*$ | il vettore delle frequenze di un toro, e la sua azione | @sec:kam-theorem |
| $K$ | l'intensità del colpo del rotore | @sec:kam-standard-map |
| $\psi$, $J$ | l'angolo lento in una risonanza, e il suo momento | @sec:kam-resonances |
