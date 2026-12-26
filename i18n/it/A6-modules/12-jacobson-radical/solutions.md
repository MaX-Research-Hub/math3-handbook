---
title: Soluzioni
source: content/A6-modules/12-jacobson-radical/solutions.md
source_hash: "fce4321c"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:jrad-radical
1. Gli ideali massimali sono $(2)$ e $(3)$, quindi $J(\mathbb{Z}/12) = (2) \cap (3) = (6) = \{0, 6\}$.
2. Poniamo $x = -12$. Allora $x^2 = 144 = 0$ in $\mathbb{Z}/72$, quindi $(1 - x)^{-1} = 1 + x = -11 = 61$. Verifichiamo: $13 \cdot 61 = 793 = 11 \cdot 72 + 1$.
3. Prendiamo $r = 1$. Allora $1 - r \cdot 3 = -2$ non è un elemento invertibile di $\mathbb{Z}$.
:::

::: answer chk:jrad-examples
1. Gli ideali massimali sono $(3)$ e $(5)$, quindi $J = (15)$. Allora $15^2 = 225 = 5 \cdot 45$, quindi $J^2 = 0$ e $m = 2$.
2. $J$ è l'insieme delle matrici triangolari superiori a diagonale nulla, di dimensione $3$, e $J^2 = kE_{13}$, di dimensione $1$.
3. Qui $10 = 5 \cdot 2$, quindi $q = 5$, $m = 2$ e $J = (g^2 - 1)$. Per la @prop:jrad-group-algebra ci sono cinque strati $J^i/J^{i+1}$, ciascuno di dimensione $2$, e $\dim J = 8$.
:::

::: answer chk:jrad-nakayama
1. Sì. $J(\mathbb{Z}/9) = (3)$, e modulo $3$ le immagini sono $(0, 1)$ e $(1, 0)$, una base di $\mathbb{F}_3^2$. Quindi, per il @cor:jrad-lift-generators, i due vettori generano.
2. No. L'anello è locale con $\mathfrak{m} = 3\mathbb{Z}_{(3)}$, e $R/\mathfrak{m}R = \mathbb{F}_3$ ha dimensione $1$. Quindi gli insiemi minimali di generatori hanno un solo elemento, per esempio $\{2\}$, poiché $2$ è un elemento invertibile.
3. $x^3 = x \cdot x^2$, quindi l'ideale è $(x^2)$, e $\{x^2\}$ è un insieme minimale di generatori.
:::

::: answer chk:jrad-artinian
1. $J = (6)$, $J^2 = (36)$ e $6^3 = 216 = 3 \cdot 72$, quindi $k = 3$. I moduli semplici sono $\mathbb{Z}/2$ e $\mathbb{Z}/3$, uno per ogni ideale massimale.
2. $L_1$ è l'identità, con traccia $3 = 0$. $L_g$ e $L_{g^2}$ permutano la base $1, g, g^2$ senza punti fissi, quindi le loro tracce sono $0$. Così ogni $\operatorname{tr}(L_{ax})$ vale $0$, mentre $J$ ha dimensione $2$. Il punto 2 non vale, poiché $\operatorname{char} k = 3$.
:::

::: answer chk:jrad-hopkins
1. $R/J = \mathbb{Z}/6$ ha lunghezza $2$, $J/J^2 = (6)/(36)$ ha $6$ elementi e lunghezza $2$, e $J^2 = \{0, 36\}$ ha lunghezza $1$. Quindi $\ell = 5$, il numero di fattori primi di $72 = 2^3 \cdot 3^2$.
2. Gli strati hanno dimensioni $2, 2, 2$, e i moduli semplici hanno dimensione $1$, poiché $R/J \cong \mathbb{F}_3[C_2] \cong \mathbb{F}_3 \times \mathbb{F}_3$. Quindi la lunghezza è $6$.
3. No. Non è noetheriano (@prop:flen-prufer), e un modulo di lunghezza finita è noetheriano.
:::

