---
title: Il prodotto vettoriale
source: content/A1-linear-algebra/01-vectors/06-cross-product.md
source_hash: "60281e73"
translator: agent
reviewed_by: ""
---

Nell'@ex:plane-three-points ci serviva un vettore ortogonale sia a $\mathbf{a} = (-3, 2, 0)$ sia a $\mathbf{b} = (-3, 0, 1)$, e abbiamo trovato $(2, 3, 6)$ risolvendo due equazioni. In $\mathbb{R}^3$ esiste una formula che dà subito un vettore di questo tipo. Risolvi per eliminazione $\mathbf{a} \cdot \mathbf{x} = 0$ e $\mathbf{b} \cdot \mathbf{x} = 0$ con $\mathbf{a}$ e $\mathbf{b}$ qualsiasi: una soluzione è il vettore della definizione seguente. Ogni componente usa le due componenti di $\mathbf{a}$ e $\mathbf{b}$ nelle altre due posizioni.

::: definition def:cross-product (Prodotto vettoriale)
Siano $\mathbf{u} = (u_1, u_2, u_3)$ e $\mathbf{v} = (v_1, v_2, v_3)$ vettori in $\mathbb{R}^3$. Il loro **prodotto vettoriale** è il vettore
$$ \mathbf{u} \times \mathbf{v} = (u_2 v_3 - u_3 v_2,\; u_3 v_1 - u_1 v_3,\; u_1 v_2 - u_2 v_1) . $$
:::

Ecco un modo per ricordare la formula. La componente 1 usa le posizioni 2 e 3, la componente 2 usa 3 e 1, e la componente 3 usa 1 e 2, nell'ordine ciclico $1 \to 2 \to 3 \to 1$. Per i vettori dell'inizio della sezione,
$$ (-3, 2, 0) \times (-3, 0, 1) = (2 \cdot 1 - 0 \cdot 0,\; 0 \cdot (-3) - (-3) \cdot 1,\; (-3) \cdot 0 - 2 \cdot (-3)) = (2, 3, 6) , $$
il vettore normale dell'@ex:plane-three-points. Per i vettori della base canonica, $\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{e}_3$, $\mathbf{e}_2 \times \mathbf{e}_3 = \mathbf{e}_1$ e $\mathbf{e}_3 \times \mathbf{e}_1 = \mathbf{e}_2$.

::: example ex:cross-area (Un prodotto vettoriale e un'area)
Per $\mathbf{u} = (2, 0, 0)$ e $\mathbf{v} = (1, \tfrac32, 0)$, $\mathbf{u} \times \mathbf{v} = (0 - 0,\; 0 - 0,\; 3 - 0) = (0, 0, 3)$. Entrambi i vettori stanno nel piano $xy$, e il loro prodotto vettoriale è perpendicolare a quel piano. Il parallelogramma su $\mathbf{u}$ e $\mathbf{v}$ ha base 2 e altezza $\tfrac32$, quindi la sua area è 3, che è la lunghezza di $\mathbf{u} \times \mathbf{v}$. Lo mostra la @fig:cross-area.
:::

::: figure fig:cross-area {fig=a1-cross-area width=0.5}
Il prodotto vettoriale $\mathbf{u} \times \mathbf{v} = (0, 0, 3)$ di $\mathbf{u} = (2, 0, 0)$ e $\mathbf{v} = (1, \tfrac32, 0)$ è perpendicolare al parallelogramma su $\mathbf{u}$ e $\mathbf{v}$. La sua lunghezza 3 è l'area del parallelogramma.
:::

Il prodotto vettoriale è un prodotto di due vettori solo in $\mathbb{R}^3$. Il suo valore è un vettore, non un numero. Per $(1, 2, 3)$ e $(2, 4, 6)$ si ottiene $(12 - 12, 6 - 6, 4 - 4) = \mathbf{0}$: due vettori sulla stessa retta non formano un parallelogramma, e l'area è 0.

::: proposition prop:cross-rules (Regole del prodotto vettoriale)
Siano $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ vettori in $\mathbb{R}^3$ e sia $c$ un numero reale. Allora:

1. $\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$, e in particolare $\mathbf{u} \times \mathbf{u} = \mathbf{0}$;
2. $(\mathbf{u} + \mathbf{v}) \times \mathbf{w} = \mathbf{u} \times \mathbf{w} + \mathbf{v} \times \mathbf{w}$;
3. $(c\mathbf{u}) \times \mathbf{v} = c(\mathbf{u} \times \mathbf{v})$.
:::

::: proof
Per la regola 1, scambia $\mathbf{u}$ e $\mathbf{v}$ nella definizione: la componente 1 diventa $v_2 u_3 - v_3 u_2 = -(u_2 v_3 - u_3 v_2)$, e le altre due componenti cambiano segno nello stesso modo. Con $\mathbf{v} = \mathbf{u}$ si ottiene $\mathbf{u} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{u})$, quindi $\mathbf{u} \times \mathbf{u} = \mathbf{0}$. Le regole 2 e 3 valgono perché ogni componente di $\mathbf{u} \times \mathbf{v}$ è una somma di prodotti $\pm u_i v_j$, e un'espressione di questo tipo è lineare in $\mathbf{u}$: per esempio $(u_2 + v_2) w_3 - (u_3 + v_3) w_2 = (u_2 w_3 - u_3 w_2) + (v_2 w_3 - v_3 w_2)$.
:::

