---
title: Note
source: content/F6-category-theory/10-monoidal-closed/notes.md
source_hash: "65da54ef"
translator: agent
reviewed_by: ""
---

## Storia

Bénabou definì nel 1963 le categorie con una moltiplicazione. Nello stesso anno Mac Lane enunciò il pentagono e gli esagoni e dimostrò che implicano tutti gli altri diagrammi [@maclane1963natural]. Kelly mostrò nel 1964 che alcuni assiomi di Mac Lane seguono dagli altri, il che lasciò il pentagono e il triangolo della @def:mcc-monoidal.

Eilenberg e Kelly definirono nel 1966 le categorie chiuse, con l'Hom interno come funtore di due variabili [@eilenbergkelly1966]. Lawvere mise i funtori aggiunti alla base della logica e lesse l'esponenziale di una categoria cartesiana chiusa come implicazione [@lawvere1969]. Lambek mostrò negli anni successivi che il $\lambda$-calcolo tipato e le categorie cartesiane chiuse descrivono la stessa cosa, e il suo libro con Scott ne dà la trattazione completa [@lambek1986].

## Dove porta questo capitolo

Il volume F14 sviluppa le categorie monoidali: diagrammi di stringhe, algebre di Hopf come oggetti monoidi, intrecci dai gruppi delle trecce e categorie arricchite. Il Capitolo 12 ritorna ai prefasci, sugli insiemi aperti di uno spazio. Il volume F10 studia i topos, che sono cartesiani chiusi. Il volume A6 dimostra la struttura chiusa dei moduli su un anello commutativo, l'aggiunzione tensore-Hom.

Il pacchetto `monoidal` implementa l'@alg:mcc-kronecker, l'@alg:mcc-pentagon e l'@alg:mcc-curry. I suoi test verificano lo scambio di $\mathbb{Q}^2 \otimes \mathbb{Q}^3$, il pentagono sulle dimensioni $1$, $2$, $2$ e $3$, e le $81$ applicazioni da un insieme di $4$ elementi a un insieme di $3$.

## Mathlib

In Mathlib [@mathlib2026] una categoria monoidale è la classe `MonoidalCategory`, con `tensorObj`, `tensorUnit`, `associator`, `leftUnitor` e `rightUnitor`. Gli assiomi sono `MonoidalCategory.pentagon` e `MonoidalCategory.triangle`. Il teorema di coerenza si trova nella categoria monoidale libera `FreeMonoidalCategory`, dove `FreeMonoidalCategory.subsingleton_hom` afferma che esiste al massimo un morfismo tra due parole. I funtori monoidali lassi e forti sono `Functor.LaxMonoidal` e `Functor.Monoidal`.

Le categorie intrecciate e simmetriche sono `BraidedCategory` e `SymmetricCategory`. Un oggetto monoide è `MonObj`, e il @thm:mcc-endofunctor-monads è `Monad.monadMonEquiv`. Una categoria monoidale chiusa è `MonoidalClosed`, con `ihom`, `ihom.adjunction` e `ihom.ev`. Gli spazi vettoriali del @thm:mcc-vect-closed danno `ModuleCat.monoidalClosedHomEquiv`.

Mathlib non ha una classe separata per una categoria cartesiana chiusa. Usa `CartesianMonoidalCategory`, la struttura monoidale dei prodotti, insieme a `MonoidalClosed`, e un oggetto esponenziabile è `Closed`. Le istanze sono `Cat.cartesianClosed`, la struttura chiusa di `Type`, e `FunctorToTypes.monoidalClosed` per il @thm:mcc-presheaf-ccc. La distributività è `isMonoidalDistrib.of_symmetric_monoidal_closed`.

## Altri libri

[@maclane1998, Capitoli VII e XI] tratta le categorie monoidali, la coerenza, gli oggetti monoidi e le categorie chiuse. [@lambek1986, Parte I] dimostra l'equivalenza tra i $\lambda$-calcoli tipati e le categorie cartesiane chiuse.
