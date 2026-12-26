---
title: Note
source: content/F6-category-theory/07-adjoint-functor-theorems/notes.md
source_hash: "403a1bf1"
translator: agent
reviewed_by: ""
---

## Storia

Kan definì i funtori aggiunti nel 1958 [@kan1958] e descrisse limiti e colimiti come aggiunti del funtore diagonale. La domanda inversa, quando un funtore che conserva i limiti ammette un aggiunto, ebbe risposta da Freyd nel suo libro sulle categorie abeliane [@freyd1964]. Freyd dimostrò il teorema generale del funtore aggiunto con la condizione dell'insieme delle soluzioni, e il teorema speciale con un insieme coseparatore, e li usò per costruire oggetti liberi in molte categorie in una volta. Il @thm:aft-freyd-preorder è anch'esso suo. Mostra che la condizione dell'insieme delle soluzioni ha la forma giusta: una categoria completa non può essere piccola, tranne in un preordine.

Nello stesso anno Gaifman e Hales dimostrarono indipendentemente che le algebre di Boole complete non hanno oggetti liberi su un insieme numerabile [@gaifman1964; @hales1964]. I loro risultati danno uno dei primi funtori naturali che conservano i limiti e non hanno aggiunto sinistro. Dimostrazioni successive del @thm:aft-gaifman-hales usano il metodo del forcing della teoria degli insiemi, e sono più brevi.

## Dove porta questo capitolo

Il Capitolo 8 parte da un'aggiunzione e costruisce una monade sulla destinazione dell'aggiunto destro. Con i teoremi di questo capitolo, ogni funtore dimenticante di algebre che conserva i limiti e soddisfa un limite di grandezza dà una monade. Per il gruppo libero, le algebre di questa monade sono i gruppi. Il Capitolo 12 costruisce il fascio di un prefascio come riflessione, un altro aggiunto sinistro di un'inclusione.

Il pacchetto `aft` calcola gli aggiunti sinistri di applicazioni tra reticoli finiti tramite l'@alg:aft-poset, oggetti iniziali da insiemi debolmente iniziali tramite l'@alg:aft-initial, e insiemi delle soluzioni di applicazioni in gruppi finiti tramite l'@alg:aft-solution-set. I suoi test verificano la chiusura di tutte le $29$ topologie su $3$ punti, applicazioni monotone casuali tra reticoli piccoli confrontate con il pacchetto `galois`, e i sottogruppi di $S_3$ e $S_4$ generati da uno o due elementi.

## Mathlib

In Mathlib [@mathlib2026] la condizione dell'insieme delle soluzioni della @def:aft-solution-set è `CategoryTheory.SolutionSetCondition`, con l'indice dell'insieme delle soluzioni in un universo `w` che è un parametro. Il teorema richiede limiti di grandezza `w` in $\mathcal{D}$ e insiemi Hom piccoli in `w`. Il @thm:aft-general è `isRightAdjoint_of_preservesLimits_of_solutionSetCondition`, e il suo viceversa è `solutionSetCondition_of_isRightAdjoint`. La categoria comma $(X \downarrow G)$ è `CategoryTheory.StructuredArrow X G`, e la dimostrazione passa per `isRightAdjointOfStructuredArrowInitials`, che è il @lem:aft-comma-initial. Il @thm:aft-initial è dato dai due lemmi `has_weakly_initial_of_weakly_initial_set_and_hasProducts`, da un insieme a un oggetto, e `hasInitial_of_weakly_initial_and_hasWideEqualizers`, da un oggetto a un oggetto iniziale. I sottooggetti sono `CategoryTheory.Subobject`, una categoria ben potenziata è la classe `CategoryTheory.WellPowered`, e un insieme coseparatore è `CategoryTheory.ObjectProperty.IsCoseparating`. Il @thm:aft-special è `isRightAdjoint_of_preservesLimits_of_isCoseparating`, e l'@exr:aft-cocomplete è `hasColimits_of_hasLimits_of_isCoseparating`. L'aggiunzione `stoneCechAdjunction` va dai tipi agli spazi di Stone, gli spazi compatti di Hausdorff estremamente disconnessi, e la riflessione degli spazi negli spazi compatti di Hausdorff è `topToCompHaus`.

## Altri libri

[@maclane1998, Capitolo V] dimostra il teorema generale e il teorema speciale del funtore aggiunto, con gli stessi passi del @thm:aft-general e del @thm:aft-special, e tratta il teorema di rappresentabilità. [@riehl2016, Capitolo 4] enuncia i teoremi con molti esempi. [@leinster2014, Capitolo 6] tratta l'interazione tra funtori aggiunti, funtori rappresentabili e limiti, ed enuncia il teorema generale.