## Ortogonalità e area

L'enunciato seguente è la ragione della formula. Dice che il prodotto vettoriale fa ciò che l'@ex:cross-area ha mostrato: è ortogonale a entrambi i fattori e la sua lunghezza è un'area.

::: proposition prop:cross-orthogonal (Il prodotto vettoriale è ortogonale e misura un'area)
Siano $\mathbf{u}$ e $\mathbf{v}$ vettori in $\mathbb{R}^3$. Allora:

1. $(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{u} = 0$ e $(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{v} = 0$;
2. $\lVert \mathbf{u} \times \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 - (\mathbf{u} \cdot \mathbf{v})^2$.

Se $\mathbf{u}$ e $\mathbf{v}$ sono diversi da $\mathbf{0}$ e $\theta$ è l'angolo tra i due, allora $\lVert \mathbf{u} \times \mathbf{v} \rVert = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \sin\theta$, che è l'area del parallelogramma su $\mathbf{u}$ e $\mathbf{v}$.
:::

::: proof
Per la parte 1, sviluppa:
$$ (\mathbf{u} \times \mathbf{v}) \cdot \mathbf{u} = (u_2 v_3 - u_3 v_2) u_1 + (u_3 v_1 - u_1 v_3) u_2 + (u_1 v_2 - u_2 v_1) u_3 . $$
I sei prodotti si annullano a coppie: $u_1 u_2 v_3$ con $-u_1 u_2 v_3$, e così via. Il prodotto con $\mathbf{v}$ è 0 per lo stesso conteggio, oppure per la regola 1 della @prop:cross-rules, poiché $(\mathbf{u} \times \mathbf{v}) \cdot \mathbf{v} = -(\mathbf{v} \times \mathbf{u}) \cdot \mathbf{v}$.

Per la parte 2, il primo membro è la somma dei quadrati $(u_i v_j - u_j v_i)^2$ sulle tre coppie $i < j$ di posizioni. Nel secondo membro svolgiamo i prodotti:
$$ \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 - (\mathbf{u} \cdot \mathbf{v})^2 = \sum_{i, j} u_i^2 v_j^2 - \sum_{i, j} u_i v_i u_j v_j . $$
I termini con $i = j$ si annullano. Ogni coppia $i < j$ lascia $u_i^2 v_j^2 + u_j^2 v_i^2 - 2 u_i v_i u_j v_j = (u_i v_j - u_j v_i)^2$, quindi i due membri sono uguali.

Per l'area, la @def:angle dà $\mathbf{u} \cdot \mathbf{v} = \lVert \mathbf{u} \rVert \, \lVert \mathbf{v} \rVert \cos\theta$, e la parte 2 diventa $\lVert \mathbf{u} \times \mathbf{v} \rVert^2 = \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 (1 - \cos^2\theta) = \lVert \mathbf{u} \rVert^2 \lVert \mathbf{v} \rVert^2 \sin^2\theta$. Poiché $0 \leq \theta \leq \pi$, si ha $\sin\theta \geq 0$, e possiamo estrarre le radici quadrate. Il parallelogramma ha base $\lVert \mathbf{u} \rVert$ e altezza $\lVert \mathbf{v} \rVert \sin\theta$, quindi questa è la sua area.
:::

La parte 2 è l'[identità di Lagrange]{.idx}. Insieme al @thm:cauchy-schwarz mostra che $\mathbf{u} \times \mathbf{v} = \mathbf{0}$ esattamente quando uno dei vettori è un multiplo dell'altro, come per $(1, 2, 3)$ e $(2, 4, 6)$.

::: lean prop:cross-orthogonal
:::

Due vettori hanno due versori ortogonali a tutti e due, e la formula ne sceglie una. La scelta segue la [regola della mano destra]{.idx}, che l'@rem:right-hand enuncia.

::: remark rem:right-hand (La regola della mano destra)
Punta le dita della mano destra lungo $\mathbf{u}$ e piegale verso $\mathbf{v}$. Se $\mathbf{u} \times \mathbf{v} \neq \mathbf{0}$, il pollice indica il verso di $\mathbf{u} \times \mathbf{v}$. Ciò vale per $\mathbf{e}_1 \times \mathbf{e}_2 = \mathbf{e}_3$ quando gli assi sono disegnati come in questo capitolo, e continua a valere mentre $\mathbf{u}$ e $\mathbf{v}$ si muovono, purché non finiscano mai sulla stessa retta. La forma esatta di questo enunciato richiede i determinanti, e il Capitolo 7 la dà.
:::

## Il prodotto misto

Tre vettori $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ in $\mathbb{R}^3$ sono gli spigoli di un parallelepipedo, una scatola che ha per facce dei parallelogrammi. Prendi come base il parallelogramma su $\mathbf{u}$ e $\mathbf{v}$. La sua area è $\lVert \mathbf{u} \times \mathbf{v} \rVert$, e l'altezza del parallelepipedo è la lunghezza dell'ombra di $\mathbf{w}$ sulla normale $\mathbf{u} \times \mathbf{v}$. Per la @sec:dot-length-angle quell'ombra ha lunghezza $|\mathbf{w} \cdot (\mathbf{u} \times \mathbf{v})| / \lVert \mathbf{u} \times \mathbf{v} \rVert$. Quindi il volume, base per altezza, è il numero $|\mathbf{w} \cdot (\mathbf{u} \times \mathbf{v})|$.

::: proposition prop:triple-product (Il prodotto misto)
Siano $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$ vettori in $\mathbb{R}^3$. Allora
$$ \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = u_1 v_2 w_3 + u_2 v_3 w_1 + u_3 v_1 w_2 - u_1 v_3 w_2 - u_2 v_1 w_3 - u_3 v_2 w_1 , $$
e $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = \mathbf{v} \cdot (\mathbf{w} \times \mathbf{u}) = \mathbf{w} \cdot (\mathbf{u} \times \mathbf{v})$.
:::

::: proof
Per definizione,
$$ \mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = u_1 (v_2 w_3 - v_3 w_2) + u_2 (v_3 w_1 - v_1 w_3) + u_3 (v_1 w_2 - v_2 w_1) , $$
che è la formula a sei termini. Rinomina i vettori nell'ordine ciclico $\mathbf{u} \to \mathbf{v} \to \mathbf{w} \to \mathbf{u}$: i tre termini con il segno più si scambiano tra loro, e così i tre termini con il segno meno. Quindi la formula, e con essa il numero, non cambia.
:::

Il numero $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$ è il **prodotto misto** di $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$. La formula a sei termini è il [[determinant>|determinante]] della matrice 3 per 3 con righe $\mathbf{u}$, $\mathbf{v}$, $\mathbf{w}$. Il Capitolo 7 definisce i determinanti di ogni dimensione e ritrova lì questo fatto.

::: example ex:triple-product (Un volume)
Prendi $\mathbf{u} = (2, 0, 0)$, $\mathbf{v} = (1, 3, 0)$ e $\mathbf{w} = (1, 1, 2)$, il parallelepipedo della @fig:triple-product. Allora $\mathbf{v} \times \mathbf{w} = (3 \cdot 2 - 0 \cdot 1,\; 0 \cdot 1 - 1 \cdot 2,\; 1 \cdot 1 - 3 \cdot 1) = (6, -2, -2)$ e $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w}) = 12$. Verifica con base per altezza: $\mathbf{u} \times \mathbf{v} = (0, 0, 6)$, quindi la base ha area 6, e l'altezza di $\mathbf{w}$ sul piano $xy$ è 2. Il volume è $6 \cdot 2 = 12$.
:::

::: figure fig:triple-product {fig=a1-triple-product width=0.45}
Il parallelepipedo su $\mathbf{u} = (2, 0, 0)$, $\mathbf{v} = (1, 3, 0)$ e $\mathbf{w} = (1, 1, 2)$. La base colorata ha area 6, e il segmento tratteggiato è l'altezza 2 di $\mathbf{w}$ sulla base. Il volume $6 \cdot 2 = 12$ è il prodotto misto $\mathbf{u} \cdot (\mathbf{v} \times \mathbf{w})$. Gli spigoli punteggiati sono nascosti dietro il parallelepipedo.
:::

Il prodotto misto è 0 esattamente quando il parallelepipedo è piatto, cioè quando i tre vettori stanno in un piano per l'origine. Questo dà un criterio per la domanda della @sec:linear-combinations: tre vettori in $\mathbb{R}^3$ generano tutto $\mathbb{R}^3$ quando il loro prodotto misto non è 0. Per $\mathbf{w}_1 = (1, 0, 1)$, $\mathbf{w}_2 = (0, 1, 1)$ e $\mathbf{w}_3 = (1, 1, 2)$, il prodotto misto è $1 \cdot (2 - 1) + 0 + 1 \cdot (0 - 1) = 0$, e nell'@ex:three-vectors abbiamo trovato che generano solo un piano. Il Capitolo 7 dimostra questo criterio per un numero qualsiasi di vettori.

::: pitfall
Il prodotto vettoriale non è associativo. $(\mathbf{e}_1 \times \mathbf{e}_1) \times \mathbf{e}_2 = \mathbf{0} \times \mathbf{e}_2 = \mathbf{0}$, ma $\mathbf{e}_1 \times (\mathbf{e}_1 \times \mathbf{e}_2) = \mathbf{e}_1 \times \mathbf{e}_3 = -\mathbf{e}_2$. Scrivi sempre le parentesi.
:::

::: pitfall
L'ordine conta: $\mathbf{v} \times \mathbf{u} = -(\mathbf{u} \times \mathbf{v})$. Un errore di segno nel prodotto vettoriale dà il vettore normale con il verso opposto, contro la regola della mano destra, ma sempre sulla stessa retta.
:::

::: check chk:cross-product
1. Calcola $(1, 0, 0) \times (0, 0, 1)$ e verifica con la regola della mano destra.
2. Trova l'area del triangolo con vertici $(0, 0, 0)$, $(1, 2, 0)$ e $(3, 1, 0)$.
3. I vettori $(1, 1, 0)$, $(0, 1, 1)$ e $(1, 0, -1)$ stanno in un piano per l'origine?
:::
