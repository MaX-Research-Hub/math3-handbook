---
title: Note
source: content/N4-ordinary-differential-equations/07-boundary-value/notes.md
source_hash: "15381983"
translator: agent
reviewed_by: ""
---

## Storia

George Green, un mugnaio di Nottingham con scarsa istruzione, stampò a proprie spese nel 1828 il suo saggio sull'elettricità e il magnetismo [@green1828]. Introdusse la parola potenziale e dimostrò la forma tridimensionale dell'identità di Lagrange @eq:bvp-lagrange. Nell'Articolo 5 del saggio prende una superficie conduttrice chiusa collegata alla terra e una carica unitaria in un punto $p$ interno. Il potenziale totale $U$ della carica e dell'elettricità che essa induce sulla superficie si annulla sulla superficie e si comporta come $1/r$ vicino a $p$. Con la sua identità Green scrive quindi il potenziale all'interno della superficie, assegnati i valori sulla superficie, come un integrale di quei valori rispetto alla densità che la carica unitaria induce. Questo $U$ è la funzione di Green dell'equazione di Laplace, e l'@exr:bvp-green-paper sviluppa il caso unidimensionale. Il saggio fu poco letto fino a quando William Thomson non lo trovò nel 1845.

Nel 1836 il primo volume della nuova rivista di Liouville pubblicò due memorie che fecero dei problemi al contorno per equazioni lineari del secondo ordine una materia a sé stante. Charles Sturm studiò gli zeri, i cambi di segno e i massimi delle soluzioni direttamente dall'equazione, senza risolverla [@sturm1836]. Joseph Liouville sviluppò una funzione arbitraria nelle soluzioni di un'equazione di questo tipo che soddisfano una condizione a ciascun estremo di una barra, come fa la serie di seni della @sec:bvp-eigen per l'equazione più semplice [@liouville1836]. Il Capitolo 8 racconta questa storia e dimostra i loro teoremi.

L'alternativa del @thm:bvp-alternative porta il nome di Ivar Fredholm, che la dimostrò nel 1903 per equazioni integrali con un nucleo continuo. Il legame tra problemi al contorno ed equazioni integrali con il nucleo $G$ fu un motivo principale di quella teoria, e Hilbert costruì su di esso la sua teoria degli sviluppi in autofunzioni.

Per problemi non lineari, Émile Picard usò le approssimazioni successive con la funzione di Green alla fine del XIX secolo, come nel @thm:bvp-nonlinear. Nel 1914 G. Bratu [@bratu1914] risolse $y'' + \lambda e^y = 0$ con valori al contorno nulli mediante un primo integrale. Trovò due soluzioni sotto un valore critico di $\lambda$, una a quel valore e nessuna sopra, con il numero $1.8745$ dell'@exr:bvp-bratu-paper. Il problema riapparve nella teoria della combustione ed è un classico banco di prova per i metodi numerici.

Le differenze finite per problemi al contorno risalgono ai primi tempi dell'analisi numerica, e la stima dell'errore del @thm:bvp-finite-difference mediante un principio di massimo discreto divenne il modello per molte dimostrazioni successive.

## Dove porta questo capitolo

Il Capitolo 8 studia il problema agli autovalori $-(P y')' + Q y = \lambda w y$ con condizioni separate. La funzione di Green della @prop:bvp-green-symmetric lo trasforma nel problema agli autovalori di un operatore integrale simmetrico compatto. Questo dà infiniti autovalori, un sistema ortogonale di autofunzioni e lo sviluppo di ogni funzione in esse. I teoremi di confronto di Sturm contano gli zeri delle autofunzioni, come suggerisce la @fig:bvp-eigenfunctions.

N7 dimostra il teorema spettrale per operatori autoaggiunti compatti, che il Capitolo 8 usa in una forma concreta. N8 tratta le serie di Fourier della @sec:bvp-eigen in modo autonomo, con la convergenza che qui si dà per ipotesi. N9 separa le equazioni del calore, delle onde e di Laplace, il che porta ai problemi al contorno di questo capitolo, e costruisce funzioni di Green nel piano e nello spazio. C1 tratta sistemi tridiagonali e a banda e i metodi per problemi rigidi e instabili richiesto dal @pit:bvp-shooting-unstable.

## Altri libri

[@teschl2012, Capitolo 5] tratta i problemi al contorno nel contesto degli operatori simmetrici compatti, con equazioni di Sturm-Liouville, teoria delle oscillazioni e problemi periodici. [@ascherbook1995] è il testo standard sulla soluzione numerica. Il suo Capitolo 3 dà la teoria dei problemi al contorno con funzioni di Green e condizionamento, il Capitolo 4 tratta il metodo del tiro e il tiro multiplo, e il Capitolo 8 i sistemi non lineari che i metodi producono.

Mathlib non ha problemi al contorno né funzioni di Green. Gli integrali dell'@exr:bvp-lean usano `intervalIntegral` con `integral_id`, `intervalIntegral.integral_div`, `intervalIntegral.integral_sub` e `intervalIntegral.integral_const` [@mathlib2026].
