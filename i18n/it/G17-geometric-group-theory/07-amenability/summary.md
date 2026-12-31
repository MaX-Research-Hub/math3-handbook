---
title: Riepilogo
source: content/G17-geometric-group-theory/07-amenability/summary.md
source_hash: "3c616743"
translator: agent
reviewed_by: ""
---

- $h(G, S)$ è l'estremo inferiore di $|\partial F| / |F|$ sugli insiemi finiti non vuoti (@def:amen-constant). Un gruppo finitamente generato è amenabile se $h(G, S) = 0$ (@def:amen-group). Questo non dipende da $S$, e una quasi-isometria lo conserva (@thm:amen-invariant).
- Per $F_2$ si ha $|\partial F| = 2|F| + 2c$ per un insieme con $c$ componenti (@prop:amen-tree-boundary), quindi $h = 2$. I gruppi a crescita subesponenziale sono amenabili (@prop:amen-growth).
- $G$ è amenabile esattamente quando ha una misura finitamente additiva invariante (@thm:amen-measure). Questa è la definizione per i gruppi non finitamente generati.
- $G$ non è amenabile esattamente quando esiste un'applicazione $G \to G$ a distanza limitata che assume ogni valore due volte (@thm:amen-two-to-one), e esattamente quando $G$ è paradossale (@thm:amen-tarski).
- Sottogruppi, quozienti, estensioni e unioni crescenti di gruppi amenabili sono amenabili (@thm:amen-closure). I gruppi risolubili sono amenabili, mentre i gruppi con un sottogruppo libero di rango $2$ non lo sono.
- Con $\kappa = h/|S|$ si ha $\frac12\kappa^2 \leq 1 - \sqrt{1 - \kappa^2} \leq 1 - \|A\| \leq \kappa$ (@thm:amen-cheeger). Quindi $G$ è amenabile esattamente quando $\|A\| = 1$ (@thm:amen-kesten). Per $F_2$ la norma è $\frac{\sqrt3}{2}$ (@prop:amen-free-norm).
- Le radici $p_{2n}(1)^{1/2n}$ delle probabilità di ritorno crescono verso $\|A\|$ (@thm:amen-return).
- Un gruppo lineare in caratteristica $0$ è amenabile esattamente quando ha un sottogruppo risolubile di indice finito (@thm:amen-tits, enunciato). In generale un sottogruppo libero non è necessario (@thm:amen-monod, enunciato), ma lo è un'azione libera di $F_2$ con spostamenti limitati (@thm:amen-whyte, enunciato).
- I pezzi finiti danno minorazioni per $\|A\|$ (@prop:amen-finite-bounds).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\partial F$ | i lati con un estremo in $F$ e uno all'esterno | @sec:amen-opening |
| $h(G, S)$ | la costante isoperimetrica | @sec:amen-isoperimetric |
| $N_m(F)$ | i punti a distanza al più $m$ da $F$ | @sec:amen-isoperimetric |
| $b(m)$ | il numero di elementi della palla $B(m)$ | @sec:amen-isoperimetric |
| $\mu(A)$ | una misura finitamente additiva invariante di $A$ | @sec:amen-measures |
| $\int f \, d\mu$ | l'integrale di una funzione limitata $f$ | @sec:amen-measures |
| $A f$ | la media di $f$ sui vicini | @sec:amen-kesten |
| $\kappa$ | il quoziente $h(G, S)/\lvert S \rvert$ | @sec:amen-kesten |
| $p_n(x)$ | la probabilità che la passeggiata aleatoria sia in $x$ dopo $n$ passi | @sec:amen-walks |
| $\delta_x$ | la funzione che vale $1$ in $x$ e $0$ altrove | @sec:amen-walks |
| $\lambda_R$ | la minorazione per $\lVert A \rVert$ ottenuta dalla palla $B(R)$ | @sec:amen-computing |
