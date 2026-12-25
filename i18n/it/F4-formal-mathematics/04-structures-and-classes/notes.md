---
title: Note
source: content/F4-formal-mathematics/04-structures-and-classes/notes.md
source_hash: "c266d3c2"
translator: agent
reviewed_by: ""
---

## Storia

Le classi di tipi provengono dai linguaggi di programmazione. Wadler e Blott le proposero nel 1989 per il linguaggio Haskell, per dare un unico nome come `+` o `==` a molte funzioni in modo uniforme [@wadler1989]. Il loro articolo diede anche la traduzione che i compilatori usano ancora oggi. Una classe diventa un record di funzioni, chiamato dizionario, e una funzione con un vincolo di classe diventa una funzione con un argomento in più, il dizionario. Questo è l'argomento di istanza della Sezione 4.3, e la ricerca di un'istanza è la ricerca del dizionario giusto.

Gli assistenti di dimostrazione hanno preso quest'idea per la matematica, dove i dizionari contengono dimostrazioni oltre che funzioni. In Coq, la libreria Mathematical Components costruì la sua gerarchia algebrica con record e con strutture canoniche, un meccanismo di suggerimenti di unificazione. Garillot, Gonthier, Mahboubi e Rideau descrissero questo progetto, le classi impacchettate, nel 2009 [@garillot2009]. La libreria Mathlib per Lean 3 usò le classi di tipi per la sua gerarchia fin dall'inizio, e il suo articolo del 2020 descrive il progetto e i suoi costi [@mathlib2020].

La ricerca di istanze di Lean 3 era una ricerca in profondità senza tabella. Selsam, Ullrich e de Moura mostrarono che richiedeva tempo esponenziale su torri di rombi e che poteva non finire mai sui cicli di istanze, ed entrambi i casi si presentano in una libreria delle dimensioni di Mathlib. La loro risoluzione con tabella, con una tabella degli obiettivi già avviati e risolti, è la ricerca di Lean 4 [@selsam2020]. Il programma della Sezione 4.4 mantiene solo la tabella degli obiettivi risolti.

I rombi della Sezione 4.4 hanno un nome e una soluzione. Affeldt, Cohen, Kerjean, Mahboubi, Rouhling e Sakaguchi studiarono i percorsi di ereditarietà in competizione in una gerarchia per l'analisi, e chiamarono la soluzione ereditarietà dimenticante [@affeldt2020]. Una classe mantiene un campo per ciascuna struttura che un percorso al di sotto di essa può costruire, come `nsmul` in `AddMonoid`, così che ogni istanza possa riempire il campo con il valore che già possiede.

## Dove porta

Il Capitolo 5 è una visita alle cartelle di Mathlib, dove le classi della Sezione 4.5 si trovano in `Mathlib/Algebra`. Il Capitolo 7 ritorna a `decide`, `norm_num` e `push_cast` tra le tattiche che calcolano. Il Capitolo 8 trasforma insiemi, funzioni e quozienti in tipi, con i sottotipi e le coercioni di questo capitolo. Il Capitolo 9 usa `Module` e le applicazioni lineari incapsulate per formalizzare un capitolo di A1. In altri volumi, A3, *Gruppi*, dà la teoria alla base di `Group`, e F7, *Teoria dei tipi*, dà le regole dei tipi induttivi e dei record alla base delle strutture.

## Altri libri

*Theorem Proving in Lean 4* [@avigad2024tpil] ha un capitolo su strutture e record e un capitolo sulle classi di tipi, con parametri di output, istanze predefinite e coercioni trattati più in dettaglio. *Mathematics in Lean* [@avigad2020mil] ha un capitolo sulle gerarchie, che costruisce a mano una piccola gerarchia algebrica e spiega l'ereditarietà dimenticante su di essa. Per il progetto della gerarchia, leggi l'articolo su Mathlib [@mathlib2020] e l'articolo sulle classi impacchettate [@garillot2009]; il secondo mostra come una libreria con altri strumenti risolve gli stessi problemi.
