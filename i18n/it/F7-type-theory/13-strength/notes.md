---
title: Note
source: content/F7-type-theory/13-strength/notes.md
source_hash: "eb444d5a"
translator: agent
reviewed_by: ""
---

## Storia

Gödel dimostrò nel 1931 che un sistema formale coerente che contiene l'aritmetica non dimostra la propria coerenza [@godel1931]. Aczel interpretò la teoria degli insiemi costruttiva nella teoria dei tipi di Martin-Löf con un universo e tipi W, con gli insiemi come alberi ben fondati [@aczel1978]. Martin-Löf espose la sua teoria dei tipi in lezioni a Padova nel 1980, pubblicate nel 1984 [@martinlof1984]. Griffor e Rathjen misurarono la forza delle teorie dei tipi di Martin-Löf con un universo e tipi W rispetto ai sottosistemi dell'aritmetica del secondo ordine [@griffor1994]. Werner confrontò il calcolo delle costruzioni induttive con ZFC e cardinali inaccessibili nei due versi, e verificò la codifica della teoria degli insiemi in Coq [@werner1997]. Carneiro scrisse per esteso la teoria dei tipi di Lean 3 e ne costruì il modello insiemistico, che rende Lean coerente se ZFC con $n$ inaccessibili è coerente per ogni $n$ [@carneiro2019].

## Dove porta questo capitolo

F13 misura la forza delle teorie con gli ordinali e dà l'analisi delle teorie dei tipi predicative della @sec:tstr-weak. Il modello dei gruppoidi del Capitolo 11 è un modello della teoria dei tipi in cui un tipo non è un insieme. F11 lo continua con i modelli della teoria omotopica dei tipi, in cui un tipo è uno spazio.

## Altri libri

[@girard1989] dimostra la normalizzazione del sistema T e del Sistema F, da cui vengono le dimostrazioni di coerenza della @sec:tstr-ways. [@sorensen2006] dà le dimostrazioni di normalizzazione con la lettura delle dimostrazioni come termini che usa la @sec:tstr-canonicity. [@kunen2011] costruisce la gerarchia cumulativa alla base dei modelli insiemistici della @sec:tstr-set-model e della @sec:tstr-strength. [@carneiro2019] dà le regole di Lean 3 e le dimostrazioni del @thm:tstr-carneiro.
