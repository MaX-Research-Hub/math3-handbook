---
title: Riepilogo
source: content/F4-formal-mathematics/05-mathlib-layout/summary.md
source_hash: "0f3d062e"
translator: agent
reviewed_by: ""
---

- Mathlib è l'unica libreria di matematica di Lean 4. Al pin conta 8712 file, 2,4 milioni di righe e circa 273 000 teoremi. È nata nel 2017 per Lean 3, è stata portata su Lean 4 entro luglio 2023 e cresce tramite pull request che la CI verifica, che i manutentori approvano e che un bot integra.
- I file sono distribuiti in 33 cartelle principali per argomento. `Data` contiene i tipi di base, `Basic` gli oggetti usati da tutte le aree e `Tactic` i programmi. Il nome di un modulo è il percorso del suo file.
- Il grafo degli import ha un arco da ogni file a ogni file che esso importa, e non contiene cicli (la @def:mlib-import-graph). La profondità di un file è la lunghezza del cammino più lungo che parte da esso (la @prop:mlib-depth), calcolata con una ricerca che visita ogni file una sola volta (l'@alg:mlib-count). Al pin la profondità media è 77,7.
- Un import ristretto parte più in fretta di `import Mathlib`, ma deve comunque raggiungere i nomi che usi. Una modifica a un file di basso livello fa ricompilare migliaia di file.
- Un namespace è un prefisso dei nomi (la @def:mlib-namespace). `open` nelle sue forme accorcia i nomi e una `section` limita `open` e `variable`. La notazione col punto `e.f` sta per `C.f e`, dove `C` è la testa del tipo di `e` (la @def:mlib-dot-notation), quindi `h.le` è `le_of_lt h` (la @prop:mlib-dot-notation).
- Le convenzioni di denominazione ricavano un nome da un enunciato (la @def:mlib-naming-convention): prima la conclusione, poi `_of_` e le ipotesi. I teoremi sono in `snake_case`, i tipi e le proposizioni in `UpperCamelCase`, i dati in `lowerCamelCase`.
- I linter controllano le docstring, la lunghezza delle righe, gli argomenti inutilizzati e la forma normale di simp. Un nome vecchio resta per un po' di tempo come alias deprecato. Ogni fatto è enunciato una sola volta, nella sua forma più generale, nel file più basso in cui ha senso.
