---
title: Riepilogo
source: content/N7-functional-analysis/02-hilbert-spaces/summary.md
source_hash: "a3a57abc"
translator: agent
reviewed_by: ""
---

- Gli spazi $\mathbb{K}^n$, $\ell^2$, $L^2(\mu)$ e $H_0^1$ sono spazi di Hilbert. In $H_0^1$, $|f(a)| \le \sqrt{a (1 - a)} \, \lVert f \rVert$ (@prop:hilb-h01).
- Una norma viene da un prodotto scalare esattamente quando soddisfa la legge del parallelogramma (@thm:hilb-jordan-von-neumann). Le norme di $\ell^p$ per $p \ne 2$, di $c_0$ e di $C[0, 1]$ non soddisfano la legge (@ex:hilb-law-fails).
- Ogni sottospazio chiuso $M$ dà $H = M \oplus M^\perp$, e $P_M x$ è il punto di $M$ più vicino a $x$ (@thm:hilb-decomposition). Per ogni sottospazio, $(M^\perp)^\perp = \overline M$ (@prop:hilb-perp-perp). Su un sistema finito la proiezione risolve le equazioni normali (@alg:hilb-best).
- Per il teorema di Riesz-Fréchet, ogni funzionale lineare limitato è della forma $f(x) = \langle y, x \rangle$ per un unico $y$, e $\lVert f \rVert = \lVert y \rVert$ (@thm:hilb-riesz-frechet). Su $H_0^1$ la valutazione puntuale in $a$ ha come vettore la funzione a tenda $G_a$ (@ex:hilb-green).
- Un sistema ortonormale completo dà $x = \sum \langle e_i, x \rangle e_i$ e l'identità di Parseval (@thm:hilb-parseval). Ogni spazio di Hilbert ne ha uno (@prop:hilb-zorn), e uno separabile è isomorfo a $\mathbb{K}^n$ o a $\ell^2$ (@thm:hilb-separable).
- I polinomi di Legendre, le funzioni $e^{i n x}$ e le funzioni di Haar formano sistemi completi (@prop:hilb-legendre, @thm:hilb-trig-complete, @prop:hilb-haar-complete). Parseval applicato a $x$ dà $\sum 1/n^2 = \pi^2/6$ (@prop:hilb-basel).
- Per il teorema di Lax-Milgram, $-u'' + u = f$ con $u(0) = u(1) = 0$ ha una e una sola soluzione debole in $H_0^1$ (@thm:hilb-lax-milgram). L'errore di Galerkin è al più $C / \alpha$ volte l'errore migliore (@prop:hilb-galerkin).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $H_0^1$ | lo spazio delle funzioni assolutamente continue $f$ su $[0, 1]$ con $f' \in L^2$ e $f(0) = f(1) = 0$, con il prodotto scalare delle derivate | @sec:hilb-examples |
| $M^\perp$ | il complemento ortogonale di un sottospazio $M$, l'insieme dei vettori ortogonali a ogni vettore di $M$ | @sec:hilb-projection |
| $P_M$ | la proiezione ortogonale su un sottospazio chiuso $M$, che manda $x$ nel suo punto più vicino in $M$ | @sec:hilb-projection |
| $P_n$ | il polinomio di Legendre di grado $n$, con $P_n(1) = 1$ | @sec:hilb-orthonormal |
| $\psi_{j,k}$ | la funzione di Haar di livello $j$ e posizione $k$, uguale a $2^{j/2}$ e $-2^{j/2}$ sulle due metà di $[k 2^{-j}, (k + 1) 2^{-j})$ | @sec:hilb-fourier |
