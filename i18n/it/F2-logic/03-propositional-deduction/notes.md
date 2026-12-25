---
title: Note
source: content/F2-logic/03-propositional-deduction/notes.md
source_hash: "9fd00c98"
translator: agent
reviewed_by: ""
---

## Storia

Il *Begriffsschrift* di G. Frege del 1879 diede il primo linguaggio formale per la logica con implicazione, negazione e quantificatori, con assiomi e regole di dimostrazione [@frege1879]. La sua parte proposizionale ha i sei assiomi dell'@exr:pnd-frege e il modus ponens. Il sistema di Hilbert della @sec:pnd-hilbert è di questo tipo. Questi sistemi hanno poche regole, il che rende brevi le dimostrazioni dei teoremi su di essi, ma le loro derivazioni sono lunghe e non seguono il modo in cui un matematico ragiona.

G. Gentzen pubblicò la deduzione naturale nel 1935 [@gentzen1935]. Il suo obiettivo era un calcolo vicino al ragionamento effettivo, con ipotesi che si fanno e poi si scaricano. Egli diede a ciascun connettivo regole per introdurlo e per usarlo, e scrisse le derivazioni come alberi con ipotesi etichettate, come nella @sec:pnd-trees. Il suo calcolo intuizionistico NJ e il suo calcolo classico NK sono i due sistemi della @sec:pnd-classical, salvo il trattamento della negazione (@exr:pnd-gentzen). Nello stesso articolo egli diede il calcolo dei sequenti della @sec:pnd-hilbert, in una forma intuizionistico LJ e in una forma classica LK [@gentzen1935].

W. A. Howard scrisse nel 1969 un manoscritto che metteva in corrispondenza le derivazioni della deduzione naturale con i termini del calcolo lambda tipato, e fu pubblicato nel 1980 [@howard1980]. La corrispondenza è il motivo per cui Lean può verificare le dimostrazioni come termini, come nella @sec:pnd-lean.

## Dove porta questo capitolo

Il Capitolo 4 dimostra che $\Gamma \vdash \varphi$ vale esattamente quando $\Gamma \models \varphi$, e usa la @prop:pnd-finite-assumptions per dimostrare la compattezza. Fornisce anche la tavola dei tre valori di verità che mostra $\nvdash_{\mathrm{i}} p \vee \neg p$. Il Capitolo 6 aggiunge regole per i quantificatori al sistema di questo capitolo, ed estende il pacchetto examples/F2/nd. F4 usa le regole di questo capitolo come termini e tattiche Lean, e F7 sviluppa la corrispondenza tra derivazioni e termini nella teoria dei tipi. F13 studia le derivazioni senza deviazioni e il calcolo dei sequenti.

## Altri libri

D. van Dalen, *Logic and Structure* [@vandalen2013], usa la deduzione naturale in forma ad albero per tutto il libro, e contiene un capitolo sulla logica intuizionistico con modelli di Kripke e il teorema di Glivenko. H. Enderton, *A Mathematical Introduction to Logic* [@enderton2001], usa un sistema di Hilbert per la logica del primo ordine con il modus ponens come unica regola, e dimostra il teorema di deduzione per esso.