::: answer chk:jrad-idempotents
1. Qui $n = 3^2 - 3 = 6$ e $n^2 = 0$ in $\mathbb{Z}/36$, quindi un passo basta: $3 \cdot 9 - 2 \cdot 27 = -27 = 9$. Verifichiamo: $81 = 9$ e $9 \equiv 3 \pmod 6$.
2. $a^2 = E_{11} + E_{12}$, quindi $a$ è un idempotente. $T_2(k)a = k(E_{11} + E_{12})$, che non è $kE_{11} = T_2(k)E_{11}$. Sono isomorfi: $y \mapsto ya$ e $z \mapsto zE_{11}$ sono applicazioni inverse, poiché $aE_{11} = E_{11}$ e $E_{11}a = a$.
3. Sono $9\mathbb{Z}/72 \cong \mathbb{Z}/8$, con cima $\mathbb{Z}/2$, e $64\mathbb{Z}/72 = 8\mathbb{Z}/72 \cong \mathbb{Z}/9$, con cima $\mathbb{Z}/3$.
:::

## Esercizi

::: solution exr:jrad-z360
1. $360 = 2^3 \cdot 3^2 \cdot 5$, quindi gli ideali massimali sono $(2)$, $(3)$, $(5)$ e $J = (30)$, con $360/30 = 12$ elementi. $J^2 = (900) = (180) \neq 0$, poiché $\gcd(900, 360) = 180$. $30^3 = 27000 = 75 \cdot 360$, quindi $J^3 = 0$ e $m = 3$.
2. $R/J \cong \mathbb{Z}/30 \cong \mathbb{F}_2 \times \mathbb{F}_3 \times \mathbb{F}_5$, per il @thm:rcrt-crt.
:::

::: solution exr:jrad-kx3
1. L'unico ideale massimale è $(x)$, quindi $J = (x)$, $J^2 = (x^2)$ e $J^3 = 0$.
2. $x^3 - x = x(x - 1)(x + 1)$. Se $\operatorname{char} k \neq 2$, le tre radici sono distinte, quindi $R \cong k^3$ per il @thm:rcrt-crt e $J = 0$. Se $\operatorname{char} k = 2$, allora $x^3 - x = x(x + 1)^2$, gli ideali massimali sono $(x)$ e $(x + 1)$, e $J = (x^2 + x)$. Allora $J^2 = (x^2(x + 1)^2) = 0$, e $R/J \cong k \times k$.
:::

::: solution exr:jrad-one-minus
1. $x^2 = 3E_{13}$ e $x^3 = 0$, quindi
$$ (1 - x)^{-1} = 1 + x + x^2 = \begin{bmatrix} 1 & 1 & 5 \\ 0 & 1 & 3 \\ 0 & 0 & 1 \end{bmatrix} . $$
La prima riga di $(1 - x)(1 + x + x^2)$ è $(1, 1 - 1, 5 - 3 - 2) = (1, 0, 0)$, la seconda è $(0, 1, 3 - 3) = (0, 1, 0)$, e la terza è $(0, 0, 1)$.
2. $u + x = u(1 + u^{-1}x)$. Poiché $u^{-1}$ e $x$ commutano, $(u^{-1}x)^m = u^{-m}x^m = 0$ per $m$ sufficientemente grande. Per la @prop:jrad-unit-criterion, $1 + u^{-1}x$ è un elemento invertibile, e così anche $u + x$.
3. $u + x = \begin{bmatrix} 0 & 0 \\ 1 & 0 \end{bmatrix}$ ha determinante $0$. Qui $ux = -E_{22}$ e $xu = -E_{11}$, quindi $u$ e $x$ non commutano.
:::

::: solution exr:jrad-which
Per $\mathbb{Q}[x]$: se $f \in J$, allora $1 + xf$ è un elemento invertibile per la condizione 4 del @thm:jrad-characterizations con $r = -x$. Gli elementi invertibili sono le costanti non nulle, quindi $xf$ è costante e $f = 0$. Lo stesso ragionamento funziona in $\mathbb{Z}[x]$, i cui elementi invertibili sono $\pm 1$. Quindi entrambi i radicali sono $0$. In $k[[x]] \times k$ gli ideali massimali sono $(x) \times k$ e $k[[x]] \times 0$, quindi $J = (x) \times 0$. $M_2(\mathbb{F}_2)$ è semplice per il @thm:artw-matrix-simple, e $J \neq R$, quindi $J = 0$.
:::

