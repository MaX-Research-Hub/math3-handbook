---
title: Sottospazi ciclici e matrici compagne
source: content/A2-advanced-linear-algebra/07-rational-form/02-rcf-cyclic.md
source_hash: "d8487d50"
translator: agent
reviewed_by: ""
---

I moduli più semplici sono quelli generati da un singolo vettore. Il Capitolo 4 ha trovato il più piccolo sottospazio invariante che contiene un vettore $v$ (@prop:inv-smallest-invariant), e il Capitolo 5 ha trovato il polinomio $m_{T,v}$ che stabilisce quando la successione di Krylov $v, Tv, T^2 v, \dots$ si arresta.

::: definition def:rcf-cyclic-subspace (Sottospazio ciclico)
Il **sottospazio ciclico** di $v$ rispetto a $T$ è
$$ Z(v) = \{ p(T)v : p \in F[x] \} = \operatorname{span}(v, Tv, T^2 v, \dots). $$
L'operatore $T$ è ciclico se $Z(v) = V$ per un certo $v$, e un $v$ di questo tipo è un [vettore ciclico]{.idx} di $T$.
:::

::: lean def:rcf-cyclic-subspace
:::

Per la parte 5 della @prop:rcf-dictionary, $Z(v)$ è il sottomodulo di $V_T$ generato da $v$. Nell'@ex:rcf-module-diagonal, $v = (1, 1)$ è un vettore ciclico di $\operatorname{diag}(2, 3)$. L'identità $I$ su $F^2$ non è ciclica: $Z(v)$ è la retta generata da $v$ per ogni $v$.

::: definition def:rcf-companion (Matrice compagna)
Sia $p = x^d + a_{d-1} x^{d-1} + \dots + a_1 x + a_0$ monico di grado $d \geq 1$. La **matrice compagna** di $p$ è la matrice $d \times d$
$$ C(p) = \begin{bmatrix} 0 & 0 & \cdots & 0 & -a_0 \\ 1 & 0 & \cdots & 0 & -a_1 \\ 0 & 1 & \cdots & 0 & -a_2 \\ \vdots & & \ddots & & \vdots \\ 0 & 0 & \cdots & 1 & -a_{d-1} \end{bmatrix}. $$
:::

::: lean def:rcf-companion
:::

Ha uni subito sotto la diagonale, i coefficienti di $p$ cambiati di segno nell'ultima colonna e zeri altrove. Per $d = 1$, $C(x - a) = [a]$. La @fig:rcf-companion-shape disegna la forma. Alcuni testi pongono i coefficienti nell'ultima riga, oppure usano la trasposta. I risultati di questo capitolo valgono per ciascuna di queste convenzioni.

::: figure fig:rcf-companion-shape {fig=a2-rcf-companion-shape width=0.75}
La matrice compagna di $p = x^4 + a_3 x^3 + a_2 x^2 + a_1 x + a_0$. Gli uni sotto la diagonale mandano $e_1 \to e_2 \to e_3 \to e_4$. L'ultima colonna manda $e_4$ in $-a_0 e_1 - a_1 e_2 - a_2 e_3 - a_3 e_4$.
:::

::: theorem thm:rcf-cyclic-companion (Sottospazi ciclici e matrici compagne) {lean="none: Mathlib has no companion matrix of a polynomial"}
Sia $v \neq 0$ e sia $d = \deg m_{T,v}$.

1. I vettori $v, Tv, \dots, T^{d-1} v$ formano una base di $Z(v)$, quindi $\dim Z(v) = d$.
2. In questa base, la matrice della restrizione di $T$ a $Z(v)$ è $C(m_{T,v})$.
3. Per ogni $p$ monico di grado $d \geq 1$, il polinomio caratteristico e il polinomio minimo di $C(p)$ sono entrambi $p$.
:::

