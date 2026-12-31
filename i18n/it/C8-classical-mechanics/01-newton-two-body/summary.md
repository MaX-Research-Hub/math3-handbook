---
title: Riepilogo
source: content/C8-classical-mechanics/01-newton-two-body/summary.md
source_hash: "839a6563"
translator: agent
reviewed_by: ""
---

- Le trasformazioni galileiane conservano gli intervalli di tempo e le distanze tra eventi simultanei. Ognuna è composta da un moto uniforme, una traslazione e una rotazione (@prop:nwtn-galilean-structure). L'invarianza impone che le forze di un sistema chiuso dipendano solo dalle differenze (@prop:nwtn-galilean-invariance).
- Le equazioni del moto di Newton @eq:nwtn-newton danno un solo moto per ogni stato iniziale. Un sistema chiuso le cui forze sono a coppie opposte conserva la sua quantità di moto (@prop:nwtn-momentum), e uno conservativo la sua energia totale (@thm:nwtn-energy).
- Con un solo grado di libertà il periodo è l'integrale @eq:nwtn-period. Il pendolo ha $T(A) = 4K(\sin(A/2))$, e $T(\pi/2) = 7.416299$ (@prop:nwtn-pendulum-period).
- In un campo centrale $\mathbf{M}$ è costante, il moto è piano (@prop:nwtn-central-planar) e aree uguali sono spazzate in tempi uguali (@cor:nwtn-areal). La distanza si muove in $U_{\mathrm{eff}}$ (@prop:nwtn-effective-potential).
- Due corpi si riducono a un solo corpo di massa ridotta $\mu$ (@thm:nwtn-two-body).
- Le orbite di Keplero sono coniche $r = p/(1 + e\cos(\theta - \theta_0))$ (@thm:nwtn-kepler-orbit), con $T = 2\pi\sqrt{ma^3/k}$ (@prop:nwtn-third-law).
- Il vettore di Runge-Lenz $\mathbf{A}$ è costante (@thm:nwtn-runge-lenz) e determina l'orbita (@cor:nwtn-orbit-from-a). Solo $-k/r$ e $ar^2$ chiudono tutte le orbite limitate con $\mathbf{M} \ne \mathbf{0}$ (@thm:nwtn-bertrand).
- L'equazione di Keplero $u - e\sin u = n(t - t_0)$ (@prop:nwtn-kepler-equation) ha una sola radice (@prop:nwtn-kepler-unique), che si trova con l'@alg:nwtn-kepler-equation.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbf{M}$, $M$ | il momento angolare e il suo modulo | @sec:nwtn-central |
| $U_{\mathrm{eff}}$ | il potenziale efficace | @sec:nwtn-central |
| $\mu$ | la massa ridotta | @sec:nwtn-two-body |
| $k$, $p$, $e$ | la costante di $-k/r$, il parametro e l'eccentricità | @sec:nwtn-kepler |
| $\mathbf{A}$ | il vettore di Runge-Lenz | @sec:nwtn-runge-lenz |
| $u$, $\ell$, $n$ | l'anomalia eccentrica, l'anomalia media e il moto medio | @sec:nwtn-kepler-equation |
