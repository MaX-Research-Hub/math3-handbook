---
title: Hom di moduli
source: content/A6-modules/06-hom-adjunction/01-hadj-hom.md
source_hash: "c6016ebb"
translator: agent
reviewed_by: ""
---

## Applicazioni tra moduli

Per $R$-moduli sinistri $M$ e $N$, $\operatorname{Hom}_R(M, N)$ è l'insieme degli omomorfismi $M \to N$ (@def:modh-homomorphism). Con $(f + g)(m) = f(m) + g(m)$ è un gruppo abeliano. Su un anello commutativo è anche un $R$-modulo, con $(rf)(m) = rf(m)$ (@prop:modh-hom-module). Su un anello non commutativo, $rf$ può non essere $R$-lineare, poiché $(rf)(sm) = rsf(m)$ e $s(rf)(m) = srf(m)$ possono essere diversi. La @sec:hadj-adjunction ottiene invece una struttura di modulo da un bimodulo.

Le applicazioni tra moduli agiscono su questi gruppi. Un omomorfismo $u: M' \to M$ induce $u^*: \operatorname{Hom}_R(M, N) \to \operatorname{Hom}_R(M', N)$, $h \mapsto hu$, e $v: N \to N'$ induce $v_*: \operatorname{Hom}_R(M, N) \to \operatorname{Hom}_R(M, N')$, $h \mapsto vh$. Entrambe sono additive. Le regole $(uu')^* = u'^* u^*$, $(vv')_* = v_* v'_*$ e $v_* u^* = u^* v_*$ seguono dalla legge associativa: per esempio, entrambi i membri della última regola mandano $h$ in $vhu$.

## Applicazioni da un modulo ciclico

Un omomorfismo da $R/I$ è determinato dall'immagine di $1 + I$, e questa immagine deve essere annullata da $I$. Per un ideale sinistro $I$ e un $R$-modulo sinistro $N$, poniamo
$$ N[I] = \{ n \in N : an = 0 \text{ per ogni } a \in I \} . $$

::: proposition prop:hadj-cyclic-hom (Applicazioni da un modulo ciclico)
1. Sia $I$ un ideale sinistro di $R$ e $N$ un $R$-modulo sinistro. L'applicazione $\operatorname{Hom}_R(R/I, N) \to N[I]$, $f \mapsto f(1 + I)$, è un isomorfismo di gruppi abeliani.
2. Sia $R$ un dominio a ideali principali, siano $a, b \in R$ non nulli e sia $d = \gcd(a, b)$. Allora $\operatorname{Hom}_R(R/(a), R/(b)) \cong R/(d)$ come $R$-moduli. Gli omomorfismi sono $x + (a) \mapsto c\tfrac{b}{d}x + (b)$ per $c \in R$, e $c$ e $c'$ danno la stessa applicazione esattamente quando $c \equiv c' \pmod d$.
:::

::: proof
1. Sia $n = f(1 + I)$. Per $a \in I$, $an = f(a + I) = f(0) = 0$, quindi $n \in N[I]$. Viceversa, per $n \in N[I]$ poniamo $f_n(r + I) = rn$. Se $r + I = r' + I$, allora $r - r' \in I$ e $(r - r')n = 0$, quindi $f_n$ è ben definita ed è $R$-lineare. Poiché $f(r + I) = rf(1 + I)$, le applicazioni $f \mapsto f(1 + I)$ e $n \mapsto f_n$ sono inverse l'una dell'altra. Entrambe sono additive.

2. Qui $R$ è commutativo, quindi $N[I]$ è un sottomodulo e l'applicazione del punto 1 è $R$-lineare. Sia $N = R/(b)$ e $I = (a)$. Scriviamo $a = da'$ e $b = db'$ con $a'$ e $b'$ coprimi. Per $x \in R$, $b \mid ax$ esattamente quando $b' \mid a'x$, cioè quando $b' \mid x$. Quindi $N[(a)]$ è l'insieme delle classi $cb' + (b)$. L'applicazione $c \mapsto cb' + (b)$ da $R$ su $N[(a)]$ ha nucleo $\{c : db' \mid cb'\} = (d)$. Per il punto 1, l'omomorfismo che manda $1 + (a)$ in $cb' + (b)$ è $x + (a) \mapsto cb'x + (b)$.
:::

::: lean prop:hadj-cyclic-hom
:::

Per $R = \mathbb{Z}$, il punto 2 è la @prop:modh-hom-cyclic. Per $\mathbb{Z}/4 \to \mathbb{Z}/6$ otteniamo $d = 2$ e $b/d = 3$, quindi i due omomorfismi sono $x \mapsto 0$ e $x \mapsto 3x$. La @fig:hadj-cyclic disegna il secondo. Per $R = k[x]$, il punto 2 è lo strumento della @sec:hadj-commuting.

::: figure fig:hadj-cyclic {fig=a6-hadj-cyclic width=0.85}
Gli omomorfismi $\mathbb{Z}/4 \to \mathbb{Z}/6$. (a) L'applicazione $x \mapsto 3x$ su due circonferenze graduate: $0$ e $2$ vanno in $0$, e $1$ e $3$ vanno in $3$. (b) I candidati per l'immagine di $1$: un elemento $y$ di $\mathbb{Z}/6$ dà un omomorfismo esattamente quando $4y = 0$, e vanno bene solo $y = 0$ e $y = 3$.
:::

::: example ex:hadj-cyclic (Gruppi di omomorfismi sugli interi)
1. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Z}) = 0$, poiché $\mathbb{Z}$ non ha elementi non nulli annullati da $n$.
2. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/n, \mathbb{Q}/\mathbb{Z}) \cong \mathbb{Z}/n$. Gli elementi di $\mathbb{Q}/\mathbb{Z}$ annullati da $n$ sono le classi di $0, \tfrac1n, \dots, \tfrac{n-1}{n}$.
3. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}, \mathbb{Z}) = 0$. Sia $f: \mathbb{Q} \to \mathbb{Z}$ additiva. Per ogni $n \geq 1$, $f(1) = nf(\tfrac1n)$, quindi ogni $n$ divide $f(1)$ e $f(1) = 0$. Allora $bf(\tfrac ab) = f(a) = af(1) = 0$, quindi $f(\tfrac ab) = 0$.
4. $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}, M) \cong M$ per ogni gruppo abeliano $M$ (@prop:modh-hom-from-r).
:::

