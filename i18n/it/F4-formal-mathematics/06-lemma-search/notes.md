---
title: Note
source: content/F4-formal-mathematics/06-lemma-search/notes.md
source_hash: "9607ed2f"
translator: agent
reviewed_by: ""
---

## Storia

Lean 3 aveva la ricerca della Sezione 6.2 col nome `library_search`. Già allora le tattiche di ricerca di Mathlib potevano stampare ciò che trovavano, in una forma più veloce e meno fragile della chiamata, tanto che la chiamata poteva sostituirsi da sola nell'editor [@mathlib2020]. In Lean 4 la ricerca è diventata `exact?` e `apply?`, e ora fa parte di Lean stesso, nel file sorgente che il rimando indica [@lean2026librarysearch]. Il suo indice è un albero di discriminazione, una struttura dei dimostratori automatici per la logica del primo ordine che trova, tra molti termini, quelli che possono corrispondere a un dato termine.

Loogle, di Joachim Breitner, ha portato la ricerca per pattern in Mathlib [@breitner2026loogle]. Il suo nome richiama Hoogle, un motore di ricerca per le funzioni del linguaggio Haskell tramite i loro tipi. LeanSearch [@gao2024leansearch] è uno dei diversi motori di ricerca in linguaggio naturale apparsi nel 2024. Dipendono tutti da modelli linguistici che traducono tra enunciati formali e informali. La libreria `LeanSearchClient` [@gadgil2024leansearchclient] collega questi servizi all'editor, e la sua storia mostra quanto rapidamente cambiano: il supporto per Moogle è stato rimosso nell'ottobre 2025, dopo che quel servizio ha chiuso.

## Dove porta

Il Capitolo 7 dà le tattiche che combinano molti lemmi in una volta: `simp`, `linarith`, `nlinarith`, `positivity` e `aesop`. Con esse, la ricerca di un lemma spesso non è proprio necessaria. Il Capitolo 9 usa le ricerche di questo capitolo per formalizzare un capitolo di A1. Il Capitolo 11 mostra come math3-lean enuncia e colloca i lemmi che Mathlib non contiene, come ha fatto la Sezione 6.5 su piccola scala.

## Altri libri

*Mathematics in Lean* [@avigad2020mil] usa `exact?` e `apply?` fin dai suoi primi capitoli, e i suoi esercizi sono un buon campo per le ricerche di questo capitolo. La documentazione di Mathlib [@mathlib2026] e la pagina web di Loogle spiegano ciascuna le proprie query, con più forme di quelle che dà la Sezione 6.3.
