---
title: Soluzioni
source: content/A9-lie-algebras/04-killing-form/solutions.md
source_hash: "7f6fb511"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:kill-opening (Risposta)
1. $\operatorname{ad} e$ manda $f \mapsto h$, $h \mapsto -2e$ ed $e \mapsto 0$. Quindi $(\operatorname{ad} e)^2$ manda $f$ in $-2e$ e $e$, $h$ in $0$. Il suo unico elemento non nullo è $-2$, nella riga di $e$ e nella colonna di $f$. La diagonale è $0$.
2. $\kappa(e + f, e + f) = 2\kappa(e, f) = 8$ e $\kappa(e - f, e - f) = -2\kappa(e, f) = -8$.
3. Nella base $x$, $y$, $\operatorname{ad} x = \operatorname{diag}(0, 1)$, e $\operatorname{ad} y$ manda $x \mapsto -y$ e $y \mapsto 0$. Quindi $\kappa(x, x) = 1$, e $\kappa(x, y) = \kappa(y, y) = 0$. La matrice è $\operatorname{diag}(1, 0)$.
:::

::: answer chk:kill-trace-forms
1. Le applicazioni $x_V$ e $y_V$ sono numeri, quindi commutano, e $[x, y]_V = x_Vy_V - y_Vx_V = 0$. Dunque $z_V = 0$ per ogni $z \in [L, L]$.
2. Per $z \in Z(L)$, $\operatorname{ad} z = 0$. Quindi $\kappa(z, y) = 0$ per ogni $y$.
3. Sì. Se $U \supseteq [L, L]$, allora $[L, U] \subseteq [L, L] \subseteq U$. In $\mathfrak{b}_2$, $[L, L] = kE_{12}$. Quindi il sottospazio generato da $E_{11}$ ed $E_{12}$ è un ideale, e non è $\operatorname{rad} \kappa$, poiché $\kappa(E_{11}, E_{11}) = 1$.
:::

::: answer chk:kill-computing
1. $h^2 = E_{11} + E_{22}$, quindi $\kappa(h, h) = 2n \cdot 2 = 4n$.
2. Per $n \equiv 4$ modulo $5$. Allora $2n + 2 = 0$ in $\mathbb{F}_5$. Per gli altri valori di $n$ la forma non è $0$: per $x = E_{11} - E_{n+1,n+1}$, $\operatorname{tr}(x^2) = 2$.
3. Sia $x_1 = x$ e $x_2 = y$. L'unico $c_{1a}^b$ non nullo è $c_{12}^2 = 1$. Quindi la somma ha un solo termine non nullo, $c_{12}^2c_{12}^2 = 1$.
:::

::: answer chk:kill-solvability
1. $E = 2\mathbb{Q} = \mathbb{Q}$, e $f$ è fissato dal numero razionale $f(2)$, che può essere qualunque. Per $f(2) = 1$, $y = \operatorname{diag}(1, -1)$.
2. No, poiché $\operatorname{tr}(E_{11}^2) = 1$. Non c'è contraddizione: $[L, L] = 0$, e la proposizione riguarda solo $x \in [L, L]$.
3. Sia $h = E_{11} - E_{22} = [E_{12}, E_{21}]$. Allora $h \in [L, L]$ e $\kappa(h, h) = 4n \neq 0$. Per la @prop:kill-solvable-converse, $\mathfrak{sl}_n$ non è risolubile.
:::

::: answer chk:kill-semisimplicity
1. $\kappa(t, t) = 1 + 1 = 2$. Il sottospazio generato da $u$ e $v$ è un ideale abeliano, quindi appartiene a $\operatorname{rad} \kappa$ per il @lem:kill-abelian-ideal. Il rango è $1$ e $L$ non è semisemplice.
2. Per $z \in Z(L)$, $\operatorname{ad} z = 0$, quindi $z \in \operatorname{rad} \kappa = 0$.
3. Sì. Il suo nucleo è $Z(L) = 0$.
:::

::: answer chk:kill-simple-ideals
1. Sia $I$ l'ideale di dimensione $3$. Per il @lem:kill-split, $I$ è semisemplice. Ognuno dei suoi ideali semplici ha dimensione almeno $3$, quindi $I$ è semplice. Lo stesso vale per $I^{\perp}$, che ha anch'esso dimensione $3$. Dunque $L$ ha due ideali semplici e $2^2 = 4$ ideali.
2. Gli unici ideali sono $0$ e $L$. Inoltre $L$ non è abeliano, altrimenti $\operatorname{Rad} L = L \neq 0$. Quindi $L$ è semplice.
3. Il nucleo di $\varphi$ è $0$ oppure $L$. Se è $0$, allora $L$ è isomorfo a una sottoalgebra di $K$, quindi è risolubile. Ma $\operatorname{Rad} L = 0 \neq L$. Quindi il nucleo è $L$.
:::

