---
title: Semisemplice più nilpotente
source: content/A2-advanced-linear-algebra/05-polynomials-of-operators/07-minp-jordan-chevalley.md
source_hash: "b3b6b6e2"
translator: agent
reviewed_by: ""
---

Lo scorrimento $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ è $I + N$ con $N = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$: una parte diagonalizzabile e una parte nilpotente che commutano. Questa sezione mostra che ogni operatore complesso si spezza in questo modo, e in un solo modo.

::: definition def:minp-semisimple (Operatore semisemplice)
Un operatore $S$ su uno spazio a dimensione finita su $F$ è un **operatore semisemplice** quando il suo polinomio minimo è un prodotto di polinomi monici irriducibili distinti su $F$.
:::

::: lean def:minp-semisimple
:::

Su $\mathbb{C}$ i polinomi irriducibili hanno grado $1$, quindi per il @thm:minp-diagonalizable un operatore su uno spazio complesso è semisemplice esattamente quando è diagonalizzabile. Su $\mathbb{R}$ la rotazione di un angolo retto è semisemplice, con $m = x^2 + 1$, ma non è diagonalizzabile. Una matrice reale è semisemplice esattamente quando è diagonalizzabile su $\mathbb{C}$ (@exr:minp-semisimple-real). Il nome deriva dalla teoria dei moduli nel Capitolo 7: un operatore è semisemplice esattamente quando ogni sottospazio invariante ammette un complemento invariante.

::: theorem thm:minp-jordan-chevalley (Scomposizione di Jordan-Chevalley) {lean="none: Mathlib has the Jordan-Chevalley decomposition with S semisimple over a perfect field, but not the form with S diagonalizable for a split characteristic polynomial"}
Sia $T$ un operatore su uno spazio a dimensione finita $V$ su $F$ il cui polinomio caratteristico si spezza su $F$. Esistono operatori unici $S$ e $N$ tali che

1. $T = S + N$;
2. $S$ è diagonalizzabile e $N$ è nilpotente;
3. $SN = NS$.

Sia $S$ sia $N$ sono polinomi in $T$.
:::

::: proof
Esistenza. Sia $m_T = (x - \lambda_1)^{e_1} \cdots (x - \lambda_k)^{e_k}$ con $\lambda_i$ distinti, e siano $V_1, \dots, V_k$ ed $E_1, \dots, E_k$ le componenti primarie e le proiezioni del @thm:minp-primary-decomposition. Poniamo
$$ S = \lambda_1 E_1 + \dots + \lambda_k E_k, \qquad N = T - S. $$
Entrambi sono polinomi in $T$, poiché lo sono gli $E_i$, quindi commutano. Su $V_i$, $S$ agisce come $\lambda_i I$. Quindi una base formata da basi dei $V_i$ è composta da autovettori di $S$, e $S$ è diagonalizzabile. Su $V_i$, $N$ agisce come $T - \lambda_i I$, e $(T - \lambda_i I)^{e_i}$ è nullo su $V_i$. Con $e = \max e_i$, $N^e$ è nullo su ogni $V_i$, quindi $N^e = 0$.

Unicità. Sia $T = S' + N'$ una seconda coppia di questo tipo. Allora $S'$ commuta con $T = S' + N'$, quindi commuta con ogni polinomio in $T$, in particolare con $S$ e $N$. Allo stesso modo $N'$ commuta con $S$ e $N$. Ora $S - S' = N' - N$. Il membro di sinistra è diagonalizzabile, poiché $S$ e $S'$ sono diagonalizzabili e commutano, quindi possiedono una base comune di autovettori (Capitolo 4, il @thm:inv-simultaneous-diagonal). Il membro di destra è nilpotente: se $N^a = 0$ e $N'^b = 0$, la formula binomiale per $N'$ e $-N$ che commutano mostra che $(N' - N)^{a + b} = 0$. Un operatore diagonalizzabile il cui unico autovalore è $0$ è $0$. Quindi $S = S'$ e $N = N'$.
:::

La coppia $(S, N)$ è la **scomposizione di Jordan-Chevalley** di $T$, e $S$ e $N$ sono rispettivamente la sua parte semisemplice e la sua parte nilpotente. Su ogni componente primaria $V_i$, la parte semisemplice dilata per $\lambda_i$, mentre la parte nilpotente aggiunge uno scorrimento (@fig:minp-stretch-shear).

::: figure fig:minp-stretch-shear {fig=a2-minp-stretch-shear width=0.95}
La matrice $A = \begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$, con $m_A = (x - 2)^2$, è $S + N$ con $S = 2I$ e $N = A - 2I$, dove $N^2 = 0$. Il quadrato unitario e le sue immagini: tramite $S$ (una dilatazione per $2$), tramite $N$ (un'applicazione sulla retta generata da $(1, -1)$, con $N^2 = 0$), e tramite $A = S + N$.
:::

::: example ex:minp-jordan-chevalley (Una scomposizione tre per tre)
Sia $A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$, con $m_A = (x - 2)^2 (x - 3)$. Bézout per $(x - 2)^2$ e $x - 3$ è $(x - 2)^2 - (x - 1)(x - 3) = 1$. Quindi $E_1 = -(A - I)(A - 3I) = \operatorname{diag}(1, 1, 0)$ ed $E_2 = (A - 2I)^2 = \operatorname{diag}(0, 0, 1)$. Allora $S = 2E_1 + 3E_2 = \operatorname{diag}(2, 2, 3)$ e $N = A - S$, che ha un unico $1$ nella riga $1$ e colonna $2$.
:::

::: pitfall pit:minp-diagonal-part (La diagonale non è la parte semisemplice)
Per una matrice triangolare, la parte diagonale e la parte sopra la diagonale possono non commutare. Per $A = \begin{bmatrix} 1 & 1 \\ 0 & 2 \end{bmatrix}$, la diagonale $D = \operatorname{diag}(1, 2)$ e $A - D = \begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix}$ non commutano. Qui $m_A = (x - 1)(x - 2)$, quindi $A$ è diagonalizzabile: $S = A$ e $N = 0$. Nell'@ex:minp-jordan-chevalley le due parti commutano perché l'elemento $1$ fuori diagonale si trova nel blocco dell'autovalore $2$.
:::

## L'esponenziale

A1 ha calcolato $e^{tA}$ per $A$ diagonalizzabile (A1, il @thm:exp-diagonal). La scomposizione lo fornisce per ogni matrice complessa $A$. Poiché $S$ e $N$ commutano, $e^{t(S + N)} = e^{tS} e^{tN}$, con la stessa dimostrazione valida per i numeri. E con $N^e = 0$ la serie per $e^{tN}$ si interrompe:
$$ e^{tA} = e^{tS} \left( I + tN + \frac{t^2}{2!} N^2 + \dots + \frac{t^{e-1}}{(e-1)!} N^{e-1} \right). $$
Per lo scorrimento, $S = I$ e $N^2 = 0$, quindi $e^{tA} = e^t (I + tN) = \begin{bmatrix} e^t & t e^t \\ 0 & e^t \end{bmatrix}$. Il fattore $t e^t$ è nuovo: non può provenire da una matrice diagonalizzabile. Il Capitolo 6 scrive $N$ nella sua forma più semplice, una somma di shift, e ne deduce tutte le soluzioni di $x' = Ax$.

::: check chk:minp-jordan-chevalley
Trova la scomposizione di Jordan-Chevalley di $\begin{bmatrix} 5 & 4 \\ -1 & 1 \end{bmatrix}$. Il suo polinomio caratteristico è $(x - 3)^2$.
:::
