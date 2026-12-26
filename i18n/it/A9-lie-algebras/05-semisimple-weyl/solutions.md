---
title: Soluzioni
source: content/A9-lie-algebras/05-semisimple-weyl/solutions.md
source_hash: "b397cd1a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ssla-opening
1. $s = \operatorname{diag}(2, -1, -1)$ e $n = 5E_{23}$. Commutano, poiché $s$ è il numero $-1$ sul sottospazio generato da $e_2$ ed $e_3$.
2. $\det(e - f) = 1 \neq 0$, quindi è diagonalizzabile, con autovalori $\pm i$. Non è nilpotente.
3. $x = I + E_{12}$, con parti $I$ ed $E_{12}$.
:::

::: answer chk:ssla-jordan
1. $\det(h + e) = -1 \neq 0$, quindi $h + e$ è diagonalizzabile. Le parti sono $x_s = h + e$ e $x_n = 0$.
2. $x_s = y_s + z_s$, con le parti prese in $L_1$ e $L_2$. L'applicazione $\operatorname{ad}(y_s + z_s)$ è diagonalizzabile su ciascuno dei due ideali, $\operatorname{ad}(y_n + z_n)$ è nilpotente su ciascuno, e tutte le parentesi tra $L_1$ e $L_2$ sono $0$. L'unicità dà la tesi.
3. $(ax)_s = ax_s$, poiché $ax_s$ e $ax_n$ soddisfano le tre proprietà per $ax$.
:::

::: answer chk:ssla-trace-forms
1. I tre elementi sono ortogonali tra loro e le tracce dei loro quadrati sono $2$, $-2$ e $2$. Quindi la base duale è $\tfrac12(e + f)$, $-\tfrac12(e - f)$, $\tfrac12h$.
2. Sì, poiché $x$ agisce come $0$ su $V \oplus V$ solo se agisce come $0$ su $V$. La traccia è la somma di quelle sui due addendi, quindi $\beta_{V \oplus V} = 2\beta_V$.
3. $-\tfrac12e_1$, $-\tfrac12e_2$, $-\tfrac12e_3$.
:::

::: answer chk:ssla-casimir
1. $\tfrac18m(m + 2) = 3$ dà $m(m + 2) = 24$, quindi $m = 4$.
2. Tutti gli $x_i$ agiscono come $0$, quindi $c_\beta = 0$.
3. $efv_m = 0$, $\tfrac12h^2v_m = \tfrac12m^2v_m$ e $fev_m = fv_{m-1} = mv_m$. La somma è $\tfrac12m(m + 2)v_m$, lo stesso valore di quello su $v_0$.
:::

::: answer chk:ssla-weyl
1. $L' = L/K$ è semisemplice perché $L$ lo è. Quindi la forma di traccia del modulo fedele $V$ è non degenere e l'elemento di Casimir esiste. Inoltre $L = [L, L]$ dà $LV \subseteq W$ e mostra che $X$ è banale.
2. $V = V(1) \oplus U$ con $\dim U = 2$. Quindi $V$ è $V(1) \oplus V(1)$ oppure $V(1) \oplus V(0) \oplus V(0)$.
3. Sì. Se $V = W \oplus U$, l'applicazione quoziente fornisce un isomorfismo da $U$ a $V/W$.
:::

