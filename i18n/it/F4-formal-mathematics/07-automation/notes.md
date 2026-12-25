---
title: Note
source: content/F4-formal-mathematics/07-automation/notes.md
source_hash: "b7c81a12"
translator: agent
reviewed_by: ""
---

## Cenni storici

Fourier descrisse l'eliminazione delle variabili dalle disuguaglianze lineari in una breve nota del 1826 [@fourier1826]. Farkas pubblicò il suo lemma nel 1902 [@farkas1902], dopo articoli precedenti sulle disuguaglianze della meccanica. Motzkin riprese il metodo di Fourier nella sua tesi del 1936 a Basilea [@motzkin1936], e da allora il metodo porta entrambi i nomi. La programmazione lineare rese il lemma di Farkas centrale dopo la Seconda guerra mondiale, e il metodo del simplesso, che `linarith` ora usa di norma per trovare i certificati, risale a quel periodo.

Presburger dimostrò nel 1929 che l'aritmetica dei numeri naturali con l'addizione, ma senza moltiplicazione, è decidibile [@presburger1929]. Il suo metodo, l'eliminazione dei quantificatori, è l'oggetto di F8. Pugh adattò l'eliminazione di Fourier e Motzkin agli interi nel 1991, con le ombre scure e grigie, per l'analisi delle dipendenze nei compilatori [@pugh1991]. Nelson e Oppen diedero la chiusura per congruenza nel 1980 come procedura di decisione rapido per l'uguaglianza con simboli di funzione [@nelson1980]. Questa è la base dei risolutori di soddisfacibilità modulo teorie, e `grind` ne trae ispirazione nel design.

Aesop è il lavoro di Limperg e From, che lo definiscono una ricerca *best-first* a scatola bianca [@limperg2023aesop]: a scatola bianca perché gli utenti possono aggiungere e modificare le sue regole. Le tattiche `ring`, `linarith`, `norm_num` e `positivity` erano presenti in Mathlib per Lean 3 [@mathlib2020], e sono passate a Lean 4 con il resto di Mathlib. `omega` e `grind` fanno parte di Lean 4 stesso [@demoura2021].

## Dove porta

A1 risolve sistemi di equazioni lineari per eliminazione; la Sezione 7.4 fa lo stesso per le disuguaglianze. Il lemma di Farkas ritorna in C4, sull'ottimizzazione, dove dà la dualità dei programmi lineari. F8 dimostra che l'aritmetica di Presburger è decidibile mediante l'eliminazione dei quantificatori, e F5 dimostra che l'aritmetica con la moltiplicazione non lo è. La Sezione 3.7 ha presentato il kernel che verifica ogni dimostrazione che queste tattiche producono. Il Capitolo 9 usa le tattiche in una dimostrazione più ampia, e il Capitolo 10 in progetti con molti autori.

## Altri libri

*Mathematics in Lean* [@avigad2020mil] introduce `ring`, `linarith`, `norm_num`, `positivity` e `gcongr` nei suoi primi capitoli, con molti esercizi. La documentazione di ogni tattica si trova nella sua docstring, che l'editor mostra al passaggio del mouse, ed è il riferimento per le opzioni non trattate in questo capitolo.
