---
title: Coordinate
source: content/A1-linear-algebra/05-dimension/05-coordinate-vectors.md
source_hash: "e0925bcc"
translator: agent
reviewed_by: ""
---

Una base assegna a ogni vettore un nome fatto di numeri. Per la @prop:unique-combination ogni vettore $\mathbf{x}$ è un'unica combinazione dei vettori della base, quindi i coefficienti di quella combinazione identificano $\mathbf{x}$. Con questi coefficienti un calcolo in uno spazio di dimensione $n$ diventa un calcolo in $\mathbb{R}^n$, o in $\mathbb{F}^n$ su un campo $\mathbb{F}$.

::: definition def:coordinates (Vettore delle coordinate)
Sia $\mathcal{B} = (\mathbf{v}_1, \dots, \mathbf{v}_n)$ una base di $V$ e sia $\mathbf{x} = c_1\mathbf{v}_1 + \dots + c_n\mathbf{v}_n$. Il **vettore delle coordinate** di $\mathbf{x}$ nella base $\mathcal{B}$ è
$$ [\mathbf{x}]_{\mathcal{B}} = (c_1, \dots, c_n) . $$
I numeri $c_i$ sono le coordinate di $\mathbf{x}$ in $\mathcal{B}$.
:::

Le coordinate dipendono dall'ordine della base: se scambiamo $\mathbf{v}_1$ e $\mathbf{v}_2$, allora $c_1$ e $c_2$ si scambiano di posto. Nella base canonica di $\mathbb{R}^n$ le coordinate di $\mathbf{x}$ sono le sue componenti, $[\mathbf{x}]_{\mathcal{E}} = \mathbf{x}$, dove $\mathcal{E} = (\mathbf{e}_1, \dots, \mathbf{e}_n)$. In $\mathcal{P}_n$ con la base $1, x, \dots, x^n$, le coordinate di un polinomio sono i suoi coefficienti.

## Coordinate nel piano

Prendiamo la base $\mathbf{b}_1 = (2, 1)$, $\mathbf{b}_2 = (1, 2)$ di $\mathbb{R}^2$ e il vettore $\mathbf{x} = (4, 5)$. Allora $\mathbf{x} = \mathbf{b}_1 + 2\mathbf{b}_2$, quindi $[\mathbf{x}]_{\mathcal{B}} = (1, 2)$. La @fig:basis-grid disegna le rette su cui $c_1$ è un intero e le rette su cui $c_2$ è un intero. Formano una griglia di parallelogrammi, e le coordinate di $\mathbf{x}$ contano i passi lungo la griglia da $\mathbf{0}$ a $\mathbf{x}$.

::: figure fig:basis-grid {fig=a1-basis-grid width=0.9}
La griglia della base $\mathbf{b}_1 = (2, 1)$, $\mathbf{b}_2 = (1, 2)$, sopra la griglia della base canonica. (a) Il vettore $\mathbf{x} = (4, 5)$ è un passo lungo $\mathbf{b}_1$ e due passi lungo $\mathbf{b}_2$, quindi $[\mathbf{x}]_{\mathcal{B}} = (1, 2)$. (b) Nella base canonica lo stesso vettore ha coordinate $(4, 5)$.
:::

