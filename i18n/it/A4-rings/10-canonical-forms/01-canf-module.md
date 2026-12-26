---
title: Il modulo di un operatore
source: content/A4-rings/10-canonical-forms/01-canf-module.md
source_hash: "197a7374"
translator: agent
reviewed_by: ""
---

Sia $V$ uno spazio vettoriale di dimensione finita $n$ su un campo $F$ e sia $T$ un operatore su $V$. Il Capitolo 8 ha reso $V$ un modulo su $F[x]$ (@ex:modh-examples). Riprendiamo la definizione e poi elenchiamo che cosa dicono di questo modulo i Capitoli 8 e 9.

::: definition def:canf-module-of-operator (Il modulo di un operatore)
Il [[module-of-operator|modulo dell'operatore]] $T$ è l'$F[x]$-modulo $V_T$ che ha come elementi i vettori di $V$, la somma di $V$ e il prodotto
$$ f \cdot v = f(T)\,v \qquad (f \in F[x],\ v \in V) . $$
Per una matrice $A$ su $F$, di dimensioni $n \times n$, $V_A$ è il modulo $V_T$ di $T(v) = Av$ su $F^n$.
:::

::: lean def:canf-module-of-operator
:::

Le costanti di $F[x]$ agiscono come gli scalari di $V$, quindi una base di $V$ su $F$ genera $V_T$ su $F[x]$. Perciò $V_T$ è finitamente generato. Il modulo $V_T$ conserva anche $T$, poiché $x \cdot v = Tv$. Per l'@ex:modh-homomorphisms, $V_A \cong V_B$ esattamente quando $A$ e $B$ sono simili. Perciò le classi di matrici a meno di similitudine sono le classi di moduli $V_A$ a meno di isomorfismo.

::: proposition prop:canf-submodules-invariant (Sottomoduli e sottomoduli ciclici)
Sia $T$ un operatore su $V$, con $\dim V = n$.

1. I sottomoduli di $V_T$ sono i sottospazi $T$-invarianti di $V$.
2. Il sottomodulo ciclico $F[x]\,v$ di $V_T$ è il sottospazio ciclico $Z(v) = \operatorname{span}(v, Tv, T^2 v, \dots)$ di A2.
3. Ogni elemento di $V_T$ è un elemento di torsione. Perciò $V_T$ è un modulo di torsione finitamente generato su $F[x]$ e il suo rango è $0$.
:::

::: proof
1. Un sottomodulo è un sottogruppo chiuso rispetto al prodotto per ogni $f \in F[x]$. Essere chiuso rispetto alle costanti significa essere un sottospazio, ed essere chiuso rispetto a $x$ significa essere $T$-invariante. Allora è chiuso rispetto a ogni polinomio $f$, poiché $f(T)$ è una combinazione di potenze di $T$.
2. $F[x]\,v = \{ f(T) v : f \in F[x] \}$, e questo è il sottospazio generato dai vettori $T^k v$.
3. Gli $n + 1$ vettori $v, Tv, \dots, T^n v$ sono dipendenti, quindi $\sum_{k=0}^{n} c_k T^k v = 0$ con almeno un $c_k \neq 0$. Allora $f = \sum c_k x^k$ è un polinomio non nullo con $f \cdot v = 0$. Un modulo di torsione ha rango $0$, per l'unicità del rango nel @thm:snf-uniqueness.
:::

::: lean prop:canf-submodules-invariant
:::

La dimostrazione del punto 3 non usa il teorema di Cayley-Hamilton. La @sec:canf-cayley-hamilton dimostra di nuovo quel teorema a partire dal teorema di struttura, quindi non deve comparire tra gli strumenti usati.

L'annullatore di un modulo è l'ideale degli elementi dell'anello che annullano ogni elemento (@sec:modh-torsion). Per $V_T$ è una vecchia conoscenza.

::: proposition prop:canf-annihilator-minpoly (L'annullatore è il polinomio minimo)
$\operatorname{Ann}(V_T) = (m_T)$, dove $m_T$ è il polinomio minimo di $T$. Per $v \in V$, $\operatorname{Ann}(v) = (m_{T,v})$.
:::

::: proof
Un polinomio $f$ appartiene a $\operatorname{Ann}(V_T)$ esattamente quando $f(T) v = 0$ per ogni $v$, cioè quando $f(T) = 0$. Per il @thm:minp-minimal-polynomial, questi $f$ sono i multipli di $m_T$. Allo stesso modo $f \cdot v = 0$ esattamente quando $m_{T,v} \mid f$.
:::

::: lean prop:canf-annihilator-minpoly
:::

Perciò il polinomio minimo di A2 è l'annullatore del Capitolo 8, e il polinomio minimo di un vettore è l'annullatore di un elemento. Per la @prop:modh-cyclic, il sottomodulo ciclico $F[x]\,v$ è isomorfo a $F[x]/(m_{T,v})$. La dimensione di $F[x]/(f)$ su $F$ è $\deg f$, per la divisione con resto. Perciò $\dim Z(v) = \deg m_{T,v}$, come nel @thm:rcf-cyclic-companion.

::: example ex:canf-module (Un vettore ciclico e un vettore che non è ciclico)
Sia
$$ A = \begin{pmatrix} 0 & 0 & 1 \\ -2 & 3 & 0 \\ -2 & 2 & 1 \end{pmatrix} $$
la matrice della @fig:canf-opening, che agisce su $\mathbb{Q}^3$.

1. Per $v = e_3$, $Av = (1, 0, 1)$ e $A^2 v = (1, -2, -1)$. Questi tre vettori sono linearmente indipendenti: il determinante della matrice con queste colonne è $-2$. Perciò $Z(e_3) = \mathbb{Q}^3$ e $e_3$ genera $V_A$. Allora $V_A \cong \mathbb{Q}[x]/(m_{A,e_3})$ è un modulo ciclico. Il vettore successivo è $A^3 v = (-1, -8, -7) = 4A^2 v - 5Av + 2v$, quindi $m_{A,e_3} = x^3 - 4x^2 + 5x - 2 = (x - 1)^2 (x - 2)$.
2. Per $u = e_1$, $Au = (0, -2, -2)$ e $A^2 u = (-2, -6, -6) = 3Au - 2u$. Perciò $m_{A,e_1} = x^2 - 3x + 2 = (x - 1)(x - 2)$ e $Z(e_1)$ è un piano. È un sottomodulo di $V_A$ isomorfo a $\mathbb{Q}[x]/((x - 1)(x - 2))$.

Poiché $V_A$ è ciclico con annullatore $((x - 1)^2(x - 2))$, si ha $m_A = (x - 1)^2 (x - 2)$. La @fig:canf-cyclic-vectors disegna le due successioni.
:::

::: figure fig:canf-cyclic-vectors {fig=a4-canf-cyclic-vectors width=0.95}
I vettori $v$, $Av$ e $A^2 v$ per la matrice $A$ dell'@ex:canf-module. A sinistra: $u = e_1$, i cui tre vettori stanno in un piano, il sottospazio ciclico $Z(e_1)$. A destra: $v = e_3$, i cui tre vettori generano $\mathbb{Q}^3$. Nella base $v, Av, A^2 v$ la matrice di $A$ è la matrice compagna di $(x - 1)^2(x - 2)$.
:::

::: check chk:canf-module
1. Sia $A = \operatorname{diag}(1, 2)$. $V_A$ è ciclico? Trova $\operatorname{Ann}(V_A)$ e $\operatorname{Ann}(e_1)$.
2. Sia $A = I_2$. Dimostra che $V_A \cong F[x]/(x - 1) \oplus F[x]/(x - 1)$ e che $V_A$ non è ciclico.
3. Quali sottospazi di $\mathbb{R}^2$ sono sottomoduli di $V_A$ per $A = \begin{pmatrix} 0 & 1 \\ 0 & 0 \end{pmatrix}$?
:::
