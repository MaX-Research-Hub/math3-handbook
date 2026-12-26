---
title: Gruppi nilpotenti finiti
source: content/A3-groups/10-solvable-nilpotent/05-solv-finite-nilpotent.md
source_hash: "695b1611"
translator: agent
reviewed_by: ""
---

Prendiamo $G = Q_8 \times (\mathbb{Z}/3)^2$, di ordine $72 = 8 \cdot 9$. I suoi elementi che hanno come ordine una potenza di 2 sono le otto coppie $(q, 0)$, e quelli che hanno come ordine una potenza di 3 sono le nove coppie $(1, v)$. Quindi ogni sottogruppo di Sylow è unico, e perciò normale, e ogni elemento è il prodotto di un elemento di ciascuno, come mostra la griglia della @fig:solv-sylow-product. Entrambi i fattori sono nilpotenti, e così pure $G$. Questa sezione dimostra che i gruppi nilpotenti finiti sono esattamente i gruppi costruiti in questo modo.

::: figure fig:solv-sylow-product {fig=a3-solv-sylow-product width=0.85}
I 72 elementi di $Q_8 \times (\mathbb{Z}/3)^2$ in una griglia di 8 righe e 9 colonne. La colonna evidenziata è il 2-sottogruppo di Sylow $P_2 = Q_8 \times \{0\}$ e la riga evidenziata è il 3-sottogruppo di Sylow $P_3$. Ogni elemento è il prodotto dell'elemento evidenziato della sua riga per l'elemento evidenziato della sua colonna.
:::

## I normalizzatori crescono

In un gruppo abeliano ogni sottogruppo è normale, quindi il suo normalizzatore è tutto il gruppo. I gruppi nilpotenti conservano una forma debole di questa proprietà.

::: proposition prop:solv-normalizers-grow (I normalizzatori crescono)
Sia $G$ un gruppo nilpotente e sia $H$ un sottogruppo di $G$ con $H \neq G$. Allora $H \subsetneq N_G(H)$.
:::

::: proof
Sia $Z_0 \subseteq Z_1 \subseteq \dots \subseteq Z_c = G$ la serie centrale superiore. Poiché $Z_0 = \{e\} \subseteq H$ e $Z_c = G \not\subseteq H$, esiste un massimo $i < c$ tale che $Z_i \subseteq H$. Scegliamo $x \in Z_{i+1}$ con $x \notin H$. Per ogni $h \in H$ si ha $[x, h] \in Z_i \subseteq H$, e quindi $x h x^{-1} = [x, h] \, h \in H$. Quindi $x$ normalizza $H$ (@def:act-centralizer), e $x \in N_G(H)$ ma $x \notin H$.
:::

## I sottogruppi di Sylow di un gruppo nilpotente

::: theorem thm:solv-finite-nilpotent (Gruppi nilpotenti finiti)
Sia $G$ un gruppo finito e siano $p_1, \dots, p_k$ i primi distinti che dividono $|G|$. Sono equivalenti:

1. $G$ è nilpotente.
2. Ogni sottogruppo $H \neq G$ soddisfa $H \subsetneq N_G(H)$.
3. Ogni sottogruppo di Sylow di $G$ è normale.
4. $G$ è isomorfo a $P_1 \times \dots \times P_k$, dove $P_j$ è un $p_j$-sottogruppo di Sylow di $G$.
:::

::: proof
*1 implica 2.* È la @prop:solv-normalizers-grow.

*2 implica 3.* Sia $P$ un sottogruppo di Sylow e $N = N_G(P)$. Per la @prop:syl-normalizer-self, $N_G(N) = N$. Per la condizione 2, $N$ non può essere un sottogruppo proprio, quindi $N = G$ e $P$ è normale in $G$.

