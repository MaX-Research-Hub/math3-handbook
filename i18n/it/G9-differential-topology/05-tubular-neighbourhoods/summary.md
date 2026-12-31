---
title: Riepilogo
source: content/G9-differential-topology/05-tubular-neighbourhoods/summary.md
source_hash: "e9caa3f9"
translator: agent
reviewed_by: ""
---

- Ogni sottovarietà $S$ di $M$ che è un insieme chiuso ammette un tubo: il fibrato normale è diffeomorfo a un intorno aperto di $S$, con $S$ come sezione nulla (per il @thm:tubn-tubular). Se $M$ e $S$ sono compatte, il fibrato normale è banale esattamente quando $S$ è la controimmagine di un valore regolare di un'applicazione $M \to S^k$ (la @prop:tubn-framed).
- Un'isotopia di una sottovarietà compatta si prolunga a un'isotopia ambiente con supporto compatto (per il @thm:tubn-isotopy-extension). Quindi sottovarietà compatte isotope hanno complementari diffeomorfi (per il @cor:tubn-complements). Per sottovarietà non compatte, e per famiglie solo continue, questo non vale (per l'@ex:tubn-long-knot, @ex:tubn-pulled-knot).
- Due tubi di una sottovarietà compatta differiscono per un'isotopia ambiente e per un isomorfismo del fibrato normale (per il @thm:tubn-uniqueness).
- Il bordo di una varietà ammette un collare (per il @thm:tubn-collar). Le varietà incollate lungo i bordi hanno una struttura liscia unica a meno di diffeomorfismo (la @prop:tubn-gluing), e applicazioni di incollaggio isotope danno risultati diffeomorfi (la @prop:tubn-isotopic-gluing).
- In una varietà connessa due dischi chiusi incorporati di dimensione piena sono isotopi ambiente, se nel caso orientato tutti e due conservano o tutti e due invertono l'orientazione (per il @thm:tubn-disc).
- La somma connessa di varietà orientate connesse di dimensione $n \geq 2$ è ben definita, commutativa e associativa, con elemento neutro $S^n$ (la @def:tubn-connected-sum, per il @thm:tubn-connected-sum). Per varietà chiuse la coomologia tra i gradi $0$ e $n$ è la somma diretta (la @prop:tubn-sum-homology).
- Gli spigoli di un prodotto possono essere arrotondati, e il risultato è unico a meno di diffeomorfismo (la @prop:tubn-corners).
- Una submersione propria su una varietà connessa è un fibrato liscia. Se è presente un bordo, la restrizione a esso deve essere anch'essa una submersione (per il @thm:tubn-ehresmann).
- Il reach $\tau$ di una sottovarietà compatta di $\mathbb{R}^n$ è il più grande raggio costante di un tubo per dischi normali. È l'estremo inferiore dei numeri $\varrho(x, y)$ (per il @thm:tubn-reach) e il minimo tra $1/\kappa$ e $\beta/2$, dove $\kappa$ è la curvatura massima e $\beta$ il collo più breve (la @prop:tubn-bottleneck).
- Un campione di punti con spazi tangenti dà unaMajorante per il reach (per l'@alg:tubn-reach). L'integrazione di un campo troncato dà un'isotopia ambiente (per l'@alg:tubn-flow).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\overline{D}_c\nu_S$ | i vettori normali a $S$ di lunghezza al più $c$ | @sec:tubn-tubes |
| $X_1 \cup_\varphi X_2$ | la varietà ottenuta incollando due varietà lungo una parte dei loro bordi con un diffeomorfismo | @sec:tubn-gluing |
| $D(X)$ | il doppio di una varietà $X$ con bordo | @sec:tubn-gluing |
| $M \# N$ | la somma connessa di due varietà orientate connesse della stessa dimensione | @sec:tubn-discs |
| $\tau$ | il reach di una sottovarietà di uno spazio euclideo | @sec:tubn-computing |
| $\varrho(x, y)$ | il raggio della circonferenza passante per $y$ che tocca lo spazio tangente in $x$ | @sec:tubn-computing |
