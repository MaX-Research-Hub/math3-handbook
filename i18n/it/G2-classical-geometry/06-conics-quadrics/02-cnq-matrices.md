---
title: Le coniche come equazioni di secondo grado
source: content/G2-classical-geometry/06-conics-quadrics/02-cnq-matrices.md
source_hash: "890ac6fd"
translator: agent
reviewed_by: ""
---

Ogni conica della @sec:cnq-conics è l'insieme degli zeri di un polinomio di grado $2$, per esempio $x^2/a^2 + y^2/b^2 - 1$. Ora partiamo dal polinomio. Un polinomio reale di grado $2$ in $x = (x_1, x_2)$ ha la forma
$$ q(x) = a_{11} x_1^2 + 2 a_{12} x_1 x_2 + a_{22} x_2^2 + 2 b_1 x_1 + 2 b_2 x_2 + c = x^{\mathsf T} A x + 2 b^{\mathsf T} x + c , $$
con la matrice simmetrica $A = (a_{ij}) \ne 0$, il vettore $b = (b_1, b_2)$ e il numero $c$. I fattori $2$ rendono più brevi le formule che seguono. La parte quadratica $x^{\mathsf T} A x$ è una [[quadratic-form|forma quadratica]] nel senso della @def:quadratic-form.

In questo capitolo una conica è un polinomio $q$ di questo tipo, a meno di un fattore non nullo: $q$ e $\lambda q$ danno la stessa conica. L'insieme $Z(q) = \{x \in \mathbb{R}^2 : q(x) = 0\}$ è l'insieme dei suoi punti. Due coniche possono avere lo stesso insieme di punti. I polinomi $x_1^2 + x_2^2 + 1$ e $x_1^2 + 1$ non hanno punti reali, ma sono coniche diverse. Su $\mathbb{C}$ i loro insiemi di punti sono diversi.

## La matrice di una conica

Aggiungi una terza coordinata $1$ al punto $x$, e scrivi $\hat x = (x_1, x_2, 1)$, come per le matrici affini della @sec:graphics.

::: definition def:cnq-conic-matrix (Matrice di una conica)
La **matrice della conica** $q(x) = x^{\mathsf T} A x + 2 b^{\mathsf T} x + c$ è la matrice simmetrica $3 \times 3$
$$ \hat A = \begin{pmatrix} A & b \\ b^{\mathsf T} & c \end{pmatrix} = \begin{pmatrix} a_{11} & a_{12} & b_1 \\ a_{12} & a_{22} & b_2 \\ b_1 & b_2 & c \end{pmatrix} . $$
:::

::: lean def:cnq-conic-matrix
:::

Sviluppando si verifica che $q(x) = \hat x^{\mathsf T} \hat A \hat x$. Quindi $q$ è la restrizione della forma quadratica di $\hat A$ su $\mathbb{R}^3$ al piano $x_3 = 1$. Il Capitolo 9 usa l'intera forma e ottiene le coniche proiettive della @def:pmap-projective-conic.

::: example ex:cnq-matrix (Una matrice)
La conica $q = x^2 - xy - 2y^2 + x + 4y - 2$ ha
$$ A = \begin{pmatrix} 1 & -1/2 \\ -1/2 & -2 \end{pmatrix} , \qquad \hat A = \begin{pmatrix} 1 & -1/2 & 1/2 \\ -1/2 & -2 & 2 \\ 1/2 & 2 & -2 \end{pmatrix} . $$
Qui $\det A = -9/4$ e $\det \hat A = 0$. Infatti $q = (x - 2y + 2)(x + y - 1)$, quindi $Z(q)$ è una coppia di rette che si intersecano in $(0, 1)$. Il vettore $(0, 1, 1)$ appartiene al nucleo di $\hat A$.
:::

## Cambiamenti di coordinate

