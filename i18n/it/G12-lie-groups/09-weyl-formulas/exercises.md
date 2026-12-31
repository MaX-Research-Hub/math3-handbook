---
title: Esercizi
source: content/G12-lie-groups/09-weyl-formulas/exercises.md
source_hash: "3595a1f8"
translator: agent
reviewed_by: ""
---

::: exercise exr:wint-so3-means {level=1}
Scrivi l'@eq:wint-class per $SO(3)$. Calcola le medie di $\operatorname{tr} g$, $(\operatorname{tr} g)^2$ e $(\operatorname{tr} g)^3$. Che cosa contano?
:::

::: exercise exr:wint-torus {level=1}
Che cosa dicono il @thm:wint-character-formula, il @thm:wint-highest-weight e il @cor:wint-dimension se $G$ è un toro?
:::

::: exercise exr:wint-su3-dimensions {level=1}
Trova le dimensioni di $V(3, 0)$, $V(2, 1)$ e $V(2, 2)$ per $SU(3)$.
:::

::: exercise exr:wint-dominant-lists {level=1}
Elenca i pesi dominanti in $X^*(T)$ e le dimensioni per $SO(3)$, $SO(4)$ e $U(2)$.
:::

::: exercise exr:wint-fourth-moment {level=2}
Calcola la media di $|\operatorname{tr} g|^4$ su $U(n)$ per ogni $n \ge 1$. Dimostra con l'@eq:wint-un-dimension che $S^2\mathbb{C}^n$ e $\Lambda^2\mathbb{C}^n$ sono irriducibili per $n \ge 2$.
:::

::: exercise exr:wint-angle-densities {level=2}
Trova la densità degli angoli di un elemento casuale di $Sp(1)$, $SO(3)$ e $SO(4)$.
:::

::: exercise exr:wint-eight-eight {level=2}
Scomponi $V(1, 1) \otimes V(1, 1)$ per $SU(3)$ a mano con l'@alg:wint-tensor.
:::

::: exercise exr:wint-powers {level=2}
Trova i pesi di $\Lambda^k\mathbb{C}^n$ e $S^k\mathbb{C}^n$ rispetto a $U(n)$, e dimostra che tutti e due sono irriducibili. Conta gli schemi di $S^k\mathbb{C}^n$.
:::

::: exercise exr:wint-sp2 {level=2}
Dimostra la formula per la dimensione di $Sp(2)$ nell'@ex:wint-dimensions. Trova rappresentazioni di dimensione $4$, $5$, $10$, $14$ e $16$.
:::

::: exercise exr:wint-so5-so4 {level=2}
Restringi a $SO(4)$ le rappresentazioni di $SO(5)$ di dimensione $5$ e $10$.
:::

::: exercise exr:wint-zero-weight {level=2}
Trova la molteplicità del peso $0$ in $V(a, b)$ per $SU(3)$. Conta gli schemi.
:::

::: exercise exr:wint-quotient-group {level=3}
Sia $Z$ un sottogruppo finito del centro di $G$. Dimostra che le rappresentazioni irriducibili di $G/Z$ sono le $V(\lambda)$ con $e^\lambda = 1$ su $Z$. Quali $V(a, b)$ sono rappresentazioni di $SU(3)/Z(SU(3))$?
:::

::: exercise exr:wint-cartan-product {level=3}
1. Dimostra che $V(\lambda) \otimes V(\mu)$ contiene $V(\lambda + \mu)$ esattamente una volta, e che tutte le altre componenti $V(\nu)$ soddisfano $\nu < \lambda + \mu$.
2. Quando $V(\lambda) \otimes V(\mu)$ contiene la rappresentazione banale, e quante volte?
:::

::: exercise exr:wint-molteplicità {level=3}
Dimostra che $V(\nu)$ compare in $V(\lambda) \otimes V(\mu)$ esattamente
$$ n_\nu = \sum_{w \in W} \det(w) \, \dim V(\lambda)_{w(\nu + \rho) - (\mu + \rho)} $$
volte. Concludi che $n_\nu = \dim V(\lambda)_{\nu - \mu}$ se $\mu + \kappa$ è dominante per tutti i pesi $\kappa$ di $V(\lambda)$.
:::

::: exercise exr:wint-permutations {level=4 source=rains1998}
Rains [@rains1998] ha dimostrato che $M_k(n)$ è il numero delle permutazioni di $1, \dots, k$ senza una sottosuccessione crescente più lunga di $n$. Dimostra questi casi.

1. $M_k(n) = k!$ per $k \le n$. Per le somme formali di partizioni, sia $U$ l'operatore che aggiunge $1$ a una parte in tutti i modi possibili, e sia $D$ l'operatore che sottrae $1$. Dimostra che $DU - UD = 1$.
2. $M_{n+1}(n) = (n + 1)! - 1$.
3. $M_k(2)$ è il numero di Catalan $\frac{1}{k + 1}\binom{2k}{k}$.
:::

::: exercise exr:wint-power-traces {level=4 source=diaconisshahshahani1994}
Sia $j \ge 1$ e $p_j(g) = \operatorname{tr} g^j$ su $U(n)$.

1. Dimostra che $p_jA_\rho = \sum_{i=1}^n A_{\rho + j\theta_i}$, e concludi che la media di $|p_j|^2$ è $\min(j, n)$.
2. Dimostra che la media di $p_j\overline{p_k}$ è $0$ per $j \ne k$.
3. Sia $Z$ una variabile normale complessa le cui parti reale e immaginaria sono indipendenti, ognuna con media $0$ e varianza $\frac12$. Dimostra che $|\operatorname{tr} g|^{2k}$ ha la stessa media di $|Z|^{2k}$ se $n \ge k$.

Diaconis e Shahshahani [@diaconisshahshahani1994] hanno dimostrato che per $n \to \infty$ le tracce $p_1, p_2, \dots$ diventano indipendenti, e $p_j$ tende alla distribuzione di $\sqrt j\,Z$.
:::

::: exercise exr:wint-count {level=2 compute=true}
Quante rappresentazioni irriducibili di $SU(3)$ hanno dimensione al più $1000$?
:::

::: exercise exr:wint-even {level=1 lean=true}
Dimostra in Lean che $(a + 1)(b + 1)(a + b + 2)$ è pari per tutti i numeri naturali $a$ e $b$. Quindi l'@eq:wint-su3-dimension è un intero.

```lean
import Mathlib.Algebra.Group.Nat.Even

example (a b : ℕ) : Even ((a + 1) * (b + 1) * (a + b + 2)) := by
  sorry
```
:::

::: lean exr:wint-even
:::