## Somme e prodotti

Un'applicazione da una somma diretta è una famiglia di applicazioni, una per ogni addendo. Un'applicazione in un prodotto è la famiglia delle sue coordinate. Siano $\iota_i: M_i \to \bigoplus_i M_i$ le inclusioni e $\pi_j: \prod_j N_j \to N_j$ le proiezioni.

::: proposition prop:hadj-sums-products (Hom, somme e prodotti)
Siano $(M_i)_{i \in I}$ e $(N_j)_{j \in J}$ famiglie di $R$-moduli sinistri, e siano $M$ e $N$ due $R$-moduli sinistri.

1. $\operatorname{Hom}_R\bigl(\bigoplus_i M_i, N\bigr) \cong \prod_i \operatorname{Hom}_R(M_i, N)$, $f \mapsto (f\iota_i)_i$.
2. $\operatorname{Hom}_R\bigl(M, \prod_j N_j\bigr) \cong \prod_j \operatorname{Hom}_R(M, N_j)$, $f \mapsto (\pi_j f)_j$.
3. Se $I$ e $J$ sono finiti, $\operatorname{Hom}_R\bigl(\bigoplus_i M_i, \bigoplus_j N_j\bigr)$ è il gruppo delle matrici $[f_{ji}]$ con $f_{ji} \in \operatorname{Hom}_R(M_i, N_j)$, e la composizione è il prodotto di matrici.
:::

::: proof
1. Ciascun elemento di $\bigoplus_i M_i$ è una somma finita $\sum_i \iota_i(m_i)$, quindi $f$ è determinata dalle applicazioni $f\iota_i$. Viceversa, per applicazioni $f_i: M_i \to N$, l'applicazione $f\bigl((m_i)_i\bigr) = \sum_i f_i(m_i)$ è una somma finita, è $R$-lineare, e $f\iota_i = f_i$. La biiezione è additiva.

2. Un'applicazione $f$ nel prodotto è determinata dalle sue coordinate $\pi_j f$. Viceversa, per applicazioni $f_j: M \to N_j$, l'applicazione $m \mapsto (f_j(m))_j$ è $R$-lineare con coordinate $f_j$.

3. Per $J$ finito, la somma diretta e il prodotto coincidono come moduli. Per i punti 1 e 2, $f$ è determinata dalle applicazioni $f_{ji} = \pi_j f \iota_i$. Per $g$ da $\bigoplus_j N_j$, la regola $\sum_j \iota_j \pi_j = 1$ dà $\pi_k g f \iota_i = \sum_j (\pi_k g \iota_j)(\pi_j f \iota_i)$.
:::

