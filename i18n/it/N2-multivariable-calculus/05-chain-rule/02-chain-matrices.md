---
title: La regola della catena in forma matriciale
source: content/N2-multivariable-calculus/05-chain-rule/02-chain-matrices.md
source_hash: "cfb63cf5"
translator: agent
reviewed_by: ""
---

A1 ha mostrato che la matrice di una composizione di applicazioni lineari è il prodotto delle loro matrici (@thm:composition-matrix). Con la regola della catena questo si traduce in una regola per le matrici jacobiane.

::: theorem thm:jacobian-product (Jacobiana di una composizione)
Nelle ipotesi del @thm:chain-rule-rn,
$$ J_{\mathbf{g} \circ \mathbf{f}}(\mathbf{a}) = J_{\mathbf{g}}(\mathbf{f}(\mathbf{a})) \, J_{\mathbf{f}}(\mathbf{a}) . $$
In termini di componenti, per $i = 1, \dots, p$ e $j = 1, \dots, n$,
$$ \frac{\partial (g_i \circ \mathbf{f})}{\partial x_j}(\mathbf{a}) = \sum_{k=1}^{m} \frac{\partial g_i}{\partial y_k}(\mathbf{f}(\mathbf{a})) \, \frac{\partial f_k}{\partial x_j}(\mathbf{a}) . $$ {#eq:chain-entries}
:::

::: proof
Per il @thm:jacobian-represents-derivative, $J_{\mathbf{f}}(\mathbf{a})$ è la matrice di $D\mathbf{f}(\mathbf{a})$, e lo stesso vale per $\mathbf{g}$ in $\mathbf{f}(\mathbf{a})$ e per $\mathbf{g} \circ \mathbf{f}$ in $\mathbf{a}$. Per il @thm:chain-rule-rn, $D(\mathbf{g} \circ \mathbf{f})(\mathbf{a})$ è la composizione $D\mathbf{g}(\mathbf{f}(\mathbf{a})) \circ D\mathbf{f}(\mathbf{a})$, e per il @thm:composition-matrix la sua matrice è il prodotto delle due matrici. L'@eq:chain-entries è la regola per l'elemento in riga $i$ e colonna $j$ di un prodotto (@def:matrix-product).
:::

::: lean thm:jacobian-product
:::

Le dimensioni combaciano: $J_{\mathbf{g}}$ è di tipo $p \times m$ e $J_{\mathbf{f}}$ è di tipo $m \times n$, quindi il prodotto è di tipo $p \times n$, come la matrice jacobiana di un'applicazione da $\mathbb{R}^n$ a $\mathbb{R}^p$. L'indice $k$ della somma scorre sulle variabili intermedie, le $m$ coordinate di $\mathbb{R}^m$.

::: example ex:chain-matrix-example (Un prodotto tra una matrice $2 \times 3$ e una $3 \times 2$)
Sia $\mathbf{f}(s, t) = (st, \ s + t, \ t^2)$ da $\mathbb{R}^2$ a $\mathbb{R}^3$, e $\mathbf{g}(x, y, z) = (xz, \ x + y^2)$ da $\mathbb{R}^3$ a $\mathbb{R}^2$. In $(s, t) = (1, 2)$ si ha $\mathbf{f}(1, 2) = (2, 3, 4)$ e
$$ J_{\mathbf{g}}(2, 3, 4) J_{\mathbf{f}}(1, 2) = \begin{bmatrix} z & 0 & x \\ 1 & 2y & 0 \end{bmatrix} \begin{bmatrix} t & s \\ 1 & 1 \\ 0 & 2t \end{bmatrix} = \begin{bmatrix} 4 & 0 & 2 \\ 1 & 6 & 0 \end{bmatrix} \begin{bmatrix} 2 & 1 \\ 1 & 1 \\ 0 & 4 \end{bmatrix} = \begin{bmatrix} 8 & 12 \\ 8 & 7 \end{bmatrix} . $$
Per verificare, $\mathbf{g}(\mathbf{f}(s, t)) = \big( st^3, \ st + (s + t)^2 \big)$. Le sue derivate parziali in $(1, 2)$ sono $t^3 = 8$ e $3st^2 = 12$ nella prima riga, e $t + 2(s + t) = 8$ e $s + 2(s + t) = 7$ nella seconda.
:::

## Tre casi particolari

*Una funzione lungo una curva.* Sia $\boldsymbol{\gamma} \colon I \to U$ una curva differenziabile su un intervallo aperto $I$ e $f \colon U \to \mathbb{R}$ differenziabile. Allora $J_{\boldsymbol{\gamma}}(t)$ è la colonna $\boldsymbol{\gamma}'(t)$, la velocità della @def:cur-velocity, e $J_f$ è la riga $\nabla f^{\mathsf T}$. Il loro prodotto è un numero:
$$ (f \circ \boldsymbol{\gamma})'(t) = \nabla f(\boldsymbol{\gamma}(t)) \cdot \boldsymbol{\gamma}'(t) = \sum_{k=1}^{n} \frac{\partial f}{\partial x_k}(\boldsymbol{\gamma}(t)) \, \gamma_k'(t) . $$ {#eq:chain-along-curve}
La @sec:chain-classical ricava questa formula e la usa sugli insiemi di livello.

*Determinanti.* Per $n = m = p$ le matrici jacobiane sono quadrate. Il determinante di un prodotto è il prodotto dei determinanti (@thm:det-product), quindi
$$ \det J_{\mathbf{g} \circ \mathbf{f}}(\mathbf{a}) = \det J_{\mathbf{g}}(\mathbf{f}(\mathbf{a})) \, \det J_{\mathbf{f}}(\mathbf{a}) . $$ {#eq:chain-det}
A1 ha interpretato $|\det A|$ come il fattore per cui $A$ moltiplica aree e volumi (@thm:det-volume). Vicino ad $\mathbf{a}$ l'applicazione $\mathbf{f}$ è vicina all'applicazione lineare $D\mathbf{f}(\mathbf{a})$, quindi moltiplica le aree piccole per circa $|\det J_{\mathbf{f}}(\mathbf{a})|$. Allora l'@eq:chain-det dice che i fattori di due applicazioni si moltiplicano. La @sec:chain-coordinates usa l'@eq:chain-det per calcolare il determinante dell'applicazione sferica, e il Capitolo 11 trasforma il fattore nel cambio di variabili negli integrali.

*Applicazioni inverse.* Sia $\mathbf{f} \colon U \to V$ una biiezione tra aperti di $\mathbb{R}^n$, differenziabile in $\mathbf{a}$, e supponiamo che la sua inversa $\mathbf{f}^{-1}$ sia differenziabile in $\mathbf{b} = \mathbf{f}(\mathbf{a})$. La composizione $\mathbf{f}^{-1} \circ \mathbf{f}$ è l'identità di $U$, la cui matrice jacobiana è la matrice identità $I$. Quindi il @thm:jacobian-product dà
$$ J_{\mathbf{f}^{-1}}(\mathbf{b}) \, J_{\mathbf{f}}(\mathbf{a}) = I . $$
Dunque $J_{\mathbf{f}}(\mathbf{a})$ è invertibile, e $J_{\mathbf{f}^{-1}}(\mathbf{b}) = J_{\mathbf{f}}(\mathbf{a})^{-1}$ (@def:inverse-matrix). In una variabile questa è la regola $(f^{-1})'(b) = 1/f'(a)$. Il ragionamento suppone che $\mathbf{f}^{-1}$ sia differenziabile. Il Capitolo 8 dimostra che ciò vale vicino ad $\mathbf{a}$ quando $\mathbf{f}$ è di classe $C^1$ e $\det J_{\mathbf{f}}(\mathbf{a}) \ne 0$.

::: example ex:chain-affine (Applicazioni affini)
Sia $\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{c}$ con una matrice $A$ di tipo $m \times n$. Allora $\mathbf{f}(\mathbf{a} + \mathbf{h}) = \mathbf{f}(\mathbf{a}) + A\mathbf{h}$ con resto $\mathbf{0}$, quindi $J_{\mathbf{f}}(\mathbf{a}) = A$ in ogni punto. Per $g \colon \mathbb{R}^m \to \mathbb{R}$, la funzione $g(A\mathbf{x} + \mathbf{c})$ ha gradiente $A^{\mathsf T} \nabla g(A\mathbf{x} + \mathbf{c})$, la trasposta della riga $\nabla g^{\mathsf T} A$. Per esempio, $\nabla \big( \sin(2x + 3y) \big) = \cos(2x + 3y) \, (2, 3)$.
:::

::: check chk:chain-matrices
1. Sia $\mathbf{f} \colon \mathbb{R}^3 \to \mathbb{R}^2$ e $\mathbf{g} \colon \mathbb{R}^2 \to \mathbb{R}^4$. Quali sono le dimensioni di $J_{\mathbf{f}}$, $J_{\mathbf{g}}$ e $J_{\mathbf{g} \circ \mathbf{f}}$?
2. Sia $\mathbf{f}(x, y) = (x^2 - y^2, \ 2xy)$. Calcola $\det J_{\mathbf{f}}(x, y)$, e poi $\det J_{\mathbf{f} \circ \mathbf{f}}(1, 1)$ con l'@eq:chain-det.
:::
