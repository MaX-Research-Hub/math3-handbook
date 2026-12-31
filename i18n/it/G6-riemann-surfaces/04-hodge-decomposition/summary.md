---
title: Riepilogo
source: content/G6-riemann-surfaces/04-hodge-decomposition/summary.md
source_hash: "da73f24f"
translator: agent
reviewed_by: ""
---

- Un differenziale armonico è una $1$-forma chiusa $\omega$ tale che $\star \omega$ sia chiusa. Localmente è $du$ con $u$ armonica, ed è $\alpha + \bar\beta$ con $\alpha$ e $\beta$ olomorfe. Su un toro i differenziali armonici sono quelli della forma $a \, dx + b \, dy$ (@def:hodg-harmonic-differential, @prop:hodg-harmonic-local, @prop:hodg-harmonic-split, @prop:hodg-torus).
- $L^2(X)$ è il completamento delle $1$-forme lisce a supporto compatto. In uno spazio con prodotto scalare completo ogni sottospazio chiuso ha un complemento ortogonale (@def:hodg-square-integrable, @lem:hodg-embed, @thm:hodg-projection).
- Lemma di Weyl: un elemento di $L^2(X)$ ortogonale a tutte le $df$ e a tutte le $\star df$ è un differenziale armonico liscio. La dimostrazione usa medie su dischi piccoli (@thm:hodg-weyl, @prop:hodg-smooth-parts).
- Su una superficie di Riemann qualsiasi una forma liscia di norma finita è della forma $h + df + \star dg$ con parti ortogonali. Su una superficie compatta ogni forma chiusa è in modo unico la somma di un differenziale armonico e di una forma esatta, e questo differenziale ha la norma minima nella sua classe (@thm:hodg-decomposition, @prop:hodg-closed-split).
- Su una superficie compatta di genere $g$ si ha $\dim \mathcal{H}(X) = 2g$ e $\dim \Omega(X) = g$. Una forma $\eta$ di tipo $(0, 1)$ è $\bar\partial f$ esattamente quando $\int_X \eta \wedge \omega = 0$ per ogni $\omega \in \Omega(X)$ (@thm:hodg-dimension, @cor:hodg-dbar, @alg:hodg-discrete-hodge).
- Per ogni punto $p$ e $n \ge 1$ esiste un differenziale del secondo tipo con parte principale $dz/z^{n+1}$ in $p$ e nessun altro polo. Per $p \ne q$ esiste un differenziale del terzo tipo con poli semplici solo in $p$ e $q$, con residui $1$ e $-1$ (@thm:hodg-singularities, @def:hodg-second-kind, @def:hodg-third-kind).
- Su una superficie compatta di genere $g$ le funzioni con poli di ordine al più $n_i$ nei punti $p_i$ hanno dimensione almeno $\sum n_i + 1 - g$. Esiste quindi una funzione il cui unico polo è $p$, di ordine al più $g + 1$. Le funzioni meromorfe separano i punti e danno carte (@thm:hodg-functions-exist, @prop:hodg-separate).
- Principio di Dirichlet: una funzione armonica sul disco liscia fino al bordo ha energia minima tra tutte le funzioni lisce con gli stessi valori al bordo (@prop:hodg-dirichlet-principle, @alg:hodg-relax).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $H^1(X; \mathbb{C})$ | le $1$-forme chiuse complesse a meno di quelle esatte | @sec:hodg-harmonic |
| $A^1_c(X)$ | le $1$-forme complesse lisce a supporto compatto | @sec:hodg-l2 |
| $L^2(X)$ | il completamento di $A^1_c(X)$, le $1$-forme a quadrato integrabile | @sec:hodg-l2 |
| $C^\infty_c(X)$ | le funzioni complesse lisce a supporto compatto | @sec:hodg-l2 |
| $E$ | la chiusura delle forme $df$ con $f \in C^\infty_c(X)$ | @sec:hodg-l2 |
| $E^\star$ | la chiusura delle forme $\star df$ con $f \in C^\infty_c(X)$ | @sec:hodg-l2 |
| $\mathcal{H}(X)$ | lo spazio dei differenziali armonici di norma finita | @sec:hodg-l2 |
| $\rho_\varepsilon$ | un peso radiale sul disco di raggio $\varepsilon$ con integrale $1$ | @sec:hodg-weyl |
| $E(u)$ | l'energia di Dirichlet di $u$ | @sec:hodg-functions |
