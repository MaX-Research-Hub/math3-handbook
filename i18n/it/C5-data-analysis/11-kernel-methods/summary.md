---
title: Riepilogo
source: content/C5-data-analysis/11-kernel-methods/summary.md
source_hash: "8fe52775"
translator: agent
reviewed_by: ""
---

- Un metodo che usa i dati solo attraverso prodotti scalari si può svolgere in uno spazio delle caratteristiche con il kernel $k(x, y) = \langle \varphi(x), \varphi(y) \rangle$ (@sec:krn-opening).
- Un kernel definito positivo è una funzione simmetrica le cui matrici di Gram sono semidefinite positive (@def:krn-kernel). Somme, prodotti e limiti di kernel sono kernel (@thm:krn-schur, @prop:krn-closure), così come il kernel gaussiano (@prop:krn-gaussian).
- Ogni kernel definito positivo ha esattamente un RKHS, in cui $f(x) = \langle f, k(\cdot, x) \rangle$ (@def:krn-rkhs, @thm:krn-moore-aronszajn). La norma controlla i valori della funzione (@prop:krn-evaluation).
- Un adattamento penalizzato in un RKHS ha i suoi punti di minimo tra le somme $\sum_i \alpha_i k(\cdot, x_i)$ (@thm:krn-representer). La regressione ridge kernel ha $\alpha = (K + \lambda I)^{-1} y$ (@prop:krn-ridge, @alg:krn-ridge).
- La macchina a vettori di supporto con margine morbido minimizza la perdita a cerniera più $\frac12 \lVert f \rVert^2$. Il suo duale è quello di C4 con la matrice di Gram al posto dei prodotti scalari (@thm:krn-svm-dual), e SMO lo risolve (@alg:krn-svm-smo).
- Le componenti principali kernel sono gli autovettori della matrice di Gram centrata $J K J$ (@def:krn-kpca, @prop:krn-centring).
- Le caratteristiche casuali di Fourier danno $\mathbb{E} \langle z(x), z(y) \rangle = k(x, y)$ per il kernel gaussiano, con la stima dell'errore $2 \exp(-D \varepsilon^2 / 8)$ per una coppia (@thm:krn-random-features).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\varphi$ | una mappa delle caratteristiche in uno spazio con prodotto scalare | @sec:krn-opening |
| $k(x, y)$ | un kernel definito positivo | @sec:krn-kernels |
| $K$ | la matrice di Gram $(k(x_i, x_j))$ dei dati | @sec:krn-kernels |
| $\sigma$ | l'ampiezza del kernel gaussiano | @sec:krn-kernels |
| $\mathcal{H}_k$ | l'RKHS del kernel $k$ | @sec:krn-rkhs |
| $\lambda$ | la penalità della regressione ridge kernel | @sec:krn-representer |
| $C$ | il limite sui moltiplicatori della macchina a vettori di supporto | @sec:krn-svm |
| $K_c$ | la matrice di Gram centrata $J K J$ | @sec:krn-kpca |
| $z(x)$ | le caratteristiche casuali di Fourier di $x$ | @sec:krn-random-features |
