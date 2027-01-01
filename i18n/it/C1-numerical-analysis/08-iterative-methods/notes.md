---
title: Note
source: content/C1-numerical-analysis/08-iterative-methods/notes.md
source_hash: "d469909e"
translator: agent
reviewed_by: ""
---

## Cenni storici

C. G. J. Jacobi [@jacobi1845] risolse nel 1845 le equazioni normali di un problema ai minimi quadrati con un metodo che prima rendeva la matrice fortemente diagonale e poi iterava, e P. L. von Seidel [@seidel1874] pubblicò nel 1874 il metodo che usa subito i nuovi valori, sempre per i minimi quadrati. L. F. Richardson [@richardson1911] usò l'iterazione con passo fisso e con una successione di passi per le tensioni in una diga in muratura nel 1910.

Il calcolatore elettronico richiedeva un ordine fisso delle incognite, e con esso arrivò la teoria. S. P. Frankel [@frankel1950] e D. M. Young, nella sua tesi del 1950 pubblicata nel 1954 [@young1954], introdursero il sovrarilassamento con un fattore fisso e determinarono il fattore ottimale per le matrici ordinate in modo coerente. E. Reich [@reich1949] dimostrò nel 1949 che Gauss-Seidel converge per matrici simmetriche definite positive, A. M. Ostrowski [@ostrowski1954] estese questo risultato al SOR nel 1954 e W. Kahan [@kahan1958] dimostrò la disuguaglianza $\rho(G_\omega) \ge \lvert \omega - 1 \rvert$ nella sua tesi del 1958. Il libro di R. S. Varga del 1962 [@varga2000] raccolse questa teoria.

L. V. Kantorovich [@kantorovich1948] dimostrò la sua disuguaglianza nel 1948, in un lungo articolo sull'analisi funzionale e i metodi numerici, e la usò per la velocità di convergenza della discesa più ripida. M. R. Hestenes ed E. Stiefel [@hestenes1952] pubblicarono nel 1952 il gradiente coniugato come metodo che termina in $n$ passi. Gli errori di arrotondamento compromettevano l'arresto in un numero finito di passi e il metodo fu usato poco per vent'anni. Ritornò come metodo iterativo negli anni Settanta, quando J. A. Meijerink e H. A. van der Vorst [@meijerink1977] lo combinarono con il precondizionatore dato dalla fattorizzazione di Cholesky incompleta. Y. Saad e M. H. Schultz [@saad1986] diedero GMRES per sistemi non simmetrici nel 1986. Il comportamento del gradiente coniugato in virgola mobile fu spiegato da A. Greenbaum e Z. Strakoš e altri a partire dagli anni Ottanta [@greenbaum1997; @meurantstrakos2006].

## Dove porta

Il problema modello ritorna nel volume sulle equazioni differenziali alle derivate parziali, con i metodi multigrid, che lo risolvono con un lavoro $O(n)$, e con la decomposizione di dominio, che suddivide la griglia tra molti processori. Il volume C3, Algebra lineare numerica, tratta i metodi di Krylov in modo completo: GMRES e la sua convergenza per matrici non normali, la famiglia del gradiente biconiugato, MINRES, il processo di Lanczos e l'analisi dei precondizionatori. Il Capitolo 9 usa gli stessi spazi di Krylov per calcolare gli autovalori, e il Capitolo 12 risolve i sistemi lineari dei metodi impliciti, per i quali i metodi di Krylov precondizionati sono la scelta standard quando i sistemi sono di grandi dimensioni.

## Altri libri

Saad [@saad2003] è il testo di riferimento sui metodi di Krylov e i precondizionatori. Varga [@varga2000] resta il riferimento per la teoria classica di Jacobi, Gauss-Seidel e SOR. Greenbaum [@greenbaum1997] tratta la teoria della convergenza, incluso il gradiente coniugato in virgola mobile, e la rassegna di Meurant e Strakoš [@meurantstrakos2006] approfondisce questa direzione. Trefethen e Bau [@trefethenbau1997] offrono una breve e chiara esposizione di Arnoldi, GMRES, Lanczos e gradiente coniugato, e Golub e Van Loan [@golubvanloan2013] presentano gli algoritmi.
