---
title: Riepilogo
source: content/A8-representations-of-finite-groups/02-maschke/summary.md
source_hash: "d361b98e"
translator: agent
reviewed_by: ""
---

- Una rappresentazione è completamente riducibile quando è una somma diretta di rappresentazioni irriducibili (@def:msk-completely-reducible), equivalentemente quando ogni sottorappresentazione ammette un complemento invariante.
- Teorema di Maschke: quando $\operatorname{char} k \nmid |G|$, la media $\bar{\pi}$ di una proiezione è una proiezione equivariante, quindi ogni rappresentazione è completamente riducibile (@thm:msk-maschke) e $k[G]$ è semisemplice (@cor:msk-semisimple). Quando $\operatorname{char} k$ divide $|G|$, $N = \sum_g g$ soddisfa $N^2 = 0$ e $k[G]$ non è semisemplice (@prop:msk-converse).
- L'elemento di media $e$ è un idempotente centrale e $\rho(e)$ proietta su $V^G$ (@def:msk-averaging). In caratteristica $0$, $\dim V^G$ è la media delle tracce (@prop:msk-invariants-dim), il che dà il lemma di Burnside.
- Su $\mathbb{C}$, con la media di un prodotto scalare si ottiene un prodotto scalare invariante (@thm:msk-invariant-inner-product), quindi ogni rappresentazione è unitaria in una base opportuna (@def:msk-unitary). I complementi ortogonali sono allora invarianti (@cor:msk-unitary-complement) e ogni $\rho(g)$ è diagonalizzabile con radici dell'unità come autovalori (@prop:msk-diagonalizable).
- La molteplicità di un'irriducibile $W$ in $V$ è $\dim\operatorname{Hom}_G(W, V)$ (@prop:msk-multiplicity-hom) e $\dim\operatorname{End}_G(V)$ è la somma dei quadrati delle molteplicità.
- $\mathbb{C}[G]$ contiene ogni irriducibile $W$ esattamente $\dim W$ volte, quindi $|G| = \sum (\dim W)^2$ (@thm:msk-regular). La trasformata di Fourier $\hat{f}(\rho) = \sum_g f(g)\rho(g)$ manda $\mathbb{C}[G]$ su $\prod \operatorname{End}(W_i)$ (@def:msk-fourier).
- Le componenti irriducibili dipendono dal campo. La rotazione di ordine $3$ è irriducibile su $\mathbb{Q}$ e $\mathbb{R}$ e si spezza su $\mathbb{C}$. Il piano di $S_3$ ha una retta invariante senza complemento su $\mathbb{F}_3$.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\bar{\pi}$ | la media di una proiezione su $G$ | @sec:msk-maschke |
| $e$ | l'elemento di media $\frac{1}{\lvert G \rvert}\sum_g g$ di $k[G]$ | @sec:msk-averaging |
| $\langle u, v \rangle_G$ | il prodotto scalare medio, invariante rispetto a $G$ | @sec:msk-unitary |
| $m_W(V)$ | la molteplicità di un'irriducibile $W$ in $V$ | @sec:msk-isotypic |
| $V_W$ | la componente isotipica di tipo $W$ | @sec:msk-isotypic |
| $\hat{f}(\rho)$ | la trasformata di Fourier di $f$ in una rappresentazione | @sec:msk-group-algebra |
