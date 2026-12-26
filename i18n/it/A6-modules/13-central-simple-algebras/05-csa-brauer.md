---
title: Il gruppo di Brauer
source: content/A6-modules/13-central-simple-algebras/05-csa-brauer.md
source_hash: "8306aed4"
translator: agent
reviewed_by: ""
---

Ogni algebra centrale semplice è $M_n(D)$ per un'algebra a divisione centrale $D$. Se dimentichiamo la dimensione $n$, il prodotto tensoriale diventa una legge di gruppo su queste algebre a divisione, il gruppo di Brauer di $k$.

## Equivalenza di Brauer

Per un'algebra $A$, l'anello delle matrici $M_m(A)$ è isomorfo ad $A \otimes M_m(k)$, tramite $a \otimes E_{rs} \mapsto aE_{rs}$, la matrice con $a$ in posizione $(r, s)$. Le matrici a blocchi danno $M_m(M_r(D)) \cong M_{mr}(D)$.

::: definition def:csa-brauer-equivalence (Equivalenza di Brauer)
Due algebre centrali semplici $A$ e $B$ su $k$ sono **equivalenti secondo Brauer** quando $M_m(A) \cong M_n(B)$ per certi $m, n \geq 1$. Scriviamo $[A]$ per la classe di $A$.
:::

::: lean def:csa-brauer-equivalence
:::

Siano $A \cong M_r(D)$ e $B \cong M_s(D')$ con algebre a divisione $D$ e $D'$. Se $M_m(A) \cong M_n(B)$, allora $M_{mr}(D) \cong M_{ns}(D')$, e $D \cong D'$ per l'unicità nel @thm:artw-wedderburn. Viceversa, se $D \cong D'$, allora $M_s(A) \cong M_{rs}(D) \cong M_r(B)$. Quindi $A$ e $B$ sono equivalenti secondo Brauer esattamente quando hanno algebre a divisione isomorfe. Questo mostra che l'equivalenza di Brauer è una relazione di equivalenza, e che ogni classe contiene esattamente un'algebra a divisione a meno di isomorfismo. Per esempio, $[M_n(k)] = [k]$ e $[M_n(\mathbb{H})] = [\mathbb{H}]$.

::: theorem thm:csa-brauer-group (Il gruppo di Brauer) {lean="none: Mathlib has the Brauer group only as a set of classes with no group law"}
Le classi delle algebre centrali semplici su $k$ formano un gruppo abeliano $\operatorname{Br}(k)$ con
$$ [A][B] = [A \otimes B], \qquad 1 = [k], \qquad [A]^{-1} = [A^{\mathrm{op}}] . $$
:::

Chiamiamo $\operatorname{Br}(k)$ il **gruppo di Brauer** di $k$, dal lavoro di Brauer del 1929 [@brauer1929].

::: proof
L'algebra $A \otimes B$ è centrale semplice per il @thm:csa-tensor. Il prodotto è ben definito: se $M_m(A) \cong M_{m'}(A')$, allora
$$ M_m(A \otimes B) \cong M_m(k) \otimes A \otimes B \cong M_m(A) \otimes B \cong M_{m'}(A') \otimes B \cong M_{m'}(A' \otimes B) , $$
e analogamente per $B$. Le applicazioni $(a \otimes b) \otimes c \mapsto a \otimes (b \otimes c)$, $a \otimes b \mapsto b \otimes a$ e $a \otimes 1 \mapsto a$ sono isomorfismi di algebre, per il @lem:csa-commuting; sono biiettive perché lo sono le stesse applicazioni tra spazi vettoriali. Quindi il prodotto è associativo e commutativo, e $[k]$ è l'elemento neutro. Per la @prop:csa-opposite, $[A][A^{\mathrm{op}}] = [M_N(k)] = [k]$.
:::

La @fig:csa-brauer mostra le algebre delle due classi su $\mathbb{R}$.

**Campi algebricamente chiusi.** Se $k$ è algebricamente chiuso, la dimostrazione del @cor:artw-closed mostra che $k$ è la sola algebra a divisione su $k$. Quindi $\operatorname{Br}(k) = 0$. Per esempio $\operatorname{Br}(\mathbb{C}) = 0$.

**Algebre di quaternioni.** In $(a, b)_k$ il coniugio $x \mapsto \bar x$ è un isomorfismo $(a, b)_k \to (a, b)_k^{\mathrm{op}}$, per la @prop:csa-quaternion-norm. Quindi $[(a, b)_k]^{-1} = [(a, b)_k]$, e ogni algebra di quaternioni ha ordine $1$ o $2$ in $\operatorname{Br}(k)$. Il suo ordine è $1$ esattamente quando $(a, b)_k \cong M_2(k)$.

## Il teorema di Frobenius

Nel teorema seguente non serve che $D$ sia centrale su $\mathbb{R}$.

::: theorem thm:csa-frobenius (Il teorema di Frobenius) {lean="none: Frobenius' theorem on real division algebras is not in Mathlib"}
Ogni algebra a divisione su $\mathbb{R}$ è isomorfa a $\mathbb{R}$, $\mathbb{C}$ o $\mathbb{H}$.
:::

Il Capitolo 11 l'ha enunciato nella @sec:artw-artin-wedderburn, e Frobenius lo dimostrò nel 1878 [@frobenius1878]. La dimostrazione individua i quaternioni puri all'interno di $D$.

::: proof
**Ogni elemento è reale o ha grado $2$.** Sia $x \in D$. L'anello $\mathbb{R}[x]$ è commutativo, non ha divisori dello zero e ha dimensione finita, quindi è un campo, come nella dimostrazione del @cor:artw-closed. Quindi il polinomio minimo di $x$ su $\mathbb{R}$ è irriducibile. Per il [[fundamental-theorem-of-algebra|teorema fondamentale dell'algebra]], ha grado $1$ o $2$ (@sec:irrt-eisenstein).

