---
title: La derivata esterna
source: content/N2-multivariable-calculus/16-differential-forms/04-df-exterior-derivative.md
source_hash: "bcc2db55"
translator: agent
reviewed_by: ""
---

Il differenziale $df$ dell'@eq:df-differential trasforma una funzione in una 1-forma. La derivata esterna estende $d$ alle forme di ogni grado, e alza il grado di 1.

::: definition def:exterior-derivative (Derivata esterna)
Sia $\omega = \sum_I a_I \, dx_I$ una $k$-forma di classe $C^1$ su $U$. La sua **derivata esterna** è la $(k + 1)$-forma
$$ d\omega = \sum_I da_I \wedge dx_I = \sum_I \sum_{j=1}^{n} \frac{\partial a_I}{\partial x_j} \, dx_j \wedge dx_I . $$ {#eq:df-d}
Per $k = 0$ è il differenziale $df$.
:::

::: lean def:exterior-derivative
:::

Quindi deriviamo i coefficienti e lasciamo ogni $dx_I$ così com'è. La regola vale anche quando i fattori di $dx_I$ non sono in ordine crescente, perché ordinarli cambia $dx_I$ e $d(a_I \, dx_I)$ con lo stesso segno. Per mantenere brevi gli enunciati, d'ora in poi le forme e le applicazioni di questo capitolo sono lisce, di classe $C^\infty$, quando non indichiamo una classe.

## Gradiente, rotore e divergenza

In $\mathbb{R}^3$ sia $f$ una funzione e $\mathbf{F} = (P, Q, R)$ un campo. Per una 1-forma, l'@eq:df-d dà
$$ d(P \, dx + Q \, dy + R \, dz) = (P_y \, dy + P_z \, dz) \wedge dx + (Q_x \, dx + Q_z \, dz) \wedge dy + (R_x \, dx + R_y \, dy) \wedge dz , $$
poiché i termini $P_x \, dx \wedge dx$, $Q_y \, dy \wedge dy$ e $R_z \, dz \wedge dz$ sono nulli. Raggruppiamo i termini usando la @prop:df-wedge-rules. Con la 2-forma di $\mathbf{F} \cdot (\mathbf{u} \times \mathbf{v})$ dell'@eq:df-two-form-flux, si ottengono tre formule:
$$ \begin{aligned} df &= f_x \, dx + f_y \, dy + f_z \, dz , \\ d(P \, dx + Q \, dy + R \, dz) &= (R_y - Q_z) \, dy \wedge dz + (P_z - R_x) \, dz \wedge dx + (Q_x - P_y) \, dx \wedge dy , \\ d(P \, dy \wedge dz + Q \, dz \wedge dx + R \, dx \wedge dy) &= (P_x + Q_y + R_z) \, dx \wedge dy \wedge dz . \end{aligned} $$ {#eq:df-grad-curl-div}
Nell'ultima riga, $dy \wedge dz \wedge dx$ e $dz \wedge dx \wedge dy$ sono uguali a $dx \wedge dy \wedge dz$, poiché uno spostamento ciclico di tre fattori corrisponde a due scambi. Dunque la derivata esterna di una funzione è la forma di lavoro del suo gradiente. La derivata esterna della forma di lavoro di $\mathbf{F}$ è la forma di flusso di $\operatorname{curl} \mathbf{F}$. La derivata esterna della forma di flusso di $\mathbf{F}$ è $\operatorname{div} \mathbf{F} \, dx \wedge dy \wedge dz$. La @fig:df-forms-table mostra il dizionario. Nel piano, $d(P \, dx + Q \, dy) = (Q_x - P_y) \, dx \wedge dy$ è il rotore scalare della @def:scalar-curl.

::: figure fig:df-forms-table {fig=n2-forms-table width=1.0}
Le forme di ogni grado su $\mathbb{R}^3$, riga superiore, e le funzioni e i campi corrispondenti, riga inferiore. La derivata esterna $d$ nella riga superiore diventa il gradiente, il rotore e la divergenza nella riga inferiore. Una 1-forma corrisponde al campo dei suoi coefficienti tramite la forma di lavoro, e una 2-forma corrisponde al suo campo tramite la forma di flusso.
:::

## Due regole

::: proposition prop:df-d-product (Regola del prodotto) {lean="none: the statement uses the wedge product of forms, which this library has not defined yet"}
Sia $\alpha$ una $k$-forma e $\beta$ una $l$-forma di classe $C^1$ su $U$. Allora
$$ d(\alpha \wedge \beta) = d\alpha \wedge \beta + (-1)^k \, \alpha \wedge d\beta . $$ {#eq:df-d-product}
:::

::: proof
Entrambi i membri sono lineari in $\alpha$ e in $\beta$, quindi prendiamo $\alpha = f \, dx_I$ e $\beta = g \, dx_J$. Allora $\alpha \wedge \beta = fg \, dx_I \wedge dx_J$, e $d(fg) = g \, df + f \, dg$ dà
$$ d(\alpha \wedge \beta) = g \, df \wedge dx_I \wedge dx_J + f \, dg \wedge dx_I \wedge dx_J . $$
Il primo termine è $(df \wedge dx_I) \wedge (g \, dx_J) = d\alpha \wedge \beta$. Nel secondo termine spostiamo la 1-forma $dg$ oltre i $k$ fattori di $dx_I$; per la @prop:df-wedge-rules questo dà il segno $(-1)^k$, e il termine diventa $(-1)^k (f \, dx_I) \wedge (dg \wedge dx_J) = (-1)^k \alpha \wedge d\beta$.
:::

::: theorem thm:d-squared-zero ($d \circ d = 0$)
Sia $\omega$ una $k$-forma di classe $C^2$ su $U$. Allora $d(d\omega) = 0$.
:::

::: proof
Per linearità prendiamo $\omega = f \, dx_I$. Scriviamo $f_j = \partial f / \partial x_j$ e $f_{jl} = \partial f_j / \partial x_l$. Allora $d\omega = \sum_j f_j \, dx_j \wedge dx_I$ e
$$ d(d\omega) = \sum_{j=1}^{n} \sum_{l=1}^{n} f_{jl} \, dx_l \wedge dx_j \wedge dx_I . $$
I termini con $l = j$ sono nulli, perché $dx_j \wedge dx_j = 0$. Per $l \ne j$ i termini di $(j, l)$ e $(l, j)$ si annullano a vicenda: $f_{jl} = f_{lj}$ per il teorema di Schwarz (@thm:schwarz), e $dx_j \wedge dx_l = -dx_l \wedge dx_j$.
:::

::: lean thm:d-squared-zero
:::

Con l'@eq:df-grad-curl-div, il teorema su una funzione in $\mathbb{R}^3$ dice $\operatorname{curl} \nabla f = \mathbf{0}$, mentre su una 1-forma dice $\operatorname{div} \operatorname{curl} \mathbf{F} = 0$. Sono la @prop:curl-grad-zero e la @prop:div-curl-zero, due casi di un unico teorema con un'unica dimostrazione.

## Forme chiuse ed esatte

::: definition def:closed-form (Forma chiusa)
Una $k$-forma $\omega$ su $U$ è una **forma chiusa** se $d\omega = 0$.
:::

::: lean def:closed-form
:::

::: definition def:exact-form (Forma esatta)
Sia $k \ge 1$. Una $k$-forma $\omega$ su $U$ è una **forma esatta** se esiste una $(k - 1)$-forma $\eta$ su $U$ tale che $d\eta = \omega$.
:::

::: lean def:exact-form
:::

Per il @thm:d-squared-zero ogni forma esatta è chiusa: se $\omega = d\eta$, allora $d\omega = d(d\eta) = 0$. Per una 1-forma $\omega = \sum_i a_i \, dx_i$, l'@eq:df-d dà
$$ d\omega = \sum_{i < j} \Big( \frac{\partial a_j}{\partial x_i} - \frac{\partial a_i}{\partial x_j} \Big) \, dx_i \wedge dx_j . $$
Quindi $\omega$ è chiusa esattamente quando il suo campo $(a_1, \dots, a_n)$ è un campo chiuso (@def:closed-field), e $\omega$ è esatta esattamente quando il campo è conservativo (@def:conservative-field). Nello spazio, la forma di flusso di $\mathbf{F}$ è chiusa quando $\operatorname{div} \mathbf{F} = 0$, ed è esatta quando $\mathbf{F}$ ammette un potenziale vettoriale. La domanda del Capitolo 12, cioè quando un campo chiuso è conservativo, diventa: quando una forma chiusa è esatta? La @sec:df-poincare risponde a questa domanda.

::: check chk:df-d
1. Calcola $d(xy \, dz + z \, dx)$ su $\mathbb{R}^3$.
2. Calcola $d(x \, dy \wedge dz + y \, dz \wedge dx + z \, dx \wedge dy)$.
3. La forma $\omega = yz \, dx + xz \, dy + xy \, dz$ è chiusa? È esatta?
:::
