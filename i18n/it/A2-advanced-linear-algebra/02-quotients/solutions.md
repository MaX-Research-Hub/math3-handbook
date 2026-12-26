---
title: Soluzioni
source: content/A2-advanced-linear-algebra/02-quotients/solutions.md
source_hash: "7fea5c37"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:quo-cosets
1. $(5, 5) - (3, 1) = (2, 4) = 2(1, 2)$ appartiene a $W$, quindi le prime due classi laterali sono uguali. $(4, 4) - (3, 1) = (1, 3)$ non è un multiplo di $(1, 2)$, quindi le ultime due non lo sono.
2. Sono le rette verticali $\{(a, b, t) : t \in \mathbb{R}\}$, una per ogni punto $(a, b)$ del piano $z = 0$.
3. Il sottospazio ha $2^2 = 4$ vettori, e le classi laterali scompongono i 16 vettori di $\mathbb{F}_2^4$ in $16/4 = 4$ classi di 4 vettori ciascuna.
:::

::: answer chk:quo-quotient-space
1. La retta ha la base a scala $(1, 1, 1)$ con il pivot nella colonna 1. La forma normale è $(2, 3, 5) - 2(1, 1, 1) = (0, 1, 3)$, e $\dim \mathbb{R}^3/W = 3 - 1 = 2$.
2. Per la @prop:quo-coset-equal, $v + W = 0 + W$ esattamente quando $v - 0 = v$ appartiene a $W$, e $0 + W$ è lo zero di $V/W$.
:::

::: answer chk:quo-first-isomorphism
1. $\ker T$ è il sottospazio generato da $(1, -1, 1)$. Le classi laterali sono le rette parallele a esso. L'isomorfismo manda la retta per $v$ in $T(v)$, e $T$ è suriettiva su $\mathbb{R}^2$ poiché $T(1, 0, 0) = (1, 0)$ e $T(0, 0, 1) = (0, 1)$. Quindi $\mathbb{R}^3/\ker T \cong \mathbb{R}^2$.
2. Quando $W$ è l'asse $y$, $T$ è nulla su $W$, quindi si fattorizza attraverso $\mathbb{R}^2/W$. Quando $W$ è l'asse $x$ non si fattorizza, poiché $T(1, 0) = 1 \neq 0$.
:::

::: answer chk:quo-more-isomorphisms
1. $U \cap W$ è il sottospazio generato da $e_2$ e $U + W$ il sottospazio generato da $e_1, e_2, e_3$. Entrambi i membri hanno dimensione $2 - 1 = 3 - 2 = 1$.
2. Per il @thm:quo-correspondence, i sottospazi di $\mathbb{R}^3$ che contengono $W$: il piano $W$ stesso, che dà $\{0\}$, e $\mathbb{R}^3$, che dà tutta la retta $\mathbb{R}^3/W$.
:::

::: answer chk:quo-codimension
1. L'applicazione $p \mapsto (p(0), p'(0))$ in $\mathbb{R}^2$ è lineare e suriettiva, con $1 \mapsto (1, 0)$ e $x \mapsto (0, 1)$. Il suo nucleo è il sottospazio, quindi la codimensione è 2.
2. $x^4 + x + 1 = (x^2 + 1)(x^2 - 1) + x + 2$. Il resto è $x + 2$, quindi la classe laterale è $2 \cdot (1 + (x^2 + 1)) + 1 \cdot (x + (x^2 + 1))$.
:::

::: answer chk:quo-exact-sequences
1. Sì. La prima applicazione è iniettiva, la seconda è suriettiva, e il nucleo di $(x, y) \mapsto x - y$ è la retta $x = y$, che è l'immagine della prima applicazione.
2. $s(t) = (t, 0)$ e $s(t) = (0, -t)$. Entrambe danno $g(s(t)) = t$.
:::

## Esercizi

::: solution exr:quo-cosets-r3
1. Sì: $(1, 2, 3) - (3, 2, 1) = (-2, 0, 2) = -2(1, 0, -1)$.
2. No: $(1, 0, 1)$ non è un multiplo di $(1, 0, -1)$.
3. È la retta $\{(t, 1, -t)\}$, per $(0, 1, 0)$ e parallela a $W$. Non è un sottospazio, poiché non contiene 0.
:::

