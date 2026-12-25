---
title: Note
source: content/F4-formal-mathematics/01-lean-and-the-editor/notes.md
source_hash: "ab1c8924"
translator: agent
reviewed_by: ""
---

## Storia

Il primo programma costruito per verificare la matematica riga per riga fu Automath. N. G. de Bruijn lo avviò a Eindhoven nel 1967, e la prima descrizione a stampa è del 1970 [@debruijn1970]. I suoi utenti scrivevano definizioni, enunciati e dimostrazioni in un linguaggio formale, e un programma controllava ogni riga rispetto alle regole del linguaggio. Il testo più grande dei primi anni fu la tesi di L. S. van Benthem Jutting, completata nel 1977 [@vanbenthemjutting1977]. Vi furono inseriti integralmente i *Grundlagen der Analysis* di Landau, la costruzione dei sistemi numerici dai numeri naturali ai numeri complessi, in Automath, e il computer la verificò. Il Capitolo 2 riprende le idee di Automath, che vivono in Lean.

Leonardo de Moura avviò Lean nel 2013 presso Microsoft Research. Lean 4, una nuova versione in cui gran parte di Lean è scritto in Lean stesso, fu descritta nel 2021 [@demoura2021]. Mathlib nacque nel 2017 come libreria di Lean 3, scritta da una comunità di matematici e informatici [@mathlib2020]. Il passaggio a Lean 4 fu dichiarato completo il 16 luglio 2023. Da allora Mathlib cresce ogni settimana, e la sua versione prende il nome dalla versione di Lean di cui ha bisogno, come nella @sec:ide-project.

Le abitudini della @sec:ide-help, la chat, l'esempio minimo funzionante e la documentazione libera nascono dalla comunità attorno a Mathlib [@leancommunity2026].

## Dove porta

Il Capitolo 2 apre la scatola che questo capitolo ha usato come strumento. Spiega cosa sono un termine e un tipo, perché `2 + 2 = 4` ha tipo `Prop` e perché una dimostrazione è un termine. Il Capitolo 3 spiega che cosa costruisce una tattica e cosa controlla il kernel di Lean quando accetta una dimostrazione; lì incontrerai di nuovo `propext` e gli altri assiomi di `#print axioms`. Il Capitolo 6 trasforma l'aiuto della @sec:ide-help in un metodo per trovare qualsiasi lemma di Mathlib. Il Capitolo 11 presenta un grande progetto Lake, la libreria Lean di questa serie, e come le sue versioni restano allineate con i libri. Fuori da questo libro, F7, *Teoria dei tipi*, dà le regole che Lean verifica.

## Altri libri

*Theorem Proving in Lean 4* [@avigad2024tpil] è la guida standard al linguaggio e il complemento dei Capitoli 2-4 di questo libro. *Mathematics in Lean* [@avigad2020mil] insegna le dimostrazioni con Mathlib, dalle disuguaglianze alla topologia, con un progetto di esercizi. Entrambi sono gratuiti ed entrambi iniziano dall'installazione di questo capitolo. Il sito web della comunità [@leancommunity2026] elenca altri corsi, e il manuale di riferimento del linguaggio su `lean-lang.org` descrive il linguaggio in modo completo. *The Mechanics of Proof* di Heather Macbeth [@macbeth2023] è un primo corso su dimostrazioni in Lean, di livello F1. *The Natural Number Game* [@buzzard2023] funziona nel browser e non richiede installazione; è un buon posto per esercitarsi a leggere l'infoview. Per la versione di Mathlib che usi, la documentazione [@mathlib2026] è il riferimento per nomi ed enunciati.
