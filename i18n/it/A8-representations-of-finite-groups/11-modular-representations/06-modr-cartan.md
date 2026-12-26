---
title: Moduli proiettivi e la matrice di Cartan
source: content/A8-representations-of-finite-groups/11-modular-representations/06-modr-cartan.md
source_hash: "085ab59d"
translator: agent
reviewed_by: ""
---

In A6 abbiamo incontrato i moduli indecomponibili principali di un anello artiniano (@def:jrad-principal-indecomposable) e abbiamo detto che per $k[G]$ sono i moduli proiettivi di questa teoria. Qui li usiamo.

## I moduli indecomponibili principali

Per la @prop:jrad-pim-simple, ogni $S_j$ è la cima $P_j/JP_j$ di un modulo indecomponibile principale $P_j = k[G]e$, unico a meno di isomorfismo. Poiché $k[G]/J \cong \bigoplus_j S_j^{n_j}$ con $n_j = \dim S_j$ (@cor:artw-closed), gli idempotenti sollevati danno
$$ k[G] \cong P_1^{n_1} \oplus \dots \oplus P_l^{n_l} . $$
Ogni $P_j$ è un addendo diretto di $k[G]$, quindi è proiettivo. Confrontando le dimensioni, $|G| = \sum_j n_j\dim P_j$.

::: definition def:modr-cartan (Matrice di Cartan) {lean="none: the definition counts the composition factors of the projective indecomposable modules, and Mathlib has no such counts for representations, so it is left to a later pass"}
Sia $c_{ij}$ il numero di volte in cui $S_i$ compare come fattore di composizione di $P_j$. La **matrice di Cartan di un'algebra di gruppo** $k[G]$ è la matrice $l \times l$ $C = (c_{ij})$. I suoi elementi sono gli invarianti di Cartan.
:::

Quindi $\dim P_j = \sum_i c_{ij}n_i$, e $c_{jj} \ge 1$.

::: theorem thm:modr-cdc (Reciprocità di Brauer) {lean="none: Mathlib has no theory of Brauer characters and modular representations of finite groups, and the proof is left to a later pass"}
$C = D^{\mathsf T}D$. In particolare $C$ è simmetrica.
:::

Lo dimostriamo solo quando $p \nmid |G|$. Allora $k[G]$ è semisemplice, quindi $J = 0$ e $P_j = S_j$. Così $C = I$, e $D^{\mathsf T}D = I$ per il @cor:modr-coprime. Il caso generale solleva ogni $P_j$ a un reticolo su $R$ e conta in due modi [@serre1977, Parte III]. L'@exr:modr-reciprocity ne traccia la dimostrazione.

## Esempi

Per $C_p$, l'unico modulo indecomponibile principale è $k[G] = J_p$, con $p$ fattori banali. Quindi $C = (p)$. La matrice $D$ è una colonna di $p$ elementi uguali a $1$, e $D^{\mathsf T}D = (p)$.

Per $S_3$ con $p = 2$, la @sec:modr-indecomposable ha trovato $k[G] = P_1 \oplus V_0^2$, con $P_1$ di dimensione $2$ e due fattori banali. Quindi $P_{V_0} = V_0$, e $C = \operatorname{diag}(2, 1)$.

Per $S_3$ con $p = 3$, poniamo $s = (1\,2)$. Allora $e = -(1 + s)$ è un idempotente, poiché $(1 + s)^2 = 2(1 + s)$. Il modulo $k[G]e$ ha come base i vettori $ge$ al variare di $g$ in un insieme di rappresentanti delle classi laterali di $\langle s \rangle$. Quindi è il modulo di permutazione $k^3$ della @sec:modr-opening. I suoi sottomoduli formano una catena con fattori $1$, $\operatorname{sgn}$ e $1$, dunque è indecomponibile con cima $1$. Quindi $P_1 = k^3$ e $P_{\operatorname{sgn}} = P_1 \otimes \operatorname{sgn}$. Questo dà
$$ C_{S_3, 3} = \begin{pmatrix} 2 & 1 \\ 1 & 2 \end{pmatrix}, \qquad \det C = 3 , $$
e $D^{\mathsf T}D$ è la stessa per la matrice $D_{S_3, 3}$ della @prop:modr-small.

Per $S_4$ con $p = 2$, il @thm:modr-cdc e $D_{S_4, 2}$ danno la matrice della @fig:modr-cartan:
$$ C_{S_4, 2} = \begin{pmatrix} 4 & 2 \\ 2 & 3 \end{pmatrix}, \qquad \det C = 8 . $$
Allora $\dim P_1 = 4 + 2 \cdot 2 = 8$ e $\dim P_{V_0} = 2 + 3 \cdot 2 = 8$, e $1 \cdot 8 + 2 \cdot 8 = 24$. Per $S_4$ con $p = 3$, $\det C = 3$, e ogni $P_j$ ha dimensione $3$, quindi $\sum_j n_j \dim P_j = 3(1 + 1 + 3 + 3) = 24$.

::: figure fig:modr-cartan {fig=a8-modr-cartan width=0.9}
Il prodotto $D^{\mathsf T}D$ per $S_4$ con $p = 2$. L'elemento $4$ conta le quattro righe con un $1$ nella prima colonna, e l'elemento $2$ conta le righe con un $1$ in entrambe le colonne.
:::

In tutti questi esempi $\det C$ è una potenza di $p$. Il pacchetto calcola $\det C = 16$ e $9$ per $S_5$ con $p = 2$ e $3$.

::: check chk:modr-cartan
1. Trova $C$ per $C_2 \times C_2$ con $p = 2$.
2. Usa $C_{S_3, 2}$ per trovare $\dim P_1$ e $\dim P_{V_0}$, e verifica che $|G| = \sum_j n_j\dim P_j$.
3. Trova $C$ per $S_4$ con $p = 3$ a partire da $D_{S_4, 3}$.
:::
