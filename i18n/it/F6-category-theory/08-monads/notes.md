---
title: Note
source: content/F6-category-theory/08-monads/notes.md
source_hash: "bbc0abd8"
translator: agent
reviewed_by: ""
---

## Storia

Godement usò una monade nel suo libro sui fasci, sotto il nome di «costruzione standard», per costruire risoluzioni di fasci [@godement1958]. Huber dimostrò nel 1961 che ogni aggiunzione dà una monade. Nel 1965 Eilenberg e Moore [@eilenbergmoore1965] e Kleisli [@kleisli1965] dimostrarono indipendentemente che ogni monade deriva da un'aggiunzione. Eilenberg e Moore usarono le algebre, e Kleisli usò le algebre libere. Il nome «triple» era comune per una monade fino agli anni Ottanta, e alcuni autori lo usano ancora.

Beck dimostrò il teorema di monadicità nella sua tesi del 1967 [@beck1967], che circolò per decenni prima di essere stampato. Manes trovò la monade degli ultrafiltri e dimostrò che le sue algebre sono gli spazi compatti di Hausdorff [@manes1969]. Quindi gli spazi compatti di Hausdorff sono le algebre di una monade su $\mathsf{Set}$, sebbene nessun limite all'arità delle loro operazioni sia sufficiente. Moggi propose le monadi come modello di programmi con effetti [@moggi1991], e Wadler ne fece un metodo di programmazione funzionale [@wadler1995]. Haskell adottò la classe `Monad` poco dopo, e Lean la prese da lì.

## Dove porta questo capitolo

Il Capitolo 9 studia le categorie additive e abeliane, dove i coequalizzatori di questo capitolo diventano conuclei. Il Capitolo 10 mostra che una monade è un oggetto monoide nella categoria degli endofuntori, con la composizione come prodotto, il che rende precisa l'analogia della @sec:mnd-examples. Le algebre di una monade su $\mathsf{Set}$ danno anche le varietà dell'algebra universale: gruppi, anelli e moduli, come mostra la @prop:mnd-grp-monadic.

Il pacchetto `monad` verifica le leggi di una monade su insiemi finiti tramite l'@alg:mnd-laws e compone morfismi di Kleisli tramite l'@alg:mnd-kleisli. Elenca le algebre di una monade su un insieme finito tramite l'@alg:mnd-algebras, e gli ultrafiltri di un insieme finito tramite l'@alg:mnd-ultrafilter. I suoi test verificano le monadi Maybe, delle parti e delle azioni di gruppo. Trovano le $4$ strutture di monoide su un insieme di $2$ elementi come algebre delle liste, $2$ a meno di isomorfismo. Verificano anche un composto di Kleisli di applicazioni parziali su un insieme di $4$ elementi, i $3$ ultrafiltri di un insieme di $3$ elementi e un programma nella monade dello stato.

## Mathlib

In Mathlib [@mathlib2026] una monade è `CategoryTheory.Monad`, con i campi `η` e `μ` e le leggi `assoc`, `left_unit` e `right_unit`, e una comonade è `CategoryTheory.Comonad`. Il @thm:mnd-from-adjunction è `Adjunction.toMonad` e `Adjunction.toComonad`. Un'algebra è `Monad.Algebra` e i suoi morfismi sono `Monad.Algebra.Hom`. L'aggiunzione del @thm:mnd-eilenberg-moore è `Monad.adj`, tra `Monad.free` e `Monad.forget`. La categoria di Kleisli è `CategoryTheory.Kleisli`, con l'aggiunzione `Kleisli.Adjunction.adj`. Il funtore di confronto è `Monad.comparison`, e un funtore monadico è la classe `MonadicRightAdjoint`. Il @thm:mnd-beck è `Monad.monadicOfCreatesGSplitCoequalizers`, con il viceversa `Monad.createsGSplitCoequalizersOfMonadic`. Un coequalizzatore scisso è `CategoryTheory.IsSplitCoequalizer`.

## Altri libri

[@maclane1998, Capitolo VI] tratta le monadi, le algebre, il funtore di confronto e il teorema di Beck, e dimostra che gli spazi compatti di Hausdorff sono monadici sugli insiemi. [@riehl2016, Capitolo 5] dà molti esempi e una dimostrazione del teorema di monadicità con gli stessi passi del @thm:mnd-beck.
