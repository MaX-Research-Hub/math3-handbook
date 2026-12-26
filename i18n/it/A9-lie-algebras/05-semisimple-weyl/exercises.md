---
title: Esercizi
source: content/A9-lie-algebras/05-semisimple-weyl/exercises.md
source_hash: "d088296b"
translator: agent
reviewed_by: ""
---

Se un esercizio non dice altrimenti, $L$ è un'algebra di Lie semisemplice su $\mathbb{C}$ e i moduli hanno dimensione finita.

::: exercise exr:ssla-parts {level=1}
Trova la decomposizione di Jordan astratta di
$$ x = \begin{bmatrix} 3 & 1 & 0 \\ -1 & 1 & 0 \\ 0 & 0 & -4 \end{bmatrix} \in \mathfrak{sl}_3(\mathbb{C}) $$
e gli autovalori di $\operatorname{ad} x$.
:::

::: exercise exr:ssla-casimir-c2 {level=1}
Calcola l'elemento di Casimir di $\operatorname{tr}(xy)$ su $\mathbb{C}^2$ dalla base $e + f$, $h$, $e - f$ di $\mathfrak{sl}_2$. Verifica che è $\tfrac32I$.
:::

::: exercise exr:ssla-line-e {level=1}
Trova tutti i sottomoduli di $\mathbb{C}^2$ per $\mathbb{C}e$, per $\mathfrak{b}_2$ e per $\mathfrak{sl}_2$. In ogni caso, quali hanno un complemento?
:::

::: exercise exr:ssla-cube {level=1}
Scrivi $V(1) \otimes V(1) \otimes V(1)$ come somma diretta di moduli $V(m)$ di $\mathfrak{sl}_2$. Quali sono gli autovalori di $ef + \tfrac12h^2 + fe$ su di esso?
:::

::: exercise exr:ssla-derivation-parts {level=2}
Dimostra di nuovo il @lem:ssla-derivation-parts. Sia $b : L \otimes L \to L$ l'applicazione lineare tale che $b(x \otimes y) = [x, y]$. Dimostra che $D$ è una derivazione esattamente quando $Db = bD'$ con $D' = D \otimes 1 + 1 \otimes D$. Trova le parti di $D'$.
:::

::: exercise exr:ssla-casimir-commutes {level=2}
Dimostra di nuovo la @prop:ssla-casimir-commutes. Sia $\beta$ non degenere, simmetrica e invariante su un'algebra di Lie $L$ su un campo $k$. Usa l'isomorfismo $L \otimes L \to \operatorname{End}(L)$ che manda $u \otimes v$ in $z \mapsto \beta(v, z)u$. Quale elemento va in $\operatorname{id}$?
:::

::: exercise exr:ssla-casimir-scalar {level=2}
Sia $L$ semplice e sia $V$ un modulo irriducibile non banale.

1. Dimostra che $\beta_V = j\kappa$ per un numero $j \neq 0$.
2. Dimostra che $c_\kappa$ agisce su $V$ come $j\dim L/\dim V$. Trova $j$ per $V(m)$.
:::

::: exercise exr:ssla-sl-n {level=2}
Dimostra che l'elemento di Casimir di $\operatorname{tr}(xy)$ su $\mathfrak{sl}_n$ agisce su $\mathbb{C}^n$ come $(n^2 - 1)/n$, con un calcolo con le unità matriciali. Quindi è $8/3$ per $n = 3$.
:::

::: exercise exr:ssla-codim-one {level=2}
Sia $V$ un $L$-modulo e $W$ un sottomodulo di codimensione $1$. Dimostra di nuovo il @lem:ssla-codim-one per induzione su $\dim V$. Passa a un'azione fedele e usa $V = \ker c^N \oplus \operatorname{im} c^N$ con $c = c_V$ e $N = \dim V$.
:::

::: exercise exr:ssla-converse {level=2}
Sia $L \neq 0$ un'algebra di Lie qualsiasi di dimensione finita su $\mathbb{C}$ tale che ogni sottomodulo di ogni modulo ammette un complemento. Dimostra che $L$ è semisemplice.
:::

::: exercise exr:ssla-compute-sl3 {level=2 compute=true}
Usa le funzioni Go `Gram`, `Dual` e `Casimir` per calcolare l'elemento di Casimir di $\mathfrak{sl}_3$ con la forma di traccia di $\mathbb{C}^3$. Verifica lo scalare $8/3$ su $\mathbb{C}^3$ e lo scalare $6$ sul modulo aggiunto.
:::

