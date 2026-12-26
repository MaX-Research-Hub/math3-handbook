---
title: Elementi interi
source: content/A7-commutative-algebra/05-integral-extensions/02-intx-integral.md
source_hash: "0983c671"
translator: agent
reviewed_by: ""
---

In tutto questo capitolo, $A \subseteq B$ è un sottoanello, quindi $B$ è un'$A$-algebra. Tutto ciò che segue vale anche per un omomorfismo di anelli $\varphi : A \to B$, con $\varphi(A)$ al posto di $A$.

::: definition def:intx-integral (Elemento intero)
Un elemento $b \in B$ è un **elemento intero** su $A$ quando $f(b) = 0$ per un polinomio monico $f \in A[x]$, cioè
$$ b^n + a_1 b^{n-1} + \dots + a_{n-1} b + a_n = 0 $$ {#eq:intx-integral-equation}
per un certo $n \ge 1$ e $a_1, \dots, a_n \in A$. Diciamo anche che $b$ è intero su $A$ e chiamiamo l'@eq:intx-integral-equation un'equazione di dipendenza integrale.
:::

::: lean def:intx-integral
:::

::: definition def:intx-integral-extension (Estensione intera)
L'anello $B$ è intero su $A$ quando ogni elemento di $B$ è intero su $A$. Allora $A \subseteq B$ è un'**estensione intera**. Un omomorfismo di anelli $\varphi : A \to B$ è intero quando $B$ è intero su $\varphi(A)$.
:::

::: lean def:intx-integral-extension
:::

::: definition def:intx-finite-algebra (Algebra finita)
Un'$A$-algebra $B$ è un'**algebra finita** su $A$ quando $B$ è finitamente generata come $A$-modulo.
:::

::: lean def:intx-finite-algebra
:::

Chiamiamo anche un $A$-modulo finitamente generato un $A$-modulo finito.

Alcuni testi dicono «modulo-finita» al posto di «finita», per sottolineare la differenza con un'algebra finitamente generata, che lo è come anello. L'anello $k[x]$ è un'algebra finitamente generata su $k$, dal solo $x$, ma non è un'algebra finita su $k$.

Ogni $a \in A$ è intero su $A$, perché è radice di $x - a$. L'anello $\mathbb{Z}[i]$ è intero su $\mathbb{Z}$, poiché $i$ è radice di $x^2 + 1$, ed è un'algebra finita con base $1, i$. L'anello $k[x, y]/(y^2 - x)$ è un'algebra finita su $k[x]$ con base $1, y$, e $y$ è radice di $T^2 - x$. Su un campo $K$, un elemento di un'estensione di campi è intero esattamente quando è algebrico, poiché si può dividere un polinomio non nullo per il suo coefficiente direttore. Quindi un'estensione intera di campi è un'estensione algebrica.

L'elemento $1/x$ di $k[x, 1/x]$ non è intero su $k[x]$. Un'equazione come l'@eq:intx-integral-equation per $b = 1/x$, moltiplicata per $x^{n-1}$, darebbe
$$ \frac1x = -(a_1 + a_2 x + \dots + a_n x^{n-1}) \in k[x] , $$
il che è falso. Geometricamente, l'iperbole $xy = 1$ sta sopra la retta, ma sopra $0$ le manca un punto, come nella @fig:lclz-hyperbola. La @sec:intx-going-up mostra che con un'estensione intera non manca nessun punto.

## Il trucco del determinante

Per trovare un'equazione monica per $b$ serve una matrice. Il lemma successivo trasforma una relazione lineare tra generatori in un'equazione di questo tipo.

::: lemma lem:intx-determinant-trick (Il trucco del determinante)
Sia $M$ un $A$-modulo generato da $m_1, \dots, m_n$, sia $I$ un ideale di $A$ e sia $\theta : M \to M$ un'applicazione $A$-lineare con $\theta(M) \subseteq IM$. Allora esistono $a_1, \dots, a_n \in I$ tali che
$$ \theta^n + a_1 \theta^{n-1} + \dots + a_{n-1}\theta + a_n = 0 $$ {#eq:intx-determinant-trick}
come applicazione $M \to M$.
:::

::: proof
Poiché $\theta(m_i) \in IM$, e $IM$ è l'insieme delle somme $\sum_j c_j m_j$ con $c_j \in I$, possiamo scrivere $\theta(m_i) = \sum_j p_{ij} m_j$ con $p_{ij} \in I$. Poiché $\theta$ è $A$-lineare, se facciamo agire $x$ su $M$ come $\theta$, $M$ diventa un modulo sull'anello commutativo $A[x]$. Sia $P = (p_{ij})$ e $Q = x I_n - P$, una matrice $n \times n$ su $A[x]$. Le relazioni dicono che $\sum_j Q_{ij} m_j = 0$ per ogni $i$. Per la @prop:talg-adjugate si ha $\operatorname{adj}(Q) Q = \det(Q) I_n$, quindi per ogni $l$
$$ \det(Q)\, m_l = \sum_i \operatorname{adj}(Q)_{li} \sum_j Q_{ij} m_j = 0 . $$
Quindi $\det(Q)$ agisce come zero su $M$. Sviluppando il determinante si ottiene $\det(Q) = x^n + a_1 x^{n-1} + \dots + a_n$, dove $a_l$ è una somma di prodotti di $l$ elementi di $P$. Ciascun prodotto appartiene a $I$. Sostituendo $x$ con $\theta$ si ottiene l'@eq:intx-determinant-trick.
:::

::: lean lem:intx-determinant-trick
:::

Il polinomio $\det(xI_n - P)$ è il polinomio caratteristico di $P$. Quando $M = A^n$ è libero con base $m_1, \dots, m_n$, il lemma per $I = A$ è il teorema di Cayley-Hamilton (@thm:talg-cayley-hamilton) per la trasposta di $P$, e la dimostrazione è lo stesso ragionamento con l'aggiunta. La novità del lemma è che $M$ può non essere libero (@fig:intx-determinant-trick).

::: figure fig:intx-determinant-trick {fig=a7-intx-determinant-trick width=0.9}
Il trucco del determinante. I generatori $m_1, \dots, m_n$ di $M$ soddisfano l'equazione matriciale $(\theta I_n - P)\,\mathbf{m} = 0$. L'aggiunta di $\theta I_n - P$ la trasforma in $\det(\theta I_n - P)\,\mathbf{m} = 0$, quindi il polinomio caratteristico di $P$, valutato in $\theta$, annulla $M$.
:::

Ad esempio, la moltiplicazione per $\omega$ su $M = \mathbb{Z}[\omega]$ manda i generatori $1, \omega$ in $\omega = 0 \cdot 1 + 1 \cdot \omega$ e in $\omega^2 = -1 \cdot 1 + 1 \cdot \omega$. Quindi
$$ P = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}, \qquad \det(x I_2 - P) = x(x - 1) + 1 = x^2 - x + 1 , $$
e il lemma restituisce l'equazione dell'@eq:intx-omega.

## Integralità e moduli finiti

::: theorem thm:intx-integral-criteria (Elementi interi e moduli finiti)
Siano $A \subseteq B$ e $b \in B$. Le seguenti condizioni sono equivalenti.

1. L'elemento $b$ è intero su $A$.
2. L'anello $A[b]$ è un $A$-modulo finitamente generato.
3. L'anello $A[b]$ è contenuto in un sottoanello $C$ di $B$ che è un $A$-modulo finitamente generato.
4. Esiste un $A[b]$-modulo $M$ fedele e finitamente generato come $A$-modulo. Fedele significa che $yM = 0$ implica $y = 0$, per $y \in A[b]$.
:::

::: proof
(1) implica (2). Per l'@eq:intx-integral-equation, $b^n$ appartiene all'$A$-modulo $N = A + Ab + \dots + Ab^{n-1}$. Se $b^t \in N$, allora $b^{t+1} = b \cdot b^t$ appartiene a $bN \subseteq N + Ab^n \subseteq N$. Quindi ogni potenza di $b$ appartiene a $N$, e $A[b] = N$.

(2) implica (3). Prendiamo $C = A[b]$.

(3) implica (4). Prendiamo $M = C$. È un $A[b]$-modulo poiché $A[b] \subseteq C$. Se $yC = 0$, allora $y = y \cdot 1 = 0$.

(4) implica (1). Sia $\theta : M \to M$ la moltiplicazione per $b$, un'applicazione $A$-lineare con $\theta(M) \subseteq M = AM$. Il @lem:intx-determinant-trick con $I = A$ dà $a_1, \dots, a_n \in A$ tali che $(b^n + a_1 b^{n-1} + \dots + a_n) M = 0$. Poiché $M$ è fedele, $b^n + a_1 b^{n-1} + \dots + a_n = 0$.
:::

::: lean thm:intx-integral-criteria
:::

Il punto 4 è il più utile: dà l'integralità senza un'equazione. La proposizione successiva usa il punto 3 per mostrare che somme e prodotti di elementi interi sono interi. Trovare le loro equazioni a mano è laborioso, come mostra l'@exr:intx-sqrt2-sqrt3.

::: proposition prop:intx-tower (Anello degli elementi interi e torri)
Siano $A \subseteq B \subseteq C$ anelli.

1. Se $B$ è un'algebra finita su $A$, allora $B$ è intero su $A$.
2. Se $b_1, \dots, b_n \in B$ sono interi su $A$, allora $A[b_1, \dots, b_n]$ è un'algebra finita su $A$.
3. Gli elementi di $B$ che sono interi su $A$ formano un sottoanello di $B$ che contiene $A$.
4. Se $B$ è intero su $A$ e $C$ è intero su $B$, allora $C$ è intero su $A$.
:::

::: proof
1. Per $b \in B$, prendiamo $C = B$ nel punto 3 del @thm:intx-integral-criteria.
2. Poniamo $A_l = A[b_1, \dots, b_l]$. L'elemento $b_l$ è intero su $A$, quindi su $A_{l-1}$, e $A_l = A_{l-1}[b_l]$ è generato come $A_{l-1}$-modulo da alcuni $y_1, \dots, y_s$. Se $x_1, \dots, x_r$ generano $A_{l-1}$ come $A$-modulo, allora i prodotti $x_i y_j$ generano $A_l$ come $A$-modulo. L'induzione su $l$ completa la dimostrazione.
3. Siano $b, c \in B$ interi su $A$. Per il punto 2, $A[b, c]$ è un $A$-modulo finito, e contiene $b + c$, $b - c$ e $bc$. Il punto 3 del @thm:intx-integral-criteria mostra che sono interi su $A$.
4. Sia $c \in C$, con $c^n + b_1 c^{n-1} + \dots + b_n = 0$ e $b_i \in B$. Per il punto 2, $B' = A[b_1, \dots, b_n]$ è un $A$-modulo finito. L'elemento $c$ è intero su $B'$, quindi $B'[c]$ è un $B'$-modulo finito e, come nel punto 2, un $A$-modulo finito. Il punto 3 del @thm:intx-integral-criteria mostra che $c$ è intero su $A$.
:::

::: lean prop:intx-tower
:::

I punti 1 e 2 insieme dicono che un'algebra finitamente generata è finita esattamente quando è intera. Per $A = \mathbb{Z}$ e $B = \mathbb{C}$, il punto 3 dice che i numeri complessi interi su $\mathbb{Z}$ formano un anello. L'ultima sezione di questo capitolo torna su questo ragionamento.

::: check chk:intx-integral
1. Applica il trucco del determinante alla moltiplicazione per $i$ su $\mathbb{Z}[i]$, con i generatori $1, i$.
2. Dimostra che $\mathbb{Z}[\tfrac12]$ è un'algebra finitamente generata su $\mathbb{Z}$ che non è un'algebra finita.
3. Supponiamo che $b \in B$ soddisfi l'@eq:intx-integral-equation, e sia $a \in A$. Scrivi le equazioni moniche di grado $n$ per $ab$ e per $a + b$.
:::
