---
title: Soluzioni
source: content/A9-lie-algebras/10-enveloping-pbw/solutions.md
source_hash: "c2a3b048"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pbw-opening
1. $xyx = y(x + 1)x = yx^2 + yx$ e $x^2y^2 = y^2(x + 2)^2 = y^2x^2 + 4y^2x + 4y^2$.
2. L'algebra polinomiale $k[x]$. Tutte le parentesi sono $0$, e $T(L)$ per $L = kx$ è già $k[x]$.
3. $\rho(x) = \rho(y) = 0$ e $\rho(z) = 1$. I prodotti in $k$ commutano, quindi la regola richiede $\rho([M, M]) = 0$, e $[M, M]$ è generato da $x$ e $y$.
:::

::: answer chk:pbw-universal
1. $F(\iota([x, y])) = F(\iota(x))F(\iota(y)) - F(\iota(y))F(\iota(x)) = 0$, poiché $k$ è commutativo.
2. $S(ef) = S(f)S(e) = (-f)(-e) = fe$. Allo stesso modo $S(fe) = ef$ e $S(h^2) = h^2$, quindi $S$ fissa $ef + fe + \tfrac12h^2$.
3. Come lo scalare $\varepsilon(u)$ dell'@ex:pbw-counit. Sia l'applicazione $u \mapsto \varepsilon(u)\,\mathrm{id}$ sia l'azione sono omomorfismi di algebre e coincidono su $\iota(L)$.
:::

::: answer chk:pbw-filtrations
1. $xy - yx - y = 0$ in $U(L)$. Quindi l'elemento è $2yx^2$. In caratteristica diversa da $2$ il suo termine direttore è $2\bar y\bar x^2$, di grado $3$. In caratteristica $2$ l'elemento è $0$ e non ha termine direttore.
2. $n = 8$ dà $\binom91 = 9$ e $\binom{10}2 = 45$.
3. $\operatorname{gr}_0 A = k$, $\operatorname{gr}_1 A = A/k$ è generato dalla classe di $t$, e $\operatorname{gr}_p A = 0$ per $p \ge 2$. Quindi $\operatorname{gr} A \cong k[t]/(t^2)$, con $t$ di grado $1$.
:::

::: answer chk:pbw-theorem
1. Lo spazio $U_2(L)$ ha dimensione $\binom42 = 6$ e l'unica relazione fra i sette elementi è $xy - yx = y$. Puoi quindi eliminare uno tra $xy$, $yx$ e $y$, e nessuno degli altri.
2. Estendiamo $x, y$ a una base di $L$, con $x < y$ nell'ordine. Allora $xy$ è un monomio ordinato, quindi non è $0$. Sia $a\,xy + b\,yx = 0$. Questo dice che $(a + b)xy - b[x, y] = 0$. L'elemento $[x, y]$ è una combinazione di monomi ordinati di lunghezza $1$. Quindi $a + b = 0$ e $b[x, y] = 0$. Quindi $xy$ e $yx$ sono linearmente indipendenti esattamente quando $[x, y] \neq 0$. Altrimenti sono uguali.
3. Nel caso $i = j$ di $(C_p)$, e per $[x_j, x_i] = -[x_i, x_j]$, che segue da $[x, x] = 0$.
:::

::: answer chk:pbw-sl2
1. $hf = f(h - 2)$ dà $h^2f = f(h - 2)^2 = fh^2 - 4fh + 4f$. E $eh = (h - 2)e$ dà $eh^2 = (h - 2)^2e = h^2e - 4he + 4e$.
2. Su $V(2)$ l'elemento $c$ agisce come $\tfrac12 \cdot 2 \cdot 4 = 4$, quindi $c^2 - 4c$ agisce come $0$. Ma $c^2 - 4c \neq 0$, poiché $c$ e $c^2$ sono linearmente indipendenti.
3. L'elemento $h$: commuta con sé stesso, ma $[h, e] = 2e \neq 0$. Un altro è $fe$.
:::

::: answer chk:pbw-free
1. Lo spazio $kx$ di dimensione $1$, con la parentesi $0$. Gode della proprietà universale, poiché $x$ può andare in qualsiasi elemento di $M$.
2. $\ell_1 = 3$, $\ell_2 = \tfrac12(9 - 3) = 3$ e $\ell_3 = \tfrac13(27 - 3) = 8$.
3. $y(xy - yx) - (xy - yx)y = 2yxy - yyx - xyy$.
:::

