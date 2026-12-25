---
title: Note
source: content/F2-logic/02-boolean-algebras-sat/notes.md
source_hash: "7798ee86"
translator: agent
reviewed_by: ""
---

## Storia

*Laws of Thought* di G. Boole (1854) trattava la logica come un'algebra delle classi, con 1 per la classe totale e 0 per la classe vuota [@boole1854]. Nel 1904 E. V. Huntington diede diversi insiemi di postulati indipendenti per questa algebra e dimostrò per ciascuno che nessun postulato segue dagli altri [@huntington1904]. L'associatività non è tra i postulati del suo primo insieme (@exr:bool-huntington). Nel 1936 M. H. Stone dimostrò che ogni algebra di Boole è isomorfa a un'algebra di insiemi, con gli ideali massimali nel ruolo dei punti [@stone1936] (@exr:bool-stone-ideals).

Nel 1938 C. E. Shannon applicò l'algebra di Boole ai circuiti a relè e interruttori, usandola per semplificare e progettare circuiti (@exr:bool-shannon) [@shannon1938]. W. V. Quine studiò nel 1952 il problema della forma normale più breve, con gli implicanti primi (@exr:bool-quine) [@quine1952].

M. Davis e H. Putnam nel 1960 diedero la loro procedura per insiemi di clausole, come parte di un metodo per la logica del primo ordine [@davis1960]. La loro regola di eliminazione delle variabili richiedeva troppa memoria, e nel 1962 M. Davis, G. Logemann e D. Loveland la sostituirono con la suddivisione dei casi [@davis1962]; il risultato è l'algoritmo DPLL della @sec:bool-dpll. Nel 1971 S. Cook dimostrò che ogni problema che una macchina non deterministica decide in tempo polinomiale si riduce a SAT [@cook1971], e nel 1985 A. Haken dimostrò che le formule dei cassetti non hanno refutazioni brevi per risoluzione [@haken1985].

## Dove porta questo capitolo

Il Capitolo 3 dà un secondo metodo per dimostrare che una formula è una tautologia: una derivazione, che può essere molto più breve di una tavola di verità. Il Capitolo 4 dimostra che i due metodi coincidono, e la sua dimostrazione della compattezza usa un'enumerazione come quella del @lem:bool-ultrafilter-exists. Il Capitolo 8 costruisce ultraprodotti dagli ultrafiltri di un insieme delle parti. F5 definisce le macchine e la classe NP, e dimostra il teorema di Cook.

## Altri libri

S. Givant e P. Halmos, *Introduction to Boolean Algebras* [@givant2009], sviluppano molto oltre la teoria di questo capitolo, con la topologia dello spazio di Stone. *A Mathematical Introduction to Logic* [@enderton2001, Sezioni 1.5 e 1.6] di H. Enderton tratta gli insiemi completi di connettivi e i circuiti di commutazione.