::: solution exr:jrad-product
1. Un modulo semplice su $R \times S$ è annullato da $0 \times S$ oppure da $R \times 0$, poiché $(1, 0)$ e $(0, 1)$ sono idempotenti centrali con somma $1$. Quindi i moduli semplici sono i moduli semplici di $R$ e quelli di $S$, e per la condizione 2 del @thm:jrad-characterizations, $J(R \times S) = J(R) \times J(S)$.
2. $J(\mathbb{Z}/8) = (2)$ e $J(\mathbb{Z}/9) = (3)$. Le coppie in $(2) \times (3)$ corrispondono alle classi modulo $72$ divisibili per $2$ e per $3$, quindi $J(\mathbb{Z}/72) = (6)$.
:::

::: solution exr:jrad-matrix
1. Sia $A \in M_n(J(R))$. L'elemento d'angolo $1 - a_{11}$ di $1 - A$ è un elemento invertibile, quindi operazioni per righe e colonne trasformano $1 - A$ in una matrice a blocchi con angolo $1 - a_{11}$ e blocco inferiore $1 - A'$. Gli elementi di $A'$ sono $a_{ij} + a_{i1}(1 - a_{11})^{-1}a_{1j}$, in $J(R)$. Per induzione $1 - A$ è un elemento invertibile. Per ogni $Y$, $YA \in M_n(J(R))$, quindi $1 - YA$ è un elemento invertibile e $A \in J(M_n(R))$. Viceversa, sia $X \in J(M_n(R))$, e sia $x = x_{ij}$ un suo elemento. Allora $xE_{11} = E_{1i}XE_{j1}$ appartiene all'ideale $J(M_n(R))$. Per $r \in R$, $1 - (rE_{11})(xE_{11}) = \operatorname{diag}(1 - rx, 1, \dots, 1)$ è un elemento invertibile. Il suo inverso ha elemento d'angolo $v$ con $v(1 - rx) = (1 - rx)v = 1$. Quindi $x \in J(R)$.
2. $J(M_2(\mathbb{Z}/4)) = M_2(2\mathbb{Z}/4)$ e $J(M_2(k[[x]])) = M_2(xk[[x]])$.
:::

::: solution exr:jrad-semilocal-fractions
1. $a/b$ è un elemento invertibile esattamente quando $\gcd(a, 6) = 1$. Quindi gli elementi non invertibili sono $2R \cup 3R$. Sia $I$ un ideale con $a \in I \setminus 2R$ e $a' \in I \setminus 3R$. Se $I$ è proprio, allora $a \in 3R$ e $a' \in 2R$. Con un denominatore comune primo con $6$, $a + a'$ ha quindi un numeratore primo con $6$, così $a + a' \in I$ è un elemento invertibile. Dunque un ideale proprio è contenuto in $2R$ oppure in $3R$. Questi sono massimali, poiché $R/2R \cong \mathbb{Z}/2$ e $R/3R \cong \mathbb{Z}/3$. Quindi $J(R) = 2R \cap 3R = 6R$. L'applicazione $\mathbb{Z} \to R/6R$ è suriettiva, poiché $b$ è invertibile modulo $6$, con nucleo $6\mathbb{Z}$, quindi $R/J(R) \cong \mathbb{Z}/6$.
2. $2$ e $3$ non sono elementi invertibili, mentre $2 + 3 = 5$ lo è. Quindi gli elementi non invertibili non formano un ideale. $J(\mathbb{Z}) = 0$, mentre $J(R) \cap \mathbb{Z} = 6\mathbb{Z}$, quindi il radicale di un sottoanello può non essere $J(R) \cap \mathbb{Z}$.
:::

::: solution exr:jrad-kxy
1. $\mathfrak{m}/\mathfrak{m}^2$ ha per base $x$, $y$ su $k$, quindi per la @prop:jrad-minimal-generators ogni insieme minimale di generatori ha $2$ elementi. Un ideale principale avrebbe un solo generatore.
2. $x + y^2 \equiv x$ e $y + x^3 \equiv y$ modulo $\mathfrak{m}^2$, quindi le loro immagini formano una base. Per il @cor:jrad-lift-generators, i due elementi generano $\mathfrak{m}$.
3. Non è minimale, poiché $x$ e $y$ generano già. Ciascuna coppia di $x$, $y$, $x + y$ ha immagini linearmente indipendenti in $\mathfrak{m}/\mathfrak{m}^2$, quindi tutti e tre i sottoinsiemi con due elementi generano $\mathfrak{m}$.
:::

