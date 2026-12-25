---
title: Riepilogo
source: content/F4-formal-mathematics/07-automation/summary.md
source_hash: "cd3b588a"
translator: agent
reviewed_by: ""
---

- Scegli una tattica dalla forma dell'obiettivo, come nella @fig:auto-opening. Alcune tattiche mirano a una classe fissa di obiettivi, altre cercano.
- `simp` riscrive con l'insieme di simp (la @def:auto-simp-set) fino a raggiungere una forma normale (la @def:auto-normal-form). Usa `simp?` e conserva la riga `simp only` che stampa, tranne alla fine di un ramo. Orienta i lemmi di simp dal complesso al semplice e non contrassegnare mai entrambe le direzioni.
- `norm_num` calcola con i numeri e dimostra la primalità. `decide` esegue una procedura di decisione (la @def:auto-decision-procedure) nel kernel e richiede un obiettivo senza variabili libere. `omega` gestisce l'aritmetica lineare su `ℕ` e `ℤ`, con la sottrazione su `ℕ`, `/` e `%` per costanti. `push_cast`, `norm_cast` ed `exact_mod_cast` spostano le conversioni.
- `ring` dimostra un'equazione in un anello commutativo confrontando le forme normali (la @prop:auto-ring-normal-form). `field_simp` elimina i denominatori che le ipotesi dimostrano non nulli, `linear_combination` dimostra un'equazione a partire da una combinazione di ipotesi, e `abel` e `group` lavorano nei gruppi.
- `linarith` trova un certificato (la @def:auto-certificate): coefficienti non negativi che trasformano le ipotesi in $0 < 0$. Per il lemma di Farkas (il @thm:auto-farkas) tali coefficienti esistono ogni volta che un sistema lineare su un campo ordinato non ha soluzione, e l'eliminazione di Fourier e Motzkin li trova.
- `nlinarith` moltiplica prima le ipotesi e i suggerimenti, `positivity` assegna un segno a ogni nodo dell'albero sintattico, `gcongr` confronta due espressioni della stessa forma e `bound` le combina.
- `tauto` decide la logica proposizionale. `aesop` cerca in un albero di obiettivi con regole sicure e non sicure, `grind` combina la chiusura per congruenza con altri risolutori, e `fun_prop` dimostra la continuità e proprietà simili dalla struttura di una funzione.
- Nessuna tattica decide tutto, e alcune sono incomplete all'interno della propria classe: `omega` fallisce su un sistema che `grind` dimostra. Leggi gli atomi in un messaggio di errore, dai alla tattica il lemma che le manca, spezza un obiettivo lento in passi più piccoli e rendi espliciti i passi che una modifica di Mathlib potrebbe rompere.
