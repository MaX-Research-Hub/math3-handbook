---
title: Forme bilineari
source: content/A2-advanced-linear-algebra/10-forms/01-form-bilinear.md
source_hash: "75c3f021"
translator: agent
reviewed_by: ""
---

## Forme e loro matrici

::: definition def:form-bilinear (Forma bilineare)
Sia $V$ uno spazio vettoriale su un campo $F$. Una **forma bilineare** su $V$ è un'applicazione $B : V \times V \to F$ lineare in ciascuno dei due argomenti quando l'altro è fissato:
$$ B(au + bu', v) = aB(u, v) + bB(u', v), \qquad B(u, av + bv') = aB(u, v) + bB(u, v') . $$
È [simmetrica]{.idx} quando $B(u, v) = B(v, u)$ e antisimmetrica quando $B(u, v) = -B(v, u)$, per ogni $u$ e $v$.
:::

::: lean def:form-bilinear
:::

Ecco quattro esempi.

- Il prodotto scalare $B(x, y) = x_1y_1 + \dots + x_ny_n$ su $F^n$ è simmetrico.
- La forma $B(x, y) = x_1y_1 + x_2y_2 + x_3y_3 - x_4y_4$ su $\mathbb{R}^4$ è simmetrica, e $B(x, x)$ può essere negativa. La fisica misura con essa gli intervalli nello spazio e nel tempo.
- L'area orientata $B(u, v) = u_1v_2 - u_2v_1$ su $F^2$ è antisimmetrica, e $B(v, v) = 0$ per ogni $v$.
- Sulle matrici $n \times n$, $B(X, Y) = \operatorname{tr}(XY)$ è simmetrica.

Un prodotto scalare hermitiano non è bilineare, perché è semilineare nel primo argomento. La @sec:form-hermitian tratta queste forme.

::: definition def:form-matrix (Matrice di una forma bilineare)
Siano $v_1, \dots, v_n$ una base di $V$. La **matrice della forma** $B$ in questa base è la matrice $A$ di dimensione $n \times n$ con elementi $a_{ij} = B(v_i, v_j)$.
:::

::: lean def:form-matrix
:::

Se $x$ e $y$ sono i vettori delle coordinate di $u$ e $v$, la bilinearità dà
$$ B(u, v) = \sum_{i,j} x_iy_jB(v_i, v_j) = x^{\mathsf T}Ay . $$ {#eq:form-matrix}
Quindi ogni matrice $A$ di dimensione $n \times n$ su $F$ determina una forma bilineare su $F^n$, e ogni forma bilineare su $V$ deriva da una sola matrice in una data base. La forma è simmetrica esattamente quando $A^{\mathsf T} = A$, ed è antisimmetrica esattamente quando $A^{\mathsf T} = -A$. La matrice dell'area orientata nella base canonica è $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$.

## Cambio di base

Siano $w_1, \dots, w_n$ una seconda base, con $w_j = \sum_i p_{ij}v_i$. Le colonne di $P$ sono quindi le vecchie coordinate dei nuovi vettori di base. Allora
$$ B(w_i, w_j) = (Pe_i)^{\mathsf T}A(Pe_j) = (P^{\mathsf T}AP)_{ij} . $$
La nuova matrice è $P^{\mathsf T}AP$. Per un operatore lineare la regola è $P^{-1}AP$, quindi una forma bilineare e un operatore sono oggetti diversi, benché entrambi siano rappresentati da matrici quadrate.

::: definition def:form-congruent (Matrici congruenti)
Due matrici $A$ e $A'$ di dimensione $n \times n$ su $F$ sono **matrici congruenti** quando $A' = P^{\mathsf T}AP$ per una matrice invertibile $P$.
:::

::: lean def:form-congruent
:::

La congruenza è una relazione di equivalenza, e due matrici sono congruenti esattamente quando sono le matrici di una stessa forma bilineare in due basi. Matrici congruenti hanno lo stesso rango, perché $P$ e $P^{\mathsf T}$ sono invertibili. Il determinante può cambiare: $\det(P^{\mathsf T}AP) = (\det P)^2\det A$. Quindi cambia per un fattore che è un quadrato non nullo di $F$. Su $\mathbb{R}$ il suo segno non cambia, e su $\mathbb{C}$ non porta informazioni.

Quando $P$ è ortogonale, $P^{\mathsf T} = P^{-1}$, e la congruenza coincide con la similitudine. È il caso di A1, dove gli assi principali derivano da una $P$ ortogonale. In generale gli autovalori di $A$ non sono invarianti della forma. Per esempio $\operatorname{diag}(1, 1)$ e $\operatorname{diag}(4, 9)$ sono congruenti con $P = \operatorname{diag}(2, 3)$.

La @fig:form-congruence mostra una forma in due basi.

::: figure fig:form-congruence {fig=a2-form-congruence width=0.95}
La forma $Q(x) = 2x_1^2 + 2x_1x_2 + x_2^2$ e la sua curva di livello $Q = 1$ (a colori). A sinistra: la base canonica, con matrice $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$. A destra: la base $w_1 = (1, 0)$, $w_2 = (-\frac12, 1)$, in cui la matrice è $\operatorname{diag}(2, \frac12)$. I vettori $w_1$ e $w_2$ non sono perpendicolari, ma $B(w_1, w_2) = 0$. Essi stanno su due diametri coniugati dell'ellisse: la tangente all'estremo di uno è parallela all'altro.
:::

## Il radicale e le forme non degeneri

Una forma bilineare determina un'applicazione lineare $\beta : V \to V^*$ nello spazio duale del Capitolo 3, con $\beta(u) = B(u, \cdot)$. In basi duali la sua matrice è $A^{\mathsf T}$.

::: definition def:form-nondegenerate (Forma non degenere)
Il **radicale** di una forma simmetrica o antisimmetrica $B$ è il sottospazio $\operatorname{rad} B$ dei vettori $u$ tali che $B(u, v) = 0$ per ogni $v$ in $V$. La forma è **non degenere** quando $\operatorname{rad} B = 0$.
:::

::: lean def:form-nondegenerate
:::

Il radicale è il nucleo di $\beta$ e, in coordinate, lo spazio nullo di $A$. Quindi per $V$ a dimensione finita le seguenti condizioni sono equivalenti: $B$ è non degenere, $\beta : V \to V^*$ è un isomorfismo, e $\det A \neq 0$. Il prodotto scalare è non degenere. La forma $x_1y_1$ su $F^2$ è degenere, con radicale generato da $(0, 1)$. Il rango della forma è il rango di $A$, che è $n - \dim \operatorname{rad} B$.

Una forma non degenere associa a ogni sottospazio $W$ lo spazio ortogonale $W^\perp = \{ v : B(w, v) = 0 \text{ per ogni } w \text{ in } W \}$, e vale $\dim W + \dim W^\perp = \dim V$ (@exr:form-perp-dim). Però $W \cap W^\perp$ può essere non nullo. Per $x^2 - y^2$ la retta per $(1, 1)$ è ortogonale a sé stessa. Un vettore $v \neq 0$ con $B(v, v) = 0$ è un [vettore isotropo]{.idx}. Le rette grigie della @fig:form-opening sono formate da vettori isotropi.

::: check chk:form-bilinear
Trova la matrice di $B(x, y) = x_1y_2 + x_2y_1 + 3x_2y_2$ su $\mathbb{R}^2$. La forma $B$ è simmetrica? È non degenere? Trova la sua matrice nella base $(1, 0)$, $(1, 1)$.
:::
