---
title: Note
source: content/F6-category-theory/13-mathlib/notes.md
source_hash: "09893b7e"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo su Mathlib del 2020 descrive la biblioteca in Lean 3 [@mathlib2020]. Nel dicembre 2019 la sua cartella `category_theory` conteneva $6299$ righe di codice e $1560$ dichiarazioni, con limiti e colimiti, aggiunzioni, monadi e categorie monoidali. L'articolo spiega le scelte della @sec:ctml-bundled: classi di strutture nella forma semi-incapsulata `group X`, e morfismi incapsulati con le loro dimostrazioni. Nomina anche l'automazione della @sec:ctml-automation. Gli assiomi di molte strutture della biblioteca di teoria delle categorie avevano il parametro automatico `obviously`, che esegueva la tattica `tidy`, così che le dimostrazioni di funtorialità e naturalità potevano essere omesse. L'attributo `reassoc` rendeva i lemmi `_assoc` utilizzabili da `simp`.

Mathlib è stata poi portata a Lean 4, e il libro fissa una versione della biblioteca in Lean 4 [@mathlib2026]. Lì la dimostrazione predefinita degli assiomi è `cat_disch`, che esegue `aesop_cat`, un insieme di regole della tattica `aesop`. I morfismi di `Type u` e delle categorie incapsulate sono strutture, come `TypeCat.Hom` e `GrpCat.Hom`, attorno alle funzioni e agli omomorfismi. Un `TypeCat.Hom` contiene un `TypeCat.Fun`, una struttura a un campo che contiene la funzione.

## Dove porta questo capitolo

F7 enuncia le regole che Lean verifica, tra cui gli universi della @sec:ctml-categories, e F24 tratta la gestione di una biblioteca grande come Mathlib. I file Lean di `Math3/F6` legano ogni capitolo del libro ai nomi di questo capitolo. Per approfondire in Mathlib, parti da un file della @fig:ctml-map e segui le sue importazioni.

## Mathlib

Ogni sezione del capitolo nomina le proprie definizioni. Le definizioni sono associate come segue: `CategoryTheory.Category` alla @def:ctml-category; `CategoryTheory.Bundled`, `CategoryTheory.ConcreteCategory` e `GrpCat` alla @def:ctml-bundled; `CategoryTheory.Limits.HasLimit` alla @def:ctml-has-limit. I risultati sono associati come segue: `CategoryTheory.Limits.Types.limitCone` alla @prop:ctml-types-limits, `GrpCat.adj` al @thm:ctml-free-group-adjunction, e `CategoryTheory.yonedaEquiv` al @thm:ctml-yoneda. Il progetto associa `Monotone.functor` alla @prop:ctml-functor-monotone e `GaloisConnection.adjunction` al @thm:ctml-galois-adjunction.

## Altri libri

L'articolo su Mathlib [@mathlib2020] è un resoconto dell'architettura della biblioteca scritto dai suoi autori, con le sue classi di tipo e le sue convenzioni per i nomi. La documentazione di Mathlib, generata dal sorgente della versione fissata dal libro [@mathlib2026], elenca ogni nome del capitolo con il suo enunciato e il suo file.
