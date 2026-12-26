---
title: L'elemento di Casimir
source: content/A9-lie-algebras/05-semisimple-weyl/04-ssla-casimir.md
source_hash: "6fd80eb8"
translator: agent
reviewed_by: ""
---

Moltiplichiamo ogni vettore di una base per il suo vettore duale e sommiamo i prodotti. Il risultato è un operatore su ogni modulo.

## La definizione

::: definition def:ssla-casimir (Elemento di Casimir)
Sia $L$ un'algebra di Lie di dimensione finita su un campo $k$, con una forma bilineare simmetrica invariante non degenere $\beta$. Siano $x_1, \dots, x_d$ una base di $L$ e $y_1, \dots, y_d$ la sua base duale rispetto a $\beta$. Su un $L$-modulo $W$, l'**elemento di Casimir** di $\beta$ è l'operatore
$$ c_\beta = \sum_{i=1}^{d} (x_i)_W(y_i)_W . $$
Per un'algebra $L$ semisemplice su $\mathbb{C}$ e un modulo fedele $V$, indichiamo con $c_V$ l'elemento di Casimir della forma di traccia $\beta_V$.
:::

::: lean def:ssla-casimir
:::

L'operatore non dipende dalla base. Sia $x'_i = \sum_j P_{ij}x_j$ un'altra base, con base duale $y'_i = \sum_l R_{il}y_l$. Allora $\delta_{ij} = \beta(x'_i, y'_j) = \sum_l P_{il}R_{jl}$, quindi $PR^T = I$, e allora $P^TR = I$. Così
$$ \sum_i x'_iy'_i = \sum_{j,l}\left(\sum_i P_{ij}R_{il}\right)x_jy_l = \sum_j x_jy_j . $$
Dipende invece dalla forma: per $t \neq 0$ la base duale rispetto a $t\beta$ è $t^{-1}y_i$, quindi $c_{t\beta} = t^{-1}c_\beta$. I prodotti $x_iy_i$ sono prodotti di operatori su $W$. Non sono parentesi di Lie, e in generale $c_\beta$ non è l'azione di un elemento di $L$.

