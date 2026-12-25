---
title: Note
source: content/A1-linear-algebra/03-matrices/notes.md
source_hash: "27206b91"
translator: agent
reviewed_by: ""
---

## Storia

Per molto tempo una tabella quadrata di numeri era solo un modo per calcolare un determinante. James Joseph Sylvester usò nel 1850 la parola matrice per una tabella di questo tipo [@oconnor1996]. Arthur Cayley trasformò la tabella in un oggetto con la propria algebra nella sua memoria del 1858 [@cayley1858]. Definì la somma e il prodotto tra matrici, la matrice che agisce come 1 e l'inversa di una matrice. Notò anche che il prodotto dipende dall'ordine. Arrivò al prodotto dalla composizione di due cambiamenti lineari di variabili, che è il @thm:product-composition. Cayley lavorò principalmente con matrici $2 \times 2$ e $3 \times 3$, e scrisse di aver verificato alcuni dei suoi risultati solo per queste dimensioni.

L'eliminazione è molto più antica delle matrici, e la @sec:lu mostra che si tratta di una fattorizzazione scritta in un'altra forma. Nel 1948 Alan Turing studiò gli errori dell'eliminazione sui primi computer [@turing1948]. Descrisse il metodo come la fattorizzazione di una matrice in una matrice triangolare inferiore e una triangolare superiore. Il nome LU e la visione moderna, in cui un algoritmo è una fattorizzazione, nacquero da quel lavoro. [@golubvanloan2013, Capitolo 3] presenta l'eliminazione in questo modo, con i dettagli del pivoting e del conteggio delle operazioni.

Per più di un secolo si è dato per scontato che il prodotto di due matrici $n \times n$ richieda circa $n^3$ moltiplicazioni. Nel 1969 Volker Strassen dimostrò che sette prodotti di blocchi bastano per un prodotto di matrici a blocchi $2 \times 2$, quindi bastano circa $n^{2.81}$ operazioni [@strassen1969]. L'@exr:strassen riprende le sue formule. Metodi successivi abbassarono ulteriormente l'esponente, sotto $2.38$, ma le loro costanti sono così grandi che i programmi non li usano. Il prodotto a blocchi della @sec:blocks, che mantiene il conteggio $n^3$ e usa bene la memoria del computer, è quello che usano le librerie veloci.

## Dove porta questo capitolo

Le matrici sono il linguaggio del resto di questo volume. Il Capitolo 4 studia lo spazio delle colonne e lo spazio nullo di una matrice, i due sottospazi che la @fig:singular-collapse mostra per una matrice singolare. Il Capitolo 6 mostra che ogni applicazione lineare tra spazi di dimensione finita ha una matrice, come promette l'@rem:every-linear-map, e che un cambiamento di base è un prodotto $P^{-1}AP$. Il Capitolo 7 definisce il determinante, che stabilisce quando una matrice quadrata è invertibile e fornisce il fattore d'area di un'applicazione del piano. Il Capitolo 8 trova le direzioni che una matrice si limita a dilatare, e con esse le potenze $A^k$; il Capitolo 9 usa queste potenze per le passeggiate nei grafi e per le catene di Markov. Il Capitolo 11 risolve i problemi di minimi quadrati con $A^{\mathsf T}A$, e il Capitolo 12 dimostra che ogni matrice simmetrica possiede un insieme completo di direzioni perpendicolari che essa si limita a dilatare.

Fuori da questo volume, ogni programma che disegna immagini in due o tre dimensioni usa matrici $3 \times 3$ e $4 \times 4$, con il trucco dell'@exr:translation-trick per i movimenti. La fattorizzazione LU, con le sue molte varianti per matrici a banda e sparse, è il cuore dei programmi per circuiti, strutture e previsioni del tempo. Il prodotto di matrici grandi è il calcolo principale delle reti neurali.

## Altri libri

[@strang2023, Capitolo 2] tratta lo stesso materiale nello stesso ordine, dall'eliminazione ad $A = LU$, trasposte e permutazioni, con molti esempi numerici. [@axler2024, Capitolo 3] parte dalle applicazioni lineari e definisce la matrice di un'applicazione solo dopo le basi; leggilo dopo il Capitolo 6 di questo volume. [@golubvanloan2013, Capitolo 1] tratta il prodotto tra matrici come un calcolo, con i blocchi e la memoria del computer, e il Capitolo 3 dello stesso libro tratta la fattorizzazione LU.
