---
title: Il teorema di Cayley-Hamilton
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/04-minp-cayley-hamilton.md
source_hash: "cf65264a"
translator: agent
reviewed_by: ""
---

Il conteggio della dimensione della sezione precedente dà un polinomio annullante di grado al massimo $n^2$. In realtà si può fare molto meglio: il polinomio caratteristico $\chi_A(x) = \det(xI - A)$, di grado $n$, annulla $A$.

::: theorem thm:minp-cayley-hamilton (Teorema di Cayley-Hamilton)
Per ogni matrice $A$ di dimensione $n \times n$ a coefficienti in un campo $F$ vale $\chi_A(A) = 0$. Quindi $m_A$ divide $\chi_A$ e $\deg m_A \leq n$. Lo stesso vale per un operatore $T$ su uno spazio di dimensione $n$.
:::

::: lean thm:minp-cayley-hamilton
:::

Per $n = 2$ il teorema dice che $A^2 - (\operatorname{tr} A) A + (\det A) I = 0$, cosa che puoi verificare dagli elementi. Per la matrice iniziale, $\operatorname{tr} A = 5$ e $\det A = -2$, e l'uguaglianza diventa $A^2 = 5A + 2I$.

::: pitfall pit:minp-fake-proof (Sostituire A nel determinante)
«Poni $x = A$ in $\det(xI - A)$ per ottenere $\det(AI - A) = \det 0 = 0$.» Questa non è una dimostrazione. Il numero $\det(AI - A)$ è uno scalare, mentre $\chi_A(A)$ è una matrice. Gli elementi di $xI - A$ sono polinomi in una variabile scalare $x$, e non si può mettere una matrice al posto di $x$ all'interno degli elementi e poi calcolare il determinante.
:::

La dimostrazione usa l'aggiunta. In A1 abbiamo dimostrato che $M \operatorname{adj}(M) = \det(M) I$ per una matrice su un campo (A1, la @prop:adjugate). La dimostrazione usava solo lo sviluppo per cofattori, cioè somme e prodotti degli elementi. Quindi l'identità vale per matrici i cui elementi sono polinomi in $x$, perché questi elementi si sommano e si moltiplicano secondo le stesse regole.

::: proof
Sia $B(x) = \operatorname{adj}(xI - A)$. Ogni elemento di $B(x)$ è un cofattore di $xI - A$, un determinante di dimensione $n - 1$, quindi è un polinomio di grado al massimo $n - 1$. Raccogliamo i coefficienti di ogni potenza di $x$ in una matrice:
$$ B(x) = B_0 + B_1 x + \dots + B_{n-1} x^{n-1}, $$
con $B_k$ matrici su $F$. Scriviamo $\chi_A(x) = c_0 + c_1 x + \dots + c_{n-1} x^{n-1} + x^n$. L'identità $(xI - A) B(x) = \chi_A(x) I$ vale tra matrici di polinomi. Confrontiamo i coefficienti di ogni potenza di $x$ nei due membri:
$$ -AB_0 = c_0 I, \qquad B_{k-1} - AB_k = c_k I \;\; (1 \leq k \leq n - 1), \qquad B_{n-1} = I. $$
Moltiplichiamo l'equazione per $x^k$ a sinistra per $A^k$, e sommiamo tutto:
$$ -AB_0 + (AB_0 - A^2 B_1) + (A^2 B_1 - A^3 B_2) + \dots + A^n B_{n-1} = c_0 I + c_1 A + \dots + c_{n-1} A^{n-1} + A^n. $$
A sinistra ogni termine si cancella con il successivo (@fig:minp-cayley-hamilton-2x2), e la somma è $0$. Il membro di destra è $\chi_A(A)$. Le altre affermazioni seguono dal @thm:minp-minimal-polynomial e dalla matrice di $T$ in una base.
:::

