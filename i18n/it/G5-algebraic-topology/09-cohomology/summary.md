---
title: Riepilogo
source: content/G5-algebraic-topology/09-cohomology/summary.md
source_hash: "2ef48dca"
translator: agent
reviewed_by: ""
---

- Una $n$-cocatena è un omomorfismo $\varphi \colon C_n \to G$, con cobordo $\delta \varphi = \varphi \circ \partial$. Un cociclo non è sempre un cobordo, e un buco è l'ostruzione (@eq:coh-annulus, @eq:coh-coboundary).
- Il prodotto tensoriale soddisfa $\mathbb{Z}/n \otimes B \cong B / n B$ ed è esatto a destra. L'omologia a coefficienti è l'omologia di $C_\bullet \otimes G$ (@def:coh-tensor, @lem:coh-tensor-rules, @lem:coh-right-exact, @eq:coh-coefficients, @prop:coh-rp2).
- I sottogruppi di gruppi abeliani liberi sono liberi, quindi ogni gruppo abeliano ha una risoluzione libera $0 \to F_1 \to F_0 \to A \to 0$ (@def:coh-resolution, @prop:coh-subgroup-free).
- $\operatorname{Ext}(A, G)$ è il conucleo di $\operatorname{Hom}(F_0, G) \to \operatorname{Hom}(F_1, G)$ e $\operatorname{Tor}(A, G)$ è il nucleo di $F_1 \otimes G \to F_0 \otimes G$, indipendenti dalla risoluzione. $\operatorname{Ext}(\mathbb{Z}/n, G) \cong G / n G$, e $\operatorname{Tor}(\mathbb{Z}/n, G)$ è la $n$-torsione di $G$ (@def:coh-ext, @def:coh-tor, @thm:coh-ext-well-defined, @prop:coh-ext-cyclic, @prop:coh-tor-cyclic).
- La coomologia singolare $H^n(X; G)$ è la coomologia di $\operatorname{Hom}(C_\bullet(X), G)$ e soddisfa i duali degli assiomi dell'omologia. La coomologia simpliciale, cellulare e singolare coincidono (@def:coh-cochain, @lem:coh-dual, @def:coh-cohomology, @thm:coh-cohomology-axioms, @prop:coh-cellular).
- Teorema dei coefficienti universali: per un complesso di catene libero $C$, $0 \to \operatorname{Ext}(H_{n-1}(C), G) \to H^n(C; G) \to \operatorname{Hom}(H_n(C), G) \to 0$ è esatto e naturale, e si spezza, ma non naturalmente. Con $G = \mathbb{Z}$ la parte libera resta in grado $n$ e la torsione si sposta di un grado (@thm:coh-uct, @eq:coh-uct-space, @eq:coh-uct-z).
- Per l'omologia i termini sono $H_n(C) \otimes G$ e $\operatorname{Tor}(H_{n-1}(C), G)$. Un'applicazione di catene fra complessi liberi che è un isomorfismo in omologia lo è con tutti i coefficienti (@thm:coh-uct-homology, @cor:coh-quasi-iso, @alg:coh-coboundary, @alg:coh-uct).
- $H^k(\mathbb{R}P^n)$ è $\mathbb{Z}/2$ nei gradi pari $0 < k \le n$, la bottiglia di Klein ha $H^* = \mathbb{Z}, \mathbb{Z}, \mathbb{Z}/2$ e $L(m, r)$ ha $H^* = \mathbb{Z}, 0, \mathbb{Z}/m, \mathbb{Z}$. L'omologia libera dà $H^n(X; G) \cong G^{b_n}$ (@prop:coh-rpn, @eq:coh-klein-boundary, @eq:coh-lens, @prop:coh-free-case).
- $H^1(X; G) \cong \operatorname{Hom}(\pi_1(X, x_0), G)$ e per un complesso CW connesso $[X, S^1] \cong H^1(X; \mathbb{Z})$ con $[f] \mapsto f^* u$. La circonferenza rappresenta $H^1(\cdot; \mathbb{Z})$ (@prop:coh-h1-hom, @thm:coh-circle-maps, Sezione 9.8).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\delta$ | il cobordo $\varphi \mapsto \varphi \circ \partial$ delle cocatene, e l'omomorfismo di connessione di una successione esatta lunga in coomologia | @sec:coh-examples |
| $A \otimes B$, $a \otimes b$ | il prodotto tensoriale di gruppi abeliani e i suoi elementi | @sec:coh-coefficients |
| $H_n(X; G)$ | l'omologia a coefficienti in $G$ | @sec:coh-coefficients |
| $\operatorname{Ext}(A, G)$ | il gruppo Ext di $A$ e $G$ | @sec:coh-ext |
| $\operatorname{Tor}(A, G)$ | il gruppo Tor di $A$ e $G$ | @sec:coh-ext |
| $Z^n(C)$, $B^n(C)$ | i cocicli e i cobordi di un complesso di cocatene | @sec:coh-cohomology |
| $C^n(X; G)$ | le $n$-cocatene singolari di $X$ a valori in $G$ | @sec:coh-cohomology |
| $H^n(X; G)$, $H^n(X, A; G)$ | la coomologia singolare di uno spazio e di una coppia | @sec:coh-cohomology |
| $f^\sharp$ | l'applicazione di cocatene $\varphi \mapsto \varphi \circ f_\sharp$ indotta da un'applicazione $f$ | @sec:coh-cohomology |
| $\operatorname{Hom}(A, G)$ | il gruppo degli omomorfismi da $A$ a $G$ | @sec:coh-ext |
| $\operatorname{ev}$ | la valutazione $H^n(C; G) \to \operatorname{Hom}(H_n(C), G)$, $\operatorname{ev}[\varphi]([z]) = \varphi(z)$ | @sec:coh-uct |
| $[X, S^1]$ | il gruppo delle classi di omotopia di applicazioni da $X$ alla circonferenza | @sec:coh-circle-maps |
| $u$ | la classe in $H^1(S^1)$ che dà il grado di ogni laccio | @sec:coh-circle-maps |
| $\Theta$ | l'isomorfismo $[X, S^1] \to H^1(X; \mathbb{Z})$, $[f] \mapsto f^* u$ | @sec:coh-circle-maps |