*3 implica 4.* Ogni $P_j$ è normale, quindi è l'unico $p_j$-sottogruppo di Sylow (@cor:syl-normal-iff-unique). Poniamo $M_j = P_1 P_2 \cdots P_j$. Dimostriamo per induzione su $j$ che $M_j$ è un sottogruppo normale di ordine $|P_1| \cdots |P_j|$ e che $M_j \cong P_1 \times \dots \times P_j$. Per $j = 1$ è evidente. Sia $j > 1$. L'ordine di $M_{j-1}$ è primo rispetto a $p_j$, quindi per il teorema di Lagrange $M_{j-1} \cap P_j = \{e\}$. Entrambi sono normali, quindi $M_j = M_{j-1} P_j$ è il prodotto diretto interno di $M_{j-1}$ e $P_j$ (@def:sdp-internal-direct), e il @thm:sdp-internal-direct dà $M_j \cong M_{j-1} \times P_j$. È normale come prodotto di sottogruppi normali. Per $j = k$ l'ordine di $M_k$ è $|G|$, quindi $M_k = G$.

*4 implica 1.* Ciascun $P_j$ è nilpotente per la @prop:solv-p-group-nilpotent. Resta da dimostrare che un prodotto diretto $H \times K$ di gruppi nilpotenti è nilpotente. I commutatori in $H \times K$ si calcolano in ogni coordinata: $[(h, k), (h', k')] = ([h, h'], [k, k'])$. Per induzione su $i$ si ottiene $\gamma_i(H \times K) \subseteq \gamma_i(H) \times \gamma_i(K)$. Se $\gamma_{c+1}(H)$ e $\gamma_{c+1}(K)$ sono banali, allora anche $\gamma_{c+1}(H \times K)$ lo è.
:::

::: corollary cor:solv-coprime-commute (Elementi di ordini primi tra loro)
In un gruppo nilpotente finito, due elementi di ordini primi tra loro commutano.
:::

::: proof
Scriviamo $G = P_1 \times \dots \times P_k$ come nel @thm:solv-finite-nilpotent. Sia $x$ di ordine $m$. La coordinata di $x$ in $P_j$ ha un ordine che divide $m$ ed è una potenza di $p_j$, quindi è $e$ a meno che $p_j$ non divida $m$. Se $y$ ha ordine primo rispetto a $m$, le coordinate in cui $x$ e $y$ sono diverse da $e$ appartengono a fattori diversi. Elementi di fattori diversi commutano, quindi $xy = yx$.
:::

Il teorema fornisce un test rapido. In $S_3$ ci sono tre 2-sottogruppi di Sylow, quindi $S_3$ non è nilpotente. In $D_6$, di ordine 12, i sottogruppi $\{e, r^3, r^j s, r^{j+3} s\}$ per $j = 0, 1, 2$ sono tre 2-sottogruppi di Sylow distinti, quindi $D_6$ non è nilpotente, come abbiamo trovato nell'@ex:solv-dihedral. In $A_4$ l'elemento $(1\ 2)(3\ 4)$ di ordine 2 e l'elemento $(1\ 2\ 3)$ di ordine 3 non commutano, quindi nemmeno $A_4$ è nilpotente. Le quattro classi di gruppi incontrate in questo capitolo sono annidate, come mostra la @fig:solv-nested-classes.

::: figure fig:solv-nested-classes {fig=a3-solv-nested-classes width=0.85}
Quattro classi di gruppi finiti, ciascuna contenuta nella successiva: abeliani, nilpotenti, risolubili, tutti i gruppi finiti. Il gruppo $\mathbb{Z}/6$ è abeliano, $Q_8$ è nilpotente e non abeliano, $S_3$ è risolubile e non nilpotente, e $A_5$ non è risolubile.
:::

::: check chk:solv-finite-nilpotent
1. $\mathbb{Z}/4 \times S_3$ è nilpotente? Usa i sottogruppi di Sylow.
2. Un gruppo nilpotente finito ha ordine 45. Dimostra che è abeliano.
3. Trova due elementi di ordini primi tra loro in $S_4$ che non commutano.
:::
