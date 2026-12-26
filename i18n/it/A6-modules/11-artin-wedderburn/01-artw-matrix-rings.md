---
title: Anelli di matrici su anelli a divisione
source: content/A6-modules/11-artin-wedderburn/01-artw-matrix-rings.md
source_hash: "47334876"
translator: agent
reviewed_by: ""
---

## Gli ideali sinistri di un anello di matrici

L'anello $M_2(\mathbb{F}_2)$ ha $16$ elementi e una ricerca completa tra i suoi sottoinsiemi trova esattamente cinque ideali sinistri. Sono $0$, l'anello intero e tre ideali sinistri di $4$ elementi ciascuno. Ognuno dei tre è l'insieme delle matrici le cui righe appartengono a una retta $W$ dello spazio delle righe $\mathbb{F}_2^2$ (@fig:artw-left-ideals). Per esempio, le matrici con entrambe le righe in $W = \langle (1, 0) \rangle$ sono le matrici con seconda colonna $0$.

::: figure fig:artw-left-ideals (Ideali sinistri di matrici) {fig=a6-artw-left-ideals width=0.95}
Le tre rette per $0$ in $\mathbb{F}_2^2$, e i tre ideali sinistri di $M_2(\mathbb{F}_2)$ con $4$ elementi. Una matrice appartiene all'ideale sinistro dello stesso colore quando entrambe le sue righe appartengono alla retta $W$. Qui $a, b \in \mathbb{F}_2$.
:::

Il motivo è che la moltiplicazione a sinistra agisce sulle righe. La riga $i$ di $BA$ è $\sum_k b_{ik} \cdot (\text{riga } k \text{ di } A)$, una combinazione delle righe di $A$ con coefficienti a sinistra. Lo stesso vale su ogni anello a divisione $D$. Scriviamo $D^{1 \times n}$ per lo spazio delle righe, uno spazio vettoriale sinistro su $D$, e indichiamo con $E_{ij}$ le matrici elementari.

::: proposition prop:artw-left-ideals (Ideali sinistri e sottospazi) {lean="none: the bijection with subspaces needs a row by row argument with matrix units, a long argument that is not in Lean yet"}
Sia $D$ un anello a divisione e $n \geq 1$. Per un sottospazio sinistro $W$ di $D^{1 \times n}$, sia $L_W$ l'insieme delle matrici in $M_n(D)$ le cui righe appartengono tutte a $W$. Allora $W \mapsto L_W$ è una biiezione dai sottospazi sinistri di $D^{1 \times n}$ agli ideali sinistri di $M_n(D)$, e conserva le inclusioni.
:::

::: proof
Le righe di $BA$ sono combinazioni delle righe di $A$, quindi $L_W$ è un ideale sinistro. Sia $L$ un ideale sinistro, e sia $W$ l'insieme di tutte le righe di tutti gli elementi di $L$. Se $r$ è la riga $i$ di $A \in L$, allora $E_{1i} A \in L$ ha prima riga $r$ e le altre righe nulle. Quindi $E_{1i}A + E_{1j}A'$ ha prima riga $r + r'$, e $(d E_{11})E_{1i}A$ ha prima riga $dr$. Dunque $W$ è un sottospazio sinistro, e $L \subseteq L_W$ per la scelta di $W$. Viceversa, sia $A \in L_W$ con righe $a_1, \dots, a_n$. Ciascuna $a_i$ è la riga $j_i$ di una certa $A_i \in L$, quindi $E_{i j_i} A_i \in L$ ha riga $i$ uguale ad $a_i$ e le altre righe nulle. La loro somma è $A$, quindi $A \in L$. Dunque $L = L_W$. Il sottospazio $W$ è l'insieme delle righe di $L_W$, quindi $W \mapsto L_W$ è iniettiva.
:::

Quindi gli ideali sinistri di $M_n(D)$ formano lo stesso reticolo dei sottospazi sinistri di $D^{1 \times n}$, i vettori riga. Per $D = \mathbb{F}_2$ e $n = 2$ ci sono cinque sottospazi, e quindi i cinque ideali sinistri qui sopra.

::: definition def:artw-minimal-left-ideal (Ideale sinistro minimale)
Un **ideale sinistro minimale** di un anello $R$ è un ideale sinistro $L \neq 0$ che non contiene altri ideali sinistri oltre a $0$ e $L$.
:::