::: solution exr:quo-equal-cosets
1. Se $u + W = v + W$, allora $u = u + 0$ appartiene a $v + W$. Viceversa, se $u = v + w$, allora $u - v = w$ appartiene a $W$, e la @prop:quo-coset-equal dà $u + W = v + W$.
2. Se $x$ appartiene a entrambe, la parte 1 dà $x + W = u + W$ e $x + W = v + W$.
3. Un sottospazio contiene 0. Se $0 \in v + W$, allora la parte 1 dà $v + W = 0 + W = W$, quindi $v \in W$. Viceversa, $v + W = W$ quando $v \in W$.
:::

::: solution exr:quo-basis-r3
1. Sottraendo la seconda riga dalla prima si ottengono $(1, 0, -1)$ e $(0, 1, 1)$, con pivot nelle colonne 1 e 2.
2. $(1, 2, 3) - 1 \cdot (1, 0, -1) = (0, 2, 4)$, poi $(0, 2, 4) - 2 \cdot (0, 1, 1) = (0, 0, 2)$.
3. La colonna 3 non è una colonna pivot, quindi $e_3 + W$ è una base. La coordinata di $(1, 2, 3) + W$ è il terzo elemento della sua forma normale, 2. Verifica: $(1, 2, 3) - (0, 0, 2) = (1, 1, 0) + (0, 1, 1)$ appartiene a $W$.
:::

::: solution exr:quo-affine
1. $W$ è il piano $x + 2y + z = 0$, e $v = (4, 0, 0)$ è una soluzione. Per il @thm:solution-structure le soluzioni sono $v + W$.
2. Se $Ax_0 = b$, allora $Ax = b$ esattamente quando $A(x - x_0) = 0$, quindi l'insieme delle soluzioni è $x_0 + \ker A$. Se $b$ e $b'$ danno la stessa classe laterale, un $x$ in essa soddisfa $b = Ax = b'$.
:::

::: solution exr:quo-polynomials-mod-p
1. Modulo $x^3 - 2$, la classe laterale di $x^3$ è quella di 2, e quella di $x^4$ è quella di $2x$. Quindi la classe laterale è quella di $3 + 2x$, con coordinate $(3, 2, 0)$.
2. $x^2 \equiv -2x - 3$, quindi $x^3 \equiv -2x^2 - 3x \equiv -2(-2x - 3) - 3x = x + 6 = x + 1$. Verifica: $(x^2 + 2x + 3)(x - 2) = x^3 - x - 6 = x^3 - x - 1$ su $\mathbb{F}_5$.
3. Per la @prop:quo-polys-mod-p ha una base di 2 classi laterali, quindi ha $5^2 = 25$ elementi.
:::

::: solution exr:quo-induced-maps
1. L'applicazione $q \circ T \colon V \to V/W$ è lineare, ed è nulla su $W$, poiché $T(w) \in W$. Per il @thm:quo-universal si fattorizza come $\bar{T} \circ q$, che è la formula data.
2. $T(t, 0, 0) = (t, 0, 0)$, quindi $T(W) \subseteq W$. Inoltre, $T(e_2) = (1, 1, 0) = e_2 + e_1$, quindi $\bar{T}(e_2 + W) = e_2 + W$, e $\bar{T}(e_3 + W) = 2e_3 + W$. La matrice è $\begin{bmatrix} 1 & 0 \\ 0 & 2 \end{bmatrix}$.
3. Qui $e_1 + W = 0 + W$, ma $T(e_1) + W = e_2 + W$ e $T(0) + W = W$ sono diversi, quindi la formula non definisce un'applicazione.
:::

