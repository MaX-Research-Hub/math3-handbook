---
title: Riepilogo
source: content/G17-geometric-group-theory/10-mapping-class-groups/summary.md
source_hash: "0072816f"
translator: agent
reviewed_by: ""
---

- Due curve hanno il numero minimo di intersezioni esattamente quando non hanno bigoni (@thm:mcgs-bigon). Sul toro il numero è $|ps - qr|$ (@prop:mcgs-torus-curves).
- Il gruppo è banale per il disco, $\mathbb{Z}$ per l'anello e $\mathrm{SL}(2, \mathbb{Z})$ per il toro (@lem:mcgs-alexander, @prop:mcgs-annulus, @thm:mcgs-torus). Una classe è determinata dalle immagini di archi che tagliano la superficie in dischi (@lem:mcgs-arcs).
- I twist di Dehn soddisfano $i(T_a^k(b), b) = |k|\,i(a, b)^2$ (@prop:mcgs-twist-formula). Commutano esattamente quando $i(a, b) = 0$ (@cor:mcgs-twist-facts) e soddisfano la relazione di treccia se $i(a, b) = 1$ (@prop:mcgs-braid-relation).
- Un numero finito di twist genera $\operatorname{Mod}(S_g)$ (@thm:mcgs-dehn-lickorish). Per $g \geq 3$ la relazione della lanterna mostra che ogni quoziente abeliano è banale (@prop:mcgs-lantern, @thm:mcgs-perfect).
- L'azione sull'omologia manda il gruppo su $\mathrm{Sp}(2g, \mathbb{Z})$ e il nucleo è il gruppo di Torelli (@thm:mcgs-symplectic, @def:mcgs-torelli).
- Il grafo degli archi è iperbolico con la stessa costante per tutte le superfici (@thm:mcgs-arc-graph), ma $\operatorname{Mod}(S_g)$ non è iperbolico per $g \geq 2$ (@prop:mcgs-not-hyperbolic).
- Una classe è periodica, riducibile o pseudo-Anosov (@thm:mcgs-nielsen-thurston). Sul toro la traccia decide (@prop:mcgs-torus-classes).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $S_g$, $S_{g,n}$ | la superficie orientabile chiusa di genere $g$, senza e con $n$ punti marcati | @sec:mcgs-curves |
| $i(a, b)$ | il numero di intersezione geometrico | @sec:mcgs-curves |
| $x \cdot y$ | il numero di intersezione algebrico, con $b \cdot a = 1$ sul toro | @sec:mcgs-curves |
| $\operatorname{Mod}(S)$, $\operatorname{PMod}(S)$ | il gruppo delle classi di applicazioni e il suo sottogruppo che fissa ogni punto marcato | @sec:mcgs-definition |
| $T_a$ | il twist di Dehn a sinistra lungo $a$ | @sec:mcgs-twists |
| $\mathcal{I}(S_g)$ | il gruppo di Torelli | @sec:mcgs-homology |
| $\mathcal{A}(S)$, $\mathcal{C}(S_g)$ | il grafo degli archi e il grafo delle curve | @sec:mcgs-graphs |
| $\mathcal{P}(a, b)$ | il cammino unicorno da $a$ a $b$ | @sec:mcgs-graphs |