Per trovare le coordinate di un vettore di $\mathbb{R}^n$ risolviamo un sistema lineare. Sia $B$ la matrice $n \times n$ con colonne $\mathbf{b}_1, \dots, \mathbf{b}_n$. Allora $c_1\mathbf{b}_1 + \dots + c_n\mathbf{b}_n = B\mathbf{c}$, quindi le coordinate sono la soluzione di $B\mathbf{c} = \mathbf{x}$. Le colonne di $B$ sono indipendenti, quindi $B$ è invertibile per il @thm:invertible-elementary, e
$$ [\mathbf{x}]_{\mathcal{B}} = B^{-1}\mathbf{x} , \qquad \mathbf{x} = B\,[\mathbf{x}]_{\mathcal{B}} . $$ {#eq:coordinates-inverse}
Per la base della figura,
$$ B^{-1}\mathbf{x} = \frac{1}{3}\begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix}\begin{bmatrix} 4 \\ 5 \end{bmatrix} = \frac{1}{3}\begin{bmatrix} 3 \\ 6 \end{bmatrix} = \begin{bmatrix} 1 \\ 2 \end{bmatrix} . $$
In pratica risolviamo $B\mathbf{c} = \mathbf{x}$ per eliminazione e non calcoliamo $B^{-1}$. Per due basi $\mathcal{B}$ e $\mathcal{C}$ di $\mathbb{R}^n$, con matrici $B$ e $C$, l'@eq:coordinates-inverse dà $C[\mathbf{x}]_{\mathcal{C}} = B[\mathbf{x}]_{\mathcal{B}}$, quindi $[\mathbf{x}]_{\mathcal{C}} = C^{-1}B\,[\mathbf{x}]_{\mathcal{B}}$. Il Capitolo 6 studia questo cambio di base.

## Le coordinate sono lineari

Le coordinate di una somma sono le somme delle coordinate. È il fatto che ci permette di calcolare in $\mathbb{F}^n$ al posto di $V$.

::: proposition prop:coordinates-linear (Le coordinate rispettano le operazioni)
Sia $\mathcal{B}$ una base di $V$. Per tutti i vettori $\mathbf{x}$, $\mathbf{y}$ di $V$ e per ogni scalare $c$,
$$ [\mathbf{x} + \mathbf{y}]_{\mathcal{B}} = [\mathbf{x}]_{\mathcal{B}} + [\mathbf{y}]_{\mathcal{B}} , \qquad [c\mathbf{x}]_{\mathcal{B}} = c\,[\mathbf{x}]_{\mathcal{B}} . $$
Ogni lista $(c_1, \dots, c_n)$ in $\mathbb{F}^n$ è il vettore delle coordinate di un solo vettore di $V$.
:::

::: proof
Sia $\mathbf{x} = \sum a_i\mathbf{v}_i$ e $\mathbf{y} = \sum b_i\mathbf{v}_i$. Allora $\mathbf{x} + \mathbf{y} = \sum (a_i + b_i)\mathbf{v}_i$ e $c\mathbf{x} = \sum (ca_i)\mathbf{v}_i$ per le regole di uno spazio vettoriale. Per la @prop:unique-combination queste sono le combinazioni che danno le coordinate, quindi le coordinate di $\mathbf{x} + \mathbf{y}$ sono $a_i + b_i$ e quelle di $c\mathbf{x}$ sono $ca_i$. La lista $(c_1, \dots, c_n)$ è il vettore delle coordinate di $\sum c_i\mathbf{v}_i$, e di nessun altro vettore, sempre per la @prop:unique-combination.
:::

Quindi $\mathbf{x} \mapsto [\mathbf{x}]_{\mathcal{B}}$ è una corrispondenza biunivoca tra $V$ e $\mathbb{F}^n$ che rispetta somme e multipli. Una combinazione in $V$ va nella stessa combinazione dei vettori delle coordinate, e $\mathbf{0}$ va in $\mathbf{0}$. Quindi i vettori di $V$ sono indipendenti esattamente quando lo sono i loro vettori delle coordinate, e un vettore sta nel sottospazio generato da altri esattamente quando il suo vettore delle coordinate sta nel sottospazio generato dai loro. Ogni domanda di questo capitolo su uno spazio di dimensione $n$ diventa una domanda su $\mathbb{F}^n$, e l'eliminazione dà la risposta. Il Capitolo 6 chiama questa corrispondenza un isomorfismo.

