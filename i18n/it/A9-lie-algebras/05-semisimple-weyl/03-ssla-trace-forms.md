---
title: Forme di traccia di moduli fedeli
source: content/A9-lie-algebras/05-semisimple-weyl/03-ssla-trace-forms.md
source_hash: "3cd13f87"
translator: agent
reviewed_by: ""
---

Il Capitolo 4 ha usato la forma di traccia del modulo aggiunto. Altri moduli danno forme di traccia spesso più facili da calcolare, come $\operatorname{tr}(xy)$ su $\mathfrak{sl}_n$.

## Forme di traccia non degeneri

Un $L$-modulo $V$ si dice fedele quando solo $x = 0$ agisce come $0$ su $V$. Quindi $x \mapsto x_V$ è un isomorfismo da $L$ a una sottoalgebra di $\mathfrak{gl}(V)$. Ricordiamo che $\beta_V(x, y) = \operatorname{tr}(x_Vy_V)$ (@def:kill-trace-form).

::: proposition prop:ssla-trace-nondegenerate (Forme di traccia di moduli fedeli) {lean="none: needs Cartan's criterion, which Mathlib has only in an auxiliary form"}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ e sia $V$ un $L$-modulo fedele di dimensione finita. Allora la forma di traccia $\beta_V$ è non degenere.
:::

::: proof
Sia $S$ il radicale di $\beta_V$, lo spazio degli $x \in L$ tali che $\beta_V(x, y) = 0$ per ogni $y \in L$. La forma è invariante (@prop:kill-invariant), quindi $S = L^{\perp}$ è un ideale di $L$ (@prop:kill-perp-ideal). Sia $S_V \subseteq \mathfrak{gl}(V)$ l'immagine di $S$. Per ogni $x, y \in S$ si ha $\operatorname{tr}(x_Vy_V) = 0$. Quindi $S_V$ è risolubile per il criterio di Cartan (@thm:kill-cartan-solvable). Poiché $V$ è fedele, $S \cong S_V$, e $S$ è un ideale risolubile di $L$. Poiché $\operatorname{Rad} L = 0$, si ha $S = 0$.
:::

