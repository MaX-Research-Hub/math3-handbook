---
title: Esercizi
source: content/A9-lie-algebras/10-enveloping-pbw/exercises.md
source_hash: "ccd68f00"
translator: agent
reviewed_by: ""
---

::: exercise exr:pbw-ef2 {level=1}
Usa la base PBW di $U(\mathfrak{sl}_2)$ per l'altro ordine $e < h < f$. Scrivi $f^2e$ in essa. Verifica il risultato con l'@eq:pbw-eff.
:::

::: exercise exr:pbw-dims {level=1}
Dimostra che $\dim U_p(\mathfrak{sl}_2)$ vale $1, 4, 10, 20, 35, 56$ per $p = 0, \dots, 5$. Quanti dei $56$ monomi non contengono nessun $h$?
:::

::: exercise exr:pbw-abelian {level=1}
Sia $L$ abeliana. Dimostra a partire dalle definizioni che $U(L) = S(L)$. Viceversa, dimostra che $L$ è abeliana se $U(L)$ è commutativa.
:::

::: exercise exr:pbw-affine {level=2}
Sia $k$ di caratteristica $0$ e sia $L$ con base $x, y$ con $[x, y] = y$. Dimostra che il centro di $U(L)$ è $k$.
:::

::: exercise exr:pbw-weyl-quotient {level=2}
Sia $H$ l'algebra di Heisenberg con base $p, q, z$, $[p, q] = z$ e $z$ centrale. In caratteristica $0$ dimostra che $U(H)/(z - 1) \cong A_1(k)$, con $p \mapsto \partial$ e $q \mapsto x$. Deduci che $z$ agisce su ogni modulo di dimensione finita di $H$ tramite un'applicazione nilpotente, per $k = \mathbb{C}$.
:::

::: exercise exr:pbw-modules {level=2}
1. Dimostra la @prop:pbw-modules senza la proprietà universale: fai agire $T(L)$ su $V$ e dimostra che $J$ agisce come $0$.
2. Sia $V$ un $L$-modulo e $v \in V$. Dimostra che il più piccolo sottomodulo che contiene $v$ è $U(L)v$, e che è isomorfo a $U(L)/I$ per un ideale sinistro $I$. Per $L = \mathfrak{sl}_2(\mathbb{C})$, trova generatori di $I$ per il [[primitive-vector|vettore primitivo]] $v_0$ di $V(1)$.
:::

::: exercise exr:pbw-surjection {level=2}
Sia $A$ un'algebra generata da un sottospazio $V$ con $vw - wv \in k + V$ per ogni $v, w \in V$. Filtra $A$ per la lunghezza dei prodotti di elementi di $V$. Dimostra che $\operatorname{gr} A$ è un quoziente di $S(V)$. Trova $\operatorname{gr} A$ per $A = M_2(k)$ con $V = \mathfrak{sl}_2(k)$, in caratteristica diversa da $2$.
:::

::: exercise exr:pbw-efk {level=2}
Dimostra $[e, f^k] = kf^{k-1}(h - k + 1)$ in $U(\mathfrak{sl}_2)$ senza induzione: prima dimostra che $g(h)f = fg(h - 2)$ per ogni polinomio $g$, poi usa $[e, f^k] = \sum_{i=0}^{k-1} f^i[e, f]f^{k-1-i}$.
:::

::: exercise exr:pbw-e2f {level=2}
1. Dimostra che $U(\mathfrak{sl}_2)$ ha un antiautomorfismo $\tau$ con $\tau(e) = f$, $\tau(f) = e$ e $\tau(h) = h$.
2. Deduci una regola per $e^kf - fe^k$ dall'@exr:pbw-efk, e confronta con l'@eq:pbw-eef.
:::

::: exercise exr:pbw-products {level=2}
Sia $\Delta \colon U(L) \to U(L) \otimes U(L)$ l'omomorfismo con $\Delta(x) = x \otimes 1 + 1 \otimes x$ per $x \in L$.

1. Dimostra che $\Delta$ esiste, e che $u \in U(L)$ agisce su $V \otimes W$ tramite $\Delta(u)$.
2. Trova $\Delta(x^m)$. In caratteristica $0$ siano $x_1, \dots, x_n$ una base di $L$, e poniamo $\Delta'(u) = \Delta(u) - u \otimes 1 - 1 \otimes u$. Dimostra che $\Delta'(u) = 0$ esattamente quando $u \in L$.
:::

::: exercise exr:pbw-compute-sl3 {level=2 compute=true}
Usa le funzioni Go `Count` e `Rewrite`. Trova il numero di monomi ordinati di $U(\mathfrak{sl}_3)$ di grado al più $m = 0, \dots, 4$, e confronta con $\binom{m+8}{8}$. Poi verifica che i due modi di riscrivere $x_ix_jx_l$, prima la coppia a sinistra o prima la coppia a destra, coincidono per tutte le $8^3$ terne di elementi della base.
:::

