---
title: Note
source: content/F1-proofs/08-integers/notes.md
source_hash: "87b68194"
translator: agent
reviewed_by: ""
---

## Storia

L'algoritmo di Euclide apre il Libro VII degli *Elementi*, scritto intorno al 300 a.C. Le proposizioni 1 e 2 trovano la massima misura comune di due numeri: si sottrae il minore dal maggiore più volte. Euclide dimostra che l'ultimo numero, quello che misura il numero che lo precede, è la massima misura comune [@joyce1996d]. La sottrazione ripetuta di $b$ da $a$ è la nostra divisione con resto, fatta un passo alla volta. I Greci usavano lo stesso procedimento sulle lunghezze, dove può andare avanti all'infinito. Per il lato e la diagonale di un quadrato non si ferma mai, e questo è un modo per vedere che $\sqrt{2}$ è irrazionale.

L'analisi della velocità dell'algoritmo è una delle prime analisi di un algoritmo. Gabriel Lamé dimostrò nel 1844 che il numero di divisioni è al massimo cinque volte il numero di cifre decimali del numero minore. Jeffrey Shallit ricostruisce questo risultato e i suoi precedenti, tra cui l'osservazione che numeri di Fibonacci consecutivi sono il caso peggiore [@shallit1994]. L'esposizione di Knuth sull'algoritmo di Euclide, sull'algoritmo esteso e sui loro costi è il riferimento standard [@knuth1997, Sezioni 4.5.2 e 4.5.3].

L'identità di Bézout porta il nome di Étienne Bézout, un autore francese di manuali del XVIII secolo, che ne dimostrò una versione per i polinomi. La rappresentazione in una base è più antica di tutti questi risultati: i Babilonesi scrivevano i numeri in base 60, e i nostri minuti e secondi lo fanno ancora. Il problema dell'@exr:div-frobenius, quali importi si possono pagare con monete di due valori, fu posto da James Joseph Sylvester nel 1884; il libro di Ramírez Alfonsín descrive le sue molte forme successive [@ramirezalfonsin2005].

## Dove porta questo capitolo

Il Capitolo 9 usa ogni risultato di questo capitolo. L'unicità della scomposizione in primi si fonda sul @lem:div-coprime-divides, gli inversi modulo $n$ derivano dall'identità di Bézout e dall'algoritmo esteso, e il teorema cinese del resto si risolve con lo stesso algoritmo. La versione in piccolo di RSA alla fine del Capitolo 9 richiede l'algoritmo di Euclide e le potenze rapide, e la sua velocità si fonda sulla @prop:div-euclid-halving. Il Capitolo 11 costruisce $\mathbb{Z}$ da $\mathbb{N}$, come coppie di numeri naturali, e dimostra le regole della @def:integers che questo capitolo ha dato per scontate.

Fuori da questo volume, le regole della @def:integers sono gli assiomi di un anello commutativo, oggetto dei volumi di algebra. Un anello in cui funziona una divisione con resto minore, come per gli interi, è un dominio euclideo. I polinomi in una variabile ne formano uno: l'algoritmo di Euclide calcola il massimo comun divisore di due polinomi, e la stessa dimostrazione dà l'identità di Bézout per essi. Le rappresentazioni in una base tornano in D1, *Matematica discreta*, e in ogni studio su come i computer memorizzano i numeri.

## Altri libri

*An Introduction to the Theory of Numbers* di Hardy e Wright è il riferimento classico per i risultati di questo capitolo e del successivo [@hardy2008]. Il *Book of Proof* di Hammack, gratuito, tratta la divisibilità e l'algoritmo della divisione con molti esercizi al livello di questo capitolo [@hammack2018]. *How to Prove It* di Velleman contiene una sezione accurata sul massimo comun divisore e sull'algoritmo esteso [@velleman2019]. Per gli algoritmi, leggi Knuth [@knuth1997]. In Mathlib gli interi sono `Int`, e la divisione del @thm:division-algorithm è `Int.ediv` e `Int.emod`, con `Int.emod_nonneg` e `Int.emod_lt_of_pos`. Il massimo comun divisore è `Nat.gcd` con `Nat.gcd_rec`, l'identità di Bézout è `Nat.gcd_eq_gcd_ab`, e le cifre in una base sono `Nat.digits` [@mathlib2026].
