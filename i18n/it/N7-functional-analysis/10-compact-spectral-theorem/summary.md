---
title: Riepilogo
source: content/N7-functional-analysis/10-compact-spectral-theorem/summary.md
source_hash: "4c5a8d18"
translator: agent
reviewed_by: ""
---

- Un operatore compatto autoaggiunto ha $\lVert T \rVert$ oppure $-\lVert T \rVert$ come autovalore (@prop:cst-norm-eigenvalue). Ha quindi una successione ortonormale di autovettori con $T x = \sum_n \mu_n \langle e_n, x \rangle e_n$ e $\mu_n \to 0$ (@thm:cst-spectral). Su uno spazio separabile esiste un sistema completo di autovettori (@cor:cst-eigenbasis).
- Gli autovalori positivi sono massimi di minimi del quoziente di Rayleigh (@prop:cst-rayleigh-bound, @thm:cst-min-max). Le minorazioni di Rayleigh-Ritz vengono da un problema matriciale su un sottospazio (@alg:cst-rayleigh-ritz).
- Le funzioni agiscono sugli autovalori (@eq:cst-function) e un operatore positivo ha un'unica radice quadrata positiva (@prop:cst-square-root). I valori singolari $s_n(T)$ sono le radici quadrate degli autovalori di $T^* T$ (@def:cst-singular-values) e danno lo sviluppo di Schmidt (@thm:cst-schmidt).
- Un operatore di Hilbert-Schmidt soddisfa $\sum_n \lVert T u_n \rVert^2 < \infty$ (@def:cst-hilbert-schmidt). È compatto, con $\lVert T \rVert_{\mathrm{HS}}^2 = \sum_n s_n^2$ (@prop:cst-hs-compact). Su $L^2[0, 1]$ questi sono gli operatori integrali con nuclei quadraticamente integrabili (@thm:cst-hilbert-schmidt-kernel).
- La serie di autofunzioni di un nucleo di Mercer (@def:cst-positive-kernel) converge uniformemente e la somma degli autovalori è l'integrale della diagonale (@thm:cst-mercer). Un operatore con $\sum_n s_n < \infty$ è di classe traccia (@def:cst-trace-class).
- L'equazione $f - \lambda T f = g$ si risolve tramite autofunzioni, con una condizione quando $1/\lambda$ è un autovalore (@thm:cst-hilbert-schmidt-solution). La corda ha $N(t) = \lfloor \sqrt t/\pi \rfloor$ autovalori che non superano $t$ (@prop:cst-weyl-string).
- L'operatore di Green di un problema di Sturm-Liouville regolare è compatto e autoaggiunto su $L^2_w$, quindi le autofunzioni sono complete (@prop:cst-sturm-liouville) e vale la formula min-max di N4 (@prop:cst-strm-minmax).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mu_n$, $e_n$ | gli autovalori non nulli di un operatore compatto autoaggiunto e gli autovettori ortonormali | @sec:cst-theorem |
| $R_T(x)$ | il quoziente di Rayleigh $\langle x, T x \rangle / \langle x, x \rangle$ | @sec:cst-min-max |
| $\mu_n^{+}$, $e_n^+$ | gli autovalori positivi in ordine decrescente e i loro autovettori | @sec:cst-min-max |
| $f(T)$ | una funzione di un operatore compatto autoaggiunto | @sec:cst-functions |
| $s_n(T)$ | i valori singolari di un operatore compatto | @sec:cst-functions |
| $\tilde e_n$ | i vettori $T e_n / s_n$ dello sviluppo di Schmidt | @sec:cst-functions |
| $\lVert T \rVert_{\mathrm{HS}}$ | la norma di Hilbert-Schmidt | @sec:cst-hilbert-schmidt |
| $\operatorname{tr} T$ | la traccia di un operatore positivo di classe traccia | @sec:cst-mercer |
| $N(t)$ | il numero di autovalori $\lambda \le t$ | @sec:cst-integral-equations |
| $T_G$ | l'operatore di Green di un problema di Sturm-Liouville | @sec:cst-link-n4 |
| $L^2_w$ | $L^2[a, b]$ con il peso $w$ | @sec:cst-link-n4 |
| $D(y, z)$ | la forma dell'energia di un problema di Sturm-Liouville | @sec:cst-link-n4 |
