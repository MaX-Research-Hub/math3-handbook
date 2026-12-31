---
title: Esercizi
source: content/G12-lie-groups/03-closed-subgroups/exercises.md
source_hash: "4568de0a"
translator: agent
reviewed_by: ""
---

::: exercise exr:gsub-slopes {level=1}
Trova le chiusure in $T^2 = \mathbb{R}^2/\mathbb{Z}^2$ delle rette per $(0, 0)$ di pendenza $1/2$ e di pendenza $\pi$. Quale di esse è una circonferenza, e quanto è lunga?
:::

::: exercise exr:gsub-stiefel-dimensions {level=1}
Trova le dimensioni di $V_2(\mathbb{R}^4)$ e $V_2(\mathbb{C}^3)$, una volta usando l'@eq:gsub-stiefel e una volta contando le equazioni $A^*A = I$.
:::

::: exercise exr:gsub-su3-so3 {level=1}
Dimostra che $SU(3)/SO(3)$ è una varietà compatta di dimensione $5$. Qual è il suo spazio tangente nel punto base?
:::

::: exercise exr:gsub-stabilizers-so3 {level=1}
Sia $SO(3)$ che agisce su $\mathbb{R}^3$. Trova lo stabilizzatore del vettore $e_3$ e lo stabilizzatore della retta $\mathbb{R}e_3$. Quali varietà sono i due quozienti?
:::

::: exercise exr:gsub-hausdorff {level=2}
Sia $H$ un sottogruppo qualsiasi di un gruppo di Lie $G$. Dimostra che $G/H$ con la topologia quoziente è uno spazio di Hausdorff se e solo se $H$ è chiuso.
:::

::: exercise exr:gsub-connected-quotient {level=2}
Sia $H$ un sottogruppo chiuso di $G$. Dimostra che $G$ è connesso se $H$ e $G/H$ sono connessi. È vero il viceversa?
:::

::: exercise exr:gsub-complex-structures {level=2}
Una struttura complessa su $\mathbb{R}^4$ è un'applicazione lineare $J$ con $J^2 = -I$. Richiediamo che $J$ sia ortogonale. Per ogni $J$ di questo tipo esiste una base $v, Jv, w, Jw$ di $\mathbb{R}^4$, e fissa un'orientazione. Dimostra che lo spazio delle $J$ con l'orientazione di $\mathbb{R}^4$ è diffeomorfo a $S^2$. Qual è lo spazio di tutte le $J$ ortogonali? Suggerimento: considera $J \mapsto Je_1$.
:::

::: exercise exr:gsub-opq-compact {level=2}
Dimostra che $O(p) \times O(q)$ è un sottogruppo compatto massimale di $O(p, q)$, senza usare il @thm:gsub-polar. Suggerimento: un sottogruppo compatto $L \supseteq O(p) \times O(q)$ che contiene $A$ contiene anche la matrice $R = \operatorname{diag}(-I_p, I_q)$, e quindi $B = RA^{-1}RA$. Trova gli autovalori di $B$.
:::

::: exercise exr:gsub-gl-pi1 {level=2}
Trova il gruppo fondamentale della componente dell'identità di $GL(n, \mathbb{R})$ per ogni $n \ge 1$.
:::

::: exercise exr:gsub-frames {level=2}
Sia $T^1S^2$ l'insieme delle coppie $(p, v)$ con $p \in S^2$ e $v$ un vettore tangente unitario in $p$. Dimostra che è una varietà diffeomorfa a $SO(3)$, e che l'applicazione $(p, v) \mapsto p$ non ha una inversa destra continua. Cosa ci dice questo sui campi vettoriali su $S^2$?
:::

::: exercise exr:gsub-so12 {level=2}
Trova le orbite di $SO(1, 2)$ su $\mathbb{R}^{1,2}$ con la forma $x_0^2 - x_1^2 - x_2^2$, e lo stabilizzatore di un punto in ogni orbita. Confronta con le orbite della componente dell'identità.
:::

