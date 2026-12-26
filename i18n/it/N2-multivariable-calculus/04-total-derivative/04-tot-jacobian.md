---
title: La matrice jacobiana
source: content/N2-multivariable-calculus/04-total-derivative/04-tot-jacobian.md
source_hash: "7c403cb9"
translator: agent
reviewed_by: ""
---

La derivata totale $D\mathbf{f}(\mathbf{a})$ è un'applicazione lineare da $\mathbb{R}^n$ a $\mathbb{R}^m$. Per il @thm:matrix-of-map essa ha una matrice $m \times n$, le cui colonne sono le immagini $D\mathbf{f}(\mathbf{a})\mathbf{e}_j$ dei vettori della base standard. Per la @prop:tot-directional-linear queste colonne sono le derivate parziali $\partial_j \mathbf{f}(\mathbf{a})$. Quindi le derivate parziali danno la matrice della derivata.

::: definition def:jacobian-matrix (Matrice jacobiana)
Sia $\mathbf{f} = (f_1, \dots, f_m) \colon U \to \mathbb{R}^m$ tale che tutte le sue derivate parziali esistano in $\mathbf{a} \in U$. La **matrice jacobiana** di $\mathbf{f}$ in $\mathbf{a}$ è la matrice $m \times n$
$$ J_{\mathbf{f}}(\mathbf{a}) = \begin{pmatrix} \partial_1 f_1(\mathbf{a}) & \cdots & \partial_n f_1(\mathbf{a}) \\ \vdots & & \vdots \\ \partial_1 f_m(\mathbf{a}) & \cdots & \partial_n f_m(\mathbf{a}) \end{pmatrix} . $$ {#eq:tot-jacobian}
:::

::: lean def:jacobian-matrix
:::

L'elemento in riga $i$ e colonna $j$ è $\partial_j f_i(\mathbf{a})$. La riga $i$ contiene le derivate parziali della coordinata $f_i$, e la colonna $j$ è il vettore $\partial_j \mathbf{f}(\mathbf{a})$. Per $m = n$ il determinante di $J_{\mathbf{f}}(\mathbf{a})$ è il determinante jacobiano, che misura come $\mathbf{f}$ cambia aree e volumi vicino ad $\mathbf{a}$. Il Capitolo 11 lo usa per il cambio di variabili negli integrali.

::: theorem thm:jacobian-represents-derivative (La matrice jacobiana rappresenta la derivata)
Sia $\mathbf{f} \colon U \to \mathbb{R}^m$ differenziabile in $\mathbf{a}$. Allora tutte le derivate parziali di $\mathbf{f}$ esistono in $\mathbf{a}$ e
$$ D\mathbf{f}(\mathbf{a})\mathbf{h} = J_{\mathbf{f}}(\mathbf{a})\mathbf{h} \qquad \text{per ogni } \mathbf{h} \in \mathbb{R}^n . $$ {#eq:tot-jacobian-derivative}
:::

::: proof
Per la @prop:tot-directional-linear la derivata parziale $\partial_j \mathbf{f}(\mathbf{a})$ esiste ed è uguale a $D\mathbf{f}(\mathbf{a})\mathbf{e}_j$. Le sue coordinate sono i numeri $\partial_j f_i(\mathbf{a})$, quindi essa è la colonna $j$ di $J_{\mathbf{f}}(\mathbf{a})$. Per il @thm:matrix-of-map, la matrice con colonne $D\mathbf{f}(\mathbf{a})\mathbf{e}_j$ è la matrice di $D\mathbf{f}(\mathbf{a})$.
:::

::: lean thm:jacobian-represents-derivative
:::

Quindi per un'applicazione differenziabile calcoliamo la derivata con le derivate parziali, che sono derivate in una variabile. In coordinate, l'@eq:tot-jacobian-derivative dice
$$ \mathbf{f}(\mathbf{a} + \mathbf{h}) \approx \mathbf{f}(\mathbf{a}) + J_{\mathbf{f}}(\mathbf{a})\mathbf{h} , \qquad f_i(\mathbf{a} + \mathbf{h}) \approx f_i(\mathbf{a}) + \sum_{j=1}^n \partial_j f_i(\mathbf{a}) \, h_j , $$
con un errore piccolo rispetto a $\lVert \mathbf{h} \rVert$.

::: pitfall pit:tot-jacobian-exists (Una matrice jacobiana non rende differenziabile un'applicazione)
Il @thm:jacobian-represents-derivative vale in una sola direzione. La funzione $f$ dell'@ex:tot-bad-function ha matrice jacobiana $(0 \;\; 0)$ nell'origine, ma non è differenziabile lì. Prima di usare $J_{\mathbf{f}}(\mathbf{a})$ come derivata, controlla che $\mathbf{f}$ sia differenziabile in $\mathbf{a}$. La @sec:tot-c1 dà il modo solito di verificarlo.
:::

::: example ex:tot-jacobian-examples (Matrici jacobiane)
1. Per $\mathbf{f}(x, y, z) = (xyz, \; x^2 + z)$ si ottiene la matrice $2 \times 3$
$$ J_{\mathbf{f}}(x, y, z) = \begin{pmatrix} yz & xz & xy \\ 2x & 0 & 1 \end{pmatrix} . $$
2. Per una funzione $f \colon U \to \mathbb{R}$ la matrice jacobiana è una riga, $J_f(\mathbf{a}) = \big(\partial_1 f(\mathbf{a}) \;\; \cdots \;\; \partial_n f(\mathbf{a})\big)$. Per $f(x, y) = xy$ è $(y \;\; x)$, in accordo con l'@ex:tot-derivative-examples.
3. Per una curva $\boldsymbol{\gamma} \colon I \to \mathbb{R}^m$ si ha $n = 1$, e la matrice jacobiana è la colonna $\boldsymbol{\gamma}'(t)$ del Capitolo 3. Per $n = m = 1$ è la matrice $(f'(a))$ di tipo $1 \times 1$ di N1.
4. Per l'applicazione $\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{b}$ la matrice jacobiana è $A$ in ogni punto.
:::

::: example ex:tot-polar-jacobian (Coordinate polari)
L'applicazione $\mathbf{P}(r, \theta) = (r\cos\theta, \; r\sin\theta)$ manda le coordinate polari nel punto del piano. La sua matrice jacobiana è
$$ J_{\mathbf{P}}(r, \theta) = \begin{pmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{pmatrix} , \qquad \det J_{\mathbf{P}}(r, \theta) = r . $$
La prima colonna è il versore che si allontana dall'origine, e la seconda colonna è $r$ volte il versore che ruota in senso antiorario. Il @thm:c1-implies-differentiable mostra che $\mathbf{P}$ è differenziabile, quindi $D\mathbf{P}(r, \theta)$ è questa matrice.

La @fig:tot-jacobian-grid mostra cosa significa questo. Un quadrato piccolo $[r, r + \delta] \times [\theta, \theta + \delta]$ nel piano $(r, \theta)$ va in un pezzo di corona circolare. Il pezzo è vicino al parallelogramma che $J_{\mathbf{P}}(r, \theta)$ costruisce dal quadrato, e la sua area è vicina a $r\delta^2$.
:::

::: figure fig:tot-jacobian-grid {fig=n2-jacobian-grid width=0.9}
(a) Una griglia di quadrati di lato $\delta = 0.15$ nel piano $(r, \theta)$, con il quadrato in $(r, \theta) = (1, 0.6)$ evidenziato. (b) Le immagini delle linee della griglia tramite $\mathbf{P}$, che sono circonferenze e raggi. Il quadrato evidenziato va nel pezzo di corona circolare ombreggiato. Il parallelogramma tratteggiato è $\mathbf{P}(1, 0.6) + J_{\mathbf{P}}(1, 0.6)\,[0, \delta]^2$. L'area del pezzo è $0.0242$, e l'area del parallelogramma è $r\delta^2 = 0.0225$.
:::

::: check chk:tot-jacobian
Trova la matrice jacobiana di $\mathbf{f}(x, y) = (x + y, \; xy, \; e^x)$ nel punto $(0, 1)$.
:::
