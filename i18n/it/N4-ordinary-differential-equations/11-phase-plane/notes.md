---
title: Note
source: content/N4-ordinary-differential-equations/11-phase-plane/notes.md
source_hash: "f23ef53c"
translator: agent
reviewed_by: ""
---

## Storia

Henri Poincaré pubblicò la sua memoria sulle curve definite da un'equazione differenziale in quattro parti, dal 1881 al 1886 [@poincare1881a]. Si chiese che cosa si possa dire delle soluzioni di $\frac{dy}{dx} = \frac{Y(x, y)}{X(x, y)}$ senza risolverla. Trovò i punti singolari e ne definì i tipi: la sella (col), il nodo (nœud), il fuoco (foyer) e il centro (centre). Introdusse inoltre l'indice di una curva chiusa come numero di giri del campo lungo di essa. Con l'indice dimostrò che una curva integrale chiusa circonda punti singolari i cui indici hanno somma $1$, l'enunciato del @thm:phpl-orbit-encloses. La memoria introdusse anche i cicli limite, oggetto del Capitolo 12.

Ivar Bendixson riprese le questioni di Poincaré in un lungo articolo del 1901 [@bendixson1901]. Tra i suoi risultati vi è il criterio che porta il suo nome: in una regione dove la divergenza $\frac{\partial X}{\partial x} + \frac{\partial Y}{\partial y}$ ha segno costante, non esiste alcuna curva integrale chiusa. La sua dimostrazione è quella con il teorema di Green data qui per $B = 1$. In una breve nota del 1937 Henri Dulac moltiplicò il campo per una funzione prima di calcolare la divergenza [@dulac1937], e questo dà il @thm:phpl-dulac. La ricerca di un moltiplicatore di questo tipo è un'arte, e l'@ex:phpl-dulac-lv mostra che il fattore integrante di un primo integrale è il primo tentativo naturale.

Alfred Lotka studiò un ospite e un parassita nel Capitolo VIII del suo libro del 1925 sulla biologia fisica [@lotka1925]. Scrisse le due equazioni della @def:phpl-lotka-volterra, trovò che le curve integrali sono chiuse e calcolò il periodo delle piccole oscillazioni. Vito Volterra giunse alle stesse equazioni in modo indipendente. Suo genero, il biologo Umberto D'Ancona, aveva scoperto che la quota di pesci predatori nei pescati dei porti dell'Adriatico aumentò durante la prima guerra mondiale, quando la pesca era scarsa. Volterra lo spiegò con il modello. La sua nota su Nature del 1926 enuncia tre leggi [@volterra1926]. Le popolazioni variano periodicamente. Le loro medie su un periodo non dipendono dai valori iniziali. La pesca che rimuove entrambe le specie in proporzione ai loro numeri alza la media delle prede e abbassa quella dei predatori. L'@exr:phpl-volterra-paper le approfondisce.

Il teorema della tangente che ruota, il @lem:phpl-hopf, è molto più antico come convinzione che come dimostrazione. Heinz Hopf lo dimostrò nel 1935 con l'applicazione che manda una coppia di parametri nella direzione della secante [@hopf1935], la dimostrazione dell'@exr:phpl-hopf.

## Dove porta questo capitolo

Il Capitolo 12 studia gli insiemi limite delle orbite nel piano. Il teorema di Poincaré e Bendixson dice che una semiorbita limitata senza equilibri nel suo insieme limite tende a un'orbita chiusa. Con regioni intrappolanti costruite dalle nullcline, come nella @sec:phpl-nullclines, si dimostra che le equazioni di van der Pol e di Liénard hanno cicli limite. L'indice e il criterio di Dulac di questo capitolo limitano i luoghi dove questi cicli possono stare. I volumi G1 e G2 trattano l'indice come grado di un'applicazione da una circonferenza a una circonferenza. Dimostrano il teorema di Poincaré e Hopf: gli indici di un campo vettoriale su una superficie chiusa hanno per somma la sua caratteristica di Eulero. Il volume G3 dimostra il teorema della tangente che ruota per curve con spigoli. N10 studia i flussi nel piano in famiglie, con la biforcazione di Hopf, in cui un fuoco perde la stabilità e nasce un ciclo limite, e la stabilità strutturale dei ritratti.

## Altri libri

[@strogatz2018, Capitoli 6 e 7] trattano il piano delle fasi al livello di questo capitolo, con molti modelli. Il Capitolo 6 contiene le nullcline, i sistemi conservativi e reversibili, il pendolo e l'indice di una curva, e il Capitolo 7 esclude le orbite chiuse con sistemi gradiente, funzioni di Ljapunov e il criterio di Dulac. [@hirsch2013, Capitoli 9 e 11] presentano le nullcline, i sistemi gradiente e hamiltoniani, e poi i sistemi predatore-preda e le specie in competizione come applicazioni in biologia. [@teschl2012, Capitolo 7] tratta sistemi piani provenienti dall'ecologia e dall'ingegneria elettrica prima del teorema di Poincaré e Bendixson.

Mathlib non ha ritratti di fase, né l'indice di un campo vettoriale, né il criterio di Bendixson e Dulac. Il suo teorema della divergenza, `MeasureTheory.integral_divergence_of_hasFDerivWithinAt_off_countable`, vale su rettangoli, il che non basta per l'interno di un'orbita chiusa. La dimostrazione dell'@exr:phpl-lean usa `HasDerivAt.pow`, `HasDerivAt.cos` e `is_const_of_deriv_eq_zero` [@mathlib2026].
