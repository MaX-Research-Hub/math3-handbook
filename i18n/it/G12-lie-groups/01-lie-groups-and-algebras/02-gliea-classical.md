---
title: I gruppi classici
source: content/G12-lie-groups/01-lie-groups-and-algebras/02-gliea-classical.md
source_hash: "d7b48689"
translator: agent
reviewed_by: ""
---

G4 ha trovato le dimensioni di $SO(n)$, $U(n)$, $SL(n, \mathbb{R})$ e di altri tre gruppi, uno alla volta (@prop:lgp-dimensions). Qui sono nuovi i gruppi sui quaternioni, e una dimostrazione vale per tutti i gruppi che conservano una forma.

## Matrici quaternioniche

Sia $\mathbb{H}$ l'algebra dei quaternioni. Moltiplica i vettori di $\mathbb{H}^n$ per gli scalari a destra. Allora una matrice $A \in M(n, \mathbb{H})$ agisce a sinistra, e $A(va) = (Av)a$. Scrivi $v = z + jw$ con $z, w \in \mathbb{C}^n$. Ciò identifica $\mathbb{H}^n$ con $\mathbb{C}^{2n}$. La moltiplicazione a destra per $i$ è il prodotto per il numero complesso $i$. Poiché $zj = j\bar z$ e $jwj = -\bar w$, la moltiplicazione a destra per $j$ è l'applicazione
$$ J(z, w) = (-\bar w, \bar z) , \qquad J^2 = -I . $$ {#eq:gliea-j}
È semilineare rispetto alla coniugazione: $J(\lambda v) = \bar\lambda J(v)$ per $\lambda \in \mathbb{C}$.

::: proposition prop:gliea-quaternionic (Matrici quaternioniche come matrici complesse) {lean="none: this library has not stated it yet"}
L'algebra reale $M(n, \mathbb{H})$ è isomorfa all'algebra delle matrici $B \in M(2n, \mathbb{C})$ tali che $BJ = JB$. La matrice $A = P + jQ$ con $P, Q \in M(n, \mathbb{C})$ corrisponde a
$$ B = \begin{pmatrix} P & -\bar Q \\ Q & \bar P \end{pmatrix} , $$ {#eq:gliea-quaternionic}
e $A^*$ corrisponde a $B^*$.
:::

::: proof
Un'applicazione lineare reale di $\mathbb{H}^n$ è il prodotto per una matrice a coefficienti in $\mathbb{H}$ esattamente se commuta con le moltiplicazioni a destra per $i$ e per $j$. La prima condizione dice che si tratta di una matrice complessa $B$, la seconda che $BJ = JB$. Da $Pj = j\bar P$ e $jQj = -\bar Q$ ricaviamo
$$ (P + jQ)(z + jw) = (Pz - \bar Q w) + j(Qz + \bar P w) , $$
che è @eq:gliea-quaternionic. Infine $(P + jQ)^* = P^* - Q^*j = P^* - jQ^{\mathsf{T}}$. La sua matrice complessa ha righe $(P^*, Q^*)$ e $(-Q^{\mathsf{T}}, P^{\mathsf{T}})$, ed è proprio $B^*$.
:::

Per $n = 1$ e $|P|^2 + |Q|^2 = 1$ queste sono le matrici di $SU(2)$. I quaternioni unitari sono il primo caso di una nuova famiglia.

::: definition def:gliea-sp (Gruppo simplettico compatto)
Il **gruppo simplettico compatto** è $Sp(n) = \{ A \in M(n, \mathbb{H}) : A^*A = I \}$, il gruppo delle matrici che conservano la forma $v^*w$ su $\mathbb{H}^n$.
:::

::: lean def:gliea-sp
:::

Quindi $Sp(1) = SU(2)$. I gruppi $Sp(2n, \mathbb{R})$ e $Sp(2n, \mathbb{C})$ sono formati dalle matrici reali e complesse $2n \times 2n$ tali che $A^{\mathsf{T}} J_n A = J_n$, dove $J_n$ ha blocchi $0, I$ nella prima riga e $-I, 0$ nella seconda.

::: pitfall pit:gliea-symplectic-names
I nomi si somigliano, ma i gruppi no. $Sp(n)$ è compatto, e il suo numero conta le coordinate quaternioniche. $Sp(2n, \mathbb{R})$ non è compatto, e il suo numero è la dimensione della matrice. Alcuni testi scrivono $Sp(2n)$ o $USp(2n)$ per il nostro $Sp(n)$, e $Sp(n, \mathbb{R})$ per il nostro $Sp(2n, \mathbb{R})$. $Sp(n)$ è l'intersezione di $U(2n)$ e $Sp(2n, \mathbb{C})$ (@exr:gliea-sp-intersection).
:::

## Una tabella

Sia $I_{p,q}$ la matrice diagonale con $p$ voci uguali a $1$ e poi $q$ voci uguali a $-1$. I gruppi $O(p, q)$ e $U(p, q)$ sono formati dalle matrici a coefficienti in $\mathbb{R}$ tali che $A^{\mathsf{T}} I_{p,q} A = I_{p,q}$ e da quelle a coefficienti in $\mathbb{C}$ tali che $A^* I_{p,q} A = I_{p,q}$. Una $S$ nel nome aggiunge la condizione $\det A = 1$.

::: proposition prop:gliea-classical-dimensions (I gruppi classici) {lean="none: Mathlib has the classical matrix groups, but not their structure as Lie groups"}
Sia $n \ge 1$ e $m = p + q \ge 1$. Ogni gruppo della tabella è un [[matrix-lie-group|gruppo di Lie di matrici]], con la dimensione e l'algebra di Lie indicate. L'ultima colonna dice quando è compatto.

| gruppo | dimensione | algebra di Lie | compatto |
| --- | --- | --- | --- |
| $GL(n, \mathbb{R})$, $GL(n, \mathbb{C})$, $GL(n, \mathbb{H})$ | $n^2$, $2n^2$, $4n^2$ | tutte le matrici | mai |
| $SL(n, \mathbb{R})$, $SL(n, \mathbb{C})$ | $n^2 - 1$, $2n^2 - 2$ | $\operatorname{tr} X = 0$ | $n = 1$ |
| $O(p, q)$, $SO(p, q)$ | $m(m - 1)/2$ | $X^{\mathsf{T}} I_{p,q} + I_{p,q} X = 0$ | $pq = 0$ |
| $O(n, \mathbb{C})$, $SO(n, \mathbb{C})$ | $n(n - 1)$ | $X^{\mathsf{T}} + X = 0$ | $n = 1$ |
| $U(p, q)$ | $m^2$ | $X^* I_{p,q} + I_{p,q} X = 0$ | $pq = 0$ |
| $SU(p, q)$ | $m^2 - 1$ | la stessa, più $\operatorname{tr} X = 0$ | $pq = 0$ |
| $Sp(2n, \mathbb{R})$, $Sp(2n, \mathbb{C})$ | $n(2n + 1)$, $2n(2n + 1)$ | $X^{\mathsf{T}} J_n + J_n X = 0$ | mai |
| $Sp(n)$ | $n(2n + 1)$ | $X^* + X = 0$ su $\mathbb{H}$ | sempre |
:::

::: proof
Le matrici a coefficienti in $\mathbb{C}$ e in $\mathbb{H}$ sono matrici reali di dimensione maggiore. I gruppi $GL$ sono insieme aperti di matrici.

*Gruppi di una forma.* Sia $\mathbb{K}$ uguale a $\mathbb{R}$, $\mathbb{C}$ o $\mathbb{H}$. Sia $A^\tau$ uguale ad $A^{\mathsf{T}}$ (non per $\mathbb{H}$) oppure ad $A^*$, in modo che $(AB)^\tau = B^\tau A^\tau$. Sia $S$ invertibile con $S^\tau = \varepsilon S$ e $\varepsilon = \pm 1$. Ogni gruppo nella tabella con una condizione $A^\tau S A = S$ è un caso di questa situazione. L'applicazione $F(A) = A^\tau S A$ assume valori nello spazio reale $W$ delle matrici $C$ con $C^\tau = \varepsilon C$, e
$$ dF_A(B) = B^\tau S A + A^\tau S B . $$
Sia $F(A) = S$ e $C \in W$. Allora $A^\tau S$ è invertibile, quindi esiste un $B$ tale che $A^\tau S B = \frac12 C$. Taking $\tau$ gives $B^\tau S A = \varepsilon \cdot \frac12 C^\tau = \frac12 C$. Quindi $dF_A(B) = C$ e $S$ è un valore regolare di $F$. Per il @thm:sie-regular-level-set il gruppo è una sottovarietà chiusa immersa, con spazio tangente $\{ X : X^\tau S + SX = 0 \}$ in $I$.

*Dimensioni.* L'applicazione $X \mapsto C = SX$ manda questo spazio sullo spazio di tutte le $C$ tali che $C^\tau = -\varepsilon C$, poiché $(SX)^\tau = \varepsilon X^\tau S$. Per $A^{\mathsf{T}}$ e $\varepsilon = 1$ si ottengono le matrici antisimmetriche, di dimensione $m(m-1)/2$ su $\mathbb{R}$ o su $\mathbb{C}$. Per $J_n$ si ha $\varepsilon = -1$, e $C$ è simmetrica di ordine $2n$, il che dà $n(2n+1)$. Per $A^*$ e $\varepsilon = 1$ si ha $C^* = -C$. Su $\mathbb{C}$ ci sono $m$ voci diagonali immaginarie e $m(m-1)/2$ voci complesse libere, quindi la dimensione è $m^2$. Su $\mathbb{H}$ ci sono $3n$ numeri reali sulla diagonale e $4 \cdot n(n-1)/2$ sopra di essa, in tutto $n(2n+1)$.

*Determinante 1.* Su $GL$ si ha $d(\det)_A(AB) = \det A \operatorname{tr} B$, quindi $1$ è un valore regolare di $\det$, e lo spazio tangente di $SL$ in $I$ è $\operatorname{tr} X = 0$. Per $O(p, q)$ e $O(n, \mathbb{C})$ la condizione dà $(\det A)^2 = 1$. Quindi la parte con $\det A = 1$ è aperta e chiusa, con lo stesso spazio tangente. Per $U(p, q)$ la condizione dà $|\det A| = 1$, e $\det \colon U(p, q) \to S^1$ è liscia. Il suo differenziale in $A$ è $AX \mapsto \det A \operatorname{tr} X$. Questa è suriettiva sulla retta tangente $i\mathbb{R} \det A$, poiché è ammissibile $X = isI$ con $s$ reale. Quindi $SU(p, q)$ ha una dimensione in meno.

*Compattezza.* Tutti i gruppi tranne $GL$ sono insieme chiusi di matrici, quindi ognuno è compatto esattamente se è limitato. Se $A^*A = I$, tutte le voci hanno valore assoluto al più $1$. Questo vale per $Sp(n)$ e per i casi $pq = 0$. Per $n = 1$, $SL$ è $\{1\}$ e $O(1, \mathbb{C})$ è $\{1, -1\}$. I gruppi $GL$ contengono $tI$ per ogni $t > 0$. Negli altri casi prendi
$$ \begin{pmatrix} \cosh t & \sinh t \\ \sinh t & \cosh t \end{pmatrix} , \qquad \begin{pmatrix} \cosh t & i\sinh t \\ -i\sinh t & \cosh t \end{pmatrix} , \qquad \begin{pmatrix} e^t & 0 \\ 0 & e^{-t} \end{pmatrix} . $$
La prima, in una coordinata positiva e una negativa, appartiene a $SO(p, q)$ e a $SU(p, q)$. La seconda appartiene a $SO(2, \mathbb{C})$. La terza, nelle coordinate $1, 2$ oppure nelle coordinate $k, n + k$, appartiene a $SL(2)$ e a $Sp(2n)$. Tutte sono illimitate per $t \to \infty$.
:::

::: example ex:gliea-dimensions (Quattro dimensioni)
$SU(3)$ ha dimensione $9 - 1 = 8$, $Sp(2)$ ha $2 \cdot 5 = 10$, $SO(5)$ ha $5 \cdot 4/2 = 10$ e $SO(1, 3)$ ha $4 \cdot 3/2 = 6$. Le due dimensioni $10$ non sono un caso fortuito: il Capitolo 4 mostra che $Sp(2)$ e $SO(5)$ hanno algebre di Lie isomorfe.
:::

La @fig:gliea-classical dispone i gruppi secondo gli scalari e la forma.

::: figure fig:gliea-classical {fig=g12-gliea-classical width=1.0}
I gruppi di una forma, con le loro dimensioni reali. Ogni riga corrisponde a uno tra $\mathbb{R}$, $\mathbb{C}$, $\mathbb{H}$ e ogni colonna a un tipo di forma, con $m = p + q$. I gruppi compatti sono ombreggiati. I gruppi $O(p, q)$ e $U(p, q)$ sono disegnati per $pq > 0$, dove non sono compatti. Su $\mathbb{H}$ è riempita solo la colonna hermitiana, poiché il testo non usa altre forme in quel caso.
:::

::: check chk:gliea-classical
1. Perché $SO(n, \mathbb{C})$ non è compatto per $n \ge 2$, benché $A^{\mathsf{T}} A = I$?
2. Quali matrici $X$ formano l'algebra di Lie di $Sp(1)$? Confronta con $\mathfrak{su}(2)$.
3. Trova la dimensione di $SU(2, 1)$ e di $Sp(4, \mathbb{R})$.
:::