::: answer chk:pbw-relations
1. L'algebra di Lie non abeliana di dimensione $2$. Le classi di $x$ e $y$ generano, e l'algebra dell'@ex:pbw-affine soddisfa la relazione.
2. Le relazioni danno $x = [x, y] = y$. Quindi $x = [x, x] = 0$ e $y = 0$.
3. $k\langle x, y \rangle/(xy - yx) = k[x, y]$, per la @prop:pbw-relations-envelope.
:::

::: answer chk:pbw-limits
1. $[h, e] = 2e = 0$ e $[h, f] = -2f = 0$, e $h$ commuta con sé stesso. Quindi $h$ commuta con i generatori.
2. $y^p$ e $x^p - x$. Abbiamo $(\operatorname{ad} y)^2 = 0$ su $L$, quindi $(\operatorname{ad} y)^p = 0$. Inoltre $\operatorname{ad} x$ ha autovalori $0$ e $1$, quindi $(\operatorname{ad} x)^p = \operatorname{ad} x$. Ora usiamo il @lem:pbw-p-power.
3. Per l'@eq:pbw-weight, $[h, e^m] = 2m\,e^m$. Questo non è $0$ in caratteristica $0$.
:::

## Esercizi

::: solution exr:pbw-ef2
Per l'@eq:pbw-eff, $f^2e = ef^2 - 2fh + 2f$. Nel nuovo ordine $fh$ è sbagliato, e $fh = hf + 2f$. Quindi
$$ f^2e = ef^2 - 2hf - 4f + 2f = ef^2 - 2hf - 2f . $$
Direttamente dalle regole: $f^2e = f(ef - h) = (ef - h)f - fh = ef^2 - hf - (hf + 2f)$. È lo stesso risultato.
:::

::: solution exr:pbw-dims
Dall'@eq:pbw-dimension con $n = 3$ la dimensione è $\binom{p+3}{3} = \tfrac16(p + 1)(p + 2)(p + 3)$. Per $p = 0, \dots, 5$ si ottiene $1, 4, 10, 20, 35, 56$. I monomi senza $h$ sono $f^ae^c$ con $a + c \le 5$. Ce n'è $\binom{5+2}{2} = 21$.
:::

::: solution exr:pbw-abelian
Se tutte le parentesi sono $0$, allora $J$ è generato dagli elementi $x \otimes y - y \otimes x$. Questo è l'ideale nella definizione di $S(L)$ (@def:talg-symmetric-algebra), quindi $U(L) = S(L)$.

Viceversa, supponiamo che $U(L)$ sia commutativa. Allora $\iota([x, y]) = \iota(x)\iota(y) - \iota(y)\iota(x) = 0$ per ogni $x, y \in L$. Per il @cor:pbw-injective, $\iota$ è iniettiva, quindi $[x, y] = 0$.
:::

::: solution exr:pbw-affine
Prendiamo l'ordine $y < x$. Per il teorema PBW ogni elemento è $z = \sum_b y^bg_b(x)$ con polinomi $g_b$ unici. Sia $z$ centrale. Per l'@eq:pbw-affine $xy^b = y^b(x + b)$, quindi
$$ 0 = [x, z] = \sum_b b\, y^bg_b(x) . $$
In caratteristica $0$ questo dà $g_b = 0$ per $b \ge 1$. Dunque $z = g(x)$ con $g = g_0$. Inoltre $g(x)y = yg(x + 1)$. Quindi $0 = [z, y] = y\bigl(g(x + 1) - g(x)\bigr)$, e $g(x + 1) = g(x)$. Allora $g(m) = g(0)$ per tutti gli interi $m \ge 0$. Il polinomio $g - g(0)$ ha infiniti zeri, quindi $g$ è costante. Dunque $z \in k$. Gli scalari sono centrali, quindi il centro è $k$.
:::

::: solution exr:pbw-weyl-quotient
*L'isomorfismo.* L'applicazione lineare $p \mapsto \partial$, $q \mapsto x$, $z \mapsto 1$ rispetta le parentesi, poiché $\partial x - x\partial = 1$ e $1$ è centrale. Si estende quindi a un omomorfismo $F \colon U(H) \to A_1(k)$. È suriettiva e $F(z - 1) = 0$. Induce quindi un omomorfismo $U(H)/(z - 1) \to A_1(k)$. Per l'ordine $q < p < z$, i monomi $q^ap^bz^c$ formano una base di $U(H)$. Nel quoziente $z = 1$, dunque le classi di $q^ap^b$ lo generano. Vanno in $x^a\partial^b$, e questi operatori sono linearmente indipendenti per l'@ex:pbw-weyl-graded. Dunque l'omomorfismo è iniettivo.

