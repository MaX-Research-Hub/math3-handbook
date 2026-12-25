---
title: Note
source: content/F4-formal-mathematics/03-tactic-and-term-proofs/notes.md
source_hash: "9813df1c"
translator: agent
reviewed_by: ""
---

## Storia

Le tattiche provengono dal sistema LCF di Milner e dei suoi colleghi a Edimburgo, negli anni Settanta [@gordon1979]. In LCF un teorema è un valore di un tipo astratto, e solo le regole di inferenza possono creare valori di quel tipo. Una tattica è un programma che lavora a ritroso da un obiettivo: riduce l'obiettivo a sottoobiettivi e restituisce una funzione che trasforma le dimostrazioni dei sottoobiettivi in una dimostrazione dell'obiettivo. I *tactical* combinano le tattiche, come `<;>` e `all_goals` fanno in Lean. Il linguaggio ML è stato creato per scrivere tattiche in LCF, e il suo sistema di tipi protegge il tipo astratto dei teoremi. HOL, Isabelle e HOL Light seguono questo progetto, e Rocq e Lean hanno preso le tattiche da lì.

L'altra linea inizia con de Bruijn. In Automath, alla fine degli anni Sessanta, una dimostrazione è un termine, e un piccolo programma verifica che il termine abbia il tipo del suo enunciato [@debruijn1970]. Non ci sono tattiche, e i termini di dimostrazione sono scritti a mano. Lean unisce le due linee: le sue dimostrazioni sono termini nello stile di Automath, e le sue tattiche li costruiscono nello stile di LCF. La rassegna di Barendregt e Wiedijk del 2005 confronta gli assistenti di dimostrazione del tempo secondo il criterio di de Bruijn [@barendregt2005].

Il risultato per cui la scelta dà il terzo escluso è stato trovato più di una volta. Bishop ne propose una forma come problema nel suo libro sull'analisi costruttiva del 1967. Diaconescu lo dimostrò nel 1975 per i topos: in un topos in cui vale l'assioma della scelta, la logica è classica [@diaconescu1975]. Goodman e Myhill diedero una breve dimostrazione per la teoria degli insiemi costruttiva nel 1978 [@goodman1978]. La dimostrazione di `Classical.em` nella libreria principale di Lean segue lo stesso argomento, con `propext` e `funext` al posto dell'estensionalità degli insiemi.

Il sistema delle tattiche di Lean 4 è scritto in Lean stesso, così gli utenti possono scrivere nuove tattiche nel linguaggio delle loro dimostrazioni [@demoura2021]. Diverse tattiche di questo capitolo, come `use`, `push`, `gcongr` e `positivity`, fanno parte di Mathlib e non della libreria principale [@mathlib2020].

## Dove porta

Il Capitolo 4 aggiunge strutture e classi di tipi, e con esse la ricerca di istanze che l'elaboratore fa nella @fig:tac-pipeline. Il Capitolo 6 insegna a trovare i lemmi, con `exact?` come uno strumento tra diversi. Il Capitolo 7 apre le tattiche di ricerca, come `simp`, `omega`, `linarith` e `positivity`, e mostra come appaiono i loro termini. Fuori da questo libro, F2, *Logica*, dimostra la correttezza di un sistema di dimostrazione, che è il teorema alla base della fiducia in un kernel. F7, *Teoria dei tipi*, dà le regole che il kernel verifica, la dimostrazione del teorema di Diaconescu, e la coerenza dei tre assiomi con la teoria.

## Altri libri

*Theorem Proving in Lean 4* [@avigad2024tpil] ha un capitolo sulle tattiche con più opzioni, e un capitolo sugli assiomi e sul calcolo che tratta `propext`, `Quot.sound` e `Classical.choice` più in profondità. *The Mechanics of Proof* [@macbeth2023] insegna le dimostrazioni di un primo corso con un piccolo insieme di tattiche, ed è un buon posto per esercitarsi con le tattiche della @sec:tac-basic. *The Natural Number Game* [@buzzard2023] esercita `rw`, `induction` e `intro` sui numeri naturali, un livello alla volta. Per la storia e il progetto degli assistenti di dimostrazione, la rassegna di Barendregt e Wiedijk [@barendregt2005] è breve e chiara.
