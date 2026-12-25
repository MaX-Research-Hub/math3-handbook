---
title: Riepilogo
source: content/F3-set-theory/10-cumulative-hierarchy/summary.md
source_hash: "b401b46d"
translator: agent
reviewed_by: ""
---

- Gli stadi sono $V_0 = \emptyset$, $V_{\alpha + 1} = \mathcal{P}(V_\alpha)$ e $V_\lambda = \bigcup_{\alpha < \lambda} V_\alpha$ (@def:cum-stage). Ogni stadio è transitivo e gli stadi crescono (@prop:cum-stage-transitive). Gli stadi finiti hanno $0, 1, 2, 4, 16, 65536$ elementi, e $V_\omega$ è l'insieme numerabile degli insiemi ereditariamente finiti (@prop:cum-stage-sizes).
- La chiusura transitiva $\operatorname{TC}(x)$ è il più piccolo insieme transitivo che contiene $x$ (@def:cum-transitive-closure). Con essa, la fondazione colloca ogni insieme in qualche stadio (@thm:cum-foundation-hierarchy).
- Il rango di $x$ è il più piccolo $\alpha$ tale che $x \subseteq V_\alpha$ (@def:cum-rank). Gli elementi hanno rango minore, $\operatorname{rank}(x) = \sup\{\operatorname{rank}(y) + 1 : y \in x\}$, e $\operatorname{rank}(\alpha) = \alpha$ (@prop:cum-rank-properties).
- La fondazione dà l'induzione su $\in$ (@thm:cum-epsilon-induction) e la ricorsione su $\in$; il rango e la chiusura transitiva sono ricorsioni su $\in$.
- Gli oggetti della matematica quotidiana abitano in basso: $\omega \in V_{\omega + 1}$ e $\mathbb{R} \in V_{\omega + 6}$. Per un limite $\lambda > \omega$, $V_\lambda$ è un modello di ZFC senza rimpiazzamento, e $V_{\omega + \omega}$ non soddisfa il rimpiazzamento (@prop:cum-zermelo-model).
- Un cardinale inaccessibile è un cardinale più che numerabile, regolare e limite forte (@def:cum-inaccessible). Se $\kappa$ è inaccessibile, $V_\kappa$ è un modello di ZFC (@thm:cum-inaccessible-model), quindi ZFC non dimostra che $\kappa$ esiste, se ZFC è coerente.
- Ogni lista finita di formule è riflessa da stadi $V_\alpha$ con $\alpha$ grande quanto si vuole (@def:cum-reflects, @thm:cum-reflection). Quindi ZFC non ha un insieme finito di assiomi, se è coerente (@cor:cum-not-finite).
- I programmi di `examples/F3/hfset` calcolano gli stadi, i ranghi e le chiusure transitive degli insiemi codificati (@alg:cum-stage, @alg:cum-rank, @alg:cum-transitive-closure).
