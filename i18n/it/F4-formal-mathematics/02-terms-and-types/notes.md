---
title: Note
source: content/F4-formal-mathematics/02-terms-and-types/notes.md
source_hash: "5382a795"
translator: agent
reviewed_by: ""
---

## Storia

I tipi nacquero come rimedio a un paradosso. Nel 1901 Russell scoprì che l'insieme di tutti gli insiemi che non sono elementi di sé stessi porta a una contraddizione. Nel 1908 propose una gerarchia di tipi, in cui una raccolta può contenere solo oggetti di un tipo inferiore [@russell1908]. Church diede la teoria semplice dei tipi nel 1940 come un lambda-calcolo tipato [@church1940]. In esso ogni termine ha un tipo, le funzioni hanno tipi funzione e un enunciato è un termine di un tipo di valori di verità. I tipi `α → β` della @sec:typ-functions derivano da Church.

La lettura delle proposizioni come tipi avvenne a tappe. Curry notò nel 1934 che i tipi dei combinatori fondamentali della sua logica combinatoria sono gli assiomi della logica dell'implicazione [@curry1934]. Howard estese la corrispondenza alla deduzione naturale di tutta la logica intuizionistica in un manoscritto del 1969, con tipi dipendenti per i quantificatori; fu stampato nel 1980 [@howard1980]. Negli stessi anni de Bruijn costruì Automath sulla stessa idea, in modo indipendente: in Automath una dimostrazione è un termine del tipo del suo enunciato, e verificare una dimostrazione significa verificare un tipo [@debruijn1970].

Martin-Löf diede una teoria dei tipi dipendenti come fondamento della matematica costruttiva. La sua prima versione del 1971 aveva un tipo di tutti i tipi, e Girard dimostrò nella sua tesi del 1972 che era incoerente [@girard1972]. Martin-Löf lo sostituì con una teoria predicativa con una successione di universi [@martinlof1975], e le lezioni del 1984 [@martinlof1984] sono l'esposizione standard. La tesi di Girard diede anche il Sistema F, il calcolo delle funzioni polimorfe. Coquand e Huet unirono i tipi dipendenti e il tipo impredicativo delle proposizioni del Sistema F nel calcolo delle costruzioni del 1988 [@coquand1988], e Coquand e Paulin vi aggiunsero i tipi induttivi nel 1990 [@coquand1990]. Il risultato, il calcolo delle costruzioni induttive, è la logica di Rocq (prima chiamata Coq). Con modifiche è anche la logica di Lean, che aggiunge l'irrilevanza delle dimostrazioni per definizione, i tipi quoziente e gli universi `Sort u` con `Prop` alla base [@demoura2021]. La forma breve del paradosso di Girard nella @prop:typ-no-type-in-type è dovuta a Hurkens [@hurkens1995].

## Dove porta

Il Capitolo 3 mostra che cosa una tattica aggiunge al termine di una dimostrazione e che cosa il kernel verifica quando accetta il termine. Il Capitolo 4 costruisce strutture e classi a partire dai tipi induttivi della @sec:typ-inductive. Il Capitolo 8 ritorna agli insiemi come predicati sui tipi, dalla @sec:typ-terms. Fuori da questo libro, F2, *Logica*, dà le regole della deduzione naturale, che sono le regole di introduzione ed eliminazione della @fig:typ-connectives-table. F7, *Teoria dei tipi*, dà le regole formali del calcolo delle costruzioni induttive, la dimostrazione del paradosso di Girard e i teoremi sul kernel che questo capitolo usa senza dimostrazione.

## Altri libri

*Theorem Proving in Lean 4* [@avigad2024tpil] tratta il materiale di questo capitolo nei capitoli sulla teoria dei tipi dipendenti, le proposizioni e le dimostrazioni, i tipi induttivi, l'induzione e la ricorsione, con maggiore dettaglio sulla sintassi. *The Natural Number Game* [@buzzard2023] costruisce i numeri naturali da `zero` e `succ` come nella @sec:typ-inductive, e dimostra le regole dell'aritmetica una alla volta. Per la teoria, le lezioni di Martin-Löf [@martinlof1984] sono brevi e chiare, e vale la pena leggere il lavoro di Howard [@howard1980] per la sua esposizione originale delle proposizioni come tipi.
