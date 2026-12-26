---
title: Esercizi
source: content/A6-modules/06-hom-adjunction/exercises.md
source_hash: "b96bf963"
translator: agent
reviewed_by: ""
---

::: exercise exr:hadj-z6-z4 {level=1}
1. Trova $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6, \mathbb{Z}/4)$ ed elenca le sue applicazioni.
2. Trova l'ordine di $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/12, \mathbb{Z}/18)$ e un'applicazione che lo genera.
3. Scrivi un generatore di $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6, \mathbb{Q}/\mathbb{Z})$.
:::

::: exercise exr:hadj-q-q {level=1}
1. Dimostra che ogni applicazione additiva $f: \mathbb{Q} \to \mathbb{Q}$ è della forma $x \mapsto qx$ con $q = f(1)$, cosicché $\operatorname{End}_{\mathbb{Z}}(\mathbb{Q}) \cong \mathbb{Q}$ come anelli.
2. Dimostra che $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Q}) = 0$ per $n \geq 1$, ma che $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Q}/\mathbb{Z}) \neq 0$.
:::

::: exercise exr:hadj-dual-z3 {level=1}
Sia $A = \mathbb{Z}^2 \oplus \mathbb{Z}/3$.

1. Scrivi una base di $A^*$ e trova $\operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Q}/\mathbb{Z})$. Quale dei due gruppi tiene conto dell'addendo diretto $\mathbb{Z}/3$?
2. Trova l'ordine di $\operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Z}/3)$ e di $\operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Z}/2)$.
:::

::: exercise exr:hadj-end-zn {level=2}
1. Dimostra che $\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/n \oplus \mathbb{Z}/n) \cong M_2(\mathbb{Z}/n)$ come anelli.
2. Trova il numero di automorfismi di $\mathbb{Z}/2 \oplus \mathbb{Z}/2$ e di $\mathbb{Z}/4 \oplus \mathbb{Z}/4$.
:::

::: exercise exr:hadj-diag-112 {level=2}
Sia $A = \operatorname{diag}(1, 1, 2)$ su un campo $k$.

1. Trova i fattori invarianti di $A$ e la dimensione dello spazio delle matrici che commutano con $A$, mediante l'@eq:hadj-commutant.
2. Descrivi direttamente queste matrici e verifica la dimensione.
3. Quali di queste matrici sono polinomi in $A$?
:::

::: exercise exr:hadj-nilpotent {level=2}
Sia $A$ nilpotente con blocchi di Jordan di dimensioni $p_1 \geq \dots \geq p_s$.

1. Dimostra che le matrici che commutano con $A$ formano uno spazio di dimensione $\sum_{i, j} \min(p_i, p_j)$.
2. Sia $q_l$ il numero di $i$ con $p_i \geq l$. Dimostra che questa dimensione è $\sum_l q_l^2$.
3. Trova la dimensione per i blocchi $(3, 2, 1)$ con entrambi i metodi.
:::

::: exercise exr:hadj-compute {level=2 compute=true}
Usa `EliminationDim` e `GcdDim` di `examples/A6/hom`, oppure un programma tuo che segua l'@alg:hadj-commutant-dimension.

1. Dimostra che il commutante di una matrice $6 \times 6$ il cui polinomio caratteristico ha $6$ radici distinte ha dimensione $6$. Verifica con matrici a coefficienti interi casuali.
2. Sia $J = J_2(1) \oplus J_1(1) \oplus J_2(2) \oplus J_1(2)$ e sia $A = PJP^{-1}$ per una matrice a coefficienti interi $P$ di determinante $1$ a tua scelta. Trova la dimensione del commutante di $A$ con entrambi i metodi.
3. Per $A$ come nel punto 2 e $B = \operatorname{diag}(1, 1, 1, 2, 2, 2)$, trova $\dim \{X : XA = BX\}$ con entrambi i metodi.
:::

::: exercise exr:hadj-lean {level=2 lean=true}
In Mathlib, `TensorProduct.lift.equiv σ M N P` è l'isomorfismo tra le applicazioni bilineari `M →ₗ[R] N →ₗ[R] P` e le applicazioni lineari `M ⊗[R] N →ₗ[R] P`, per un omomorfismo di anelli `σ`. Il suo valore su `m ⊗ₜ n` è dato da `TensorProduct.lift.equiv_apply`. Dimostra che le applicazioni lineari uscenti da $M \otimes_R N$ sono le applicazioni bilineari, e che l'applicazione che $f$ determina manda $m \otimes n$ in $f(m)(n)$.

