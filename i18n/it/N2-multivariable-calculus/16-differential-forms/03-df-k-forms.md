---
title: Forme di grado superiore
source: content/N2-multivariable-calculus/16-differential-forms/03-df-k-forms.md
source_hash: "620c310e"
translator: agent
reviewed_by: ""
---

Una 1-forma misura un vettore. Una forma di grado 2 misura una coppia di vettori $\mathbf{u}$, $\mathbf{v}$, oppure il piccolo parallelogramma che generano. Nel piano la misura naturale è l'area con segno di A1:
$$ (dx \wedge dy)(\mathbf{u}, \mathbf{v}) = \det \begin{pmatrix} u_1 & v_1 \\ u_2 & v_2 \end{pmatrix} = u_1 v_2 - u_2 v_1 . $$ {#eq:df-dx-dy}
Per il @thm:det-volume il suo valore assoluto è l'area del parallelogramma. Il segno è $+$ quando la rotazione da $\mathbf{u}$ a $\mathbf{v}$ è antioraria, e $-$ quando è oraria (@fig:df-wedge-area). Quindi $(dx \wedge dy)(\mathbf{v}, \mathbf{u}) = -(dx \wedge dy)(\mathbf{u}, \mathbf{v})$, e $(dx \wedge dy)(\mathbf{u}, \mathbf{u}) = 0$.

::: figure fig:df-wedge-area {fig=n2-wedge-area width=0.85}
(a) I vettori $\mathbf{u} = (2, 0.5)$ e $\mathbf{v} = (0.7, 1.5)$ generano un parallelogramma di area $2.65$. La rotazione da $\mathbf{u}$ a $\mathbf{v}$ è antioraria, e $(dx \wedge dy)(\mathbf{u}, \mathbf{v}) = 2.65$. (b) Nell'altro ordine la rotazione è oraria, e $(dx \wedge dy)(\mathbf{v}, \mathbf{u}) = -2.65$.
:::

## Forme di grado k

Per un elenco $I = (i_1, \dots, i_k)$ di indici con $1 \le i_1 < i_2 < \dots < i_k \le n$ e vettori $\mathbf{v}_1, \dots, \mathbf{v}_k$ in $\mathbb{R}^n$, sia
$$ dx_I(\mathbf{v}_1, \dots, \mathbf{v}_k) = \det \begin{pmatrix} (\mathbf{v}_1)_{i_1} & \cdots & (\mathbf{v}_k)_{i_1} \\ \vdots & & \vdots \\ (\mathbf{v}_1)_{i_k} & \cdots & (\mathbf{v}_k)_{i_k} \end{pmatrix} . $$ {#eq:df-dx-list}
La matrice contiene le righe $i_1, \dots, i_k$ della matrice $n \times k$ con colonne $\mathbf{v}_1, \dots, \mathbf{v}_k$. Quindi $dx_I$ misura il volume con segno dell'ombra del parallelepipedo su $\mathbf{v}_1, \dots, \mathbf{v}_k$ nello spazio delle coordinate $x_{i_1}, \dots, x_{i_k}$.

::: definition def:k-form (Forma differenziale di grado k)
Sia $k \ge 1$. Una **forma differenziale** di grado $k$, o una $k$-forma, su $U$ è un'espressione
$$ \omega = \sum_{I} a_I \, dx_I , $$
dove la somma è estesa agli elenchi crescenti $I$ di lunghezza $k$ e i coefficienti $a_I$ sono funzioni su $U$. In un punto $\mathbf{x}$ prende $k$ vettori e restituisce il numero $\omega(\mathbf{x})(\mathbf{v}_1, \dots, \mathbf{v}_k) = \sum_I a_I(\mathbf{x}) \, dx_I(\mathbf{v}_1, \dots, \mathbf{v}_k)$. Una $0$-forma è una funzione su $U$.
:::

::: lean def:k-form
:::

Esistono $\binom{n}{k}$ elenchi crescenti di lunghezza $k$, quindi una $k$-forma su $\mathbb{R}^n$ ha $\binom{n}{k}$ coefficienti, e per $k > n$ l'unica $k$-forma è 0. Per le regole del determinante (@def:determinant), $\omega(\mathbf{x})$ è lineare in ogni vettore, cambia segno quando due vettori si scambiano di posto, ed è 0 quando due vettori sono uguali. La forma $dx_1 \wedge \dots \wedge dx_n$ di grado $n$ dà il determinante degli $n$ vettori, il volume con segno del loro parallelepipedo.

## Il prodotto esterno

Il simbolo $\wedge$ in $dx \wedge dy$ è un prodotto tra forme. Per indici $j_1, \dots, j_k$ in qualsiasi ordine, sia $dx_{j_1} \wedge \dots \wedge dx_{j_k}$ dato dall'@eq:df-dx-list con le righe $j_1, \dots, j_k$ in quest'ordine. Se due indici sono uguali, la matrice ha due righe uguali e la forma è 0. Altrimenti ordiniamo le righe in senso crescente; ogni scambio di due righe cambia il segno. Quindi $dx_{j_1} \wedge \dots \wedge dx_{j_k} = \pm dx_I$, dove $I$ è l'elenco ordinato.

::: definition def:wedge-product (Prodotto esterno) {lean="none: Mathlib has the wedge product only for alternating maps without a topology, not for continuous alternating maps"}
Sia $\alpha = \sum_I a_I \, dx_I$ una $k$-forma e $\beta = \sum_J b_J \, dx_J$ una $l$-forma su $U$. Il loro **prodotto esterno** è la $(k + l)$-forma
$$ \alpha \wedge \beta = \sum_{I} \sum_{J} a_I b_J \; dx_{i_1} \wedge \dots \wedge dx_{i_k} \wedge dx_{j_1} \wedge \dots \wedge dx_{j_l} . $$ {#eq:df-wedge}
Per una funzione $f$, $f \wedge \beta = f \beta$.
:::

::: proposition prop:df-wedge-rules (Regole del prodotto esterno) {lean="none: the statement uses the wedge product of forms, which this library has not defined yet"}
Sia $\alpha$ una $k$-forma, $\beta$ una $l$-forma e $\gamma$ una $m$-forma su $U$.

1. Il prodotto è lineare in ogni fattore, e $(\alpha \wedge \beta) \wedge \gamma = \alpha \wedge (\beta \wedge \gamma)$.
2. $\beta \wedge \alpha = (-1)^{kl} \, \alpha \wedge \beta$. In particolare $\beta \wedge \alpha = -\alpha \wedge \beta$ e $\alpha \wedge \alpha = 0$ per le 1-forme.
3. Per 1-forme $\alpha_1, \dots, \alpha_k$ e vettori $\mathbf{v}_1, \dots, \mathbf{v}_k$ in un punto, $(\alpha_1 \wedge \dots \wedge \alpha_k)(\mathbf{v}_1, \dots, \mathbf{v}_k) = \det \big( \alpha_l(\mathbf{v}_m) \big)_{l, m = 1}^{k}$.
:::

::: proof
1. La linearità segue dall'@eq:df-wedge. Entrambi i membri della proprietà associativa sono somme di termini $a_I b_J c_K$ moltiplicati per il prodotto dei tre elenchi di $dx$ in una riga.
2. Per linearità basta prendere $\alpha = dx_I$ e $\beta = dx_J$. Per portare gli $l$ fattori di $dx_J$ davanti ai $k$ fattori di $dx_I$, facciamo passare ciascuno di questi oltre $k$ fattori. Sono $kl$ scambi di elementi contigui, e ciascuno cambia il segno. Per $k = l = 1$ si ottiene $\alpha \wedge \alpha = -\alpha \wedge \alpha$, quindi $\alpha \wedge \alpha = 0$.
3. Entrambi i membri sono lineari in ogni $\alpha_l$: a sinistra per il punto 1, a destra perché il determinante è lineare in ogni riga. Ciascun $\alpha_l$ è una somma di multipli di $dx_1, \dots, dx_n$. Quindi basta prendere $\alpha_l = dx_{j_l}$, e allora $\alpha_l(\mathbf{v}_m) = (\mathbf{v}_m)_{j_l}$ ed entrambi i membri sono il determinante nell'@eq:df-dx-list con le righe $j_1, \dots, j_k$.
:::

## Forme nello spazio

In $\mathbb{R}^3$ scriviamo le 2-forme nell'ordine ciclico $dy \wedge dz$, $dz \wedge dx$, $dx \wedge dy$. Per il campo $\mathbf{F} = (P, Q, R)$ e i vettori $\mathbf{u}$, $\mathbf{v}$, l'@eq:df-dx-list dà
$$ \big( P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy \big)(\mathbf{u}, \mathbf{v}) = \mathbf{F} \cdot (\mathbf{u} \times \mathbf{v}) , $$ {#eq:df-two-form-flux}
perché i tre determinanti $2 \times 2$ sono le coordinate del prodotto vettoriale. Quindi questa 2-forma, la forma di flusso di $\mathbf{F}$, misura il flusso di $\mathbf{F}$ attraverso il piccolo parallelogramma su $\mathbf{u}$ e $\mathbf{v}$. Allo stesso modo $f \, dx \wedge dy \wedge dz$ dà $f \det(\mathbf{u}, \mathbf{v}, \mathbf{w})$, cioè $f$ volte un volume con segno. Nello spazio, le funzioni corrispondono alle 0-forme e alle 3-forme, e i campi vettoriali corrispondono alle 1-forme e alle 2-forme.

::: example ex:df-wedge-3d (Prodotti esterni nello spazio)
Sia $\alpha = a_1 \, dx + a_2 \, dy + a_3 \, dz$ e $\beta = b_1 \, dx + b_2 \, dy + b_3 \, dz$ con coefficienti costanti. Sviluppiamo con la @prop:df-wedge-rules: i termini $dx \wedge dx$, $dy \wedge dy$ e $dz \wedge dz$ sono 0, e $dy \wedge dx = -dx \wedge dy$. Quindi
$$ \alpha \wedge \beta = (a_2 b_3 - a_3 b_2) \, dy \wedge dz + (a_3 b_1 - a_1 b_3) \, dz \wedge dx + (a_1 b_2 - a_2 b_1) \, dx \wedge dy . $$
I coefficienti sono le coordinate di $\mathbf{a} \times \mathbf{b}$. Un altro fattore $\gamma = c_1 \, dx + c_2 \, dy + c_3 \, dz$ dà $\alpha \wedge \beta \wedge \gamma = (\mathbf{a} \times \mathbf{b}) \cdot \mathbf{c} \; dx \wedge dy \wedge dz = \det(\mathbf{a}, \mathbf{b}, \mathbf{c}) \, dx \wedge dy \wedge dz$.
:::

::: check chk:df-k-forms
1. Calcola $(dx \wedge dz)(\mathbf{u}, \mathbf{v})$ per $\mathbf{u} = (1, 2, 3)$ e $\mathbf{v} = (0, 1, -1)$.
2. Scrivi $(dx + 2 \, dy) \wedge (3 \, dx - dy)$ come multiplo di $dx \wedge dy$.
3. Quanti coefficienti ha una 3-forma su $\mathbb{R}^5$?
:::
