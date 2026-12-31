---
title: Riepilogo
source: content/G3-curves-and-surfaces/01-space-curves/summary.md
source_hash: "c1fb4a39"
translator: agent
reviewed_by: ""
---

- Per una curva regolare con un parametro qualsiasi, $\mathbf{T} = \boldsymbol{\gamma}'/v$, $\mathbf{B}$ è il versore di $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$, $\kappa = \lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert/v^3$ e $\tau = \det(\boldsymbol{\gamma}', \boldsymbol{\gamma}'', \boldsymbol{\gamma}''')/\lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert^2$ (@thm:scv-any-parameter, @alg:scv-frame).
- Il triedro genera il piano osculatore, il piano normale e il piano rettificatore (@def:scv-osculating-plane). Vicino a un punto, $\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)$ ha coordinate $s - \kappa^2 s^3/6$, $\kappa s^2/2 + \kappa' s^3/6$ e $\kappa\tau s^3/6$ a meno di $O(s^4)$ (@prop:scv-canonical-form). Una curva con $\tau \ne 0$ attraversa il suo piano osculatore (@prop:scv-osculating-contact).
- Un moto rigido è $\mathbf{x} \mapsto Q\mathbf{x} + \mathbf{b}$ con $Q$ ortogonale, proprio quando $\det Q = 1$ (@prop:scv-rigid-form, @def:scv-rigid-motion). I moti rigidi conservano la curvatura. Quelli propri conservano anche la torsione, mentre quelli impropri ne cambiano il segno (@prop:scv-invariance).
- Un sistema lineare $X' = A(s)X + \mathbf{c}(s)$ a coefficienti continui ha esattamente una soluzione su tutto l'intervallo per ogni dato iniziale, e le iterate di Picard convergono a questa soluzione (@thm:scv-linear-ode).
- Un sistema antisimmetrico mantiene un triedro ortonormale (@lem:scv-skew-orthonormal). Per $\kappa > 0$ di classe $C^1$ e $\tau$ continua esiste una curva parametrizzata per lunghezza d'arco con questa curvatura e questa torsione, unica a meno di un moto rigido proprio (@thm:scv-fundamental). $\kappa$ e $\tau$ costanti danno un'elica circolare (@cor:scv-helix-unique), mentre quelle periodiche danno una curva che si ripete per un moto rigido (@cor:scv-periodic).
- Una curva con $\tau \ne 0$ sta su una sfera esattamente quando $\rho\tau + (\rho'\sigma)' = 0$ (@thm:scv-spherical). È un'elica generalizzata esattamente quando $\tau/\kappa$ è costante (@thm:scv-lancret). Le curve di Bertrand soddisfano $a\kappa + b\tau = 1$ (@def:scv-bertrand-curve). L'evoluta di una curva piana è la curva dei suoi centri di curvatura, e la curva è un'evolvente della sua evoluta (@prop:scv-evolute-centres).
- Il metodo di Runge-Kutta sul punto e sul triedro ricostruisce una curva da $\kappa$ e $\tau$ con un errore dell'ordine di $h^4$. Senza correzione il triedro deriva come $Lh^5$ (@alg:scv-rebuild).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\kappa(s)$ | la curvatura di una curva nel parametro $s$ | @sec:scv-any-parameter |
| $\tau(s)$ | la torsione di una curva nello spazio nel parametro $s$ | @sec:scv-any-parameter |
| $\mathbf{T}(s)$ | il versore tangente di una curva regolare | @sec:scv-any-parameter |
| $\mathbf{N}(s)$ | il versore normale principale di una curva a curvatura positiva | @sec:scv-any-parameter |
| $\mathbf{B}(s)$ | il versore binormale di una curva nello spazio, prodotto vettoriale di $\mathbf{T}$ e $\mathbf{N}$ | @sec:scv-any-parameter |
