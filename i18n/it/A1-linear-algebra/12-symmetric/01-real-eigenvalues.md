---
title: Autovalori reali e autovettori perpendicolari
source: content/A1-linear-algebra/12-symmetric/01-real-eigenvalues.md
source_hash: "ea579d94"
translator: agent
reviewed_by: ""
---

Ricorda dalla @def:eigenvalue che $\lambda$ è un autovalore della matrice quadrata $A$ quando $A\mathbf{x} = \lambda\mathbf{x}$ per qualche vettore $\mathbf{x} \neq \mathbf{0}$, e che gli autovalori sono le radici del polinomio caratteristico $\det(A - \lambda I)$. Due esempi mostrano che cosa può andare storto per una matrice che non è simmetrica.

La rotazione $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ ruota ogni vettore di $90^\circ$, quindi nessun vettore reale conserva la propria direzione. Il suo polinomio caratteristico è $\lambda^2 + 1$, con radici $i$ e $-i$. La matrice $A = \begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$ ha gli autovalori reali 2 e 1, con gli autovettori $(1, 0)$ e $(-1, 1)$. Questi due vettori formano un angolo di $135^\circ$, quindi le rette che generano si intersecano a $45^\circ$.

Ora prendi la matrice simmetrica $S = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}$. Il suo polinomio caratteristico è $(2 - \lambda)^2 - 1 = (\lambda - 3)(\lambda - 1)$. L'autovalore 3 ha l'autovettore $(1, 1)$, e l'autovalore 1 ha l'autovettore $(-1, 1)$. Il loro prodotto scalare è $-1 + 1 = 0$: gli autovettori sono perpendicolari. La @fig:orthogonal-eigenvectors mette i due casi a confronto.

::: figure fig:orthogonal-eigenvectors {fig=a1-orthogonal-eigenvectors width=0.95}
Rette degli autovettori di due matrici. (a) Per la matrice simmetrica $S$ le rette degli autovettori $(1, 1)$ e $(-1, 1)$ si incontrano ad angolo retto. (b) Per $A$, che non è simmetrica, le rette di $(1, 0)$ e $(-1, 1)$ si incontrano a $45^\circ$.
:::

I due fatti di questo esempio valgono per ogni matrice reale simmetrica. La dimostrazione del primo usa i numeri complessi, perché a priori una radice del polinomio caratteristico può essere complessa.

## Vettori complessi

Un numero complesso è $z = a + bi$ con $a$, $b$ reali e $i^2 = -1$. Il suo [coniugato]{.idx} è $\bar z = a - bi$, e $\bar z z = a^2 + b^2 = |z|^2$ è reale e almeno 0, con $|z|^2 = 0$ solo per $z = 0$. Il coniugato di un prodotto è il prodotto dei coniugati, e $z$ è reale esattamente quando $\bar z = z$.

