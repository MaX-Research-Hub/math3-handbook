---
title: Riepilogo
source: content/N8-fourier-analysis/01-fourier-series/summary.md
source_hash: "f3579d62"
translator: agent
reviewed_by: ""
---

- Una funzione di periodo $2\pi$ è una funzione sulla circonferenza $\mathbb{T}$, e la misura $d\theta / 2\pi$ ha massa $1$. La traslazione è continua in $L^p(\mathbb{T})$ per $1 \le p < \infty$ (@lem:fser-translation).
- I coefficienti $\hat f(n) = \frac{1}{2\pi} \int f(\theta) e^{-i n \theta} \, d\theta$ sono definiti per $f \in L^1(\mathbb{T})$, e $|\hat f(n)| \le \lVert f \rVert_1$ (@def:fser-fourier-coefficient). Il nucleo di Poisson ha coefficienti $r^{|n|}$ (@prop:fser-poisson-coefficients). Una trasformata discreta di Fourier ricava i coefficienti dai campioni (@alg:fser-coefficients).
- La traslazione moltiplica $\hat f(n)$ per $e^{-i n a}$, e la modulazione con $e_k$ lo trasla in $\hat f(n - k)$ (@prop:fser-symmetries).
- La derivata moltiplica i coefficienti per $i n$ (@prop:fser-derivative). Per una funzione di classe $C^k$ si ha $|n|^k \hat f(n) \to 0$ (@prop:fser-decay). Un salto dà un decadimento dell'ordine $1/n$ e un punto angoloso dell'ordine $1/n^2$ (@ex:fser-jumps), e la variazione limitata $V$ dà $|\hat f(n)| \le V/(\pi |n|)$ (@prop:fser-bounded-variation).
- Per il lemma di Riemann-Lebesgue, $\hat f(n) \to 0$ per ogni $f \in L^1(\mathbb{T})$ (@thm:fser-riemann-lebesgue), ma il decadimento può essere lento quanto si vuole (@ex:fser-slow-decay).
- La convoluzione sulla circonferenza soddisfa $\lVert f * g \rVert_1 \le \lVert f \rVert_1 \lVert g \rVert_1$ e $\widehat{f * g}(n) = \hat f(n) \hat g(n)$, e $f * g$ è continua quando $g$ è limitata (@thm:fser-convolution). La somma parziale è $S_N f = D_N * f$ (@eq:fser-partial-sum-kernel).
- Due funzioni di $L^1(\mathbb{T})$ con gli stessi coefficienti sono uguali quasi ovunque (@thm:fser-uniqueness). Se i coefficienti sono sommabili, $S_N f$ converge uniformemente a $f$ (@thm:fser-absolute-convergence), e per $f \in C^1(\mathbb{T})$ con $f'$ di classe $C^1$ a tratti l'errore è al più $2 \lVert f'' \rVert_1 / N$ (@cor:fser-c2-convergence).
- L'onda triangolare dà $\sum_{k \text{ dispari}} 1/k^2 = \pi^2/8$ e $\sum 1/n^2 = \pi^2/6$ (@cor:fser-odd-squares), e $\sum_{k \ge 1} \cos(k x)/k^2 = \pi^2/6 - \pi x/2 + x^2/4$ su $[0, 2\pi]$ (@prop:fser-cosine-series).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $e_n$ | l'onda $e^{i n \theta}$ sulla circonferenza, per un intero $n$ | @sec:fser-examples |
| $\mathbb{T}$ | la circonferenza $\mathbb{R}/2\pi\mathbb{Z}$, con la misura $d \theta/2 \pi$ di massa 1 | @sec:fser-circle |
| $\hat f(n)$ | l'$n$-esimo coefficiente di Fourier di $f$, $\frac{1}{2\pi}$ volte l'integrale di $f(\theta) e^{-i n \theta}$ su $[-\pi, \pi]$ | @sec:fser-coefficients |
| $S_N f$ | la somma parziale di ordine $N$ della serie di Fourier di $f$, la somma di $\hat f(n) e_n$ per $\lvert n \rvert \le N$ | @sec:fser-coefficients |
| $P_r$ | il nucleo di Poisson, con coefficienti $r^{\lvert n \rvert}$ per $0 \le r < 1$ | @sec:fser-coefficients |
| $f * g$ | la convoluzione sulla circonferenza, $(1/2 \pi)$ volte l'integrale di $f(\theta - \varphi) g(\varphi) \, d\varphi$ | @sec:fser-convolution |
