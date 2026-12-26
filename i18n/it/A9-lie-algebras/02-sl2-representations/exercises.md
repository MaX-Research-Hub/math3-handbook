---
title: Esercizi
source: content/A9-lie-algebras/02-sl2-representations/exercises.md
source_hash: "d3cefc44"
translator: agent
reviewed_by: ""
---

Tutti i moduli sono su $\mathfrak{sl}_2(\mathbb{C})$ e di dimensione finita, a meno che l'esercizio non dica altrimenti.

::: exercise exr:sltw-v3-matrices {level=1}
Scrivi le matrici di $e$, $h$ e $f$ su $V(3)$ nella base standard. Verifica $[e, f] = h$ con esse.
:::

::: exercise exr:sltw-weights-of-tensor {level=1}
Trova i pesi di $V(2) \otimes V(1)$ con le loro molteplicità. Quali moduli irriducibili vi compaiono?
:::

::: exercise exr:sltw-adjoint {level=1}
Parti dal vettore primitivo $v_0 = e$ del modulo aggiunto di $\mathfrak{sl}_2$. Calcola $v_1$ e $v_2$ come nel @thm:sltw-classification, e dai un isomorfismo da $V(2)$ al modulo aggiunto.
:::

::: exercise exr:sltw-read-multiplicities {level=1}
Un modulo ha le molteplicità $n_0 = 3$, $n_1 = 2$, $n_2 = 2$, $n_3 = 2$, $n_4 = 1$, e $n_\lambda = 0$ per $\lambda \ge 5$. Trova i suoi addendi e la sua dimensione.
:::

::: exercise exr:sltw-commutation {level=2}
Questo esercizio è la controparte del @lem:sltw-commutation.

1. Dimostra $[h, e^k] = 2ke^k$ e $[f, e^k] = -ke^{k-1}(h + k - 1)$ per $k \ge 1$, su ogni modulo, facendo passare $f$ attraverso un fattore $e$ alla volta.
2. Sia $v$ un vettore primitivo di peso $\lambda$. Trova lo scalare $s$ tale che $e^kf^kv = sv$.
:::

::: exercise exr:sltw-c-scalar {level=2}
Dimostra la @prop:sltw-c-scalar senza il lemma di Schur: calcola $cv_i$ per ogni vettore della base standard usando l'@eq:sltw-action. Poi trova la traccia di $c$ su $V(m)$.
:::

::: exercise exr:sltw-count {level=2}
Sia $V$ un modulo. Dai una seconda dimostrazione del @cor:sltw-count che conti i vettori primitivi.

1. Dimostra che il numero di addendi irriducibili di $V$ è $\dim \ker e$.
2. Dimostra che $e : V_\lambda \to V_{\lambda+2}$ è suriettiva per ogni intero $\lambda \ge -1$.
3. Deduci che $\dim \ker e = \dim V_0 + \dim V_1$.
:::

::: exercise exr:sltw-square-of-v2 {level=2}
1. Dimostra che $S^2V(2) \cong V(4) \oplus V(0)$ e $\Lambda^2V(2) \cong V(2)$.
2. Trova un vettore primitivo di peso $0$ in $S^2V(2)$. Dove hai già visto questa espressione, se $v_0, v_1, v_2$ si leggono come coefficienti di un polinomio di secondo grado?
:::

::: exercise exr:sltw-sl3 {level=2}
Dimostra di nuovo la @prop:sltw-sl3-restrictions, senza la Sezione 2.7.

1. Siano $u_1, \dots, u_r$ vettori primitivi linearmente indipendenti in un modulo $V$. Dimostra che la somma dei sottomoduli che generano è diretta.
2. Trova vettori primitivi linearmente indipendenti in $\mathfrak{sl}_3$ per le due terne, e somma le dimensioni.
:::

::: exercise exr:sltw-dual {level=2}
Siano $\varphi_0, \dots, \varphi_m$ la base duale della base standard di $V(m)$. Calcola $e$, $h$ e $f$ sulle $\varphi_i$ in $V(m)^*$. Poi trova un isomorfismo $V(m) \to V(m)^*$.
:::

::: exercise exr:sltw-triple-product {level=2 compute=true}
Usa l'@alg:sltw-decompose per decomporre $V(4) \otimes V(3) \otimes V(2)$ in moduli irriducibili. Verifica la dimensione, e verifica il conteggio con il @cor:sltw-count.
:::

::: exercise exr:sltw-lean {level=2 lean=true}
In Mathlib, `IsSl2Triple h e f` è una terna sl2, e `t.HasPrimitiveVectorWith v μ` dice che $v$ è un vettore primitivo di peso $\mu$. Dimostra che $\mu$ è un numero naturale.

```lean
import Mathlib.Algebra.Lie.Sl2

example (K L V : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [AddCommGroup V] [Module K V] [LieRingModule L V] [LieModule K L V]
    [FiniteDimensional K V] {h e f : L} (t : IsSl2Triple h e f) (v : V) (μ : K)
    (P : t.HasPrimitiveVectorWith v μ) : ∃ n : ℕ, μ = n := by
  sorry
```
:::

