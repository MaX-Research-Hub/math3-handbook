---
title: Note
source: content/P1-probability/09-generating-functions-and-transforms/notes.md
source_hash: "847f66e1"
translator: agent
reviewed_by: ""
---

## Storia

Nel 1873 Francis Galton pubblicò una domanda su una rivista: se ogni uomo di una famiglia ha una probabilità fissa di avere 0, 1, 2, ... figli maschi, qual è la probabilità che il cognome si estingua? Henry William Watson gli rispose e nel 1875 i due pubblicarono insieme la risposta [@watson1875]. Watson scrisse la funzione generatrice $G$ del numero di figli maschi e vide che la generazione $n$ ha funzione generatrice $G_n$, la $n$-esima iterata di $G$. Vide anche che la probabilità di estinzione è una radice di $G(s) = s$. Ma prese la radice 1 e concluse che ogni cognome alla fine si estingue. Questo errore rimase per decenni. La risposta completa, con la radice minima e la condizione $\mu > 1$ per la sopravvivenza, arrivò dopo. David Kendall (1966) racconta questa storia e descrive come il processo di ramificazione sia diventato un vasto campo di studio [@kendall1966].

Le funzioni generatrici sono più antiche della teoria delle probabilità. Contano cammini, partizioni e somme di dadi, e il metodo dell'@ex:gf-three-dice è un classico della combinatoria. Ronald Graham, Donald Knuth e Oren Patashnik (1994) danno molti esempi [@graham1994].

## Dove porta

Il Capitolo 10 si basa sulla maggiorazione di Chernoff della @sec:gf-forward e dimostra la disuguaglianza di Hoeffding. Il Capitolo 11 dimostra il teorema del limite centrale per leggi con una funzione generatrice dei momenti finita vicino a 0. La dimostrazione usa la serie del @thm:mgf-moments e un teorema di continuità per le funzioni generatrici dei momenti. Il Capitolo 6 di P3 definisce la funzione caratteristica, dimostra il @thm:mgf-uniqueness e elimina la condizione sulla funzione generatrice dei momenti. I processi di ramificazione tornano nello studio delle catene di Markov nel Capitolo 12, e nei modelli di epidemie, di reazioni a catena nucleari e di diffusione dei geni.

## Altri libri

William Feller (1968) tratta le funzioni generatrici e i processi di ramificazione nei Capitoli 11 e 12 [@feller1968]. Geoffrey Grimmett e David Stirzaker (2020) dimostrano i teoremi di questo capitolo con gli stessi strumenti e aggiungono molti esercizi sui processi di ramificazione [@grimmett2020]. Joseph Blitzstein e Jessica Hwang (2019) usano le funzioni generatrici dei momenti per trovare leggi di somme [@blitzstein2019]. Graham, Knuth e Patashnik (1994) insegnano l'algebra delle funzioni generatrici nel Capitolo 7 [@graham1994].

## Lean

Mathlib ha la funzione generatrice dei momenti come `ProbabilityTheory.mgf X μ t`, l'integrale di $e^{tX}$ rispetto alla misura $\mu$, e il suo logaritmo `ProbabilityTheory.cgf`. La regola del prodotto del @thm:mgf-sum-independent è `ProbabilityTheory.IndepFun.mgf_add`, e `ProbabilityTheory.iIndepFun.mgf_sum` tratta $n$ variabili. I momenti derivano da `ProbabilityTheory.deriv_mgf_zero` e `ProbabilityTheory.iteratedDeriv_mgf_zero`, che richiedono 0 all'interno dell'insieme dove $e^{tX}$ è integrabile, come nel @thm:mgf-moments. La @prop:mgf-normal è `ProbabilityTheory.mgf_gaussianReal`, usata nell'@exr:gf-lean-mgf-normal. Mathlib dimostra che la funzione generatrice dei momenti complessa $\mathbb{E}[e^{zX}]$ determina la legge, in `MeasureTheory.Measure.ext_of_complexMGF_eq`. Non abbiamo trovato una versione per la funzione generatrice dei momenti reale nella forma del @thm:mgf-uniqueness. Mathlib non ha una funzione generatrice delle probabilità per variabili aleatorie a valori interi, quindi la libreria Lean del libro ne definisce una propria.
