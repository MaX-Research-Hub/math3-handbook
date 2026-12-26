---
title: Algebre di Clifford
source: content/A6-modules/08-tensor-algebras/06-talg-clifford.md
source_hash: "4f317267"
translator: agent
reviewed_by: ""
---

## Quadrati uguali a una forma

Clifford pose $v^2$ uguale a un numero che dipende da $v$ [@clifford1878]. In questa sezione $V$ è uno spazio vettoriale di dimensione $n$ su un campo $F$, con una forma quadratica $q$ (@def:form-quadratic-field) e con $B_q(u, v) = q(u + v) - q(u) - q(v)$.

::: definition def:talg-clifford-algebra (Algebra di Clifford)
L'**algebra di Clifford** di $(V, q)$ è $\operatorname{Cl}(V, q) = T(V)/J_q$, dove $J_q$ è l'ideale generato dagli elementi $v \otimes v - q(v) \cdot 1$ per $v \in V$. Quindi $v^2 = q(v)$ in $\operatorname{Cl}(V, q)$.
:::

::: lean def:talg-clifford-algebra
:::

Sviluppiamo $(u + v)^2 = q(u + v)$ per ottenere la regola
$$ uv + vu = B_q(u, v) \qquad (u, v \in V) . $$ {#eq:talg-clifford-rule}
Per $q = 0$ si ottiene $\Lambda(V)$. Per $q \neq 0$ i generatori di $J_q$ non sono omogenei, quindi $\operatorname{Cl}(V, q)$ non ha graduazione per grado. Per il @thm:talg-universal, un'applicazione lineare $f: V \to A$ in un'$F$-algebra con $f(v)^2 = q(v) \cdot 1$ si estende a un unico omomorfismo $\operatorname{Cl}(V, q) \to A$. Per $V = \mathbb{R}$ e $q(x) = -x^2$, $J_q = (x^2 + 1)$ in $T(\mathbb{R}) = \mathbb{R}[x]$, quindi $\operatorname{Cl}(\mathbb{R}, -x^2) \cong \mathbb{C}$ (@ex:rquo-reals-mod-x2).

## I quaternioni

::: proposition prop:talg-clifford-quaternions (I quaternioni come algebra di Clifford)
Sia $q(x, y) = -x^2 - y^2$ su $\mathbb{R}^2$. L'applicazione $e_1 \mapsto i$, $e_2 \mapsto j$ si estende a un isomorfismo $\operatorname{Cl}(\mathbb{R}^2, q) \cong \mathbb{H}$, con $e_1 e_2 \mapsto k$.
:::

::: proof
Qui $e_1^2 = e_2^2 = -1$ e $B_q(e_1, e_2) = q(1, 1) + 2 = 0$, quindi $e_2 e_1 = -e_1 e_2$. Quindi $1$, $e_1$, $e_2$, $e_1 e_2$ generano, e la dimensione è al più $4$.

Sia $f(a, b) = ai + bj \in \mathbb{H}$. Per l'@eq:rng-hamilton-rules,
$$ f(a, b)^2 = a^2 i^2 + ab(ij + ji) + b^2 j^2 = -a^2 - b^2 = q(a, b) . $$
Quindi $f$ si estende a $\Phi: \operatorname{Cl}(\mathbb{R}^2, q) \to \mathbb{H}$, con $\Phi(e_1 e_2) = k$. È suriettiva su $\mathbb{H}$, di dimensione $4$, quindi è un isomorfismo.
:::

::: lean prop:talg-clifford-quaternions
:::

La @fig:talg-clifford confronta le due tabelle. Quella di sinistra non usa alcuna regola di Hamilton: per esempio $(e_1 e_2)^2 = -e_1 e_1 e_2 e_2 = -1$.

::: figure fig:talg-clifford {fig=a6-talg-clifford width=0.95}
(a) I prodotti in $\operatorname{Cl}(\mathbb{R}^2, -x^2 - y^2)$, riga per colonna, con $e_{12} = e_1 e_2$. (b) I prodotti in $\mathbb{H}$. Coincidono con $e_1 \mapsto i$, $e_2 \mapsto j$.
:::

## La dimensione

Siano $e_1, \dots, e_n$ una base ortogonale, con $B_q(e_i, e_j) = 0$ per $i \neq j$, e poniamo $a_i = q(e_i)$. Per $S = \{s_1 < \dots < s_k\}$ poniamo $e_S = e_{s_1} \cdots e_{s_k}$. Riordiniamo $e_S e_T$ come nell'@ex:talg-lambda-r3; ora ogni $e_i e_i$ diventa $a_i$:
$$ e_S \, e_T = (-1)^{N(S, T)} \Big( \prod_{i \in S \cap T} a_i \Big) e_{S \triangle T} , $$ {#eq:talg-blade}
dove $S \triangle T$ contiene gli elementi che stanno esattamente in uno tra $S$ e $T$.

::: theorem thm:talg-clifford-dimension (Una base dell'algebra di Clifford)
Siano $e_1, \dots, e_n$ una base ortogonale di $(V, q)$. Allora i $2^n$ prodotti $e_S$, al variare dei sottoinsiemi $S$ di $\{1, \dots, n\}$, formano una base di $\operatorname{Cl}(V, q)$. Se $1 + 1 \neq 0$ in $F$, ogni $(V, q)$ ammette una base ortogonale, quindi $\dim \operatorname{Cl}(V, q) = 2^{\dim V}$.
:::

::: proof
Per l'@eq:talg-blade gli $e_S$ generano. Per l'indipendenza, facciamo agire l'algebra su $\Lambda(V)$, con la base $e_S$ del @thm:talg-exterior-basis. Sia $c_i$ l'applicazione lineare su $\Lambda(V)$ tale che
$$ c_i(e_S) = (-1)^{|\{s \in S : s < i\}|} \, b \, e_{S \triangle \{i\}} , \qquad b = a_i \text{ se } i \in S , \quad b = 1 \text{ se } i \notin S . $$
In $c_i^2$ il segno compare due volte e $a_i$ una volta sola, quindi $c_i^2 = a_i$. Per $i < j$, il segno di $c_j$ conta $i$ quando $c_i$ agisce per primo, mentre il segno di $c_i$ non conta mai $j$, quindi $c_i c_j = -c_j c_i$. Così $f(\sum_i x_i e_i) = \sum_i x_i c_i$ soddisfa
$$ f(v)^2 = \sum_i a_i x_i^2 + \sum_{i < j} x_i x_j (c_i c_j + c_j c_i) = q(v) . $$
Dunque $f$ si estende a $\Phi: \operatorname{Cl}(V, q) \to \operatorname{End}(\Lambda(V))$. Ciascun $c_{s_l}$ agisce su $e_{\{s_{l+1}, \dots, s_k\}}$ con segno $+1$ e senza alcun $a_i$, quindi $\Phi(e_S)(1) = e_S$. Così una relazione $\sum_S \lambda_S e_S = 0$ in $\operatorname{Cl}(V, q)$ dà la stessa relazione in $\Lambda(V)$, e ogni $\lambda_S = 0$. Se $1 + 1 \neq 0$, il @thm:form-orthogonal-basis dà una base ortogonale.
:::

::: lean thm:talg-clifford-dimension
:::

Per $q = x^2 + y^2$ su $\mathbb{R}^2$, $e_1^2 = e_2^2 = 1$ e $e_{12}^2 = -1$, e $\operatorname{Cl}(\mathbb{R}^2, q) \cong M_2(\mathbb{R})$, con $e_1 \mapsto \operatorname{diag}(1, -1)$ e $e_2 \mapsto E_{12} + E_{21}$.

## Calcolare con i blade

I prodotti $e_S$ si chiamano blade.

::: algorithm alg:talg-clifford (Il prodotto di due blade) {lean="none: the proof needs the basis of products of generators of a Clifford algebra, which is not in Lean yet"}
Ingressi: $a_1, \dots, a_n$ e due sottoinsiemi $S$, $T$ di $\{1, \dots, n\}$. Uscita: $c$ tale che $e_S e_T = c\, e_{S \triangle T}$ nell'algebra di Clifford di $\sum_i a_i x_i^2$.

1. $c \gets 1$
2. per ogni $i \in T$:
3. $\quad$ se un numero dispari di elementi di $S$ è maggiore di $i$, allora $c \gets -c$
4. $\quad$ se $i \in S$, allora $c \gets a_i c$
5. restituisci $c$ e $S \triangle T$
:::

Il passo 3 conta le coppie di $N(S, T)$ che contengono $i$, e il passo 4 forma il prodotto su $S \cap T$. La funzione `BladeMul` in `examples/A6/algebras` memorizza un insieme come maschera di bit, e i suoi test verificano tutte le $16$ caselle della @fig:talg-clifford e dell'@exr:talg-clifford1878.

```go file=examples/A6/algebras/algebras.go region=blade
c := int64(1)
for i := range q {
    if t>>uint(i)&1 == 0 {
        continue
    }
    if bits.OnesCount(s>>uint(i+1))%2 == 1 {
        c = -c // e_i moves left past an odd number of e_a with a > i
    }
    if s>>uint(i)&1 == 1 {
        c *= q[i] // e_i meets e_i, and e_i e_i = q_i
    }
}
return c, s ^ t
```

::: check chk:talg-clifford
1. In $\operatorname{Cl}(\mathbb{R}^3, -x^2 - y^2 - z^2)$, calcola $e_{12} e_{23}$ e $e_{123}^2$ con l'@eq:talg-blade.
2. In $\operatorname{Cl}(\mathbb{R}^2, x^2 + y^2)$, dimostra che $(1 + e_1)^2 = 2(1 + e_1)$. $1 + e_1$ è un elemento invertibile?
3. Sia $q(x, y) = xy$ su $F^2$. Trova $e_1^2$, $e_2^2$ e $e_1 e_2 + e_2 e_1$ in $\operatorname{Cl}(F^2, q)$.
:::
