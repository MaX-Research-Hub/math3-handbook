---
title: Problemi indecidibili in matematica
source: content/F5-computability/07-reductions/07-rice-mathematics.md
source_hash: "5abfc991"
translator: agent
reviewed_by: ""
---

Le parole compaiono in molte parti della matematica, e con loro compaiono problemi indecidibili. Questa sezione ne nomina due e poi chiede che cosa dica un problema indecidibile su una singola domanda.

## Matrici

Dato un insieme finito di matrici quadrate a coefficienti interi, esiste un qualche prodotto di esse, ammettendo ripetizioni, uguale alla matrice nulla? Un tale insieme si dice *mortale*. La coppia
$$ A = \begin{pmatrix} 1 & 0 & 0 \\ 0 & 1 & 1 \\ 1 & 1 & 0 \end{pmatrix}, \qquad B = \begin{pmatrix} 0 & 1 & 0 \\ -1 & 1 & 0 \\ 1 & 0 & 0 \end{pmatrix} $$
è mortale: $B A B B A B = 0$, e nessun prodotto più corto è $0$ (@fig:rice-mortality). La matrice $A$ ha determinante $-1$, quindi le sue potenze non sono mai $0$. $B$ è singolare, ma $B^4 = -B$, quindi ogni potenza di $B$ è $\pm B$, $\pm B^2$ oppure $\pm B^3$, e nessuna di queste è $0$. Lo zero richiede entrambe le matrici.

::: figure fig:rice-mortality {fig=f5-rice-mortality width=1.0}
I prodotti $B$, $B A$, $B A B$, fino a $B A B B A B$, un fattore in più a destra a ogni passo. Il rango del prodotto scende da $2$ a $1$ e poi a $0$. Ogni matrice è disegnata come una griglia dei suoi elementi, con gli zeri lasciati vuoti.
:::

::: theorem thm:rice-mortality (Paterson; enunciato) {lean="none: the book states this result without a proof"}
Nessun algoritmo decide, per ogni insieme finito di matrici $3 \times 3$ a coefficienti interi, se sia mortale.
:::

Paterson dimostrò questo nel 1970 con una riduzione dal problema di corrispondenza di Post. Per insiemi finiti di matrici $2 \times 2$ la domanda è aperta.

## Equazioni in interi

Il decimo problema di Hilbert del 1900 chiedeva un metodo che decidesse se un'equazione polinomiale a coefficienti interi, come $x^2 - 2 y^2 = 1$, abbia una soluzione in interi. Matiyasevič dimostrò nel 1970, completando il lavoro di Davis, Putnam e Robinson, che un tale metodo non esiste. La dimostrazione mostra che ogni insieme elencabile è l'insieme degli $a$ per i quali un certo polinomio fisso $p(a, x_1, \dots, x_k) = 0$ ha una soluzione in numeri naturali [@matiyasevich1970]. Prendendo $K$ come insieme si ottiene una riduzione da $K$ al problema, una volta che ogni incognita $x$ viene sostituita con $a^2 + b^2 + c^2 + d^2$, poiché per Lagrange le somme di quattro quadrati sono i numeri naturali. Il Capitolo 13 lo dimostra.

## Una domanda alla volta

Un problema indecidibile è una famiglia di domande per la quale non esiste un unico metodo che le risponda tutte. Ogni domanda ha una risposta. Per ogni $e$ fisso, o $e \in K$ o $e \notin K$, quindi uno dei due programmi «rispondi $1$» e «rispondi $0$» risponde correttamente alla domanda «$e \in K$?», anche se potremmo non sapere quale. Ciò che manca è un metodo uniforme.

Una singola domanda può comunque essere inaccessibile. Prendi una teoria coerente che un programma possa elencare e che contenga abbastanza aritmetica. Il Capitolo 9 mostra che esistono programmi $P_e$ tali che $P_e$ non si ferma su $e$, ma la teoria non può dimostrarlo.

::: check chk:rice-mathematics
1. L'insieme $\{ A \}$, con $A$ la matrice sopra, è mortale? E $\{ B \}$?
2. Per ogni $e$, un programma con uscita costante risponde «$e \in K$?». Perché questo non contraddice il @thm:halt-halting?
3. La domanda «$x^2 - 2y^2 = 1$ ha una soluzione in interi?» è decidibile?
:::
