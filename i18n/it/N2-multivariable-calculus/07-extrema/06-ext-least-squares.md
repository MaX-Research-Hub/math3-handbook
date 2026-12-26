---
title: Minimi quadrati
source: content/N2-multivariable-calculus/07-extrema/06-ext-least-squares.md
source_hash: "97190772"
translator: agent
reviewed_by: ""
---

A1 ha risolto il sistema $A\mathbf{x} = \mathbf{b}$ con più equazioni che incognite nel senso dei minimi quadrati (@def:least-squares-solution): una soluzione ai minimi quadrati rende l'errore $\lVert A\mathbf{x} - \mathbf{b} \rVert$ il più piccolo possibile. A1 l'ha trovata con le proiezioni ortogonali, che hanno portato alle equazioni normali $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$ (@thm:normal-equations). Qui l'analisi le ritrova come punti critici di una funzione di $n$ variabili.

## L'errore come funzione

Sia $A$ una matrice $m \times n$ e $\mathbf{b} \in \mathbb{R}^m$. L'errore quadratico è
$$ E(\mathbf{x}) = \lVert A\mathbf{x} - \mathbf{b} \rVert^2 = \sum_{i=1}^{m} \big( (A\mathbf{x})_i - b_i \big)^2 , \qquad \mathbf{x} \in \mathbb{R}^n . $$
È un polinomio di secondo grado nelle coordinate di $\mathbf{x}$. Per ogni $\mathbf{x}$ e $\mathbf{h}$, il vettore $A(\mathbf{x} + \mathbf{h}) - \mathbf{b}$ è la somma di $A\mathbf{x} - \mathbf{b}$ e $A\mathbf{h}$, quindi
$$ E(\mathbf{x} + \mathbf{h}) = E(\mathbf{x}) + 2 \, \mathbf{h}^{\mathsf T} A^{\mathsf T} (A\mathbf{x} - \mathbf{b}) + \lVert A\mathbf{h} \rVert^2 . $$ {#eq:ext-lsq-expansion}
Il termine centrale è lineare in $\mathbf{h}$, e l'ultimo è al più $\lVert A \rVert_F^2 \lVert \mathbf{h} \rVert^2$ per l'@eq:rn-frobenius-bound. Dunque il termine centrale è la derivata, e l'ultimo termine è quello di ordine due:
$$ \nabla E(\mathbf{x}) = 2 A^{\mathsf T} (A\mathbf{x} - \mathbf{b}), \qquad H_E(\mathbf{x}) = 2 A^{\mathsf T} A . $$ {#eq:ext-lsq-gradient}
I punti critici di $E$ sono le soluzioni di $A^{\mathsf T}A\mathbf{x} = A^{\mathsf T}\mathbf{b}$, le equazioni normali.

::: proposition prop:least-squares-minimum (Minimi quadrati come minimo)
Sia $A$ una matrice $m \times n$, sia $\mathbf{b} \in \mathbb{R}^m$ e sia $E(\mathbf{x}) = \lVert A\mathbf{x} - \mathbf{b} \rVert^2$.

1. Un punto $\hat{\mathbf{x}}$ è un punto di minimo globale di $E$ se e solo se $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$.
2. Se le colonne di $A$ sono indipendenti, allora $A^{\mathsf T}A$ è definita positiva, e $\hat{\mathbf{x}} = (A^{\mathsf T}A)^{-1} A^{\mathsf T}\mathbf{b}$ è l'unico punto di minimo di $E$.
:::

::: proof
1. Sia $A^{\mathsf T}A\hat{\mathbf{x}} = A^{\mathsf T}\mathbf{b}$. Allora il termine centrale dell'@eq:ext-lsq-expansion in $\hat{\mathbf{x}}$ è nullo e
$$ E(\hat{\mathbf{x}} + \mathbf{h}) = E(\hat{\mathbf{x}}) + \lVert A\mathbf{h} \rVert^2 \ge E(\hat{\mathbf{x}}) \qquad \text{per ogni } \mathbf{h} . $$
Quindi $\hat{\mathbf{x}}$ è un punto di minimo globale. Viceversa, un punto di minimo globale di $E$ su $\mathbb{R}^n$ è un punto critico per il @thm:fermat-rn, dunque $\nabla E(\hat{\mathbf{x}}) = \mathbf{0}$, che sono le equazioni normali dell'@eq:ext-lsq-gradient.
2. Se le colonne di $A$ sono indipendenti, allora $A\mathbf{h} \ne \mathbf{0}$ per $\mathbf{h} \ne \mathbf{0}$. Quindi $\mathbf{h}^{\mathsf T}A^{\mathsf T}A\mathbf{h} = \lVert A\mathbf{h} \rVert^2 > 0$ e $A^{\mathsf T}A$ è definita positiva. Essa è quindi invertibile (@thm:ata-invertible) e le equazioni normali hanno esattamente una soluzione. Dalla formula del punto 1, $E(\hat{\mathbf{x}} + \mathbf{h}) > E(\hat{\mathbf{x}})$ per $\mathbf{h} \ne \mathbf{0}$, quindi nessun altro punto dà il valore minimo.
:::

::: lean prop:least-squares-minimum
:::

La dimostrazione non usa il criterio della derivata seconda: per un polinomio di secondo grado la formula di Taylor è esatta, e l'@eq:ext-lsq-expansion mostra l'intera funzione in una volta. Poiché $2A^{\mathsf T}A$ è semidefinita positiva, $E$ è convessa, e la @sec:ext-convex spiega perché ogni punto critico è un minimo globale.

## Approssimazione con un piano

::: example ex:ext-lsq-plane (Il piano migliore attraverso nove punti)
Nove misure $z_i$ sono prese nei punti $(x_i, y_i)$ della griglia $\{0, 1, 2\}^2$:

| $(x, y)$ | $(0,0)$ | $(1,0)$ | $(2,0)$ | $(0,1)$ | $(1,1)$ | $(2,1)$ | $(0,2)$ | $(1,2)$ | $(2,2)$ |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| $z$ | 1 | 2 | 4 | 2 | 3 | 5 | 4 | 5 | 7 |

Cerchiamo il piano $z = c_0 + c_1 x + c_2 y$ che rende minima la somma dei quadrati degli errori verticali
$$ E(c_0, c_1, c_2) = \sum_{i=1}^{9} (c_0 + c_1 x_i + c_2 y_i - z_i)^2 $$
La matrice $A$ ha righe $(1, x_i, y_i)$. Sulla griglia, sia $x$ sia $y$ assumono i valori $0, 1, 2$ tre volte ciascuno, quindi $\sum x_i = \sum y_i = 9$, $\sum x_i^2 = \sum y_i^2 = 15$ e $\sum x_i y_i = 3 \cdot 3 = 9$. I dati danno $\sum z_i = 33$ e $\sum x_i z_i = \sum y_i z_i = 42$. Le equazioni normali sono
$$ \begin{bmatrix} 9 & 9 & 9 \\ 9 & 15 & 9 \\ 9 & 9 & 15 \end{bmatrix} \begin{bmatrix} c_0 \\ c_1 \\ c_2 \end{bmatrix} = \begin{bmatrix} 33 \\ 42 \\ 42 \end{bmatrix} . $$
Sottraiamo la prima riga dalla seconda e dalla terza: $6c_1 = 9$ e $6c_2 = 9$, quindi $c_1 = c_2 = \tfrac32$. Poi $9c_0 = 33 - 27$ dà $c_0 = \tfrac23$. Il piano migliore è
$$ z = \tfrac23 + \tfrac32 x + \tfrac32 y . $$
Gli errori $z_i - (\tfrac23 + \tfrac32 x_i + \tfrac32 y_i)$ sono $\tfrac13$ nei quattro angoli, $-\tfrac16$ nei quattro punti medi dei lati, e $-\tfrac23$ nel centro. La loro somma è 0, e il valore minimo è $E = 4 \cdot \tfrac19 + 4 \cdot \tfrac{1}{36} + \tfrac49 = 1$. I minori principali di $A^{\mathsf T}A$ sono $9$, $54$ e $324$, quindi è definita positiva, e il piano è l'unico migliore. La @fig:ext-least-squares-plane mostra i punti e il piano.
:::

::: figure fig:ext-least-squares-plane {fig=n2-least-squares-plane width=0.7}
Nove punti dati e il piano migliore $z = \tfrac23 + \tfrac32 x + \tfrac32 y$. I segmenti verticali sono gli errori. I quattro angoli si trovano $\tfrac13$ sopra il piano, e gli altri cinque punti stanno sotto, rappresentati come punti vuoti. La somma dei quadrati degli errori è 1, il minimo possibile per un piano.
:::

A1 adatta una retta a punti $(t_i, y_i)$ nello stesso modo (@prop:regression-line), e l'@exr:ext-least-squares-line chiede di trovarla con l'analisi.

::: check chk:ext-least-squares
Siano $y_1, \dots, y_m$ dei numeri. Quale numero $c$ rende minimo $E(c) = \sum_{i=1}^{m} (c - y_i)^2$? Quali sono la matrice $A$ e il vettore $\mathbf{b}$ di questo problema?
:::
