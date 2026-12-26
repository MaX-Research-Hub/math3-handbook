---
title: Note
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/notes.md
source_hash: "ea38462a"
translator: agent
reviewed_by: ""
---

## Storia

L'algoritmo di Euclide è più antico dei polinomi. Simon Stevin lo applicò ai polinomi nel sedicesimo secolo, e le dimostrazioni della @sec:minp-polynomials riprendono le dimostrazioni per gli interi del Capitolo 9 di F1.

Arthur Cayley enunciò il teorema di Cayley-Hamilton nella sua memoria del 1858 sulle matrici [@cayley1858]. Lo verificò per matrici $2 \times 2$, disse di averlo verificato anche per matrici $3 \times 3$ e non ritenne necessaria una dimostrazione generale. William Rowan Hamilton ne aveva trovato un caso pochi anni prima, per funzioni lineari di quaternioni [@hamilton1853]. Ferdinand Georg Frobenius diede la prima dimostrazione generale nel 1878 [@frobenius1878]. Nello stesso articolo definì il polinomio di minimo grado che annulla una matrice. Mostrò che divide ogni polinomio che annulla la matrice e che ha gli stessi fattori irriducibili del polinomio caratteristico. Thomas Hawkins racconta questa storia, e come si collega al lavoro di Weierstrass e Kronecker sulle forme canoniche [@hawkins1977].

Camille Jordan usò la scomposizione in una parte diagonale e una nilpotente nel suo lavoro del 1870 sui gruppi di sostituzioni. Claude Chevalley ne fece uno strumento per i gruppi algebrici nel 1951 [@chevalley1951], e la scomposizione porta ora entrambi i nomi. Su un campo come $\mathbb{F}_p(t)$, un polinomio può essere irriducibile e avere comunque una radice multipla in un campo più grande. Lì la parte semisemplice di un operatore può non esistere, e la teoria richiede campi perfetti.

N. J. Fine e I. N. Herstein contarono le matrici nilpotenti su un campo finito nel 1958 [@fine1958]. La loro risposta $q^{n^2 - n}$ è semplice, e ogni dimostrazione nota è più lunga dell'enunciato.

## Dove porta questo capitolo

Il Capitolo 6 prende una componente primaria $\ker (T - \lambda I)^e$, studia l'operatore nilpotente $T - \lambda I$ su di essa e trova una base di catene: la forma di Jordan. Il Capitolo 7 legge $V$ come modulo su $F[x]$, dove $x$ agisce come $T$. Allora l'aritmetica della @sec:minp-polynomials diventa la teoria dell'intero spazio, e la forma canonica razionale segue su ogni campo. In D1, Capitolo 6, una ricorrenza lineare ha un polinomio caratteristico: è il polinomio minimo dello shift sullo spazio delle sue soluzioni. La successione di Krylov ritorna nell'algebra lineare numerica, nel Capitolo 14, dove i metodi di Lanczos e Arnoldi lavorano con $v, Av, A^2 v, \dots$ e non formano mai la matrice $A^k$.

## Altri libri

[@axler2024, Capitolo 5] costruisce la teoria degli autovalori a partire dal polinomio minimo, senza determinanti, e dimostra il teorema di Cayley-Hamilton solo dopo. [@hoffmankunze1971, Capitoli 4 e 6] dimostra l'aritmetica di $F[x]$ e la scomposizione primaria con le proiezioni $E_i$ come polinomi in $T$, e la scomposizione in una parte diagonalizzabile e una nilpotente. [@roman2008, Capitolo 8] dà gli stessi risultati nel linguaggio dei moduli. [@hornjohnson2013, Sezione 3.3] tratta il polinomio minimo di una matrice complessa e il suo legame con la forma di Jordan del Capitolo 6. [@lang2002, Capitolo XIV] dimostra il teorema di Cayley-Hamilton su un anello commutativo.
