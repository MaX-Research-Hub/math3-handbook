---
title: Riepilogo
source: content/G2-classical-geometry/03-space-isometries/summary.md
source_hash: "df6ec4bb"
translator: agent
reviewed_by: ""
---

- Un'isometria dello spazio è un'applicazione $x \mapsto Ax + b$ con $A$ in $O(3)$ (@def:isp-orthogonal, @prop:isp-affine). È un prodotto di al massimo quattro riflessioni rispetto a piani (@thm:isp-four-reflections).
- Ogni elemento di $SO(3)$ è una rotazione attorno a un asse (@thm:isp-euler, @def:isp-axis). Il suo angolo si ricava da $\operatorname{tr} A = 1 + 2\cos\theta$ e il suo asse da $A - A^{\mathsf{T}}$ (@prop:isp-trace-angle). La formula di Rodrigues dà la matrice a partire dall'asse e dall'angolo (@thm:isp-rodrigues).
- Due riflessioni rispetto a piani danno una rotazione o una traslazione (@prop:isp-two-reflections). Ogni isometria diretta è l'identità, una traslazione, una rotazione o un moto elicoidale, e ogni isometria opposta è una riflessione, una glissoriflessione o una rotoriflessione (@def:isp-screw, @def:isp-rotary-reflection, @thm:isp-classification).
- Un poliedro regolare $\{p, q\}$ soddisfa $1/p + 1/q = 1/2 + 1/E$ (@def:isp-regular-polyhedron, @def:isp-schlafli, @prop:isp-schlafli-inequality). Ne esistono esattamente cinque: $\{3, 3\}$, $\{4, 3\}$, $\{3, 4\}$, $\{5, 3\}$ e $\{3, 5\}$ (@thm:isp-five-solids). Il duale di $\{p, q\}$ è $\{q, p\}$, con lo stesso gruppo di rotazioni (@def:isp-dual, @prop:isp-dual-group).
- Un gruppo di rotazioni che trasforma ogni spigolo orientato in ogni altro ha $2E$ elementi (@prop:isp-order). I gruppi di rotazioni dei solidi sono $\mathcal{T} \cong A_4$, $\mathcal{O} \cong S_4$ e $\mathcal{I} \cong A_5$, di ordine $12$, $24$ e $60$ (@thm:isp-tetrahedral, @thm:isp-octahedral, @thm:isp-icosahedral).
- I poli di un gruppo finito di rotazioni soddisfano $2(1 - 1/N) = \sum (1 - 1/n_i)$ (@def:isp-pole, @prop:isp-pole-counting). Quindi ogni sottogruppo finito di $SO(3)$ è $C_n$, $D_n$, $\mathcal{T}$, $\mathcal{O}$ o $\mathcal{I}$ (@thm:isp-finite-so3).
- Un sottogruppo finito di $O(3)$ è un gruppo di rotazioni $H$, oppure $H \times \{\pm I\}$, oppure un gruppo misto $M(K, H)$ (@lem:isp-index-two, @thm:isp-finite-o3).
- L'aritmetica esatta in $\mathbb{Q}(\sqrt{5})$ determina l'asse e l'angolo (@alg:isp-axis-angle) e genera i gruppi a partire dai loro generatori (@alg:isp-closure).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $O(3)$, $SO(3)$ | i gruppi ortogonale e ortogonale speciale delle matrici $3 \times 3$ | @sec:isp-space |
| $E(3)$ | il gruppo delle isometrie dello spazio | @sec:isp-space |
| $\sigma_\Pi$ | la riflessione rispetto al piano $\Pi$ | @sec:isp-space |
| $R_{\mathbf{u}, \theta}$ | la rotazione di angolo $\theta$ attorno al versore $\mathbf{u}$ | @sec:isp-space |
| $\left\{p, q\right\}$ | il simbolo di Schläfli di un poliedro regolare | @sec:isp-platonic |
| $\operatorname{Rot}(P)$ | il gruppo di rotazioni del poliedro $P$ | @sec:isp-solid-groups |
| $\mathcal{T}$ | il gruppo tetraedrico, il gruppo di rotazioni di un tetraedro regolare | @sec:isp-solid-groups |
| $\mathcal{O}$ | il gruppo ottaedrico, il gruppo di rotazioni di un cubo | @sec:isp-solid-groups |
| $\mathcal{I}$ | il gruppo icosaedrico, il gruppo di rotazioni di un icosaedro regolare | @sec:isp-solid-groups |
| $C_n$ | il gruppo ciclico delle rotazioni di multipli di $2\pi/n$ attorno a un asse | @sec:isp-finite-subgroups |
| $D_n$ | il gruppo diedrale di ordine $2n$, il gruppo di rotazioni di un $n$-gono regolare nello spazio | @sec:isp-finite-subgroups |
| $M(K, H)$ | il gruppo misto di $H$ in $K$ | @sec:isp-finite-o3 |
