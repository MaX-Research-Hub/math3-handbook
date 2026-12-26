---
title: Nuclei e sottogruppi normali
source: content/A8-representations-of-finite-groups/04-character-tables/03-ctab-kernels.md
source_hash: "52eb4f73"
translator: agent
reviewed_by: ""
---

## Il nucleo di un carattere

Una rappresentazione $\rho$ ha un nucleo $\ker\rho$, un sottogruppo normale di $G$. Il carattere trova questo nucleo senza le matrici.

::: definition def:ctab-kernel (Nucleo di un carattere)
Il **nucleo di un carattere** $\chi$ di $G$ è $\ker\chi = \{g \in G : \chi(g) = \chi(1)\}$. Un carattere è fedele se il suo nucleo è $\{1\}$.
:::

::: lean def:ctab-kernel
:::

::: proposition prop:ctab-kernel (Il nucleo si legge dalla riga)
Sia $\chi$ il carattere di una rappresentazione $\rho$.

1. $\ker\chi = \ker\rho$. In particolare $\ker\chi$ è un sottogruppo normale, ed è unione di classi.
2. Se $\chi = \sum_i a_i\chi_i$ con caratteri irriducibili $\chi_i$ e interi $a_i > 0$, allora $\ker\chi = \bigcap_i \ker\chi_i$.
:::

::: proof
1. Se $\rho(g) = I$, allora $\chi(g) = \operatorname{tr} I = \chi(1)$. Viceversa, supponiamo $\chi(g) = \chi(1)$. Allora $|\chi(g)| = \chi(1)$, quindi per il punto 4 della @prop:chor-basic si ha $\rho(g) = cI$ per uno scalare $c$. Prendendo le tracce si ha $c\chi(1) = \chi(1)$, quindi $c = 1$ e $\rho(g) = I$. Questa parte è anche l'@exr:chor-kernel.
2. Per il teorema di Maschke, $\rho$ è equivalente a una somma diretta di $a_i$ copie di una rappresentazione $\rho_i$ con carattere $\chi_i$, per ogni $i$. Una matrice a blocchi diagonali è $I$ esattamente quando ogni blocco è $I$. Quindi $\ker\rho = \bigcap_i \ker\rho_i$, e il punto 1 trasforma ciò nella tesi.
:::

::: lean prop:ctab-kernel
:::

La riga di $\chi$ nella tabella mostra le classi in cui $\chi$ assume il valore $\chi(1)$. La loro unione è $\ker\chi$, e la somma delle loro dimensioni è $|\ker\chi|$. Per $S_4$, la riga $\chi_2 = 2, 0, 2, -1, 0$ assume il valore $2$ nelle classi di $1$ e di $(1\ 2)(3\ 4)$. Quindi $\ker\chi_2$ ha $1 + 3 = 4$ elementi. È il gruppo di Klein $V_4$.

## Caratteri sollevati

Sia $N$ un sottogruppo normale di $G$, e sia $\pi: G \to G/N$ l'applicazione quoziente. Una rappresentazione $\sigma$ di $G/N$ dà la rappresentazione $\sigma \circ \pi$ di $G$.

::: definition def:ctab-lift (Sollevamento di un carattere)
Il **sollevamento di un carattere** $\psi$ di $G/N$ a $G$ è il carattere $\tilde{\chi} = \psi \circ \pi$, con $\tilde{\chi}(g) = \psi(gN)$.
:::

::: lean def:ctab-lift
:::

::: proposition prop:ctab-lift (Il sollevamento è una biiezione) {lean="none: the proof needs that a representation of G/N is irreducible exactly when its lift to G is, which is left to a later pass"}
L'applicazione $\psi \mapsto \psi \circ \pi$ è una biiezione da $\operatorname{Irr}(G/N)$ all'insieme dei $\chi \in \operatorname{Irr}(G)$ con $N \subseteq \ker\chi$. Conserva i gradi.
:::