::: answer chk:ssla-consequences
1. Sì. Innanzitutto $x \otimes 1$ e $1 \otimes x$ sono nilpotenti e commutano, quindi la loro somma è nilpotente. Inoltre $x = x_n$ in $\mathfrak{sl}_n$, e il @thm:ssla-preserve-jordan afferma che $x$ agisce come un operatore nilpotente su ogni modulo.
2. $\dim V_3 = 1$ e $\dim V_1 = 3$, quindi $n_3 = 1$ e $n_1 = 2$. Perciò $V \cong V(3) \oplus V(1) \oplus V(1)$.
3. $x(v - v') = 0$ per ogni $x \in L$. Quindi $v - v'$ genera un sottomodulo banale, oppure è $0$. Se $V$ non ha sottomoduli banali diversi da $0$, allora $v$ è unico.
:::

::: answer chk:ssla-limits
1. Sì. Un sottomodulo $W$ è la somma diretta delle sue intersezioni con gli autospazi $V_a$ di $h$. Scegliamo un complemento di $W \cap V_a$ in ogni $V_a$. Ogni sottospazio di $V_a$ è invariante, quindi la somma di questi complementi è un sottomodulo.
2. $e$ manda $X^2 \mapsto 0$, $XY \mapsto X^2$ e $Y^2 \mapsto 2XY = 0$. $f$ manda $X^2 \mapsto 2XY = 0$, $XY \mapsto Y^2$ e $Y^2 \mapsto 0$. Quindi $e = E_{12}$ e $f = E_{32}$.
3. $S = \mathfrak{sl}_n(\mathbb{C})$. Il radicale di $\mathfrak{gl}_n(\mathbb{C})$ è $\mathbb{C}I$, e $\mathfrak{gl}_n = \mathfrak{sl}_n \oplus \mathbb{C}I$.
:::

::: answer chk:ssla-link-a8
1. La proiezione manda $(a, b)$ in $(a, a)$. La sua coniugata tramite lo scambio manda $(a, b)$ in $(b, b)$. La media manda $(a, b)$ in $\tfrac12(a + b, a + b)$ e il suo nucleo è $\mathbb{C}(e_1 - e_2)$.
2. $x = \tfrac12(e - f)$ e $y = -\tfrac{i}{2}(e + f)$. Entrambi sono antihermitiani con traccia $0$, e $x + iy = \tfrac12(e - f) + \tfrac12(e + f) = e$.
3. $\lvert G \rvert = p = 0$ nel campo, quindi non si può dividere per esso.
:::

## Esercizi

::: solution exr:ssla-parts
La matrice $\begin{bmatrix} 3 & 1 \\ -1 & 1 \end{bmatrix}$ ha traccia $4$ e determinante $4$, quindi il suo polinomio caratteristico è $(t - 2)^2$. Poniamo
$$ s = \operatorname{diag}(2, 2, -4), \qquad n = x - s = \begin{bmatrix} 1 & 1 & 0 \\ -1 & -1 & 0 \\ 0 & 0 & 0 \end{bmatrix} . $$
Allora $n^2 = 0$. Inoltre $sn = 2n = ns$ ed $s$ è diagonale. Quindi queste sono le parti di $x$ come matrice. Entrambe hanno traccia $0$, quindi entrambe appartengono a $\mathfrak{sl}_3$, e per la Sezione 5.2 si ha $x_s = s$ e $x_n = n$.

Gli autovalori di $\operatorname{ad} x$ sono quelli di $\operatorname{ad} s$. Sono le differenze di $2, 2, -4$: $0$ quattro volte (due volte da $E_{12}, E_{21}$ e due volte dalle matrici diagonali di traccia $0$), $6$ due volte e $-6$ due volte.
:::

::: solution exr:ssla-casimir-c2
Abbiamo $(e + f)^2 = I$, $h^2 = I$ e $(e - f)^2 = -I$. Quindi le tracce dei quadrati sono $2, 2, -2$. I prodotti di due vettori della base diversi hanno traccia $0$: $(e + f)(e - f) = fe - ef = -h$, e $eh$ e $fh$ hanno diagonale nulla. Quindi la base duale è $\tfrac12(e + f)$, $\tfrac12h$, $-\tfrac12(e - f)$, e
$$ c = \tfrac12(e + f)^2 + \tfrac12h^2 - \tfrac12(e - f)^2 = \tfrac12I + \tfrac12I + \tfrac12I = \tfrac32I . $$
:::

::: solution exr:ssla-line-e
Gli spazi $0$ e $\mathbb{C}^2$ sono sempre sottomoduli, e ciascuno è un complemento dell'altro.

Per $\mathbb{C}e$, una retta che è un sottomodulo consiste di autovettori di $e = E_{12}$. L'unico autovalore è $0$, con autospazio $\mathbb{C}e_1$. Quindi $\mathbb{C}e_1$ è l'unico sottomodulo di dimensione $1$ e non ha complemento.

Per $\mathfrak{b}_2$, ogni sottomodulo è un sottomodulo di $\mathbb{C}e$. La retta $\mathbb{C}e_1$ è invariante per le matrici triangolari superiori. Quindi i sottomoduli sono gli stessi tre, e ancora una volta $\mathbb{C}e_1$ non ha complemento.

Per $\mathfrak{sl}_2$, ogni sottomodulo è ancora un sottomodulo per $\mathbb{C}e$, e la retta $\mathbb{C}e_1$ non è invariante, poiché $fe_1 = e_2$. Quindi gli unici sottomoduli sono $0$ e $\mathbb{C}^2$, ed entrambi hanno un complemento.
:::

::: solution exr:ssla-cube
Su $v_i \otimes v_j \otimes v_k$ l'elemento $h$ ha autovalore $\pm 1 \pm 1 \pm 1$. Quindi gli autovalori sono $3$ e $-3$, ciascuno una volta, e $1$ e $-1$, ciascuno tre volte. Per l'@eq:ssla-multiplicity, $n_3 = 1$ e $n_1 = 3 - 1 = 2$, e tutti gli altri $n_m$ sono $0$. Dunque
$$ V(1) \otimes V(1) \otimes V(1) \cong V(3) \oplus V(1) \oplus V(1) . $$
L'elemento di Casimir è $\tfrac12 \cdot 3 \cdot 5 = \tfrac{15}{2}$ su $V(3)$ e $\tfrac32$ sui due moduli $V(1)$. Ciascun autospazio ha dimensione $4$.
:::

::: solution exr:ssla-derivation-parts
Su $x \otimes y$ l'equazione $Db = bD'$ dice $D[x, y] = [Dx, y] + [x, Dy]$. Quindi vale esattamente quando $D$ è una derivazione.

Sia $S' = D_s \otimes 1 + 1 \otimes D_s$ e $N' = D_n \otimes 1 + 1 \otimes D_n$. Allora $D' = S' + N'$. I tensori degli autovettori di $D_s$ generano $L \otimes L$ e sono autovettori di $S'$, quindi $S'$ è diagonalizzabile. Gli operatori $D_n \otimes 1$ e $1 \otimes D_n$ sono nilpotenti e commutano, quindi $N'$ è nilpotente. $S'$ e $N'$ commutano perché lo fanno $D_s$ e $D_n$. Quindi $S'$ e $N'$ sono le parti di $D'$.

Sia $r = (\dim L)^2$. Per il teorema cinese dei resti esiste un polinomio $p$ tale che $p(t) - a$ sia divisibile per $(t - a)^r$ per ogni autovalore $a$ di $D$ o di $D'$. Sull'autospazio generalizzato di $D$ relativo a $a$, $p(D)$ è il numero $a$. Quindi $p(D) = D_s$ e allo stesso modo $p(D') = S'$.

Da $Db = bD'$ si ha $D^ib = b(D')^i$ per ogni $i$, e quindi $p(D)b = bp(D')$. Questa è $D_sb = bS'$. Per il primo paragrafo, applicato a $D_s$, l'operatore $D_s$ è una derivazione. Dunque $D_n = D - D_s$ è anch'essa una derivazione.
:::

::: solution exr:ssla-casimir-commutes
Sia $\Phi(u \otimes v)$ l'applicazione $z \mapsto \beta(v, z)u$. Poiché $\beta$ è non degenere, $v \mapsto \beta(v, \,\cdot\,)$ è un isomorfismo $L \to L^*$, quindi $\Phi$ è un isomorfismo da $L \otimes L$ a $\operatorname{End}(L)$. L'algebra $L$ agisce su $L \otimes L$ tramite $x(u \otimes v) = [x, u] \otimes v + u \otimes [x, v]$, e su $\operatorname{End}(L)$ tramite $xT = \operatorname{ad} x\, T - T\operatorname{ad} x$.

$\Phi$ rispetta le azioni. L'applicazione $\Phi(x(u \otimes v))$ manda $z$ in $\beta(v, z)[x, u] + \beta([x, v], z)u$. Per l'invarianza $\beta([x, v], z) = -\beta([v, x], z) = -\beta(v, [x, z])$. Quindi l'immagine di $z$ è $[x, \Phi(u \otimes v)(z)] - \Phi(u \otimes v)([x, z])$, che è $(x\Phi(u \otimes v))(z)$.

Sia $q = \sum_i x_i \otimes y_i$. Per l'@eq:ssla-coordinates, $\Phi(q)(z) = \sum_i \beta(y_i, z)x_i = z$. Quindi $q$ va in $\operatorname{id}$. Poiché $x\operatorname{id} = \operatorname{ad} x - \operatorname{ad} x = 0$ e $\Phi$ è iniettiva, $xq = 0$, cioè
$$ \sum_i \left([x, x_i] \otimes y_i + x_i \otimes [x, y_i]\right) = 0 . $$
L'applicazione lineare $L \otimes L \to \operatorname{End}(W)$ che manda $u \otimes v \mapsto u_Wv_W$ trasforma il primo membro in $\sum_i ([x, x_i]y_i + x_i[x, y_i]) = [x_W, c_\beta]$. Quindi questo commutatore è $0$.
:::

::: solution exr:ssla-casimir-scalar
1. La forma di Killing è non degenere, quindi esiste un'applicazione lineare $T : L \to L$ tale che $\beta_V(x, y) = \kappa(Tx, y)$ per ogni $x, y$. Entrambe le forme sono invarianti, quindi
$$ \kappa(T[z, x], y) = \beta_V([z, x], y) = -\beta_V(x, [z, y]) = -\kappa(Tx, [z, y]) = \kappa([z, Tx], y) . $$
Quindi $T$ commuta con ogni $\operatorname{ad} z$. Un autospazio di $T$ è un ideale e non è $0$, quindi è $L$, e $T$ è un numero $j$. Il nucleo dell'azione su $V$ è un ideale e non è $L$, quindi è $0$, e $V$ è fedele. Per la @prop:ssla-trace-nondegenerate, $\beta_V \neq 0$, quindi $j \neq 0$.
2. $c_V = c_{j\kappa} = j^{-1}c_\kappa$. Quindi $c_\kappa = jc_V = j\dim L/\dim V$ su $V$. Per $V(m)$, $\beta_{V(m)} = \tfrac16m(m + 1)(m + 2)\operatorname{tr}(xy)$ e $\kappa = 4\operatorname{tr}(xy)$. Quindi $j = \tfrac1{24}m(m + 1)(m + 2)$. Allora $c_\kappa = j \cdot 3/(m + 1) = \tfrac18m(m + 2)$, come nell'@ex:ssla-casimir-sl2.
:::

::: solution exr:ssla-sl-n
La forma $\operatorname{tr}(xy)$ è non degenere e invariante anche su $\mathfrak{gl}_n$. Lì l'elemento duale di $E_{ij}$ è $E_{ji}$. Quindi l'elemento di Casimir di $\mathfrak{gl}_n$ su $\mathbb{C}^n$ è
$$ \sum_{i,j} E_{ij}E_{ji} = \sum_{i,j} E_{ii} = nI . $$
Ora prendiamo un'altra base di $\mathfrak{gl}_n$: una base $x_1, \dots, x_d$ di $\mathfrak{sl}_n$ e la matrice $I$. Poiché $\operatorname{tr}(xI) = 0$ per $x \in \mathfrak{sl}_n$ e $\operatorname{tr}(I \cdot I) = n$, la base duale è $y_1, \dots, y_d, \tfrac1nI$, dove le $y_i$ sono la base duale in $\mathfrak{sl}_n$. L'elemento di Casimir non dipende dalla base. Quindi $nI = c + \tfrac1nI$, e $c = (n - \tfrac1n)I = \frac{n^2 - 1}{n}I$. Per $n = 3$ si ottiene $\tfrac83I$.
:::

::: solution exr:ssla-codim-one
Come nel testo, $LV \subseteq W$. Se $\dim V = 1$, allora $W = 0$ e $X = V$. Sia $\dim V > 1$ e supponiamo che il lemma valga per tutti i moduli di dimensione minore su tutte le algebre semisemplici. Se $L$ agisce come $0$ su $V$, prendiamo un complemento qualsiasi.

Altrimenti sia $K \neq L$ il nucleo dell'azione. L'algebra $L/K$ è semisemplice e ha gli stessi sottomoduli, quindi possiamo supporre che $V$ sia fedele. Sia $c = c_V$ e $N = \dim V$. Per la decomposizione di uno spazio rispetto a un operatore,
$$ V = V_0 \oplus V_1, \qquad V_0 = \ker c^N, \quad V_1 = \operatorname{im} c^N . $$
Entrambi sono sottomoduli, poiché $c$ commuta con $L$. La traccia di $c$ è $\dim L \neq 0$, quindi $c$ non è nilpotente e $V_1 \neq 0$. Da $cV \subseteq W$ si ricava $V_1 \subseteq W$.

Quindi $V_0 \not\subseteq W$, perché altrimenti $W = V$. Allora $W \cap V_0$ ha codimensione $1$ in $V_0$, e $\dim V_0 < \dim V$. Per induzione $V_0 = (W \cap V_0) \oplus X$ con un sottomodulo banale $X$ di dimensione $1$. Poiché $X \cap W \subseteq X \cap (W \cap V_0) = 0$ e $\dim W + \dim X = \dim V$, si ha $V = W \oplus X$.
:::

::: solution exr:ssla-converse
Per la @prop:nsol-no-abelian basta mostrare che $L$ non ha ideali abeliani $I \neq 0$. Supponiamo che ne abbia uno. Il modulo aggiunto ha il sottomodulo $I$, quindi $L = I \oplus J$ con un sottomodulo $J$ del modulo aggiunto, cioè un ideale. Allora $L/J \cong I$ è abeliano. Sia $\lambda : L \to \mathbb{C}$ un'applicazione lineare con $\lambda(J) = 0$ e $\lambda \neq 0$. Poiché $[L, L] \subseteq J$, si ha $\lambda([x, y]) = 0$ per ogni $x, y$.

Supponiamo che $x \in L$ agisca su $\mathbb{C}^2$ tramite $\lambda(x)E_{12}$. Questi operatori commutano e $[x, y]$ agisce come $0$. Quindi $\mathbb{C}^2$ è un modulo. Per un $x$ con $\lambda(x) = 1$ l'azione è quella di $E_{12}$, quindi $\mathbb{C}e_1$ non ha complemento per l'@ex:ssla-no-complement. Questa è una contraddizione.
:::

::: solution exr:ssla-compute-sl3
Prendiamo `l := algebras.SL(3)` e il modulo `c3 := casimir.Natural(l)`. Allora `q, _ := casimir.Dual(casimir.Gram(c3))` è la matrice della base duale. La matrice `casimir.Casimir(q, c3)` è $\tfrac83$ volte l'identità di ordine $3$. La matrice `casimir.Casimir(q, casimir.Adjoint(l))` è $6$ volte l'identità di ordine $8$. La funzione `casimir.Scalar` verifica entrambi. Il test `TestCasimirSL3` del pacchetto fa lo stesso. Con `casimir.Gram(casimir.Adjoint(l))` come forma, il secondo scalare diventa $1$.
:::

::: solution exr:ssla-lean
```lean
import Mathlib

example (K V : Type*) [Field K] [PerfectField K] [AddCommGroup V] [Module K V]
    [FiniteDimensional K V] (f : Module.End K V) :
    ∃ s n : Module.End K V, s.IsSemisimple ∧ IsNilpotent n ∧ Commute s n ∧ f = s + n := by
  obtain ⟨n, hn, s, hs, hnil, hss, h⟩ := f.exists_isNilpotent_isSemisimple
  refine ⟨s, n, hss, hnil, ?_, h.trans (add_comm n s)⟩
  exact Algebra.commute_of_mem_adjoin_singleton_of_commute hn
    (Algebra.commute_of_mem_adjoin_self hs).symm
```

Il teorema di Mathlib fornisce $n$ e $s$ nell'algebra generata da $f$, con $f = n + s$. Qui `hn` e `hs` dicono che essi appartengono a questa algebra. Un elemento che commuta con $f$ commuta con ogni polinomio in $f$. Usiamo questo fatto due volte: $s$ commuta con $f$, e quindi $s$ commuta con $n$.
:::

::: solution exr:ssla-weyl
Sia $W \subseteq V$ un sottomodulo e $\pi : V \to W$ una proiezione lineare. Lo spazio $\mathcal{W}$ dei $\varphi \in \operatorname{Hom}(V, W)$ con $\varphi|_W = 0$ è un sottomodulo: per $\varphi \in \mathcal{W}$ e $w \in W$, $(x\varphi)(w) = x\varphi(w) - \varphi(xw) = 0$.

Sia $\delta(x) = x\pi$ in $\operatorname{Hom}(V, W)$. Per $w \in W$ si ha $(x\pi)(w) = x\pi(w) - \pi(xw) = xw - xw = 0$. Quindi $\delta$ è un'applicazione lineare $L \to \mathcal{W}$. Poiché $\operatorname{Hom}(V, W)$ è un modulo, $\delta([x, y]) = [x, y]\pi = x(y\pi) - y(x\pi) = x\delta(y) - y\delta(x)$. Per la @prop:ssla-whitehead, per il modulo $\mathcal{W}$ esiste un $\varphi \in \mathcal{W}$ tale che $x\pi = x\varphi$ per ogni $x \in L$.

Sia $\psi = \pi - \varphi$. Allora $x\psi = 0$ per ogni $x$, quindi $\psi : V \to W$ è un omomorfismo di moduli. Inoltre $\psi|_W = \pi|_W - 0 = \operatorname{id}_W$. Dunque $V = W \oplus \ker \psi$ e $\ker \psi$ è un sottomodulo.

Come nel testo, la decomposizione in sottomoduli irriducibili segue per induzione su $\dim V$. Il ragionamento non è circolare, poiché la dimostrazione della @prop:ssla-whitehead utilizza solo il @lem:ssla-codim-one.
:::

::: solution exr:ssla-preserve-jordan
Sia $L' = \varphi(L)$ e sia $\varphi(x) = s + n$ la decomposizione di Jordan-Chevalley su $V$. Per l'@eq:ssla-ad-parts, $\operatorname{ad} s$ e $\operatorname{ad} n$ sono le parti di $\operatorname{ad} \varphi(x)$ su $\mathfrak{gl}(V)$. Sono polinomi in $\operatorname{ad} \varphi(x)$, quindi mandano $L'$ in $L'$. Dunque su $L'$ sono le parti della restrizione di $\operatorname{ad} \varphi(x)$ a $L'$.

Gli operatori $\operatorname{ad} \varphi(x_s)$ e $\operatorname{ad} \varphi(x_n)$ mandano anch'essi $L'$ in $L'$, con la somma $\operatorname{ad} \varphi(x)$. Commutano. Il primo è diagonalizzabile su $L'$, poiché $\varphi$ trasforma una base di autovettori di $\operatorname{ad} x_s$ in autovettori, oppure in $0$, che generano $L'$. Il secondo è nilpotente su $L'$ poiché $\operatorname{ad} x_n$ è nilpotente. Per unicità, $\operatorname{ad} s$ e $\operatorname{ad} \varphi(x_s)$ coincidono su $L'$. Quindi $a = s - \varphi(x_s)$ commuta con $L'$.

Sia $W$ un sottomodulo irriducibile di $V$. L'operatore $s$ è un polinomio in $\varphi(x)$, quindi $aW \subseteq W$. Poiché $a$ commuta con $L'$, ogni autospazio di $a|_W$ è un sottomodulo, e $a|_W$ è uno scalare. La sua traccia è $\operatorname{tr}(\varphi(x)|_W) - \operatorname{tr}(n|_W) - \operatorname{tr}(\varphi(x_s)|_W)$. La prima e la terza traccia sono $0$ perché $L = [L, L]$, e la seconda perché $n$ è nilpotente. Dunque $a|_W = 0$. Per il @thm:ssla-weyl, $V$ è una somma di sottomoduli irriducibili, quindi $a = 0$. Ciò dà $s = \varphi(x_s)$ e $n = \varphi(x) - s = \varphi(x_n)$.
:::

::: solution exr:ssla-whitehead
1. Sia $u = \sum_i x_i\delta(y_i)$ con basi duali rispetto a $\beta_V$, e sia $x \in L$. Usiamo $x\delta(y_i) = \delta([x, y_i]) + y_i\delta(x)$:
$$ xu = \sum_i [x, x_i]\delta(y_i) + \sum_i x_i(x\delta(y_i)) = \sum_i [x, x_i]\delta(y_i) + \sum_i x_i\delta([x, y_i]) + \sum_i x_iy_i\delta(x) . $$
Con $[x, x_i] = \sum_j a_{ij}x_j$ e $[x, y_i] = -\sum_j a_{ji}y_j$, le prime due somme sono $\sum_{i,j} a_{ij}x_j\delta(y_i)$ e $-\sum_{i,j} a_{ji}x_i\delta(y_j)$. Si cancellano. La terza è $c_V\delta(x) = \lambda\delta(x)$. Per la @prop:ssla-casimir-scalar, $\lambda = \dim L/\dim V \neq 0$. Quindi $\delta(x) = x(\lambda^{-1}u)$.
2. Sia $V$ irriducibile. Se $V$ è banale, allora $\delta([x, y]) = 0$ per ogni $x, y$. Poiché $L = [L, L]$, si ha $\delta = 0$, e $v = 0$ funziona.

Sia ora $V$ irriducibile e non banale, e sia $K$ il nucleo dell'azione. Per il @lem:kill-split, $L = K \oplus K^{\perp}$ con ideali $K$ e $K^{\perp}$, e $L' = K^{\perp}$ è semisemplice. $V$ è un modulo irriducibile fedele di $L'$. Per il punto 1 esiste un $v \in V$ tale che $\delta(y) = yv$ per ogni $y \in L'$. L'applicazione $\delta'(x) = \delta(x) - xv$ soddisfa la stessa equazione di $\delta$, ed è $0$ su $L'$. Per $x \in K$ e $y \in L'$ si ha $[x, y] = 0$. Quindi $0 = \delta'([x, y]) = x\delta'(y) - y\delta'(x) = -y\delta'(x)$. Quindi $L'$, e di conseguenza $L$, agisce come $0$ su $\delta'(x)$. I vettori su cui $L$ agisce come $0$ formano un sottomodulo diverso da $V$, quindi è $0$. Perciò $\delta'(x) = 0$ e $\delta(x) = xv$ per ogni $x \in L$.

Per $V$ qualsiasi usiamo l'induzione su $\dim V$. I casi $V = 0$ e $V$ irriducibile sono già stati trattati. Altrimenti sia $U$ un sottomodulo con $0 \neq U \neq V$. L'applicazione $x \mapsto \delta(x) + U$ da $L$ a $V/U$ soddisfa l'@eq:ssla-cocycle. Per induzione esiste un $v_1 \in V$ tale che $\delta(x) - xv_1 \in U$ per ogni $x$. L'applicazione $x \mapsto \delta(x) - xv_1$ da $L$ a $U$ soddisfa anch'essa l'@eq:ssla-cocycle. Per induzione essa è della forma $x \mapsto xv_2$ con $v_2 \in U$. Quindi $\delta(x) = x(v_1 + v_2)$.
:::

::: solution exr:ssla-so4
*Irriducibile.* Sia $S = V(m) \otimes V(n)$ e sia $W \neq 0$ un sottomodulo. Gli elementi $(h, 0)$ e $(0, h)$ sono diagonali nella base $v_i \otimes v_j$, con le coppie di autovalori $(m - 2i, n - 2j)$. Queste coppie sono tutte distinte. Quindi $W$ è generato da alcuni dei vettori $v_i \otimes v_j$ (per il @thm:inv-simultaneous-diagonal). Sia $v_i \otimes v_j \in W$. L'elemento $(e, 0)$ lo manda in $(m - i + 1)v_{i-1} \otimes v_j$, con un coefficiente diverso da $0$ per $i \ge 1$. L'elemento $(0, e)$ fa lo stesso rispetto a $j$. Quindi $v_0 \otimes v_0 \in W$. Allora $(f, 0)$ e $(0, f)$ producono ogni $v_i \otimes v_j$. Quindi $W = S$.

*Non isomorfi.* Il più grande autovalore di $(h, 0)$ su $S$ è $m$, e quello di $(0, h)$ è $n$. Quindi il modulo determina $m$ e $n$.

*Sono tutti.* Sia $V$ un $L$-modulo irriducibile. Scriviamo $a$ e $b$ per le azioni di $(a, 0)$ e $(0, b)$. Come $A$-modulo, $V$ ha un sottomodulo irriducibile, isomorfo a un qualche $S = V(m)$ (@thm:sltw-classification). Sia $H$ lo spazio delle applicazioni $\varphi : S \to V$ di $A$-moduli. Non è $0$. Per $b \in B$ e $\varphi \in H$ sia $(b\varphi)(s) = b\varphi(s)$. Anche questo appartiene a $H$, perché $a$ e $b$ commutano su $V$. Quindi $H$ è un $B$-modulo. L'applicazione
$$ \varepsilon : S \otimes H \to V, \qquad \varepsilon(s \otimes \varphi) = \varphi(s) $$
è un omomorfismo di $L$-moduli: $\varepsilon(as \otimes \varphi + s \otimes b\varphi) = \varphi(as) + b\varphi(s) = (a + b)\varphi(s)$. Sia $H' \subseteq H$ un $B$-sottomodulo irriducibile, quindi $H' \cong V(n)$ per un qualche $n$. Per la prima parte, $S \otimes H' \cong V(m) \otimes V(n)$ è irriducibile. Su di esso $\varepsilon$ non è $0$, poiché $\varphi(s) \neq 0$ per un certo $s$ quando $\varphi \neq 0$. Quindi il nucleo di $\varepsilon$ su $S \otimes H'$ è $0$, e l'immagine è un sottomodulo di $V$ che non è $0$. Quindi è $V$, e $V \cong V(m) \otimes V(n)$.
:::

::: solution exr:ssla-casimir-waerden
Scriviamo $\gamma_m = \tfrac12m(m + 2)$ per il valore di $c$ su $V(m)$ (@prop:sltw-c-scalar). Per la @prop:ssla-casimir-commutes, $c$ commuta con $\mathfrak{sl}_2$ su ogni modulo.

1. I numeri $\gamma_m$ e $\gamma_n$ sono diversi. Poiché $c$ è $\gamma_n$ su $V/W$, si ha $(c - \gamma_n)V \subseteq W$, e allora $(c - \gamma_m)(c - \gamma_n) = 0$ su $V$. Quindi $V = V' \oplus V''$ con $V' = \ker(c - \gamma_m)$ e $V'' = \ker(c - \gamma_n)$, ed entrambi sono sottomoduli. Abbiamo $W \subseteq V'$. L'operatore $c$ ha l'autovalore $\gamma_m$ su $V$ esattamente $\dim W$ volte, poiché su $V/W$ è $\gamma_n$. Quindi $V' = W$ e $V''$ è un complemento.
2. Prima la formula. Da $hf = f(h - 2)$ si ricava $hf^j = f^j(h - 2j)$. Per $k \ge 1$ e $ev = 0$,
$$ ef^kv = \sum_{i=0}^{k-1} f^i[e, f]f^{k-1-i}v = \sum_{i=0}^{k-1} f^{k-1}(h - 2(k - 1 - i))v = kf^{k-1}(h - (k - 1))v . $$
Per $k = m + 1$ questo è l'enunciato.

Su $W$ e su $V/W$ l'operatore $h$ ha gli autovalori $m, m - 2, \dots, -m$, ciascuno una volta sola. Quindi su $V$ ciascuno di questi è un autovalore con un autospazio generalizzato di dimensione $2$, e non ce ne sono altri. Sia $E$ l'autospazio generalizzato per $m$. Poiché $(h - a - 2)e = e(h - a)$, $e$ manda l'autospazio generalizzato per $a$ in quello per $a + 2$. Allo stesso modo $f$ lo manda in quello per $a - 2$. Dunque $eE = 0$ e $f^{m+1}E = 0$. Per $v \in E$ la formula dà $f^m(h - m)v = 0$. Il vettore $(h - m)v$ appartiene a $W \cap E$, poiché $h$ vale $m$ sulla retta $(E + W)/W$. Questo spazio è la retta di $v_0 \in W \cong V(m)$, e $f^mv_0 = m!\,v_m \neq 0$. Quindi $(h - m)v = 0$, e $h$ è diagonale su $E$.

Sia $v \in E$ con $v \notin W$. Allora $ev = 0$, $hv = mv$ e $f^{m+1}v = 0$. Sia $U$ il sottospazio generato da $v, fv, \dots, f^mv$. È invariante rispetto a $f$ e $h$. Per la formula $ef^kv = k(m - k + 1)f^{k-1}v$, è invariante anche rispetto a $e$. Quindi $U$ è un modulo. La sua immagine in $V/W$ non è $0$, quindi coincide con l'intero modulo irriducibile $V/W$. Poiché $\dim U \le m + 1 = \dim V/W$, l'applicazione $U \to V/W$ è un isomorfismo. Quindi $U \cap W = 0$ e $V = W \oplus U$.
3. Dimostriamo per induzione su $\dim V$ che $V$ è somma di sottomoduli irriducibili. Per $V = 0$ o $V$ irriducibile ciò vale. Altrimenti sia $W$ un sottomodulo irriducibile. Per induzione $V/W$ è la somma di sottomoduli irriducibili $V_i/W$, dove $W \subseteq V_i \subseteq V$. Per il @thm:sltw-classification, $W$ e $V_i/W$ sono isomorfi a moduli $V(m)$ e $V(n)$. Per i punti 1 e 2, $V_i = W \oplus U_i$ con $U_i \cong V_i/W$ irriducibile. Quindi $V = W + \sum_i U_i$ è una somma di sottomoduli irriducibili. Per il @thm:ssm-equivalent, allora ogni sottomodulo di $V$ ha un complemento.
:::

::: solution exr:ssla-weyl-su2
1. Sia $(\ ,\ )$ un qualsiasi prodotto scalare hermitiano su $V$ e poniamo
$$ \langle v, w \rangle = \int (\Phi(g^{-1})v, \Phi(g^{-1})w)\,dg . $$
La funzione sotto l'integrale è continua. La forma è lineare in una variabile e antilineare nell'altra, come è $(\ ,\ )$. Per $v \neq 0$ la funzione $(\Phi(g^{-1})v, \Phi(g^{-1})v)$ è positiva e continua sul gruppo compatto $G$. Quindi è almeno un certo $\epsilon > 0$, e $\langle v, v \rangle \ge \epsilon$. Quindi questo è un prodotto scalare. Sia $F(g)$ la funzione sotto l'integrale per $v$ e $w$. Per $u \in G$, $\Phi(g^{-1})\Phi(u) = \Phi((u^{-1}g)^{-1})$. Quindi $\langle \Phi(u)v, \Phi(u)w \rangle = \int F(u^{-1}g)\,dg = \int F(g)\,dg = \langle v, w \rangle$.
2. Sia $x \in \mathfrak{su}_2$. Allora $\exp(tx) \in G$ per $t$ reale, e $\langle \exp(tx_V)v, \exp(tx_V)w \rangle = \langle v, w \rangle$. La derivata in $t = 0$ è
$$ \langle xv, w \rangle + \langle v, xw \rangle = 0 . $$
Quindi $x_V$ è antihermitiano. Sia $W$ un sottomodulo di $V$ e $W^{\perp}$ il suo spazio ortogonale rispetto a $\langle\ ,\ \rangle$. Per $v \in W^{\perp}$, $w \in W$ e $x \in \mathfrak{su}_2$, $\langle xv, w \rangle = -\langle v, xw \rangle = 0$, poiché $xw \in W$. Quindi $xW^{\perp} \subseteq W^{\perp}$. Lo spazio $W^{\perp}$ è un sottospazio complesso, quindi è invariante anche rispetto a $ix$. Per l'@eq:ssla-su2 è invariante rispetto a $\mathfrak{sl}_2(\mathbb{C})$. Quindi $W^{\perp}$ è un complemento di $W$.
3. La matrice $ih = \operatorname{diag}(i, -i)$ appartiene a $\mathfrak{su}_2$. Quindi $ih_V$ è antihermitiano, e $h_V$ è hermitiano. Un operatore hermitiano è diagonalizzabile con autovalori reali. Inoltre $\exp(2\pi ih) = \operatorname{diag}(e^{2\pi i}, e^{-2\pi i}) = I$ in $G$, quindi $\exp(2\pi ih_V) = \Phi(I) = \operatorname{id}$. Se $a$ è un autovalore di $h_V$, allora $e^{2\pi ia} = 1$. Quindi $a$ è un numero intero.
:::
