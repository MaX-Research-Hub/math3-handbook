---
title: Riepilogo
source: content/N8-fourier-analysis/07-poisson-summation/summary.md
source_hash: "124082c9"
translator: agent
reviewed_by: ""
---

- La periodizzazione $f_{\mathrm{per}}(x) = \sum_n f(x + n)$ di $f \in L^1(\mathbb{R})$ (@def:psum-periodization) ha coefficienti di Fourier $\hat f(k)$ (@prop:psum-periodization-coefficients). Il nucleo del calore sulla circonferenza è una gaussiana periodizzata, quindi è positivo (@prop:psum-heat-positive).
- La formula di somma di Poisson $\sum_n f(n) = \sum_k \hat f(k)$ vale quando $f$ è continua e $f$ e $\hat f$ decrescono più in fretta di $\frac{1}{|x|}$ per una potenza (@thm:psum-poisson). Dà $\sum_n \frac{1}{1 + n^2} = \pi \coth \pi$ (@prop:psum-coth), e può non valere senza il decadimento (@ex:psum-failure).
- Per un reticolo $L$ con reticolo duale $L^*$ (@def:psum-lattice-dual), $\sum_{v \in L} f(v) = \frac{1}{\operatorname{vol}(L)} \sum_{w \in L^*} \hat f(w)$ (@thm:psum-lattice).
- La funzione theta soddisfa $\vartheta(\frac1t) = \sqrt t \, \vartheta(t)$ (@thm:psum-theta), anche con due variabili complesse (@prop:psum-theta-two). Quindi per calcolarla bastano al più sette termini (@alg:psum-theta).
- La somma di Gauss quadratica è $G(N) = \frac{(1 + i)(1 + i^{-N})}{2} \sqrt N$ (@prop:psum-gauss-sum).
- Una funzione a banda limitata su $[-\frac W2, \frac W2]$ (@def:psum-band-limited) è la somma di $f(\frac nW) \operatorname{sinc}(Wx - n)$ (@thm:psum-sampling). Con meno campioni le frequenze $\xi + kW$ si confondono tra loro (@cor:psum-aliasing).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $f_{\mathrm{per}}$ | la periodizzazione di $f$, la somma di $f(x + n)$ sugli interi $n$ | @sec:psum-periodization |
| $\operatorname{vol}(L)$ | il volume di una cella di un reticolo $L$ | @sec:psum-formula |
| $L^*$ | il reticolo duale di $L$, i vettori $w$ tali che $w \cdot v$ sia intero per ogni $v$ in $L$ | @sec:psum-formula |
| $\vartheta(t)$ | la funzione theta, la somma di $e^{-\pi n^2 t}$ sugli interi $n$ | @sec:psum-theta |
| $G(N)$ | la somma di Gauss quadratica, la somma di $e^{2\pi i n^2/N}$ su $n \bmod N$ | @sec:psum-zeta |
| $\operatorname{sinc}(u)$ | la funzione $\sin(\pi u)/(\pi u)$, con valore 1 in 0 | @sec:psum-sampling |
