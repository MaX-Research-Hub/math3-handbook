---
title: L'aggiunzione tensore-Hom
source: content/A6-modules/06-hom-adjunction/04-hadj-adjunction.md
source_hash: "ed99ae86"
translator: agent
reviewed_by: ""
---

## Applicazioni bilineari come applicazioni a valori in applicazioni

Sia $\beta: V \times W \to U$ un'applicazione bilineare di spazi vettoriali. Per ogni $w$, l'applicazione $\beta(-, w): V \to U$ è lineare, e $w \mapsto \beta(-, w)$ è un'applicazione lineare $W \to \operatorname{Hom}(V, U)$. Viceversa, un'applicazione lineare $g: W \to \operatorname{Hom}(V, U)$ dà l'applicazione bilineare $(v, w) \mapsto g(w)(v)$. Per la proprietà universale della @def:tp-tensor-product, le applicazioni lineari $V \otimes W \to U$ sono le applicazioni lineari $W \to \operatorname{Hom}(V, U)$. Le dimensioni coincidono: entrambe valgono $(\dim V \dim W) \dim U$.

Ad esempio, una forma bilineare $\beta(x, y) = x^{\mathsf T} B y$ su $k^m \times k^n$ dà l'applicazione $y \mapsto (x \mapsto x^{\mathsf T} B y)$ da $k^n$ a $(k^m)^*$. Nella base duale la sua matrice è $B$.

Su $\mathbb{Z}$ vale la stessa regola, con tutta la torsione del Capitolo 5. Prendiamo $M = \mathbb{Z}/4$, $N = \mathbb{Z}/6$ e $P = \mathbb{Q}/\mathbb{Z}$. Per la @prop:tnsm-cyclic-groups e l'@ex:hadj-cyclic,
$$ \operatorname{Hom}(\mathbb{Z}/4 \otimes \mathbb{Z}/6, \mathbb{Q}/\mathbb{Z}) \cong \operatorname{Hom}(\mathbb{Z}/2, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/2 , $$
e per la @prop:hadj-cyclic-hom,
$$ \operatorname{Hom}(\mathbb{Z}/6, \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Q}/\mathbb{Z})) \cong \operatorname{Hom}(\mathbb{Z}/6, \mathbb{Z}/4) \cong \mathbb{Z}/2 . $$
La @fig:hadj-currying mostra come corrispondono gli elementi non nulli.

::: figure fig:hadj-currying {fig=a6-hadj-currying width=0.9}
Un'applicazione bilineare come applicazione a valori in applicazioni. La griglia dà $\beta(a, b) = ab/2$ in $\mathbb{Q}/\mathbb{Z}$, con $a \in \mathbb{Z}/4$ nelle righe e $b \in \mathbb{Z}/6$ nelle colonne. Ogni colonna è un omomorfismo $\mathbb{Z}/4 \to \mathbb{Q}/\mathbb{Z}$. Le colonne pari sono l'applicazione nulla, e le colonne dispari sono l'applicazione $a \mapsto a/2$. Quindi $b \mapsto \beta(-, b)$ è l'omomorfismo non nullo $\mathbb{Z}/6 \to \operatorname{Hom}(\mathbb{Z}/4, \mathbb{Q}/\mathbb{Z})$.
:::

## L'aggiunzione

Per un anello non commutativo, $\operatorname{Hom}$ ha bisogno di un bimodulo per essere un modulo. Sia $M$ un $(S, R)$-bimodulo (@def:lmod-bimodule). Allora $M \otimes_R N$ è un $S$-modulo sinistro per ogni $R$-modulo sinistro $N$ (@prop:tnsm-bimodule).

::: theorem thm:hadj-adjunction (L'aggiunzione tensore-Hom)
Siano $R$ e $S$ anelli, $M$ un $(S, R)$-bimodulo, $N$ un $R$-modulo sinistro e $P$ un $S$-modulo sinistro.

1. $\operatorname{Hom}_S(M, P)$ è un $R$-modulo sinistro con $(rg)(m) = g(mr)$.
2. L'applicazione
$$ \Phi: \operatorname{Hom}_S(M \otimes_R N, P) \to \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P)), \qquad \Phi(f)(n)(m) = f(m \otimes n) , $$
è un isomorfismo di gruppi abeliani. La sua inversa manda $g$ nell'applicazione con $m \otimes n \mapsto g(n)(m)$.
3. Per $u: N' \to N$ e $v: P \to P'$, $\Phi\bigl(v f (1 \otimes u)\bigr) = v_* \Phi(f) u$.
:::