::: solution exr:quo-hamming
1. Le colonne 1, 2 e 4 di $H$ sono $e_1$, $e_2$, $e_3$ (le cifre binarie dalla posizione meno significativa), quindi $H$ ha rango 3. Allora $\dim C = 7 - 3 = 4$, e $C$ ha $2^4 = 16$ parole di codice.
2. $H \colon \mathbb{F}_2^7 \to \mathbb{F}_2^3$ è suriettiva con nucleo $C$, quindi $\bar{H}$ è un isomorfismo $\mathbb{F}_2^7 / C \cong \mathbb{F}_2^3$. Il valore $Hx$ identifica la classe laterale $x + C$, e due vettori stanno nella stessa classe laterale esattamente quando $Hx = Hy$.
3. Il vettore 0 ha sindrome 0, e $e_j$ ha sindrome la colonna $j$, le cifre binarie di $j$. Queste 8 sindromi sono tutte diverse, e ci sono 8 classi laterali, quindi ogni classe laterale contiene esattamente uno degli 8 vettori.
4. Se $c$ viene trasmesso e si riceve $c + e_j$, la sindrome è $H(c + e_j) = He_j$, le cifre binarie di $j$. Quindi la sindrome è la posizione dell'errore, e aggiungere $e_j$ lo corregge.
:::

::: solution exr:quo-second-iso-example
1. $U \cap W$ è il sottospazio generato da $e_3$, e $U + W = \mathbb{R}^4$.
2. $e_1 + U \cap W$ e $e_2 + U \cap W$ formano una base di $U/(U \cap W)$, e $e_1 + W$, $e_2 + W$ una base di $\mathbb{R}^4/W$. L'isomorfismo manda $e_i + U \cap W$ in $e_i + W$ per $i = 1, 2$.
:::

::: solution exr:quo-universal-unique
Applica la proprietà di $Q$ a $T = q$, che è nulla su $W$: esiste un unica $\psi \colon Q \to V/W$ con $\psi \circ p = q$. Per il @thm:quo-universal applicato a $p$, esiste un unica $\varphi \colon V/W \to Q$ con $\varphi \circ q = p$. Allora $\psi \circ \varphi \circ q = q$, e anche $\mathrm{id} \circ q = q$, quindi l'unicità del @thm:quo-universal dà $\psi \circ \varphi = \mathrm{id}$. Allo stesso modo $\varphi \circ \psi \circ p = p = \mathrm{id} \circ p$, e la proprietà di $Q$ dà $\varphi \circ \psi = \mathrm{id}$. Quindi $\varphi$ è un isomorfismo. È unico, poiché $\varphi \circ q = p$ lo determina su ogni classe laterale.
:::

::: solution exr:quo-alternating-proof
Sia $K_i = \ker f_i$, con $f_n$ l'applicazione nulla su $V_n$, quindi $K_n = V_n$, e $K_1 = 0$. L'esattezza dà $\operatorname{im} f_i = K_{i+1}$. Il teorema del rango dà $\dim V_i = \dim K_i + \dim K_{i+1}$ per $i < n$, e $\dim V_n = \dim K_n$. Nella somma alternata ogni $\dim K_j$ con $2 \leq j \leq n$ compare due volte, da $V_{j-1}$ e da $V_j$, con segni opposti. Quindi la somma è $\pm \dim K_1 = 0$.
:::

::: solution exr:quo-continuous-mod-zero
1. L'applicazione $f \mapsto (f(0), f(1))$ è lineare con nucleo $W_1$. È suriettiva, poiché $f(x) = a + (b - a)x$ va in $(a, b)$. Quindi $\operatorname{codim} W_1 = 2$.
2. La restrizione $R$ a $[0, \tfrac12]$ è lineare con nucleo $W_2$. È suriettiva: estendi una funzione continua $g$ su $[0, \tfrac12]$ con la costante $g(\tfrac12)$. Per il @thm:quo-first-isomorphism, $V/W_2 \cong C[0, \tfrac12]$. Quello spazio contiene le funzioni linearmente indipendenti $1, x, x^2, \dots$, quindi è di dimensione infinita.
:::

::: solution exr:quo-sequences-mod-finite
Supponiamo che $\sum_{k=1}^m c_k a_{\ell_k}$ appartenga a $W$ per primi distinti $\ell_1, \dots, \ell_m$, e $c_1 \neq 0$. Il termine in $n = \ell_1^j$ è $c_1$ per ogni $j \geq 1$, poiché $\ell_1^j$ è un multiplo di $\ell_1$ e di nessun altro $\ell_k$. Quindi la successione ha infiniti termini non nulli, una contraddizione. Quindi tutti i $c_k = 0$. Ci sono infiniti numeri primi, quindi $V/W$ è di dimensione infinita.
:::