::: example ex:polynomials-by-coordinates (Polinomi per eliminazione)
I polinomi $p_1 = 1 + 2x + x^2$, $p_2 = 2 + 5x + 3x^2$ e $p_3 = x + x^2$ formano una base di $\mathcal{P}_2$? Nella base $1, x, x^2$ i vettori delle coordinate sono $(1, 2, 1)$, $(2, 5, 3)$ e $(0, 1, 1)$. Li mettiamo come colonne di una matrice e riduciamo:
$$ \begin{bmatrix} 1 & 2 & 0 \\ 2 & 5 & 1 \\ 1 & 3 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 2 & 0 \\ 0 & 1 & 1 \\ 0 & 1 & 1 \end{bmatrix} \longrightarrow \begin{bmatrix} 1 & 0 & -2 \\ 0 & 1 & 1 \\ 0 & 0 & 0 \end{bmatrix} . $$
Il rango è 2, quindi i tre polinomi sono dipendenti e non formano una base. La terza colonna della forma ridotta dà la dipendenza $p_3 = -2p_1 + p_2$, e infatti $-2 - 4x - 2x^2 + 2 + 5x + 3x^2 = x + x^2$.
:::

## Una seconda base di polinomi

I monomi non sono sempre la base migliore di $\mathcal{P}_2$. Prendiamo tre punti $0$, $1$, $2$ e i polinomi
$$ L_0 = \tfrac{1}{2}(x - 1)(x - 2), \qquad L_1 = -x(x - 2), \qquad L_2 = \tfrac{1}{2}x(x - 1) . $$
Ogni $L_j$ vale 1 nel punto $j$ e vale 0 negli altri due punti, come mostra la @fig:polynomial-basis. Sono indipendenti: se $a L_0 + b L_1 + c L_2 = 0$, allora i valori nei punti $0$, $1$, $2$ danno $a = 0$, $b = 0$, $c = 0$. Quindi per il @cor:n-vectors-basis formano una base di $\mathcal{P}_2$, la base di Lagrange per questi punti.

::: figure fig:polynomial-basis {fig=a1-polynomial-basis width=0.95}
Due basi di $\mathcal{P}_2$. (a) I monomi $1$, $x$, $x^2$. (b) La base di Lagrange $L_0$, $L_1$, $L_2$ per i punti $0$, $1$, $2$: ogni $L_j$ vale 1 nel punto $j$ e 0 negli altri due punti.
:::

Nella base di Lagrange le coordinate sono valori. Per $p$ in $\mathcal{P}_2$, il polinomio $p(0)L_0 + p(1)L_1 + p(2)L_2$ ha gli stessi valori di $p$ nei tre punti. La differenza dei due ha grado al massimo 2 e tre radici, quindi è il polinomio nullo. Perciò
$$ [p]_{\mathcal{L}} = \bigl( p(0), p(1), p(2) \bigr) . $$
Per $p = 1 + x + x^2$ le coordinate monomiali sono $(1, 1, 1)$ e quelle di Lagrange sono $(1, 3, 7)$. Una domanda sui valori, come «trova il polinomio di grado al massimo 2 per tre punti assegnati», trova subito la risposta nella base di Lagrange. Una domanda sui coefficienti trova la risposta nella base dei monomi. L'@exr:interpolation del Capitolo 2 ha trovato una parabola di questo tipo con un sistema lineare. La base di Lagrange dà la risposta senza risolvere alcun sistema.

La libreria Lean di questo libro definisce $[\mathbf{x}]_{\mathcal{B}}$ per una base `b` di Mathlib tramite `b.repr`, l'applicazione che Mathlib associa a ogni base. Dimostra che le coordinate ricostruiscono $\mathbf{x}$, che sono gli unici coefficienti che lo fanno, e la @prop:coordinates-linear.

::: lean def:coordinates
:::

::: check chk:coordinates
1. Trova le coordinate di $(3, 3)$ nella base $(2, 1)$, $(1, 2)$ di $\mathbb{R}^2$.
2. Trova le coordinate di $x^2$ nella base $1$, $1 + x$, $(1 + x)^2$ di $\mathcal{P}_2$.
3. Quali sono le coordinate di $L_1$ nella base dei monomi?
:::
