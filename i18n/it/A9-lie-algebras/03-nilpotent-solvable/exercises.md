---
title: Esercizi
source: content/A9-lie-algebras/03-nilpotent-solvable/exercises.md
source_hash: "7b45b5cc"
translator: agent
reviewed_by: ""
---

::: exercise exr:nsol-derived-b3 {level=1}
Trova una base di ogni termine della serie derivata di $\mathfrak{b}_3$. Verifica che le dimensioni siano $6, 3, 1, 0$, come nell'@ex:nsol-b3-derived. Quali termini sono abeliani?
:::

::: exercise exr:nsol-lower-central-n4 {level=1}
Trova una base di ogni termine della serie centrale discendente di $\mathfrak{n}_4$, e verifica che le dimensioni siano $6, 3, 1, 0$. Poi trova la serie derivata di $\mathfrak{n}_4$ e confronta.
:::

::: exercise exr:nsol-b2 {level=1}
Sia $L = \mathfrak{b}_2$, con base $E_{11}, E_{12}, E_{22}$.

1. Trova la serie derivata e la serie centrale discendente di $L$. Concludi che $L$ è risolubile e non nilpotente.
2. Trova la matrice di $\operatorname{ad} E_{11}$ in questa base. $E_{11}$ è ad-nilpotente? Spiega come ciò sia coerente con il @thm:nsol-engel.
:::

::: exercise exr:nsol-ad-h {level=1}
In $\mathfrak{sl}_2$ con la base $e, h, f$, scrivi le matrici di $\operatorname{ad} e$, $\operatorname{ad} h$ e $\operatorname{ad} f$. Quali tra $e$, $h$ e $f$ sono ad-nilpotenti? Usa il @thm:nsol-engel per dimostrare di nuovo che $\mathfrak{sl}_2$ non è nilpotente quando $k$ ha caratteristica $0$.
:::

::: exercise exr:nsol-solvable-closed {level=2}
Questo esercizio è l'analogo della @prop:nsol-solvable-closed per le algebre nilpotenti. Sia $L$ un'algebra di Lie.

1. Dimostra che $K^i \subseteq L^i$ per una sottoalgebra $K$, e che $\pi(L^i) = \pi(L)^i$ per un omomorfismo $\pi$. Concludi che le sottoalgebre e i quozienti di un'algebra nilpotente sono nilpotenti.
2. Dimostra che il punto 3 della @prop:nsol-solvable-closed non vale per le algebre nilpotenti: in $\mathfrak{b}_2$, l'ideale $J = kE_{12}$ e il quoziente $\mathfrak{b}_2/J$ sono nilpotenti.
3. Sia $L = \mathfrak{b}_2$. Trova tutti gli ideali $J$ di $L$ con $J \subseteq Z(L)$. Verifica che $L/J$ non è nilpotente per ciascuno di essi, come richiede la @prop:nsol-center.
:::

::: exercise exr:nsol-center {level=2}
1. Dimostra che $Z(\mathfrak{n}_n) = kE_{1n}$ per $n \ge 2$.
2. Dimostra che $Z(\mathfrak{b}_n) = kI$ per $n \ge 2$.
3. Dimostra che il viceversa del punto 1 della @prop:nsol-center non vale: trova un'algebra di Lie $L$ con $Z(L) \ne 0$ che non è nilpotente.
4. Dimostra che l'ultimo termine non nullo della serie centrale discendente di $\mathfrak{n}_n$ è $Z(\mathfrak{n}_n)$. Dimostra che ciò non vale per $\mathfrak{n}_3 \oplus k$, la somma di $\mathfrak{n}_3$ e una retta centrale.
:::

::: exercise exr:nsol-ad-of-nilpotent {level=2}
Il @lem:nsol-ad-of-nilpotent dimostra che $(\operatorname{ad} x)^{2n-1} = 0$ quando $x$ è una matrice $n \times n$ con $x^n = 0$. Questo esercizio dimostra che l'esponente $2n - 1$ non si può rendere più piccolo.

