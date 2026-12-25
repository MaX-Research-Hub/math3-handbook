---
title: Riepilogo
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/summary.md
source_hash: "53a5ef1c"
translator: agent
reviewed_by: ""
---

- Un sistema $\mathbf{x}' = \mathbf{f}(t, \mathbf{x})$ con $\mathbf{x}(t_0) = \mathbf{x}_0$ è equivalente all'equazione integrale @eq:exu-integral. Un campo è localmente lipschitziano se ogni punto ha un intorno con una costante di Lipschitz (@def:exu-locally-lipschitz). I campi di classe $C^1$ sono localmente lipschitziani, e un campo localmente lipschitziano ha una costante su ogni insieme compatto (@prop:exu-c1-lipschitz, @lem:exu-compact-lipschitz).
- Su un rettangolo con la maggiorazione $M$ il teorema di Picard e Lindelöf dà un'unica soluzione su $[t_0 - h, t_0 + h]$ con $h = \min(a, r/M)$ (@thm:exu-picard-lindelof). Due soluzioni che coincidono in un istante coincidono sul loro intervallo comune (@lem:exu-uniqueness).
- Le soluzioni si incollano, e ogni problema di Cauchy ha esattamente una soluzione massimale, su un intervallo aperto $(\omega_-, \omega_+)$ (@lem:exu-gluing, @thm:exu-maximal). La formula di una soluzione può nascondere dove la soluzione si interrompe (@ex:exu-quadratic-maximal).
- Una soluzione massimale lascia ogni sottoinsieme compatto di $U$ (@thm:exu-blowup). Su una striscia, una soluzione con $\omega_+ < \beta$ ha $\lVert \mathbf{x}(t) \rVert \to \infty$, un'esplosione in tempo finito (@cor:exu-blowup-strip). I campi a crescita lineare non hanno esplosioni (@prop:exu-linear-growth), e l'esempio guida $y' = y^2 - t$ esplode per $y(0) \ge 1$ (@ex:exu-riccati-blowup).
- Un campo continuo ha soluzioni, ma non necessariamente uniche: $y' = 3y^{2/3}$ ha infinite soluzioni per $(0, 0)$ (@ex:exu-cube-root), e un programma ne mostra solo una (@pit:exu-numerics-nonunique). La condizione di Osgood con $\int_0^1 dr/\omega(r) = \infty$ dà l'unicità (@def:exu-osgood-condition, @thm:exu-osgood).
- Un sistema autonomo ha un flusso $\varphi_t$ con $\varphi_t \circ \varphi_s = \varphi_{t + s}$ (@def:exu-flow, @thm:exu-flow). Le orbite sono uguali o disgiunte, quindi non si intersecano, e una soluzione non può raggiungere un equilibrio in tempo finito (@def:exu-orbit, @prop:exu-orbits-disjoint). Gli insiemi invarianti sono unioni di orbite (@def:exu-invariant).
- Moltiplicare il campo per una funzione positiva cambia la velocità ma non le orbite (@prop:exu-time-change), e ogni campo ha un cambio di tempo le cui soluzioni esistono per ogni istante (@ex:exu-bounded-speed). Un primo integrale è costante lungo le soluzioni, quindi ogni orbita sta in un insieme di livello (@def:exu-first-integral). L'energia del pendolo e la funzione $x - \log x + y - \log y$ del predatore e della preda sono esempi (@ex:exu-pendulum-energy, @ex:exu-lotka-volterra-time-change).
