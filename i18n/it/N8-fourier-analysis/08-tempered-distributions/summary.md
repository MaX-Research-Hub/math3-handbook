---
title: Riepilogo
source: content/N8-fourier-analysis/08-tempered-distributions/summary.md
source_hash: "9fff5f54"
translator: agent
reviewed_by: ""
---

- Una distribuzione temperata è un funzionale lineare su $\mathcal{S}(\mathbb{R}^n)$ con una maggiorazione data da una $q_N$ (@def:tdis-tempered). Le funzioni con maggiorazioni polinomiali, le misure e $\operatorname{pv} \frac1x$ sono esempi (@prop:tdis-examples), mentre $e^x$ non lo è.
- Derivate, prodotti e traslazioni si spostano sulla funzione test (@prop:tdis-operations), e $T * \varphi$ è una funzione a crescita temperata (@prop:tdis-convolution-smooth).
- La trasformata $\hat T(\varphi) = T(\hat \varphi)$ coincide con quelle su $L^1$ e $L^2$ (@prop:tdis-agreement). È un omeomorfismo debole\* di $\mathcal{S}'(\mathbb{R}^n)$ (@thm:tdis-isomorphism), ed è unitaria su $L^2$ (@thm:tdis-l2-restriction).
- $\hat \delta_a = e^{-2\pi i a \cdot \xi}$ e $\hat 1 = \delta$ (@prop:tdis-delta-transform), e $\widehat{\operatorname{sgn}} = \frac{1}{\pi i} \operatorname{pv} \frac1\xi$ (@prop:tdis-principal-value).
- Il pettine di $L$ ha trasformata $\frac{1}{\operatorname{vol}(L)} \delta_{L^*}$ (@thm:tdis-comb). Le distribuzioni periodiche sono le serie di Fourier con coefficienti a crescita polinomiale (@prop:tdis-periodic).
- $H^s(\mathbb{R}^n)$ è definito dal peso $(1 + |\xi|^2)^s$. Contiene $\delta$ esattamente per $s < -\frac n2$ (@prop:tdis-delta-sobolev), e i suoi elementi sono di classe $C^k$ per $s > \frac n2 + k$ (@thm:tdis-sobolev-embedding).
- La divisione per $P(\xi)$ dà soluzioni fondamentali, come $\frac{e^{-|x|}}{4\pi|x|}$ per $1 - \Delta$ su $\mathbb{R}^3$ (@prop:tdis-helmholtz). Ogni distribuzione temperata è una derivata di una funzione continua a crescita polinomiale (@thm:tdis-structure).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathcal{S}'(\mathbb{R}^n)$ | lo spazio delle distribuzioni temperate | @sec:tdis-definition |
| $q_N$ | la somma delle seminorme di Schwartz fino a $N$ | @sec:tdis-definition |
| $T * \varphi$ | la convoluzione con una funzione di Schwartz | @sec:tdis-operations |
| $\hat T$ | la trasformata di Fourier di $T$ | @sec:tdis-fourier |
| $\delta_L$ | il pettine di Dirac del reticolo $L$ | @sec:tdis-comb |
| $c_n(T)$ | il coefficiente di Fourier di una distribuzione periodica | @sec:tdis-comb |
| $H^s(\mathbb{R}^n)$ | lo spazio di Sobolev di ordine $s$ | @sec:tdis-sobolev |