::: answer chk:kill-derivations
1. $\operatorname{ad} h$ ha matrice $\operatorname{diag}(2, 0, -2)$. Sia $D$ una derivazione diagonale. Per il @thm:kill-derivations-inner, $D = \operatorname{ad} x$, e $[x, h] = Dh$ è un multiplo di $h$. Per $x = \alpha e + \beta h + \gamma f$, si ha $[x, h] = -2\alpha e + 2\gamma f$, quindi $\alpha = \gamma = 0$. Dunque $D = \beta \operatorname{ad} h = \beta \operatorname{diag}(2, 0, -2)$.
2. $D = \operatorname{ad} x$ con $x \in L = [L, L]$. Quindi $D$ è una somma di commutatori $[\operatorname{ad} u, \operatorname{ad} v]$, che hanno traccia $0$.
3. Ogni applicazione lineare di $k^2$ è una derivazione, poiché tutti i commutatori sono $0$. L'unica interna è $0$. Quindi l'identità è un esempio.
:::

::: answer chk:kill-real-forms
1. I due fattori sono ideali e ortogonali tra loro, quindi le segnature si sommano: $(0, 3) + (2, 1) = (2, 4)$.
2. No a entrambe. La segnatura di $\mathfrak{sl}_2(\mathbb{C})$ su $\mathbb{R}$ è $(3, 3)$. Quella di $\mathfrak{so}_4$ è $(0, 6)$ e quella di $\mathfrak{sl}_2(\mathbb{R}) \times \mathfrak{sl}_2(\mathbb{R})$ è $(4, 2)$.
3. Un elemento positivo, nessuno negativo e due zeri, poiché $\kappa(x, x) = (x_{11} - x_{22})^2$.
:::

## Esercizi

::: solution exr:kill-b2
Dalle matrici dell'@ex:kill-b2,
$$ \operatorname{ad} E_{11} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \operatorname{ad} E_{22} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & -1 \end{bmatrix}, \qquad \operatorname{ad} E_{12} = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ -1 & 1 & 0 \end{bmatrix} . $$
Le tracce dei prodotti sono $\kappa(E_{11}, E_{11}) = \kappa(E_{22}, E_{22}) = 1$ e $\kappa(E_{11}, E_{22}) = -1$. I prodotti con $\operatorname{ad} E_{12}$ hanno diagonale nulla. Ciò è coerente con $\kappa(x, y) = (x_{11} - x_{22})(y_{11} - y_{22})$. Il radicale di $\kappa$ è il piano $x_{11} = x_{22}$. Ma $\mathfrak{b}_2$ è risolubile, quindi $\operatorname{Rad} \mathfrak{b}_2 = \mathfrak{b}_2$, e i due non sono uguali.
:::

::: solution exr:kill-heisenberg
1. Sia $L^i$ la serie centrale discendente, con $L^c = 0$. Allora $\operatorname{ad} x$ manda $L^i$ in $L^{i+1}$ per ogni $x$. Quindi $\operatorname{ad} x \operatorname{ad} y$ manda $L^i$ in $L^{i+2}$ ed è nilpotente. La sua traccia è $0$.
2. Il sottospazio generato da $u$ e $v$ è un ideale abeliano, quindi appartiene a $\operatorname{rad} \kappa$ per il @lem:kill-abelian-ideal. L'applicazione $\operatorname{ad} t$ è $\operatorname{diag}(0, 1, i)$, quindi $\kappa(t, t) = 1 + i^2 = 0$. Dunque $\kappa = 0$. Ma $\operatorname{ad} t$ ha autovalore $1$, quindi non è nilpotente, e $L$ non è nilpotente per il @thm:nsol-engel.
:::

::: solution exr:kill-so3
L'applicazione $\operatorname{ad} u \operatorname{ad} v$ manda $w$ in $u \times (v \times w) = v(u \cdot w) - w(u \cdot v)$. L'applicazione $w \mapsto v(u \cdot w)$ ha matrice $(v_iu_j)$, con traccia $u \cdot v$. L'applicazione $w \mapsto w(u \cdot v)$ è uno scalare su uno spazio di dimensione $3$, con traccia $3\, u \cdot v$. Quindi $\kappa(u, v) = -2\, u \cdot v$. La matrice è $-2I$, con determinante $-8$.
:::