::: algorithm alg:ssla-casimir (La matrice dell'elemento di Casimir)
Ingressi: le matrici $X_1, \dots, X_d$ di una base di $L$ su un modulo $W$, e la matrice $Q$ dell'@alg:ssla-dual-basis. Uscita: la matrice di $c_\beta$ su $W$.

1. Parti con $C = 0$.
2. Per ogni $i$, calcola $Y = \sum_j Q_{ij}X_j$ e aggiungi $X_iY$ a $C$.
3. Restituisci $C$.
:::

```go file=examples/A9/casimir/casimir.go region=casimir
c := algebras.Zero(n, n)
for i := range w {
    y := algebras.Zero(n, n) // the matrix of y_i on w
    for j := range w {
        scaledAdd(y, w[j], q[i][j])
    }
    c = algebras.Add(c, algebras.Mul(w[i], y), 1)
}
return c
```

## Commuta con l'azione

::: proposition prop:ssla-casimir-commutes (L'elemento di Casimir commuta con $L$) {lean="none: Mathlib has no Casimir element of a module of a semisimple Lie algebra"}
Siano $L$ e $\beta$ come nella @def:ssla-casimir, su un campo $k$. Allora $x_Wc_\beta = c_\beta x_W$ per ogni $L$-modulo $W$ e ogni $x \in L$.
:::

::: proof
Per operatori, $[a, bc] = abc - bca = [a, b]c + b[a, c]$. Sia $[x, x_i] = \sum_j a_{ij}x_j$. Per il @lem:ssla-dual-action, $[x, y_i] = -\sum_j a_{ji}y_j$. Scriviamo $x$ al posto di $x_W$. Allora
$$ [x, c_\beta] = \sum_i [x, x_i]y_i + \sum_i x_i[x, y_i] = \sum_{i,j} a_{ij}x_jy_i - \sum_{i,j} a_{ji}x_iy_j . $$
Scambiando gli indici $i$ e $j$ nella seconda somma, si ottiene la prima. Quindi la differenza è $0$.
:::

Quindi $c_\beta$ è un omomorfismo di $L$-moduli da $W$ a $W$. Il suo nucleo, la sua immagine e i suoi autospazi sono sottomoduli.

::: proposition prop:ssla-casimir-scalar (Lo scalare dell'elemento di Casimir) {lean="none: Mathlib has no Casimir element of a module of a semisimple Lie algebra"}
Sia $L$ un'algebra di Lie semisemplice su $\mathbb{C}$ e sia $V$ un $L$-modulo fedele di dimensione finita.

1. La traccia di $c_V$ su $V$ è $\dim L$.
2. Se $V$ è irriducibile, allora $c_V$ agisce su $V$ come il numero $\dim L/\dim V$.
:::

::: proof
1. La traccia è $\sum_i \operatorname{tr}(x_iy_i) = \sum_i \beta_V(x_i, y_i) = \dim L$.
2. Sia $\lambda$ un autovalore di $c_V$. Il suo autospazio è un sottomodulo e non è $0$, quindi è $V$. Dunque $c_V = \lambda \operatorname{id}$, e $\lambda \dim V = \dim L$ per il punto 1.
:::

La dimostrazione del punto 2 usa l'idea del [[schur-lemma|lemma di Schur]] e richiede un autovalore in $\mathbb{C}$. Per qualsiasi $\beta$ invariante non degenere, lo stesso ragionamento mostra che $c_\beta$ agisce su ogni modulo irriducibile come un numero.

## Valori per $\mathfrak{sl}_2$ e $\mathfrak{sl}_3$

::: example ex:ssla-casimir-sl2 (L'elemento di Casimir di $\mathfrak{sl}_2$)
Prendiamo la forma $\operatorname{tr}(xy)$ su $\mathbb{C}^2$. Per l'@ex:ssla-dual-sl2 il suo elemento di Casimir è
$$ c = ef + \tfrac12h^2 + fe, $$
l'operatore della @prop:sltw-c-central. Su $V(m)$ è un numero (@prop:sltw-c-scalar). Ritroviamo il numero su $v_0$: $efv_0 = mv_0$, $\tfrac12h^2v_0 = \tfrac12m^2v_0$ e $fev_0 = 0$. Quindi
$$ c = \tfrac12m(m + 2) \quad \text{su } V(m) . $$
Su $V(1)$ questo dà $\tfrac32 = \dim L/\dim V$. La forma di Killing è $4\operatorname{tr}(xy)$, quindi il suo elemento di Casimir è $\tfrac14c$, con valore $\tfrac18m(m + 2)$ su $V(m)$. Sul modulo aggiunto $V(2)$ vale $1$, come afferma la @prop:ssla-casimir-scalar, poiché qui $\dim L = \dim V$.

Con la forma di $V(m)$ stesso, $c_{V(m)} = 3/(m + 1)$. Questo è coerente con l'@eq:ssla-trace-vm: abbiamo $\tfrac12m(m + 2)$ diviso per $\tfrac16m(m + 1)(m + 2)$.
:::

I numeri $\tfrac12m(m + 2)$ sono diversi per diversi $m \ge 0$ (@fig:ssla-casimir-values). Quindi un solo operatore distingue i moduli irriducibili di $\mathfrak{sl}_2$.

::: figure fig:ssla-casimir-values {fig=a9-ssla-casimir-values width=0.85}
Il valore dell'elemento di Casimir di $\mathfrak{sl}_2$ su $V(m)$ per $m = 0, \dots, 6$. I punti superiori sono i valori $\tfrac12m(m + 2)$ per la forma di traccia su $\mathbb{C}^2$. I punti inferiori sono i valori $\tfrac18m(m + 2)$ per la forma di Killing. Il valore su $V(2)$ è $4$ per la prima forma e $1$ per la seconda.
:::

::: example ex:ssla-casimir-sl3 (L'elemento di Casimir di $\mathfrak{sl}_3$)
Prendiamo $\operatorname{tr}(xy)$ su $\mathbb{C}^3$ e le basi duali dell'@ex:ssla-dual-sl3. Su $\mathbb{C}^3$,
$$ c = \sum_{i \neq j} E_{ij}E_{ji} + \tfrac13H_1(2H_1 + H_2) + \tfrac13H_2(H_1 + 2H_2) . $$
La prima somma è $2I$, poiché ogni $E_{ii}$ compare due volte al variare di $j$. I due termini successivi sono $\tfrac13\operatorname{diag}(2, 1, 0)$ e $\tfrac13\operatorname{diag}(0, 1, 2)$, con somma $\tfrac23I$. Quindi $c = \tfrac83I$, che è $\dim L/\dim V = 8/3$.

Sul modulo aggiunto, l'elemento di Casimir di $\kappa$ vale $1$ per la @prop:ssla-casimir-scalar. Poiché $\kappa = 6\operatorname{tr}(xy)$ (@prop:kill-sl-n), l'elemento di Casimir di $\operatorname{tr}(xy)$ vi vale $6$.
:::

::: example ex:ssla-casimir-tensor (Prodotti tensoriali di $\mathfrak{sl}_3$)
Sia $V = \mathbb{C}^3$ con la base standard $e_1, e_2, e_3$, e manteniamo la forma $\operatorname{tr}(xy)$. La matrice di $c$ su $V \otimes V$ ha l'autovalore $\tfrac{20}{3}$ sei volte e $\tfrac83$ tre volte. Gli autospazi sono sottomoduli. Sono i tensori simmetrici e antisimmetrici, poiché $c = \tfrac{14}{3} + 2\tau$ con $\tau(v \otimes w) = w \otimes v$. Su $V \otimes V^*$ gli autovalori sono $6$ otto volte e $0$ una volta. Gli autospazi sono i sottomoduli $\mathfrak{sl}_3$ e $\mathbb{C}\operatorname{id}$ di $\mathfrak{gl}(V) \cong V \otimes V^*$. Il pacchetto `examples/A9/casimir` calcola questi numeri.
:::

Quindi l'elemento di Casimir separa i sottomoduli irriducibili su cui assume valori diversi. La sezione successiva usa questo fatto.

::: check chk:ssla-casimir
1. Per quali $V(m)$ l'elemento di Casimir della forma di Killing di $\mathfrak{sl}_2$ è uguale a $3$?
2. Sia $W$ un $L$-modulo banale. Quanto vale $c_\beta$ su $W$?
3. Calcola $ef + \tfrac12h^2 + fe$ su $v_m \in V(m)$ senza usare la proposizione, e confronta.
:::
