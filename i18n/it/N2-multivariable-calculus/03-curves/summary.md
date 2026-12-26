---
title: Riepilogo
source: content/N2-multivariable-calculus/03-curves/summary.md
source_hash: "e2d0e29c"
translator: agent
reviewed_by: ""
---

- Una curva parametrizzata è un'applicazione continua $\boldsymbol{\gamma}$ da un intervallo a $\mathbb{R}^n$. La sua velocità $\boldsymbol{\gamma}'$ è la derivata coordinata per coordinata, e la sua velocità scalare è $\lVert \boldsymbol{\gamma}' \rVert$ (@def:parametrized-curve, @def:cur-velocity). Una curva di classe $C^1$ è regolare se la sua velocità non è mai $\mathbf{0}$ (@def:regular-curve).
- La lunghezza d'arco $L(\boldsymbol{\gamma})$ è l'estremo superiore delle lunghezze dei poligoni inscritti (@def:arc-length). Un raffinamento rende un poligono più lungo, e le lunghezze si sommano su intervalli adiacenti (@prop:cur-length-additive).
- Una curva di classe $C^1$ ha lunghezza $\int_a^b \lVert \boldsymbol{\gamma}'(t) \rVert \, dt$ (@thm:arc-length-integral). La dimostrazione usa $\lVert \int \mathbf{f} \rVert \le \int \lVert \mathbf{f} \rVert$ (@lem:cur-integral-norm) e la continuità uniforme di $\boldsymbol{\gamma}'$. Una curva continua come $(t, t\sin(1/t))$ può avere lunghezza infinita (@ex:cur-non-rectifiable).
- I poligoni inscritti con $m$ passi uguali hanno un errore dell'ordine di $h^2$, e la regola di Simpson applicata alla velocità scalare ha un errore dell'ordine di $h^4$ (@alg:arc-length).
- Una riparametrizzazione non cambia la lunghezza (@prop:cur-length-invariant). Ogni curva regolare ammette una riparametrizzazione per lunghezza d'arco, cioè a velocità unitaria (@thm:arc-length-parametrization).
- La curvatura di una curva a velocità unitaria è $\kappa = \lVert \mathbf{T}' \rVert$ (@def:curvature). Per qualsiasi parametro, $\kappa = \lVert \boldsymbol{\gamma}' \times \boldsymbol{\gamma}'' \rVert / \lVert \boldsymbol{\gamma}' \rVert^3$, e nel piano $\kappa = |x'y'' - y'x''| / (x'^2 + y'^2)^{3/2}$ (@prop:curvature-plane-formula). Una circonferenza di raggio $r$ ha curvatura $1/r$.
- La circonferenza osculatrice ha raggio $1/\kappa$ e il suo centro sta sulla normale, dal lato verso cui la curva si piega (@def:osculating-circle).
- Una curva nello spazio con $\kappa > 0$ ha il triedro di Frenet $\mathbf{T}, \mathbf{N}, \mathbf{B}$ (@def:frenet-frame) e la torsione $\tau$ con $\mathbf{B}' = -\tau\mathbf{N}$ (@def:torsion). Le equazioni di Frenet sono $\mathbf{T}' = \kappa\mathbf{N}$, $\mathbf{N}' = -\kappa\mathbf{T} + \tau\mathbf{B}$ e $\mathbf{B}' = -\tau\mathbf{N}$ (@thm:frenet-equations). Un'elica ha curvatura e torsione costanti, e una curva con $\tau = 0$ sta in un piano (@prop:cur-torsion-zero-planar).
- Il punto $(\cos t, \sin t)$ si muove con velocità unitaria, quindi l'arco da $(1, 0)$ a $(\cos\theta, \sin\theta)$ ha lunghezza $\theta$, e la circonferenza unitaria è lunga $2\pi$ (@prop:circle-arc-length).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\ell(\boldsymbol{\gamma}, P)$ | la lunghezza del poligono inscritto in una curva con vertici nei punti di una partizione $P$ | @sec:cur-arc-length |
| $L(\boldsymbol{\gamma})$ | la lunghezza d'arco di una curva, l'estremo superiore delle lunghezze dei poligoni inscritti | @sec:cur-arc-length |
| $\kappa(s)$ | la curvatura di una curva nel parametro $s$ | @sec:cur-curvature |
| $\mathbf{T}(s)$ | il versore tangente di una curva regolare | @sec:cur-frenet |
| $\mathbf{N}(s)$ | il versore normale principale di una curva a curvatura positiva | @sec:cur-frenet |
| $\mathbf{B}(s)$ | il versore binormale di una curva nello spazio, il prodotto vettoriale tra $\mathbf{T}$ e $\mathbf{N}$ | @sec:cur-frenet |
| $\tau(s)$ | la torsione di una curva nello spazio nel parametro $s$ | @sec:cur-frenet |
