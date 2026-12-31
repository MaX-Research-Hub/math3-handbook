---
title: Riepilogo
source: content/G5-algebraic-topology/11-poincare-duality/summary.md
source_hash: "6b5ecb8e"
translator: agent
reviewed_by: ""
---

- Le celle duali di una superficie triangolata formano una seconda struttura cellulare il cui complesso di catene è il complesso di cocatene della prima, con i gradi invertiti. Su $\mathbb{Z}$ questo richiede triangoli orientati in modo coerente (@def:pdual-dual-cells, @prop:pdual-dual-surface, @eq:pdual-dual-matrices, @alg:pdual-dual-complex).
- Un orientamento locale è un generatore di $H_n(M \mid x) \cong \mathbb{Z}$, e un orientamento è una scelta localmente coerente di questi generatori. Gli orientamenti locali formano un rivestimento a due fogli $\hat{M}$, e una varietà $M$ connessa è orientabile quando $\hat{M}$ non è connessa. Ogni varietà ha un unico orientamento su $\mathbb{Z}/2$ (@def:pdual-local-orientation, @def:pdual-orientation, @def:pdual-r-orientation, @prop:pdual-orientation-cover, @prop:pdual-z2-orientable).
- Una $n$-varietà chiusa e connessa ha $H_n(M) \cong \mathbb{Z}$ se è orientabile e $H_n(M) = 0$ se non lo è, e $H_k(M) = 0$ per $k > n$. Un orientamento fornisce la classe fondamentale $[M]$, che si restringe all'orientamento locale in ogni punto (@lem:pdual-compact, @thm:pdual-top-homology, @def:pdual-fundamental-class, @thm:pdual-fundamental-class, @alg:pdual-orient).
- Il prodotto cap $\varphi \frown \sigma = \varphi(\sigma \vert [v_0, \ldots, v_p]) \, \sigma \vert [v_p, \ldots, v_n]$ soddisfa una regola di Leibniz, è naturale e fornisce $\langle b, a \frown x \rangle = \langle a \smile b, x \rangle$ (@def:pdual-cap, @eq:pdual-cap-boundary, @prop:pdual-cap-cup).
- La coomologia a supporto compatto è il limite diretto di $H^k(M \mid K)$ sugli insiemi compatti $K$. Per una $n$-varietà $R$-orientata, $D_M \colon H^k_c(M; R) \to H_{n-k}(M; R)$ è un isomorfismo. La dimostrazione passa dagli insiemi convoli a tutte le varietà con Mayer-Vietoris e limiti diretti (@def:pdual-direct-limit, @def:pdual-compact-supports, @def:pdual-duality-map, @lem:pdual-mv, @thm:pdual-duality).
- Per una varietà $R$-orientata e chiusa, l'applicazione $a \mapsto a \frown [M]$ è un isomorfismo $H^k(M; R) \to H_{n-k}(M; R)$, e con $\mathbb{Z}/2$ questo vale per ogni varietà chiusa (@thm:pdual-closed).
- L'accoppiamento del prodotto cup è non degenere su un campo e unimodulare modulo torsione su $\mathbb{Z}$. Quindi $b_k = b_{n-k}$, la torsione di $H_k$ e $H_{n-k-1}$ coincide, e le varietà chiuse di dimensione dispari hanno $\chi = 0$ (@thm:pdual-pairing, @cor:pdual-betti-symmetry, @prop:pdual-odd-euler).
- La forma di intersezione di una $2m$-varietà chiusa orientabile è unimodulare, simmetrica per $m$ pari e alternata per $m$ dispari. La dualità dà gli anelli di $\mathbb{C}P^n$ e di $\mathbb{R}P^n$ con $\mathbb{Z}/2$, e mostra che $S^2 \vee S^4$ non ha il tipo omotopico di nessuna varietà chiusa (@def:pdual-intersection-form, @alg:pdual-pairing, @prop:pdual-cpn, @prop:pdual-wedge).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $[M]$ | la classe fondamentale di una varietà chiusa orientabile $M$ | @sec:pdual-fundamental-class |
| $\varphi \frown \sigma$, $a \frown x$ | il prodotto cap di una cocatena e una catena, o di una classe di coomologia e una classe di omologia | @sec:pdual-cap |
| $\varinjlim$ | il limite diretto di un sistema diretto di gruppi abeliani | @sec:pdual-duality |
| $H^k_c(M; R)$ | la coomologia a supporto compatto $H^k_c(M; R)$ di una varietà $M$ | @sec:pdual-duality |
| $D_M$ | l'applicazione di dualità di Poincaré da $H^k_c(M; R)$ a $H_{n-k}(M; R)$ di una varietà orientabile $M$ | @sec:pdual-duality |
| $Q_M$ | la forma di intersezione di una varietà chiusa orientabile $M$ di dimensione pari | @sec:pdual-consequences |