::: solution exr:quo-correspondence-count
Per il @thm:quo-correspondence, $W \mapsto W/U$ è una biiezione dai sottospazi $W \supseteq U$ ai sottospazi di $\mathbb{F}_q^n / U$. Per il @thm:quo-dimension, $\dim W/U = m - k$, e $\mathbb{F}_q^n/U \cong \mathbb{F}_q^{n-k}$. Per $q = 2$, $n = 4$, $k = 1$, $m = 2$ contiamo le rette di $\mathbb{F}_2^3$: $(2^3 - 1)/(2 - 1) = 7$ piani di $\mathbb{F}_2^4$ contengono una retta data.
:::

::: solution exr:quo-cardinal-dimension
1. Estendi una base $(w_j)_{j \in J}$ di $W$ a una base di $V$ con vettori nuovi $(v_k)_{k \in K}$ (@thm:fld-basis-exists). Per il @thm:quo-dimension i $v_k + W$ sono una base di $V/W$, quindi $\dim V = |J| + |K| = \dim W + \dim V/W$.
2. Se $\dim V/W$ è finita e $\dim V$ è infinita, allora $\dim W$ è infinita. Per un cardinale infinito $\kappa$ e un $n$ finito, $\kappa + n = \kappa$, quindi $\dim V = \dim W + n = \dim W$.
3. I polinomi pari $W$, generati da $1, x^2, x^4, \dots$. Le potenze dispari danno una base $x + W, x^3 + W, \dots$ di $V/W$, ed entrambe le dimensioni sono numerabili.
:::

::: solution exr:quo-modules
Le definizioni di classe laterale, quoziente e $q$ usano solo somme e multipli, quindi si generalizzano. Le dimostrazioni del @thm:quo-universal, del @thm:quo-first-isomorphism e dei teoremi di isomorfismo secondo e terzo usano solo il nucleo, l'immagine e la chiusura di un sottomodulo. Nessuna usa l'inversa di uno scalare, quindi valgono per i moduli. Il @thm:quo-dimension non vale. Il sottomodulo $2\mathbb{Z}$ ha la base $\{2\}$, che non fa parte di alcuna base di $\mathbb{Z}$, poiché ogni base di $\mathbb{Z}$ è $\{1\}$ o $\{-1\}$. Inoltre $\mathbb{Z}/2\mathbb{Z}$ ha due elementi ma nessuna base, poiché $2x = 0$ per ogni suo elemento $x$. La @prop:quo-split non vale per $0 \to 2\mathbb{Z} \to \mathbb{Z} \to \mathbb{Z}/2\mathbb{Z} \to 0$. Una sezione $s$ manderebbe la classe di 1 in un intero $n$ con $2n = s(0) = 0$, quindi $n = 0$. Allora $g(s(1)) = 0 \neq 1$.
:::

::: solution exr:quo-normal-form-compute
La forma a scala ha le righe $(1, 0, 1, 2)$ e $(0, 1, 1, 1)$, con pivot nelle colonne 1 e 2. Una forma normale è $(0, 0, a, b)$, e tutti i 25 vettori di questo tipo compaiono. Quindi ci sono 25 classi laterali di 25 vettori ciascuna, e $25 = 5^{4 - 2}$, come afferma il @thm:quo-dimension.
:::

::: solution exr:quo-lean-first-iso
```lean
import Mathlib

variable {K V W : Type*} [Field K] [AddCommGroup V] [Module K V]
  [AddCommGroup W] [Module K W]

example (f : V →ₗ[K] W) :
    Nonempty ((V ⧸ LinearMap.ker f) ≃ₗ[K] LinearMap.range f) :=
  ⟨f.quotKerEquivRange⟩

example (f : V →ₗ[K] W) (v : V) :
    f.quotKerEquivRange (Submodule.Quotient.mk v) = ⟨f v, LinearMap.mem_range_self f v⟩ :=
  rfl

example [FiniteDimensional K V] (U : Submodule K V) :
    Module.finrank K (V ⧸ U) + Module.finrank K U = Module.finrank K V :=
  Submodule.finrank_quotient_add_finrank U
```

Il primo esempio dà l'isomorfismo stesso. Il secondo vale per `rfl`: Mathlib definisce `quotKerEquivRange` tramite la formula del @thm:quo-first-isomorphism. Il terzo è l'@eq:quo-dimension, con i termini in ordine diverso.
:::