::: exercise exr:sltw-clebsch-gordan-vectors {level=3}
Dimostra di nuovo il @thm:sltw-clebsch-gordan, con i vettori primitivi e senza la Sezione 2.7. Sia $m \ge n \ge 0$, e siano $v_i$ e $w_j$ le basi standard.

1. Per $0 \le s \le n$, trova tutti gli $u_s = \sum_{i=0}^{s} c_i\, v_i \otimes w_{s-i}$ con $eu_s = 0$.
2. Dimostra che $u_0, \dots, u_n$ generano sottomoduli la cui somma è diretta e coincide con tutto $V(m) \otimes V(n)$.
3. Scrivi esplicitamente $u_1$ per $V(3) \otimes V(2)$.
:::

::: exercise exr:sltw-second-proof {level=3}
Dimostra la @prop:sltw-complete-reducibility con il metodo usato nel Capitolo 5. Sia $W$ un sottomodulo di $V$.

1. Sia $W$ irriducibile con $\dim V = \dim W + 1$. Dimostra che $W$ ammette un complemento. Suggerimento: se $W \not\cong V(0)$, usa $c$.
2. Dimostra la stessa cosa per ogni sottomodulo $W$ con $\dim V = \dim W + 1$, per induzione su $\dim W$.
3. Per ogni $W \ne 0$, fai agire $\mathfrak{sl}_2$ sulle applicazioni lineari $V \to W$ ponendo $(z\varphi)(v) = z\varphi(v) - \varphi(zv)$. Applica il punto 2 alle applicazioni che sono uno scalare su $W$, e trova un complemento di $W$.
:::

::: exercise exr:sltw-char-three {level=3}
Sia $K$ un campo di caratteristica $3$, e sia $V$ il modulo dei polinomi cubici in $x$ e $y$ su $\mathfrak{sl}_2(K)$.

1. Dimostra che $T = \langle x^3, y^3 \rangle$ non ha un complemento che sia sottomodulo. Quindi $V$ non è semisemplice.
2. Trova tutti i sottomoduli di $V$.
:::

::: exercise exr:sltw-verma {level=3}
Sia $M_\lambda$ il modulo della @prop:sltw-infinite per $\lambda \in \mathbb{C}$.

1. Dimostra che $c$ è lo scalare $\lambda(\lambda + 2)/2$ su $M_\lambda$.
2. Sia $m \ge 0$ un intero. Dimostra che $N = \langle v_{m+1}, v_{m+2}, \dots \rangle$ è l'unico sottomodulo di $M_m$ diverso da $0$ e $M_m$, e che $N \cong M_{-m-2}$.
3. Dimostra che $M_\lambda$ e $M_\mu$ non sono isomorfi per $\lambda \ne \mu$. Quali di essi hanno lo stesso scalare $c$?
:::

::: exercise exr:sltw-partitions-in-a-box {level=4 source=stanley1980}
Fai agire $f$ sui prodotti $v_\pi$ in $S^aV(b)$, dove $\pi$ varia tra le partizioni con al più $a$ parti, ciascuna al più $b$. Sia $P_s$ l'insieme di quelle di grandezza $s$, e $p(s)$ il numero dei suoi elementi.

1. Dimostra che $fv_\pi$ è una somma dei $v_{\pi'}$ con coefficienti interi positivi, sulle $\pi'$ il cui diagramma è quello di $\pi$ con una casella in più. Trova i coefficienti.
2. Sia $2s < ab$. Dimostra che $f$ è iniettiva sul sottospazio generato dai $v_\pi$ con $\pi \in P_s$. Quindi $p(s) \le p(s + 1)$.
3. Deduci che per $2s < ab$ esiste un'applicazione iniettiva $P_s \to P_{s+1}$ che aggiunge una casella a ogni partizione.
4. Dimostra che un'anticatena di partizioni nella scatola ha al più $p(\lfloor ab/2 \rfloor)$ elementi.
:::

::: exercise exr:sltw-spin {level=4 source=hall2015}
Sia $\mathfrak{su}_2$ l'algebra di Lie reale delle matrici complesse $z$ di ordine $2$ con $z^* = -z$ e traccia $0$, con la base $u_1, u_2, u_3$ dell'@exr:lalg-su2. In fisica si usa $J_k = iu_k$.

1. Dimostra che uno spazio vettoriale complesso con un'azione di $\mathfrak{su}_2$ tramite applicazioni lineari complesse è la stessa cosa di un modulo su $\mathfrak{sl}_2(\mathbb{C})$. Deduci che $\mathfrak{su}_2$ ha un modulo complesso irriducibile per ogni dimensione $2j + 1$ con $j = 0, \tfrac12, 1, \tfrac32, \dots$. Il numero $j$ è lo spin.
2. Dimostra che $J_3 = \tfrac12 h$ e $J_1^2 + J_2^2 + J_3^2 = \tfrac12 c$. Trova i loro autovalori per spin $j$.
3. Due particelle di spin $\tfrac12$ hanno spazio degli stati $V(1) \otimes V(1)$. Quali spin totali compaiono?
4. Dimostra che $e^{2\pi u_3}$ agisce su $V(m)$ come $(-1)^m$. Che cosa succede a una particella di spin $\tfrac12$ dopo un giro completo?
:::
