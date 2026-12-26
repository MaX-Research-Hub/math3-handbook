---
title: Prodotti tensoriali di algebre
source: content/A6-modules/05-tensor-modules/06-tnsm-algebras.md
source_hash: "bdf38368"
translator: agent
reviewed_by: ""
---

## Algebre su un anello commutativo

::: definition def:tnsm-algebra (Algebra su un anello commutativo)
Sia $R$ un anello commutativo. Un'**algebra su un anello** $R$, o un'**$R$-algebra**, è un anello $A$ dotato di un omomorfismo di anelli $\iota : R \to A$ la cui immagine sta nel centro di $A$: $\iota(r)a = a\iota(r)$ per ogni $r \in R$ e $a \in A$. Un omomorfismo di $R$-algebre $A \to B$ è un omomorfismo di anelli $f$ tale che $f(\iota_A(r)) = \iota_B(r)$ per ogni $r$.
:::

::: lean def:tnsm-algebra
:::

Un'$R$-algebra $A$ è un $R$-modulo tramite $ra = \iota(r)a$, con un prodotto $R$-bilineare, poiché $\iota(r)$ è centrale. Viceversa, un $R$-modulo dotato di un prodotto bilineare associativo e di un'identità $1$ è un'$R$-algebra, con $\iota(r) = r1$.

Esempi sono $\mathbb{C}$ su $\mathbb{R}$, $R[x]$, $M_n(R)$ con $\iota(r) = rI$, e l'algebra di gruppo $k[G]$ della @def:lmod-group-algebra. Un omomorfismo $\varphi : R \to S$ di anelli commutativi rende $S$ un'$R$-algebra.

## Il prodotto su un prodotto tensoriale

::: theorem thm:tnsm-algebra (Prodotto tensoriale di due algebre)
Siano $A$ e $B$ algebre su un anello commutativo $R$.