::: proof
1. Questo è la @prop:inv-smallest-invariant: $d$ è il primo indice con $T^d v$ nel sottospazio generato dai vettori precedenti, e $m_{T,v}$ ha grado $d$ per definizione.
2. Scriviamo $m_{T,v} = x^d + a_{d-1} x^{d-1} + \dots + a_0$ e $b_i = T^{i-1} v$. Allora $T b_i = b_{i+1}$ per $i < d$, il che dà gli elementi sotto la diagonale. Per l'ultimo vettore, $m_{T,v}(T) v = 0$ dà
$$ T b_d = T^d v = -a_0 b_1 - a_1 b_2 - \dots - a_{d-1} b_d , $$
che è l'ultima colonna di $C(m_{T,v})$.
3. Sia $C = C(p)$. In $xI - C$ aggiungiamo $x^{i-1}$ volte la riga $i$ alla riga $1$, per $i = 2, \dots, d$. Nella colonna $j < d$, la riga $j$ dà $x^{j-1} \cdot x$ e la riga $j + 1$ dà $x^j \cdot (-1)$, quindi il nuovo elemento è $0$. Nella colonna $d$ il nuovo elemento è $a_0 + a_1 x + \dots + a_{d-1} x^{d-1} + x^d = p(x)$. Sviluppiamo il determinante lungo la nuova prima riga. Il minore dell'elemento $(1, d)$ ha $-1$ sulla sua diagonale e zeri sotto di essa, quindi
$$ \det(xI - C) = (-1)^{1+d} \, p(x) \, (-1)^{d-1} = p(x). $$
Queste operazioni per righe non cambiano il determinante (A1, il @thm:det-elimination). Quindi $\chi_C = p$. Inoltre $C e_i = e_{i+1}$ per $i < d$, quindi $e_1, Ce_1, \dots, C^{d-1} e_1$ sono linearmente indipendenti. Allora $m_{C, e_1}$ ha grado $d$ e divide $m_C$, che divide $\chi_C = p$ (@thm:minp-cayley-hamilton). Tutti e tre sono monici di grado $d$, quindi $m_C = p$.
:::

Quindi $T$ è ciclico esattamente quando $V$ ammette una base in cui la matrice di $T$ è una matrice compagna. In tal caso $m_T = \chi_T$, per la parte 3. Vale anche il viceversa: se $m_T = \chi_T$, allora $T$ è ciclico (@cor:rcf-cyclic-test, nella Sezione 7.5).

::: example ex:rcf-cyclic-three (Un vettore ciclico in $\mathbb{R}^3$)
Sia $A = \begin{bmatrix} 2 & 1 & 0 \\ 0 & 2 & 0 \\ 0 & 0 & 3 \end{bmatrix}$, la matrice della @fig:minp-krylov nel Capitolo 5. Lì, $v = (1, 1, 0)$ dava $m_{A,v} = (x - 2)^2$, quindi $Z(v)$ è un piano. Ora prendiamo $v = (1, 1, 1)$:
$$ v = (1, 1, 1), \quad Av = (3, 2, 3), \quad A^2 v = (8, 4, 9), \quad A^3 v = (20, 8, 27). $$
I primi tre sono linearmente indipendenti: il loro determinante è $-1$. Quindi $Z(v) = \mathbb{R}^3$ e $v$ è un vettore ciclico. Il quarto è $A^3 v = 7A^2 v - 16 Av + 12 v$. Quindi $m_{A,v} = x^3 - 7x^2 + 16x - 12 = (x - 2)^2 (x - 3)$. Con la base $v, Av, A^2 v$ come colonne di $S$,
$$ S^{-1} A S = C\big((x - 2)^2 (x - 3)\big) = \begin{bmatrix} 0 & 0 & 12 \\ 1 & 0 & -16 \\ 0 & 1 & 7 \end{bmatrix}. $$
La @fig:rcf-cyclic-krylov disegna entrambe le successioni.
:::

::: figure fig:rcf-cyclic-krylov {fig=a2-rcf-cyclic-krylov width=1.0}
Due successioni di Krylov per $A$ dell'@ex:rcf-cyclic-three. (a) La successione di $(1, 1, 0)$ resta nel piano $z = 0$, quindi $Z(v)$ è quel piano. (b) La successione di $(1, 1, 1)$ dopo tre passi non sta in nessun piano per $0$, quindi $Z(v) = \mathbb{R}^3$.
:::

Una matrice compagna è economica da memorizzare: $d$ numeri invece di $d^2$. Non è però una buona matrice per il lavoro numerico. I suoi autovalori sono le radici di $p$ e possono spostarsi molto per una piccola variazione dei coefficienti. Con l'aritmetica esatta, su $\mathbb{Q}$ o su un campo finito, non c'è questo problema.

::: check chk:rcf-cyclic
1. Scrivi $C(x^3 - 2x + 5)$ e verifica che $\chi = x^3 - 2x + 5$ con l'operazione sulle righe della dimostrazione.
2. Il vettore $e_1$ è un vettore ciclico di $A = \operatorname{diag}(1, 1, 2)$? Esiste qualche vettore ciclico per $A$?
:::
