---
title: Riepilogo
source: content/G9-differential-topology/10-exotic-spheres/summary.md
source_hash: "97a04ae0"
translator: agent
reviewed_by: ""
---

- Una sfera esotica è una varietà liscia omeomorfa ma non diffeomorfa a $S^n$ (@def:exot-exotic-sphere). Per $n \leq 3$ non ne esistono.
- $M_{h,j}$ è un fibrato su $S^4$ con fibra $S^3$. Le sue due metà sono incollate con $v \mapsto u^hvu^j$ con i quaternioni (@def:exot-milnor-bundle). È una sfera di omotopia esattamente quando $h + j = \pm 1$ (@prop:exot-homology-sphere), e $M_{1,0} \cong S^7$ (@ex:exot-hopf).
- Per $h + j = 1$ la funzione $\operatorname{Re}(v)/\sqrt{1 + |u|^2}$ ha due punti critici, tutti e due non degeneri. Quindi $M_{h,j}$ è omeomorfa a $S^7$ (@thm:exot-topological-sphere).
- Da fuori prendiamo le classi di Pontryagin e l'equazione $45\sigma = 7p_2 - p_1^2$ per varietà lisce chiuse di dimensione 8 (@thm:exot-pontryagin-facts). Danno $p_1(E_{h,j}) = 2(h - j)\iota$ (@prop:exot-p1-bundle).
- Se due varietà di dimensione 8 sono incollate lungo una 7-sfera di omologia, allora $\sigma$ e $p_1^2$ del risultato sono differenze (@lem:exot-signature-gluing). Quindi $\ell(M) = 2p_1^2[W] - \sigma(W)$ modulo $7$ dipende solo dalla varietà orientata $M = \partial W$ (@thm:exot-milnor-invariant).
- $\ell(M_{h,j}) = k^2 - 1$ con $k = h - j$. Se questo non è $0$, allora $M_{h,j}$ è una sfera esotica (@thm:exot-seven-spheres). Il primo esempio è $M_{2,-1}$, dove $p_2$ sarebbe $81/7$ (@ex:exot-first-sphere).
- Il plumbing incolla due fibrati in dischi su un quadrato, con base e fibra scambiate (@def:exot-plumbing). Otto copie del fibrato in dischi di $TS^4$ lungo $E_8$ danno una varietà con $p_1 = 0$ e $\sigma = 8$, e il suo bordo è una sfera esotica (@prop:exot-e8-plumbing).
- Le sfere di omotopia orientate di dimensione $n \geq 3$ a meno di h-cobordismo formano un gruppo commutativo $\Theta_n$ con la somma connessa. Per $n \geq 5$ i suoi elementi sono le classi di diffeomorfismo (@def:exot-theta, @thm:exot-group).
- Per $n \geq 6$ ogni sfera di omotopia è una sfera attorta $\Sigma_\varphi$. È standard esattamente quando $\varphi$ si prolunga a un diffeomorfismo del disco (@prop:exot-twisted). Quindi esistono diffeomorfismi di $S^6$ che non si prolungano a $D^7$ (@cor:exot-diffeomorphism-s6).
- $\Theta_n$ è finito per $n \geq 4$. I numeri di Bernoulli danno l'ordine del sottogruppo $bP_{4k}$ (@thm:exot-kervaire-milnor). In dimensione $7$ il gruppo è ciclico di ordine $28$, e $\mu$ distingue i suoi elementi (@thm:exot-eells-kuiper). $16$ delle $28$ classi sono fibrati $M_{h,1-h}$ (@ex:exot-sixteen).
- In dimensioni dispari solo $S^1$, $S^3$, $S^5$ e $S^{61}$ hanno un'unica struttura liscia (@thm:exot-wang-xu). Per $S^4$ la questione è aperta.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $E_{h,j}$ | il fibrato vettoriale su $S^4$ con l'applicazione di incollaggio $v \mapsto u^hvu^j$ | @sec:exot-bundles |
| $W_{h,j}$ | il suo fibrato in dischi, una varietà compatta di dimensione 8 | @sec:exot-bundles |
| $M_{h,j}$ | il bordo di $W_{h,j}$, il fibrato in sfere di Milnor | @sec:exot-bundles |
| $k$ | il numero dispari $h - j$ per $h + j = 1$ | @sec:exot-bundles |
| $p_1$, $p_2$ | le prime due classi di Pontryagin di un fibrato vettoriale | @sec:exot-invariant |
| $J$ | l'isomorfismo da $H^4(W, \partial W)$ a $H^4(W)$ | @sec:exot-invariant |
| $p_1^2[W]$ | il quadrato di $p_1(TW)$ come intero | @sec:exot-invariant |
| $\ell(M)$ | l'invariante di Milnor modulo $7$ | @sec:exot-invariant |
| $\Sigma_E$ | il bordo del plumbing $E_8$ | @sec:exot-plumbing |
| $\Theta_n$ | il gruppo delle sfere di omotopia di dimensione $n$ | @sec:exot-group |
| $\Sigma_\varphi$ | due dischi incollati con il diffeomorfismo $\varphi$ | @sec:exot-group |
| $bP_{n+1}$ | le classi in $\Theta_n$ che sono bordo di una varietà parallelizzabile | @sec:exot-table |
| $\mu(\Sigma)$ | il numero di Eells e Kuiper | @sec:exot-table |