Sia $x = M x' + t$ una trasformazione affine con matrice invertibile $M$. Nelle coordinate con l'$1$ aggiunto essa è $\hat x = \hat M \hat x'$ con
$$ \hat M = \begin{pmatrix} M & t \\ 0 & 1 \end{pmatrix} . $$
Quindi $q(M x' + t) = \hat x'^{\mathsf T} (\hat M^{\mathsf T} \hat A \hat M) \hat x'$. Nelle nuove coordinate la conica ha matrice
$$ \hat A' = \hat M^{\mathsf T} \hat A \hat M , \qquad \text{con la parte quadratica} \qquad A' = M^{\mathsf T} A M . $$ {#eq:cnq-change}
Le nuove matrici sono congruenti alle vecchie (@def:form-congruent). Per il teorema di inerzia di Sylvester (@thm:form-sylvester), $A'$ ha la segnatura di $A$, e $\hat A'$ ha la segnatura di $\hat A$. I determinanti cambiano di un fattore positivo: $\det \hat A' = (\det M)^2 \det \hat A$ e $\det A' = (\det M)^2 \det A$.

Una traslazione $x = x' + t$ trasforma la parte lineare in $A t + b$ e la costante in $q(t)$. Se $A$ è invertibile, il punto $t = -A^{-1} b$ elimina la parte lineare. È il centro della conica, e $q(t + x') = x'^{\mathsf T} A x' + q(t)$. Se $\det A = 0$, può non esserci un centro: la parabola $x_1^2 - x_2$ non ne ha.

## Coniche degeneri

::: definition def:cnq-degenerate (Conica degenere)
Una conica $q$ è una **conica degenere** se $q = \ell_1 \ell_2$ per due polinomi $\ell_1$, $\ell_2$ di grado $1$ a coefficienti complessi. Altrimenti $q$ è non degenere.
:::

::: lean def:cnq-degenerate
:::

Le coniche degeneri comprendono due rette incidenti $x^2 - y^2 = (x - y)(x + y)$, due rette parallele $x^2 - 1$ e la retta doppia $x^2$. Comprendono anche $x^2 + y^2 = (x + iy)(x - iy)$, con il solo punto reale $0$, e $x^2 + 1 = (x + i)(x - i)$, senza punti reali.

::: proposition prop:cnq-degenerate-det (Coniche degeneri e determinante) {lean="none: this library has not stated it yet"}
Una conica $q$ è degenere se e solo se $\det \hat A = 0$.
:::

::: proof
Sia $q = \ell_1 \ell_2$, con $\ell_k(x) = u_k^{\mathsf T} \hat x$ per vettori $u_k \in \mathbb{C}^3$. Allora
$$ q(x) = \hat x^{\mathsf T} u_1 u_2^{\mathsf T} \hat x = \hat x^{\mathsf T} \tfrac12 (u_1 u_2^{\mathsf T} + u_2 u_1^{\mathsf T}) \hat x . $$
Una matrice simmetrica che dà $q$ in questo modo è $\hat A$, poiché gli elementi di $\hat A$ sono i coefficienti di $q$. Quindi $\hat A = \frac12 (u_1 u_2^{\mathsf T} + u_2 u_1^{\mathsf T})$ ha rango al massimo $2$, e $\det \hat A = 0$.

Viceversa, sia $\hat A w = 0$ per un vettore reale $w \ne 0$. Se $w_3 \ne 0$, moltiplichiamo $w$ per un numero in modo che $w = (p, 1)$, e usiamo la traslazione $x = p + x'$. La sua matrice $\hat M$ ha ultima colonna $w$, quindi l'ultima colonna di $\hat A' = \hat M^{\mathsf T} \hat A \hat M$ è $\hat M^{\mathsf T} \hat A w = 0$. Quindi $q(p + x') = x'^{\mathsf T} A x'$, una forma quadratica $\alpha x_1'^2 + 2 \beta x_1' x_2' + \gamma x_2'^2$. Se $\alpha \ne 0$, essa è $\alpha (x_1' - r_1 x_2')(x_1' - r_2 x_2')$, dove $r_1$, $r_2$ sono le radici complesse di $\alpha r^2 + 2 \beta r + \gamma$. Se $\alpha = 0$, essa è $x_2' (2 \beta x_1' + \gamma x_2')$.

Se $w_3 = 0$, allora $w = (v, 0)$ con $v \ne 0$, $A v = 0$ e $b^{\mathsf T} v = 0$. Scegliamo una $M$ invertibile con seconda colonna $v$, e usiamo $x = M x'$. Ora la seconda riga e la seconda colonna di $\hat A'$ sono nulle, quindi $q$ non dipende da $x_2'$. È un polinomio $\alpha x_1'^2 + 2 \beta x_1' + \gamma$ in una variabile, con $\alpha \ne 0$ poiché $A' \ne 0$. Su $\mathbb{C}$ esso è $\alpha (x_1' - r_1)(x_1' - r_2)$. In entrambi i casi $q$ è un prodotto di due fattori di grado $1$, e il cambiamento di coordinate conserva questa proprietà.
:::

La dimostrazione mostra di più. Nel primo caso $Z(q)$ è formato da due rette reali per $p$, da una retta per $p$ oppure dal solo punto $p$, a seconda che il discriminante $\beta^2 - \alpha\gamma$ sia positivo, nullo o negativo. Nel secondo caso $Z(q)$ è formato da due rette parallele, da una retta oppure è vuoto. Quindi i punti reali di una conica degenere stanno su al massimo due rette reali.

::: check chk:cnq-matrices
1. Scrivi la matrice $\hat A$ della conica $2xy - 4x + 6y - 1$.
2. La conica $x^2 + 4xy + 4y^2 - 1$ è degenere? Descrivi i suoi punti.
3. Una traslazione manda $x$ in $x + t$. Come cambia $\det \hat A$?
:::