::: solution exr:jrad-nakayama-fails
1. Sia $J^k = 0$. Se $JM = M$, allora $J^2 M = J(JM) = JM = M$, e per induzione $J^i M = M$ per ogni $i \geq 1$. Quindi $M = J^k M = 0$. Se $R$ è artiniano a sinistra, allora $J$ è nilpotente per il @thm:jrad-artinian-nilpotent.
2. Sia $\mathfrak{m}$ un ideale sinistro massimale e $M = R/\mathfrak{m}$, semplice e generato da un elemento. $IM$ è un sottomodulo, quindi è $0$ oppure $M$. Non è $M$, poiché $M \neq 0$. Quindi $I \subseteq \operatorname{Ann}(M) \subseteq \mathfrak{m}$. Poiché $\mathfrak{m}$ è arbitrario, $I \subseteq J(R)$.
:::

::: solution exr:jrad-lift-z
1. Per $5$: $n = 20$ e $n^2 = 0$ in $\mathbb{Z}/100$, quindi un passo dà $3 \cdot 25 - 2 \cdot 125 = -175 = 25$. Per $6$: $3 \cdot 36 - 2 \cdot 216 = -324 = 76$. Allora $25 \cdot 76 = 1900 = 0$ e $25 + 76 = 1$. Poiché $25 \equiv 1 \pmod 4$ e $25 \equiv 0 \pmod{25}$, il sollevamento $25$ è l'identità di $\mathbb{Z}/4$, e $76$ è l'identità di $\mathbb{Z}/25$.
2. $n = 20$, $n^2 = 400 \neq 0$ e $n^4 = 0$ in $\mathbb{Z}/1000$, quindi servono al più due passi. Sono $5 \mapsto -175 = 825$ e $825 \mapsto 3 \cdot 625 - 2 \cdot 625 = 625$, poiché $825^2 = 825^3 = 625$. Il primo passo non basta: $825^2 - 825 = 800$.
:::

::: solution exr:jrad-klein
1. $R' \cong \mathbb{F}_2[a, b]/(a^2, b^2)$, poiché $a^2 = 1 + g^2 = 0$ e $b^2 = 0$. Sia $\mathfrak{m}$ il sottospazio generato da $a$, $b$, $ab$. Allora $\mathfrak{m}^2 = \mathbb{F}_2 ab$ e $\mathfrak{m}^3 = 0$, quindi $\mathfrak{m} \subseteq J(R')$ per la @prop:jrad-nil-in-radical. Inoltre $R'/\mathfrak{m} \cong \mathbb{F}_2$ è un campo, quindi $\mathfrak{m}$ è massimale, $J(R') = \mathfrak{m}$, e $R'$ è locale.
2. $R \cong \mathbb{F}_2[s]/(s^4)$ con $s = g + 1$, e i suoi ideali sono gli $(s^i)$ per $0 \leq i \leq 4$. Sono $5$ ideali. In $R'$, un elemento non nullo $x = \alpha a + \beta b + \gamma ab$ soddisfa $ax = \beta ab$ e $bx = \alpha ab$, quindi ogni ideale non nullo contiene $ab$. Gli ideali sono $0$, $\mathbb{F}_2 ab$, i tre ideali $\mathbb{F}_2 v + \mathbb{F}_2 ab$ per le rette $\mathbb{F}_2 v$ di $\mathfrak{m}/\mathfrak{m}^2 \cong \mathbb{F}_2^2$, poi $\mathfrak{m}$ e $R'$. Sono $7$ ideali, quindi $R \not\cong R'$.
:::

