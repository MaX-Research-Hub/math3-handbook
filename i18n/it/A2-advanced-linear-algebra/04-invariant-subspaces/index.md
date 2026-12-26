---
title: Somme dirette e sottospazi invarianti
source: content/A2-advanced-linear-algebra/04-invariant-subspaces/index.md
source_hash: "4dbd0776"
translator: agent
reviewed_by: ""
---

Sia $A$ la matrice $3 \times 3$ qui sotto. Essa trasforma ogni vettore del piano $z = 0$ in un vettore dello stesso piano: la terza componente di $A(x, y, 0)$ è $0$. Su questo piano, $A$ ruota ogni vettore di $45^\circ$ e lo dilata di $\sqrt{2}$. Quindi nessuna retta del piano viene portata in sé, e il piano non contiene alcun autovettore reale. Il vettore $e_3 = (0, 0, 1)$ lascia la sua retta: $Ae_3 = (1, 0, 2)$. Ma il vettore $(1, 1, 2)$ è un autovettore con autovalore $2$, e la sua retta insieme al piano riempie $\mathbb{R}^3$. La @fig:inv-opening mostra il piano, la retta e il vettore che lascia la sua retta.
$$ A = \begin{bmatrix} 1 & -1 & 1 \\ 1 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}, \qquad [A]_{\mathcal{B}} = \begin{bmatrix} 1 & -1 & 0 \\ 1 & 1 & 0 \\ 0 & 0 & 2 \end{bmatrix}. $$
Nella base $\mathcal{B} = (e_1, e_2, (1, 1, 2))$, la matrice di $A$ si spezza in un blocco $2 \times 2$ per il piano e un blocco $1 \times 1$ per la retta. Il blocco relativo al piano è la matrice di rotazione e dilatazione di A1, e il polinomio caratteristico di $A$ è $(x^2 - 2x + 2)(x - 2)$.

::: figure fig:inv-opening {fig=a2-inv-opening width=0.9}
Il piano $z = 0$ viene portato in sé da $A$: un vettore $u$ del piano e la sua immagine $Au$ stanno entrambi in esso. Il vettore $e_3$ lascia la sua retta, mentre la retta di $(1, 1, 2)$ viene portata in sé.
:::

Una matrice che ammette una base di autovettori scompone lo spazio in rette che la matrice mantiene. Una rotazione del piano non lascia invariata alcuna retta, e una matrice reale può avere troppo pochi autovettori. Cerchiamo allora pezzi più grandi: sottospazi che l'operatore porta in sé. Questi sottospazi invarianti sono lo strumento principale della Parte II, dove conducono alla forma di Jordan. Questo capitolo fornisce il linguaggio: somme dirette di molti sottospazi, le proiezioni che scompongono un vettore nelle sue parti, i sottospazi invarianti e le matrici a blocchi che essi determinano. Sui numeri complessi, dimostra che ogni operatore ha una matrice triangolare superiore.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se una somma di più sottospazi è diretta, mediante cinque criteri equivalenti;
- trovare un complemento di un sottospazio, e la matrice della proiezione su un sottospazio lungo un complemento;
- distinguere una proiezione obliqua da una ortogonale;
- trovare i sottospazi invarianti di un operatore, e la restrizione dell'operatore a essi;
- scrivere la matrice triangolare a blocchi di un operatore con un sottospazio invariante, e scomporre il suo polinomio caratteristico;
- triangolarizzare un operatore il cui polinomio caratteristico si spezza, a mano e con l'algoritmo di deflazione;
- trovare un autovettore comune di operatori che commutano, e diagonalizzare insieme operatori diagonalizzabili che commutano.

## Prerequisiti

Da A1 usiamo [[subspace-sum|somme di sottospazi]] e [[direct-sum|somme dirette]] di due sottospazi, [[basis|basi]] e [[dimension|dimensione]], e la [[matrix-of-map|matrice di un'applicazione lineare]] in una base con [[similar-matrices|matrici simili]]. Usiamo il [[determinant|determinante]] con il suo sviluppo per cofattori, gli [[eigenvalue|autovalori]] e gli [[eigenspace|autospazi]] di una matrice, il [[characteristic-polynomial|polinomio caratteristico]] e le matrici [[diagonalizable|diagonalizzabili]]. La Sezione 4.2 fa un confronto con la [[orthogonal-projection|proiezione ortogonale]] di A1, Capitolo 10. Dai primi capitoli di questo libro usiamo gli spazi vettoriali su un campo qualsiasi $F$ e il fatto che ogni spazio ammette una base. Usiamo inoltre lo spazio quoziente $V/U$ del Capitolo 2 e la sua base di classi laterali.
