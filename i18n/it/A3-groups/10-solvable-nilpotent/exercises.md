---
title: Esercizi
source: content/A3-groups/10-solvable-nilpotent/exercises.md
source_hash: "0d13e354"
translator: agent
reviewed_by: ""
---

::: exercise exr:solv-derived-small {level=1}
Trova la serie derivata di $S_3$, $D_4$ e $Q_8$. Per ogni gruppo, indica gli ordini dei termini e la lunghezza derivata.
:::

::: exercise exr:solv-which-solvable {level=1}
Quali dei gruppi seguenti sono risolubili? Dai un motivo per ciascuno.

1. $\mathbb{Z}/7 \times S_4$.
2. $S_3 \times A_5$.
3. $D_{10}$.
4. $\mathrm{GL}_2(\mathbb{F}_2)$.
5. $A_6$.
:::

::: exercise exr:solv-central-d4 {level=1}
Trova la serie centrale inferiore e la serie centrale superiore di $D_4$. Verifica che usano gli stessi sottogruppi e trova la classe di $D_4$.
:::

::: exercise exr:solv-abelian-class {level=1}
Mostra che un gruppo ha classe di nilpotenza al più 1 esattamente quando è abeliano. Quali gruppi hanno classe 0?
:::

::: exercise exr:solv-dihedral {level=2}
Mostra che $D_n' = \langle r^2 \rangle$ per ogni $n \geq 3$. Trova l'ordine di $D_n'$ per $n$ dispari e per $n$ pari, e mostra che $D_n$ ha lunghezza derivata 2.
:::

::: exercise exr:solv-p2q {level=2}
1. Usa il @cor:solv-pq per mostrare che ogni gruppo di ordine 12, 18, 20 o 45 è risolubile.
2. Per ciascuno di $\mathbb{Z}/12$, $D_6$ e $A_4$, indica quali sottogruppi di Sylow sono normali.
:::

::: exercise exr:solv-s4-series {level=2}
Trova a mano la serie derivata di $S_4$.

1. Mostra che $[(1\ 2), (1\ 3)]$ è un 3-ciclo e concludi che $S_4' \supseteq A_4$. Perché $S_4' \subseteq A_4$?
2. Mostra che $[(1\ 2\ 3), (1\ 2\ 4)] \in V$ e concludi che $A_4' = V$.
:::

::: exercise exr:solv-heisenberg-class {level=2}
Sia $H_p$ il gruppo di Heisenberg modulo $p$ con il prodotto @eq:solv-heisenberg.

1. Mostra che $(a, b, c)^n = (na, \; nb + \tbinom{n}{2} ac, \; nc)$ per $n \geq 1$.
2. Per $p$ dispari, mostra che ogni elemento diverso da $e$ ha ordine $p$.
3. Mostra che $H_2$ ha un elemento di ordine 4. Quale gruppo di ordine 8 è $H_2$?
:::

::: exercise exr:solv-upper-d8 {level=2}
Sia $D_8$ il gruppo di simmetrie dell'ottagono regolare, con rotazione $r$ di ordine 8 e una riflessione $s$.

1. Mostra che $Z(D_8) = \{e, r^4\}$.
2. Trova $Z_2$ e $Z_3$ e verifica che $Z_3 = D_8$.
3. Confronta con la serie centrale inferiore dell'@ex:solv-dihedral.
:::

::: exercise exr:solv-generate-s5 {level=2}
Sia $\sigma$ un 5-ciclo e $\tau$ una trasposizione in $S_5$.

1. Mostra che una qualche potenza di $\sigma$ è un 5-ciclo che manda un punto di $\tau$ nell'altro. Cambia i nomi dei simboli in modo che questa potenza sia $(1\ 2\ 3\ 4\ 5)$ e $\tau = (1\ 2)$.
2. Usa l'@exr:alt-two-generators per concludere che $\sigma$ e $\tau$ generano $S_5$.
3. Mostra che $(1\ 2\ 3\ 4)$ e $(1\ 3)$ non generano $S_4$. Quale parte del ragionamento non funziona?
:::

::: exercise exr:solv-compute {level=2 compute=true}
Usa il pacchetto `solvable` dell'@alg:solv-derived-series.

1. Trova la serie derivata e la serie centrale inferiore del gruppo generato da $(1\ 2\ 3\ 4\ 5)$ e $(1\ 2\ 4\ 3)$. È risolubile? È nilpotente?
2. Fai lo stesso per il gruppo generato da $(1\ 2\ 3\ 4\ 5\ 6\ 7)$ e $(1\ 2\ 4)(3\ 6\ 5)$.
3. Mostra con il programma che i 3-cicli $(1\ 2\ 3)$, $(2\ 3\ 4)$ e $(3\ 4\ 5)$ generano un gruppo uguale al proprio sottogruppo dei commutatori. Quale gruppo è?
:::

::: exercise exr:solv-series-proof {level=3}
Questo esercizio dimostra i punti 1 e 2 del @thm:solv-closure con una qualsiasi serie invece della serie derivata. Sia $G = G_0 \supseteq \dots \supseteq G_n = \{e\}$ una serie subnormale con fattori abeliani.