1. Sia $x = E_{12} + E_{23}$ in $\mathfrak{gl}_3$ su $\mathbb{Q}$. Dimostra che $(\operatorname{ad} x)^4 E_{31} = 6E_{13}$. Concludi che il più piccolo $k$ con $(\operatorname{ad} x)^k = 0$ è $5$.
2. Sia $x$ la matrice $n \times n$ con $1$ nelle posizioni $(i, i+1)$ e $0$ altrove. Dimostra che $(\operatorname{ad} x)^{2n-2} E_{n1} = (-1)^{n-1} \binom{2n-2}{n-1} E_{1n}$.
:::

::: exercise exr:nsol-sl2-nilpotent-basis {level=2}
Sia $k$ di caratteristica $0$. Sia $h_i = E_{ii} - E_{i+1,i+1}$ in $\mathfrak{sl}_n$, per $1 \le i \le n - 1$.

1. Dimostra che le matrici $E_{ij}$ con $i \ne j$, insieme alle matrici $h_i + E_{i,i+1} - E_{i+1,i}$, formano una base di $\mathfrak{sl}_n$ costituita da matrici nilpotenti. Per $n = 2$ questa è la base $e, f, h + e - f$ dell'@ex:nsol-sl2-nilpotent-basis.
2. Dimostra che $\mathfrak{sl}_n$ non è nilpotente per $n \ge 2$, e trova un suo elemento che non è ad-nilpotente.
3. Dimostra che $\mathfrak{gl}_n$ non ammette una base di matrici nilpotenti.
:::

::: exercise exr:nsol-irreducible-one {level=2}
Sia $k = \mathbb{C}$ e $L = \mathfrak{b}_2$.

1. Sia $V$ un modulo di dimensione $1$ su $L$. Dimostra che $E_{12}$ agisce su $V$ come $0$. Dimostra che ogni coppia di numeri $(a, b)$ determina un tale modulo, con $E_{11}$ che agisce come $a$ e $E_{22}$ che agisce come $b$.
2. Usa il @cor:nsol-irreducible-one per dimostrare che ogni modulo irriducibile di dimensione finita è uno di questi.
3. Dimostra che il modulo naturale $\mathbb{C}^2$ non è irriducibile, e che non è una somma diretta di due sottomoduli di dimensione $1$.
:::

::: exercise exr:nsol-dim-three-series {level=2}
Per ogni algebra nell'elenco della @prop:nsol-dim-three, trova le dimensioni della serie derivata, della serie centrale discendente e del centro. Quali algebre sono risolubili, e quali sono nilpotenti?
:::

::: exercise exr:nsol-compute-series {level=2 compute=true}
Usa le funzioni Go `DerivedSeries`, `LowerCentralSeries`, `Borel` e `StrictUpper` dell'@alg:nsol-derived-series e dell'@alg:nsol-lower-central. Trova le dimensioni delle due serie di $\mathfrak{b}_n$ e di $\mathfrak{n}_n$ per $n = 3, 4, 5, 6$. Verifica la tabella della @fig:nsol-series-table. Qui la lunghezza derivata di $L$ è il più piccolo $d$ con $L^{(d)} = 0$, e la lunghezza centrale è il più piccolo $c$ con $L^c = 0$. Per quali $n$ la lunghezza derivata di $\mathfrak{n}_n$ è minore della sua lunghezza centrale?
:::

::: exercise exr:nsol-lean {level=2 lean=true}
In Mathlib, `LieAlgebra.ad K L x` è l'applicazione $\operatorname{ad} x$, e `LieRing.IsNilpotent L` afferma che $L$ è nilpotente. Dimostra la direzione difficile del @thm:nsol-engel in questa forma con `LieAlgebra.isNilpotent_iff_forall`.

```lean
import Mathlib

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] [FiniteDimensional K L]
    (h : ∀ x : L, IsNilpotent (LieAlgebra.ad K L x)) : LieRing.IsNilpotent L := by
  sorry
```
:::

::: exercise exr:nsol-engel-common {level=3}
Questo esercizio fornisce una seconda dimostrazione del @thm:nsol-engel-common, mediante una catena di sottoalgebre. Sia $L \subseteq \mathfrak{gl}(V)$ un'algebra di Lie di applicazioni nilpotenti, con $V \ne 0$, e usa l'induzione su $\dim L$.