*Azione nilpotente.* Sia $V$ un modulo di dimensione finita su $\mathbb{C}$. È la somma diretta degli autospazi generalizzati $V_\lambda$ di $z$. Gli operatori $p$ e $q$ commutano con $z$, quindi mandano $V_\lambda$ in sé. Su $V_\lambda$ la traccia di $z = pq - qp$ è $0$. È anche uguale a $\lambda \dim V_\lambda$. Dunque $V_\lambda = 0$ per $\lambda \neq 0$. Quindi $V = V_0$ e $z$ è nilpotente su di esso.
:::

::: solution exr:pbw-modules
1. Per il @thm:talg-universal l'applicazione $\rho \colon L \to \operatorname{End}(V)$ si estende a un omomorfismo $\tilde\rho \colon T(L) \to \operatorname{End}(V)$. Manda $x \otimes y - y \otimes x - [x, y]$ in $\rho(x)\rho(y) - \rho(y)\rho(x) - \rho([x, y]) = 0$. Quindi manda $J$ in $0$, e $T(L)/J = U(L)$ agisce su $V$. Ciascun $\iota(x)$ agisce tramite $\rho(x)$. Questi elementi generano $U(L)$, quindi nessuna altra azione ha questa proprietà. Viceversa, un $U(L)$-modulo sinistro diventa un $L$-modulo con $xv = \iota(x)v$, per l'@eq:pbw-iota. Per il punto 2 della proposizione, un sottospazio o un'applicazione lineare compatibile con i generatori $\iota(x)$ è compatibile con tutto $U(L)$, e viceversa.
2. Il sottospazio $U(L)v$ contiene $v = 1v$ ed è chiuso rispetto a $L$. Un sottomodulo che contiene $v$ è chiuso rispetto a $U(L)$, quindi contiene $U(L)v$. L'applicazione $u \mapsto uv$ è un omomorfismo di $U(L)$ su $U(L)v$. Il suo nucleo $I$ è un ideale sinistro, quindi $U(L)v \cong U(L)/I$.

Per $V(1)$ si ha $ev_0 = 0$, $hv_0 = v_0$ e $f^2v_0 = 0$. Quindi $I$ contiene l'ideale sinistro $I'$ generato da $e$, $h - 1$ e $f^2$. Affermiamo che $I = I'$. Modulo $I'$ un elemento di base $f^ah^be^c$ è $0$ se $c \ge 1$. Per $c = 0$ è congruente a $f^a$, poiché $h^b - 1$ è un multiplo sinistro di $h - 1$. Inoltre $f^a \in I'$ per $a \ge 2$. Quindi $U/I'$ è generato dalle classi di $1$ e $f$. Il suo quoziente $U/I \cong V(1)$ ha dimensione $2$. Perciò $I = I'$ e $I$ è generato da $e$, $h - 1$ e $f^2$.
:::

::: solution exr:pbw-surjection
Sia $A_p$ il sottospazio generato dai prodotti di al più $p$ elementi di $V$. Quindi $A_0 = k$ e $A_1 = k + V$. Sia $\bar v$ la classe di $v \in V$ in $\operatorname{gr}_1 A$. La classe di $v_1 \cdots v_p$ in $\operatorname{gr}_p A$ è $\bar v_1 \cdots \bar v_p$, quindi i $\bar v$ generano $\operatorname{gr} A$. Per ipotesi $vw - wv \in A_1$, dunque $\bar v\bar w - \bar w\bar v = 0$ in $A_2/A_1$. Perciò $\operatorname{gr} A$ è commutativa e l'applicazione $v \mapsto \bar v$ si estende a un omomorfismo da $S(V)$ su $\operatorname{gr} A$.

Per $A = M_2(k)$ e $V = \mathfrak{sl}_2(k)$ l'ipotesi è soddisfatta, poiché un commutatore ha traccia $0$. In caratteristica diversa da $2$ la matrice identità ha traccia $2 \neq 0$, quindi $k \cap V = 0$. Allora $\dim A_1 = 1 + 3 = 4$ e $A_1 = A$. Così $\operatorname{gr}_0 A = k$, $\operatorname{gr}_1 A \cong V$ e $\operatorname{gr}_p A = 0$ per $p \ge 2$. Dunque $\operatorname{gr} A = k \oplus V$ con $V \cdot V = 0$. È il quoziente di $k[f, h, e]$ per l'ideale formato da tutti i polinomi privi di termini di grado $0$ e $1$.
:::

::: solution exr:pbw-efk
Da $hf = fh - 2f = f(h - 2)$ si ottiene $h^jf = f(h - 2)^j$ applicandolo $j$ volte. Quindi $g(h)f = fg(h - 2)$ per ogni polinomio $g$, e $g(h)f^r = f^rg(h - 2r)$.

