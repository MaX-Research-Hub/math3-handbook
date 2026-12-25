---
title: Proiezioni ortogonali
source: content/A1-linear-algebra/10-orthogonality/04-projections.md
source_hash: "18121a82"
translator: agent
reviewed_by: ""
---

Sei in un campo, nel punto $\mathbf{b}$, e cerchi il punto più vicino di una strada diritta passante per l'origine. Cammini verso la strada in direzione perpendicolare. Il punto di arrivo è il punto $\mathbf{p}$ della strada più vicino a $\mathbf{b}$, e il percorso $\mathbf{b} - \mathbf{p}$ è ortogonale alla strada. La figura iniziale di questo capitolo mostra la stessa cosa con un piano al posto della strada. Questa sezione trova $\mathbf{p}$ per un sottospazio di qualsiasi dimensione e dimostra che è il punto più vicino.

## Proiezione su una retta

La retta sia generata da un vettore non nullo $\mathbf{a}$. Il punto $\mathbf{p}$ è un multiplo $\hat{t}\mathbf{a}$, e l'errore $\mathbf{e} = \mathbf{b} - \hat{t}\mathbf{a}$ deve essere ortogonale a $\mathbf{a}$:
$$ \langle \mathbf{b} - \hat{t}\mathbf{a}, \mathbf{a} \rangle = 0, \qquad \hat{t} = \frac{\langle \mathbf{b}, \mathbf{a} \rangle}{\langle \mathbf{a}, \mathbf{a} \rangle}, \qquad \mathbf{p} = \frac{\langle \mathbf{b}, \mathbf{a} \rangle}{\langle \mathbf{a}, \mathbf{a} \rangle}\mathbf{a} . $$ {#eq:orth-project-line}
Questa è la proiezione della @sec:dot-length-angle, e il numero $\hat t$ è quello comparso nella dimostrazione del @thm:orth-cauchy-schwarz. In $\mathbb{R}^m$ con il prodotto scalare, $\mathbf{p} = \mathbf{a}(\mathbf{a}^{\mathsf T}\mathbf{b}) / (\mathbf{a}^{\mathsf T}\mathbf{a}) = P\mathbf{b}$ con la matrice
$$ P = \frac{\mathbf{a}\mathbf{a}^{\mathsf T}}{\mathbf{a}^{\mathsf T}\mathbf{a}} . $$ {#eq:orth-line-matrix}

::: example ex:orth-project-line (Proiezione su una retta nel piano)
Siano $\mathbf{a} = (2, 1)$ e $\mathbf{b} = (1, 3)$. Allora $\mathbf{a} \cdot \mathbf{b} = 5$ e $\mathbf{a} \cdot \mathbf{a} = 5$, quindi $\hat t = 1$, $\mathbf{p} = (2, 1)$ e $\mathbf{e} = (-1, 2)$. Verifica: $\mathbf{e} \cdot \mathbf{a} = -2 + 2 = 0$. La matrice è
$$ P = \frac15 \begin{bmatrix} 4 & 2 \\ 2 & 1 \end{bmatrix}, \qquad P\mathbf{b} = \frac15 \begin{bmatrix} 4 + 6 \\ 2 + 3 \end{bmatrix} = \begin{bmatrix} 2 \\ 1 \end{bmatrix} . $$
La @fig:projection-line disegna i tre vettori. La retta è quella della @fig:dot-shadow nel Capitolo 1, e la proiezione è la stessa.
:::

::: figure fig:projection-line {fig=a1-projection-line width=0.6}
La proiezione di $\mathbf{b} = (1, 3)$ sulla retta per $\mathbf{a} = (2, 1)$. L'errore $\mathbf{e} = \mathbf{b} - \mathbf{p} = (-1, 2)$ incontra la retta ad angolo retto, in $\mathbf{p} = (2, 1)$.
:::

## Proiezione su un sottospazio

::: definition def:orthogonal-projection (Proiezione ortogonale)
Sia $W$ un sottospazio di uno spazio con prodotto interno $V$, e sia $\mathbf{b}$ un vettore di $V$. Un vettore $\mathbf{p}$ è la **proiezione ortogonale** di $\mathbf{b}$ su $W$ quando $\mathbf{p}$ appartiene a $W$ e $\mathbf{b} - \mathbf{p}$ appartiene a $W^{\perp}$.
:::

Esiste al massimo un $\mathbf{p}$. Se $\mathbf{p}$ e $\mathbf{p}'$ soddisfano entrambi la condizione, allora $\mathbf{p} - \mathbf{p}' = (\mathbf{b} - \mathbf{p}') - (\mathbf{b} - \mathbf{p})$ appartiene a $W$ e a $W^{\perp}$, quindi è $\mathbf{0}$ per la @prop:orth-complement-subspace. Quando $W$ ha una base ortonormale, la proiezione esiste e la dà una formula.

::: proposition prop:orth-projection-formula (Proiezione mediante una base ortonormale)
Sia $\mathbf{q}_1, \dots, \mathbf{q}_k$ una base ortonormale di un sottospazio $W$ di $V$. Per ogni $\mathbf{b}$ in $V$, la proiezione ortogonale di $\mathbf{b}$ su $W$ è
$$ \mathbf{p} = \langle \mathbf{b}, \mathbf{q}_1 \rangle \mathbf{q}_1 + \dots + \langle \mathbf{b}, \mathbf{q}_k \rangle \mathbf{q}_k . $$ {#eq:orth-projection}
:::

::: proof
Il vettore $\mathbf{p}$ è una combinazione dei $\mathbf{q}_i$, quindi appartiene a $W$. Per ogni $j$,
$$ \langle \mathbf{b} - \mathbf{p}, \mathbf{q}_j \rangle = \langle \mathbf{b}, \mathbf{q}_j \rangle - \sum_{i=1}^{k} \langle \mathbf{b}, \mathbf{q}_i \rangle \langle \mathbf{q}_i, \mathbf{q}_j \rangle = \langle \mathbf{b}, \mathbf{q}_j \rangle - \langle \mathbf{b}, \mathbf{q}_j \rangle = 0 , $$
poiché resta solo il termine con $i = j$. Quindi $\mathbf{b} - \mathbf{p}$ è ortogonale a ogni $\mathbf{q}_j$, e appartiene a $W^{\perp}$ per il punto 2 della @prop:orth-complement-subspace.
:::

Ogni termine dell'@eq:orth-projection è la proiezione di $\mathbf{b}$ sulla retta di un $\mathbf{q}_i$. Per una base ortonormale la somma delle proiezioni sulle rette è la proiezione sul sottospazio. Se $\mathbf{b}$ appartiene a $W$, allora $\mathbf{p} = \mathbf{b}$, e l'@eq:orth-projection è di nuovo l'@eq:orth-coordinates. La @sec:gram-schmidt mostra che ogni sottospazio di dimensione finita ha una base ortonormale, quindi la proiezione esiste sempre in quel caso.

## Le equazioni normali

In $\mathbb{R}^m$ il sottospazio $W$ spesso si presenta come spazio delle colonne $C(A)$ di una matrice $A$ di dimensioni $m \times n$ a colonne indipendenti, non con una base ortonormale. Allora $\mathbf{p} = A\hat{\mathbf{x}}$ per un vettore $\hat{\mathbf{x}}$ di pesi, e la condizione $\mathbf{b} - A\hat{\mathbf{x}} \in C(A)^{\perp} = N(A^{\mathsf T})$ della @prop:fundamental-orthogonality diventa $A^{\mathsf T}(\mathbf{b} - A\hat{\mathbf{x}}) = \mathbf{0}$:
$$ A^{\mathsf T}A\,\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b} . $$ {#eq:orth-normal-equations}
Queste sono le [equazioni normali]{.idx}, le $n$ equazioni «l'errore è ortogonale a ogni colonna». Il Capitolo 11 le incontra di nuovo come equazioni dei minimi quadrati.

::: proposition prop:orth-gram-invertible (La matrice $A^{\mathsf T}A$)
Sia $A$ una matrice $m \times n$. Allora $N(A^{\mathsf T}A) = N(A)$. Quindi se le colonne di $A$ sono indipendenti, la matrice $n \times n$ $A^{\mathsf T}A$ è invertibile, e la proiezione di $\mathbf{b}$ su $C(A)$ è
$$ \mathbf{p} = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b} . $$ {#eq:orth-projection-matrix}
:::

::: proof
Se $A\mathbf{x} = \mathbf{0}$, allora $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$. Viceversa, se $A^{\mathsf T}A\mathbf{x} = \mathbf{0}$, allora
$$ 0 = \mathbf{x}^{\mathsf T}A^{\mathsf T}A\mathbf{x} = (A\mathbf{x})^{\mathsf T}(A\mathbf{x}) = \lVert A\mathbf{x} \rVert^2 , $$
quindi $A\mathbf{x} = \mathbf{0}$. Se le colonne di $A$ sono indipendenti, $N(A) = \{\mathbf{0}\}$ per la @prop:independence-test, quindi la matrice quadrata $A^{\mathsf T}A$ ha solo la soluzione nulla ed è invertibile. Allora $\hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1}A^{\mathsf T}\mathbf{b}$ risolve l'@eq:orth-normal-equations, e $A\hat{\mathbf{x}}$ appartiene a $C(A)$ con $\mathbf{b} - A\hat{\mathbf{x}}$ in $C(A)^{\perp}$.
:::

La matrice $P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ è la **matrice di proiezione** su $C(A)$. Per una colonna $\mathbf{a}$ è l'@eq:orth-line-matrix. Se le colonne di $A = Q$ sono ortonormali, $Q^{\mathsf T}Q = I$ e la formula diventa $P = QQ^{\mathsf T}$, che è l'@eq:orth-projection in forma matriciale: $QQ^{\mathsf T}\mathbf{b} = \sum \mathbf{q}_i(\mathbf{q}_i^{\mathsf T}\mathbf{b})$.

::: proposition prop:orth-projection-matrix (Matrici di proiezione)
Sia $P$ la matrice di proiezione su un sottospazio $W = C(A)$ di $\mathbb{R}^m$. Allora $P^2 = P$ e $P^{\mathsf T} = P$. La matrice $I - P$ è la matrice di proiezione su $W^{\perp}$, e $\mathbf{b} = P\mathbf{b} + (I - P)\mathbf{b}$ è la scomposizione di $\mathbf{b}$ secondo $\mathbb{R}^m = W \oplus W^{\perp}$.
:::

::: proof
Con $G = A^{\mathsf T}A$, che è simmetrica, $P^2 = AG^{-1}(A^{\mathsf T}A)G^{-1}A^{\mathsf T} = AG^{-1}A^{\mathsf T} = P$. Per la @prop:transpose-product, $P^{\mathsf T} = (A^{\mathsf T})^{\mathsf T}(G^{-1})^{\mathsf T}A^{\mathsf T} = AG^{-1}A^{\mathsf T}$, perché l'inversa di una matrice simmetrica è simmetrica. Per le affermazioni finali, $(I - P)\mathbf{b} = \mathbf{b} - P\mathbf{b}$ appartiene a $W^{\perp}$, e $\mathbf{b} - (I - P)\mathbf{b} = P\mathbf{b}$ appartiene a $W \subseteq (W^{\perp})^{\perp}$. Quindi $(I - P)\mathbf{b}$ è la proiezione di $\mathbf{b}$ su $W^{\perp}$.
:::

$P^2 = P$ dice che una seconda proiezione non cambia nulla, poiché $P\mathbf{b}$ appartiene già a $W$.

::: example ex:orth-project-plane (Proiezione su un piano)
Sia $W$ il piano in $\mathbb{R}^3$ generato da $\mathbf{a}_1 = (1, 1, 0)$ e $\mathbf{a}_2 = (0, 1, 1)$, e sia $\mathbf{b} = (2, 2, 3)$. Con questi vettori come colonne di $A$,
$$ A^{\mathsf T}A = \begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix}, \qquad A^{\mathsf T}\mathbf{b} = \begin{bmatrix} 4 \\ 5 \end{bmatrix} . $$
Le equazioni normali $2\hat x_1 + \hat x_2 = 4$, $\hat x_1 + 2\hat x_2 = 5$ danno $\hat x_1 = 1$ e $\hat x_2 = 2$. Quindi $\mathbf{p} = \mathbf{a}_1 + 2\mathbf{a}_2 = (1, 3, 2)$ e $\mathbf{e} = \mathbf{b} - \mathbf{p} = (1, -1, 1)$. Verifica: $\mathbf{e} \cdot \mathbf{a}_1 = 0$ e $\mathbf{e} \cdot \mathbf{a}_2 = 0$. La matrice di proiezione è
$$ P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T} = \frac13 \begin{bmatrix} 2 & 1 & -1 \\ 1 & 2 & 1 \\ -1 & 1 & 2 \end{bmatrix}, \qquad I - P = \frac13 \begin{bmatrix} 1 & -1 & 1 \\ -1 & 1 & -1 \\ 1 & -1 & 1 \end{bmatrix} . $$
La matrice $I - P$ è $\mathbf{n}\mathbf{n}^{\mathsf T}/3$ con $\mathbf{n} = (1, -1, 1)$, la proiezione sulla retta $W^{\perp}$. La @fig:orthogonality-opening mostra $\mathbf{b}$, $\mathbf{p}$ ed $\mathbf{e}$.
:::

## Il punto più vicino

::: theorem thm:best-approximation (Miglior approssimazione)
Sia $W$ un sottospazio di uno spazio con prodotto interno $V$, sia $\mathbf{b}$ un vettore di $V$, e sia $\mathbf{p}$ la proiezione ortogonale di $\mathbf{b}$ su $W$. Allora per ogni $\mathbf{w}$ in $W$,
$$ \lVert \mathbf{b} - \mathbf{w} \rVert^2 = \lVert \mathbf{b} - \mathbf{p} \rVert^2 + \lVert \mathbf{p} - \mathbf{w} \rVert^2 . $$
Quindi $\lVert \mathbf{b} - \mathbf{w} \rVert > \lVert \mathbf{b} - \mathbf{p} \rVert$ per ogni $\mathbf{w} \neq \mathbf{p}$ in $W$: la proiezione è l'unico punto di $W$ più vicino a $\mathbf{b}$.
:::

::: lean thm:best-approximation
:::

La @fig:best-approximation mostra il triangolo rettangolo della dimostrazione.

::: proof
Scriviamo $\mathbf{b} - \mathbf{w} = (\mathbf{b} - \mathbf{p}) + (\mathbf{p} - \mathbf{w})$. La prima parte appartiene a $W^{\perp}$, e la seconda appartiene a $W$, poiché $\mathbf{p}$ e $\mathbf{w}$ sono in $W$. Quindi le due parti sono ortogonali, e la @prop:orth-pythagoras dà l'equazione. Se $\mathbf{w} \neq \mathbf{p}$, l'ultimo termine è positivo.
:::

::: figure fig:best-approximation {fig=a1-best-approximation width=0.6}
Ogni punto $\mathbf{w}$ di $W$ diverso da $\mathbf{p}$ è più lontano da $\mathbf{b}$ di quanto lo sia $\mathbf{p}$. I punti $\mathbf{b}$, $\mathbf{p}$ e $\mathbf{w}$ formano un triangolo rettangolo con l'angolo retto in $\mathbf{p}$, e $\lVert \mathbf{b} - \mathbf{w} \rVert$ è il suo lato maggiore.
:::

Il teorema vale in ogni spazio con prodotto interno, quindi trova anche la funzione più vicina. Nello spazio delle funzioni continue su $[0, 1]$, la costante più vicina a $f(x) = x$ è la proiezione sulle costanti: la costante 1 ha lunghezza 1, quindi $\mathbf{p} = \langle x, 1 \rangle \cdot 1 = \tfrac12$. Nessuna costante ha da $x$ una distanza, in media quadratica, minore di quella di $\tfrac12$. Il Capitolo 11 proietta funzioni su spazi di polinomi e di somme trigonometriche.

## Calcolo di una proiezione

::: algorithm alg:projection (Proiezione su uno spazio delle colonne)
1. rendi ortonormali le colonne di $A$: $\mathbf{q}_1, \dots, \mathbf{q}_n$ (@sec:gram-schmidt)
2. $\mathbf{p} \leftarrow \mathbf{0}$
3. per $i = 1, \dots, n$:
4. | $c \leftarrow \mathbf{q}_i \cdot \mathbf{b}$
5. | $\mathbf{p} \leftarrow \mathbf{p} + c\,\mathbf{q}_i$
6. restituisci $\mathbf{p}$
:::

La funzione Go `Project` del pacchetto `qr` segue questi passi. Rende le colonne ortonormali mediante la funzione `Modified` della @sec:gram-schmidt, e poi somma le parti lungo i $\mathbf{q}_i$. Il suo test proietta $\mathbf{b} = (2, 2, 3)$ sul piano dell'@ex:orth-project-plane e ottiene $(1, 3, 2)$.

```go file=examples/A1/qr/project.go region=project
p := make([]float64, len(b))
for i := range q[0] {
    qi := Column(q, i)
    c := Dot(qi, b) // the coordinate of the projection along q_i
    for k := range p {
        p[k] += c * qi[k]
    }
}
return p, nil
```

Puoi anche risolvere con l'eliminazione le equazioni normali, l'@eq:orth-normal-equations. Per un piccolo esempio esatto è il metodo più veloce. In virgola mobile perde precisione quando le colonne di $A$ sono quasi dipendenti, e la @sec:householder e il Capitolo 11 spiegano perché.

::: pitfall pit:orth-sum-needs-orthogonal
La somma delle proiezioni sulle rette dà la proiezione sul sottospazio solo per una base ortogonale. Per il piano dell'@ex:orth-project-plane, le proiezioni di $\mathbf{b} = (2, 2, 3)$ sulle rette di $\mathbf{a}_1$ e $\mathbf{a}_2$ sono $2\mathbf{a}_1 = (2, 2, 0)$ e $\tfrac52\mathbf{a}_2 = (0, \tfrac52, \tfrac52)$. La loro somma $(2, \tfrac92, \tfrac52)$ non è $(1, 3, 2)$. I vettori $\mathbf{a}_1$ e $\mathbf{a}_2$ non sono ortogonali, poiché $\mathbf{a}_1 \cdot \mathbf{a}_2 = 1$.
:::

::: pitfall pit:orth-projection-not-invertible
Una matrice di proiezione $P$ su un sottospazio $W \neq \mathbb{R}^m$ non è invertibile: ogni vettore di $W^{\perp}$ va in $\mathbf{0}$. La formula $P = A(A^{\mathsf T}A)^{-1}A^{\mathsf T}$ non si semplifica in $AA^{-1}(A^{\mathsf T})^{-1}A^{\mathsf T} = I$, perché una matrice $A$ non quadrata non ha inversa.
:::

::: check chk:projections
1. Proietta $\mathbf{b} = (1, 2, 3)$ sulla retta per $\mathbf{a} = (1, 1, 1)$, e trova l'errore.
2. Trova la matrice di proiezione sulla retta per $(1, 2)$, e verifica che $P^2 = P$.
3. Qual è la proiezione di $\mathbf{b}$ su $W$ quando $\mathbf{b}$ appartiene a $W^{\perp}$?
:::