::: solution exr:kill-invariant
Siano $x$ e $z$ vettori di base con $[h, x] = \lambda x$ e $[h, z] = \mu z$. Per l'@eq:kill-skew con $y = h$, si ha $(\lambda + \mu)(x, z) = 0$. I numeri $\lambda$ e $\mu$ sono tra $2$, $0$ e $-2$. Quindi tutti i valori sulla base sono $0$ tranne forse $(e, f)$, $(f, e)$ e $(h, h)$. Ora
$$ (h, h) = ([e, f], h) = (e, [f, h]) = 2(e, f), \qquad (h, h) = -([f, e], h) = -(f, [e, h]) = 2(f, e) . $$
Dunque $(f, e) = (e, f)$ e $(h, h) = 2(e, f)$. La forma $\kappa$ ha $\kappa(e, f) = \kappa(f, e) = 4$ e $\kappa(h, h) = 8$. Quindi $(\ ,\ ) = c\kappa$ con $c = \tfrac14(e, f)$. Per la forma di traccia di $k^2$, $\operatorname{tr}(ef) = 1$, e $c = \tfrac14$.
:::

::: solution exr:kill-perp
1. Abbiamo $x \in [L, L]^{\perp}$ se e solo se $([x, y], z) = (x, [y, z]) = 0$ per ogni $y$ e $z$. La forma è non degenere, quindi ciò vale se e solo se $[x, y] = 0$ per ogni $y$. Cioè $x \in Z(L)$. La forma $\operatorname{tr}(xy)$ su $\mathfrak{gl}_n$ è non degenere, poiché $\operatorname{tr}(xE_{ji}) = x_{ij}$. In caratteristica $0$, $[\mathfrak{gl}_n, \mathfrak{gl}_n] = \mathfrak{sl}_n$. Se $x \in \mathfrak{sl}_n^{\perp}$, allora $x_{ij} = \operatorname{tr}(xE_{ji}) = 0$ per $i \neq j$, e $x_{ii} - x_{jj} = \operatorname{tr}(x(E_{ii} - E_{jj})) = 0$. Quindi $x \in kI$. Viceversa $\operatorname{tr}(cIy) = c\operatorname{tr} y = 0$ su $\mathfrak{sl}_n$. Quindi $\mathfrak{sl}_n^{\perp} = kI$, che è il centro.
2. Per $x = \alpha e + \beta h + \gamma f$, si ha $\kappa(x, h) = 8\beta$ e $\kappa(x, e) = 4\gamma$. Quindi $U^{\perp} = \mathbb{C}e$. Non è un ideale, poiché $[f, e] = -h$. Ciò non contraddice la @prop:kill-perp-ideal, poiché $U$ non è un ideale.
:::

::: solution exr:kill-sl-n
1. Sia $x = \operatorname{diag}(a_1, \dots, a_n)$ con $\sum_i a_i = 0$. Su $\mathfrak{gl}_n$, $[x, E_{ij}] = (a_i - a_j)E_{ij}$. Su $\mathfrak{sl}_n$, le $E_{ij}$ con $i \neq j$ hanno autovalori $a_i - a_j$, e le matrici diagonali hanno autovalore $0$. Quindi
$$ \kappa(x, x) = \sum_{i,j}(a_i - a_j)^2 = 2n\sum_i a_i^2 - 2\Bigl(\sum_i a_i\Bigr)^2 = 2n\operatorname{tr}(x^2) . $$
2. Una matrice $x$ con autovalori distinti è della forma $gx'g^{-1}$ con $x'$ diagonale. Il coniugio con $g$ è un automorfismo di $\mathfrak{sl}_n$, quindi $\operatorname{ad} x$ è coniugata a $\operatorname{ad} x'$ e $\kappa(x, x) = \kappa(x', x')$. Inoltre $\operatorname{tr}(x^2) = \operatorname{tr}(x'^2)$. Dunque il polinomio $q(x) = \kappa(x, x) - 2n\operatorname{tr}(x^2)$ è nullo ovunque il discriminante $\Delta(x)$ del polinomio caratteristico non sia $0$. Perciò $q\Delta = 0$ in ogni punto di $\mathfrak{sl}_n$, quindi $q\Delta$ è il polinomio nullo. Poiché $\Delta \neq 0$ (qualche matrice diagonale $x$ di traccia $0$ ha elementi distinti), $q = 0$. Entrambe le forme sono simmetriche, e $\kappa(x, y) = \tfrac12(\kappa(x + y, x + y) - \kappa(x, x) - \kappa(y, y))$. Quindi $\kappa(x, y) = 2n\operatorname{tr}(xy)$ per ogni $x$ e $y$.
:::