Nella somma $\sum_{i=0}^{k-1} f^i(ef - fe)f^{k-1-i}$ i termini $f^ief^{k-i}$ si eliminano a coppie, e resta $ef^k - f^ke$. Con $[e, f] = h$ e $r = k - 1 - i$,
$$ [e, f^k] = \sum_{i=0}^{k-1} f^ihf^{k-1-i} = \sum_{r=0}^{k-1} f^{k-1}(h - 2r) = f^{k-1}\bigl(kh - k(k - 1)\bigr) = kf^{k-1}(h - k + 1) . $$
:::

::: solution exr:pbw-e2f
1. La trasposizione delle matrici manda $e \mapsto f$, $f \mapsto e$ e $h \mapsto h$. Soddisfa $(xy)^T = y^Tx^T$, quindi $[x, y]^T = [y^T, x^T]$. Dunque $x \mapsto \iota(x^T)$ è un omomorfismo di algebre di Lie da $\mathfrak{sl}_2$ a $U(\mathfrak{sl}_2)^{\mathrm{op}}$, l'algebra con prodotto $u * v = vu$. Per il @thm:pbw-universal questo si estende a un omomorfismo $\tau \colon U(\mathfrak{sl}_2) \to U(\mathfrak{sl}_2)^{\mathrm{op}}$. Quindi $\tau(uv) = \tau(v)\tau(u)$. L'applicazione $\tau \circ \tau$ è un omomorfismo che fissa $e$, $f$, $h$, dunque è l'identità, e $\tau$ è biiettiva.
2. Applichiamo $\tau$ a $ef^k - f^ke = kf^{k-1}(h - k + 1)$. Il primo membro diventa $e^kf - fe^k$. Quindi
$$ e^kf - fe^k = k(h - k + 1)e^{k-1} . $$
Per $k = 2$ si ottiene $2(h - 1)e = 2he - 2e$, come nell'@eq:pbw-eef.
:::

::: solution exr:pbw-products
1. Per $x, y \in L$ gli elementi $x \otimes 1$ e $1 \otimes y$ commutano. Quindi il commutatore di $x \otimes 1 + 1 \otimes x$ e $y \otimes 1 + 1 \otimes y$ è $[x, y] \otimes 1 + 1 \otimes [x, y]$. Per il @thm:pbw-universal l'omomorfismo $\Delta$ esiste. Su $V \otimes W$ l'elemento $x \in L$ agisce come $x \otimes 1 + 1 \otimes x = \Delta(x)$ (@prop:lalg-new-modules). Quindi $u \mapsto \Delta(u)$ e l'azione di $U(L)$ sono due omomorfismi $U(L) \to \operatorname{End}(V \otimes W)$ che coincidono su $L$. Quindi sono uguali.
2. I due termini di $\Delta(x)$ commutano, quindi il teorema binomiale dà
$$ \Delta(x^m) = (x \otimes 1 + 1 \otimes x)^m = \sum_{i=0}^{m} \binom mi x^i \otimes x^{m-i} . $$
Per $a = (a_1, \dots, a_n)$ poniamo $x^{(a)} = \frac{x_1^{a_1}}{a_1!} \cdots \frac{x_n^{a_n}}{a_n!}$. In caratteristica $0$ questi elementi formano una base di $U(L)$, per il teorema PBW. La formula per $\Delta(x^m)$, divisa per $m!$, ha coefficiente $1$ davanti a $\frac{x^i}{i!} \otimes \frac{x^{m-i}}{(m-i)!}$. Moltiplichiamo sulle $n$ lettere in ordine:
$$ \Delta(x^{(a)}) = \sum_{b + c = a} x^{(b)} \otimes x^{(c)} . $$
Sia $u = \sum_a u_ax^{(a)}$. I prodotti $x^{(b)} \otimes x^{(c)}$ formano una base di $U(L) \otimes U(L)$. In $\Delta'(u)$ il coefficiente di $x^{(b)} \otimes x^{(c)}$ è $u_{b+c}$ quando $b \neq 0$ e $c \neq 0$. È $0$ quando esattamente uno tra $b$ e $c$ è $0$. Per $b = c = 0$ è $u_0 - u_0 - u_0 = -u_0$. Quindi $\Delta'(u) = 0$ esattamente quando $u_0 = 0$ e $u_a = 0$ per ogni $a$ che è somma di due vettori non nulli. Questi sono gli $a$ con $a_1 + \dots + a_n \ge 2$. Ciò che resta è $u = \sum_i u_ix_i \in L$.
:::

