---
title: Riepilogo
source: content/G12-lie-groups/01-lie-groups-and-algebras/summary.md
source_hash: "3f485620"
translator: agent
reviewed_by: ""
---

- Quattro rotazioni di un piccolo angolo $t$ attorno a due assi fissi producono una rotazione di circa $t^2$ (@prop:gliea-four-turns). Il parentesi quadre quantifica questo effetto.
- I gruppi di una forma su $\mathbb{R}$, $\mathbb{C}$ e $\mathbb{H}$ sono gruppi di Lie matriciali. Un'unica dimostrazione ne determina le dimensioni e le algebre di Lie (@prop:gliea-classical-dimensions).
- Una matrice quaternionica è una matrice complessa che commute con $J$ (@prop:gliea-quaternionic).
- $G_0$ è un sottogruppo normale aperto e chiuso e le sue classi laterali sono le componenti. Un sottogruppo normale discreto di un gruppo connesso è centrale (@prop:gliea-components).
- $U(n)$, $SU(n)$, $SO(n)$, $Sp(n)$ e $SL(n)$ sono connessi (@prop:gliea-connected).
- Un omomorfismo ha rango costante. Il suo nucleo è un gruppo di Lie con algebra di Lie $\ker dF_e$ (@prop:gliea-constant-rank). Un omomorfismo biettivo è un isomorfismo, se la topologia ha una base numerabile (@cor:gliea-bijective).
- L'algebra di Lie di $N \rtimes H$ è $\mathfrak{n} \oplus \mathfrak{h}$, dove $\mathfrak{h}$ agisce per derivazioni (@prop:gliea-semidirect-algebra).
- La derivata di $\operatorname{Ad}$ è $\operatorname{ad}$, e $\operatorname{Ad}(\exp X) = e^{\operatorname{ad} X}$ (@thm:gliea-ad).
- Per un gruppo connesso $\ker \operatorname{Ad} = Z(G)$, e $G$ è abeliano esattamente quando $\mathfrak{g}$ lo è (@cor:gliea-center).
- $\mathfrak{su}(2)$ e $\mathfrak{sl}(2, \mathbb{R})$ sono forme reali di $\mathfrak{sl}(2, \mathbb{C})$ e non sono isomorfe (@prop:gliea-two-real-forms). Un gruppo di Lie complesso connesso e compatto è abeliano (@prop:gliea-compact-complex).
- L'algebra di Lie del gruppo delle forme date è uno spazio nullo (@alg:gliea-lie-algebra).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $R_x(t)$, $R_y(t)$ | le rotazioni di $t$ attorno agli assi $x$ e $y$ | @sec:gliea-opening |
| $J$ | l'applicazione su $\mathbb{C}^{2n}$ ottenuta dalla moltiplicazione a destra per $j$ | @sec:gliea-classical |
| $Sp(n)$ | il gruppo simplettico compatto, delle matrici quaternioniche | @sec:gliea-classical |
| $Sp(2n, \mathbb{R})$, $Sp(2n, \mathbb{C})$ | i gruppi simplettici della forma alternante $J_n$ | @sec:gliea-classical |
| $J_n$ | la matrice a blocchi $0, I$ e $-I, 0$ | @sec:gliea-classical |
| $I_{p,q}$ | la matrice diagonale con $p$ voci uguali a $1$ e $q$ voci uguali a $-1$ | @sec:gliea-classical |
| $O(p, q)$, $U(p, q)$ | i gruppi della forma $I_{p,q}$ | @sec:gliea-classical |
| $G_0$ | la componente identitaria di $G$ | @sec:gliea-components |
| $Z(G)$ | il centro di $G$ | @sec:gliea-components |
| $N \rtimes H$ | il prodotto semidiretto | @sec:gliea-semidirect |
| $E(n)$ | il gruppo delle isometrie di $\mathbb{R}^n$ | @sec:gliea-semidirect |
| $\mathbb{R}^{1,3}$ | $\mathbb{R}^4$ con la forma $I_{1,3}$, tempo per primo | @sec:gliea-semidirect |
| $\mathrm{Heis}$ | il gruppo di Heisenberg | @sec:gliea-semidirect |
| $C_g$ | la coniugazione $h \mapsto ghg^{-1}$ | @sec:gliea-adjoint |
| $\operatorname{Ad}(g)$ | la derivata in $e$ della coniugazione $C_g$, $X \mapsto gXg^{-1}$ nel caso matriciale | @sec:gliea-adjoint |
| $\operatorname{ad} X$ | l'applicazione $Y \mapsto [X, Y]$ | @sec:gliea-adjoint |
| $\mathfrak{z}(\mathfrak{g})$ | il centro di $\mathfrak{g}$ | @sec:gliea-adjoint |
| $\mathfrak{g}_{\mathbb{C}}$ | la complessificazione di $\mathfrak{g}$ | @sec:gliea-complex |
| $\kappa$ | la forma di Killing | @sec:gliea-complex