::: solution exr:kill-gl-n
Per la @prop:kill-sl-n, $\kappa(x, y) = 2\operatorname{tr}((nx - (\operatorname{tr} x)I)y)$. La forma $\operatorname{tr}(xy)$ è non degenere su $\mathfrak{gl}_n$. In caratteristica $2$, $\kappa = 0$ e il radicale è $\mathfrak{gl}_n$. Negli altri casi, $x \in \operatorname{rad} \kappa$ se e solo se $nx = (\operatorname{tr} x)I$. Se $n \neq 0$ in $k$, allora $x$ è una matrice scalare e ogni $x = cI$ soddisfa $ncI = (nc)I$. Quindi il radicale è $kI$. Questo copre la caratteristica $0$ e i primi dispari $p$ che non dividono $n$. Se un primo dispari $p$ divide $n$, la condizione è $\operatorname{tr} x = 0$ e il radicale è $\mathfrak{sl}_n$.

Le dimensioni di $\mathfrak{sl}_n$ e $kI$ hanno somma $n^2$. Quindi la somma è diretta ed è uguale a $\mathfrak{gl}_n$ se e solo se $I \notin \mathfrak{sl}_n$, cioè $n \neq 0$ in $k$. Ciò vale in ogni caratteristica che non divide $n$, anche per $p = 2$.
:::

::: solution exr:kill-real-forms
1. Qui $\kappa(x, x) = 2n\operatorname{tr}(x^2)$. Per una matrice simmetrica $x \neq 0$, $\operatorname{tr}(x^2) = \sum_{i,j} x_{ij}^2 > 0$. Per una matrice antisimmetrica $x \neq 0$, $\operatorname{tr}(x^2) = -\sum_{i,j} x_{ij}^2 < 0$. Se $x$ è simmetrica e $y$ è antisimmetrica, allora $\operatorname{tr}(xy) = \operatorname{tr}((xy)^{\mathsf T}) = \operatorname{tr}(y^{\mathsf T}x^{\mathsf T}) = -\operatorname{tr}(yx)$, quindi $\operatorname{tr}(xy) = 0$. Ogni matrice è la somma di una matrice simmetrica e una antisimmetrica, e la seconda ha traccia $0$. Dunque $\mathfrak{sl}_n(\mathbb{R})$ è la somma ortogonale delle matrici simmetriche di traccia $0$ e delle matrici antisimmetriche. Le dimensioni sono $\tfrac12n(n + 1) - 1$ e $\tfrac12n(n - 1)$.
2. In $\mathfrak{sl}_2(\mathbb{R})$ il sottospazio generato da $h$ ed $e$ è una sottoalgebra, poiché $[h, e] = 2e$. In $\mathfrak{so}_3 = \mathbb{R}^3$ con il prodotto vettoriale, siano $u$ e $v$ una base di un piano $U$. Allora $u \times v \neq 0$ è ortogonale a $U$, quindi non appartiene a $U$. Dunque $U$ non è una sottoalgebra.
:::

::: solution exr:kill-affine
Scriviamo $x = (a, v)$ e $y = (b, w)$. Allora $[x, y] = (ab - ba, aw - bv)$. Quindi $V = \{(0, v)\}$ è un ideale, e $\operatorname{ad} x$ agisce su $V$ come $a$ e su $L/V \cong \mathfrak{sl}_2$ come $\operatorname{ad} a$. In una base di $L$ che estende una base di $V$, la matrice di $\operatorname{ad} x \operatorname{ad} y$ ha due blocchi diagonali, con tracce $\operatorname{tr}(ab)$ e $4\operatorname{tr}(ab)$. Quindi $\kappa(x, y) = 5\operatorname{tr}(ab)$.

La forma $\operatorname{tr}(ab)$ è non degenere su $\mathfrak{sl}_2$, quindi $\operatorname{rad} \kappa = V$, di dimensione $2$. L'ideale $V$ è abeliano, quindi $V \subseteq \operatorname{Rad} L$. L'immagine di $\operatorname{Rad} L$ in $L/V \cong \mathfrak{sl}_2$ è un ideale risolubile, quindi è $0$. Perciò $\operatorname{Rad} L = V$.

Poiché $[\mathfrak{sl}_2, \mathfrak{sl}_2] = \mathfrak{sl}_2$, $[L, L]$ contiene tutti gli $(a, 0)$. Inoltre $[h, E_{13}] = E_{13}$ e $[h, E_{23}] = -E_{23}$. Quindi $[L, L] = L$.
:::

