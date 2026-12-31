---
title: Sottogruppi di Lie
source: content/G12-lie-groups/03-closed-subgroups/03-gsub-lie-subgroups.md
source_hash: "1a7feb14"
translator: agent
reviewed_by: ""
---

La retta densa $L_{\sqrt 2}$ non è chiusa, ma è lungi dall'essere un sottoinsieme patologico. È l'immagine del gruppo di Lie $\mathbb{R}$ con un omomorfismo iniettivo. Sottogruppi di questo tipo capitano spesso, perché ogni sottoalgebra ne deriva (Capitolo 4). Hanno bisogno di un nome loro.

::: definition def:gsub-lie-subgroup (Sottogruppo di Lie) {lean="none: the definition uses immersed submanifolds, which Mathlib does not have"}
Un **sottogruppo di Lie** di un gruppo di Lie $G$ è un sottogruppo $H$ dotato di una topologia e di una struttura liscia che rendono $H$ un gruppo di Lie e l'inclusione $H \to G$ un'[[immersion|immersione]].
:::

La topologia di $H$ non deve essere quella sottospazio. Può avere più insiemi aperti. Su $L_{\sqrt 2}$ prendiamo la topologia di $\mathbb{R}$. I ritorni della retta che convergono a $(0, 0)$ in $T^2$ allora non convergono in $L_{\sqrt 2}$. Nelle parole di G4, $H$ è una [[immersed-submanifold|sottovarietà immersa]]. Un sottogruppo chiuso è un sottogruppo di Lie per il @thm:gsub-closed-subgroup.

Se $F \colon K \to G$ è un omomorfismo iniettivo di gruppi di Lie, allora $F$ è un'immersione (la @prop:gliea-constant-rank). Quindi $F(K)$ è un sottogruppo di Lie, con la struttura liscia di $K$.

::: proposition prop:gsub-embedded-closed (Immersa significa chiusa) {lean="none: the statement uses Lie subgroups, which this library has not defined yet"}
Sia $H$ un sottogruppo di Lie di $G$, dove la topologia di $H$ ha una base numerabile. Allora $H$ è una sottovarietà regolare di $G$ se e solo se $H$ è un sottoinsieme chiuso di $G$.
:::

::: proof
Sia $H$ chiuso. Per il @thm:gsub-closed-subgroup esiste un gruppo di Lie $H'$ con gli stessi elementi che è una sottovarietà regolare. L'inclusione $H \to G$ è liscia a valori in $H'$, quindi l'identità $H \to H'$ è liscia (il @thm:sie-immersed-smooth). È un omomorfismo biiettivo di gruppi di Lie, e $H$ ha una base numerabile. Quindi è un diffeomorfismo per il @cor:gliea-bijective.

Sia $H$ regolare. In una carta a fette in $e$ vediamo un insieme aperto $U \ni e$ di $G$ tale che $H \cap U$ è chiuso in $U$. Sia $x$ nella chiusura $\bar H$. L'insieme $xU^{-1}$ è un intorno di $x$, quindi contiene qualche $h \in H$. Scrivi $h = xu^{-1}$ con $u \in U$. Allora $u = h^{-1}x$ sta in $\bar H$, perché $\bar H$ è un sottogruppo. Quindi $u$ è un punto di $U$ e limite di una successione di $H$. Da un certo indice in poi la successione sta in $U$, poiché $U$ è aperto. Essendo $H \cap U$ chiuso in $U$, si ha $u \in H$, e $x = hu \in H$.
:::

La dimostrazione mostra di più. Un sottogruppo che è chiuso in un proprio punto è chiuso dappertutto, perché le traslazioni portano la situazione in $e$ a ogni punto.

::: pitfall pit:gsub-countable
Senza la base numerabile questo è falso. Il gruppo $\mathbb{R}$ con la topologia discreta è una varietà di dimensione $0$ se non chiediamo una base numerabile. La sua inclusione nell'usuale $\mathbb{R}$ è un'immersione iniettiva con immagine chiusa. Ma non è un embedding. In questo libro ogni varietà ha una base numerabile. Indichiamo l'ipotesi dove una dimostrazione la usa.
:::

::: check chk:gsub-lie-subgroups
1. Quali insiemi aperti del gruppo di Lie $L_{\sqrt 2}$ non sono della forma $L_{\sqrt 2} \cap U$ con $U$ aperto in $T^2$? Dagliene uno.
2. È $\mathbb{Q}$, con la topologia discreta, un sottogruppo di Lie di $\mathbb{R}$? Qual è la sua algebra di Lie?
3. Sia $F \colon K \to G$ un omomorfismo iniettivo di gruppi di Lie con $K$ compatto. Dimostra che $F(K)$ è una sottovarietà regolare.
:::
