---
title: Note
source: content/F4-formal-mathematics/05-mathlib-layout/notes.md
source_hash: "0ffedb4e"
translator: agent
reviewed_by: ""
---

## Storia

L'articolo del 2020 della comunità descrive Mathlib tre anni dopo il suo inizio [@mathlib2020]. Difende la scelta di un'unica libreria e spiega le classi di tipi del Capitolo 4, la forma normale di simp e il comando `#lint` della Sezione 5.6. Il passaggio a Lean 4 è avvenuto secondo l'ordine del grafo degli import, poiché un file poteva essere tradotto solo dopo i suoi import. Con il passaggio sono arrivate le convenzioni sulle maiuscole della Sezione 5.5, che hanno sostituito i nomi `snake_case` di mathlib3, come `nat.prime`, con nomi come `Nat.Prime`.

L'articolo del 2025 di Baanen e altri descrive come la libreria viene mantenuta integra mentre cresce: revisione per area, un bot che integra le modifiche, deprecazione con un ritardo, linter e compilazione più veloci [@baanen2025]. Il sistema di moduli della Sezione 5.3 è ancora più recente. Il suo obiettivo è che una modifica a una parte di un file che altri file non vedono, come una dimostrazione, faccia ricompilare meno file.

## Dove porta

Il Capitolo 6 usa le convenzioni di questo capitolo per trovare lemmi: indovinando il nome, con `exact?`, dalla forma di un enunciato e con le parole. Il Capitolo 9 formalizza un capitolo di A1 con i file di `LinearAlgebra` che la Sezione 5.2 ha individuato. Il Capitolo 11 mostra come math3-lean segue le convenzioni e lo stile di Mathlib. In altri volumi, F24 tratta una vasta libreria di dimostrazioni come un progetto da gestire. Riprende i problemi di revisione e di compilazione che questo capitolo elenca.

## Altri libri

*Mathematics in Lean* [@avigad2020mil] usa Mathlib fin dal primo capitolo e i suoi esempi insegnano le convenzioni di denominazione con l'uso. *Theorem Proving in Lean 4* [@avigad2024tpil] spiega i namespace, le sezioni, `variable` e `open` nel capitolo sull'interazione con Lean, con più opzioni di quelle della Sezione 5.4. Le pagine web della comunità Lean danno le convenzioni di denominazione complete e la guida allo stile. Cambiano con la libreria, quindi leggile nella versione del tuo pin.