::: solution exr:kill-compute-sl3
Il programma restituisce la matrice della @fig:kill-gram-sl3. Il test `TestSL3Gram` del pacchetto confronta ogni elemento con $6\operatorname{tr}(xy)$ e verifica il determinante. Tutti gli elementi sono $0$ oppure $\pm 6$ oppure $12$, quindi sono $0$ modulo $2$ e modulo $3$, e il rango lì è $0$. Modulo $5$ il determinante è $-3 \cdot 6^8 \equiv -3 \neq 0$, quindi il rango è $8$.
:::

::: solution exr:kill-lean
```lean
import Mathlib

example (K L : Type*) [Field K] [CharZero K] [LieRing L] [LieAlgebra K L]
    [FiniteDimensional K L]
    (h : ∀ x : L, ∀ y ∈ LieAlgebra.derivedSeries K L 1, killingForm K L x y = 0) :
    LieAlgebra.IsSolvable L := by
  exact LieAlgebra.isSolvable_of_killingForm_apply_lie_eq_zero h
```

Lean deduce il campo $K$ dal tipo di `h`. La prima componente della forma varia su $L$ e la seconda su $[L, L]$. La forma è simmetrica, quindi questa è l'ipotesi del @cor:kill-solvable-killing.
:::

::: solution exr:kill-char-two
Per la @prop:kill-sl-n, $\kappa(x, y) = 6\operatorname{tr}(xy) = 0$. Sia $I$ un ideale abeliano di $\mathfrak{sl}_3$ e supponiamo che $x \in I$ e $x \neq 0$. Per $y \in \mathfrak{sl}_3$, $[x, y] \in I$, quindi $[x, [x, y]] = 0$. In caratteristica $2$,
$$ [x, [x, y]] = x^2y - 2xyx + yx^2 = x^2y - yx^2 = [x^2, y] . $$
Quindi $x^2$ commuta con ogni $E_{ij}$, $i \neq j$. Queste generano tutte le matrici, poiché $E_{ii} = E_{ij}E_{ji}$. Quindi $x^2 = cI_3$ per un certo $c \in K$.

Su una chiusura algebrica sia $c = b^2$. Allora $(x - b)^2 = x^2 - b^2 = 0$, quindi $b$ è l'unico autovalore di $x$, e $\operatorname{tr} x = 3b = b$. Ma $\operatorname{tr} x = 0$. Dunque $b = 0$ e $x^2 = 0$.

Una matrice $x \neq 0$ di ordine $3$ con $x^2 = 0$ ha rango $1$, e $x = gE_{12}g^{-1}$ per un elemento invertibile $g$ su $K$. Il coniugio con $g^{-1}$ è un automorfismo di $\mathfrak{sl}_3$. Manda $I$ in un ideale abeliano $I'$ che contiene $E_{12}$. Allora $I'$ contiene anche $z = [E_{21}, E_{12}] = E_{22} - E_{11}$. Per il ragionamento precedente, applicato a $I'$ e $z$, si ha $z^2 = 0$. Ma $z^2 = E_{11} + E_{22} \neq 0$. Questa è una contraddizione. Quindi $\mathfrak{sl}_3$ non ha ideali abeliani non nulli, ed è semisemplice per la @prop:nsol-no-abelian.
:::

::: solution exr:kill-trace-lemma
1. Come prima, $x = s + n$ con $s = \operatorname{diag}(a_1, \dots, a_m)$. Per $y = \operatorname{diag}(\overline{a_1}, \dots, \overline{a_m})$, $[y, E_{ij}] = (\overline{a_i} - \overline{a_j})E_{ij}$, e $\overline{a_i} - \overline{a_j} = \overline{a_i - a_j}$ dipende solo da $a_i - a_j$. Quindi esiste un polinomio $r$ tale che $r(a_i - a_j) = \overline{a_i - a_j}$ e $r(0) = 0$, e $\operatorname{ad} y = r(\operatorname{ad} s)$. Come nella dimostrazione nel testo, $\operatorname{ad} s$ è un polinomio in $\operatorname{ad} x$ senza termine noto quando $x \neq 0$. Quindi $\operatorname{ad} y$ manda $B$ in $A$, e $y \in M$. Inoltre $y$ è un polinomio in $s$, quindi $ny$ è nilpotente. L'ipotesi dà $0 = \operatorname{tr}(xy) = \sum_i a_i\overline{a_i} = \sum_i |a_i|^2$. Quindi ogni $a_i$ è $0$, e $x = n$.
2. Scegliamo una base di $V$. Allora $A$, $B$ e $M$ sono spazi di matrici su $k$. Siano $A'$, $B'$ i sottospazi complessi di $\mathfrak{gl}_m(\mathbb{C})$ generati da $A$ e $B$, e sia $M'$ lo spazio delle matrici complesse $z$ con $[z, B'] \subseteq A'$. La condizione $[z, B] \subseteq A$ è un sistema di equazioni lineari omogenee a coefficienti in $k$: si applicano le funzioni lineari su $k$ che definiscono $A$ ai commutatori con una base di $B$. Le stesse equazioni definiscono $M'$ su $\mathbb{C}$. L'eliminazione fornisce una base delle soluzioni su $k$ che è anche una base su $\mathbb{C}$. Quindi $M'$ è il sottospazio complesso generato da $M$. Se $x \in M$ e $\operatorname{tr}(xy) = 0$ per ogni $y \in M$, allora ciò vale per ogni $y \in M'$. Per il lemma su $\mathbb{C}$, $x$ è nilpotente.
:::