::: solution exr:jrad-commutative-artinian
1. $J = J(R)$ è nilpotente (@thm:jrad-artinian-nilpotent), e $R/J \cong k_1 \times \dots \times k_r$ con campi $k_i$ (@thm:jrad-semisimple-quotient, @thm:artw-commutative). Per la @prop:jrad-lift-orthogonal gli elementi identità dei $k_i$ si sollevano a idempotenti ortogonali completi $e_i$, e $R \cong Re_1 \times \dots \times Re_r$. Un ideale massimale di $Re_i$ è primo, quindi contiene l'ideale nilpotente $Je_i$. Poiché $Re_i/Je_i \cong k_i$ è un campo, $Je_i$ è l'unico ideale massimale, e $Re_i$ è locale.
2. Gli ideali massimali sono $(x)$ e $(x - 1)$, quindi $J = (x^2 - x)$ e $x$ è un idempotente modulo $J$. Qui $n = x^2 - x$ soddisfa $n^2 = x^2(x - 1)^2 = 0$, quindi un passo basta. Poiché $x^3 = x^2$ in $R$, il passo dà $e = 3x^2 - 2x^3 = x^2$. Allora $e \equiv 0 \pmod{x^2}$ e $e \equiv 1 \pmod{x - 1}$, quindi $R \cong R(1 - e) \times Re \cong k[x]/(x^2) \times k$.
:::

::: solution exr:jrad-lift-conjugate
1. Sia $d = e - f$. Allora $d^2 = e - 2ef + f$ e $d^3 = d^2 d = e - f = d$. Quindi $d(1 - d^2) = 0$. Poiché $d \in N$ è nilpotente, $1 - d^2$ è un elemento invertibile, e $d = 0$.
2. $u = 1 - bE_{12}$ ha inverso $1 + bE_{12}$, e $uE_{11}u^{-1} = E_{11}(1 + bE_{12}) = E_{11} + bE_{12}$, poiché $E_{12}E_{11} = 0$.
3. $eu = ef = uf$, poiché $e(1 - e) = 0$ e $(1 - f)f = 0$. Modulo $J(R)$, $u \equiv e^2 + (1 - e)^2 = 1$, quindi $u$ è un elemento invertibile per la @prop:jrad-unit-criterion. Allora $y \mapsto yu$ manda $Re$ in $Rf$, poiché $yeu = yuf$, con inversa $z \mapsto zu^{-1}$, poiché $fu^{-1} = u^{-1}e$.
:::

::: solution exr:jrad-triangular-ring
1. Sia $I$ l'insieme in questione, e $\pi : T_2(R) \to R \times R$ l'applicazione sulla diagonale, un omomorfismo di anelli. Allora $I = \pi^{-1}(J(R) \times J(R))$ è un ideale. Per $X \in I$, $1 - X$ è triangolare superiore con elementi diagonali invertibili $u$, $v$, quindi è un elemento invertibile, con inversa $\begin{bmatrix} u^{-1} & -u^{-1}wv^{-1} \\ 0 & v^{-1} \end{bmatrix}$, dove $w$ è l'elemento d'angolo di $1 - X$. Poiché $I$ è un ideale, $YX \in I$ per ogni $Y$, quindi $1 - YX$ è un elemento invertibile. Dunque $I \subseteq J(T_2(R))$ per la condizione 4 del @thm:jrad-characterizations. Viceversa $\pi$ è suriettiva, quindi manda $J(T_2(R))$ in $J(R \times R) = J(R) \times J(R)$, per la @prop:jrad-quotient e l'@exr:jrad-product.
2. $J(T_2(\mathbb{Z})) = \mathbb{Z}E_{12}$, poiché $J(\mathbb{Z}) = 0$. $J(T_2(\mathbb{Z}/4))$ è l'insieme delle matrici con diagonale in $2\mathbb{Z}/4$. Il prodotto di $\begin{bmatrix} 2a & b \\ 0 & 2c \end{bmatrix}$ e $\begin{bmatrix} 2a' & b' \\ 0 & 2c' \end{bmatrix}$ è $2(ab' + bc')E_{12}$, quindi $J^2 = (2\mathbb{Z}/4)E_{12} \neq 0$. Allora $J^3 = J^2 J = 0$, quindi $m = 3$.
:::

