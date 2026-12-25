---
title: Autovalori e autovettori
source: content/A1-linear-algebra/08-eigenvalues/index.md
source_hash: "3a84dd2b"
translator: agent
reviewed_by: ""
---

Una matrice sposta quasi ogni vettore fuori dalla sua retta. La matrice $A = \begin{bmatrix} 4 & 1 \\ 2 & 3 \end{bmatrix}$ manda $(1, 0)$ in $(4, 2)$ e $(0, 1)$ in $(1, 3)$, ed entrambe le immagini puntano in direzioni nuove. Ma manda $(1, 1)$ in $(5, 5)$ e $(1, -2)$ in $(2, -4)$. Questi due vettori restano sulla loro retta: il primo è dilatato di 5, il secondo di 2. La @fig:eigenvalues-opening mostra l'intero piano dopo $A$. La griglia diventa una griglia di parallelogrammi, e solo le due rette per $(1, 1)$ e $(1, -2)$ vanno in sé stesse.

::: figure fig:eigenvalues-opening {fig=a1-eigenvalues-opening width=1}
Due rette che non ruotano. (a) La griglia quadrata, la retta per $(1, 1)$ e la retta per $(1, -2)$, e i vettori $\mathbf{v}_1 = (\tfrac12, \tfrac12)$, $\mathbf{v}_2 = (\tfrac12, -1)$ e $\mathbf{x} = (\tfrac12, 0)$. (b) L'immagine della griglia tramite $A$. Il vettore $\mathbf{v}_1$ va in $5\mathbf{v}_1$ e $\mathbf{v}_2$ va in $2\mathbf{v}_2$, ciascuno sulla propria retta, mentre $\mathbf{x}$ va in $(2, 1)$ e lascia la sua retta.
:::

Un vettore di questo tipo è un autovettore, e il suo fattore di dilatazione è un autovalore. Perché dovremmo interessarci di poche direzioni speciali? Perché ogni altro vettore è una combinazione di queste, e su di esse la matrice agisce come una moltiplicazione per un numero. Scriviamo $(1, 0) = \tfrac23 (1, 1) + \tfrac13 (1, -2)$. Allora $A^{10}$ manda $(1, 0)$ in $\tfrac23 \cdot 5^{10} (1, 1) + \tfrac13 \cdot 2^{10} (1, -2)$, senza fare nessun prodotto tra matrici. Questa è la domanda del capitolo: come si trovano le direzioni che una matrice non ruota, e che cosa ci dicono sulle potenze $A^k$? Queste potenze descrivono un processo che si ripete più volte.

Troviamo gli autovalori come radici di un polinomio, il polinomio caratteristico, costruito dal determinante del Capitolo 7. Troviamo gli autovettori come spazi nulli. Quando ci sono abbastanza autovettori da formare una base, la matrice diventa diagonale in quella base e le sue potenze sono facili. Alcune matrici non hanno abbastanza autovettori, e alcune matrici reali hanno autovalori complessi; incontreremo entrambi i casi. Alla fine usiamo gli autovalori per trovare una formula per i numeri di Fibonacci, e calcoliamo il più grande autovalore di una matrice grande tramite moltiplicazioni ripetute. Il Capitolo 9 usa tutto questo per le catene di Markov, i grafi e le equazioni differenziali.

## Obiettivi

Dopo questo capitolo saprai:

- stabilire se un vettore è un autovettore di una matrice, e trovare gli autovettori di proiezioni, riflessioni, scorrimenti e rotazioni da un disegno;
- calcolare il polinomio caratteristico di una matrice e i suoi autovalori, e usare la traccia e il determinante come verifiche;
- trovare una base di ciascun autospazio, e dimostrare che gli autovettori di autovalori distinti sono linearmente indipendenti;
- stabilire se una matrice è diagonalizzabile, scrivere $A = PDP^{-1}$ e calcolare $A^k$;
- calcolare la forma reale di una matrice $2 \times 2$ con autovalori complessi, e leggere la sua rotazione e la sua dilatazione;
- risolvere una ricorrenza lineare come quella dei numeri di Fibonacci, e trovare il più grande autovalore di una matrice con il metodo delle potenze.

## Prerequisiti

Ti servono lo [[null-space|spazio nullo]] del Capitolo 4 e le [[basis|basi]] e la [[dimension|dimensione]] del Capitolo 5. Dal Capitolo 3 ti serve l'[[inverse-matrix|inversa]] e il criterio del @thm:invertible-elementary, e dal Capitolo 7 il [[determinant|determinante]], con il @thm:det-invertible ($A$ è invertibile esattamente quando $\det A \neq 0$) e lo sviluppo per [[cofactor|cofattori]]. Il Capitolo 6 mostra che le matrici $A$ e $P^{-1}AP$ descrivono un'unica applicazione lineare in due basi; riprendiamo nella @sec:diagonalization ciò che ce ne serve. La @sec:complex-eigenvalues usa i numeri complessi e ne richiama le regole. Dal volume compagno sulle dimostrazioni, il capitolo usa l'induzione.