::: solution exr:pbw-compute-sl3
`Count` con $d = 8$ e il limite $4$ restituisce $1, 9, 45, 165, 495$. Questi sono $\binom88$, $\binom98$, $\binom{10}8$, $\binom{11}8$ e $\binom{12}8$. Il test `TestCount` li confronta.

Per la seconda parte prendiamo la parola $x_ix_jx_l$. Il primo modo chiama `Rewrite` su $x_ix_j$, moltiplica per $x_l$ e chiama di nuovo `Rewrite`. Il secondo modo parte da $x_jx_l$ e moltiplica per $x_i$ a sinistra. Il test `TestAssociative` verifica che i due risultati coincidano per tutte le $512$ terne. Per il @thm:pbw-theorem deve essere così, poiché tutti questi elementi sono uguali in $U(\mathfrak{sl}_3)$. Il calcolo conferma la tabella dei commutatori: con una tabella alternante che viola l'identità di Jacobi i due risultati differiscono per qualche terna.
:::

::: solution exr:pbw-lean
L'applicazione `UniversalEnvelopingAlgebra.ι K` è un omomorfismo di algebre di Lie. Quindi `LieHom.map_lie` la porta dentro la parentesi, e `Ring.lie_def` scrive la parentesi di un anello come un commutatore.

```lean
import Mathlib

attribute [local instance 100] LieRing.ofAssociativeRing

example (K L : Type*) [Field K] [LieRing L] [LieAlgebra K L] (x y : L) :
    UniversalEnvelopingAlgebra.ι K ⁅x, y⁆ =
      UniversalEnvelopingAlgebra.ι K x * UniversalEnvelopingAlgebra.ι K y -
        UniversalEnvelopingAlgebra.ι K y * UniversalEnvelopingAlgebra.ι K x := by
  rw [LieHom.map_lie, Ring.lie_def]
```
:::

::: solution exr:pbw-module-on-s
1. Scriviamo $z_f, z_h, z_e$ per le variabili. Abbiamo $x \cdot 1 = z_x$ e $z_f = f \cdot 1$. Quindi
$$ e \cdot z_f = f \cdot (e \cdot 1) + [e, f] \cdot 1 = f \cdot z_e + h \cdot 1 = z_fz_e + z_h , $$
$$ h \cdot z_f = f \cdot (h \cdot 1) + [h, f] \cdot 1 = z_fz_h - 2z_f . $$
Poi, $z_f^2 = f \cdot z_f$ e $f \cdot z_M = z_fz_M$ per ogni $M$, poiché $f$ è la prima lettera. Quindi
$$ e \cdot z_f^2 = f \cdot (e \cdot z_f) + h \cdot z_f = z_f^2z_e + z_fz_h + z_fz_h - 2z_f = z_f^2z_e + 2z_fz_h - 2z_f . $$
Questa è l'@eq:pbw-eff con lettere che commutano.
2. Sia $\rho(x)$ l'operatore $s \mapsto x \cdot s$ su $S(L)$. L'ipotesi dice $\rho([x, y]) = \rho(x)\rho(y) - \rho(y)\rho(x)$. Sia $j = [x, [y, z]] + [y, [z, x]] + [z, [x, y]]$. Allora $\rho(j)$ è la stessa somma di commutatori degli operatori $\rho(x)$, $\rho(y)$, $\rho(z)$. I commutatori di operatori soddisfano l'identità di Jacobi, quindi $\rho(j) = 0$. Dunque $j = j \cdot 1 = \rho(j)1 = 0$. La parentesi è alternante per ipotesi, quindi $L$ è un'algebra di Lie.
:::

::: solution exr:pbw-center-sl2
Per il @thm:pbw-theorem possiamo leggere $\operatorname{gr} U(\mathfrak{sl}_2)$ come $S = k[f, h, e]$.

