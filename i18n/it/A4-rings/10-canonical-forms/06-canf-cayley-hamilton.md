---
title: Cayley-Hamilton e il polinomio minimo
source: content/A4-rings/10-canonical-forms/06-canf-cayley-hamilton.md
source_hash: "bd6e6eec"
translator: agent
reviewed_by: ""
---

I due polinomi di A2, Capitolo 5, si leggono dai fattori invarianti. Il polinomio caratteristico è il loro prodotto e il polinomio minimo è l'ultimo. Il teorema di Cayley-Hamilton segue subito.

::: theorem thm:canf-cayley-hamilton (Cayley-Hamilton dai fattori invarianti)
Sia $A$ una matrice $n \times n$ su un campo $F$, con fattori invarianti $d_1 \mid \dots \mid d_s$. Allora

1. $\chi_A = d_1 d_2 \cdots d_s$;
2. $m_A = d_s$;
3. $\chi_A(A) = 0$.
:::

::: proof
1. Sia $P(xI - A)Q = \operatorname{diag}(1, \dots, 1, d_1, \dots, d_s)$ con $P$ e $Q$ invertibili su $F[x]$. I determinanti di $P$ e $Q$ sono elementi invertibili di $F[x]$, cioè costanti non nulle. Quindi $\chi_A = \det(xI - A)$ è una costante non nulla moltiplicata per $d_1 \cdots d_s$. Entrambi i polinomi sono monici, quindi la costante è $1$.

2. Per la @prop:canf-annihilator-minpoly, $\operatorname{Ann}(V_A) = (m_A)$. Per il @thm:canf-rational, $V_A$ è un modulo di torsione con fattori invarianti $d_1, \dots, d_s$, quindi $\operatorname{Ann}(V_A) = (d_s)$ per la @prop:snf-annihilator. Due generatori monici dello stesso ideale sono uguali, quindi $m_A = d_s$.

3. Per i punti 1 e 2, $m_A$ divide $\chi_A$. Poiché $m_A(A) = 0$, anche $\chi_A(A) = 0$.
:::

Questo è il teorema di Cayley-Hamilton di A2 (@thm:minp-cayley-hamilton). La dimostrazione non usa il determinante di una matrice di matrici, né una forma triangolare. Usa il teorema di struttura e il fatto che $\det(xI - A)$ è il prodotto della diagonale della forma normale di Smith. La @prop:snf-annihilator fornisce anche un elemento con annullatore $(d_s)$, quindi un certo vettore $v$ soddisfa $m_{A,v} = m_A$. Questo è il vettore dell'@exr:rcf-max-vector.

I fattori invarianti danno più dei due polinomi. Ciascun $d_i$ divide $d_s$ e $d_1$ non è invertibile.

::: corollary cor:canf-char-min (Il polinomio caratteristico e il polinomio minimo)
Sia $A$ una matrice $n \times n$ su $F$, con $s$ fattori invarianti. Allora
$$ m_A \mid \chi_A \mid m_A^{\,s}, \qquad s \leq n . $$
Quindi $\chi_A$ e $m_A$ hanno gli stessi fattori irriducibili, e $\chi_A = m_A$ esattamente quando $s = 1$, cioè quando $V_A$ è ciclico.
:::

::: proof
$m_A = d_s$ è uno dei fattori di $\chi_A = d_1 \cdots d_s$. Ciascun $d_i$ divide $d_s$, quindi il prodotto divide $d_s^{\,s}$. Ciascun $d_i$ ha grado almeno $1$ e i gradi hanno somma $n$, quindi $s \leq n$. Un fattore irriducibile di $\chi_A$ divide $m_A^{\,s}$, quindi divide $m_A$. Infine $\chi_A = m_A$ esattamente quando $d_1 \cdots d_{s-1} = 1$, cioè quando $s = 1$. Per il @thm:canf-rational, $s = 1$ significa $V_A \cong F[x]/(d_1)$, un modulo ciclico.
:::

L'ultima parte è il criterio di ciclicità di A2 (@cor:rcf-cyclic-test). I divisori elementari di $A$ mostrano anche quando $A$ è diagonalizzabile.

::: proposition prop:canf-diagonalizable (Matrici diagonalizzabili)
Una matrice $A$ su $F$, di dimensioni $n \times n$, è diagonalizzabile su $F$ esattamente quando $m_A$ è un prodotto di fattori distinti $x - \lambda$ con $\lambda \in F$.
:::

::: proof
Sia $A$ simile a $\operatorname{diag}(\lambda_1, \dots, \lambda_n)$. Allora $V_A \cong \bigoplus_i F[x]/(x - \lambda_i)$, quindi i divisori elementari di $A$ sono gli $x - \lambda_i$ (@thm:snf-uniqueness). L'esponente di $x - \lambda$ in $d_s$ è il massimo esponente tra i divisori elementari che sono potenze di $x - \lambda$, per il @thm:snf-elementary, punto 2. Quindi ogni esponente in $m_A = d_s$ è $1$.

Viceversa, sia $m_A = (x - \lambda_1) \cdots (x - \lambda_k)$ con i $\lambda_j$ distinti. Ciascun divisore elementare è una potenza di un fattore irriducibile di un certo $d_i$, e $d_i \mid m_A$. Quindi ogni divisore elementare è uno degli $x - \lambda_j$, elevato alla potenza $1$. Per il @thm:snf-elementary, $V_A$ è una somma diretta di moduli $F[x]/(x - \lambda_j)$, ciascuno di dimensione $1$ con $x$ che agisce come $\lambda_j$. Un vettore della base da ogni addendo fornisce una base di autovettori.
:::

Questo è il @thm:minp-diagonalizable di A2, ora visto attraverso i divisori elementari. Nel linguaggio della forma di Jordan, $A$ è diagonalizzabile esattamente quando $\chi_A$ si spezza e ogni blocco di Jordan ha dimensione $1$.

::: example ex:canf-cayley-hamilton (Leggere i polinomi)
1. La matrice $B$ dell'@ex:canf-rational ha i fattori invarianti $x - 1$ e $(x - 1)(x^2 + 1)$. Quindi $\chi_B = (x - 1)^2 (x^2 + 1)$ e $m_B = (x - 1)(x^2 + 1)$. Su $\mathbb{Q}$ e $\mathbb{R}$, $m_B$ ha il fattore irriducibile $x^2 + 1$, quindi $B$ non è diagonalizzabile. Su $\mathbb{C}$, $m_B = (x - 1)(x - i)(x + i)$ ha radici distinte, quindi $B$ è diagonalizzabile su quel campo.
2. La matrice $A$ dell'@ex:canf-module ha l'unico fattore invariante $(x - 1)^2(x - 2)$. Quindi $\chi_A = m_A$ e $V_A$ è ciclico, come ha mostrato $e_3$. Il fattore $(x - 1)^2$ rende $A$ non diagonalizzabile su qualsiasi campo.
3. La matrice dell'@ex:canf-ranks ha $s = 2$ e $\chi = (x - 2)^3(x + 1)$, che divide $m^2 = (x - 2)^4(x + 1)^2$.
:::

::: check chk:canf-cayley-hamilton
1. Una matrice $6 \times 6$ ha $m_A = (x - 1)^2$. Scrivi i possibili elenchi di fattori invarianti.
2. Una matrice $3 \times 3$ può avere $\chi_A = x^3$ e $m_A = x^3 - x$?
3. Dimostra con la @prop:canf-diagonalizable che una matrice con $A^2 = A$ è diagonalizzabile.
:::