::: solution exr:jrad-jacobson1945
1. Sia $(x \circ y) \circ z$ sia $x \circ (y \circ z)$ valgono $x + y + z - xy - xz - yz + xyz$, e $x \circ 0 = 0 \circ x = x$. Inoltre $(1 - x)(1 - y) = 1 - x - y + xy = 1 - x \circ y$.
2. $y \circ x = 0$ esattamente quando $(1 - y)(1 - x) = 1$. Quindi $x$ è quasi-regolare a sinistra esattamente quando $1 - x$ ha un inverso sinistro, che è allora $1 - y$. Per la condizione 3 del @thm:jrad-characterizations, $J(R)$ è un ideale sinistro di elementi quasi-regolari a sinistra. Se $L$ è un ideale sinistro di questo tipo e $x \in L$, allora ogni $rx \in L$, quindi $1 - rx$ ha un inverso sinistro, e $x \in J(R)$.
3. $y \circ x = 0$ significa $y(x - 1) = x$. Poiché $\gcd(x, x - 1) = 1$, questo richiede $x - 1 = \pm 1$, quindi $x \in \{0, 2\}$, con $y = x$. Un ideale non nullo di $2\mathbb{Z}$ è un gruppo $2m\mathbb{Z}$, che è infinito, quindi il più grande ideale contenuto in $\{0, 2\}$ è $0$.
:::

::: solution exr:jrad-hopkins1939
1. Ogni prodotto è $0$, quindi ogni sottogruppo è un ideale sinistro. Per la @prop:flen-prufer gli ideali sinistri soddisfano la condizione della catena discendente ma non quella ascendente. Se $e$ fosse un $1$, allora $a = ea = 0$ per ogni $a$.
2. $R'$ è associativo, poiché entrambi i prodotti di tre elementi hanno la forma $(mnl, \ \dots)$ con secondo elemento $mnc + mlb + nla$. L'identità è $(1, 0)$. $N = 0 \times \mathbb{Z}(p^\infty)$ soddisfa $(m, a)(0, b) = (0, mb)$ e $N^2 = 0$. Ogni sottogruppo di $\mathbb{Z}(p^\infty)$ è chiuso per moltiplicazione, quindi $0 \times H_0 \subset 0 \times H_1 \subset \cdots$ è una catena di ideali sinistri che non si arresta. Gli ideali sinistri $2^j\mathbb{Z} \times \mathbb{Z}(p^\infty)$ formano una catena che decresce all'infinito.
3. Per il @thm:jrad-hopkins-levitzki, $R$ è noetheriano a sinistra. Se ogni sottogruppo di $I$ fosse un ideale sinistro, i gruppi $H_k$ in $I$ darebbero una catena ascendente di ideali sinistri che non si arresta.
:::

::: solution exr:jrad-compute
1. Su $\mathbb{F}_2$, per $n = 1, \dots, 12$: $[1]$, $[1, 1]$, $[3]$, $[1, 1, 1, 1]$, $[5]$, $[3, 3]$, $[7]$, otto $1$, $[9]$, $[5, 5]$, $[11]$, $[3, 3, 3, 3]$. Su $\mathbb{F}_3$, per $n = 1, \dots, 7$: $[1]$, $[2]$, $[1, 1, 1]$, $[4]$, $[5]$, $[2, 2, 2]$, $[7]$. Su $\mathbb{F}_5$, per $n = 1, \dots, 5$: $[1]$, $[2]$, $[3]$, $[4]$, cinque $1$. Ogni elenco ha $q$ elementi uguali a $m$, come afferma la @prop:jrad-group-algebra.
2. Due strati significano $q = 2$, quindi $n \equiv 2 \pmod 4$: $n = 2, 6, 10$.
3. $[1, 2, 1]$ per $\mathbb{F}_2[C_2 \times C_2]$, $[4]$ per $\mathbb{F}_3[C_2 \times C_2]$, $[5, 1]$ per $\mathbb{F}_2[S_3]$ e $[2, 2, 2]$ per $\mathbb{F}_3[S_3]$. L'elenco $[4]$ significa $J = 0$, poiché $3$ non divide $4$.
:::

::: solution exr:jrad-lean
Mathlib ha il risultato come `IsNilpotent.isUnit_one_sub`, per ogni anello.

```lean
example {R : Type*} [Ring R] {x : R} (hx : IsNilpotent x) : IsUnit (1 - x) :=
  hx.isUnit_one_sub
```
:::