1. Sia $z$ centrale di grado $n$ con termine direttore $s \in S^n$. Per $x, y_1, \dots, y_n \in \mathfrak{sl}_2$ la regola del prodotto dà
$$ [x, y_1 \cdots y_n] = \sum_{i=1}^{n} y_1 \cdots [x, y_i] \cdots y_n . $$
La classe del secondo membro in $\operatorname{gr}_n$ è $D_x(y_1 \cdots y_n)$. Quindi per ogni $u \in U_n(\mathfrak{sl}_2)$ la classe di $[x, u]$ in $\operatorname{gr}_n$ è $D_x$ della classe di $u$. Per $u = z$ si ottiene $D_x(s) = 0$. Prendiamo $x = e$ e $x = h$.
2. Abbiamo $D_h(f^ah^be^c) = 2(c - a)f^ah^be^c$. In caratteristica $0$ un polinomio annullato da $D_h$ contiene solo monomi con $a = c$. Dunque è un polinomio in $h$ e $fe$. Poiché $fe = \tfrac12w - \tfrac14h^2$, è un polinomio $P(h, w)$, e $h$ e $w$ sono algebricamente indipendenti. Inoltre $D_e(e) = 0$, $D_e(h) = -2e$ e $D_e(f) = h$. Quindi $D_e(w) = 2he + \tfrac12 \cdot 2h \cdot (-2e) = 0$, e
$$ D_e(P(h, w)) = -2e\, \frac{\partial P}{\partial h}(h, w) . $$
Se ciò è $0$, allora $\partial P/\partial h = 0$. In caratteristica $0$ questo significa che $P$ è un polinomio solo in $w$.
3. L'elemento $c$ è centrale: $[h, c] = 0$ per l'@eq:pbw-weight, poiché $c = 2fe + h + \tfrac12h^2$. Per $e$,
$$ [e, c] = 2he - 2e + \tfrac12(-2eh - 2he) = 2he - 2e - (2he - 2e) = 0 . $$
Qui abbiamo usato $[e, fe] = he$, $[e, h] = -2e$ ed $eh = he - 2e$. L'antiautomorfismo $\tau$ dell'@exr:pbw-e2f fissa $c$ e manda $e$ in $f$, quindi anche $[f, c] = 0$. Il termine direttore di $c$ è $w$. Ora sia $z$ centrale di grado $n$. Mostriamo che $z \in k[c]$ per induzione su $n$. Per $n = 0$ è uno scalare. Per $n \ge 1$ il suo termine direttore è omogeneo di grado $n$ ed è un polinomio in $w$, e $w$ ha grado $2$. Dunque $n$ è pari e il termine direttore è $\alpha w^{n/2}$ con $\alpha \in k$. Allora $z - \alpha c^{n/2}$ è centrale ed è $0$ oppure di grado minore. Per induzione appartiene a $k[c]$, quindi anche $z$.
:::

::: solution exr:pbw-witt
1. Sia $w$ una parola di lunghezza $m \ge 1$. Le rotazioni che fissano $w$ formano un sottogruppo di $\mathbb{Z}/m$. È generato da un divisore $d$ di $m$, e $w = v^{m/d}$, dove $v$ è la parola delle prime $d$ lettere. Sia $w = u^r$ con $u$ primitiva di lunghezza $d'$. La rotazione di $d'$ posti fissa $w$, quindi $d$ divide $d'$. Allora $u$ è una potenza di $v$, e $u = v$ perché $u$ è primitiva. Una parola $u$ di questo tipo esiste: prendiamo la parola più breve di cui $w$ è una potenza. Quindi $w$ è una potenza di una sola parola primitiva.

Sia $q_d$ il numero di parole primitive di lunghezza $d$. Abbiamo dimostrato che $n^m = \sum_{d \mid m} q_d$ per ogni $m \ge 1$. Grazie all'@eq:pbw-witt i numeri $d\,\ell_d$ soddisfano le stesse equazioni. Queste equazioni determinano i numeri uno dopo l'altro. Quindi $q_m = m\,\ell_m$.

Se $w$ è primitiva, allora $d = m$. Quindi le sue $m$ rotazioni sono tutte diverse e sono anch'esse primitive. Così le parole primitive di lunghezza $m$ si raggruppano in $q_m/m = \ell_m$ classi a meno di rotazione.
2. Per $n = 2$ una parola da ogni classe è: $x$, $y$ per $m = 1$; $xy$ per $m = 2$; $xxy$, $xyy$ per $m = 3$; $xxxy$, $xxyy$, $xyyy$ per $m = 4$. La parola $xyxy$ non è primitiva. Questo dà $2, 1, 2, 3$. Per $n \ge 2$ la parola $xy^{m-1}$ contiene la lettera $x$ una sola volta, quindi è primitiva, e $\ell_m > 0$. Per un primo $q$ l'@eq:pbw-witt dice che $q\,\ell_q + \ell_1 = n^q$ con $\ell_1 = n$. Quindi $n^q - n = q\,\ell_q$ è divisibile per $q$.
:::