::: example ex:ssla-trace-forms (Fedele o meno, semisemplice o meno)
1. Il modulo $V(m)$ di $\mathfrak{sl}_2$ è fedele per $m \ge 1$: il nucleo dell'azione è un ideale, $h$ non agisce come $0$, e $\mathfrak{sl}_2$ è semplice (@thm:lalg-sl2-simple). Per $m = 0$ la forma è $0$.
2. Su $V(m)$, $ef v_i = (i + 1)(m - i)v_i$ e $h^2v_i = (m - 2i)^2v_i$. Le somme su $i$ sono
$$ \beta_{V(m)}(e, f) = \frac{m(m + 1)(m + 2)}{6}, \qquad \beta_{V(m)}(h, h) = \frac{m(m + 1)(m + 2)}{3} . $$ {#eq:ssla-trace-vm}
Per le coppie $(e, e)$, $(f, f)$, $(e, h)$ e $(h, f)$ il prodotto sposta l'autovalore di $h$, quindi la sua traccia è $0$. Quindi $\beta_{V(m)}$ è $\tfrac16m(m + 1)(m + 2)$ volte la forma $\operatorname{tr}(xy)$ di $\mathbb{C}^2$. Per $m = 2$ il fattore è $4$, come in $\kappa = 4\operatorname{tr}(xy)$.
3. Il modulo $\mathbb{C}^2$ di $\mathfrak{b}_2$ è fedele. Ma $\operatorname{tr}(E_{12}y) = y_{21} = 0$ per ogni $y \in \mathfrak{b}_2$. Quindi la forma è degenere, e $\mathfrak{b}_2$ non è semisemplice.
:::

## Basi duali

Sia $\beta$ una forma bilineare simmetrica non degenere su $L$, e siano $x_1, \dots, x_d$ una base di $L$. L'applicazione $y \mapsto \beta(\,\cdot\,, y)$ è un isomorfismo da $L$ a $L^*$. Quindi esistono unici $y_1, \dots, y_d \in L$ tali che
$$ \beta(x_i, y_j) = \delta_{ij} . $$ {#eq:ssla-dual}
Chiamiamo $y_1, \dots, y_d$ la base duale di $x_1, \dots, x_d$ rispetto a $\beta$. L'isomorfismo la manda nella [[dual-basis|base duale]] (@def:dual-basis). Ogni $z \in L$ ha le coordinate
$$ z = \sum_j \beta(z, y_j)x_j = \sum_j \beta(z, x_j)y_j . $$ {#eq:ssla-coordinates}
Per verificare la seconda equazione, applichiamo $\beta(\,\cdot\,, x_i)$ a entrambi i membri. La prima si verifica con $y_i$.

::: algorithm alg:ssla-dual-basis (La base duale rispetto a una forma)
Ingressi: la matrice $G$ con gli elementi $\beta(x_i, x_j)$ di una forma simmetrica su $\mathbb{Q}$. Uscita: una matrice $Q$ con $y_i = \sum_j Q_{ij}x_j$, oppure l'indicazione che $\beta$ è degenere.

1. Per ogni $i$, risolvi il sistema lineare $Gq = u_i$, dove $u_i$ è l'$i$-esimo vettore unitario.
2. Se un sistema non ha soluzione, $\beta$ è degenere. Fermati.
3. Restituisci la matrice $Q$ la cui $i$-esima riga è la soluzione $q$ per $i$.
:::

L'$k$-esimo elemento di $Gq$ è $\beta(x_k, \sum_j q_jx_j)$, quindi il passo 1 è l'@eq:ssla-dual. La matrice $Q$ è $G^{-1}$, che è simmetrica.

::: example ex:ssla-dual-sl2 (Basi duali in $\mathfrak{sl}_2$)
Rispetto a $\operatorname{tr}(xy)$ su $\mathbb{C}^2$, i valori non nulli sulla base sono $\operatorname{tr}(ef) = 1$ e $\operatorname{tr}(h^2) = 2$. Quindi la base duale di $e, h, f$ è $f, \tfrac12h, e$ (@fig:ssla-dual-bases). Rispetto a $\kappa = 4\operatorname{tr}(xy)$ la base duale è $\tfrac14f, \tfrac18h, \tfrac14e$: se la forma si moltiplica per un fattore, la base duale si divide per lo stesso fattore.
:::

::: figure fig:ssla-dual-bases {fig=a9-ssla-dual-bases width=0.75}
La base $e, h, f$ di $\mathfrak{sl}_2$ a sinistra e la sua base duale rispetto alla forma di traccia di $\mathbb{C}^2$ a destra. Le tre linee uniscono le coppie con valore $1$. Gli altri sei valori sono $0$.
:::

::: example ex:ssla-dual-sl3 (Basi duali in $\mathfrak{sl}_3$)
Prendiamo la base $E_{ij}$ con $i \neq j$, $H_1 = E_{11} - E_{22}$ e $H_2 = E_{22} - E_{33}$ di $\mathfrak{sl}_3$, con la forma $\operatorname{tr}(xy)$. Poiché $\operatorname{tr}(E_{ij}E_{kl})$ vale $1$ se $(k, l) = (j, i)$ e $0$ altrimenti, il duale di $E_{ij}$ è $E_{ji}$. Su $H_1, H_2$ la matrice della forma è
$$ \begin{bmatrix} 2 & -1 \\ -1 & 2 \end{bmatrix} \quad \text{con inversa} \quad \frac13\begin{bmatrix} 2 & 1 \\ 1 & 2 \end{bmatrix} . $$
Quindi i duali di $H_1$ e $H_2$ sono $\tfrac13(2H_1 + H_2) = \tfrac13\operatorname{diag}(2, -1, -1)$ e $\tfrac13(H_1 + 2H_2) = \tfrac13\operatorname{diag}(1, 1, -2)$.
:::

## L'azione sulle due basi

Per una forma invariante, le matrici di $\operatorname{ad} x$ nelle due basi sono legate in modo semplice.

::: lemma lem:ssla-dual-action (L'applicazione aggiunta in basi duali) {lean="none: a computation in dual bases for the Casimir element, which Mathlib does not have"}
Sia $L$ un'algebra di Lie su un campo $k$ con una forma bilineare simmetrica invariante non degenere $\beta$. Siano $x_1, \dots, x_d$ una base con la base duale $y_1, \dots, y_d$. Sia $x \in L$ e $[x, x_i] = \sum_j a_{ij}x_j$. Allora $[x, y_i] = -\sum_j a_{ji}y_j$.
:::

::: proof
Per l'@eq:ssla-coordinates il coefficiente di $y_j$ in $[x, y_i]$ è $\beta([x, y_i], x_j) = \beta(x_j, [x, y_i])$. La forma è invariante, $\beta([u, v], w) = \beta(u, [v, w])$. Quindi
$$ \beta(x_j, [x, y_i]) = \beta([x_j, x], y_i) = -\beta([x, x_j], y_i) = -\sum_l a_{jl}\,\beta(x_l, y_i) = -a_{ji} . $$
:::

Per $x = h$ in $\mathfrak{sl}_2$, i numeri $a_{ii}$ sono $2, 0, -2$ nella base $e, h, f$. Sulla base duale $f, \tfrac12h, e$ l'elemento $h$ ha gli autovalori $-2, 0, 2$, come afferma il lemma.

::: check chk:ssla-trace-forms
1. Trova la base duale di $e + f$, $e - f$, $h$ in $\mathfrak{sl}_2$ rispetto a $\operatorname{tr}(xy)$.
2. Sia $V$ un $L$-modulo fedele. $V \oplus V$ è fedele? In che relazione sono le due forme di traccia?
3. In $\mathfrak{so}_3$ con la base $e_1, e_2, e_3$ e l'azione su $\mathbb{C}^3$ data da $v \mapsto e_i \times v$, $\operatorname{tr}(e_ie_j) = -2\delta_{ij}$. Trova la base duale.
:::
