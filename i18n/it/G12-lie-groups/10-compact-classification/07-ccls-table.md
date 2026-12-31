---
title: I gruppi compatti semplici
source: content/G12-lie-groups/10-compact-classification/07-ccls-table.md
source_hash: "76bc4a1a"
translator: agent
reviewed_by: ""
---

Il sistema di radici di un gruppo semisemplice è un'unione di parti irriducibili. Quindi la classificazione ha due passaggi: elencare le parti semplici e poi dividere i loro prodotti per sottogruppi centrali finiti. Questa sezione presenta l'elenco.

::: definition def:ccls-simple (Gruppo di Lie compatto semplice)
Un **gruppo di Lie compatto semplice** è un gruppo di Lie compatto connesso la cui algebra di Lie non è abeliana e non ha ideali a parte $0$ e se stesso.
:::

::: lean def:ccls-simple
:::

Un tale gruppo può avere sottogruppi normali. Per esempio $SU(n)$ ha il centro $\mathbb{Z}/n$. Ma sono tutti piccoli.

::: proposition prop:ccls-simple (Gruppi semplici e loro radici) {lean="none: the statement uses the roots of a compact Lie group, which this library has not defined yet"}
Per un gruppo di Lie compatto connesso $G \ne \{e\}$ le condizioni seguenti sono equivalenti:

1. $G$ è un gruppo di Lie compatto semplice;
2. $G$ è semisemplice e $\Phi$ è irriducibile;
3. $G$ non è abeliano e ogni sottogruppo normale chiuso $N \ne G$ è finito.

In tal caso ogni $N$ di questo tipo sta in $Z(G)$.
:::

::: proof
*Dalla 2 alla 1.* Se $\Phi$ è irriducibile, allora $\mathfrak{g}_{\mathbb{C}}$ è semplice (@thm:rsys-simple-irreducible). Un ideale $\mathfrak{a}$ di $\mathfrak{g}$ dà luogo all'ideale $\mathfrak{a}_{\mathbb{C}}$, quindi $\mathfrak{a}$ è $0$ oppure $\mathfrak{g}$.

*Dalla 1 alla 3.* L'algebra di Lie di $N$ è un ideale di $\mathfrak{g}$ (@cor:gsub-quotient-group). Se è $\mathfrak{g}$, allora $N$ è aperto e $N = G$. Se è $0$, allora $N$ è discreto e compatto, quindi finito, ed è centrale per la @prop:gliea-components.

*Dalla 3 alla 2.* Il centro di $G$ è finito, quindi $G$ è semisemplice per il @cor:ccls-semisimple. Supponi che $\Phi$ non sia irriducibile. Allora $\mathfrak{g}_{\mathbb{C}}$ è somma di due ideali non nulli, ognuno generato dagli $\alpha^\vee$ e dai $\mathfrak{g}_\alpha$ per una parte di $\Phi$. Poiché $\sigma\mathfrak{g}_\alpha = \mathfrak{g}_{-\alpha}$, sono le completazioni complesse di due ideali $\mathfrak{a}$ e $\mathfrak{b}$ con $\mathfrak{g} = \mathfrak{a} \oplus \mathfrak{b}$. Il gruppo semplicemente connesso con algebra $\mathfrak{a}$ è compatto. La sua immagine in $G$ è un sottogruppo normale chiuso che non è né finito né $G$. Questa è e questa è e questa è una contraddizione.
:::

::: proposition prop:ccls-table (Tabella dei gruppi compatti semplici) {lean="none: the proof needs the classification by root data, which this library has not stated yet"}
Ogni gruppo di Lie compatto semplice è isomorfo a $\widetilde S/\Gamma$, dove $\widetilde S$ è proprio uno dei gruppi della tabella seguente e $\Gamma$ è un sottogruppo di $Z(\widetilde S)$. L'ultima colonna dà il numero di questi quozienti a meno di isomorfismo.