::: proof
Per le funzioni di classe $\psi, \psi'$ di $G/N$, ogni classe laterale di $N$ ha $|N|$ elementi, quindi
$$ \langle \psi \circ \pi, \psi' \circ \pi \rangle_G = \frac{1}{|G|}\sum_{g \in G}\psi(gN)\overline{\psi'(gN)} = \frac{|N|}{|G|}\sum_{gN \in G/N}\psi(gN)\overline{\psi'(gN)} = \langle \psi, \psi' \rangle_{G/N} . $$
Quindi i sollevamenti dei caratteri irriducibili di $G/N$ sono ortonormali. Sono irriducibili per il @thm:chor-irreducibility, e distinti. Un sollevamento assume il valore $\psi(N) = \psi(1)$ su $N$, quindi il suo nucleo contiene $N$. Viceversa, sia $\chi \in \operatorname{Irr}(G)$ con la rappresentazione $\rho$, con $N \subseteq \ker\chi = \ker\rho$. Allora $\sigma(gN) = \rho(g)$ è ben definita, ed è una rappresentazione di $G/N$ con $\sigma \circ \pi = \rho$. Il suo carattere $\psi$ si solleva a $\chi$, e $\langle \psi, \psi \rangle = \langle \chi, \chi \rangle = 1$, quindi $\psi$ è irriducibile.
:::

Quindi la tabella di $G/N$ è contenuta nella tabella di $G$. Le sue righe sono le righe i cui nuclei contengono $N$. Due classi di $G$ stanno nella stessa classe di $G/N$ esattamente quando queste righe coincidono su di esse, perché classi diverse di $G/N$ hanno colonne diverse (Sezione 4.2). L'@exr:rgal-lift-s4 ha sollevato il piano di $S_3$ a $S_4$, e quel sollevamento è $\chi_2$.

## Sottogruppi normali dalla tabella

::: theorem thm:ctab-normal-subgroups (Sottogruppi normali dalla tabella) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
I sottogruppi normali di $G$ sono esattamente le intersezioni $\bigcap_{\chi \in S}\ker\chi$ per i sottoinsiemi $S \subseteq \operatorname{Irr}(G)$, con l'intersezione vuota uguale a $G$.
:::

::: proof
Ogni $\ker\chi$ è normale, e un'intersezione di sottogruppi normali è normale. Viceversa, sia $N$ normale. La rappresentazione regolare di $G/N$ è fedele, poiché $gN$ sposta il vettore della base che corrisponde a $N$ a meno che $gN = N$. Il suo sollevamento a $G$ ha nucleo $N$. Per il teorema di Maschke il suo carattere è una somma di caratteri irriducibili di $G$ con coefficienti positivi. Per la @prop:ctab-kernel, $N$ è l'intersezione dei loro nuclei.
:::

La tabella dà ogni nucleo come unione di classi, e quindi dà ogni sottogruppo normale e il suo ordine. Dà anche quali sottogruppi normali contengono quali. La @fig:ctab-kernels lo fa per $S_4$.

::: figure fig:ctab-kernels {fig=a8-ctab-kernels width=0.95}
I sottogruppi normali di $S_4$ dalla tabella. Ogni carattere punta al suo nucleo: $1$ a $S_4$, $\operatorname{sgn}$ ad $A_4$, $\chi_2$ a $V_4$, e i fedeli $\chi_3$ e $\chi_3'$ a $1$. Le intersezioni non danno nulla di nuovo, quindi $1 \subset V_4 \subset A_4 \subset S_4$ sono tutti i sottogruppi normali, con gli ordini $1, 4, 12, 24$.
:::

::: corollary cor:ctab-simple (Semplicità dalla tabella) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
Un gruppo $G \ne 1$ è semplice esattamente quando ogni carattere irriducibile diverso da $1$ è fedele, cioè quando $\chi(g) \ne \chi(1)$ per ogni $\chi \ne 1$ e ogni $g \ne 1$.
:::

::: proof
Se ogni $\chi \ne 1$ è fedele, allora ogni intersezione di nuclei è $1$ o $G$, e il @thm:ctab-normal-subgroups lascia solo questi due sottogruppi normali. Se un certo $\chi \ne 1$ ha $\ker\chi \ne 1$, allora $\ker\chi$ è un sottogruppo normale diverso da $1$. Non è $G$, poiché $\chi \ne 1$ e $\langle \chi, 1 \rangle = 0$.
:::

## Centro e sottogruppo derivato

Due altri sottogruppi si leggono dalla tabella. Il primo usa le colonne.

::: proposition prop:ctab-centre (Il centro dalla tabella) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
Un elemento $g$ appartiene a $Z(G)$ esattamente quando $|\chi(g)| = \chi(1)$ per ogni $\chi \in \operatorname{Irr}(G)$.
:::

::: proof
Per il punto 4 della @prop:chor-basic, $|\chi(g)|^2 \le \chi(1)^2$ per ogni $\chi$. Sommiamo su $\chi$ e usiamo il @thm:ctab-column-orthogonality per entrambi i membri:
$$ |C_G(g)| = \sum_\chi |\chi(g)|^2 \le \sum_\chi \chi(1)^2 = |G| . $$
L'uguaglianza vale esattamente quando $|\chi(g)| = \chi(1)$ per ogni $\chi$. Vale anche esattamente quando $C_G(g) = G$, cioè quando $g \in Z(G)$.
:::

Il centro è anche l'unione delle classi di dimensione $1$, e le dimensioni delle classi si ricavano dalle colonne. La proposizione dice di più: se $g$ è centrale, allora $\rho(g)$ è uno scalare per ogni $\rho$ irriducibile, il che è il @cor:rgal-center-scalar.

::: proposition prop:ctab-derived (Il sottogruppo derivato dalla tabella) {lean="none: the proof needs that the kernels of the irreducible characters meet in the trivial subgroup, which rests on the decomposition of the regular representation and is left to a later pass"}
Il sottogruppo derivato è $G' = \bigcap_{\chi(1) = 1}\ker\chi$, l'intersezione sui caratteri lineari. L'indice $|G : G'|$ è il numero dei caratteri lineari.
:::

::: proof
Per la @prop:rgal-linear-abelianization, ogni carattere lineare ha $G'$ nel suo nucleo, e il sollevamento è una biiezione dai caratteri lineari di $G/G'$ a quelli di $G$. Il gruppo $G/G'$ è abeliano, quindi tutti i suoi caratteri irriducibili sono lineari per il @thm:rgal-abelian-degree-one, e ce ne sono $|G/G'|$ per il @cor:chor-sum-squares. Questo dimostra la conta. Per il @thm:ctab-normal-subgroups applicato al gruppo $G/G'$ e al suo sottogruppo normale $1$, i nuclei dei caratteri $\psi$ di $G/G'$ hanno intersezione $1$. Se $\chi = \psi \circ \pi$, allora $\ker\chi = \pi^{-1}(\ker\psi)$. Quindi i nuclei dei caratteri lineari di $G$ hanno intersezione $\pi^{-1}(1) = G'$.
:::

Per $S_4$ i caratteri lineari sono $1$ e $\operatorname{sgn}$, quindi $S_4' = A_4$ e $|S_4 : S_4'| = 2$. La riga $\chi_3$ ha $|\chi_3(g)| = 3$ solo per $g = 1$, quindi $Z(S_4) = 1$.

::: check chk:ctab-kernels
1. Leggi dalla tabella il nucleo di $\operatorname{sgn} \cdot \chi_2$ in $S_4$.
2. Quali righe della tabella di $S_4$ sono sollevamenti da $S_4/V_4 \cong S_3$?
3. Dimostra che un gruppo con un carattere irriducibile fedele ha centro ciclico.
:::