Un vettore complesso $\mathbf{x} = (x_1, \dots, x_n)$ ha componenti complesse, e $\bar{\mathbf{x}}$ è il vettore dei loro coniugati. Allora
$$ \bar{\mathbf{x}}^{\mathsf T}\mathbf{x} = \bar x_1 x_1 + \dots + \bar x_n x_n = |x_1|^2 + \dots + |x_n|^2 , $$ {#eq:sym-complex-length}
un numero reale che è positivo quando $\mathbf{x} \neq \mathbf{0}$. Per un vettore reale è il quadrato della lunghezza $\|\mathbf{x}\|^2$. L'eliminazione funziona con i numeri complessi come con i numeri reali, quindi una radice complessa $\lambda$ di $\det(A - \lambda I)$ ha un autovettore complesso $\mathbf{x} \neq \mathbf{0}$ con $A\mathbf{x} = \lambda \mathbf{x}$.

## I due fatti

::: theorem thm:symmetric-real-eigenvalues (Autovalori e autovettori di una matrice simmetrica)
Sia $A$ una matrice reale simmetrica $n \times n$.

1. Ogni radice del polinomio caratteristico di $A$ è un numero reale. Per ogni autovalore esiste un autovettore reale.
2. Gli autovettori relativi a due autovalori diversi sono ortogonali: se $A\mathbf{x} = \lambda\mathbf{x}$ e $A\mathbf{y} = \mu\mathbf{y}$ con $\lambda \neq \mu$, allora $\mathbf{x} \cdot \mathbf{y} = 0$.
:::

::: proof
1. Sia $\lambda$ una radice, e sia $\mathbf{x} \neq \mathbf{0}$ un vettore complesso con $A\mathbf{x} = \lambda\mathbf{x}$. Prendi il coniugato di ogni componente. Poiché $A$ è reale, $A\bar{\mathbf{x}} = \bar\lambda\bar{\mathbf{x}}$. Ora calcola il numero $\bar{\mathbf{x}}^{\mathsf T}A\mathbf{x}$ in due modi. Primo, $\bar{\mathbf{x}}^{\mathsf T}(A\mathbf{x}) = \lambda\, \bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$. Secondo, con $A^{\mathsf T} = A$,
$$ \bar{\mathbf{x}}^{\mathsf T}A\mathbf{x} = (A^{\mathsf T}\bar{\mathbf{x}})^{\mathsf T}\mathbf{x} = (A\bar{\mathbf{x}})^{\mathsf T}\mathbf{x} = \bar\lambda\, \bar{\mathbf{x}}^{\mathsf T}\mathbf{x} . $$
Quindi $(\lambda - \bar\lambda)\, \bar{\mathbf{x}}^{\mathsf T}\mathbf{x} = 0$. Per l'@eq:sym-complex-length il secondo fattore è positivo, quindi $\bar\lambda = \lambda$, e $\lambda$ è reale. Allora $A - \lambda I$ è una matrice reale singolare. L'eliminazione con numeri reali trova un vettore reale $\mathbf{x} \neq \mathbf{0}$ nel suo spazio nullo, e questo è un autovettore reale.

2. Per l'@eq:transpose-dot e $A^{\mathsf T} = A$,
$$ \lambda\, (\mathbf{x} \cdot \mathbf{y}) = (A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A^{\mathsf T}\mathbf{y}) = \mathbf{x} \cdot (A\mathbf{y}) = \mu\, (\mathbf{x} \cdot \mathbf{y}) . $$
Quindi $(\lambda - \mu)(\mathbf{x} \cdot \mathbf{y}) = 0$, e $\lambda \neq \mu$ dà $\mathbf{x} \cdot \mathbf{y} = 0$.
:::

::: lean thm:symmetric-real-eigenvalues
:::

La dimostrazione del punto 2 ha usato solo la regola $(A\mathbf{x}) \cdot \mathbf{y} = \mathbf{x} \cdot (A\mathbf{y})$. A parole: una matrice simmetrica può passare da un lato di un prodotto scalare all'altro. Tutto quello che c'è in questo capitolo viene da questa sola regola.

::: example ex:sym-three-eigen (Autovalori di una matrice simmetrica 3 per 3)
Sia $A = \begin{bmatrix} 2 & 1 & 1 \\ 1 & 2 & 1 \\ 1 & 1 & 2 \end{bmatrix}$. Ogni riga somma 4, quindi $A(1, 1, 1) = 4(1, 1, 1)$, e 4 è un autovalore. La matrice $A - I$ ha tutti gli elementi uguali a 1, quindi ha rango 1, e il suo spazio nullo è il piano $x_1 + x_2 + x_3 = 0$. Quindi 1 è un autovalore, e ogni vettore non nullo di quel piano è un autovettore relativo. Il polinomio caratteristico è $(4 - \lambda)(1 - \lambda)^2$, con radici reali, come dice il punto 1. Ogni vettore del piano è ortogonale a $(1, 1, 1)$, come dice il punto 2.
:::

L'autovalore 1 di questo esempio si ripete, e il teorema non dice nulla su due autovettori relativi allo stesso autovalore. I vettori $(1, -1, 0)$ e $(1, 0, -1)$ stanno entrambi nel piano, e il loro prodotto scalare è 1, quindi non sono ortogonali. La sezione successiva mostra che possiamo sempre scegliere autovettori ortogonali.

::: pitfall pit:sym-real-not-symmetric
Avere autovalori reali non rende simmetrica una matrice. La matrice $\begin{bmatrix} 2 & 1 \\ 0 & 1 \end{bmatrix}$ ha gli autovalori reali 2 e 1, e i suoi autovettori non sono ortogonali. La simmetria è sufficiente per avere autovalori reali; non è necessaria. L'@exr:sym-real-condition trova tutte le matrici $\begin{bmatrix} 1 & a \\ b & 1 \end{bmatrix}$ con autovalori reali.
:::

::: check chk:sym-real
1. Trova gli autovalori e gli autovettori di $\begin{bmatrix} 1 & 3 \\ 3 & 1 \end{bmatrix}$ e verifica che gli autovettori siano ortogonali.
2. Calcola $\bar{\mathbf{x}}^{\mathsf T}\mathbf{x}$ per $\mathbf{x} = (1 + i, 2i)$.
3. Una matrice simmetrica $3 \times 3$ ha gli autovettori $(1, 2, 2)$ per $\lambda = 5$ e $(2, a, -1)$ per $\lambda = 2$. Trova $a$.
:::