::: solution exr:pbw-no-zero-divisors
1. Sia $uv = 1$. Per il @cor:pbw-domain si ha $\deg u + \deg v = \deg 1 = 0$. Quindi $\deg u = 0$ e $u \in U_0(L) = k$ è uno scalare non nullo. Gli scalari non nulli hanno un inverso.
2. Per $a = (a_1, \dots, a_n)$ sia $x^a = x_1^{a_1} \cdots x_n^{a_n}$ e sia $\lvert a \rvert$ la somma degli $a_i$. Scriviamo $a < b$ se $\lvert a \rvert < \lvert b \rvert$, oppure se le somme sono uguali e $a_i < b_i$ al primo indice $i$ in cui differiscono. Questo è un ordine totale, e $a < b$ implica $a + c < b + c$. Per la @prop:pbw-surjection un cambiamento nell'ordine delle lettere in un prodotto lo modifica di un elemento di grado minore. Quindi
$$ x^ax^b = x^{a+b} + \text{termini } x^c \text{ con } \lvert c \rvert < \lvert a \rvert + \lvert b \rvert . $$
Siano $u, v \neq 0$ con i termini direttori $\alpha x^a$ e $\beta x^b$. Per qualsiasi altra coppia di termini $x^{a'}$ di $u$ e $x^{b'}$ di $v$ si ha $a' + b' < a + b$. Quindi tutti i termini di $x^{a'}x^{b'}$ sono minori di $x^{a+b}$. Così $x^{a+b}$ ha coefficiente $\alpha\beta \neq 0$ in $uv$. È un elemento della base, quindi $uv \neq 0$.
:::

::: solution exr:pbw-poincare
Scriviamo $x_1x_2 \cdots x_m$ per il tensore $x_1 \otimes x_2 \otimes \cdots \otimes x_m$. Sia $\pi_m \colon T^m(L) \to T^m(L)$ la media su tutte le $m!$ permutazioni dei fattori. Esiste in caratteristica $0$. I suoi valori sono simmetrici e fissa gli elementi simmetrici.

1. La potenza $x^m$ è simmetrica. Viceversa, $\Sigma$ è generato dagli elementi $\pi_m(x_1 \cdots x_m)$. Affermiamo che
$$ m!\, \pi_m(x_1 \cdots x_m) = \sum_{A \subseteq \{1, \dots, m\}} (-1)^{m - \lvert A \rvert} \Bigl(\sum_{i \in A} x_i\Bigr)^m . $$
Sviluppiamo il secondo membro in parole $x_{i_1} \cdots x_{i_m}$ e sia $B = \{i_1, \dots, i_m\}$. La parola compare una volta per ogni $A \supseteq B$, quindi il suo coefficiente è $\sum_{A \supseteq B} (-1)^{m - \lvert A \rvert}$. Questa somma è $(1 - 1)^{m - \lvert B \rvert}$. È $0$ a meno che $B$ non sia l'insieme intero, e in tal caso è $1$. Dunque restano esattamente le $m!$ parole con tutti gli indici distinti. Questo è il primo membro.
2. Procediamo per induzione sul grado. In grado $0$ tutti gli elementi sono scalari e appartengono a $\Sigma$. Sia $t = x_1 \cdots x_m$. Se $t'$ si ottiene da $t$ scambiando due elementi vicini $x, y$, allora $t - t' = u(xy - yx)v \equiv u[x, y]v$ modulo $J$. Questo è un elemento di $T^{m-1}(L)$. Ogni permutazione è un prodotto di scambi di questo tipo. Quindi $t - \pi_m(t)$ è congruente modulo $J$ a un elemento di $T^{m-1}(L)$. Per induzione questo elemento è congruente a uno di $\Sigma$, e $\pi_m(t) \in \Sigma$.
3. Siano $t$ e $t'$ in $\Sigma$ congruenti modulo $J$ e supponiamo $s = t - t' \neq 0$. Scriviamo $s = s_0 + \dots + s_m$ con $s_i \in T^i(L)$ simmetrici e $s_m \neq 0$. L'immagine di $s$ in $U(L)$ è $0$, quindi l'immagine di $s_m$ in $\operatorname{gr}_m U(L)$ è $0$. Questa immagine è $\varphi(\bar s_m)$, dove $\bar s_m$ è la classe di $s_m$ in $S^m(L)$. Per il @thm:pbw-theorem $\varphi$ è iniettiva, quindi $\bar s_m = 0$. Dunque $s_m$ è una combinazione di elementi $u(xy - yx)v$. La media $\pi_m$ manda ciascuno di essi in $0$. Quindi $s_m = \pi_m(s_m) = 0$, una contraddizione.

Per $t = ef$ si ha $ef - fe \equiv h$, quindi
$$ ef = \tfrac12(ef + fe) + \tfrac12(ef - fe) \equiv \tfrac12(ef + fe) + \tfrac12h . $$
:::

