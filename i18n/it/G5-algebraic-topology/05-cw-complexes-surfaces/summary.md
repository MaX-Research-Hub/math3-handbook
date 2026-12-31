---
title: Riepilogo
source: content/G5-algebraic-topology/05-cw-complexes-surfaces/summary.md
source_hash: "708ffb34"
translator: agent
reviewed_by: ""
---

- Attaccare una $n$-cella incolla un disco $D^n$ a uno spazio lungo un'applicazione della sua sfera di bordo. Una sfera è un punto con una cella, oppure due celle in ogni dimensione (@lem:cw-attach, @lem:cw-recognize, @ex:cw-sphere-one-cell).
- Un complesso CW si costruisce scheletro per scheletro, con la topologia debole. Ogni cella ha un'applicazione caratteristica e un'applicazione di attaccamento, e un sottocomplesso è un'unione chiusa di celle (@def:cw-complex, @def:cw-characteristic-map, @def:cw-subcomplex, @lem:cw-topology).
- $\mathbb{R}P^n$ ha una cella in ogni dimensione fino a $n$, e $\mathbb{C}P^n$ una cella in ogni dimensione pari fino a $2n$. Uno spazio lenticolare di dimensione $2n - 1$ ha una cella in ogni dimensione fino a $2n - 1$. Le unioni danno $S^\infty$, $\mathbb{R}P^\infty$ e $\mathbb{C}P^\infty$ (@prop:cw-projective, @prop:cw-lens).
- Un sottoinsieme compatto di un complesso CW incontra solo un numero finito di celle, e un complesso CW finito è compatto e di Hausdorff (@thm:cw-compact-finite, @prop:cw-finite-hausdorff).
- Una coppia CW gode della proprietà di estensione dell'omotopia. Quindi la contrazione di un sottocomplesso contraibile è un'equivalenza omotopica, e $S^\infty$ è contraibile (@thm:cw-hep, @prop:cw-quotient-contractible, @prop:cw-s-infinity).
- Il gruppo fondamentale di un complesso CW connesso dipende solo dal suo $2$-scheletro. Ha un generatore per ogni lato fuori da un albero massimale e una relazione per ogni $2$-cella. Un grafo connesso ha il tipo omotopico di un bouquet (@thm:cw-two-skeleton, @prop:cw-presentation, @prop:cw-graph-bouquet).
- Una superficie chiusa è una $2$-varietà compatta e connessa. Una parola di un poligono dà una superficie chiusa $X_w$ con caratteristica di Eulero $\chi(w) = V - E + 1$ (@def:cw-polygon-word, @prop:cw-word-surface).
- Tagliare e incollare conservano la superficie. La mossa attorta trasforma $x A x B$ in $y y A B^{-1}$, e la parola di una somma connessa unisce le due parole (@lem:cw-cut-paste, @lem:cw-twisted, @prop:cw-sum-words).
- La bottiglia di Klein è $\mathbb{R}P^2 \# \mathbb{R}P^2$, e $T^2 \# \mathbb{R}P^2$ è $\mathbb{R}P^2 \# \mathbb{R}P^2 \# \mathbb{R}P^2$ (@prop:cw-klein-rp2, @prop:cw-three-crosscaps).
- Per il teorema di Radó ogni superficie chiusa ammette una triangolazione, e incollando i triangoli si ottiene un solo poligono (@thm:cw-rado, @lem:cw-one-polygon).
- La cancellazione, la mossa del manico, la mossa al vertice e la mossa attorta riducono ogni parola a $S^2$, $M_g$ oppure $N_h$ (@lem:cw-moves, @thm:cw-classification, @alg:cw-word, @alg:cw-normal-form).
- L'abelianizzazione di $\pi_1$ determina il tipo e $\chi$. Quindi due superfici chiuse sono omeomorfe se e solo se hanno lo stesso tipo e la stessa caratteristica di Eulero (@prop:cw-surface-groups, @cor:cw-distinct-surfaces).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $X^n$ | lo $n$-scheletro di un complesso CW $X$ | @sec:cw-complexes |
| $e_\alpha$ | la cella aperta di indice $\alpha$ | @sec:cw-complexes |
| $\Phi_\alpha$ | l'applicazione caratteristica della $e_\alpha$-cella | @sec:cw-complexes |
| $\varphi_\alpha$ | l'applicazione di attaccamento della $e_\alpha$-cella | @sec:cw-complexes |
| $\mathbb{C}P^n$ | lo spazio proiettivo complesso delle rette complesse in $\mathbb{C}^{n+1}$ | @sec:cw-complexes |
| $S^\infty$ | l'unione delle sfere $S^n$, con la topologia debole | @sec:cw-complexes |
| $\mathbb{R}P^\infty$ | l'unione degli spazi proiettivi reali $\mathbb{R}P^n$, con la topologia debole | @sec:cw-complexes |
| $\mathbb{C}P^\infty$ | l'unione degli spazi proiettivi complessi $\mathbb{C}P^n$, con la topologia debole | @sec:cw-complexes |
| $X_w$ | la superficie di una parola $w$ di un poligono | @sec:cw-surfaces |
| $X_W$ | la superficie di una famiglia $W$ di parole | @sec:cw-surfaces |
| $\chi(w)$, $\chi(S)$ | la caratteristica di Eulero di una parola e di una superficie chiusa | @sec:cw-surfaces |
| $S \# S'$ | la somma connessa di due superfici chiuse | @sec:cw-surfaces |
