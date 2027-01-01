---
title: Riepilogo
source: content/C1-numerical-analysis/08-iterative-methods/summary.md
source_hash: "886e94e3"
translator: agent
reviewed_by: ""
---

- Il problema modello è il laplaciano discreto a cinque punti su una griglia $m \times m$ (@def:itm-discrete-laplacian). I suoi autovalori sono $\frac{4}{h^{2}} (\sin^{2} \frac{k\pi h}{2} + \sin^{2} \frac{l\pi h}{2})$, con autovettori sinusoidali, e $\kappa_2 \approx 4/(\pi^{2} h^{2})$ (@prop:itm-laplacian-eigen).
- Uno splitting $A = M - N$ (@def:itm-splitting) dà l'iterazione $x_{k + 1} = x_k + M^{-1}(b - A x_k)$, con errore $e_k = G^{k} e_0$, $G = M^{-1} N$. Converge per ogni dato iniziale esattamente quando $\rho(G) < 1$ (@thm:itm-splitting-converges).
- Jacobi ($M = D$, @def:itm-jacobi) converge per matrici strettamente diagonalmente dominanti per righe (@thm:itm-jacobi-dominant). Gauss-Seidel ($M = D - L$, @def:itm-gauss-seidel) converge per matrici simmetriche definite positive (@prop:itm-gauss-seidel-spd). Per il problema modello i loro raggi spettrali sono $\cos \pi h$ e $\cos^{2} \pi h$ (@prop:itm-model-rates), quindi entrambi richiedono $O(h^{-2})$ passi.
- SOR (@def:itm-sor) moltiplica per $\omega$ la correzione di Gauss-Seidel. Può convergere solo per $0 < \omega < 2$ (@prop:itm-kahan-bound), e converge per matrici simmetriche definite positive (@thm:itm-ostrowski-reich). Per il problema modello $\omega_{\mathrm{opt}} = 2/(1 + \sin \pi h)$ dà $\rho \approx 1 - 2\pi h$ (@prop:itm-optimal-omega), quindi $O(h^{-1})$ passi.
- Se $A$ è simmetrica definita positiva, risolvere $Ax = b$ significa minimizzare $f(x) = \frac{1}{2} x^{\mathsf T} A x - b^{\mathsf T} x$, e $f(y) - f(x^{*}) = \frac{1}{2} \lVert y - x^{*} \rVert_A^{2}$ (@prop:itm-quadratic). La discesa più ripida (@def:itm-steepest-descent) riduce l'errore in norma $A$ di un fattore $(\kappa - 1)/(\kappa + 1)$ a ogni passo (@thm:itm-descent-rate), e procede a zigzag.
- Il metodo del gradiente coniugato minimizza l'errore in norma $A$ sullo spazio di Krylov, per cui $\lVert e_k \rVert_A \le \min_{p(0) = 1} \max_i \lvert p(\lambda_i) \rvert \, \lVert e_0 \rVert_A$ (@prop:itm-cg-polynomial). Termina in $d$ passi con $d$ autovalori distinti (@cor:itm-cg-distinct), e la stima di Chebyshev $2((\sqrt{\kappa} - 1)/(\sqrt{\kappa} + 1))^{k}$ (@thm:itm-cg-chebyshev) dà circa $\frac{1}{2} \sqrt{\kappa} \ln(2/\varepsilon)$ passi.
- Un precondizionatore $M$ (@def:itm-preconditioner) è una matrice simmetrica definita positiva facile da invertire, che raggruppa gli autovalori di $M^{-1} A$. Il gradiente coniugato precondizionato richiede solo di risolvere sistemi con $M$ e soddisfa la stima con $\kappa(M^{-1} A)$ (@prop:itm-pcg). GMRES (@def:itm-gmres) minimizza il residuo sullo spazio di Krylov per sistemi non simmetrici.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $h$ | il passo della griglia $1/(m + 1)$ del problema modello | @sec:itm-model |
| $\rho(G)$ | il raggio spettrale di una matrice di iterazione | @sec:itm-splitting |
| $\omega$ | il parametro di rilassamento del SOR | @sec:itm-sor |
| $\lVert v \rVert_A$ | la norma A $(v^{\mathsf T} A v)^{1/2}$ | @sec:itm-descent |
| $\mathcal{P}_k$ | i polinomi di grado al più $k$ con $p(0) = 1$ | @sec:itm-cg |