::: figure fig:minp-cayley-hamilton-2x2 {fig=a2-minp-cayley-hamilton-2x2 width=0.85}
La dimostrazione per $A = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}$, con $n = 2$. Le righe sono le equazioni per $x^0$, $x^1$ e $x^2$, moltiplicate per $I$, $A$ e $A^2$. A sinistra, ogni prodotto si cancella con quello della riga successiva; a destra la somma è $\chi_A(A) = A^2 - 5A - 2I$.
:::

Il teorema prende il nome da Arthur Cayley, che lo enunciò nel 1858 e lo verificò per matrici $2 \times 2$ e $3 \times 3$, e da William Rowan Hamilton, che ne trovò un caso per i quaternioni. Ferdinand Georg Frobenius diede la prima dimostrazione per ogni $n$ nel 1878 (vedi le note).

## Conseguenze

Il polinomio minimo e il polinomio caratteristico hanno le stesse radici in $F$: entrambi hanno come radici gli autovalori, per il @thm:minp-minimal-polynomial e A1. Quando $\chi_T$ si spezza, con autovalori distinti $\lambda_1, \dots, \lambda_k$, i due polinomi hanno la forma
$$ \chi_T = \prod_{i=1}^{k} (x - \lambda_i)^{a_i}, \qquad m_T = \prod_{i=1}^{k} (x - \lambda_i)^{e_i}, \qquad 1 \leq e_i \leq a_i, $$
dove $a_i$ è la molteplicità algebrica di $\lambda_i$. Il Capitolo 6 mostra che $e_i$ è la dimensione del blocco di Jordan più grande per $\lambda_i$. In generale, ogni fattore irriducibile di $\chi_T$ divide $m_T$ (@exr:minp-same-factors).

Il teorema consente anche di calcolare l'inversa. Se $\chi_A = c_0 + c_1 x + \dots + x^n$, allora $c_0 = \chi_A(0) = \det(-A) = (-1)^n \det A$. Quando $A$ è invertibile, $c_0 \neq 0$, e
$$ A(c_1 I + c_2 A + \dots + A^{n-1}) = -c_0 I \quad \text{dà} \quad A^{-1} = -\frac{1}{c_0}\left(c_1 I + c_2 A + \dots + A^{n-1}\right). $$
Quindi $A^{-1}$ è un polinomio in $A$. Lo stesso ragionamento vale con $m_A$ al posto di $\chi_A$, e fornisce un polinomio di grado minore quando $m_A \neq \chi_A$.

Le potenze elevate si riducono nello stesso modo. Per trovare $A^N$, dividi $x^N$ per $m_A$ (o per $\chi_A$): $x^N = q(x) m_A(x) + r(x)$ con $\deg r < \deg m_A$. Allora $A^N = q(A) m_A(A) + r(A) = r(A)$.

::: example ex:minp-power (La centesima potenza di uno scorrimento)
Sia $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, con $m_A = (x - 1)^2$. Dividi $x^{100}$ per $(x - 1)^2$. Il resto $r(x) = \alpha + \beta x$ soddisfa $r(1) = 1$, il valore di $x^{100}$ in $1$. Deriva $x^{100} = q(x)(x - 1)^2 + r(x)$ e poni $x = 1$: $\beta = r'(1) = 100$. Quindi $r(x) = 100x - 99$, e
$$ A^{100} = 100A - 99I = \begin{bmatrix} 1 & 100 \\ 0 & 1 \end{bmatrix}. $$
:::

Il metodo dell'esempio funziona ogni volta che $m_A$ si spezza: in una radice $\lambda$ di molteplicità $e$, il resto $r$ coincide con $x^N$ nel valore e nelle prime $e - 1$ derivate. Il Capitolo 6 usa questo fatto per $e^{tA}$.

::: check chk:minp-cayley-hamilton
Usa il teorema di Cayley-Hamilton per scrivere $A^{-1}$ come polinomio in $A$ per $A = \begin{bmatrix} 2 & 1 \\ 1 & 1 \end{bmatrix}$, e verifica la risposta.
:::
