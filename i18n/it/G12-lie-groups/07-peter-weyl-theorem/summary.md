---
title: Riepilogo
source: content/G12-lie-groups/07-peter-weyl-theorem/summary.md
source_hash: "855acafa"
translator: agent
reviewed_by: ""
---

- I coefficienti matriciali di rappresentazioni irriducibili diverse sono ortogonali, e quelli di $V$ hanno media quadratica $\lVert v \rVert^2\lVert w \rVert^2/d_V$ (@thm:pewe-orthogonality).
- Il carattere determina una rappresentazione a meno di isomorfismo (@cor:pewe-characters).
- L'operatore $h \mapsto k * h$ con $k$ continua è compatto e commuta con le traslazioni $R_a$ (@lem:pewe-compact). I suoi autospazi per autovalori $\ne 0$ sono formati da coefficienti matriciali.
- I coefficienti matriciali generano un sottospazio denso di $C(G)$ e di $L^2(G)$ (@thm:pewe-peter-weyl).
- Un gruppo di Lie compatto è un gruppo chiuso di matrici unitarie (@cor:pewe-faithful). Un gruppo compatto senza sottogruppi piccoli è un gruppo di Lie (@cor:pewe-compact-lie).
- $f = \sum_V d_V \, f * \chi_V$ in $L^2(G)$ (@thm:pewe-plancherel), e uniformemente per $f$ liscia su un gruppo di Lie (@prop:pewe-smooth-series). I caratteri costituiscono una base ortonormale delle funzioni di classe (@cor:pewe-class-functions).
- Una rappresentazione unitaria di un gruppo compatto è una somma ortogonale di rappresentazioni irriducibili di dimensione finita (@thm:pewe-unitary).
- $V$ compare in $L^2(G/H)$ tante volte quanto la dimensione di $V^H$ (@thm:pewe-frobenius).
- Dopo $n$ passi di un passeggio invariante per coniugio la distanza dalla misura di Haar è al più $\frac12\big( \sum_{V \ne 1} d_V^2|r_V|^{2n} \big)^{1/2}$ (@thm:pewe-random-walk).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $d_V$, $\chi_V$ | la dimensione e il carattere di $V$ | @sec:pewe-orthogonality |
| $\varphi_{v,w}$ | il coefficiente matriciale $\langle v, gw \rangle$ | @sec:pewe-orthogonality |
| $\mathcal{M}(V)$ | lo spazio generato dai coefficienti matriciali di $V$ | @sec:pewe-orthogonality |
| $\mathcal{R}(G)$ | l'algebra delle funzioni rappresentative | @sec:pewe-orthogonality |
| $\widehat{G}$ | l'insieme delle classi di rappresentazioni irriducibili di $G$ | @sec:pewe-orthogonality |
| $L_a$, $R_a$ | le traslazioni $h(a^{-1}g)$ e $h(ga)$ | @sec:pewe-convolution |
| $f * h$ | la convoluzione su $G$ | @sec:pewe-convolution |
| $T_k$ | l'operatore $h \mapsto k * h$ | @sec:pewe-convolution |
| $\hat f(V)$ | il coefficiente di Fourier di $f$, un'applicazione lineare di $V$ | @sec:pewe-plancherel |
| $\operatorname{Hom}_G(V, H)$ | lo spazio delle applicazioni $G$-equivarianti $V \to H$ | @sec:pewe-unitary |
| $\operatorname{Ind}_H^G$ | la rappresentazione indotta, come in $\operatorname{Ind}_H^G E$ | @sec:pewe-frobenius |
| $\mu_n$ | la legge del passeggio dopo $n$ passi | @sec:pewe-random-walk |
| $r_V$ | il fattore di un passo del passeggio su $V$ | @sec:pewe-random-walk |
| $d_{TV}(\mu_n, \mu_G)$ | la distanza in variazione totale | @sec:pewe-random-walk |