| Tipo | $\widetilde S$ | $\dim$ | $\lvert W\rvert$ | $Z(\widetilde S)$ | Quozienti |
|---|---|---|---|---|---|
| $A_n$, $n \ge 1$ | $SU(n + 1)$ | $n(n + 2)$ | $(n + 1)!$ | $\mathbb{Z}/(n + 1)$ | uno per ogni divisore di $n + 1$ |
| $B_n$, $n \ge 2$ | $\mathrm{Spin}(2n + 1)$ | $n(2n + 1)$ | $2^nn!$ | $\mathbb{Z}/2$ | $2$ |
| $C_n$, $n \ge 3$ | $Sp(n)$ | $n(2n + 1)$ | $2^nn!$ | $\mathbb{Z}/2$ | $2$ |
| $D_n$, $n \ge 5$ dispari | $\mathrm{Spin}(2n)$ | $n(2n - 1)$ | $2^{n-1}n!$ | $\mathbb{Z}/4$ | $3$ |
| $D_n$, $n \ge 4$ pari | $\mathrm{Spin}(2n)$ | $n(2n - 1)$ | $2^{n-1}n!$ | $(\mathbb{Z}/2)^2$ | $3$ per $n = 4$, $4$ per $n \ge 6$ |
| $G_2$ | $G_2$ | $14$ | $12$ | $0$ | $1$ |
| $F_4$ | $F_4$ | $52$ | $1152$ | $0$ | $1$ |
| $E_6$ | $E_6$ | $78$ | $51840$ | $\mathbb{Z}/3$ | $2$ |
| $E_7$ | $E_7$ | $133$ | $2903040$ | $\mathbb{Z}/2$ | $2$ |
| $E_8$ | $E_8$ | $248$ | $696729600$ | $0$ | $1$ |

Per i tipi eccezionali il nome del tipo designa anche il gruppo semplicemente connesso.
:::

::: proof
Per la @prop:ccls-simple e il @thm:ccls-classification i gruppi semplici semplicemente connessi corrispondono ai sistemi di radici irriducibili, e questi sono i tipi del @thm:dynk-root-systems. I gruppi $SU(n + 1)$ e $Sp(n)$ sono semplicemente connessi (@thm:gsub-pi1-classical), e $\mathrm{Spin}(m)$ lo è per definizione. I loro sistemi di radici sono nella @prop:mtor-classical. La dimensione è il rango più $|\Phi|$, e per i tipi eccezionali è nel @thm:dynk-classification. Gli ordini dei gruppi di Weyl sono quelli della @prop:wgrp-classical e della @sec:wgrp-orders. I centri sono nella @prop:ccls-centers.

*Il numero di quozienti.* Due quozienti $\widetilde S/\Gamma$ e $\widetilde S/\Gamma'$ sono isomorfi esattamente quando un automorfismo di $\widetilde S$ manda $\Gamma$ in $\Gamma'$ (@cor:lcor-equivalence). Gli automorfismi interni fissano il centro. Un gruppo ciclico ha un sottogruppo per ogni divisore del suo ordine, e ogni automorfismo lo lascia invariante. Questo risolve tutti i tipi tranne $D_n$ con $n$ pari. Lì il centro ha cinque sottogruppi, e tre di essi hanno ordine $2$. Il centro è $\operatorname{Hom}(P/\mathbb{Z}\Phi, U(1))$ (@thm:ccls-center). Quindi un sottogruppo di ordine $2$ sta in una classe non nulla di $P/\mathbb{Z}\Phi$ su cui è nullo, e un automorfismo le sposta tutte e due nello stesso modo. Le classi non nulle di $P/\mathbb{Z}\Phi$ sono $\mathbf{e}_1$, $\mathbf{s}$ e $\mathbf{s} + \mathbf{e}_1$, come nella dimostrazione della @prop:ccls-centers. Per il @cor:ccls-automorphisms gli automorfismi esterni vengono dalle simmetrie del diagramma di Dynkin.

