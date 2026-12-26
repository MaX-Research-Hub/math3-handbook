---
title: Derivate parziali seconde e matrice hessiana
source: content/N2-multivariable-calculus/06-higher-derivatives/01-hder-hessian.md
source_hash: "39c4871c"
translator: agent
reviewed_by: ""
---

Sia $U \subseteq \mathbb{R}^n$ un insieme aperto e $f \colon U \to \mathbb{R}$. Se la derivata parziale $\partial_i f = \partial f / \partial x_i$ (@def:partial-derivative) esiste su $U$, è a sua volta una funzione su $U$ e può avere le sue derivate parziali. Scriviamo
$$ \partial_j \partial_i f = \frac{\partial^2 f}{\partial x_j \, \partial x_i} = \frac{\partial}{\partial x_j} \Big( \frac{\partial f}{\partial x_i} \Big) $$ {#eq:hder-second-partial}
per la derivata parziale rispetto a $x_j$ della derivata parziale rispetto a $x_i$. L'ordine conta nella notazione: l'operatore più vicino a $f$ agisce per primo. In due variabili scriviamo anche $f_x = \partial f / \partial x$ e $f_{xy} = (f_x)_y = \partial^2 f / \partial y \, \partial x$. Le derivate parziali $\partial_j \partial_i f$ con $i \ne j$ sono le **derivate parziali miste** di $f$.

::: example ex:hder-first-hessian (Derivate parziali seconde a mano)
Sia $f(x, y) = x^3 y + y^2$. Allora $f_x = 3x^2 y$ e $f_y = x^3 + 2y$, e
$$ f_{xx} = 6xy, \qquad f_{xy} = 3x^2, \qquad f_{yx} = 3x^2, \qquad f_{yy} = 2 . $$
Le due derivate parziali miste coincidono. In $(1, 2)$ i quattro numeri sono $12$, $3$, $3$ e $2$.
:::

Le $n^2$ derivate parziali seconde in un punto riempiono una matrice quadrata.

::: definition def:hessian (La matrice hessiana)
Sia $U \subseteq \mathbb{R}^n$ un insieme aperto, sia $f \colon U \to \mathbb{R}$ e sia $\mathbf{a} \in U$. Supponiamo che le derivate parziali $\partial_i f$ esistano in un intorno di $\mathbf{a}$ e che tutte le derivate parziali seconde $\partial_j \partial_i f(\mathbf{a})$ esistano. La **matrice hessiana** di $f$ in $\mathbf{a}$ è la matrice $n \times n$
$$ H_f(\mathbf{a}) = \begin{bmatrix} \partial_1 \partial_1 f(\mathbf{a}) & \cdots & \partial_n \partial_1 f(\mathbf{a}) \\ \vdots & & \vdots \\ \partial_1 \partial_n f(\mathbf{a}) & \cdots & \partial_n \partial_n f(\mathbf{a}) \end{bmatrix} , $$
il cui elemento nella riga $i$ e nella colonna $j$ è $\partial_j \partial_i f(\mathbf{a})$.
:::

::: lean def:hessian
:::

La riga $i$ di $H_f(\mathbf{a})$ contiene le derivate parziali della funzione $\partial_i f$, quindi è il gradiente di $\partial_i f$ in $\mathbf{a}$ scritto come riga. Perciò la matrice hessiana è la matrice jacobiana del gradiente (@def:jacobian-matrix):
$$ H_f(\mathbf{a}) = J_{\nabla f}(\mathbf{a}) . $$ {#eq:hder-hessian-jacobian}
Quando $\nabla f$ è differenziabile in $\mathbf{a}$, la sua derivata è l'applicazione lineare con matrice $H_f(\mathbf{a})$ (@thm:jacobian-represents-derivative). Il gradiente dice come varia $f$, e la matrice hessiana dice come varia il gradiente.

::: example ex:hder-hessian-three (Una matrice hessiana in tre variabili)
Sia $f(x, y, z) = xyz + x^2$. Allora $\nabla f = (yz + 2x, \ xz, \ xy)$ e la matrice hessiana è
$$ H_f(x, y, z) = \begin{bmatrix} 2 & z & y \\ z & 0 & x \\ y & x & 0 \end{bmatrix} . $$
In $(1, 1, 1)$ la matrice ha tutti gli elementi uguali a $1$ tranne la diagonale $2, 0, 0$. È simmetrica, come nell'@ex:hder-first-hessian.
:::

::: example ex:hder-quadratic-hessian (L'hessiana di una funzione quadratica)
Sia $A$ una matrice simmetrica di ordine $n$, $\mathbf{b} \in \mathbb{R}^n$ e $f(\mathbf{x}) = \tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x} + \mathbf{b} \cdot \mathbf{x}$. In coordinate $f(\mathbf{x}) = \tfrac12 \sum_{k, l} a_{kl} x_k x_l + \sum_k b_k x_k$. Il termine $a_{kl} x_k x_l$ contribuisce con $a_{il} x_l$ a $\partial_i f$ quando $k = i$, e con $a_{ki} x_k$ quando $l = i$. Con $a_{ki} = a_{ik}$ si ottiene
$$ \partial_i f(\mathbf{x}) = \sum_{l} a_{il} x_l + b_i , \qquad \nabla f(\mathbf{x}) = A\mathbf{x} + \mathbf{b} , \qquad H_f(\mathbf{x}) = A . $$
Perciò la matrice hessiana di una funzione quadratica è costante, ed è la matrice della forma quadratica (@def:quadratic-form). La funzione quadratica $\tfrac12 \mathbf{x}^{\mathsf T} A \mathbf{x}$ è una coppa, un cappello o una sella secondo i segni degli autovalori di $A$, come mostra la @fig:hder-hessian-shapes. La @sec:hder-taylor mostra che ogni funzione di classe $C^2$ assomiglia a una funzione quadratica in un intorno di un punto, con la sua matrice hessiana al posto di $A$.
:::

In tutti e tre gli esempi la matrice hessiana è simmetrica: $\partial_j \partial_i f = \partial_i \partial_j f$. Non è un caso, e la sezione successiva lo dimostra sotto un'ipotesi di continuità. Senza tale ipotesi la simmetria può non valere.

::: check chk:hder-hessian
1. Trova la matrice hessiana di $f(x, y) = e^{x} \sin y$ in $(0, \pi/2)$.
2. Sia $f(x, y) = x^2 y^3$. Calcola $f_{xy}$ e $f_{yx}$ e verifica che coincidono.
:::