::: solution exr:pbw-witt-construction
Omettiamo il segno $\otimes$ e con «parola» intendiamo un prodotto di elementi di una base di $L$.

1. La regola è lineare in $u$, $x$, $y$, $v$, e afferma che $\sigma$ manda $u(xy - yx - [x, y])v$ in $0$. Quindi $\sigma(J) = 0$, e $\sigma$ induce un'applicazione lineare $U(L) \to A$. Manda i monomi ordinati negli elementi della base di $A$, distinti tra loro. Quindi i monomi ordinati sono linearmente indipendenti. Generano per la @prop:pbw-surjection, e il resto della dimostrazione del @thm:pbw-theorem non cambia.
2. Su $T^0(L)$ e $T^1(L)$ ogni parola è crescente, quindi $\sigma$ è determinata e non c'è nessuna condizione. Sia $m \ge 2$, e supponiamo che $\sigma$ sia definita nei gradi minori di $m$ e soddisfi la regola.

*Defetti.* Per una parola $w = u\,ab\,v$ di lunghezza $m$ con $a$ in posizione $i$, sia $s_iw = u\,ba\,v$. Poniamo $\delta_i(w) = \sigma(u[a, b]v)$, che è noto. Abbiamo bisogno di $\sigma(w) = \sigma(s_iw) + \delta_i(w)$. Per un cammino di scambi che parte da $w$, il difetto del cammino è la somma dei $\delta_i$ dei suoi passi. Vogliamo definire $\sigma(w)$ nel modo seguente. Prendiamo un cammino da $w$ alla parola crescente $w_0$ con le stesse lettere. Sia $\sigma(w)$ la sequenza di $w_0$ più il difetto del cammino. Dobbiamo dimostrare che il difetto non dipende dal cammino.

*Cammini con la stessa permutazione.* Due prodotti degli $s_i$ che danno la stessa permutazione possono essere trasformati l'uno nell'altro mediante le tre relazioni. Perciò basta confrontare i due membri di ciascuna relazione, da un punto di partenza qualsiasi $w$.

Per $s_i^2 = 1$: $\delta_i(w) + \delta_i(s_iw) = \sigma(u[a, b]v) + \sigma(u[b, a]v) = 0$.

Per $s_is_j = s_js_i$ sia $w = u\,ab\,v\,cd\,v'$, con $a$ nella posizione $i$ e $c$ nella posizione $j$. Per la regola in grado $m - 1$
$$ \delta_i(w) - \delta_i(s_jw) = \sigma(u[a, b]v\,cd\,v') - \sigma(u[a, b]v\,dc\,v') = \sigma(u[a, b]v[c, d]v') . $$
Allo stesso modo $\delta_j(w) - \delta_j(s_iw)$ ha questo valore. Quindi $\delta_i(w) + \delta_j(s_iw) = \delta_j(w) + \delta_i(s_jw)$ e i due cammini hanno lo stesso difetto.

Per l'ultima relazione sia $w = u\,abc\,v$. Scriviamo solo la parte centrale. Il cammino $abc \to bac \to bca \to cba$ ha difetto $[a, b]c + b[a, c] + [b, c]a$. Il cammino $abc \to acb \to cab \to cba$ ha difetto $a[b, c] + [a, c]b + c[a, b]$. Per la regola in grado $m - 1$ la differenza è $\sigma$ di
$$ u\bigl([[a, b], c] + [b, [a, c]] + [[b, c], a]\bigr)v . $$
Poiché $[b, [a, c]] = [[c, a], b]$, la somma tra le parentesi grandi è $0$ per l'identità di Jacobi.

*Cammini con permutazioni diverse.* Due cammini da $w$ a $w_0$ differiscono per una permutazione delle posizioni che fissa $w_0$. In $w_0$ lettere uguali stanno insieme. Quindi questa permutazione è un prodotto di scambi di vicini uguali. Uno scambio di questo tipo in $w_0$ ha difetto $\sigma(u[x, x]v) = 0$. Quindi tutti i cammini da $w$ a $w_0$ hanno lo stesso difetto, e $\sigma(w)$ è ben definito.

*La regola.* Per $w = w_0$ si prende il cammino vuoto. Così una parola crescente va nella sua sequenza. Un cammino da $s_iw$ a $w_0$, con il passo da $w$ a $s_iw$ in testa, è un cammino da $w$. Quindi $\sigma(w) = \sigma(s_iw) + \delta_i(w)$. Questa è la regola per le parole, e si estende a tutti gli $u, x, y, v$ per linearità.
:::