1. Sia $H$ un sottogruppo di $G$. Mostra che $H \cap G_{i+1}$ è normale in $H \cap G_i$ e che $(H \cap G_i)/(H \cap G_{i+1})$ è isomorfo a un sottogruppo di $G_i/G_{i+1}$. Usa il primo teorema di isomorfismo (@thm:hom-first-isomorphism).
2. Sia $N$ un sottogruppo normale di $G$. Mostra che le immagini $G_i N / N$ formano una serie subnormale di $G/N$ i cui fattori sono quozienti dei $G_i/G_{i+1}$.
:::

::: exercise exr:solv-order-p-cubed {level=3}
Sia $G$ un gruppo non abeliano di ordine $p^3$ con $p$ primo.

1. Mostra che $|Z(G)| = p$. Usa la @prop:act-p-group-center e l'@exr:hom-center-cyclic-quotient.
2. Mostra che $G' = Z(G)$ e concludi che $G$ ha classe 2.
3. Verifica ciò per $D_4$, $Q_8$ e il gruppo di Heisenberg $H_p$.
:::

::: exercise exr:solv-maximal-normal {level=3}
Sia $G$ un gruppo finito nilpotente e sia $M$ un sottogruppo massimale: $M \neq G$ e nessun sottogruppo sta strettamente tra $M$ e $G$.

1. Usa la @prop:solv-normalizers-grow per mostrare che $M$ è normale in $G$.
2. Mostra che $G/M$ ha ordine primo.
3. Trova un sottogruppo massimale di $S_3$ che non è normale.
:::

::: exercise exr:solv-every-order {level=3}
Sia $G$ un gruppo finito nilpotente e sia $d$ un divisore di $|G|$. Mostra che $G$ ha un sottogruppo di ordine $d$. Usa il @thm:solv-finite-nilpotent e la @prop:jh-p-group-series. Mostra che $A_4$, che è risolubile, non ha un sottogruppo per ogni ordine che divide 12.
:::

::: exercise exr:solv-below-sixty {level=3}
Supponi il teorema di Burnside (@thm:solv-burnside).

1. Elenca gli ordini $n < 60$ che hanno almeno tre fattori primi distinti.
2. Sia $|G| = 30$. Mostra che $n_3 = 1$ oppure $n_5 = 1$ contando gli elementi. Concludi che $G$ è risolubile.
3. Sia $|G| = 42$. Mostra che $n_7 = 1$ e concludi che $G$ è risolubile.
4. Concludi che ogni gruppo di ordine minore di 60 è risolubile.
:::

::: exercise exr:solv-burnside-proof {level=4 source=burnside1904}
La dimostrazione di Burnside ha due parti. La prima, che richiede i caratteri, è il lemma seguente: se un gruppo finito $G$ ha una classe di coniugio con $p^k$ elementi, dove $p$ è primo e $k \geq 1$, allora $G$ non è semplice. Supponi questo lemma e sia $|G| = p^a q^b$ con $p \neq q$ primi e $a, b \geq 1$.

1. Sia $Q$ un $q$-sottogruppo di Sylow e $z \neq e$ un elemento di $Z(Q)$. Mostra che il numero di elementi della classe di $z$ divide $p^a$.
2. Se la classe di $z$ ha un solo elemento, mostra che $Z(G) \neq \{e\}$. Concludi in entrambi i casi che $G$ non è semplice.
3. Dimostra il @thm:solv-burnside per induzione su $|G|$, usando il @thm:solv-closure.
:::

::: exercise exr:solv-hall {level=4 source=hall1928}
Hall dimostrò che un gruppo finito risolubile di ordine $mn$ con $\gcd(m, n) = 1$ ha un sottogruppo di ordine $m$.

1. Verifica ciò per $G = A_4 \times \mathbb{Z}/5$, di ordine 60: trova sottogruppi di ordine 12, 15 e 20.
2. Mostra che $A_5$ non ha un sottogruppo di ordine 20. Supponi che $H$ lo sia, e fai agire $A_5$ sulle tre classi laterali sinistre di $H$. Mostra che il nucleo di questa azione è un sottogruppo normale diverso da $\{e\}$ e $A_5$.
3. Mostra nello stesso modo che $A_5$ non ha un sottogruppo di ordine 15. Perché ciò non contraddice il teorema di Hall?
:::

::: exercise exr:solv-twice-odd {level=4 source=feitthompson1963}
Sia $G$ un gruppo di ordine $2m$ con $m$ dispari.

1. Fai agire $G$ su sé stesso per moltiplicazione a sinistra, il che dà un omomorfismo $G \to S_{2m}$ (teorema di Cayley). Mostra che un elemento $t$ di ordine 2 agisce come prodotto di $m$ trasposizioni a supporto disgiunto.
2. Concludi che gli elementi che agiscono come permutazioni pari formano un sottogruppo normale di ordine $m$.
3. Usa il @thm:solv-feit-thompson e il @thm:solv-closure per mostrare che $G$ è risolubile.
:::