::: lean prop:hadj-sums-products
:::

Il punto 3 richiede $J$ finito. Per $J$ infinito, un'applicazione in $\bigoplus_j N_j$ può avere infinite coordinate non nulle $\pi_j f$, quindi $\operatorname{Hom}(M, \bigoplus_j N_j)$ può essere più grande di $\bigoplus_j \operatorname{Hom}(M, N_j)$. Sia $M = \bigoplus_{n \geq 1} \mathbb{Z}$ e $J = \{1, 2, \dots\}$. L'applicazione identità di $M$ appartiene a $\operatorname{Hom}(M, \bigoplus_j \mathbb{Z})$, ma tutte le sue coordinate sono non nulle, quindi non appartiene a $\bigoplus_j \operatorname{Hom}(M, \mathbb{Z})$. Allo stesso modo, il punto 1 dà un prodotto e non una somma: $\operatorname{Hom}_{\mathbb{Z}}\bigl(\bigoplus_{n \geq 1} \mathbb{Z}, \mathbb{Z}\bigr) \cong \prod_{n \geq 1} \mathbb{Z}$, che non è numerabile.

## Gruppi abeliani finiti

Siano $A = \bigoplus_i \mathbb{Z}/a_i$ e $B = \bigoplus_j \mathbb{Z}/b_j$. Per la @prop:hadj-sums-products e la @prop:hadj-cyclic-hom,
$$ \operatorname{Hom}_{\mathbb{Z}}(A, B) \cong \bigoplus_{i, j} \mathbb{Z}/\gcd(a_i, b_j) . $$ {#eq:hadj-hom-groups}
Questo è lo stesso elenco di gruppi ciclici di $A \otimes B$ nell'@eq:tnsm-groups. Quindi $\operatorname{Hom}(A, B) \cong A \otimes B$ per gruppi abeliani finiti, con i fattori invarianti dell'@alg:tnsm-groups. L'isomorfismo dipende dalle scomposizioni scelte di $A$ e $B$.

::: algorithm alg:hadj-hom-groups (Hom tra gruppi abeliani finiti) {lean="none: the proof needs the second part of the result on Hom between cyclic groups, which is not in Lean yet"}
Ingressi: i fattori invarianti $a_1 \mid \dots \mid a_s$ di $A$, con generatori $u_i$, e $b_1 \mid \dots \mid b_t$ di $B$, con generatori $w_j$. Uscita: i fattori invarianti di $\operatorname{Hom}(A, B)$, e un generatore di ogni addendo ciclico dell'@eq:hadj-hom-groups.

1. per ogni coppia $(i, j)$: $g_{ij} \gets \gcd(a_i, b_j)$
2. $\varphi_{ij} \gets$ l'applicazione con $u_i \mapsto (b_j/g_{ij})\, w_j$ e $u_k \mapsto 0$ per $k \neq i$
3. $d_1 \mid \dots \mid d_u \gets$ i fattori invarianti di $\bigoplus_{i, j} \mathbb{Z}/g_{ij}$, mediante i passi da 2 a 7 dell'@alg:tnsm-groups
4. restituisci $d_1, \dots, d_u$ e le applicazioni $\varphi_{ij}$

L'applicazione $\varphi_{ij}$ ha ordine $g_{ij}$, e l'ordine di $\operatorname{Hom}(A, B)$ è $\prod_{i, j} g_{ij}$.
:::

Per $A = B = \mathbb{Z}/2 \oplus \mathbb{Z}/4$ gli MCD sono $2, 2, 2, 4$. Quindi l'anello $\operatorname{End}(A)$ ha $32$ elementi e come gruppo è $(\mathbb{Z}/2)^3 \oplus \mathbb{Z}/4$. La funzione `HomGroups` in `examples/A6/hom` segue questo algoritmo, e il test `TestHomGroups` verifica questi numeri.

::: check chk:hadj-hom
1. Trova $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/6, \mathbb{Z}/9)$ ed elenca le sue applicazioni.
2. Trova $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Z}/4 \oplus \mathbb{Z}, \mathbb{Q}/\mathbb{Z})$.
3. Dimostra che $\operatorname{Hom}_{\mathbb{Z}}(\mathbb{Q}/\mathbb{Z}, \mathbb{Z}) = 0$.
4. Trova l'ordine di $\operatorname{End}_{\mathbb{Z}}(\mathbb{Z}/3 \oplus \mathbb{Z}/9)$.
:::