::: exercise exr:ssla-lean {level=2 lean=true}
Dimostra in Lean che un operatore su uno spazio di dimensione finita su un campo perfetto è la somma di un operatore semisemplice e di un operatore nilpotente che commutano. Usa `Module.End.exists_isNilpotent_isSemisimple`.

```lean
import Mathlib

example (K V : Type*) [Field K] [PerfectField K] [AddCommGroup V] [Module K V]
    [FiniteDimensional K V] (f : Module.End K V) :
    ∃ s n : Module.End K V, s.IsSemisimple ∧ IsNilpotent n ∧ Commute s n ∧ f = s + n := by
  sorry
```
:::

::: exercise exr:ssla-weyl {level=3}
Dimostra il @thm:ssla-weyl dalla @prop:ssla-whitehead. Per un sottomodulo $W \subseteq V$, prendi una proiezione lineare $\pi$ di $V$ su $W$. Studia le applicazioni $x\pi$ in $\operatorname{Hom}(V, W)$.
:::

::: exercise exr:ssla-preserve-jordan {level=3}
Dimostra il @thm:ssla-preserve-jordan senza la @prop:ssla-parts-in-l. Sia $\varphi(x) = s + n$ la decomposizione dell'operatore $\varphi(x)$. Dimostra che $s - \varphi(x_s)$ commuta con $\varphi(L)$ e studialo sui sottomoduli irriducibili.
:::

::: exercise exr:ssla-whitehead {level=3}
Dimostra la @prop:ssla-whitehead senza il @lem:ssla-codim-one.

1. Sia $V$ fedele e irriducibile, con $c_V = \lambda$. Dimostra che $\delta(x) = xv$ per $v = \lambda^{-1}\sum_i x_i\delta(y_i)$.
2. Dimostra la proposizione per ogni $V$ irriducibile, e poi per ogni $V$ per induzione su $\dim V$.
:::

::: exercise exr:ssla-so4 {level=3}
Sia $L = A \times B$ con $A = B = \mathfrak{sl}_2(\mathbb{C})$. Per la @prop:lalg-so4 questa è $\mathfrak{so}_4(\mathbb{C})$. Supponiamo che $(a, b)$ agisca su $V(m) \otimes V(n)$ come $a \otimes 1 + 1 \otimes b$. Dimostra che questi moduli sono irriducibili, che sono a due a due non isomorfi e che ogni $L$-modulo irriducibile è isomorfo a uno di essi.
:::

::: exercise exr:ssla-casimir-waerden {level=4 source=casimirwaerden1935}
Questa è l'idea della prima dimostrazione algebrica, per $\mathfrak{sl}_2(\mathbb{C})$. Non usare la Sezione 5.5, la @prop:sltw-complete-reducibility o l'@exr:sltw-second-proof. Il punto 2 ripete il passo principale della Sezione 2.7, e i punti 1 e 3 sono nuovi. Sia $c = ef + \tfrac12h^2 + fe$ e siano $W \subseteq V$ moduli con $W \cong V(m)$ e $V/W \cong V(n)$.

1. Sia $m \neq n$. Dimostra che $W$ ammette un complemento.
2. Sia $m = n$. Dimostra che $ef^{m+1}v = (m + 1)f^m(h - m)v$ per ogni $v \in V$ con $ev = 0$. Deduci che $h$ è diagonale sull'autospazio generalizzato di $h$ per $m$, e che $W$ ammette un complemento.
3. Dimostra la completa riducibilità per tutti i moduli di $\mathfrak{sl}_2(\mathbb{C})$.
:::

::: exercise exr:ssla-weyl-su2 {level=4 source=weyl1925}
Sia $V$ un modulo di $\mathfrak{sl}_2(\mathbb{C})$. Usa due fatti da [@hall2015]. Esiste una rappresentazione continua $\Phi$ di $G = \operatorname{SU}(2)$ su $V$ con $\Phi(\exp x) = \exp(x_V)$ per $x \in \mathfrak{su}_2$. Esiste un integrale lineare sulle funzioni continue su $G$, con $\int F\,dg \ge 0$ per $F \ge 0$, $\int 1\,dg = 1$ e $\int F(ug)\,dg = \int F(g)\,dg$ per $u \in G$.

1. Dimostra che $V$ ammette un prodotto scalare hermitiano con $\langle \Phi(g)v, \Phi(g)w \rangle = \langle v, w \rangle$ per ogni $g \in G$.
2. Dimostra che ogni $x \in \mathfrak{su}_2$ agisce come un operatore antihermitiano. Deduci il teorema di Weyl per $\mathfrak{sl}_2(\mathbb{C})$.
3. Deduci che $h$ è diagonalizzabile su $V$ con autovalori interi.
:::
