---
title: Anelli non commutativi
source: content/A6-modules/09-length-krull-schmidt/02-flen-rings.md
source_hash: "296580f7"
translator: agent
reviewed_by: ""
---

## A sinistra e a destra

Un anello $R$ è un modulo sinistro su se stesso, e i suoi sottomoduli sono gli ideali sinistri. È anche un modulo destro su se stesso, e i suoi sottomoduli sono gli ideali destri.

::: definition def:flen-left-artinian (Condizioni sulle catene a sinistra e a destra)
Un anello $R$ è *noetheriano a sinistra* (*artiniano a sinistra*) quando $R$, come modulo sinistro su se stesso, è noetheriano (artiniano). È *noetheriano a destra* (*artiniano a destra*) quando $R$, come modulo destro su se stesso, è noetheriano (artiniano).
:::

::: lean def:flen-left-artinian
:::

Un modulo destro su $R$ è un modulo sinistro sull'anello opposto $R^{\mathrm{op}}$ (@prop:lmod-right-is-left). Quindi la @sec:flen-chains vale anche per i moduli destri, e $R$ è artiniano a destra esattamente quando $R^{\mathrm{op}}$ è artiniano a sinistra. Per un anello commutativo, gli ideali sinistri e destri coincidono con gli ideali, ed entrambe le condizioni sono quelle di A4. In generale i due lati possono differire.

## Un anello noetheriano da un solo lato

Sia $R$ l'anello delle matrici
$$ \begin{bmatrix} a & b \\ 0 & c \end{bmatrix} \qquad (a \in \mathbb{Z},\ b, c \in \mathbb{Q}) , $$
con la somma e il prodotto abituali. Il prodotto di due matrici di questo tipo ha elementi $aa'$, $ab' + bc'$ e $cc'$, quindi è di nuovo in $R$.

::: proposition prop:flen-left-not-right (noetheriano a destra ma non a sinistra) {lean="none: the proof needs a description of the one-sided ideals of the triangular ring, a long argument that is not in Lean yet"}
L'anello $R$ qui sopra è noetheriano a destra ma non noetheriano a sinistra. Non è né artiniano a sinistra né artiniano a destra.
:::

::: proof
Per un sottogruppo $B$ di $\mathbb{Q}$, sia $L_B$ l'insieme delle matrici con $a = c = 0$ e $b \in B$. La moltiplicazione a sinistra dà
$$ \begin{bmatrix} a & b' \\ 0 & c \end{bmatrix} \begin{bmatrix} 0 & b \\ 0 & 0 \end{bmatrix} = \begin{bmatrix} 0 & ab \\ 0 & 0 \end{bmatrix} , $$
e $ab \in B$ poiché $a \in \mathbb{Z}$. Quindi $L_B$ è un ideale sinistro. La catena $\mathbb{Z} \subset \frac{1}{2}\mathbb{Z} \subset \frac{1}{4}\mathbb{Z} \subset \cdots$ dà ideali sinistri che crescono all'infinito, e $\mathbb{Z} \supset 2\mathbb{Z} \supset 4\mathbb{Z} \supset \cdots$ dà ideali sinistri che decrescono all'infinito. Inoltre, le matrici con $a \in 2^k\mathbb{Z}$ formano un ideale destro $J_k$, poiché l'angolo di un prodotto è $aa'$. La catena $J_0 \supset J_1 \supset \cdots$ non si arresta.

Ora mostriamo che $R$ è noetheriano a destra. Sia $P$ l'ideale destro delle matrici con $c = 0$, e $Q$ l'ideale destro di quelle con $a = b = 0$. Allora $R = P \oplus Q$. La moltiplicazione a destra su $Q$ è la moltiplicazione di $c$ per gli elementi di $\mathbb{Q}$, quindi i sottomoduli di $Q$ sono $0$ e $Q$. In $P$, le matrici con $a = 0$ formano un sottomodulo $P_0$. I sottomoduli di $P_0$ sono di nuovo $0$ e $P_0$. In $P/P_0 \cong \mathbb{Z}$, la moltiplicazione a destra è la moltiplicazione di $a$ per interi, quindi i sottomoduli sono gli ideali di $\mathbb{Z}$. $Q$, $P_0$ e $P/P_0$ sono tutti e tre noetheriani, quindi $R$ è noetheriano a destra per la @prop:flen-extension, usata due volte.
:::

La @fig:flen-left-right mostra i due tipi di ideali. Gli ideali sinistri trattano $b$ come elemento del $\mathbb{Z}$-modulo $\mathbb{Q}$, che ha catene lunghe. Gli ideali destri trattano $b$ come elemento del $\mathbb{Q}$-modulo $\mathbb{Q}$, che è semplice.

::: figure fig:flen-left-right {fig=a6-flen-left-right width=0.9}
L'anello $R$ delle matrici triangolari superiori con $a \in \mathbb{Z}$ e $b, c \in \mathbb{Q}$. A sinistra: gli ideali sinistri $L_B$ per $B = \mathbb{Z}, \frac{1}{2}\mathbb{Z}, \frac{1}{4}\mathbb{Z}, \dots$ crescono all'infinito, poiché il fattore a sinistra moltiplica $b$ per un intero. A destra: l'ideale destro $P$ ha la catena $P \supset P_0 \supset 0$, con $P/P_0 \cong \mathbb{Z}$ noetheriano e $P_0 \cong \mathbb{Q}$ semplice, poiché il fattore a destra moltiplica $b$ per un numero razionale qualsiasi.
:::

## Algebre di dimensione finita

Sia $k$ un campo. Un'$k$-algebra $A$ di dimensione finita su $k$ è noetheriana e artiniana sia a sinistra sia a destra. Infatti, ogni ideale sinistro o destro è chiuso per moltiplicazione per gli scalari $\lambda \cdot 1$, quindi è un sottospazio, e una catena propria di sottospazi ha al più $\dim A + 1$ termini. Ciò vale per l'anello delle matrici $M_n(k)$, per l'anello $T_n(k)$ delle matrici triangolari superiori $n \times n$ e per l'algebra di gruppo $k[G]$ di un gruppo finito. Per il @cor:flen-finitely-generated, ogni modulo finitamente generato su un'algebra di questo tipo è noetheriano e artiniano.

Lo stesso vale per $M_n(D)$ su un anello a divisione $D$. Un ideale sinistro $L$ di $M_n(D)$ è chiuso per moltiplicazione a sinistra per le matrici scalari $dI$, quindi è un sottospazio di $M_n(D) \cong D^{n^2}$ su $D$. Una catena propria di sottospazi di $D^m$ ha al più $m + 1$ termini, per la @prop:flen-vector-space, più avanti. Per gli ideali destri, usiamo l'azione a destra di $D$.

::: check chk:flen-rings
1. Sia $R'$ l'anello delle matrici triangolari superiori con $a, b \in \mathbb{Q}$ e $c \in \mathbb{Z}$. Trova un ideale destro di $R'$ come $L_B$, e stabilisci da quale lato $R'$ è noetheriano.
2. L'anello $M_2(\mathbb{Z})$ è noetheriano a sinistra? È artiniano a sinistra?
3. Trova gli ideali sinistri di $T_2(k)$ che contengono la matrice $E_{12}$.
:::
