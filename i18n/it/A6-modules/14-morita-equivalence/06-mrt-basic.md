---
title: Algebre basiche e gruppo di Brauer
source: content/A6-modules/14-morita-equivalence/06-mrt-basic.md
source_hash: "b4eac9c9"
translator: agent
reviewed_by: ""
---

Su un anello artiniano a sinistra, ogni classe di Morita contiene un anello basico, in cui nessun modulo proiettivo indecomponibile si ripete.

## Anelli basici

Sia $R$ artiniano a sinistra. Allora $R$ ha lunghezza finita come modulo sinistro per il @thm:jrad-hopkins-levitzki. Per il @thm:flen-krull-schmidt e il @thm:lmod-summands-idempotents, $R = Re_1 \oplus \dots \oplus Re_m$ con $e_i$ [[primitive-idempotent|idempotenti primitivi]] ortogonali di somma $1$. Gli $Re_i$ sono i [[principal-indecomposable-module|moduli indecomponibili principali]] (@def:jrad-principal-indecomposable), e il @thm:flen-krull-schmidt mostra che le loro classi di isomorfismo, con le loro molteplicità, non dipendono dalla scelta degli $e_i$.

::: definition def:mrt-basic-algebra (Anello basico)
Un anello artiniano a sinistra $R$ è un **anello basico** quando, in una scomposizione $R = Re_1 \oplus \dots \oplus Re_m$ in moduli indecomponibili principali, gli $Re_i$ sono a due a due non isomorfi. Un'algebra basica su un campo è un anello basico che è un'algebra di dimensione finita.
:::

::: lean def:mrt-basic-algebra
:::

Un anello a divisione è basico, con $m = 1$. Lo è anche un prodotto $D_1 \times \dots \times D_m$ di anelli a divisione: l'identità $e_i$ di $D_i$ agisce come $1$ su $Re_i = D_i$ e come $0$ su $Re_j$ per $j \neq i$. L'anello $M_2(k)$ non è basico: $M_2(k)E_{11} \cong M_2(k)E_{22}$, poiché entrambi sono il modulo delle colonne $k^2$.

