---
title: Note
source: content/F5-computability/03-primitive-recursion/notes.md
source_hash: "0bb1ace8"
translator: agent
reviewed_by: ""
---

## Storia

Dedekind dimostrò nel 1888 che una funzione sui numeri naturali può essere definita assegnandone il valore in $0$ e una regola per il valore successivo. Definì così addizione, moltiplicazione e potenze [@dedekind1888]. Skolem costruì l'aritmetica dei numeri naturali nel 1923 a partire da tali definizioni e dimostrazioni per induzione, senza quantificatori su tutti i numeri [@skolem1923]. Il suo articolo è l'inizio di quella che oggi si chiama aritmetica ricorsiva primitiva.

Gödel usò la classe nel 1931 per numerare le formule e le dimostrazioni di un sistema formale. Egli mostrò che «$x$ è il numero di una dimostrazione della formula di numero $y$» è in essa [@godel1931]. Chiamò queste funzioni ricorsive; il nome ricorsiva primitiva arrivò dopo, per distinguerle da classi più ampie, tra cui le funzioni μ-ricorsive del Capitolo 4.

Ackermann, lavorando sul programma di Hilbert per i fondamenti dell'aritmetica, diede nel 1928 una funzione di tre argomenti, i cui primi livelli sono l'addizione, la moltiplicazione e le potenze. Egli dimostrò che essa cresce troppo rapidamente per la classe [@ackermann1928]. Péter la trasformò nel 1935 in una funzione di due argomenti, definita per ricorsione annidata, e mostrò che esce dalla classe sia per la sua crescita sia per un ragionamento diagonale [@peter1935]. Robinson diede nel 1948 la forma semplice della @def:prec-ackermann [@robinson1948], che la maggior parte dei libri usa.

Meyer e Ritchie definirono i programmi LOOP nel 1967 [@meyer1967]. Essi dimostrarono il @thm:prec-loop e ordinarono le funzioni ricorsive primitive secondo la profondità dei cicli in una gerarchia in cui la profondità limita sia la crescita dei valori sia il tempo di esecuzione.

## Dove porta questo capitolo

Il Capitolo 4 aggiunge una ricerca illimitata alle regole di questo capitolo e ottiene le funzioni μ-ricorsive, che sono parziali, e dimostra che esse sono le funzioni calcolabili da macchine a registri. Il suo teorema di forma normale usa il fatto che i passi di un'esecuzione costituiscono un predicato ricorsivo primitivo, il che poggia sulla @prop:prec-coding. Il Capitolo 6 costruisce un programma universale, la via d'uscita dal ragionamento diagonale della @sec:prec-diagonal. Il Capitolo 9 dimostra il teorema di incompletezza di Gödel, usando i predicati ricorsivi primitivi della @sec:prec-predicates per dire «$x$ codifica una dimostrazione di $y$». L'analisi di union-find in D12 usa l'inversa di una funzione di Ackermann, e la @sec:prec-ackermann confronta tale funzione con $A$.

## Altri libri

[@cutland1980, Capitolo 2] dimostra che le funzioni ricorsive primitive sono calcolabili da macchine a registri illimitati, come fa il @thm:prec-computable. Mathlib definisce `Nat.Primrec` per funzioni `ℕ → ℕ`, con diversi argomenti codificati mediante un accoppiamento, e `Primrec` per funzioni tra tipi con una codifica [@mathlib2026]. `Nat.Primrec'.prim_iff` dimostra che una versione con vettori di argomenti, vicina alla @def:prec-primitive-recursive, dà le stesse funzioni. `PrimrecPred` è il predicato ricorsivo primitivo della @def:prec-bounded-minimization. Il file `Mathlib/Computability/Ackermann.lean` definisce `ack` mediante le equazioni dell'@eq:prec-ackermann, dimostra `exists_lt_ack_of_nat_primrec`, la forma del @thm:prec-ackermann-dominates per un solo argomento, e conclude `not_primrec₂_ack` e `computable₂_ack`: $A$ è calcolabile e non ricorsiva primitiva.