::: solution exr:kill-simple-ideals
Lo spazio $S$ è un ideale, quindi $L = S \oplus S^{\perp}$ e $S \cap S^{\perp} = 0$ per il @lem:kill-split. Supponiamo che $S^{\perp} \neq 0$. Sia $J$ un ideale non nullo di $L$ contenuto in $S^{\perp}$ di dimensione minima. Per il @lem:kill-split ogni ideale di $J$ è un ideale di $L$, quindi $J$ ha come ideali solo $0$ e $J$. Non è abeliano, per la @prop:nsol-no-abelian. Dunque $J$ è un ideale semplice e $J \subseteq S$. Allora $J \subseteq S \cap S^{\perp} = 0$, una contraddizione. Quindi $S^{\perp} = 0$ e $S = L$.

Siano $S_1, \dots, S_r$ ideali semplici diversi a due a due. Per $i \neq j$, $S_i \cap S_j$ è un ideale di $S_i$ e di $S_j$. Se non è $0$, è uguale a entrambi, il che non è possibile. Quindi $[S_i, S_j] \subseteq S_i \cap S_j = 0$. Sia $x \in S_1 \cap (S_2 + \dots + S_r)$. Allora $[x, S_1] = 0$, poiché $x$ è una somma di elementi di $S_2, \dots, S_r$. Quindi $x$ appartiene al centro di $S_1$, che è un ideale di $S_1$ diverso da $S_1$, dunque è $0$. Lo stesso vale per ogni $S_i$ al posto di $S_1$. Quindi la somma è diretta e gli ideali semplici sono in numero finito. Per l'unicità, gli $L_i$ sono qui tutti gli ideali semplici. L'enunciato che $\kappa(L_i, L_j) = 0$ segue come nel testo.
:::

::: solution exr:kill-classical
1. Abbiamo $M_{12}^2 = -E_{11} - E_{22}$, quindi $\operatorname{tr}(M_{12}^2) = -2$. Moltiplicando le unità matriciali, per $j \ge 3$ si ha $[M_{12}, M_{1j}] = M_{2j}$ e $[M_{12}, M_{2j}] = -M_{1j}$. Inoltre $[M_{12}, M_{ab}] = 0$ per $a, b \ge 3$, e $[M_{12}, M_{12}] = 0$. Dunque $(\operatorname{ad} M_{12})^2$ vale $-1$ sui $2(n - 2)$ vettori $M_{1j}$, $M_{2j}$ e $0$ sugli altri. La sua traccia è $-2(n - 2)$.

Sia $\{a, b\} \neq \{c, d\}$. Allora qualche indice appartiene a esattamente uno dei due insiemi, diciamo $a$. Sia $g$ la matrice diagonale con $-1$ nella posizione $a$ e $1$ nelle altre. L'applicazione $x \mapsto gxg^{-1}$ è un automorfismo di $\mathfrak{so}_n$, poiché $g$ è ortogonale. Manda $M_{ab}$ in $-M_{ab}$ e $M_{cd}$ in $M_{cd}$. Un automorfismo conserva $\kappa$ (@prop:kill-iso), quindi $\kappa(M_{ab}, M_{cd}) = -\kappa(M_{ab}, M_{cd}) = 0$. Allo stesso modo $\operatorname{tr}(M_{ab}M_{cd}) = 0$. Anche una matrice di permutazione è ortogonale. Il coniugio con una di queste manda $M_{12}$ in un qualsiasi $M_{ab}$, quindi $\kappa(M_{ab}, M_{ab}) = -2(n - 2)$ e $\operatorname{tr}(M_{ab}^2) = -2$. Dunque $\kappa$ e $(n - 2)\operatorname{tr}(xy)$ coincidono su una base.
2. Gli elementi di $\mathfrak{sp}_{2n}$ hanno i blocchi $a$, $b$ nelle righe superiori e $c$, $-a^{\mathsf T}$ nelle righe inferiori, con $b$ e $c$ simmetriche. Quindi $\operatorname{ad} x$ ha gli autovalori $t_i - t_j$ per tutte le coppie $(i, j)$, da $a$, e $t_i + t_j$ e $-(t_i + t_j)$ per $i \le j$, da $b$ e $c$. Sia $P = \sum_i t_i^2$ e $Q = (\sum_i t_i)^2$. Allora
$$ \sum_{i,j}(t_i - t_j)^2 = 2nP - 2Q, \qquad 2\sum_{i \le j}(t_i + t_j)^2 = \sum_{i,j}(t_i + t_j)^2 + \sum_i(2t_i)^2 = 2nP + 2Q + 4P . $$
La somma è $\kappa(x, x) = (4n + 4)P$. Poiché $\operatorname{tr}(x^2) = 2P$, questa è $(2n + 2)\operatorname{tr}(x^2)$, come nel punto 2 della proposizione.
:::

