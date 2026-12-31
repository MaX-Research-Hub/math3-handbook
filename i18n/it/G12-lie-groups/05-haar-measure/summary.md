---
title: Riepilogo
source: content/G12-lie-groups/05-haar-measure/summary.md
source_hash: "4abd2590"
translator: agent
reviewed_by: ""
---

- Ogni gruppo di Lie ammette una misura di Haar sinistra, data da una forma invarianti a sinistra, e è unica a meno di un fattore (@thm:lhaa-haar).
- $\Delta_G(g) = |\det\operatorname{Ad}(g^{-1})|$ confronta le misure sinistra e destra (@prop:lhaa-modular). I gruppi compatti, semisemplici, connessi nilpotenti e quelli discreti sono unimodulari (@prop:lhaa-unimodular).
- In coordinate del primo tipo la densità è $|\det\beta(\operatorname{ad} X)|$ con $\beta(z) = (1 - e^{-z})/z$ (@prop:lhaa-exp-density).
- $G/H$ ammette una misura invariante esattamente quando $\Delta_G = \Delta_H$ su $H$. Allora $\int_G = \int_{G/H}\int_H$ (@thm:lhaa-quotient-measure).
- Una rappresentazione di un gruppo compatto ammette un prodotto scalare invariante (@thm:lhaa-averaging), e è somma di rappresentazioni irriducibili (@cor:lhaa-complete-reducibility). Un gruppo compatto di matrici è coniugato a un gruppo di matrici ortogonali (@prop:lhaa-orthogonal).
- Le algebre dei gruppi compatti sono quelle dotate di un prodotto scalare invariante: un centro più un ideale con forma di Killing definita negativa (@thm:lhaa-compact-algebra).
- Il processo di Gram-Schmidt applicato a elementi normali produce $\mu_{O(n)}$ (@prop:lhaa-qr), e lo fa anche una catena di riflessioni (@alg:lhaa-subgroup). Un vettore normale in $\mathbb{R}^4$ fornisce una rotazione casuale (@alg:lhaa-random-rotation).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R(\mathbf{n}, \theta)$ | la rotazione attorno a $\mathbf{n}$ dell'angolo $\theta$ | @sec:lhaa-opening |
| $\lvert\omega\rvert$ | la misura di una forma $\omega$ di grado massimo | @sec:lhaa-existence |
| $\mu_G$, $dg$ | una misura di Haar sinistra su $G$ | @sec:lhaa-existence |
| $\Delta_G$ | la funzione modulare di $G$ | @sec:lhaa-modular |
| $j(X)$ | la densità di $\mu_G$ in coordinate del primo tipo | @sec:lhaa-formulas |
| $f^H$ | l'integrale di $f$ sulle classi laterali $gH$ | @sec:lhaa-quotients |
| $\ell(p, \varphi)$ | la retta $x_1\cos\varphi + x_2\sin\varphi = p$ | @sec:lhaa-quotients |
| $V^G$ | i vettori inarianti di una rappresentazione $V$ di $G$ | @sec:lhaa-averaging |
