---
title: Note
source: content/F6-category-theory/11-kan-extensions/notes.md
source_hash: "2b2e712d"
translator: agent
reviewed_by: ""
---

## Storia

Kan costruì le estensioni che portano il suo nome nell'articolo del 1958 sui funtori aggiunti, tramite limiti sulle categorie che oggi sono dette categorie comma, come nella @sec:kan-pointwise [@kan1958]. Le rappresentazioni indotte di Frobenius sono esempi più antichi, e la @sec:kan-induced ne dà l'analogo per i $G$-insiemi.

Gabriel e Ulmer studiarono le estensioni di Kan e i funtori densi nel loro libro sulle categorie localmente presentabili [@gabrielulmer1971]. Il teorema di densità della @sec:kan-density è uno dei loro strumenti. Mac Lane chiuse il capitolo sulle estensioni di Kan del suo libro con la sezione «Tutti i concetti sono estensioni di Kan», con l'elenco della @sec:kan-adjoints [@maclane1998, Sezione X.7].

## Dove porta questo capitolo

Il Capitolo 12 studia i prefasci e i fasci su uno spazio topologico. L'estensione lungo l'immersione di Yoneda dà la realizzazione geometrica di un insieme simpliciale. Per il funtore che manda $[n]$ nella catena $[n]$ come categoria, l'aggiunto destro dell'estensione è il nervo di una categoria, e G5 sviluppa questi metodi simpliciali. Il volume A6 tratta il prodotto tensoriale di moduli, che è un coend.

Il pacchetto `kan` implementa gli algoritmi della @sec:kan-compute, e i suoi test verificano i risultati di questo capitolo su categorie piccole e gruppi.

## Mathlib

In Mathlib [@mathlib2026] un'estensione di Kan sinistra di `F` lungo `L` è un `Functor.LeftExtension`, e `Functor.IsLeftKanExtension` afferma che è universale. L'estensione scelta è `Functor.leftKanExtension` con l'unità `Functor.leftKanExtensionUnit`, e i duali sono `Functor.RightExtension`, `Functor.IsRightKanExtension` e `Functor.rightKanExtension`. I funtori `Functor.lan` e `Functor.ran` danno il @thm:kan-adjoint tramite `Functor.lanAdjunction` e `Functor.ranAdjunction`.

Le categorie comma su un oggetto sono `CostructuredArrow` e `StructuredArrow`. Le estensioni puntuali della @def:kan-pointwise sono `Functor.LeftExtension.IsPointwiseLeftKanExtension` e `Functor.HasPointwiseLeftKanExtension`. La formula dell'@eq:kan-pointwise è `Functor.leftKanExtensionObjIsoColimit`, e la @prop:kan-preserve usa `Functor.PreservesLeftKanExtension`.

Il teorema di densità è `Functor.Elements.isColimitYonedaCocone`, e `denseAtYoneda` lo enuncia con le categorie comma. L'aggiunzione del @thm:kan-yoneda-extension è `Presheaf.restrictedULiftYonedaAdjunction`. Gli end e i coend sono `Limits.end_` e `Limits.coend`, con `Limits.Wedge` e `Limits.Cowedge`. Il nervo è `nerve`, e `nerveAdjunction` fa di `nerveFunctor` un aggiunto destro.

## Altri libri

[@maclane1998, Capitolo X] tratta le estensioni di Kan, i coend, la formula puntuale e la densità. [@riehl2016, Capitolo 6] dimostra la formula puntuale ed elenca i concetti che sono estensioni di Kan, con molti esempi dalla topologia.
