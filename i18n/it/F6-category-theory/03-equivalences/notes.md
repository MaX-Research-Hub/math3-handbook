---
title: Note
source: content/F6-category-theory/03-equivalences/notes.md
source_hash: "669990a8"
translator: agent
reviewed_by: ""
---

## Storia

Il primo articolo sulle categorie, di Eilenberg e Mac Lane del 1945, conteneva già l'isomorfismo tra categorie della @def:eqv-isomorphism [@eilenbergmaclane1945]. I loro esempi di isomorfismi naturali, come uno spazio e il suo biduale, contenevano le dualità della @sec:eqv-duality senza usare la parola. La nozione di equivalenza, con funtori inversi solo a meno di isomorfismo naturale, entrò in uso negli anni successivi, mentre crescevano le categorie dell'algebra omologica e dei fasci. Il libro di Mac Lane [@maclane1998] dà il criterio del @thm:eqv-criterion e gli scheletri nella loro forma moderna.

Le dualità sono più antiche delle categorie. Stone dimostrò nel 1936 che ogni algebra di Boole è un'algebra di insiemi, e studiò le algebre di Boole come anelli, come nell'esercizio @exr:eqv-stone [@stone1936]. Nel 1937 descrisse gli spazi della rappresentazione, gli spazi compatti di Hausdorff con una base di insiemi chiusi e aperti [@stone1937]. Le dualità di Gelfand per le algebre di funzioni e di Pontryagin per i gruppi abeliani arrivarono negli stessi anni. Nel linguaggio di questo capitolo, ciascuno di questi risultati è un'equivalenza duale. Morita mostrò nel 1958 che due anelli possono avere categorie di moduli equivalenti senza essere isomorfi, come nell'esercizio @exr:eqv-morita.

## Dove porta questo capitolo

D'ora in poi, due categorie equivalenti contano come la stessa, e una costruzione è buona quando un'equivalenza la conserva. Il Capitolo 4 dimostra il lemma di Yoneda, che dà un funtore pienamente fedele da ogni categoria a una categoria di funtori, quindi ogni categoria è equivalente a una sottocategoria piena di una categoria di funtori. Il Capitolo 5 definisce i limiti, e la @prop:eqv-preserves si estende a essi. Il Capitolo 6 definisce i funtori aggiunti, e un'equivalenza è un caso particolare di aggiunzione. Il Capitolo 13 spiega i nomi che Mathlib dà alle nozioni di questo capitolo.

Il pacchetto `equiv` classifica gli oggetti di una categoria finita in classi, costruisce uno scheletro e decide se un funtore soddisfa le due condizioni del @thm:eqv-criterion. Con esso, il criterio del @thm:eqv-criterion diventa un calcolo finito.

In Mathlib [@mathlib2026] un'equivalenza è la struttura `CategoryTheory.Equivalence`, scritta `C ≌ D`. Contiene il funtore, l'inverso e gli isomorfismi naturali `unitIso : 𝟭 C ≅ functor ⋙ inverse` e `counitIso`, che sono $\eta$ e $\varepsilon$ della @def:eqv-equivalence. Contiene anche una legge triangolare che li lega, quindi le equivalenze di Mathlib sono equivalenze aggiunte, una nozione che arriva con le aggiunzioni del Capitolo 6. Ogni equivalenza diventa un'equivalenza aggiunta dopo un cambio di $\varepsilon$, quindi non si perde nulla. L'equivalenza inversa è `Equivalence.symm`, e il composto è `Equivalence.trans`, come nella @prop:eqv-inverse e nella @prop:eqv-compose. La classe `Functor.IsEquivalence` afferma che un funtore è fedele, pieno e raggiunge ogni oggetto a meno di isomorfismo, e `Functor.asEquivalence` costruisce la struttura da esso, come nel @thm:eqv-criterion. La seconda condizione è `Functor.EssSurj`. Una categoria scheletrica è `CategoryTheory.Skeletal`, lo scheletro è `CategoryTheory.Skeleton` con `skeletonEquivalence : Skeleton C ≌ C`, e lo scheletro di un preordine è `ThinSkeleton`. L'isomorfismo dell'esempio @ex:eqv-isomorphisms per le opposte è `opOpEquivalence : Cᵒᵖᵒᵖ ≌ C`.

## Altri libri

[@maclane1998, Sezione IV.4] definisce le equivalenze, dimostra il criterio e discute gli scheletri. [@riehl2016, Capitolo 1] tratta le equivalenze con molti esempi, tra cui l'equivalenza tra matrici e spazi. [@leinster2014, Capitolo 1] offre un'esposizione elementare con esercizi. [@andersonfuller1992] è il testo di riferimento per la teoria di Morita dell'esercizio @exr:eqv-morita.