**L'insieme $V$.** Sia $V = \{ x \in D : x^2 \in \mathbb{R} \text{ e } x^2 \leq 0 \}$. Se $x \notin \mathbb{R}$, il suo polinomio minimo è $t^2 + \beta t + \gamma$ con $\beta^2 < 4\gamma$. Allora $y = x + \beta/2$ soddisfa $y^2 = \beta^2/4 - \gamma < 0$, quindi $y \in V$. Inoltre $\mathbb{R} \cap V = 0$. Dunque $D = \mathbb{R} + V$, e la somma è diretta se $V$ è un sottospazio.

**$V$ è un sottospazio.** È chiuso per moltiplicazione per scalari reali. Siano $x, y \in V$ linearmente indipendenti. Allora $1, x, y$ sono linearmente indipendenti. Infatti, altrimenti $y = \alpha + \beta x$. Se $\beta = 0$, allora $y \in \mathbb{R} \cap V = 0$. Se $\beta \neq 0$, allora $y^2 = \alpha^2 + 2\alpha\beta x + \beta^2 x^2$ impone $\alpha = 0$. Entrambi i casi contraddicono l'indipendenza di $x$ e $y$. Ora $x + y \notin \mathbb{R}$ e $x - y \notin \mathbb{R}$, quindi $(x + y)^2 = p(x + y) + q$ e $(x - y)^2 = r(x - y) + s$ con $p, q, r, s \in \mathbb{R}$. La somma dei due membri di sinistra è $2x^2 + 2y^2 \in \mathbb{R}$. Quindi $(p + r)x + (p - r)y \in \mathbb{R}$, e questo dà $p = r = 0$. Allora $(x + y)^2 = q$. Se $q \geq 0$, allora $(x + y - \sqrt q)(x + y + \sqrt q) = 0$, quindi $x + y = \pm\sqrt q \in \mathbb{R}$, e questo è falso. Quindi $q < 0$ e $x + y \in V$.

