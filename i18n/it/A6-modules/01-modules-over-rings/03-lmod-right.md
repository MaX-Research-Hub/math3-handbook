---
title: Moduli destri e bimoduli
source: content/A6-modules/01-modules-over-rings/03-lmod-right.md
source_hash: "4f0630f7"
translator: agent
reviewed_by: ""
---

Le matrici $M_n(k)$ agiscono su colonne a sinistra. Agiscono su righe a destra (@fig:lmod-rows-columns): una riga $u$ per una matrice $A$ è la riga $uA$, e $u(AB) = (uA)B$. Questa sezione introduce il secondo tipo di modulo e gli oggetti che portano entrambe le strutture.

::: figure fig:lmod-rows-columns {fig=a6-lmod-rows-columns width=0.9}
Una matrice $A$, due azioni. A sinistra: $A$ agisce su una colonna $v$ a sinistra, e gli elementi di $Av$ sono le righe di $A$ per $v$. A destra: $A$ agisce su una riga $u$ a destra, e gli elementi di $uA$ sono $u$ per le colonne di $A$. Applicare prima $A$ e poi $B$ dà $BAv$ sulle colonne e $uAB$ sulle righe.
:::

## Moduli destri e anello opposto

::: definition def:lmod-right-module (Modulo destro)
Sia $R$ un anello. Un **modulo destro** su $R$ è un gruppo abeliano $M$ con un prodotto $M \times R \to M$, scritto $(m, r) \mapsto mr$, tale che $(m + n)r = mr + nr$, $m(r + s) = mr + ms$, $m(rs) = (mr)s$ e $m1 = m$ per ogni $r, s \in R$ e $m, n \in M$. Scriviamo $M_R$ per un modulo destro su $R$.
:::

::: lean def:lmod-right-module
:::

Le righe $k^n$ formano un modulo destro su $M_n(k)$, e l'anello $R$ è un modulo destro su se stesso tramite moltiplicazione a destra; i suoi sottomoduli sono i suoi ideali destri. Nell'anello delle matrici gli ideali destri sono fatti di righe nel modo in cui gli ideali sinistri della @sec:lmod-left sono fatti di colonne. L'insieme delle matrici nulle tranne nella riga $i$ è un ideale destro di $M_n(k)$, e una copia delle righe $k^n$.

Un modulo destro è un modulo sinistro su un altro anello. L'unico problema è l'ordine del prodotto, e lo risolviamo invertendo il prodotto di $R$.

::: definition def:lmod-opposite-ring (Anello opposto)
L'**anello opposto** $R^{\mathrm{op}}$ di un anello $R$ è il gruppo abeliano $R$ con il prodotto $r * s = sr$.
:::

::: lean def:lmod-opposite-ring
:::

Il prodotto $*$ è associativo, distribuisce rispetto alla somma, e $1$ è la sua identità, quindi $R^{\mathrm{op}}$ è un anello. Se $R$ è commutativo, allora $R^{\mathrm{op}} = R$.

