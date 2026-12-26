---
title: Il teorema di Artin-Wedderburn
source: content/A6-modules/11-artin-wedderburn/04-artw-artin-wedderburn.md
source_hash: "a9b76889"
translator: agent
reviewed_by: ""
---

## Anelli semisemplici come prodotti di anelli di matrici

Un anello semisemplice ha un numero finito di moduli semplici (@cor:ssm-ring-finite). Ciascuno di essi dà luogo a un anello di matrici, e l'anello è il prodotto.

::: theorem thm:artw-artin-wedderburn (Il teorema di Artin-Wedderburn)
Sia $R$ un anello semisemplice. Allora
$$ R \cong M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r) $$ {#eq:artw-product}
per anelli a divisione $D_1, \dots, D_r$ e interi $n_i \geq 1$. Qui $r$ è il numero degli $R$-moduli sinistri semplici a meno di isomorfismo, e le coppie $(n_i, D_i)$ sono uniche a meno dell'ordine e di isomorfismi dei $D_i$. Viceversa, ogni prodotto di questo tipo è un anello semisemplice.
:::

::: lean thm:artw-artin-wedderburn
:::

Questo è il **teorema di Artin-Wedderburn**. Nella @fig:artw-blocks, un elemento di $R$ è una matrice a blocchi diagonali, e l'$i$-esimo blocco ha elementi in $D_i$.

::: figure fig:artw-blocks {fig=a6-artw-blocks width=0.75}
L'anello $M_2(D_1) \times D_2 \times M_3(D_3)$ come matrici a blocchi diagonali $6 \times 6$. Le caselle all'esterno dei blocchi sono $0$. L'identità del blocco $i$ è l'idempotente centrale $e_i$, e $e_1 + e_2 + e_3 = 1$.
:::

::: proof
Siano $S_1, \dots, S_r$ gli $R$-moduli sinistri semplici a meno di isomorfismo. Per il @cor:ssm-ring-finite, ${}_R R$ è una somma diretta finita di ideali sinistri semplici, e ogni $S_i$ vi compare. Raggruppiamo gli addendi per tipo: ${}_R R \cong S_1^{n_1} \oplus \dots \oplus S_r^{n_r}$ con tutti gli $n_i \geq 1$. Sia $E_i = \operatorname{End}_R(S_i)$, un anello a divisione per il @thm:ssm-schur. Per il @thm:lmod-end-of-r e il @thm:ssm-end-isotypic,
$$ R^{\mathrm{op}} \cong \operatorname{End}_R({}_R R) \cong M_{n_1}(E_1) \times \dots \times M_{n_r}(E_r) . $$
Prendiamo gli opposti e usiamo la trasposizione in ogni fattore come nella dimostrazione del @thm:artw-wedderburn. Si ottiene così l'@eq:artw-product con $D_i = E_i^{\mathrm{op}}$. Il viceversa è la @prop:ssm-matrix-ring.

Unicità. Sia $R = R_1 \times \dots \times R_s$ con $R_j = M_{m_j}(D'_j)$, e sia $e_j$ l'identità di $R_j$. Gli $e_j$ sono idempotenti centrali con $e_1 + \dots + e_s = 1$. Sia $S$ un $R$-modulo semplice. Allora $S = e_1 S \oplus \dots \oplus e_s S$, e ogni $e_j S$ è un sottomodulo, poiché $e_j$ è centrale. Dunque esattamente un $e_j S$ è non nullo, e $R$ agisce su $S$ attraverso $R_j$. Per il @thm:artw-matrix-simple, $S \cong D_j'^{m_j}$ con $R_j$ che agisce sulle colonne. Moduli relativi a indici $j$ diversi non sono isomorfi, poiché $e_j$ agisce su uno come $1$ e sull'altro come $0$. Quindi $s = r$ e, dopo un riordinamento, $S_j \cong D_j'^{m_j}$. Allora $\operatorname{End}_R(S_j) \cong D_j'^{\mathrm{op}}$, dunque $D'_j \cong D_j$. Il fattore $R_j$ è la somma delle sue $m_j$ colonne, ciascuna isomorfa a $S_j$, e gli altri fattori non contengono alcuna copia di $S_j$. Quindi $m_j$ è la molteplicità $n_j$ di $S_j$ in ${}_R R$, che è unica per la @prop:ssm-multiplicity.
:::

La dimostrazione mostra come leggere il prodotto. Il numero $r$ di fattori è il numero dei moduli semplici. L'intero $n_i$ è il numero di copie di $S_i$ in ${}_R R$, e $D_i$ è l'opposto di $\operatorname{End}_R(S_i)$. Nella direzione opposta, i moduli semplici di $M_{n_1}(D_1) \times \dots \times M_{n_r}(D_r)$ sono gli spazi delle colonne $D_i^{n_i}$, con il fattore $i$ che agisce e gli altri fattori che agiscono come $0$.

Per esempio, $\mathbb{Q} \times M_2(\mathbb{Q})$ ha due moduli semplici, $\mathbb{Q}$ e $\mathbb{Q}^2$. L'anello $\mathbb{Q}(i) \times \mathbb{Q}(i)$ ha anch'esso due moduli semplici. Sono entrambi $\mathbb{Q}(i)$ come gruppi abeliani, ma non sono isomorfi come moduli, poiché $(1, 0)$ agisce come $1$ su uno e come $0$ sull'altro.

Gli anelli finiti mostrano quanto il teorema sia vincolante. Sia $R$ un anello semisemplice finito. Ciascun $D_i$ è un anello a divisione finito, quindi è un campo $\mathbb{F}_{q_i}$ per il teorema di Wedderburn del 1905 (@exr:rng-wedderburn). Allora $R \cong \prod M_{n_i}(\mathbb{F}_{q_i})$ e $|R| = \prod q_i^{n_i^2}$. Con $|R| = 16$ scriviamo $q_i = 2^{f_i}$, e quindi $\sum f_i n_i^2 = 4$. Un fattore con $n_i = 2$ richiede $f_i = 1$ ed esaurisce la somma. Dunque esistono esattamente sei anelli semisemplici con $16$ elementi:
$$ M_2(\mathbb{F}_2) , \quad \mathbb{F}_{16} , \quad \mathbb{F}_8 \times \mathbb{F}_2 , \quad \mathbb{F}_4 \times \mathbb{F}_4 , \quad \mathbb{F}_4 \times \mathbb{F}_2^2 , \quad \mathbb{F}_2^4 . $$
Solo il primo non è commutativo. Anelli come $\mathbb{Z}/16$ o $\mathbb{F}_2[C_4]$ hanno anch'essi $16$ elementi, ma non compaiono nell'elenco. Sono commutativi e hanno elementi nilpotenti non nulli ($4$ e $1 + x$), mentre ogni anello commutativo nell'elenco è un prodotto di campi.

Un anello semisemplice è artiniano a sinistra e artiniano a destra, poiché lo è ogni fattore $M_{n_i}(D_i)$. Un anello semplice è semisemplice esattamente quando è artiniano a sinistra: una direzione è il @lem:artw-minimal-semisimple, l'altra è la prima frase di questo paragrafo. Allora $r = 1$ e il @thm:artw-artin-wedderburn coincide con il @thm:artw-wedderburn.

## Algebre semisemplici

Sia $k$ un campo. Una $k$-algebra $R$ di dimensione finita su $k$ che è un anello semisemplice è un'**algebra semisemplice**. Nel @thm:artw-artin-wedderburn l'anello $E_i = \operatorname{End}_R(S_i)$ contiene $k$ grazie all'azione di $k \subseteq R$. Inoltre $E_i \subseteq \operatorname{End}_k(S_i)$, e $S_i$ ha dimensione finita su $k$, quindi ogni $D_i$ è un'algebra a divisione su $k$ di dimensione finita. L'isomorfismo dell'@eq:artw-product è $k$-lineare, e contando le dimensioni si ottiene
$$ \dim_k R = \sum_{i=1}^{r} n_i^2 \dim_k D_i . $$ {#eq:artw-dimension}

::: corollary cor:artw-closed (Algebre semisemplici su un campo algebricamente chiuso)
Sia $k$ algebricamente chiuso e sia $R$ una $k$-algebra semisemplice. Allora $R \cong M_{n_1}(k) \times \dots \times M_{n_r}(k)$ e $\dim_k R = n_1^2 + \dots + n_r^2$.
:::

::: proof
Sia $D$ un'algebra a divisione di dimensione finita su $k$, con $k$ nel centro di $D$. Per $d \in D$, l'anello $k[d]$ è commutativo, non ha divisori dello zero e ha dimensione finita su $k$. Dunque è un campo di grado finito su $k$, e coincide con $k$. Così $d \in k$ e $D = k$. Applichiamo questo a ogni $D_i$ e usiamo l'@eq:artw-dimension.
:::

::: lean cor:artw-closed
:::

Su $\mathbb{R}$ c'è più spazio. Le algebre a divisione di dimensione finita su $\mathbb{R}$ sono $\mathbb{R}$, $\mathbb{C}$ e $\mathbb{H}$, per un teorema di Frobenius [@frobenius1878]. Dunque un'$\mathbb{R}$-algebra semisemplice è un prodotto di anelli $M_n(\mathbb{R})$, $M_n(\mathbb{C})$ e $M_n(\mathbb{H})$. La @sec:artw-group-algebras mostra che tutti e tre i tipi compaiono nelle algebre di gruppo.

::: check chk:artw-artin-wedderburn
1. Elenca i moduli semplici di $\mathbb{C} \times M_3(\mathbb{C}) \times M_3(\mathbb{C})$, con le loro dimensioni su $\mathbb{C}$.
2. Una $\mathbb{C}$-algebra semisemplice ha dimensione $5$. Che cos'è?
3. Quali anelli semisemplici hanno esattamente un modulo semplice a meno di isomorfismo?
:::
