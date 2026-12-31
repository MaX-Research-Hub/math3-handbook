---
title: I gruppi fondamentali dei gruppi classici compatti
source: content/G12-lie-groups/03-closed-subgroups/07-gsub-pi1.md
source_hash: "a5c330dc"
translator: agent
reviewed_by: ""
---

Le sfere sono quozienti di $SU(n)$, $Sp(n)$ e $SO(n)$. La successione esatta trasporta quello che sappiamo sulle sfere ai gruppi, via via di dimensione in dimensione.

::: lemma lem:gsub-sphere-maps (Applicazioni della sfera 2 in sfere) {lean="none: the proof needs smooth approximation of continuous maps, which Mathlib does not have"}
Sia $m \ge 3$. Ogni applicazione continua $S^2 \to S^m$ è omotopica a un'applicazione costante.
:::

::: proof
L'applicazione è omotopica a un'applicazione liscia $f$ (@prop:pou-approximation, che G4 enuncia senza dimostrazione). Poiché $2 < m$, l'immagine $f(S^2)$ ha misura nulla in $S^m$, per il caso semplice @prop:pou-mini-sard del [[sard-theorem|teorema di Sard]]. Quindi esiste un punto $q \in S^m$ che non appartiene all'immagine. Lo spazio $S^m \setminus \{q\}$ è omeomorfo a $\mathbb{R}^m$ per proiezione stereografica. In $\mathbb{R}^m$ ogni applicazione è omotopica a un'applicazione costante, con $(x, s) \mapsto (1 - s)f(x)$.
:::

::: theorem thm:gsub-pi1-classical (Gruppi fondamentali dei gruppi classici compatti) {lean="none: the proof needs the long exact sequence of a fibration, which Mathlib does not have"}
1. $SU(n)$ e $Sp(n)$ sono [[simply-connected-space|semplicemente connessi]] per $n \ge 1$.
2. $\pi_1(U(n)) \cong \mathbb{Z}$ per $n \ge 1$, e $\det \colon U(n) \to U(1)$ induce un isomorfismo tra i gruppi fondamentali.
3. $\pi_1(SO(2)) \cong \mathbb{Z}$. Per $n \ge 3$, $\pi_1(SO(n)) \cong \mathbb{Z}/2$, e il giro completo in un piano coordinato è un laccio la cui classe non è banale.
:::

::: proof
Tutti questi gruppi sono connessi (@prop:gliea-connected).

1\. Procediamo per induzione su $n$. $SU(1)$ è un punto, e $Sp(1) = SU(2)$ è la sfera $S^3$, che è semplicemente connessa (@prop:fgrp-sphere). Sia $n \ge 2$. Nella successione $SU(n)/SU(n - 1) \cong S^{2n-1}$,
$$ \pi_1(SU(n - 1)) \to \pi_1(SU(n)) \to \pi_1(S^{2n-1}) , $$
il primo gruppo è banale per induzione. L'ultimo è banale perché $2n - 1 \ge 3$. Per l'esattezza il gruppo centrale è banale. Per $Sp(n)/Sp(n - 1) \cong S^{4n-1}$ l'argomento è lo stesso.

2\. Per l'@exr:gliea-un-quotient l'applicazione $B \mapsto (B D(\det B)^{-1}, \det B)$ con $D(z) = \operatorname{diag}(z, 1, \dots, 1)$ è un diffeomorfismo $U(n) \to SU(n) \times U(1)$. Per la @prop:fgrp-product e la parte 1, la seconda componente $\det$ induce un isomorfismo su $\pi_1(U(1)) \cong \mathbb{Z}$ (@thm:fgrp-circle).

3\. $SO(2)$ è una circonferenza. Per $SO(3)$ l'enunciato è @prop:covr-so3. Sia $n \ge 4$ e $SO(n)/SO(n - 1) \cong S^{n-1}$, con $n - 1 \ge 3$. Poiché $\pi_1(S^{n-1})$ è banale, $i_* \colon \pi_1(SO(n - 1)) \to \pi_1(SO(n))$ è suriettiva. Per il @lem:gsub-sphere-maps e il @thm:gsub-exact-sequence è iniettiva. Quindi $i_*$ è un isomorfismo per ogni $n \ge 4$. Manda il giro completo in un piano coordinato di $\mathbb{R}^{n-1}$ nel giro completo nello stesso piano di $\mathbb{R}^n$. Per un piano diverso di $\mathbb{R}^n$, si coniuga con un cammino in $SO(n)$ da $I$ a una matrice che manda un piano orientato nell'altro. Questa è un'omotopia di lacci in $I$.
:::

La @fig:gsub-chain mostra i passaggi per $SO(n)$. Il primo passaggio è diverso, per l'@ex:gsub-sequence-so3.

::: figure fig:gsub-chain {fig=g12-gsub-chain width=1.0}
La catena $SO(3) \subset SO(4) \subset SO(5)$. Ogni gruppo agisce su una sfera, e il gruppo che lo precede è lo stabilizzatore di un punto. Le sfere $S^3$ e $S^4$ sono semplicemente connesse, e le applicazioni di $S^2$ in esse sono omotopiche ad applicazioni costanti. Quindi gli inclusioni non cambiano $\pi_1$. Il primo passaggio $SO(2) \subset SO(3)$ coinvolge la sfera $S^2$, e lì $\mathbb{Z}$ diventa $\mathbb{Z}/2$.
:::

Il Capitolo 4 costruisce il gruppo semplicemente connesso sopra $SO(n)$ come rivestimento a due fogli.

::: check chk:gsub-pi1
1. Quale passaggio della dimostrazione della parte 3 non funziona per $n = 3$?
2. Calcola $\pi_1(U(2) \times SO(5))$.
3. Dimostra che $V_2(\mathbb{C}^3)$ è semplicemente connesso.
:::
