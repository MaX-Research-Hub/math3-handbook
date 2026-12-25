---
title: Note
source: content/F4-formal-mathematics/08-sets-functions-quotients/notes.md
source_hash: "108f5d6f"
translator: agent
reviewed_by: ""
---

## Storia

La teoria dei tipi semplici di Church, del 1940, trattava un insieme come una funzione da un tipo al tipo dei valori di verità, come fa la Sezione 8.1. Aveva un assioma di estensionalità per le funzioni [@church1940]. Bishop scrisse nel 1967 che un insieme è dato da una regola per i suoi elementi insieme a una relazione di uguaglianza tra essi [@bishop1967]. La teoria dei tipi ha raccolto questa idea: un tipo con una relazione di equivalenza, chiamato in seguito setoide, svolge il ruolo di un quoziente nelle teorie senza tipi quoziente. La teoria dei tipi di Martin-Löf [@martinlof1984] non ha tipi quoziente e nella sua forma intensionale l'estensionalità delle funzioni non è dimostrabile. Lean dà al kernel i tipi quoziente della Sezione 8.6 e l'estensionalità delle funzioni diventa un teorema. *Theorem Proving in Lean 4* illustra la costruzione nel capitolo sugli assiomi e sul calcolo [@avigad2024tpil]. Mathlib ha costruito gli insiemi finiti a partire dai multinsiemi, e i multinsiemi come quoziente di liste, fin dai suoi primi anni [@mathlib2020]. L'argomento diagonale dell'@exr:sfq-cantor proviene dall'articolo di Cantor del 1891 [@cantor1891].

## Dove porta

A2, Capitolo 2 costruisce gli spazi quoziente e A3, Capitolo 3 costruisce i gruppi quoziente. Mathlib costruisce entrambi a partire dai tipi quoziente della Sezione 8.6 e li scrive `V ⧸ W` e `G ⧸ N`. F3 torna agli insiemi come nozione fondamentale, con gli assiomi di Zermelo e Fraenkel, e li confronta con i tipi di questo libro. Il Capitolo 9 formalizza un capitolo di algebra lineare, con insiemi di vettori, applicazioni lineari come strutture incapsulate ed equivalenze.

## Altri libri

*Mathematics in Lean* [@avigad2020mil] tratta insiemi e funzioni nel capitolo sugli insiemi e le funzioni, con molti esercizi su immagini e controimmagini, e poi torna agli insiemi finiti e ai quozienti. *Theorem Proving in Lean 4* [@avigad2024tpil] dà le primitive `Quot`, `Quot.lift` e `Quot.sound` e la dimostrazione di `funext` a partire da esse.
