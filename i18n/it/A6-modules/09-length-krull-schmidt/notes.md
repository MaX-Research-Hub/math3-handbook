---
title: Note
source: content/A6-modules/09-length-krull-schmidt/notes.md
source_hash: "00b05754"
translator: agent
reviewed_by: ""
---

## Storia

Remak dimostrò nel 1911 che la scomposizione di un gruppo finito in prodotto diretto di gruppi indecomponibili è unica a meno di isomorfismo [@remak1911]. Krull estese il risultato nel 1925 ai gruppi abeliani con operatori che soddisfano entrambe le condizioni sulle catene, che sono moduli di lunghezza finita nel linguaggio di questo capitolo [@krull1925]. Schmidt fornì nel 1928 una dimostrazione per gruppi con operatori non necessariamente abeliani [@schmidt1928]. Noether aveva usato la condizione della catena ascendente per gli ideali nel 1921 [@noether1921], e le condizioni sulle catene divennero la base della teoria.

Fitting dimostrò il lemma del @thm:flen-fitting nel 1933, nel suo studio degli anelli di endomorfismi di gruppi [@fitting1933]. Azumaya notò nel 1950 che per la dimostrazione di unicità basta che gli anelli di endomorfismi degli addendi siano locali, e dimostrò il teorema in quella forma per somme dirette di qualsiasi cardinalità [@azumaya1950].

## Dove porta questo capitolo

Il Capitolo 10 studia i moduli semplici e semisemplici, i moduli la cui serie di composizione si spezza. Il Capitolo 11 usa la lunghezza di un anello come modulo su se stesso per dimostrare il teorema di Artin-Wedderburn, e il Capitolo 12 mostra che un anello artiniano a sinistra è noetheriano a sinistra. In A7, la lunghezza dei moduli su un anello locale noetheriano misura le molteplicità, e gli anelli artiniani sono gli anelli di dimensione zero. A8 scompone le rappresentazioni di un gruppo finito. Quando la caratteristica del campo divide l'ordine del gruppo, gli addendi sono indecomponibili ma non necessariamente semplici, e il @thm:flen-krull-schmidt li rende comunque unici.

In Mathlib [@mathlib2026], `IsArtinian` è la @def:flen-artinian-module e `IsNoetherian` è la condizione noetheriana. `Module.length` è la @def:flen-length, con valori in $\mathbb{N} \cup \{\infty\}$, e `isFiniteLength_iff_isNoetherian_isArtinian` è il @thm:flen-finite-length, per il predicato `IsFiniteLength`. `Module.length_eq_add_of_exact` è il @thm:flen-length-additive. `CompositionSeries.jordan_holder` è il @thm:flen-jordan-holder, per ogni reticolo con la struttura `JordanHolderLattice`. `LinearMap.eventually_isCompl_ker_pow_range_pow` è il @thm:flen-fitting, e `IsLocalRing` è la @def:flen-local-ring nella forma del punto 1 dell'@exr:flen-local-one-minus. Non abbiamo trovato un teorema di Krull-Schmidt in questa versione di Mathlib, quindi lì il @thm:flen-krull-schmidt è nuovo.

## Altri libri

[@lam2001, Sezione 19] tratta gli anelli locali, il lemma di Fitting e il teorema di Krull-Schmidt-Azumaya. [@andersonfuller1992, Capitolo 3] tratta le condizioni sulle catene, la lunghezza e la scomposizione dei moduli.
