---
title: Note
source: content/S15-polynomials-and-quadratic-equations/05-factoring/notes.md
source_hash: "851a88b3"
translator: agent
reviewed_by: ""
---

## Storia

Il massimo comun divisore della Sezione 1 ha un antico antenato. Il Libro VII degli *Elementi* di Euclide, intorno al 300 a.C., trova la massima misura comune di due numeri interi: si sottrae il numero minore dal maggiore più volte, finché i due numeri diventano uguali [@heath1921v1]. È l'algoritmo di Euclide. Con la divisione al posto della sottrazione ripetuta è ancora oggi il metodo standard per trovare il massimo comun divisore di due numeri grandi.

La scomposizione dei polinomi aveva bisogno di lettere per i numeri, ed è arrivata solo con l'algebra di Viète e Harriot intorno al 1600, che il Capitolo 6 descrive. Prima di allora, al-Khwārizmī e i suoi seguaci risolvevano i problemi di secondo grado con i diagrammi di quadrati e rettangoli [@oconnor1999a], simili alle nostre tessere.

La scomposizione dei numeri grandi ha una lunga storia a parte. Pierre de Fermat, avvocato a Tolosa che faceva matematica nel tempo libero [@oconnor2002f], ideò un nuovo metodo per scomporre i numeri grandi, e lo mostrò su $2027651281 = 44021 \cdot 46061$ [@oconnor2018p]. I due fattori sono vicini tra loro, ed è proprio il caso in cui il metodo dell'@exr:fac-fermat è veloce. Fermat ipotizzò anche che i numeri $2^{n} + 1$ sono primi ogni volta che $n$ è una potenza di 2. Lo sono per $n = 1, 2, 4, 8$ e $16$. Ma Leonhard Euler mostrò poi che $2^{32} + 1 = 4294967297$ ha il fattore 641 [@oconnor2018p].

Oggi la difficoltà della scomposizione è utile. Nel 1978 Rivest, Shamir e Adleman descrissero un cifrario in cui un numero che tutti possono vedere è il prodotto di due primi grandi [@rivest1978]. Moltiplicare i primi è veloce. Il cifrario è sicuro solo perché nessuno conosce un metodo veloce per ritrovare i primi a partire dal prodotto.

## Dove porta

Il Capitolo 6 usa la forma scomposta per risolvere le equazioni: $(x + 2)(x + 3) = 0$ esattamente quando $x = -2$ oppure $x = -3$. Per i trinomi che non si scompongono con i numeri interi, il Capitolo 7 completa il quadrato, e il Capitolo 8 dà la formula per le radici e il criterio per la scomposizione con il discriminante $b^2 - 4ac$.

La regola della somma e del prodotto ritorna nel Capitolo 11 come formule di Viète: le radici $r$ e $s$ di $x^2 + bx + c = 0$ hanno somma $-b$ e prodotto $c$. In S17 i polinomi di grado superiore si dividono per $x - r$, e il teorema del fattore dice quando $x - r$ è un fattore.

## Altri libri

Gelfand e Shen [@gelfand1993] propongono molti problemi di scomposizione, come l'@exr:fac-hidden-square, in cui si aggiunge e si sottrae un termine per formare un quadrato. Rusczyk [@rusczyk2007] tratta in dettaglio la somma e il prodotto dei numeri in un trinomio, con problemi come l'@exr:fac-which-b. Jacobs [@jacobs1979] scompone i trinomi con le aree dei rettangoli, come nell'introduzione del capitolo. Il libro giapponese per la terza media [@kodaira1992b] scompone con i prodotti notevoli e con una nuova lettera per una parentesi, come nell'@exr:fac-substitution.