```lean
open scoped TensorProduct

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] :
    (M →ₗ[R] N →ₗ[R] P) ≃ₗ[R] (M ⊗[R] N →ₗ[R] P) :=
  sorry

example (R M N P : Type*) [CommRing R] [AddCommGroup M] [AddCommGroup N] [AddCommGroup P]
    [Module R M] [Module R N] [Module R P] (f : M →ₗ[R] N →ₗ[R] P) (m : M) (n : N) :
    TensorProduct.lift.equiv (RingHom.id R) M N P f (m ⊗ₜ n) = f m n :=
  sorry
```
:::

::: exercise exr:hadj-finite-rank {level=3}
Siano $V$ e $W$ spazi vettoriali su un campo $k$, di dimensione arbitraria.

1. Dimostra che $\theta: V^* \otimes W \to \operatorname{Hom}(V, W)$ del @thm:hadj-dual-tensor è iniettiva, e che la sua immagine è l'insieme delle applicazioni di rango finito.
2. Dimostra che $\theta$ è suriettiva esattamente quando $V$ o $W$ ha dimensione finita.
:::

::: exercise exr:hadj-right-adjunction {level=3}
Sia $M$ un $R$-modulo destro, $N$ un $(R, S)$-bimodulo e $P$ un $S$-modulo destro (@def:lmod-right-module).

1. Dimostra che $\operatorname{Hom}_S(N, P)$ è un $R$-modulo destro con $(gr)(n) = g(rn)$.
2. Dimostra che $f \mapsto \bigl(m \mapsto (n \mapsto f(m \otimes n))\bigr)$ è un isomorfismo $\operatorname{Hom}_S(M \otimes_R N, P) \cong \operatorname{Hom}_R(M, \operatorname{Hom}_S(N, P))$.
3. Deduci che $- \otimes_R N$ trasforma le successioni esatte $M' \to M \to M'' \to 0$ di $R$-moduli destri in successioni esatte, e conserva le somme dirette.
:::

::: exercise exr:hadj-pontryagin {level=3}
Per un gruppo abeliano finito $A$, poni $\widehat{A} = \operatorname{Hom}_{\mathbb{Z}}(A, \mathbb{Q}/\mathbb{Z})$.

1. Dimostra che $\widehat{A} \cong A$.
2. Dimostra che per ogni $a \neq 0$ in $A$ esiste $\chi \in \widehat{A}$ con $\chi(a) \neq 0$.
3. Dimostra che $\mathrm{ev}: A \to \widehat{\widehat{A}}$, $\mathrm{ev}(a)(\chi) = \chi(a)$, è un isomorfismo. Per un omomorfismo $f: A \to B$, poni $\widehat{f}: \widehat{B} \to \widehat{A}$ dato da $\chi \mapsto \chi f$. Dimostra che $\mathrm{ev}_B(f(a)) = \mathrm{ev}_A(a)\, \widehat{f}$, come nel punto 1 della @prop:hadj-double-dual.
:::

::: exercise exr:hadj-frobenius1910 {level=4 source=frobenius1910}
Frobenius contò le matrici che commutano con una data matrice [@frobenius1910]. Sia $A$ una matrice $n \times n$ su un campo $k$, con fattori invarianti $d_1 \mid \dots \mid d_s$.

1. Dimostra che il commutante di $A$ ha dimensione $n$ esattamente quando $s = 1$.
2. Sia $k$ algebricamente chiuso e per ogni autovalore $\lambda$ abbia $A$ blocchi di Jordan di dimensioni $p_1(\lambda), p_2(\lambda), \dots$. Dimostra che il commutante ha dimensione $\sum_{\lambda} \sum_{i, j} \min\bigl(p_i(\lambda), p_j(\lambda)\bigr)$.
3. Supponi che $Y$ commuti con ogni matrice che commuta con $A$. Dimostra che $Y$ è un polinomio in $A$.
:::

::: exercise exr:hadj-kan1958 {level=4 source=kan1958}
Kan dimostrò che un aggiunto sinistro è unico a meno di isomorfismo [@kan1958]. Questo esercizio lo dimostra per l'aggiunzione del @thm:hadj-adjunction.

1. Siano $X$ e $Y$ due $S$-moduli sinistri e siano $\beta_P: \operatorname{Hom}_S(X, P) \to \operatorname{Hom}_S(Y, P)$ biiezioni, una per ogni $S$-modulo sinistro $P$, tali che $\beta_{P'}(vf) = v\,\beta_P(f)$ per ogni $v: P \to P'$. Dimostra che $\beta_P = u^*$ con $u = \beta_X(1_X)$, e che $u: Y \to X$ è un isomorfismo.
2. Sia $M$ un $(S, R)$-bimodulo e $N$ un $R$-modulo sinistro. Sia $T$ un $S$-modulo sinistro con biiezioni $\alpha_P: \operatorname{Hom}_S(T, P) \to \operatorname{Hom}_R(N, \operatorname{Hom}_S(M, P))$ tali che $\alpha_{P'}(vf) = v_*\, \alpha_P(f)$. Dimostra che $T \cong M \otimes_R N$.
:::