::: theorem thm:mrt-basic (L'anello basico di una classe di Morita) {lean="none: the proof rests on the corollary on corner rings, which is not in Lean yet"}
Sia $R = Re_1 \oplus \dots \oplus Re_m$ artiniano a sinistra, con $e_i$ idempotenti primitivi ortogonali di somma $1$. Scegliamo $i_1, \dots, i_s$ tali che ogni $Re_i$ sia isomorfo a esattamente un $Re_{i_j}$, e poniamo $e = e_{i_1} + \dots + e_{i_s}$. Allora

1. $e$ è un idempotente pieno, e $R \sim eRe$;
2. $eRe$ è un anello basico, con la scomposizione $eRe = eRe_{i_1} \oplus \dots \oplus eRe_{i_s}$.
:::

::: proof
1. $e$ è un idempotente, poiché gli $e_{i_j}$ sono ortogonali, e $Re = Re_{i_1} \oplus \dots \oplus Re_{i_s}$. Ogni $Re_i$ è isomorfo a un addendo diretto di $Re$, quindi $R$ è un addendo diretto di $(Re)^m$, e $Re$ è un generatore. Per la @prop:mrt-full-idempotent, $e$ è pieno, e il @cor:mrt-corner dà $R \sim eRe$ con l'equivalenza $F(M) = eM$.

2. $F(Re) = eRe$ è l'anello $eRe$ come modulo sinistro su se stesso. Il modulo $Re$ è artiniano, come addendo diretto di $R$, quindi $eRe$ è artiniano a sinistra per il @thm:mrt-keeps. Gli $e_{i_j}$ appartengono a $eRe$, sono ortogonali, e la loro somma $e$ è l'identità di $eRe$. Quindi $eRe = \bigoplus_j (eRe)e_{i_j}$, e $(eRe)e_{i_j} = eRe_{i_j} = F(Re_{i_j})$. Ogni $F(Re_{i_j})$ è indecomponibile per il @thm:mrt-keeps, quindi ogni $e_{i_j}$ è primitivo in $eRe$. Se $F(Re_{i_j}) \cong F(Re_{i_l})$, allora $Re_{i_j} \cong GF(Re_{i_j}) \cong GF(Re_{i_l}) \cong Re_{i_l}$, quindi $j = l$.
:::

Chiamiamo $eRe$ l'anello basico di $R$. L'@exr:mrt-basic-unique mostra che non dipende dalle scelte, a meno di isomorfismo, e che anelli artiniani a sinistra equivalenti secondo Morita hanno anelli basici isomorfi.

::: example ex:mrt-basic-examples (Anelli basici)
1. Sia $R = M_2(k) \times k$. Gli idempotenti $(E_{11}, 0)$, $(E_{22}, 0)$, $(0, 1)$ sono ortogonali e hanno somma $1$. Per ciascuno di essi $eRe \cong k$, quindi $\operatorname{End}_R(Re) \cong k$ non ha idempotenti diversi da $0$ e $1$, e $e$ è primitivo. I primi due danno moduli isomorfi. Con $e = (E_{11}, 1)$, $eRe = kE_{11} \times k \cong k \times k$. Quindi $M_2(k) \times k \sim k \times k$, come nell'@ex:mrt-product.
2. $\Lambda = T_2(k)$ è basico: i suoi moduli indecomponibili principali $\Lambda E_{11}$ e $\Lambda E_{22}$ hanno dimensioni $1$ e $2$ (@fig:jrad-pims).
3. L'algebra dei cammini $kA_2$ del quiver $1 \xrightarrow{a} 2$ è isomorfa a $\Lambda$ tramite $e_1 \mapsto E_{22}$, $e_2 \mapsto E_{11}$, $a \mapsto E_{12}$, quindi è basica. Ogni algebra dei cammini $kQ$ di un quiver finito senza cicli orientati è basica. Il suo modulo $kQe_v$ ha come base i cammini che partono da $v$. Lo spazio $\operatorname{Hom}(kQe_v, kQe_w) \cong e_vkQe_w$ (@prop:mrt-full-idempotent) è generato dai cammini da $w$ a $v$. Quindi $kQe_v \cong kQe_w$ richiede cammini in entrambe le direzioni, e allora $v = w$. Inoltre $e_vkQe_v = ke_v$, quindi $kQe_v$ è indecomponibile.
:::

La @fig:mrt-basic mostra questi anelli con i quiver: un vertice per ogni modulo indecomponibile principale a meno di isomorfismo.

::: figure fig:mrt-basic {fig=a6-mrt-basic width=0.95}
Tre classi di Morita e i loro anelli basici. A sinistra: $M_2(k) \times k$ ha tre moduli indecomponibili principali, due dei quali isomorfi, e il suo anello basico $k \times k$ ha due vertici. Al centro: $T_2(k)$ e $kA_2$ sono basici, con due vertici e una freccia. A destra: $M_3(k)$ è nella classe di $k$, un vertice.
:::

::: algorithm alg:mrt-basic (L'anello basico di un prodotto di anelli di matrici) {lean="none: the proof that the method is correct rests on the basic ring of a Morita class, which is not in Lean yet"}
Ingressi: un primo $p$ e dimensioni $n_1, \dots, n_r$. Uscita: l'idempotente $e$ del @thm:mrt-basic per $R = M_{n_1}(\mathbb{F}_p) \times \dots \times M_{n_r}(\mathbb{F}_p)$, e le dimensioni di $R$, $ReR$ ed $eRe$.

1. scrivi $R$ come matrici a blocchi diagonali di dimensione $n_1 + \dots + n_r$, con la base delle matrici elementari dei blocchi
2. poni in $e$ un $1$ nella prima posizione di ogni blocco e $0$ altrove
3. verifica che $e^2 = e$ e che $e$ appartenga al sottospazio generato dalla base
4. calcola $\dim ReR$ dai prodotti $aeb$ di elementi della base, e verifica che sia $\dim R$
5. calcola $eRe$ dai prodotti $eae$, e verifica che sia commutativo; restituisci $e$ e le tre dimensioni
:::

La funzione `BasicAlgebra` di `examples/A6/morita` esegue i passi da 3 a 5. Il passo 4 è la @prop:mrt-full-idempotent. Il passo 5 è adatto a prodotti di anelli di matrici su $\mathbb{F}_p$, il cui anello basico è $\mathbb{F}_p^r$. Respinge anelli basici non commutativi, come $T_2(\mathbb{F}_p)$ con $e = 1$. L'@exr:mrt-compute-basic la usa.

## L'equivalenza di Brauer è l'equivalenza di Morita

::: proposition prop:mrt-brauer (Equivalenza di Brauer e di Morita) {lean="none: the proof rests on the Morita theorem, which is not in Lean yet"}
Due algebre centrali semplici $A$ e $B$ su un campo $k$ sono equivalenti secondo Brauer esattamente quando sono equivalenti secondo Morita su $k$.
:::

::: proof
Se $M_m(A) \cong M_n(B)$ come $k$-algebre, allora $A \sim M_m(A) \cong M_n(B) \sim B$ su $k$ per il @thm:mrt-matrix, i cui funtori sono $k$-lineari. Viceversa, sia $F$ un'equivalenza $k$-lineare. Per il @thm:artw-wedderburn, $A \cong M_r(D)$ e $B \cong M_s(D')$ come $k$-algebre, con $D$ e $D'$ algebre a divisione. L'$A$-modulo semplice $V = D^r$ va in un $B$-modulo semplice $FV$ per il @thm:mrt-keeps, e $FV \cong D'^s$, l'unico a meno di isomorfismo per il @thm:artw-matrix-simple. Poiché $F$ è pieno e fedele ed è $k$-lineare, induce un isomorfismo di $k$-algebre $\operatorname{End}_A(V) \to \operatorname{End}_B(FV)$. Questi sono $D^{\mathrm{op}}$ e $D'^{\mathrm{op}}$ come $k$-algebre per il @thm:artw-matrix-simple, quindi $D \cong D'$ su $k$. Allora $M_s(A) \cong M_{rs}(D) \cong M_{rs}(D') \cong M_r(B)$ come $k$-algebre, e $A$ e $B$ sono equivalenti secondo Brauer per la @def:csa-brauer-equivalence.
:::

La condizione «su $k$» è necessaria. Sia $k = \mathbb{Q}(\sqrt 2)$, $D = (-1, \sqrt 2)_k$ e $D' = (-1, -\sqrt 2)_k$. L'automorfismo $\sqrt 2 \mapsto -\sqrt 2$ di $k$, con $i \mapsto i$ e $j \mapsto j$, è un isomorfismo di anelli $D \to D'$, quindi $D \sim D'$ come anelli. Immergiamo $k$ in $\mathbb{R}$ con $\sqrt 2 > 0$. Allora $D \otimes_k \mathbb{R}$ ha il divisore dello zero $j - 2^{1/4}$, poiché $j^2 = \sqrt 2$, e $D' \otimes_k \mathbb{R} \cong (-1, -1)_{\mathbb{R}} = \mathbb{H}$ dopo $j \mapsto 2^{-1/4}j$. Un isomorfismo di $k$-algebre $D \cong D'$ darebbe $D \otimes_k \mathbb{R} \cong \mathbb{H}$, che non ha divisori dello zero. Quindi $D$ e $D'$ non sono equivalenti secondo Brauer. La @fig:mrt-brauer mostra le classi di Morita delle algebre semplici su $\mathbb{R}$.

::: figure fig:mrt-brauer {fig=a6-mrt-brauer width=0.9}
Le algebre semplici di dimensione finita su $\mathbb{R}$ in tre classi di Morita, le colonne $M_n(\mathbb{R})$, $M_n(\mathbb{C})$ e $M_n(\mathbb{H})$ per $n = 1, 2, 3$. Le colonne di $\mathbb{R}$ e $\mathbb{H}$ sono centrali su $\mathbb{R}$ e costituiscono le due classi di $\operatorname{Br}(\mathbb{R})$.
:::

::: check chk:mrt-basic
1. Qual è l'anello basico di $M_4(\mathbb{H})$?
2. $k \times k$ è un anello basico?
3. $M_2(\mathbb{H})$ e $\mathbb{H}$ sono equivalenti secondo Brauer?
:::