Per $n \ge 6$ il diagramma ha una sola simmetria non banale, che scambia le due estremità corte. È il cambio di segno dell'ultima coordinata. Fissa la classe di $\mathbf{e}_1$ e scambia le altre due. Quindi ci sono quattro classi di sottogruppi. Per $n = 4$ il diagramma ha tre bracci uguali, con i pesi fondamentali $\mathbf{e}_1$, $\mathbf{s}$ e $\mathbf{s} - \mathbf{e}_4$ alle estremità. Una simmetria di ordine $3$ li permuta, e quindi anche le tre classi non nulle. Così ci sono tre classi di sottogruppi.
:::

Le dimensioni sono nella @fig:ccls-table.

::: figure fig:ccls-table {fig=g12-ccls-table width=1.0}
I tipi semplici di rango al più $8$, per rango e dimensione, con una scala logaritmica per la dimensione. Le quattro famiglie classiche stanno sulle curve $n(n + 2)$, $n(2n + 1)$ e $n(2n - 1)$. I tipi $B_n$ e $C_n$ hanno la stessa dimensione. I cinque tipi eccezionali sono contrassegnati con dei quadrati.
:::

I vincoli su $n$ evitano elementi duplicate. In basso ci sono gli isomorfismi del @thm:lcor-low-rank: $\mathrm{Spin}(3) \cong SU(2) = Sp(1)$, $\mathrm{Spin}(4) \cong SU(2) \times SU(2)$, $\mathrm{Spin}(5) \cong Sp(2)$ e $\mathrm{Spin}(6) \cong SU(4)$. Quindi $B_2 = C_2$ e $D_3 = A_3$, e $SO(4)$ non è semplice.

::: example ex:ccls-so8 (I tre gruppi di $\mathfrak{so}(8)$)
Il centro di $\mathrm{Spin}(8)$ ha cinque sottogruppi, ma ci sono solo tre gruppi: $\mathrm{Spin}(8)$, $SO(8)$ e $PSO(8) = SO(8)/\{\pm I\}$. I quozienti di $\mathrm{Spin}(8)$ rispetto ai tre sottogruppi di ordine $2$ sono tutti isomorfi a $SO(8)$. Per $\mathfrak{so}(12)$ questo non vale. Lì il quoziente per un sottogruppo di ordine $2$ che sta in $\mathbf{s}$ dà un quarto gruppo. È detto gruppo semi-spinoriale e non è isomorfo a $SO(12)$.
:::

Un gruppo compatto connesso qualsiasi è ora un quoziente di un prodotto.

::: corollary cor:ccls-product (Tutti i gruppi compatti connessi) {lean="none: the proof needs the classification by root data, which this library has not stated yet"}
Ogni gruppo di Lie compatto connesso è isomorfo a $(A \times S_1 \times \dots \times S_m)/\Gamma$ con un toro $A$, gruppi $S_j$ della tabella e un sottogruppo centrale finito $\Gamma$.
:::

::: proof
Siano $\Phi_1, \dots, \Phi_m$ le parti irriducibili di $\Phi$, e sia $S_j$ il gruppo semplicemente connesso con sistema di radici $\Phi_j$. Il prodotto degli $S_j$ è semplicemente connesso con sistema di radici $\Phi$. Quindi è isomorfo al gruppo $\widetilde S$ del @thm:ccls-structure per il @cor:ccls-isomorphic, perché il dato di un gruppo semplicemente connesso è determinato da $\Phi$.
:::

::: check chk:ccls-table
1. Quanti gruppi compatti semplici hanno algebra di Lie $\mathfrak{su}(12)$?
2. Quali tipi hanno dimensione $78$? Confronta il loro numero di quozienti.
3. $SO(4)$ è un gruppo di Lie compatto semplice? E $SO(3)$?
4. Perché la tabella non ha una riga per $B_1$ e per $D_2$?
:::