::: solution exr:kill-derivations-inner
1. L'applicazione $x \mapsto \operatorname{tr}(D \operatorname{ad} x)$ è una funzione lineare su $L$. Poiché $\kappa$ è non degenere, essa è $\kappa(d, \cdot)$ per un opportuno $d \in L$. Allora $\operatorname{tr}(E \operatorname{ad} x) = \operatorname{tr}(D \operatorname{ad} x) - \kappa(d, x) = 0$ per ogni $x$. L'applicazione $E$ è una derivazione, quindi $\operatorname{ad}(Ex) = [E, \operatorname{ad} x]$ per l'@eq:kill-der-ad. La forma $\operatorname{tr}(ab)$ su $\mathfrak{gl}(L)$ è invariante, e
$$ \kappa(Ex, y) = \operatorname{tr}([E, \operatorname{ad} x]\operatorname{ad} y) = \operatorname{tr}(E[\operatorname{ad} x, \operatorname{ad} y]) = \operatorname{tr}(E \operatorname{ad}[x, y]) = 0 . $$
Quindi $Ex = 0$ per ogni $x$, poiché $\kappa$ è non degenere. Dunque $D = \operatorname{ad} d$.
2. L'applicazione $\operatorname{ad} m$ manda l'ideale $L$ in $L$ stesso, ed è una derivazione di $L$. Per il punto 1 esiste $x \in L$ tale che $[m, y] = [x, y]$ per ogni $y \in L$. Quindi $m - x \in C$, e $M = L + C$. Inoltre $L \cap C = Z(L) = 0$. Lo spazio $C$ è un ideale di $M$, per l'identità di Jacobi: per $c \in C$, $m \in M$ e $y \in L$, $[[m, c], y] = [m, [c, y]] - [c, [m, y]] = 0$.
:::

::: solution exr:kill-char-poly
1. Sia $p_j(x) = \operatorname{tr}((\operatorname{ad} x)^j)$. Per le identità di Newton, ogni $c_i$ è un polinomio in $p_1, \dots, p_i$ a coefficienti razionali. Dunque basta mostrare che $p_j$ è invariante. Poniamo $a = \operatorname{ad} x$ e $b = \operatorname{ad} y$. Allora $\operatorname{ad}(x + s[y, x]) = a + s[b, a]$. Per la regola del prodotto e $\operatorname{tr}(uv) = \operatorname{tr}(vu)$, la derivata di $\operatorname{tr}((a + s[b, a])^j)$ in $s = 0$ è
$$ j\operatorname{tr}(a^{j-1}[b, a]) = j\operatorname{tr}(a^{j-1}ba) - j\operatorname{tr}(a^{j-1}ab) = j\operatorname{tr}(a^jb) - j\operatorname{tr}(a^jb) = 0 . $$
Con gli autovalori $\lambda_i$ di $\operatorname{ad} x$, si ha $c_2 = \sum_{i<j}\lambda_i\lambda_j = \tfrac12(p_1^2 - p_2)$, e $p_2(x) = \kappa(x, x)$. Se $L = [L, L]$, allora $\operatorname{ad} x$ è una somma di commutatori, quindi $p_1 = 0$ e $c_2(x) = -\tfrac12\kappa(x, x)$.
2. Supponiamo prima di tutto $x = \operatorname{diag}(a_1, a_2, a_3)$. Gli autovalori di $\operatorname{ad} x$ sono $0$ con molteplicità due e $\pm(a_i - a_j)$ per $i < j$. Siano $u_1, u_2, u_3$ i tre quadrati $(a_i - a_j)^2$. Allora $\det(T - \operatorname{ad} x) = T^2(T^2 - u_1)(T^2 - u_2)(T^2 - u_3)$ e
$$ c_2 = -(u_1 + u_2 + u_3), \qquad c_4 = u_1u_2 + u_1u_3 + u_2u_3, \qquad c_6 = -u_1u_2u_3 . $$
Qui $a_1 + a_2 + a_3 = 0$ e $p = a_1a_2 + a_1a_3 + a_2a_3$. Dunque $\sum_i a_i^2 = -2p$, e $u_1 + u_2 + u_3 = 2\sum_i a_i^2 - 2p = -6p$. Di conseguenza $c_2 = 6p$. Il prodotto $u_1u_2u_3$ è il discriminante $-4p^3 - 27q^2$ di $T^3 + pT - q$, quindi $c_6 = 4p^3 + 27q^2$.