::: lean def:artw-minimal-left-ideal
:::

Un ideale sinistro minimale è la stessa cosa di un sottomodulo semplice di ${}_R R$. In $M_n(D)$ gli ideali sinistri minimali sono i $L_W$ con $\dim W = 1$. Per $W = D e_1$ questo è l'insieme $C_1$ delle matrici nulle tranne nella prima colonna, come nella @prop:ssm-matrix-simple. L'anello $\mathbb{Z}$ non ha ideali minimali, poiché $n\mathbb{Z} \supsetneq 2n\mathbb{Z} \neq 0$ per ogni $n \geq 1$.

## Anelli semplici

Gli ideali bilateri di $M_n(D)$ sono molto meno numerosi degli ideali sinistri. A4 ha dimostrato che $M_n(F)$ non ha ideali bilateri diversi da $0$ e da se stesso per un campo $F$ (@prop:rng-matrix-ideals). La stessa dimostrazione funziona su un anello a divisione.

::: definition def:artw-simple-ring (Anello semplice)
Un anello $R$ è un **anello semplice** quando $R \neq 0$ e i suoi unici ideali bilateri sono $0$ e $R$.
:::

::: lean def:artw-simple-ring
:::

Un anello a divisione è semplice, poiché ogni elemento non nullo è invertibile. Un anello commutativo è semplice esattamente quando è un campo (@thm:rng-field-ideals). Un anello semplice può non essere un modulo semplice su se stesso: $M_2(\mathbb{F}_2)$ è un anello semplice con tre ideali sinistri diversi da $0$ e da $M_2(\mathbb{F}_2)$.

::: theorem thm:artw-matrix-simple (Anelli di matrici su un anello a divisione)
Sia $D$ un anello a divisione e $n \geq 1$. Allora $M_n(D)$ è un anello semplice, è artiniano a sinistra e a destra, ed è semisemplice. Il suo unico modulo sinistro semplice, a meno di isomorfismo, è il modulo delle colonne $D^n$, e $\operatorname{End}_{M_n(D)}(D^n) \cong D^{\mathrm{op}}$.
:::

::: proof
Sia $J \neq 0$ un ideale bilatero, e sia $A \in J$ con $a_{kl} \neq 0$. Per ogni $i, j$,
$$ (a_{kl}^{-1} I) \, E_{ik} \, A \, E_{lj} = a_{kl}^{-1} a_{kl} E_{ij} = E_{ij} , $$
e questo appartiene a $J$. Quindi $I = E_{11} + \dots + E_{nn} \in J$ e $J = M_n(D)$.

Ogni ideale sinistro è un sottospazio sinistro di $M_n(D) \cong D^{n^2}$ rispetto alle matrici scalari $dI$, quindi una catena strettamente decrescente di ideali sinistri ha lunghezza al più $n^2$. Lo stesso vale per gli ideali destri. Quindi $M_n(D)$ è artiniano a sinistra e a destra (vedi anche la @def:flen-left-artinian). Le ultime affermazioni sono la @prop:ssm-matrix-ring, la @prop:ssm-matrix-simple e l'@ex:ssm-end-column.
:::

::: lean thm:artw-matrix-simple
:::

Il resto di questo capitolo dimostra il viceversa. Un anello semplice artiniano a sinistra è un anello della forma $M_n(D)$ (@thm:artw-wedderburn), e un anello semisemplice è un prodotto di anelli di questo tipo (@thm:artw-artin-wedderburn).

::: pitfall pit:artw-end-op
L'anello $\operatorname{End}_{M_n(D)}(D^n)$ è $D^{\mathrm{op}}$, non $D$. L'applicazione $\rho_d(v) = vd$ è lineare, e $\rho_d \rho_{d'}(v) = v d' d$, quindi $\rho_d \rho_{d'} = \rho_{d'd}$. Per un campo, o per i quaternioni $\mathbb{H}$, che sono isomorfi al loro opposto con $q \mapsto \bar q$, la differenza non si nota. In generale invece sì, quindi fai attenzione al lato.
:::

::: check chk:artw-matrix-rings
1. Quanti ideali sinistri ha $M_2(\mathbb{F}_3)$?
2. Quale ideale sinistro di $M_3(\mathbb{Q})$ corrisponde al piano $x_3 = 0$ dei vettori riga?
3. $\mathbb{Z}/6$ è un anello semplice? E $\mathbb{Z}/7$?
:::
