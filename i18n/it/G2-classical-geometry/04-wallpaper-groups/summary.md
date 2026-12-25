---
title: Riepilogo
source: content/G2-classical-geometry/04-wallpaper-groups/summary.md
source_hash: "4c3aff18"
translator: agent
reviewed_by: ""
---

- Un gruppo discreto di isometrie ha un numero finito di immagini di ogni punto in ogni disco (@def:wpg-discrete). Le sue traslazioni formano un sottogruppo normale $T$ con i vettori $\Lambda$, e $G/T$ è il gruppo puntuale $G_0$ delle parti lineari (@def:wpg-translation-subgroup, @def:wpg-point-group, @prop:wpg-exact-sequence). Il gruppo puntuale manda $\Lambda$ in sé (@prop:wpg-point-group-acts), e $\Lambda$ è $\{0\}$, ciclico o un reticolo piano (@lem:wpg-discrete-translations).
- Un gruppo di fregio ha traslazioni in una sola direzione, e ce ne sono sette (@def:wpg-frieze-group, @thm:wpg-seven-friezes).
- Ogni reticolo piano ha una base ridotta, che dà i suoi vettori più corti (@def:wpg-lattice, @def:wpg-reduced-basis, @prop:wpg-reduced-basis). Ci sono cinque tipi di reticoli (@thm:wpg-five-lattices, @def:wpg-lattice-type). Una rotazione che lascia invariato un reticolo ha ordine $1$, $2$, $3$, $4$ o $6$ (@thm:wpg-crystallographic).
- Un gruppo cristallografico piano ha traslazioni in due direzioni (@def:wpg-wallpaper-group). Il suo gruppo puntuale è uno di dieci gruppi, e determina il tipo del reticolo (@thm:wpg-ten-point-groups). Un gruppo simmorfico è un prodotto semidiretto $T \rtimes G_0$ (@def:wpg-symmorphic, @prop:wpg-symmorphic-split).
- A meno di equivalenza affine esistono esattamente diciassette gruppi cristallografici piani (@lem:wpg-reflection-lattice, @thm:wpg-seventeen). Quattro di essi non sono simmorfici: pg, pmg, pgg e p4g.
- Uno schema di domande identifica il gruppo di un motivo (@fig:wpg-flowchart). Un dominio fondamentale ha area pari a quella di una cella divisa per $\lvert G_0 \rvert$ (@def:wpg-fundamental-domain, @prop:wpg-domain-area). La firma dell'orbifold di ogni gruppo ha costo $2$ (@def:wpg-orbifold-signature, @thm:wpg-cost).
- Un programma riduce una base (@alg:wpg-lattice-reduce) e identifica un gruppo a partire dai suoi generatori (@alg:wpg-identify).

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Lambda$ | il reticolo dei vettori di traslazione di un gruppo | @sec:wpg-discrete |
| $G_0$ | il gruppo puntuale di un gruppo di isometrie, il gruppo delle sue parti lineari | @sec:wpg-discrete |
