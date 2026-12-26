---
title: I caratteri irriducibili
source: content/A8-representations-of-finite-groups/08-symmetric-group/04-symr-characters.md
source_hash: "e60a30dc"
translator: agent
reviewed_by: ""
---

Scriviamo $\varepsilon = \operatorname{sgn}$ per il carattere segno di $S_n$. Per una partizione $\mu$, la formula del prodotto, la @prop:indr-push-pull, con $\psi = 1$ e $\varphi = \varepsilon$ dà
$$ \varepsilon\xi^\mu = \varepsilon \cdot \operatorname{Ind}_{S_\mu}^{S_n} 1 = \operatorname{Ind}_{S_\mu}^{S_n}(\operatorname{Res}_{S_\mu}\varepsilon) . $$
Quindi $\varepsilon\xi^\mu$ è indotto dal carattere segno di $S_\mu$. Questa sezione confronta $\xi^\lambda$ con $\varepsilon\xi^{\mu'}$ mediante la formula di Mackey, e la risposta dà un nome a ogni carattere irriducibile di $S_n$.

## Classi laterali doppie dei sottogruppi di Young

Sia $\lambda$ con blocchi $R_1, \dots, R_k$ e sia $\nu$ con blocchi $B_1, \dots, B_l$, come nella @sec:symr-young-modules. Per $s \in S_n$, sia $A(s)$ la matrice $k \times l$ con elementi
$$ A(s)_{ij} = |s(R_i) \cap B_j| . $$
La riga $i$ di $A(s)$ ha somma $|s(R_i)| = \lambda_i$, e la colonna $j$ ha somma $|B_j| = \nu_j$.

::: lemma lem:symr-double-cosets (Classi laterali doppie dei sottogruppi di Young) {lean="none: the statement is a combinatorial fact about partitions and fillings, whose proof is long and left to a later pass"}
Siano $\lambda$ e $\nu$ partizioni di $n$.

1. La corrispondenza $S_\nu s S_\lambda \mapsto A(s)$ è una biiezione da $S_\nu \backslash S_n / S_\lambda$ all'insieme delle matrici di interi non negativi con somme di riga $\lambda_1, \dots, \lambda_k$ e somme di colonna $\nu_1, \dots, \nu_l$.
2. Il gruppo $S_\nu \cap sS_\lambda s^{-1}$ è formato dalle permutazioni che mandano ogni insieme $s(R_i) \cap B_j$ in sé stesso. Il suo ordine è $\prod_{i, j} A(s)_{ij}!$.
:::

::: proof
1. Sia $x \in S_\nu$ e $h \in S_\lambda$. Allora $(xsh)(R_i) = x(s(R_i))$, e $x$ manda $B_j$ in sé stesso, quindi $|xs(R_i) \cap B_j| = |s(R_i) \cap B_j|$. Così la corrispondenza è ben definita. Sia $A(s) = A(t)$. Per ogni $j$, gli insiemi $s(R_i) \cap B_j$ e gli insiemi $t(R_i) \cap B_j$, per $i = 1, \dots, k$, dividono $B_j$ in pezzi delle stesse dimensioni. Esiste quindi $x \in S_\nu$ che manda $s(R_i) \cap B_j$ in $t(R_i) \cap B_j$ per tutti gli $i$ e $j$. Allora $xs(R_i) = t(R_i)$ per ogni $i$, quindi $h = t^{-1}xs$ appartiene a $S_\lambda$, e $t = xsh^{-1}$ appartiene a $S_\nu sS_\lambda$. Così la corrispondenza è iniettiva. Per una matrice $A$ con le somme date, dividiamo ogni $B_j$ in pezzi $P_{ij}$ con $|P_{ij}| = A_{ij}$, e poniamo $Q_i = \bigcup_j P_{ij}$. Allora $|Q_i| = \lambda_i$, quindi esiste $s$ con $s(R_i) = Q_i$, e $A(s) = A$.
2. Il gruppo $sS_\lambda s^{-1}$ è lo stabilizzatore di tutti gli insiemi $s(R_i)$. Una permutazione fissa tutti gli $s(R_i)$ e tutti i $B_j$ come insiemi esattamente quando fissa tutte le loro intersezioni come insiemi. Le permutazioni di ogni intersezione possono essere scelte liberamente, il che dà l'ordine.
:::

## La componente comune

::: theorem thm:symr-unique-common (Un'unica componente comune) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
Siano $\lambda$ e $\mu$ partizioni di $n$.

1. $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle$ è il numero di matrici a elementi $0$ e $1$, con somme di riga $\lambda_1, \lambda_2, \dots$ e somme di colonna $\mu'_1, \mu'_2, \dots$.
2. Se $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle \ne 0$, allora $\mu \trianglerighteq \lambda$.
3. $\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = 1$. Quindi $\xi^\lambda$ e $\varepsilon\xi^{\lambda'}$ hanno esattamente una componente irriducibile in comune, ed essa compare una volta in ciascuno.
:::

::: proof
1. Poniamo $H = S_\lambda$ e $K = S_{\mu'}$, e sia $S$ un insieme di rappresentanti di $K \backslash S_n / H$. Per il @cor:mck-intertwining con $\psi = 1$ e $\varphi = \operatorname{Res}_K\varepsilon$,
$$ \langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle = \sum_{s \in S}\langle 1, \varepsilon \rangle_{K_s}, \qquad K_s = K \cap sHs^{-1} . $$
Per il @lem:symr-double-cosets con $\nu = \mu'$, $K_s$ permuta ogni insieme $s(R_i) \cap B_j$ in tutti i modi. Se uno di questi insiemi ha due elementi, $K_s$ contiene una trasposizione, quindi $\varepsilon$ non è banale su $K_s$, e $\langle 1, \varepsilon \rangle_{K_s} = 0$ per il @thm:chor-orthogonality. Altrimenti $K_s = 1$ e il termine vale $1$. Così la somma conta le classi laterali doppie con $A(s)$ matrice di $0$ e $1$. Per il punto 1 del lemma, questo è il numero delle matrici dell'enunciato.
2. Per il punto 1 esiste una matrice $A$ di $0$ e $1$ con queste somme di riga e di colonna. Prendiamo $s$ con $A(s) = A$. Sia $t$ il riempimento di $\lambda$ con i numeri di $s(R_i)$ nella riga $i$. La colonna $j$ di $\mu$ ha $\mu'_j = |B_j|$ caselle, quindi esiste un riempimento $u$ di $\mu$ con i numeri di $B_j$ nella colonna $j$. Poiché $A$ ha elementi $0$ e $1$, due numeri in una riga di $t$ non stanno mai nella stessa colonna di $u$. Per il @lem:symr-row-column, $\mu \trianglerighteq \lambda$.
3. Sia $\mu = \lambda$. Il diagramma fornisce una matrice di questo tipo: $A_{ij} = 1$ quando $j \le \lambda_i$, e $0$ altrimenti. Viceversa, per ogni matrice di questo tipo, il punto 2 del @lem:symr-row-column si applica ai riempimenti $t$ e $u$ del punto precedente. Così la riga $i$ di $t$ incontra esattamente le colonne $1, \dots, \lambda_i$ di $u$, e $A$ è il diagramma. Quindi il numero è $1$. Scriviamo ora $\xi^\lambda = \sum_\chi m_\chi\chi$ e $\varepsilon\xi^{\lambda'} = \sum_\chi n_\chi\chi$, con le somme su $\operatorname{Irr}(S_n)$. Allora $\sum_\chi m_\chi n_\chi = 1$ con tutti $m_\chi, n_\chi \ge 0$ interi. Quindi esattamente un $\chi$ ha $m_\chi n_\chi \ne 0$, e per esso $m_\chi = n_\chi = 1$.
:::

Scriviamo $\chi^\lambda$ per la componente comune di $\xi^\lambda$ e $\varepsilon\xi^{\lambda'}$. Per $\lambda = (2, 2)$ si ha $\lambda' = (2, 2)$ e $\xi^{(2, 2)} = 1 + \chi_3 + \chi_2$ dalla @sec:symr-young-modules. Il prodotto per il segno è $\operatorname{sgn} + \chi_3' + \chi_2$, quindi $\chi^{(2, 2)} = \chi_2$.

::: theorem thm:symr-irreducibles (I caratteri irriducibili di $S_n$) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
I caratteri $\chi^\lambda$, al variare delle partizioni $\lambda$ di $n$, sono distinti, e sono tutti i caratteri irriducibili di $S_n$.
:::

::: proof
Sia $\chi^\lambda = \chi^\mu$. Questo carattere è una componente di $\xi^\lambda$ e di $\varepsilon\xi^{\mu'}$, quindi $\langle \xi^\lambda, \varepsilon\xi^{\mu'} \rangle \ge 1$. Per il @thm:symr-unique-common, $\mu \trianglerighteq \lambda$. Allo stesso modo $\lambda \trianglerighteq \mu$, quindi $\lambda = \mu$. Così si hanno $p(n)$ caratteri irriducibili distinti. Per la @prop:symr-class-count non ce ne sono altri.
:::

## Partizioni coniugate

La coniugazione delle partizioni corrisponde al prodotto dei caratteri per il segno (@fig:symr-conjugate).

::: proposition prop:symr-conjugate (Caratteri banale, segno e standard, e coniugazione) {lean="none: the proof needs the inner products of the Young permutation characters and the construction of the characters chi^lambda, which is long and left to a later pass"}
Sia $n \ge 2$, e sia $\pi$ il carattere di permutazione di $S_n$ su $\{1, \dots, n\}$.

1. $\chi^{(n)} = 1$ e $\chi^{(1^n)} = \varepsilon$.
2. $\chi^{(n - 1, 1)} = \pi - 1$, il carattere della rappresentazione standard (@prop:rgal-sign-standard).
3. $\chi^{\lambda'} = \varepsilon\chi^\lambda$ per ogni partizione $\lambda$ di $n$.
:::

::: figure fig:symr-conjugate {fig=a8-symr-conjugate width=0.95}
Il diagramma di $\lambda = (4, 2, 1)$ e la sua riflessione rispetto alla diagonale, il diagramma di $\lambda' = (3, 2, 1, 1)$. La riflessione scambia righe e colonne, e sui caratteri moltiplica per il segno: $\chi^{\lambda'} = \varepsilon\chi^\lambda$. Le caselle sulla diagonale restano al loro posto.
:::

::: proof
1. Poiché $S_{(n)} = S_n$, $\xi^{(n)} = 1$, e il suo unica componente è $1$. Il carattere $\chi^{(1^n)}$ è una componente di $\varepsilon\xi^{(1^n)'} = \varepsilon\xi^{(n)} = \varepsilon$, quindi è $\varepsilon$.
2. Per la @sec:symr-young-modules, $\xi^{(n - 1, 1)} = \pi$. L'azione di $S_n$ su $n$ punti è doppiamente transitiva, quindi $\pi = 1 + (\pi - 1)$ con $\pi - 1$ irriducibile (@thm:indr-doubly-transitive). La componente $\chi^{(n - 1, 1)}$ di $\pi$ differisce da $\chi^{(n)} = 1$ per il @thm:symr-irreducibles, quindi è $\pi - 1$.
3. Poiché $\varepsilon^2 = 1$ e $|\varepsilon| = 1$, la moltiplicazione per $\varepsilon$ conserva i prodotti scalari. Manda caratteri irriducibili in caratteri irriducibili. Il carattere $\chi^{\lambda'}$ è una componente comune di $\xi^{\lambda'}$ e $\varepsilon\xi^{\lambda''} = \varepsilon\xi^\lambda$. Quindi $\varepsilon\chi^{\lambda'}$ è una componente comune di $\varepsilon\xi^{\lambda'}$ e $\xi^\lambda$. Per il @thm:symr-unique-common esso è $\chi^\lambda$, e $\chi^{\lambda'} = \varepsilon\chi^\lambda$.
:::

Questo giustifica i nomi della @sec:symr-opening. Per $S_4$, $\chi^{(3, 1)} = \pi - 1 = \chi_3$ e $\chi^{(2, 1, 1)} = \varepsilon\chi_3 = \chi_3'$, e resta $\chi^{(2, 2)} = \chi_2$. Per $S_3$, $\chi^{(2, 1)} = \pi - 1 = 2, 0, -1$. Quando $\lambda = \lambda'$, il punto 3 dice $\varepsilon\chi^\lambda = \chi^\lambda$, quindi $\chi^\lambda$ si annulla sulle permutazioni dispari. Il carattere $\chi_2 = \chi^{(2, 2)}$ mostra questo fatto.

::: check chk:symr-characters
1. Usa il @thm:symr-unique-common per calcolare $\langle \xi^{(3, 1)}, \varepsilon\xi^{(2, 1, 1)} \rangle$ e $\langle \xi^{(2, 2)}, \varepsilon\xi^{(3, 1)} \rangle$ per $S_4$.
2. Quali $\chi^\lambda$ di $S_5$ si annullano su tutte le permutazioni dispari?
3. Dimostra che $\chi^{(2, 1^{n - 2})} = \varepsilon(\pi - 1)$.
:::