::: exercise exr:gsub-sp-u {level=3}
Dimostra che $U(n)$, visto come gruppo di matrici reali $2n \times 2n$, è un sottogruppo compatto massimale di $Sp(2n, \mathbb{R})$. Concludi che $Sp(2n, \mathbb{R})$ è connesso, e che $\pi_1(Sp(2n, \mathbb{R})) \cong \mathbb{Z}$. Trova $\dim \mathfrak{p}$.
:::

::: exercise exr:gsub-lagrangian {level=3}
Uno sottospazio lagrangiano di $\mathbb{R}^{2n} = \mathbb{C}^n$ è un sottospazio reale $L$ di dimensione $n$ con $\operatorname{Im}(v^*w) = 0$ per ogni $v, w \in L$. Dimostra che l'insieme $\Lambda(n)$ di questi sottospazi è $U(n)/O(n)$, e che il suo gruppo fondamentale è $\mathbb{Z}$. Suggerimento: $SU(n)/SO(n)$ è semplicemente connesso, e $\det^2$ è definita su $\Lambda(n)$.
:::

::: exercise exr:gsub-transitive-subgroup {level=3}
Siano $H$ e $L$ sottogruppi chiusi di un gruppo compatto $G$, tali che $L$ intersechi ogni classe laterale $gH$. Dimostra che $L/(L \cap H)$ è diffeomorfo a $G/H$. Da' tre esempi in cui $G/H$ è una sfera e $L \ne G$.
:::

::: exercise exr:gsub-sphere-groups {level=4 source=montgomerysamelson1943}
Quali tra i gruppi $SO(n)$, $SU(n)$ e $Sp(n)$ agiscono transitivamente su quali sfere?

1. Consideriamoli che agiscono con matrici su $\mathbb{R}^n$, $\mathbb{C}^n$ e $\mathbb{H}^n$. Per quali $n \ge 1$ l'azione sulla sfera unitaria è transitiva, e quali sono gli stabilizzatori?
2. Trova un'azione transitiva di $Sp(2)$ su $S^4$, e il suo stabilizzatore. Suggerimento: per un vettore unità $v \in \mathbb{H}^2$ considera la matrice $2vv^* - I$.
3. Sia $G$ un gruppo di Lie compatto e connesso che agisce transitivamente su $S^m$ con $m \ge 3$, e sia $H$ uno stabilizzatore. Dimostra che $H$ è connesso e che $\pi_1(H) \cong \pi_1(G)$. Concludi che un toro non può agire transitivamente su una tale sfera.
:::

::: exercise exr:gsub-arcwise {level=4 source=yamabe1950}
Sia $H$ un sottogruppo di un gruppo di Lie $G$ tale che ogni $h \in H$ sia $c(1)$ per una curva liscia $c \colon [0, 1] \to G$ con $c(0) = e$ e valori in $H$. Dimostra che $H$ è un sottogruppo di Lie connesso di $G$. Suggerimento: sia $\mathfrak{h}$ l'insieme dei vettori $c'(0)$ di tutte queste curve. Dimostra che è una subalgebra, e usa la @prop:lgp-subalgebra.
:::

::: exercise exr:gsub-cubic-orbits {level=2 compute=true}
$SL(3, \mathbb{R})$ agisce sulle forme cubiche in $x, y, z$, uno spazio di dimensione $10$. Calcola le dimensioni delle orbite di queste dieci forme: $0$, $x^3$, $x^2y$, $x^3 + y^3$, $xyz$, $x(x^2 + yz)$, $y(x^2 - yz)$, $y^2z - x^3 - x^2z$, $y^2z - x^3$ e $x^3 + y^3 + z^3$. Qual è la dimensione massima che trovi, e perché non può essere maggiore?
:::

::: exercise exr:gsub-lean {level=1 lean=true}
Dimostra in Lean che un sottogruppo aperto di un gruppo topologico è chiuso.

```lean
import Mathlib.Topology.Algebra.Group.Basic

example {G : Type*} [Group G] [TopologicalSpace G] [IsTopologicalGroup G]
    (H : Subgroup G) (h : IsOpen (H : Set G)) : IsClosed (H : Set G) := by
  sorry
```
:::

::: lean exr:gsub-lean
:::
