---
title: Campi di spezzamento
source: content/A6-modules/13-central-simple-algebras/07-csa-splitting.md
source_hash: "a0ab17e5"
translator: agent
reviewed_by: ""
---

Su una chiusura algebrica ogni algebra centrale semplice diventa un anello di matrici (@prop:csa-dimension-square). Un campo più piccolo spesso fa lo stesso. Questa sezione trova campi di questo tipo per $\mathbb{H}$ e per ogni algebra a divisione centrale.

## La definizione

::: definition def:csa-splitting-field (Campo di spezzamento di un'algebra)
Sia $A$ centrale semplice su $k$ di grado $n$. Un campo $K \supseteq k$ spezza $A$ quando $A \otimes K \cong M_n(K)$ come algebre su $K$. Un campo di questo tipo è un **campo di spezzamento di un'algebra** $A$.
:::

::: lean def:csa-splitting-field
:::

Una chiusura algebrica $\bar k$ spezza ogni $A$, per la @prop:csa-dimension-square. Il campo $k$ spezza $A$ esattamente quando $A \cong M_n(k)$, cioè quando $[A] = 1$ in $\operatorname{Br}(k)$. Se $K$ spezza $A$ e $L \supseteq K$ è un campo più grande, allora $L$ spezza $A$, poiché $A \otimes_k L \cong (A \otimes_k K) \otimes_K L \cong M_n(K) \otimes_K L \cong M_n(L)$.

## I quaternioni sui numeri complessi

In questa sottosezione $\mathrm{i}$ indica il numero complesso con $\mathrm{i}^2 = -1$, e $i$, $j$ sono i quaternioni.

::: proposition prop:csa-h-tensor-c (I quaternioni sui numeri complessi) {lean="none: the isomorphism needs explicit complex matrices and a dimension count, a long computation that is not in Lean yet"}
Siano
$$ I = \begin{bmatrix} \mathrm{i} & 0 \\ 0 & -\mathrm{i} \end{bmatrix}, \qquad J = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}, \qquad IJ = \begin{bmatrix} 0 & \mathrm{i} \\ \mathrm{i} & 0 \end{bmatrix} . $$
Esiste un isomorfismo di $\mathbb{C}$-algebre $\mathbb{H} \otimes_{\mathbb{R}} \mathbb{C} \to M_2(\mathbb{C})$ tale che $i \otimes 1 \mapsto I$, $j \otimes 1 \mapsto J$ e $1 \otimes z \mapsto z \cdot 1$. Quindi $\mathbb{C}$ spezza $\mathbb{H}$.
:::

::: proof
Qui $I^2 = J^2 = -1$, e $JI = \begin{bmatrix} 0 & -\mathrm{i} \\ -\mathrm{i} & 0 \end{bmatrix} = -IJ$. Quindi il @lem:csa-quaternion-maps dà un omomorfismo di $\mathbb{R}$-algebre $f : \mathbb{H} \to M_2(\mathbb{C})$ con $f(i) = I$ e $f(j) = J$. Le matrici scalari $g(z) = z \cdot 1$ commutano con ogni $f(x)$, quindi il @lem:csa-commuting dà $h : \mathbb{H} \otimes_{\mathbb{R}} \mathbb{C} \to M_2(\mathbb{C})$, e $h$ è $\mathbb{C}$-lineare. Il dominio è semplice per il @thm:csa-tensor, quindi $h$ è iniettiva. Entrambi i membri hanno dimensione $8$ su $\mathbb{R}$.
:::

Queste sono le matrici $\begin{bmatrix} z & w \\ -\bar w & \bar z \end{bmatrix}$ della @sec:rng-examples. La @fig:csa-splitting mostra la base.

::: figure fig:csa-splitting {fig=a6-csa-splitting width=0.95}
Le immagini della base $1, i, j, ij$ di $\mathbb{H}$ tramite $\mathbb{H} \otimes_{\mathbb{R}} \mathbb{C} \cong M_2(\mathbb{C})$. Le quattro matrici sono linearmente indipendenti su $\mathbb{C}$, quindi formano una base di $M_2(\mathbb{C})$. Il quadrato di ognuna è $\pm 1$, come richiede la tabella di $(-1, -1)_{\mathbb{R}}$.
:::

## I sottocampi massimali spezzano

Il campo $\mathbb{C}$ è un sottocampo massimale di $\mathbb{H}$. Questo è il caso generale.

::: proposition prop:csa-subfield-splits (Un sottocampo massimale spezza) {lean="none: the proof rests on the double centralizer theorem, which is not in Lean yet"}
Sia $A$ centrale semplice su $k$ di grado $n$, e sia $K \subseteq A$ un sottocampo con $[K : k] = n$. Allora $K$ spezza $A$. In particolare, ogni sottocampo massimale di un'algebra a divisione centrale $D$ spezza $D$.
:::

::: proof
Facciamo agire $K$ su $A$ a destra, $x \cdot c = xc$. Così $A$ diventa uno spazio vettoriale su $K$ di dimensione $n^2/n = n$, quindi $\operatorname{End}_K(A) \cong M_n(K)$. Per $a \in A$ e $c \in K$, le applicazioni $x \mapsto ax$ e $x \mapsto xc$ sono $K$-lineari, poiché $K$ è commutativo, e commutano. Per il @lem:csa-commuting esiste un omomorfismo $h : A \otimes K \to \operatorname{End}_K(A)$ con $h(a \otimes c)(x) = axc$, ed è $K$-lineare. Il dominio è semplice per il @thm:csa-tensor, quindi $h$ è iniettiva. Entrambi i membri hanno dimensione $n^3$ su $k$. L'ultima frase segue dalla @prop:csa-maximal-subfield.
:::

Ad esempio, se $a$ non è un quadrato, allora $k(\sqrt a) \cong k + ki$ spezza $(a, b)_k$. Ogni classe in $\operatorname{Br}(k)$ è spezzata da un campo di grado finito su $k$, un sottocampo massimale della sua algebra a divisione. Su un'estensione finita di $\mathbb{Q}$ si può dire di più. Per il teorema di Albert, Brauer, Hasse e Noether [@brauerhassenoether1932], ogni algebra a divisione centrale è ciclica. Ha quindi un sottocampo massimale che è un'estensione di Galois con gruppo di Galois ciclico.

::: check chk:csa-splitting
1. Indica un campo di grado $2$ su $\mathbb{Q}$ che spezza $(-1, -1)_{\mathbb{Q}}$.
2. $\mathbb{R}$ spezza $(2, 3)_{\mathbb{Q}}$?
3. Trova la matrice di $1 + i + j + ij$ con l'isomorfismo della @prop:csa-h-tensor-c.
:::
