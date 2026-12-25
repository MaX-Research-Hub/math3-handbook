---
title: Note
source: content/F4-formal-mathematics/09-formalizing-linear-maps/notes.md
source_hash: "fe1edd04"
translator: agent
reviewed_by: ""
---

## Storia

Halmos scrisse il suo libro sugli spazi vettoriali di dimensione finita nel linguaggio degli spazi vettoriali e delle trasformazioni lineari, con le matrici come strumento che arriva dopo le applicazioni [@halmos1958]. A1, Capitolo 6 segue questo ordine, e lo segue anche il file di questo capitolo: l'applicazione viene prima, e la sua matrice è un teorema su di essa. Axler va oltre. Tiene i determinanti fuori dal filo principale e chiama teorema fondamentale delle applicazioni lineari il teorema rango-nullità [@axler2024]. L'articolo su Mathlib descrive come è progettata la sua algebra lineare, con moduli su anelli e applicazioni lineari come strutture incapsulate [@mathlib2020]. La sua dimensione è un numero cardinale, così che gli spazi di dimensione infinita rientrano nella stessa teoria. Il valore `0` di `Module.finrank` deriva da questa scelta. Le dimostrazioni della Sezione 9.6 seguono le due dimostrazioni che i libri di testo danno, con un complementare e con un quoziente.

## Dove porta

Il Capitolo 10 prende il programma della Sezione 9.1 e lo estende a progetti di grandi dimensioni. Lì il grafo della @fig:fla-opening diventa un *blueprint*, un documento che collega ogni enunciato di un libro alla sua dichiarazione in Lean e mostra quali parti sono completate. Il Capitolo 11 mostra come math3-lean collega i suoi teoremi alle etichette di questo libro e li verifica. A2 continua l'algebra lineare di A1 con spazi quoziente, dualità e sottospazi invariati, e Mathlib li ha tutti nelle forme usate nelle Sezioni 9.5 e 9.6.

## Altri libri

*Mathematics in Lean* [@avigad2020mil] ha un capitolo sull'algebra lineare, con spazi vettoriali, applicazioni lineari, sottospazi, basi e dimensione in Mathlib, nelle forme della libreria che questo capitolo confronta con le proprie. *Theorem Proving in Lean 4* [@avigad2024tpil] spiega le strutture e le istanze che la Sezione 9.2 usa per `LinMap`.