::: exercise exr:pbw-lean {level=2 lean=true}
In Mathlib la parentesi di un anello associativo diventa disponibile con la riga `attribute [local instance]` qui sotto. Dimostra l'@eq:pbw-iota con `LieHom.map_lie` e `Ring.lie_def`.

```lean
import Mathlib

attribute [local instance 100] LieRing.ofAssociativeRing

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] (x y : L) :
    UniversalEnvelopingAlgebra.ι K ⁅x, y⁆ =
      UniversalEnvelopingAlgebra.ι K x * UniversalEnvelopingAlgebra.ι K y -
        UniversalEnvelopingAlgebra.ι K y * UniversalEnvelopingAlgebra.ι K x := by
  sorry
```
:::

::: exercise exr:pbw-module-on-s {level=3}
1. Per $\mathfrak{sl}_2$ con $f < h < e$, calcola $e \cdot z_f$, $e \cdot z_f^2$ e $h \cdot z_f$ nel modulo del @lem:pbw-module-on-s.
2. Sia $L$ uno spazio vettoriale con una parentesi bilineare alternante. Supponi che un'applicazione bilineare $L \times S(L) \to S(L)$ soddisfi $x \cdot 1 = x$ e $x \cdot (y \cdot s) - y \cdot (x \cdot s) = [x, y] \cdot s$. Dimostra che $L$ è un'algebra di Lie.
:::

::: exercise exr:pbw-center-sl2 {level=3}
Questa è una seconda dimostrazione della @prop:pbw-center-sl2, su un campo qualsiasi di caratteristica $0$. Per $x \in \mathfrak{sl}_2$ sia $D_x$ la derivazione di $S = k[f, h, e]$ con $D_x(y) = [x, y]$ per $y \in \mathfrak{sl}_2$.

1. Dimostra che il termine direttore di un elemento centrale di $U(\mathfrak{sl}_2)$ è annullato da $D_e$ e $D_h$.
2. Dimostra che un polinomio annullato da $D_e$ e $D_h$ è un polinomio in $w = 2fe + \tfrac12h^2$.
3. Deduci che il centro è $k[c]$.
:::

::: exercise exr:pbw-witt {level=3}
Sia $X$ un insieme con $n$ elementi.

1. Una parola si dice primitiva se non è una potenza $v^r$ di una parola più corta, $r \ge 2$. Dimostra che $m\ell_m$ è il numero di parole primitive di lunghezza $m$. Quindi $\ell_m$ le conta a meno di rotazione.
2. Elenca queste classi per $n = 2$ e $m \le 4$, e verifica $2, 1, 2, 3$. Deduci che $\ell_m > 0$ per $n \ge 2$, e che $n^q \equiv n$ modulo $q$ per un primo $q$.
:::

::: exercise exr:pbw-no-zero-divisors {level=3}
Sia $L \neq 0$.

1. Dimostra che gli unici elementi di $U(L)$ con inversa bilatera sono gli scalari non nulli.
2. Dimostra che $U(L)$ non ha divisori dello zero in un secondo modo per $\dim L = n$ finita: ordina i vettori degli esponenti $(a_1, \dots, a_n)$ della base PBW prima per la somma e poi lessicograficamente, e moltiplica i termini maggiori.
:::

::: exercise exr:pbw-poincare {level=4 source=poincare1900a}
Sia $k$ di caratteristica $0$. Un elemento di $T^m(L)$ è simmetrico se è fissato da tutte le permutazioni dei fattori. Sia $\Sigma \subseteq T(L)$ il sottospazio generato dagli elementi simmetrici di ogni grado.

1. Dimostra che $\Sigma$ è generato dalle potenze $x^m$ con $x \in L$.
2. Dimostra che ogni $t \in T(L)$ è congruente modulo $J$ a un elemento di $\Sigma$. Non usare teoremi di questo capitolo.
3. Dimostra con il teorema PBW che questo elemento è unico. Trovalo per $t = ef$ in $T(\mathfrak{sl}_2)$.
:::

::: exercise exr:pbw-witt-construction {level=4 source=witt1937a}
Sia $L$ con una base dotata di un insieme di indici totalmente ordinato, e sia $A$ lo spazio vettoriale con base le sequenze $i_1 \le i_2 \le \dots \le i_p$ di indici, $p \ge 0$. Le chiamiamo crescenti. Questo esercizio dà una seconda dimostrazione del teorema PBW: esiste un'applicazione lineare $\sigma \colon T(L) \to A$ che manda ogni parola crescente nella sua sequenza e soddisfa
$$ \sigma(u \otimes x \otimes y \otimes v) - \sigma(u \otimes y \otimes x \otimes v) = \sigma(u \otimes [x, y] \otimes v) . $$

1. Dimostra che un'applicazione $\sigma$ di questo tipo implica il teorema.
2. Costruisci $\sigma$ per induzione sul grado. Usa che $S_m$ è generato dalle trasposizioni $s_i = (i\ i{+}1)$ con le relazioni $s_i^2 = 1$, $s_is_j = s_js_i$ per $|i - j| \ge 2$, e $s_is_{i+1}s_i = s_{i+1}s_is_{i+1}$.
:::
