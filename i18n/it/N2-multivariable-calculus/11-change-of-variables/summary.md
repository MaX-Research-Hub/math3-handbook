---
title: Riassunto
source: content/N2-multivariable-calculus/11-change-of-variables/summary.md
source_hash: "436dfb4f"
translator: agent
reviewed_by: ""
---

- Un'applicazione di classe $C^1$ manda insiemi di contenuto nullo contenuti in un compatto in insiemi di contenuto nullo (@lem:cov-lipschitz-content-zero). Una matrice $A$ moltiplica i volumi per $|\det A|$, e $\int_{A(D)} f = |\det A| \int_D f \circ A$ (@thm:linear-change-volume). Un taglio conserva l'area, e una rotazione conserva gli integrali sui dischi.
- Un diffeomorfismo è una biiezione di classe $C^1$ tra insiemi aperti con inversa di classe $C^1$ (@def:diffeomorphism). Il suo determinante jacobiano $\det J_{\boldsymbol{\Phi}}$ non è 0 in nessun punto (@def:jacobian-determinant).
- Il teorema di cambio di variabili: $\int_{\boldsymbol{\Phi}(D)} f = \int_D (f \circ \boldsymbol{\Phi}) \, |\det J_{\boldsymbol{\Phi}}|$ per un diffeomorfismo, un compatto $D$ di Jordan misurabile e una funzione continua $f$ (@thm:change-of-variables). La dimostrazione si fonda sul fatto che cubi piccoli vanno in quasi parallelogrammi (@lem:cov-near-parallelogram). L'applicazione può non essere iniettiva, o il suo determinante può essere 0, sul bordo di $D$ (@cor:cov-boundary), ma non all'interno (@pit:cov-covering-twice).
- In coordinate polari $dA = r \, dr \, d\theta$ (@thm:polar-integral). Non dimenticare il fattore $r$ (@pit:cov-forgot-r). L'integrale di $e^{-x^2 - y^2}$ sul piano è $\pi$, quindi $\int e^{-x^2} \, dx = \sqrt\pi$ (@prop:gaussian-integral-polar).
- In coordinate cilindriche $dV = r \, dr \, d\theta \, dz$, e in coordinate sferiche $dV = \rho^2 \sin\varphi \, d\rho \, d\varphi \, d\theta$ (@thm:spherical-integral). La funzione $r^{-p}$ è integrabile vicino all'origine del piano esattamente quando $p < 2$, e $\rho^{-p}$ vicino all'origine dello spazio esattamente quando $p < 3$.
- Il volume della palla unitaria soddisfa $\omega_n = \frac{2\pi}{n} \omega_{n-2}$, quindi $\omega_n = \pi^{n/2} / \Gamma(\frac{n}{2} + 1)$ (@thm:volume-ball). È massimo per $n = 5$ e tende a 0. In alta dimensione quasi tutto il volume di un cubo si trova vicino ai vertici, e quasi tutto il volume di una palla si trova vicino alla sua superficie.
- Per una matrice simmetrica definita positiva $A$, $\int_{\mathbb{R}^n} e^{-\mathbf{x} \cdot A\mathbf{x}} \, d\mathbf{x} = \pi^{n/2} / \sqrt{\det A}$ (@prop:gaussian-integral-rn). Questo dà la costante della densità normale in $n$ dimensioni. Se $A$ non è definita positiva, l'integrale è infinito (@pit:cov-gauss-positive).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\frac{\partial(x, y)}{\partial(u, v)}$ | il determinante jacobiano dell'applicazione $(u, v) \mapsto (x, y)$, il determinante della sua matrice jacobiana | @sec:cov-theorem |
| $\omega_n$ | il volume della palla unitaria in $\mathbb{R}^n$ | @sec:cov-ball |