1. Sia $K$ una sottoalgebra con $K \ne L$. Dimostra che esiste un $y \in L$ con $y \notin K$ tale che $[y, K] \subseteq K$. Suggerimento: applica il teorema all'immagine di $K$ in $\mathfrak{gl}(L/K)$.
2. Costruisci sottoalgebre $0 = K_0 \subset K_1 \subset \dots \subset K_m = L$ con $\dim K_i = i$ e ogni $K_i$ ideale di $K_{i+1}$.
3. Sia $W_i$ l'insieme dei $v \in V$ tali che $av = 0$ per ogni $a \in K_i$. Dimostra che $W_i \ne 0$ per ogni $i$.
:::

::: exercise exr:nsol-invariance {level=3}
Sia $k$ algebricamente chiuso di caratteristica $p > 0$, e sia $V$ di dimensione $n < p$.

1. Dimostra che il @lem:nsol-invariance vale per ogni sottoalgebra $L$ di $\mathfrak{gl}(V)$.
2. Dimostra che ogni sottoalgebra risolubile di $\mathfrak{gl}(V)$ ha un autovettore comune, come nel @thm:nsol-lie.
3. Usa la @prop:nsol-char-p per dimostrare che l'ipotesi $n < p$ non si può sostituire con $n \le p$.
:::

::: exercise exr:nsol-char-p {level=3}
Sia $k$ di caratteristica $p > 0$, e siano $x$ e $y$ le applicazioni di $k^p$ della @prop:nsol-char-p.

1. Per $p = 5$, trova tutti gli autovettori di $x$ e tutti gli autovettori di $y$ su $\mathbb{F}_5$. Verifica che nessuno è comune.
2. Dimostra che $k^p$ è un modulo irriducibile sul sottospazio $L$ generato da $x$ e $y$. Quindi la conclusione del @cor:nsol-irreducible-one non vale in caratteristica $p$.
3. Ora siano $x, y \in \mathfrak{gl}_n(\mathbb{C})$ con $[y, x] = x$. Dimostra che $[y, x^j] = jx^j$ e che $\operatorname{tr}(x^j) = 0$ per ogni $j \ge 1$. Deduci che $x$ è nilpotente. Perché questo ragionamento non funziona per l'applicazione $x$ del punto 2?
:::

::: exercise exr:nsol-no-abelian {level=3}
Sia $L \ne 0$ un'algebra di Lie di dimensione finita.

1. Dimostra che $L$ è semisemplice se e solo se non ha ideali nilpotenti non nulli.
2. In $\mathfrak{b}_2$, dimostra che $N = kE_{12} + kI$ è un ideale nilpotente, e che ogni ideale nilpotente di $\mathfrak{b}_2$ è contenuto in $N$. Confronta $N$ con $\operatorname{Rad} \mathfrak{b}_2$.
:::

::: exercise exr:nsol-weakly-closed {level=4 source=jacobson1962}
Sia $V$ uno spazio vettoriale di dimensione finita su $k$. Un insieme $W$ di applicazioni lineari di $V$ è debolmente chiuso quando per ogni $a, b \in W$ esiste $\gamma \in k$ tale che $ab + \gamma ba \in W$. Per un insieme $S$ di applicazioni, sia $S^*$ l'insieme di tutte le somme di prodotti $s_1 s_2 \cdots s_r$ con $r \ge 1$ e ogni $s_i \in S$. Dimostra il teorema di Jacobson: se $W$ è debolmente chiuso e ogni elemento di $W$ è nilpotente, allora $(W^*)^N = 0$ per un opportuno $N$. Cioè, ogni prodotto di $N$ elementi di $W^*$ è $0$. Deduci il @thm:nsol-engel-common e il @thm:nsol-engel.
:::

::: exercise exr:nsol-vector-fields {level=4 source=hawkins2000}
Un campo vettoriale polinomiale sulla retta è $p\,\partial$, con $p \in \mathbb{C}[x]$ e $\partial = d/dx$. La parentesi è $[p\,\partial, q\,\partial] = (pq' - p'q)\,\partial$.

1. Dimostra che questa parentesi rende i campi vettoriali un'algebra di Lie di dimensione infinita.
2. Dimostra che $e = \partial$, $h = -2x\,\partial$ e $f = -x^2\,\partial$ generano una copia di $\mathfrak{sl}_2$.
3. Dimostra il risultato di Lie: ogni sottoalgebra di dimensione finita ha dimensione al più $3$. Suggerimento: guarda i gradi dei polinomi $p$ in una sottoalgebra.
:::
