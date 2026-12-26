---
title: Riepilogo
source: content/N8-fourier-analysis/10-pontryagin-duality/summary.md
source_hash: "9e0905d6"
translator: agent
reviewed_by: ""
---

- Un gruppo LCA (@def:pont-lca) ha una misura di Haar, e $L^1(G)$ è un'algebra di Banach commutativa, con unità esattamente quando $G$ è discreto (@prop:pont-l1-algebra).
- Il gruppo duale $\hat G$ è formato dai caratteri, con la topologia compatto-aperta (@def:pont-dual). È un gruppo LCA ed è anche lo spazio dei caratteri dell'algebra $L^1(G)$ (@prop:pont-gelfand).
- $\mathbb{R}$ e i gruppi finiti sono isomorfi ai loro duali, mentre $\mathbb{T}$ e $\mathbb{Z}$ si scambiano (@thm:pont-dual-examples). I gruppi compatti hanno duali discreti e viceversa (@thm:pont-compact-discrete), e i prodotti si trasformano in prodotti (@prop:pont-dual-product).
- La trasformata $\hat f(\chi) = \int f \overline{\chi}$ (@def:pont-fourier) è la trasformata di Gelfand di $L^1(G)$ e tende a zero all'infinito (@prop:pont-riemann-lebesgue).
- Le trasformate delle misure positive finite su $\hat G$ sono continue e definite positive (@prop:pont-positive-measure). Il viceversa è dimostrato su $\mathbb{R}^n$ nel @thm:pont-bochner.
- Con la misura duale, la formula di inversione e il teorema di Plancherel non hanno altri fattori (@thm:pont-inversion, @thm:pont-plancherel). Un fattore $c$ su $G$ diventa un fattore $c^{-1}$ su $\hat G$.
- $G \cong \hat{\hat G}$ con $x \mapsto e_x$ (@thm:pont-duality), dimostrato qui per i prodotti dei quattro esempi. I sottogruppi di $G$ corrispondono ai quozienti di $\hat G$ (@prop:pont-subgroups).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\mathbb{T}$ | il gruppo della circonferenza, con angoli o con numeri di modulo 1 | @sec:pont-lca |
| $f * g$ | la convoluzione rispetto alla misura di Haar di $G$ | @sec:pont-lca |
| $\hat G$ | il gruppo duale di $G$ | @sec:pont-dual |
| $W(K, \varepsilon)$ | i caratteri che su $K$ distano da 1 meno di $\varepsilon$ | @sec:pont-dual |
| $\hat f(\chi)$ | la trasformata di Fourier su $G$ | @sec:pont-fourier |
| $e_x$ | valutazione in $x$, un carattere del gruppo duale | @sec:pont-duality |
| $H^\perp$ | l'annullatore del sottogruppo $H$ | @sec:pont-duality |
