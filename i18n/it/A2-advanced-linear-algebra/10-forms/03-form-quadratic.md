---
title: Forme quadratiche su un campo
source: content/A2-advanced-linear-algebra/10-forms/03-form-quadratic.md
source_hash: "89672c3f"
translator: agent
reviewed_by: ""
---

## Forme quadratiche e polarizzazione

In A1 una forma quadratica era una funzione $x^{\mathsf T}Ax$ su $\mathbb{R}^n$. Su un campo generale la definiamo senza matrici, tramite due sue proprietà.

::: definition def:form-quadratic-field (Forma quadratica su un campo)
Una **forma quadratica su un campo** $F$, su uno spazio vettoriale $V$ su $F$, è un'applicazione $Q : V \to F$ tale che $Q(av) = a^2Q(v)$ per ogni $a$ in $F$ e $v$ in $V$, e tale che
$$ B_Q(u, v) = Q(u + v) - Q(u) - Q(v) $$
sia una forma bilineare. Due forme quadratiche $Q$ e $Q'$ su $F^n$ sono [forme quadratiche equivalenti]{.idx} quando $Q'(x) = Q(Px)$ per una matrice invertibile $P$.
:::

::: lean def:form-quadratic-field
:::

La forma $B_Q$ è simmetrica. In coordinate una forma quadratica è un polinomio omogeneo di grado 2, $Q(x) = \sum_{i \le j} c_{ij}x_ix_j$ (@exr:form-quadratic-polynomial). Ogni forma bilineare simmetrica $B$ dà la forma quadratica $Q(v) = B(v, v)$, e allora $B_Q = 2B$. Quando possiamo dividere per 2, la corrispondenza funziona in entrambe le direzioni.

::: theorem thm:form-polarization (Polarizzazione)
Sia $1 + 1 \neq 0$ in $F$. Le applicazioni $B \mapsto Q$ con $Q(v) = B(v, v)$ e $Q \mapsto B$ con
$$ B(u, v) = \tfrac12\left(Q(u + v) - Q(u) - Q(v)\right) $$ {#eq:form-polarization}
sono biiezioni inverse tra le forme bilineari simmetriche e le forme quadratiche su $V$.
:::

::: proof
Se $Q(v) = B(v, v)$ con $B$ simmetrica, allora $Q(u + v) - Q(u) - Q(v) = B(u, v) + B(v, u) = 2B(u, v)$, quindi l'@eq:form-polarization restituisce $B$. Viceversa, sia $Q$ una forma quadratica e $B = \frac12B_Q$. Allora $B$ è bilineare e simmetrica, e $B(v, v) = \frac12(Q(2v) - 2Q(v)) = \frac12(4Q(v) - 2Q(v)) = Q(v)$.
:::

::: lean thm:form-polarization
:::

In termini di matrici, il polinomio $\sum_{i \le j} c_{ij}x_ix_j$ corrisponde alla matrice simmetrica con elementi diagonali $c_{ii}$ ed elementi fuori diagonale $c_{ij}/2$. Quindi $x_1^2 + 6x_1x_2 + 5x_2^2$ ha matrice $\begin{pmatrix} 1 & 3 \\ 3 & 5 \end{pmatrix}$. Due forme quadratiche sono equivalenti esattamente quando le loro matrici sono congruenti, e il @thm:form-orthogonal-basis dice che ogni forma quadratica è equivalente a una [forma diagonale]{.idx} $d_1x_1^2 + \dots + d_nx_n^2$. Il caso reale era il metodo di Lagrange: completare il quadrato, una variabile alla volta.

In caratteristica 2 la polarizzazione non funziona. Su $\mathbb{F}_2$ la forma $Q(x) = x_1x_2$ non è $B(x, x)$ per nessuna $B$ simmetrica, perché $B(x, x) = a_{11}x_1^2 + a_{22}x_2^2$ quando $1 + 1 = 0$. Quindi in caratteristica 2 una forma quadratica contiene più informazioni della sua forma bilineare $B_Q$, e la teoria lì è diversa. D'ora in poi assumiamo $1 + 1 \neq 0$.

## La risposta dipende dal campo

Quando due forme diagonali sono equivalenti? Moltiplicare $x_k$ per un $c$ non nullo moltiplica $d_k$ per $c^2$. Quindi conta solo la classe di $d_k$ modulo i quadrati non nulli, e la risposta dipende da quali numeri sono quadrati in $F$.

- Su $\mathbb{C}$ ogni numero è un quadrato, e il rango è l'unico invariante, come ha mostrato la @sec:form-orthogonal-bases.
- Su $\mathbb{R}$ i quadrati sono i numeri maggiori o uguali a 0, e ogni $d_k$ può essere ridotto a $1$, $-1$ o $0$. La @sec:form-inertia conta i segni.
- Su $\mathbb{Q}$ ci sono molte classi. Per esempio $x^2 + y^2$ e $x^2 + 3y^2$ non sono equivalenti, perché i determinanti 1 e 3 differiscono per un fattore che non è il quadrato di una frazione. Ma $2x^2 + 2y^2$ è equivalente a $x^2 + y^2$, poiché $2x^2 + 2y^2 = (x + y)^2 + (x - y)^2$.
- Su $\mathbb{F}_p$ con $p$ dispari, metà dei numeri non nulli sono quadrati. Ogni numero è una somma di due quadrati (@exr:form-two-squares), e una forma non degenere è equivalente a $x_1^2 + \dots + x_{n-1}^2 + dx_n^2$, dove $d$ è 1 oppure un numero fisso che non è un quadrato [@serre1973]. Quindi ci sono due classi per ogni rango.

La @fig:form-finite-conic mostra una forma quadratica su un campo finito.

::: figure fig:form-finite-conic {fig=a2-form-finite-conic width=0.95}
I punti di $x^2 + y^2 = 1$ nel piano $\mathbb{F}_p^2$, per $p = 11$ (a sinistra) e $p = 13$ (a destra), come punti colorati nella griglia $p \times p$. Ogni «circonferenza» ha 12 punti: $p + 1$ quando $p$ dà resto 3 nella divisione per 4, e $p - 1$ quando dà resto 1. Nel secondo caso $-1 = 5^2$ è un quadrato, e le due rette isotrope $y = 5x$ e $y = -5x$ (in grigio) non incontrano la curva da nessuna parte. Sono le due direzioni che mancano alla curva.
:::

::: check chk:form-quadratic
Scrivi la matrice simmetrica di $Q(x) = 3x_1^2 - 4x_1x_2 + x_2x_3$ su $\mathbb{Q}$, e usa l'@eq:form-polarization per trovare $B(e_1, e_2)$.
:::