1. Esiste un unico prodotto $R$-bilineare su $A \otimes_R B$ tale che
$$ (a \otimes b)(a' \otimes b') = aa' \otimes bb' . $$ {#eq:tnsm-algebra-product}
Con esso, $A \otimes_R B$ è un'$R$-algebra con identità $1 \otimes 1$. Questo è il **prodotto tensoriale di algebre** $A$ e $B$.
2. Le applicazioni $A \to A \otimes_R B$, $a \mapsto a \otimes 1$, e $B \to A \otimes_R B$, $b \mapsto 1 \otimes b$, sono omomorfismi di $R$-algebre, e le loro immagini commutano. Se $A$ e $B$ sono commutative, allora anche $A \otimes_R B$ lo è.
3. Siano $A$, $B$ e $C$ commutative, e siano $f : A \to C$ e $g : B \to C$ omomorfismi di $R$-algebre. Esiste un unico omomorfismo di $R$-algebre $h : A \otimes_R B \to C$ tale che $h(a \otimes b) = f(a)g(b)$.
:::

::: proof
1. Fissati $a'$ e $b'$, l'applicazione bilineare $(a, b) \mapsto aa' \otimes bb'$ induce un'applicazione $R$-lineare $\mu_{a', b'}$ su $A \otimes_R B$ (per il @thm:tnsm-universal). L'applicazione $(a', b') \mapsto \mu_{a', b'}$ è anch'essa $R$-bilineare, e induce un'applicazione $R$-lineare $w' \mapsto \mu_{w'}$. Poniamo $ww' = \mu_{w'}(w)$. Questo prodotto è $R$-bilineare, soddisfa l'@eq:tnsm-algebra-product ed è unico, poiché i tensori puri generano $A \otimes_R B$.

Sia $(ww')w''$ sia $w(w'w'')$ sono additivi in ogni variabile e coincidono con $aa'a'' \otimes bb'b''$ sui tensori puri, quindi il prodotto è associativo. Allo stesso modo $1 \otimes 1$ è l'identità, e la bilinearità fornisce le leggi distributive.

2. Le applicazioni $a \mapsto a \otimes 1$ e $b \mapsto 1 \otimes b$ sono additive e moltiplicative, e mandano $\iota(r)$ in $r(1 \otimes 1)$. Le loro immagini commutano, poiché $(a \otimes 1)(1 \otimes b) = a \otimes b = (1 \otimes b)(a \otimes 1)$. Se $A$ e $B$ sono commutative, $ww'$ e $w'w$ sono bilineari e coincidono sui tensori puri, quindi sono uguali.

3. L'applicazione $(a, b) \mapsto f(a)g(b)$ è $R$-bilineare, quindi il @thm:tnsm-universal fornisce un'applicazione $R$-lineare $h$ con $h(a \otimes b) = f(a)g(b)$. Poiché $C$ è commutativa,
$$ h\bigl((a \otimes b)(a' \otimes b')\bigr) = f(aa')g(bb') = f(a)g(b) \cdot f(a')g(b') = h(a \otimes b)\,h(a' \otimes b') . $$
Per bilinearità, $h(ww') = h(w)h(w')$ ovunque, e $h(1 \otimes 1) = 1$. Ogni tale $h$ soddisfa $h(a \otimes b) = h(a \otimes 1)h(1 \otimes b) = f(a)g(b)$, quindi $h$ è unico.
:::

::: lean thm:tnsm-algebra
:::

Il cambiamento di base $S \otimes_R A$ di un'$R$-algebra $A$ è un'$S$-algebra, come per $\mathbb{Z}[i]/(p)$ nell'@ex:tnsm-gaussian-mod-p.

::: example ex:tnsm-polynomials (Due anelli di polinomi)
Per un campo $k$, il punto 3, applicato alle inclusioni di $k[x]$ e $k[y]$ in $k[x, y]$, dà $h(x^i \otimes y^j) = x^i y^j$. Per la @prop:tnsm-direct-sums, gli elementi $x^i \otimes y^j$ formano una base di $k[x] \otimes_k k[y]$, e $h$ li manda sulla base monomiale di $k[x, y]$. Quindi
$$ k[x] \otimes_k k[y] \cong k[x, y] . $$
Lo stesso ragionamento dà $A \otimes_R R[y] \cong A[y]$ per ogni $R$-algebra commutativa $A$.
:::

## Algebre di matrici

Il punto 3 richiede algebre commutative, quindi qui è il prodotto di Kronecker di A2 (@def:tp-kronecker) a fornire l'applicazione.

::: proposition prop:tnsm-matrix-algebras (Algebre di matrici)
Sia $k$ un campo. L'applicazione $\kappa : M_m(k) \otimes_k M_n(k) \to M_{mn}(k)$ con $\kappa(A \otimes B) = A \otimes B$, il prodotto di Kronecker, è un isomorfismo di $k$-algebre.
:::

::: proof
Il prodotto di Kronecker è bilineare in $(A, B)$, quindi $\kappa$ esiste per il @thm:tnsm-universal. La regola 1 della @prop:tp-kronecker-rules dà
$$ \kappa\bigl((A \otimes B)(C \otimes D)\bigr) = \kappa(AC \otimes BD) = AC \otimes BD = (A \otimes B)(C \otimes D) , $$
quindi $\kappa$ è moltiplicativa per bilinearità, e $\kappa(I_m \otimes I_n) = I_{mn}$. Per la @def:tp-kronecker, $\kappa(E_{ij} \otimes E_{kl})$ è la matrice elementare $E$ in riga $(i - 1)n + k$ e colonna $(j - 1)n + l$. Questo produce ogni matrice elementare di $M_{mn}(k)$ una volta sola, quindi $\kappa$ manda la base $E_{ij} \otimes E_{kl}$ del dominio (per il @thm:tnsm-free) su una base.
:::

::: lean prop:tnsm-matrix-algebras
:::

Per esempio, $(E_{12} \otimes E_{21})(E_{21} \otimes E_{11}) = E_{11} \otimes E_{21}$. Nella @fig:tnsm-kronecker questo si legge come $E_{23}E_{31} = E_{21}$ in $M_4(k)$.

::: figure fig:tnsm-kronecker {fig=a6-tnsm-kronecker width=0.8}
L'isomorfismo $M_2(k) \otimes M_2(k) \cong M_4(k)$ sulle matrici elementari. La casella in riga $r$ e colonna $c$ di una matrice $4 \times 4$ è l'immagine del tensore scritto al suo interno. Il blocco in posizione $(i, j)$, con un colore suo, contiene i quattro tensori $E_{ij} \otimes E_{kl}$.
:::

## Due copie dei numeri complessi

Un prodotto tensoriale di due campi non è necessariamente un campo.

::: proposition prop:tnsm-cc (L'algebra $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$)
L'applicazione $\psi : \mathbb{C} \otimes_{\mathbb{R}} \mathbb{C} \to \mathbb{C} \times \mathbb{C}$ con $\psi(z \otimes w) = (zw, z\bar w)$ è un isomorfismo di $\mathbb{R}$-algebre. Gli elementi
$$ e_1 = \tfrac{1}{2}(1 \otimes 1 - i \otimes i), \qquad e_2 = \tfrac{1}{2}(1 \otimes 1 + i \otimes i) $$
sono idempotenti con $e_1 + e_2 = 1 \otimes 1$ e $e_1e_2 = 0$, e $\psi(e_1) = (1, 0)$, $\psi(e_2) = (0, 1)$.
:::

::: proof
Le applicazioni $f(z) = (z, z)$ e $g(w) = (w, \bar w)$ sono omomorfismi di $\mathbb{R}$-algebre, quindi il punto 3 del @thm:tnsm-algebra rende $\psi(z \otimes w) = f(z)g(w)$ un omomorfismo. Sulla base reale $\psi$ dà
$$ \psi(1 \otimes 1) = (1, 1), \quad \psi(1 \otimes i) = (i, -i), \quad \psi(i \otimes 1) = (i, i), \quad \psi(i \otimes i) = (-1, 1) . $$
La metà della differenza e la metà della somma della prima e dell'ultima danno $\psi(e_1) = (1, 0)$ e $\psi(e_2) = (0, 1)$. Le due di mezzo danno $(i, 0)$ e $(0, i)$ nello stesso modo. Quindi $\psi$ è suriettiva, dunque un isomorfismo, poiché entrambi i membri hanno dimensione $4$ su $\mathbb{R}$. Allora $e_1$ e $e_2$ hanno le proprietà enunciate, poiché le hanno le loro immagini.
:::

::: lean prop:tnsm-cc
:::

La @fig:tnsm-cc mostra le due coordinate di $\psi$. Poiché $\psi$ è un isomorfismo di anelli su $\mathbb{C} \times \mathbb{C}$, $\mathbb{C} \otimes_{\mathbb{R}} \mathbb{C}$ ha divisori dello zero: $(i \otimes 1 - 1 \otimes i)(i \otimes 1 + 1 \otimes i) = -1 \otimes 1 + 1 \otimes 1 = 0$.

::: figure fig:tnsm-cc {fig=a6-tnsm-cc width=0.9}
Le coordinate di $\psi(z \otimes w) = (zw, z\bar w)$ per i quattro tensori di base e per i due idempotenti. (a) La prima coordinata $zw$. (b) La seconda coordinata $z\bar w$. I tensori $1 \otimes 1$ e $i \otimes i$ coincidono in (b) e sono opposti in (a), quindi la loro metà della differenza è $e_1$, che è $1$ in (a) e $0$ in (b). La loro metà della somma è $e_2$.
:::

::: check chk:tnsm-algebras
1. Dimostra che $\mathbb{Q} \otimes_{\mathbb{Z}} \mathbb{Z}[x] \cong \mathbb{Q}[x]$ come anelli.
2. Quale matrice elementare di $M_4(k)$ è $\kappa(E_{21} \otimes E_{12})$?
3. Calcola $\psi(i \otimes 1 - 1 \otimes i)$ e $\psi(i \otimes 1 + 1 \otimes i)$, e verifica che il loro prodotto sia $0$.
:::