::: proposition prop:lmod-right-is-left (I moduli destri sono moduli sinistri sull'anello opposto)
Sia $M$ un modulo destro su $R$. Allora $M$ è un modulo sinistro su $R^{\mathrm{op}}$ con $r \cdot m = mr$, e ogni modulo sinistro su $R^{\mathrm{op}}$ si ottiene così.
:::

::: proof
Solo l'assioma 3 richiede una verifica: $(r * s) \cdot m = m(sr) = (ms)r = r \cdot (s \cdot m)$. Gli altri assiomi sono gli stessi in entrambe le forme. Il viceversa inverte i passaggi.
:::

::: lean prop:lmod-right-is-left
:::

Quindi ogni teorema sui moduli sinistri ha un gemello per i moduli destri, e noi dimostriamo solo uno dei due. Per alcuni anelli l'opposto non è nulla di nuovo.

::: example ex:lmod-opposites (Anelli opposti)
1. Per un'algebra di gruppo, $g \mapsto g^{-1}$ si estende a un isomorfismo $k[G] \to k[G]^{\mathrm{op}}$, poiché $(gh)^{-1} = h^{-1}g^{-1}$.
2. Per le matrici triangolari superiori $T_2(k)$, l'applicazione $A \mapsto JA^{\mathsf{T}}J$ con $J = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$ è un isomorfismo $T_2(k) \to T_2(k)^{\mathrm{op}}$. Riflette una matrice rispetto alla sua antidiagonale (@fig:lmod-opposite).
3. Per $M_n(k)$, la trasposta è un isomorfismo $M_n(k) \to M_n(k)^{\mathrm{op}}$ (@exr:lmod-transpose-op). Tramite esso, una riga $u$ con l'azione destra $uA$ diventa la colonna $u^{\mathsf{T}}$ con l'azione sinistra $A^{\mathsf{T}}u^{\mathsf{T}}$ (@fig:lmod-rows-columns).
:::

::: figure fig:lmod-opposite {fig=a6-lmod-opposite width=0.9}
L'anello $T_2(k)$ e il suo anello opposto. A sinistra: il prodotto di $T_2(k)$ sulla sua base $e_{11}$, $e_{12}$, $e_{22}$, come tabella con il fattore di riga per primo. A destra: la tabella di $T_2(k)^{\mathrm{op}}$, la trasposta della prima tabella. Riflettere ogni matrice rispetto all'antidiagonale scambia $e_{11}$ ed $e_{22}$ e fissa $e_{12}$, e trasforma la prima tabella nella seconda.
:::

Il coniugio $q \mapsto \bar q$ fa lo stesso per i quaternioni (@exr:lmod-quaternion-op). Alcuni anelli non sono isomorfi al proprio anello opposto, e per tali anelli i moduli sinistri e i moduli destri possono comportarsi in modo diverso.

## Bimoduli

Spesso un gruppo abeliano porta un'azione sinistra di un anello e un'azione destra di un altro, e le due non interferiscono.

::: definition def:lmod-bimodule (Bimodulo)
Siano $R$ e $S$ anelli. Un **bimodulo** su $R$ e $S$, o un $(R, S)$-bimodulo, è un gruppo abeliano $M$ che è un modulo sinistro su $R$ e un modulo destro su $S$, con $(rm)s = r(ms)$ per ogni $r \in R$, $m \in M$ e $s \in S$. Scriviamo ${}_R M_S$.
:::

::: lean def:lmod-bimodule
:::

::: example ex:lmod-bimodules (Bimoduli)
1. Ogni anello $R$ è un $(R, R)$-bimodulo, per moltiplicazione su entrambi i lati. La legge associativa è la condizione $(rm)s = r(ms)$. I suoi sottomoduli sono i suoi ideali [[ideal|bilateri]].
2. Le matrici $m \times n$ su $k$ formano un $(M_m(k), M_n(k))$-bimodulo, con $A X B$ prodotti tra matrici.
3. Se $R \subseteq S$ è un sottoanello, allora $S$ è un $(S, R)$-bimodulo e un $(R, S)$-bimodulo. Per esempio $\mathbb{H}$ è un $(\mathbb{H}, \mathbb{C})$-bimodulo, con $\mathbb{C} = \mathbb{R} + \mathbb{R}i$ che agisce a destra. Il sottoanello $\mathbb{C}$ non è un $(\mathbb{H}, \mathbb{C})$-sottobimodulo, poiché $j \cdot 1 = j$ non sta in $\mathbb{C}$.
:::

L'ultimo esempio mostra un uso dei bimoduli. Il modulo sinistro $\mathbb{H}$ su $\mathbb{H}$ è uno spazio vettoriale su $\mathbb{C}$ tramite l'azione destra, con base $1$ e $j$, poiché ogni quaternione è $z + ju$ con $z, u \in \mathbb{C}$. Il quaternione $z + wj$ della @sec:lmod-left è $z + j\bar w$, perché $jz = \bar z j$ dà $wj = j\bar w$. La moltiplicazione a sinistra per un quaternione è $\mathbb{C}$-lineare rispetto all'azione destra, per la condizione $(rm)s = r(ms)$, quindi ha una matrice complessa $2 \times 2$. Questo dà i quaternioni come matrici complesse $2 \times 2$, in modo analogo a quelle della @sec:lmod-left (@exr:lmod-hamilton), e il Capitolo 13 vi ritorna.

Il centro di un anello, $Z(R) = \{z : zr = rz \text{ per ogni } r \in R\}$ (@def:rng-center), è un sottoanello commutativo. Ogni modulo sinistro su $R$ è un modulo su $Z(R)$, e poiché gli elementi centrali commutano con tutto $R$, l'applicazione $m \mapsto zm$ è un omomorfismo di moduli sinistri su $R$ per ogni $z \in Z(R)$. Per $M_n(k)$ il centro è dato dalle matrici scalari, e per $\mathbb{H}$ è $\mathbb{R}$.

::: check chk:lmod-right
1. Dimostra che l'insieme delle matrici $2 \times 2$ con seconda riga $0$ è un ideale destro di $M_2(k)$ e non un ideale sinistro.
2. Scrivi il prodotto $i * j$ in $\mathbb{H}^{\mathrm{op}}$.
3. Su quale anello di matrici le matrici $2 \times 3$ costituiscono un modulo sinistro per moltiplicazione tra matrici, e su quale un modulo destro?
:::
