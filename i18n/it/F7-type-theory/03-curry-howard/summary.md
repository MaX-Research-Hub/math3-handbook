---
title: Riepilogo
source: content/F7-type-theory/03-curry-howard/summary.md
source_hash: "a8a3e609"
translator: agent
reviewed_by: ""
---

- L'interpretazione BHK legge una dimostrazione di una formula come una costruzione e quella di un'implicazione come un metodo (@def:cuho-bhk). La logica intuizionistica è la logica di questa lettura.
- I termini di prova sono i termini tipati del Capitolo 2 con $\bot$ e $\operatorname{abort}$ (@def:cuho-proof-term). Ogni derivazione in deduzione naturale ha un termine di prova e ogni termine di prova ha una derivazione (@alg:cuho-extract, @prop:cuho-proof-to-term, @fig:cuho-opening), quindi una formula è derivabile nella logica intuizionistica esattamente quando ha un termine chiuso (@thm:cuho-curry-howard).
- Una deviazione è un'eliminazione di un connettivo introdotto nel passo precedente, di un abort o di un case, e rimuoverla è un passo di riduzione (@def:cuho-detour, @fig:cuho-detour, @alg:cuho-normalize). Ogni termine di prova ha una forma normale (@thm:cuho-normalization, @lem:cuho-abort).
- I termini in forma normale sono introduzioni, spina, abort di spine e case su spina (@lem:cuho-normal-shape), quindi godono della proprietà della sottoformula (@thm:cuho-subformula). Questo rende la logica coerente (@prop:cuho-consistency) e le conferisce la proprietà della disgiunzione (@prop:cuho-disjunction).
- Una ricerca tra i termini in forma normale decide l'abitabilità per le formule senza $\vee$ (@alg:cuho-inhabit, @thm:cuho-inhabitation-decidable, @fig:cuho-search), e il suo albero fallito mostra perché la legge di Peirce non ha dimostrazione (@prop:cuho-peirce). Per le formule il cui unico connettivo è $\to$ il problema è PSPACE-completo (@thm:cuho-statman).
- I modelli di Kripke (@def:cuho-kripke, @def:cuho-forcing, @lem:cuho-persistence, @fig:cuho-kripke) sono corretti (@prop:cuho-kripke-sound) e completi per i modelli finiti grazie al modello canonico delle teorie prime (@thm:cuho-kripke-complete, @lem:cuho-prime, @lem:cuho-truth, @fig:cuho-canonical). Un programma trova contromodelli (@alg:cuho-kripke).
- La traduzione negativa immerge la logica classica nella logica intuizionistica (@def:cuho-negative, @lem:cuho-stable, @prop:cuho-double-negation). Le leggi classiche sono i tipi degli operatori di controllo, e Lean le prende da assiomi che non calcolano.
- I termini di prova di $\to$, $\wedge$ e di una formula vera $\top$ formano una categoria cartesiana chiusa, quella libera sugli atomi, come dice la sezione di collegamento con F6.

## Simboli

| Simbolo | Significato | Sezione |
| --- | --- | --- |
| $\Gamma \vdash_{\mathrm{i}} A$ | $A$ ha una derivazione intuizionistica da $\Gamma$ | @sec:cuho-bhk |
| $\operatorname{abort}_A M$ | la dimostrazione di $A$ costruita da una dimostrazione $M$ di $\bot$ | @sec:cuho-correspondence |
| $\operatorname{inl}_B M$, $\operatorname{inr}_A M$ | le dimostrazioni di $A \vee B$ costruite da dimostrazioni di $A$ e di $B$ | @sec:cuho-correspondence |
| $\operatorname{case} M \operatorname{of} \operatorname{inl} x \Rightarrow N_1 \mid \operatorname{inr} y \Rightarrow N_2$ | la dimostrazione per casi su una dimostrazione $M$ di una disgiunzione | @sec:cuho-correspondence |
| $E[M]$ | un'eliminazione con parte principale $M$ | @sec:cuho-normalization |
| $\operatorname{Sub}(A)$ | l'insieme delle sottoformule di $A$ | @sec:cuho-normalization |
| $w \Vdash A$, $w \nVdash A$ | il mondo $w$ forza $A$, non forza $A$ | @sec:cuho-kripke |
| $A^{\mathrm{N}}$, $\Gamma^{\mathrm{N}}$ | la traduzione negativa di una formula, di un insieme di formule | @sec:cuho-classical |
