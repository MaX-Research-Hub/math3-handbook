---
title: Riepilogo
source: content/C1-numerical-analysis/09-eigenvalue-computation/summary.md
source_hash: "6b3f3b7a"
translator: agent
reviewed_by: ""
---

- Un autovalore semplice ha numero di condizionamento $\kappa(\lambda) = \lVert y \rVert \lVert x \rVert / \lvert y^{*} x \rvert$ (@def:evc-eigenvalue-condition) e una perturbazione $E$ lo sposta di $y^{*} E x / y^{*} x + O(\lVert E \rVert^{2})$ (@prop:evc-condition-first-order). Per matrici normali $\kappa = 1$. Un blocco di Jordan di dimensione $n$ trasforma una perturbazione $\varepsilon$ in uno spostamento dell'ordine di $\varepsilon^{1/n}$ (@prop:evc-jordan-perturbation).
- Il metodo delle potenze converge all'autovettore dominante con fattore $\lvert \lambda_2 / \lambda_1 \rvert$ (@thm:evc-power-rate). Per una matrice simmetrica il quoziente di Rayleigh ha errore $(\lambda_{\max} - \lambda_{\min}) \sin^{2} \theta$, quindi converge con il quadrato di quel fattore (@thm:evc-rayleigh-symmetric).
- L'iterazione inversa con shift $\sigma$ converge con fattore $\lvert \lambda_j - \sigma \rvert / \lvert \lambda_k - \sigma \rvert$ (@prop:evc-inverse-rate) e la risoluzione di sistemi quasi singolari è innocua. L'iterazione del quoziente di Rayleigh converge cubicamente per matrici simmetriche (@thm:evc-rqi-cubic).
- L'algoritmo QR è l'iterazione simultanea che parte dall'identità: $A^{k} = \bar Q_k \bar R_k$ e $A_k = \bar Q_k^{\mathsf T} A \bar Q_k$ (@thm:evc-qr-simultaneous). Sulla forma di Hessenberg, con deflazione e shift di Wilkinson (@def:evc-wilkinson-shift), richiede pochi passi per autovalore, circa $10 n^{3}$ flop per tutti.
- Per una matrice tridiagonale simmetrica il conteggio di Sturm $\nu(x)$, cioè il numero di pivot negativi di $T - xI$, è il numero di autovalori minori di $x$ (@thm:evc-sturm-count), e la bisezione trova un autovalore in $O(n)$ flop per bit. Il metodo di Jacobi riduce $\operatorname{off}(A)^{2}$ di $2 a_{pq}^{2}$ per ogni rotazione (@prop:evc-jacobi-off).
- Le radici di un polinomio sono gli autovalori della sua matrice compagna (@prop:evc-companion) e i nodi di Gauss sono gli autovalori della matrice di Jacobi dei polinomi ortogonali.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\kappa(\lambda)$ | il numero di condizionamento di un autovalore semplice | @sec:evc-conditioning |
| $R(x)$ | il quoziente di Rayleigh $x^{\mathsf T} A x / x^{\mathsf T} x$ | @sec:evc-power |
| $\operatorname{off}(A)$ | la radice quadrata della somma dei quadrati degli elementi di una matrice fuori dalla diagonale | @sec:evc-sturm |
| $\nu(x)$ | il conteggio di Sturm, il numero di autovalori minori di $x$ | @sec:evc-sturm |
