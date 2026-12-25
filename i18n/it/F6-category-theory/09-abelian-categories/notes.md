---
title: Note
source: content/F6-category-theory/09-abelian-categories/notes.md
source_hash: "7f9fc1cb"
translator: agent
reviewed_by: ""
---

## Storia

Mac Lane cercava una dualità che scambiasse sottogruppi e gruppi quoziente. Nel 1950 definì le bicategorie abeliane, una forma primitiva degli assiomi di questo capitolo [@maclane1950]. Buchsbaum definì le categorie esatte nel 1955, con assiomi vicini a quelli di una categoria abeliana di oggi [@buchsbaum1955].

Grothendieck introdusse il nome «categoria abeliana» nel suo articolo del Tôhoku del 1957 [@grothendieck1957]. Elencò gli assiomi da AB3 ad AB5 sulle somme infinite dell'@exr:abc-grothendieck. Dimostrò che una categoria con AB5 e un generatore ha abbastanza oggetti iniettivi, quindi i fasci di gruppi abeliani su uno spazio ammettono funtori derivati.

Il teorema di immersione completa apparve nel 1964, in un articolo di Mitchell [@mitchell1964] e nel libro di Freyd [@freyd1964]. Trasformò i ragionamenti con gli elementi della teoria dei moduli in dimostrazioni per ogni categoria abeliana piccola.

## Dove porta questo capitolo

Il Capitolo 12 dimostra che i fasci di gruppi abeliani su uno spazio formano una categoria abeliana, in cui il conucleo non è il conucleo dei prefasci. Il volume A6 dimostra il lemma dei cinque e il lemma del serpente per i moduli e costruisce prodotti tensoriali, moduli proiettivi e moduli iniettivi, come descrive la sezione di collegamento alla fine della @sec:abc-embedding. Il volume A10 costruisce i funtori derivati e la coomologia su queste fondamenta.

Il pacchetto `abelian` calcola nuclei e conuclei di matrici intere tramite l'@alg:abc-kernel, con la forma normale di Smith di A4. Verifica l'esattezza di una successione di gruppi abeliani finiti tramite l'@alg:abc-exact, e costruisce l'applicazione di connessione del lemma del serpente tramite l'@alg:abc-snake. I suoi test verificano il lemma dei cinque su diagrammi casuali e la successione a sei termini del lemma del serpente.

## Mathlib

In Mathlib [@mathlib2026] un oggetto nullo è `Limits.HasZeroObject`, i morfismi nulli sono `Limits.HasZeroMorphisms`, e una categoria preadditiva è `Preadditive`. La @prop:abc-mono-kernel è `Preadditive.mono_iff_cancel_zero`. I biprodotti sono `Limits.biprod`, con le classi `HasBinaryBiproducts` e `HasFiniteBiproducts`, e un funtore additivo è `Functor.Additive`. I nuclei e i conuclei sono `Limits.kernel` e `Limits.cokernel`.

La classe `Abelian` estende `Preadditive` con prodotti finiti, nuclei e conuclei, e richiede che ogni monomorfismo sia un nucleo e ogni epimorfismo sia un conucleo. La coimmagine e l'immagine sono `Abelian.coimage` e `Abelian.image`, e il @thm:abc-coimage-image fornisce `Abelian.coimageIsoImage`. Le categorie `ModuleCat R` e le categorie di funtori in una categoria abeliana sono istanze di `Abelian`.

Un funtore esatto a sinistra è un funtore con `Limits.PreservesFiniteLimits`, e un funtore esatto a destra è un funtore con `Limits.PreservesFiniteColimits`. Le successioni esatte sono `ShortComplex.Exact` e `ShortComplex.ShortExact`. Il lemma dei quattro è in `Abelian.mono_of_epi_of_mono_of_mono` e `Abelian.epi_of_epi_of_epi_of_mono`, e il @thm:abc-five è `Abelian.isIso_of_epi_of_isIso_of_isIso_of_mono`. Il lemma del serpente è `ShortComplex.SnakeInput`, con l'applicazione `SnakeInput.δ`. L'immersione del @thm:abc-freyd-mitchell è `CategoryTheory.Abelian.freyd_mitchell`, e il funtore di immersione è `Abelian.FreydMitchell.functor`.

## Altri libri

[@maclane1998, Capitolo VIII] tratta le categorie additive e abeliane e dimostra i lemmi sui diagrammi. [@freyd1964] sviluppa le categorie abeliane a partire dagli assiomi e dimostra il teorema di immersione.
