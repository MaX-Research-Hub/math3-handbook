---
title: Note
source: content/F2-logic/01-propositional-formulas/notes.md
source_hash: "0a464d81"
translator: agent
reviewed_by: ""
---

## Storia

Il *Begriffsschrift* di Gottlob Frege del 1879 fu il primo linguaggio formale per la logica [@frege1879]. Aveva una sintassi precisa, con implicazione e negazione come connettivi e con quantificatori, e regole di dimostrazione che guardano solo alla forma delle formule. La sua notazione bidimensionale (@exr:plf-frege) non è sopravvissuta, ma la sua idea sì: una formula è un oggetto che possiamo scrivere e verificare. Una traduzione in inglese si trova nella raccolta di fonti di van Heijenoort [@vanheijenoort1967].

L'articolo di Emil Post del 1921 [@post1921] fece della tavola di verità un metodo matematico. Egli dimostrò che la parte proposizionale dei *Principia Mathematica* deriva esattamente le tautologie: ogni teorema ha valore 1 in ogni riga della sua tavola, e ogni formula con questa proprietà è un teorema (@exr:plf-post). Lo stesso articolo studiò quali insiemi di connettivi esprimono tutte le funzioni di verità, argomento del Capitolo 2.

La notazione senza parentesi della @sec:plf-unique-readability è dovuta a Jan Łukasiewicz e si chiama notazione polacca dal nome del suo paese. Alcune calcolatrici e linguaggi di programmazione usano la sua immagine simmetrica, con il connettivo dopo le sue parti, perché una macchina può valutare tali stringhe con una pila (*stack*).

## Dove porta questo capitolo

Il Capitolo 2 raggruppa le $2^{2^n}$ funzioni di verità in forme normali e algebre di Boole, e affronta il costo delle tavole di verità con l'algoritmo DPLL. Il Capitolo 3 definisce le derivazioni, alberi di formule costruiti con regole, e il Capitolo 4 dimostra che una formula ha una derivazione da $\Gamma$ esattamente quando $\Gamma \models \varphi$. Il Capitolo 5 riprende il lavoro di questo capitolo per la logica del primo ordine: termini e formule con quantificatori, leggibilità unica, induzione e ricorsione sulle formule, e la definizione di verità per ricorsione. Il Capitolo 11 codifica le formule con numeri, così che l'aritmetica possa parlare delle proprie formule; la distinzione tra linguaggio oggetto e metalinguaggio è ciò su cui poggia quel ragionamento.

In F4, le formule sono un tipo induttivo di Lean, e la ricorsione sulle formule è ricorsione strutturale, verificata dalla macchina. F5 studia quali domande sulle stringhe un programma può decidere.

## Altri libri

*A Mathematical Introduction to Logic* di H. Enderton [@enderton2001, Capitolo 1] tratta questo capitolo con la stessa dimostrazione della leggibilità unica tramite il conteggio delle parentesi, e con le sequenze di costruzione come definizione di formula. *Logic and Structure* di D. van Dalen [@vandalen2013, Capitolo 2] definisce le formule come il più piccolo insieme chiuso e dimostra gli stessi principi di induzione e ricorsione, prima della deduzione naturale.
