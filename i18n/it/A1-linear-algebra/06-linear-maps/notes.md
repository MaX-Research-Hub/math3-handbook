---
title: Note
source: content/A1-linear-algebra/06-linear-maps/notes.md
source_hash: "9f483705"
translator: agent
reviewed_by: ""
---

## Storia

Le matrici entrarono in matematica come modo breve di scrivere applicazioni lineari. Nel 1858 Arthur Cayley scrisse una sostituzione lineare $x' = ax + by$, $y' = cx + dy$ mediante la sua tabella di coefficienti e nient'altro. Trovò il prodotto di due tabelle eseguendo una sostituzione dopo l'altra, cioè il @thm:composition-matrix per le basi canoniche [@cayley1858]. Quindi il prodotto tra matrici fu definito fin dal primo giorno come composizione di applicazioni, anche se le applicazioni erano scritte come formule, non come funzioni su uno spazio.

Giuseppe Peano diede i primi assiomi di uno spazio vettoriale reale nel 1888, sotto il nome di sistema lineare [@peano2000]. Nello stesso libro definì le applicazioni lineari tra questi sistemi, che chiamò operazioni distributive. Osservò che le applicazioni da un sistema a un altro formano ancora un sistema lineare, lo spazio $\mathcal{L}(V, W)$ della @sec:maps-and-examples. Pochi matematici lessero questa parte del suo libro a quell'epoca. La visione astratta delle applicazioni lineari entrò nel corso standard molto più tardi, insieme agli assiomi di uno spazio vettoriale [@moore1995].

Le coordinate omogenee provengono dalla geometria proiettiva del XIX secolo, dove danno i punti all'infinito di un piano come vettori con ultima componente 0, come nella @sec:graphics. La grafica al computer le ha adottate negli anni Sessanta, perché trasformano ogni passo da un modello allo schermo in un prodotto tra matrici. [@foley1990, Capitolo 5] dà l'insieme completo delle trasformazioni in questa forma.

## Dove porta questo capitolo

Il Capitolo 7 aggiunge il determinante alla lista del @thm:invertible-matrix, e mostra che matrici simili hanno lo stesso determinante. Quindi ogni operatore su uno spazio di dimensione finita ha un determinante, come ha una traccia. Il Capitolo 8 cerca una base in cui la matrice di un operatore sia diagonale, come per l'applicazione della @fig:two-bases-one-map. I suoi vettori sono gli autovettori, e l'@eq:change-of-basis diventa $A = PDP^{-1}$. Il Capitolo 9 usa questo per calcolare le potenze $A^k$ per passeggiate e catene di Markov. Il Capitolo 10 aggiunge lunghezze e angoli, e il cambio di base diventa più semplice per basi ortonormali, dove $P^{-1} = P^{\mathsf T}$. Il Capitolo 12 mostra che ogni matrice simmetrica è simile a una matrice diagonale mediante una $P$ ortogonale.

Il teorema del rango ritorna in molte forme. Nella teoria delle equazioni differenziali conta le soluzioni di un'equazione lineare. Nella teoria dei codici mette in relazione la lunghezza di un codice con il numero dei suoi controlli di parità. In topologia lo stesso conteggio, eseguito lungo una catena di applicazioni lineari, dà la caratteristica di Eulero di una superficie.

La matrice di proiezione della @sec:graphics è la proiezione di ogni programma di grafica, con due numeri in più per la profondità più vicina e più lontana che disegna. Le schede grafiche di computer e telefoni sono costruite per moltiplicare matrici $4 \times 4$ per vettori con quattro componenti, miliardi di volte al secondo.

## Altri libri

[@axler2024, Capitolo 3] tratta le applicazioni lineari tra spazi astratti con grande cura, dimostra il teorema del rango come facciamo noi, e definisce la matrice di un'applicazione in due basi; la sua notazione è $\mathcal{M}(T)$. [@halmos1958, Capitolo 2] è l'opera classica sulle trasformazioni lineari di spazi a dimensione finita, con cambio di base e similitudine. [@treil2026, Capitoli 1 e 2] scrive la matrice di un'applicazione come $[T]_{\mathcal{C}\mathcal{B}}$, come fa questo libro, e il cambio di coordinate nella stessa forma. [@strang2023, Capitolo 8] dà molti esempi di trasformazioni lineari e delle loro matrici, con derivate e integrali. Per la grafica, [@foley1990, Capitoli 5 e 6] tratta le trasformazioni e le proiezioni di visualizzazione in tre dimensioni. [@hornjohnson2013, Sezione 0.4] raccoglie i fatti sul rango, con la disuguaglianza dell'@exr:sylvester-rank. La libreria Lean di questo libro si basa su Mathlib [@mathlib2026], le cui applicazioni lineari sono il tipo `V →ₗ[K] W`.