::: proof
1. L'applicazione $rg$ è $S$-lineare, poiché $g(smr) = sg(mr)$. È additiva in $r$ e in $g$, e $(r(r'g))(m) = (r'g)(mr) = g(mrr') = ((rr')g)(m)$. Le altre regole di modulo valgono nello stesso modo.

2. Sia $f \in \operatorname{Hom}_S(M \otimes_R N, P)$. L'applicazione $\Phi(f)(n)$ è $S$-lineare, poiché $f$ è $S$-lineare e $s(m \otimes n) = sm \otimes n$. L'applicazione $\Phi(f)$ è $R$-lineare, poiché
$$ \Phi(f)(rn)(m) = f(m \otimes rn) = f(mr \otimes n) = \Phi(f)(n)(mr) = \bigl(r\, \Phi(f)(n)\bigr)(m) . $$
Viceversa, sia $g \in \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P))$ e $\beta(m, n) = g(n)(m)$. Allora $\beta$ è additiva in ciascuna variabile, e
$$ \beta(mr, n) = g(n)(mr) = (rg(n))(m) = g(rn)(m) = \beta(m, rn) . $$
Quindi $\beta$ è bilanciata (@def:tnsm-balanced-map), e il @thm:tnsm-universal dà un'applicazione additiva $\Psi(g)$ con $\Psi(g)(m \otimes n) = g(n)(m)$. È $S$-lineare, poiché $\Psi(g)(sm \otimes n) = g(n)(sm) = s\, g(n)(m)$ e i tensori puri generano $M \otimes_R N$. Ora $\Phi(\Psi(g)) = g$ per definizione, e $\Psi(\Phi(f))$ coincide con $f$ sui tensori puri, quindi è $f$. Infine, $\Phi$ è additiva.

3. Entrambi i membri mandano $n' \in N'$ nell'applicazione $m \mapsto v\bigl(f(m \otimes u(n'))\bigr)$.
:::

::: lean thm:hadj-adjunction
:::

L'isomorfismo $\Phi$ è l'**aggiunzione tensore-Hom**. Il punto 3 afferma che $\Phi$ è compatibile con le applicazioni in $N$ e in $P$. La @sec:hadj-functors la usa per confrontare successioni esatte. Quando $R$ è commutativo e $S = R$, ogni $R$-modulo $M$ è un $(R, R)$-bimodulo con $mr = rm$. Allora il teorema si scrive
$$ \operatorname{Hom}_R(M \otimes_R N, P) \cong \operatorname{Hom}_R(N, \operatorname{Hom}_R(M, P)) , $$
ed entrambi i membri sono le applicazioni $R$-bilineari $M \times N \to P$. Qui $\Phi$ è un isomorfismo di $R$-moduli.

::: example ex:hadj-cyclic-adjunction (Gruppi ciclici)
Per $m, n, k \geq 1$, il teorema, la @prop:tnsm-cyclic-groups e la @prop:hadj-cyclic-hom danno
$$ \operatorname{Hom}(\mathbb{Z}/m \otimes \mathbb{Z}/n, \mathbb{Z}/k) \cong \operatorname{Hom}(\mathbb{Z}/\gcd(m, n), \mathbb{Z}/k) \cong \mathbb{Z}/\gcd(m, n, k) , $$
$$ \operatorname{Hom}(\mathbb{Z}/n, \operatorname{Hom}(\mathbb{Z}/m, \mathbb{Z}/k)) \cong \operatorname{Hom}(\mathbb{Z}/n, \mathbb{Z}/\gcd(m, k)) \cong \mathbb{Z}/\gcd(m, n, k) . $$
I due calcoli coincidono, come afferma il teorema. Il test `TestAdjunction` di `examples/A6/hom` verifica gli ordini per tutti gli $m, n, k \leq 12$.
:::

L'aggiunzione determina anche certi gruppi di applicazioni da un prodotto tensoriale senza calcolare il prodotto tensoriale. Per ogni gruppo abeliano $N$, $\operatorname{Hom}(\mathbb{Q} \otimes N, \mathbb{Z}) \cong \operatorname{Hom}(N, \operatorname{Hom}(\mathbb{Q}, \mathbb{Z})) = 0$, poiché $\operatorname{Hom}(\mathbb{Q}, \mathbb{Z}) = 0$ (@ex:hadj-cyclic).

::: check chk:hadj-adjunction
1. Usa l'@ex:hadj-cyclic-adjunction per calcolare $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6 \otimes \mathbb{Z}/10, \mathbb{Z}/4)$.
2. Sia $\beta(x, y) = x_1 y_2 - x_2 y_1$ su $\mathbb{Z}^2 \times \mathbb{Z}^2$. Trova la matrice di $\Phi(\beta): \mathbb{Z}^2 \to (\mathbb{Z}^2)^*$ nella base $e_1^*, e_2^*$.
3. Per gruppi abeliani $N$ e $P$ e $n \geq 1$, dimostra che $\operatorname{Hom}(\mathbb{Z}/n \otimes N, P) \cong \operatorname{Hom}(N, P[n])$, con $P[n] = \{y \in P : ny = 0\}$.
:::