Per $c_4$, sia $l$ il terzo indice. Allora $(a_i - a_j)^2 = (a_i + a_j)^2 - 4a_ia_j = a_l^2 - 4a_ia_j$, e $a_ia_j = p - a_l(a_i + a_j) = p + a_l^2$. Quindi il quadrato è $-3a_l^2 - 4p$. La somma dei prodotti di due dei numeri $-3a_l^2 - 4p$ è $9\sum_{l<m}a_l^2a_m^2 + 24p\sum_l a_l^2 + 48p^2$. Con $\sum_{l<m}a_l^2a_m^2 = p^2 - 2a_1a_2a_3(a_1 + a_2 + a_3) = p^2$, si ottiene $9p^2 - 48p^2 + 48p^2 = 9p^2$.

Entrambi i membri delle tre equazioni sono invarianti per coniugio, quindi valgono per ogni $x$ con autovalori distinti. Sono polinomi, quindi valgono per ogni $x \in \mathfrak{sl}_3$, come nella soluzione dell'@exr:kill-sl-n.

Supponiamo che $F(c_2, c_6) = 0$ su $\mathfrak{sl}_3$ per un polinomio $F$ in due variabili. Ciascuna coppia $(p, q) \in \mathbb{C}^2$ proviene da qualche $x \in \mathfrak{sl}_3$, per esempio la matrice compagna di $T^3 + pT - q$. Dati dei numeri complessi $r$ e $s$, poniamo $p = r/6$ e $q$ con $27q^2 = s - 4p^3$. Allora $F(r, s) = 0$ per ogni $r$ e $s$, e dunque $F = 0$.
:::

::: solution exr:kill-cartan-thesis
1. Poniamo $J = I \cap I^{\perp}$. Si tratta di un ideale per la @prop:kill-perp-ideal. Siano $x, y \in J$ e $z \in L$. Allora $\kappa([x, y], z) = \kappa(x, [y, z]) = 0$, poiché $x \in I^{\perp}$ e $[y, z] \in I$. Quindi $[x, y] \in \operatorname{rad} \kappa = 0$ e $J$ è abeliano. Per il @lem:kill-abelian-ideal, $J \subseteq \operatorname{rad} \kappa = 0$.
2. Procediamo per induzione su $\dim L$. Sia $I$ un ideale non nullo di $L$ di dimensione minima. Per il punto 1 e la formula per la dimensione, $L = I \oplus I^{\perp}$ e $[I, I^{\perp}] \subseteq I \cap I^{\perp} = 0$. Quindi ogni ideale di $I$ è un ideale di $L$, e lo stesso vale per $I^{\perp}$. L'ideale $I$ non è abeliano, per il @lem:kill-abelian-ideal. Dunque $I$ è semplice. Se $I^{\perp} \neq 0$, la sua forma di Killing è la restrizione di $\kappa$ (@prop:kill-ideal-restriction). È non degenere, poiché $L$ è la somma ortogonale di $I$ e $I^{\perp}$. Per induzione $I^{\perp}$ è una somma diretta di ideali semplici, e questi sono ideali di $L$.
3. Nella Sezione 4.6 l'ipotesi è $\operatorname{Rad} L = 0$. Lì $I \cap I^{\perp}$ ha forma di Killing $0$ e il @cor:kill-solvable-killing, che richiede caratteristica $0$, lo rende risolubile. La non degenerazione di $\kappa$ deriva anche dal criterio di Cartan. Con l'ipotesi che $\kappa$ sia non degenere, un breve calcolo con le parentesi di Lie è sufficiente, e il campo non conta. Il prezzo è un'ipotesi più forte: per l'@exr:kill-char-two, in caratteristica $2$ un'algebra semisemplice può avere $\kappa = 0$.
:::