**Un prodotto scalare.** Per $x, y \in V$, $xy + yx = (x + y)^2 - x^2 - y^2 \in \mathbb{R}$. Quindi $\langle x, y \rangle = -\frac{1}{2}(xy + yx)$ è una forma bilineare simmetrica su $V$, e $\langle x, x \rangle = -x^2 > 0$ per $x \neq 0$. Gli elementi ortogonali di $V$ anticommutano.

**I tre casi.** Se $V = 0$, allora $D = \mathbb{R}$. Se $\dim V = 1$, allora $V = \mathbb{R}i$ con $i^2 = -1$, e $D \cong \mathbb{C}$. Sia $\dim V \geq 2$, e prendiamo $i, j \in V$ ortonormali. Allora $i^2 = j^2 = -1$ e $ji = -ij$, quindi il @lem:csa-quaternion-maps dà un omomorfismo $\mathbb{H} = (-1, -1)_{\mathbb{R}} \to D$. È iniettivo, poiché $\mathbb{H}$ è semplice. La sua immagine ha base $1, i, j, ij$, con $ij \in V$ ortogonale a $i$ e $j$, poiché $(ij)^2 = -1$ e $i(ij) = -j = -(ij)i$, e analogamente per $j$. Supponiamo che esista qualche $e \in V$ con $e \neq 0$ ortogonale a $i$, $j$ e $ij$. Allora $e$ anticommuta con $i$ e $j$, quindi $e(ij) = -iej = (ij)e$. Anticommuta anche con $ij$, quindi $2e(ij) = 0$ e $e = 0$. Quindi $V$ ha base $i, j, ij$, e $D \cong \mathbb{H}$.
:::

## Il gruppo di Brauer dei numeri reali

Per il @thm:csa-frobenius, le algebre a divisione centrali su $\mathbb{R}$ sono $\mathbb{R}$ e $\mathbb{H}$. Il campo $\mathbb{C}$ non è centrale su $\mathbb{R}$. Quindi $\operatorname{Br}(\mathbb{R})$ ha due elementi, $[\mathbb{R}]$ e $[\mathbb{H}]$, e
$$ \operatorname{Br}(\mathbb{R}) \cong \mathbb{Z}/2 . $$ {#eq:csa-br-r}
La relazione $[\mathbb{H}]^2 = 1$ dice che $\mathbb{H} \otimes_{\mathbb{R}} \mathbb{H} \cong M_4(\mathbb{R})$. Poiché $x \mapsto \bar x$ è un isomorfismo $\mathbb{H} \to \mathbb{H}^{\mathrm{op}}$, la @prop:csa-opposite dà esplicitamente questo isomorfismo: $p \otimes q$ va nell'applicazione lineare reale $x \mapsto px\bar q$ di $\mathbb{H} = \mathbb{R}^4$.

::: figure fig:csa-brauer {fig=a6-csa-brauer width=0.95}
Le algebre centrali semplici su $\mathbb{R}$ a meno di isomorfismo, in due righe. La classe $[\mathbb{R}]$ contiene $M_n(\mathbb{R})$ di dimensione $n^2$, e la classe $[\mathbb{H}]$ contiene $M_n(\mathbb{H})$ di dimensione $4n^2$. Nel prodotto tensoriale le classi si sommano in $\mathbb{Z}/2$: $\mathbb{H} \otimes \mathbb{H} \cong M_4(\mathbb{R})$.
:::

Quindi un'algebra reale centrale semplice è $M_n(\mathbb{R})$ o $M_n(\mathbb{H})$, e un'algebra reale dei quaternioni $(a, b)_{\mathbb{R}}$ è $\mathbb{H}$ quando $a < 0$ e $b < 0$, e $M_2(\mathbb{R})$ altrimenti (@exr:csa-real-quaternions).

::: check chk:csa-brauer
1. Quale classe in $\operatorname{Br}(\mathbb{R})$ contiene $\mathbb{H} \otimes \mathbb{H} \otimes \mathbb{H}$, e qual è la sua dimensione?
2. Perché $\mathbb{C}$ non sta in $\operatorname{Br}(\mathbb{R})$?
3. È vero che $M_2(\mathbb{H}) \cong M_4(\mathbb{R})$?
:::
