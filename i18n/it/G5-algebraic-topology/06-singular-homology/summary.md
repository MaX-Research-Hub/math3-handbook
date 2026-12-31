---
title: Riepilogo
source: content/G5-algebraic-topology/06-singular-homology/summary.md
source_hash: "2120fded"
translator: agent
reviewed_by: ""
---

- Il conteggio di Eulero $V - E + F$ è $2$ per un poliedro convesso e $0$ per un toro. L'omologia spiega la differenza: conta i cicli che non sono bordi, e il toro ne ha due in grado $1$ (@sec:shom-examples).
- Un complesso di catene è una successione di gruppi abeliani con $\partial \partial = 0$. La sua omologia è data dai cicli modulo i bordi. Le applicazioni di catene agiscono sull'omologia, e applicazioni di catene omotope agiscono nello stesso modo (@def:shom-chain-complex, @prop:shom-chain-map-homology, @def:shom-chain-homotopy, @prop:shom-chain-homotopy).
- Per un complesso libero finito, la forma normale di Smith delle matrici di bordo dà $H_n \cong \mathbb{Z}^{c_n - r_n - r_{n+1}}$ più i gruppi ciclici dei fattori invarianti maggiori di $1$ (@thm:shom-snf-homology, @alg:shom-snf, @alg:shom-homology).
- Un complesso Delta incolla simplessi lungo le loro facce in un ordine determinato. La sua omologia simpliciale viene dalle catene di simplessi con il bordo alternato (@def:shom-standard-simplex, @def:shom-simplicial-complex, @def:shom-delta-complex, @prop:shom-dd, @def:shom-simplicial-homology).
- Due triangoli danno il toro, $\mathbb{R}P^2$ e la bottiglia di Klein, con $H_1 \cong \mathbb{Z}^2$, $\mathbb{Z}/2$ e $\mathbb{Z} \oplus \mathbb{Z}/2$, e $H_2 \cong \mathbb{Z}$, $0$ e $0$. Un programma calcola gli stessi gruppi a partire dal toro a $7$ vertici e dall'$\mathbb{R}P^2$ a $6$ vertici (@prop:shom-torus, @prop:shom-rp2, @prop:shom-klein, @alg:shom-boundary).
- L'omologia singolare usa tutte le applicazioni $\Delta^n \to X$. È un funtore, si spezza sulle componenti per archi, $H_0$ è libero sulle componenti per archi, e un punto ha $H_0 \cong \mathbb{Z}$ e nessun'altra omologia (@def:shom-singular, @lem:shom-functor, @lem:shom-components, @thm:shom-h0, @thm:shom-point, @def:shom-reduced).
- L'operatore prisma è un'omotopia di catene tra $f_\sharp$ e $g_\sharp$ per applicazioni omotope $f$ e $g$. Quindi spazi omotopicamente equivalenti hanno omologia isomorfa, e spazi contraibili hanno l'omologia di un punto (@prop:shom-prism, @thm:shom-homotopy-invariance, @cor:shom-contractible).
- Un laccio è un $1$-ciclo. L'applicazione di Hurewicz $\pi_1(X, x_0) \to H_1(X)$ è suriettiva con nucleo il sottogruppo dei commutatori, quindi $H_1$ è l'abelianizzazione di $\pi_1$. Questo dà $H_1$ di sfere, grafi, superfici, spazi proiettivi e spazi lenticolari (@lem:shom-paths, @def:shom-hurewicz, @thm:shom-hurewicz, @cor:shom-h1-examples).
- L'omologia simpliciale e quella singolare coincidono per i complessi Delta. I numeri di Betti e i coefficienti di torsione sono invarianti dello spazio, e la somma alternata dei numeri di Betti è la caratteristica di Eulero (@lem:shom-comparison-chain-map, @thm:shom-simplicial-singular, @def:shom-betti, @prop:shom-euler).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\partial_n$ | l'omomorfismo di bordo $C_n \to C_{n-1}$ | @sec:shom-chain-complex |
| $Z_n(C)$, $B_n(C)$ | i cicli e i bordi di grado $n$ | @sec:shom-chain-complex |
| $H_n(C)$ | l'omologia $Z_n(C) / B_n(C)$ di un complesso di catene | @sec:shom-chain-complex |
| $c_n$, $r_n$ | il rango di $C_n$ e il rango di $\partial_n$ | @sec:shom-chain-complex |
| $\Delta^n$ | l'$n$-simplesso standard in $\mathbb{R}^{n+1}$ | @sec:shom-simplicial |
| $\delta_i$ | l'$i$-esima applicazione faccia $\Delta^{n-1} \to \Delta^n$ | @sec:shom-simplicial |
| $[v_0, \ldots, v_n]$ | il simplesso affine con vertici $v_0, \ldots, v_n$ in questo ordine | @sec:shom-simplicial |
| $d_i$ | l'$i$-esima applicazione faccia di un complesso Delta; anche l'$i$-esimo fattore invariante di una matrice a coefficienti interi | @sec:shom-simplicial |
| $\mathcal{K}$ | un complesso simpliciale | @sec:shom-simplicial |
| $C^\Delta_n(X)$, $H^\Delta_n(X)$ | le catene simpliciali e l'omologia simpliciale di un complesso Delta | @sec:shom-simplicial |
| $C_n(X)$, $H_n(X)$ | le catene singolari e l'omologia singolare di uno spazio | @sec:shom-singular |
| $f_\sharp$ | l'applicazione di catene sulle catene singolari indotta da un'applicazione $f$ | @sec:shom-singular |
| $\varepsilon$ | l'aumentazione $C_0(X) \to \mathbb{Z}$ | @sec:shom-singular |
| $\tilde{H}_n(X)$ | l'omologia ridotta di uno spazio | @sec:shom-singular |
| $P$ | l'operatore prisma di un'omotopia | @sec:shom-invariance |
| $h$ | l'omomorfismo di Hurewicz $\pi_1(X, x_0) \to H_1(X)$ | @sec:shom-hurewicz |
| $b_n(X)$ | l'$n$-esimo numero di Betti di uno spazio | @sec:shom-comparison |
| $\chi(X)$ | la caratteristica di Eulero di un complesso Delta finito | @sec:shom-comparison |
