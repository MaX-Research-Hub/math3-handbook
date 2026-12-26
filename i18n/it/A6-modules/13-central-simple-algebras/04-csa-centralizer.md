---
title: Il teorema del doppio centralizzatore
source: content/A6-modules/13-central-simple-algebras/04-csa-centralizer.md
source_hash: "839c8022"
translator: agent
reviewed_by: ""
---

A3 definisce il [[centralizer|centralizzatore]] di un elemento in un gruppo, per scrivere l'equazione delle classi (@thm:act-class-equation). La stessa idea per le sottoalgebre misura in che modo una sottoalgebra sta dentro un'algebra centrale semplice.

## Centralizzatori

::: definition def:csa-centralizer (Centralizzatore di una sottoalgebra)
Sia $B$ una sottoalgebra di un'algebra $A$. Il **centralizzatore di una sottoalgebra** $B$ in $A$ è
$$ C_A(B) = \{ x \in A : xb = bx \text{ per ogni } b \in B \} . $$
:::

::: lean def:csa-centralizer
:::

L'insieme $C_A(B)$ è una sottoalgebra di $A$. Inoltre $C_A(A)$ è il centro di $A$, $C_A(k) = A$, e da $B \subseteq B'$ segue $C_A(B') \subseteq C_A(B)$. Ogni sottoalgebra è contenuta nel centralizzatore del proprio centralizzatore: $B \subseteq C_A(C_A(B))$. Se $B$ è commutativa, allora $B \subseteq C_A(B)$.

**I numeri complessi nei quaternioni.** Sia $\mathbb{C} = \mathbb{R} + \mathbb{R}i$ in $\mathbb{H}$. La dimostrazione della @prop:csa-quaternion-simple dà $ix - xi = 2x_2\, ij - 2x_3\, j$ per $a = -1$. Quindi $x$ commuta con $i$ esattamente quando $x_2 = x_3 = 0$, e $C_{\mathbb{H}}(\mathbb{C}) = \mathbb{C}$. Qui $\dim \mathbb{C} \cdot \dim C_{\mathbb{H}}(\mathbb{C}) = 2 \cdot 2 = \dim \mathbb{H}$.

**I numeri complessi in $M_2(\mathbb{R})$.** Le matrici $\begin{bmatrix} a & -b \\ b & a \end{bmatrix}$ formano un sottocampo $K \cong \mathbb{C}$ di $M_2(\mathbb{R})$. Una matrice $\begin{bmatrix} p & q \\ r & s \end{bmatrix}$ commuta con $\begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$ esattamente quando $s = p$ e $q = -r$. Quindi $C(K) = K$, e di nuovo $2 \cdot 2 = 4$.

## Il teorema

::: lemma lem:csa-centralizer-tensor (Centralizzatori in un prodotto tensoriale) {lean="none: the proof needs a basis of the field factor and a coordinate argument in the tensor product, a long argument that is not in Lean yet"}
Sia $B$ una sottoalgebra di $A$, e sia $E$ un'algebra. In $A \otimes E$,
$$ C_{A \otimes E}(B \otimes 1) = C_A(B) \otimes E . $$
:::

::: proof
Il membro di destra è contenuto in quello di sinistra. Sia $z = \sum_t a_t \otimes e_t$ un elemento che commuta con $B \otimes 1$, con gli $e_t$ linearmente indipendenti. Per $b \in B$, $0 = \sum_t (ba_t - a_tb) \otimes e_t$, quindi ogni $ba_t = a_tb$ per il @thm:tnsm-free. Quindi ogni $a_t \in C_A(B)$.
:::

::: theorem thm:csa-double-centralizer (Teorema del doppio centralizzatore) {lean="none: the double centralizer theorem is not in Mathlib"}
Sia $A$ centrale semplice su $k$, sia $B$ una sottoalgebra semplice di $A$, e sia $C = C_A(B)$.

1. $C$ è semplice, e $\dim_k B \cdot \dim_k C = \dim_k A$.
2. $C_A(C) = B$, e il centro di $C$ è il centro di $B$.
3. Se $B$ è centrale semplice, allora $C$ è centrale semplice, e $b \otimes c \mapsto bc$ è un isomorfismo $B \otimes C \cong A$.
:::

Lo chiamiamo il **teorema del doppio centralizzatore**. La @fig:csa-centralizer lo illustra per un sottocampo.

::: proof
Sia $m = \dim B$ ed $E = \operatorname{End}_k(B) \cong M_m(k)$. L'algebra $A \otimes E$ è centrale semplice per il @thm:csa-tensor. Per $b \in B$, sia $\lambda_b \in E$ l'applicazione $x \mapsto bx$. Le applicazioni $f(b) = b \otimes 1$ e $g(b) = 1 \otimes \lambda_b$ sono omomorfismi $B \to A \otimes E$. Per il @thm:csa-skolem-noether, $g(b) = uf(b)u^{-1}$ per un elemento invertibile $u$. Il coniugio per $u$ manda allora il centralizzatore di $f(B)$ nel centralizzatore di $g(B)$.

Il centralizzatore di $f(B)$ è $C \otimes E$ per il @lem:csa-centralizer-tensor. Un'applicazione $\varphi \in E$ commuta con ogni $\lambda_b$ esattamente quando $\varphi(bx) = b\varphi(x)$, cioè quando $\varphi(x) = x\varphi(1)$. Quindi $C_E(\lambda_B)$ è l'insieme delle applicazioni $x \mapsto xc$ con $c \in B$, un'algebra isomorfa a $B^{\mathrm{op}}$. Per il @lem:csa-centralizer-tensor con i fattori scambiati, il centralizzatore di $g(B)$ è $A \otimes C_E(\lambda_B)$. Quindi
$$ C \otimes E \cong A \otimes B^{\mathrm{op}} . $$
Confrontando le dimensioni si ottiene $\dim C \cdot m^2 = \dim A \cdot m$, che è il punto 1 per le dimensioni. Il membro di destra è semplice per il @thm:csa-tensor. Un ideale $I$ di $C$ dà l'ideale $I \otimes E$ di $C \otimes E$, quindi $C$ è semplice.

Per il punto 2, $B \subseteq C_A(C)$. Il punto 1 applicato alla sottoalgebra semplice $C$ dà $\dim C \cdot \dim C_A(C) = \dim A$. Quindi $\dim C_A(C) = \dim B$, e $C_A(C) = B$. Il centro di $C$ è $C \cap C_A(C) = C \cap B$, e il centro di $B$ è $B \cap C_A(B) = B \cap C$.

Per il punto 3, il centro di $C$ è ora $k$. Per il @lem:csa-commuting, $b \otimes c \mapsto bc$ è un omomorfismo $B \otimes C \to A$. Il suo dominio è semplice per il @thm:csa-tensor, quindi è iniettivo. Per il punto 1 entrambi i membri hanno dimensione $\dim A$.
:::

## Sottocampi massimali

Un sottocampo di $A$ è una sottoalgebra che è un campo. Contiene $k$, poiché è una sottoalgebra.

::: proposition prop:csa-maximal-subfield (Sottocampi massimali) {lean="none: the proof rests on the double centralizer theorem, which is not in Lean yet"}
Sia $A$ centrale semplice su $k$ di grado $n$, e sia $K$ un sottocampo di $A$. Allora $[K : k] \leq n$, con uguaglianza esattamente quando $C_A(K) = K$. Se $A = D$ è un'algebra a divisione, allora $K$ è un sottocampo massimale di $D$ (cioè non è contenuto in un sottocampo più grande) esattamente quando $[K : k] = n$.
:::

::: proof
Il campo $K$ è semplice e commutativo, quindi $K \subseteq C_A(K)$. Per il @thm:csa-double-centralizer, $[K : k] \cdot \dim C_A(K) = n^2$. Poiché $[K : k] \leq \dim C_A(K)$, si ottiene $[K : k]^2 \leq n^2$, con uguaglianza esattamente quando $K = C_A(K)$.

Sia $A = D$, e sia $K$ un sottocampo massimale. Per $x \in C_D(K)$, l'anello $K[x]$ è commutativo, non ha divisori dello zero e ha dimensione finita su $k$. Come nella dimostrazione del @cor:artw-closed, è un campo. Quindi $K[x] = K$ e $x \in K$. Così $C_D(K) = K$, e $[K : k] = n$. Viceversa, se $[K : k] = n$, allora un sottocampo $L \supseteq K$ soddisfa $n \leq [L : k] \leq n$, quindi $L = K$.
:::

Quindi $k \subset K \subset D$ ha dimensioni $1$, $n$ e $n^2$ su $k$, come nella @fig:csa-centralizer.

::: figure fig:csa-centralizer {fig=a6-csa-centralizer width=0.9}
A sinistra: un sottocampo massimale $K$ di un'algebra a divisione centrale $D$ di grado $n$, con $C_D(K) = K$ e le dimensioni $1$, $n$, $n^2$ su $k$. A destra: il caso $\mathbb{R} \subset \mathbb{C} \subset \mathbb{H}$, con dimensioni $1$, $2$, $4$, e $C_{\mathbb{H}}(\mathbb{C}) = \mathbb{C}$.
:::

**I sottocampi dei quaternioni.** Sia $w \in P$ con $N(w) = 1$. Allora $w^2 = -1$, quindi $\mathbb{R} + \mathbb{R}w \cong \mathbb{C}$ è un sottocampo. Un sottocampo $K \neq \mathbb{R}$ ha grado $2$ per la @prop:csa-maximal-subfield, e contiene un elemento $x_0 + v$ con $0 \neq v \in P$. Quindi $K = \mathbb{R} + \mathbb{R}w$ con $w = \pm v/\sqrt{N(v)}$. Così i sottocampi di $\mathbb{H}$ isomorfi a $\mathbb{C}$ corrispondono alle rette per l'origine in $P = \mathbb{R}^3$ (@fig:csa-maximal-subfields). Per la @prop:csa-rotations, la rotazione che porta una retta in un'altra è un coniugio, quindi tutti questi sottocampi sono coniugati in $\mathbb{H}$.

::: figure fig:csa-maximal-subfields {fig=a6-csa-maximal-subfields width=0.7}
I sottocampi massimali di $\mathbb{H}$. Ogni coppia $\pm w$ di punti opposti sulla sfera unitaria dei quaternioni puri dà il sottocampo $\mathbb{R} + \mathbb{R}w \cong \mathbb{C}$. Le tre rette disegnate sono i sottocampi per $i$, per $j$, e per $\frac{1}{\sqrt 3}(i + j + ij)$.
:::

::: check chk:csa-centralizer
1. Trova il centralizzatore dell'algebra delle matrici diagonali in $M_3(\mathbb{Q})$. Quest'algebra è semplice?
2. Un'algebra a divisione centrale ha dimensione $9$ su $k$. Quale grado ha un sottocampo massimale?
3. Trova il centralizzatore di $j$ in $\mathbb{H}$.
:::
