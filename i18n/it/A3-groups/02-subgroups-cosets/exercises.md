---
title: Esercizi
source: content/A3-groups/02-subgroups-cosets/exercises.md
source_hash: "5b875de1"
translator: agent
reviewed_by: ""
---

::: exercise exr:cos-subgroups-z8 {level=1}
Elenca tutti i sottogruppi di $\mathbb{Z}/8$ e di $\mathbb{Z}/10$, con un generatore per ciascuno, e disegna i loro reticoli.
:::

::: exercise exr:cos-cosets-4z {level=1}
1. Scrivi le classi laterali di $4\mathbb{Z}$ in $\mathbb{Z}$. Quanto vale $[\mathbb{Z} : 4\mathbb{Z}]$?
2. Scrivi le classi laterali di $\langle 4 \rangle$ in $\mathbb{Z}/12$, e verifica che ciascuna ha tanti elementi quanti ne ha $\langle 4 \rangle$.
:::

::: exercise exr:cos-orders-u12 {level=1}
Trova l'ordine di ogni elemento di $U(12) = \{1, 5, 7, 11\}$. Mostra che $U(12)$ non è ciclico e che è isomorfo a $V_4$.
:::

::: exercise exr:cos-which-subgroups {level=1}
Quali di questi insiemi sono sottogruppi? Dai un motivo per ogni risposta.

1. $\{0, 4, 8\}$ in $\mathbb{Z}/12$.
2. $\{e, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$ in $S_4$.
3. $\{e, (1\ 2), (1\ 3)\}$ in $S_3$.
4. Le matrici diagonali con elementi diagonali positivi in $\mathrm{GL}_2(\mathbb{R})$.
5. I numeri complessi di modulo 2, rispetto alla moltiplicazione, in $\mathbb{C}^\times$.
:::

::: exercise exr:cos-cyclic-order {level=2}
Trova l'ordine di ogni sottogruppo ciclico.

1. $\langle 8 \rangle$ in $\mathbb{Z}/12$.
2. $\langle (1\ 2\ 3)(4\ 5) \rangle$ in $S_5$.
3. $\langle 3 \rangle$ in $U(7)$. $U(7)$ è ciclico?
4. $\langle r^2 \rangle$ in $D_6$.
:::

::: exercise exr:cos-subgroups-z24 {level=2}
Elenca i sottogruppi di $\mathbb{Z}/24$, con un generatore e l'ordine di ciascuno. Quali di essi contengono $\langle 8 \rangle$? Quali sono contenuti in $\langle 4 \rangle$?
:::

::: exercise exr:cos-union {level=2}
Siano $H$ e $K$ sottogruppi di un gruppo $G$. Dimostra che $H \cup K$ è un sottogruppo esattamente quando $H \subseteq K$ oppure $K \subseteq H$. *Suggerimento.* Se nessuna delle due condizioni vale, prendi $h \in H \setminus K$ e $k \in K \setminus H$, e chiediti dove si trova $hk$.
:::

::: exercise exr:cos-cayley-z2-z4 {level=2}
Sia $G$ l'insieme delle coppie $(a, b)$ con $a$ in $\mathbb{Z}/2$ e $b$ in $\mathbb{Z}/4$, con la somma fatta coordinata per coordinata. Allora $G$ è un gruppo abeliano di ordine 8.

1. Disegna il grafo di Cayley di $G$ rispetto ai generatori $(1, 0)$ e $(0, 1)$.
2. Trova l'ordine di ogni elemento. $G$ è ciclico? $G$ è isomorfo a $D_4$?
:::

::: exercise exr:cos-product-formula-s3 {level=2}
1. In $S_3$ sia $H = \langle (1\ 2) \rangle$ e $K = \langle (1\ 2\ 3) \rangle$. Trova $|HK|$ mediante la formula del prodotto, poi elenca $HK$.
2. In $D_4$ sia $H = \langle s \rangle$ e $K = \langle rs \rangle$. Elenca $HK$ e $KH$. Sono uguali? Uno dei due è un sottogruppo?
:::

::: exercise exr:cos-cosets-d4-right {level=2}
In $D_4$ sia $H = \langle s \rangle = \{e, s\}$. Elenca le classi laterali destre $Hg$, usando $sr = r^{-1}s$. Quali classi laterali destre sono anche classi laterali sinistre? Confronta con la @fig:cos-cosets-d4.
:::

::: exercise exr:cos-subgroups-s4 {level=2 compute=true}
Usa il pacchetto dell'@alg:cos-all-subgroups su $S_4$, generato da $(1\ 2\ 3\ 4)$ e $(1\ 2)$.

1. Quanti sottogruppi ha $S_4$? Quanti ce ne sono di ciascun ordine?
2. Verifica che ogni ordine divide 24. Quali divisori di 24 compaiono come ordini di sottogruppi?
3. Un sottogruppo di ordine 4 è formato da $e$ e dai tre prodotti di due trasposizioni disgiunte. Quanti sottogruppi di ordine 4 sono ciclici?
:::

::: exercise exr:cos-finite-order-test {level=3}
Sia $H$ un sottoinsieme non vuoto di un gruppo $G$ chiuso rispetto al prodotto.

1. Supponiamo che ogni elemento di $H$ abbia ordine finito. Dimostra che $H$ è un sottogruppo.
2. Trova un tale insieme $H$ in $\mathbb{Z}$ che non sia un sottogruppo, e indica quale elemento di $H$ ha ordine infinito.
:::

::: exercise exr:cos-finitely-many-subgroups {level=3}
Dimostra che un gruppo con solo un numero finito di sottogruppi è finito. *Suggerimento.* Prendi prima un elemento di ordine infinito. Poi supponi che tutti gli elementi abbiano ordine finito e considera i sottogruppi ciclici $\langle g \rangle$.
:::

::: exercise exr:cos-a4-second-proof {level=3}
Questo esercizio fornisce una seconda dimostrazione del fatto che $A_4$ non ha un sottogruppo di ordine 6.

1. Elenca gli ordini dei 12 elementi di $A_4$. Dimostra che nessun elemento ha ordine 6.
2. Supponiamo che $H \le A_4$ abbia ordine 6. Usa l'@exr:grp-cayley-1854 per dimostrare che $H \cong S_3$, così che $H$ ha tre elementi di ordine 2.
3. Dimostra che questi tre elementi insieme a $e$ formano un sottogruppo di ordine 4 dentro $H$, e giungi a una contraddizione.
:::

::: exercise exr:cos-even-order {level=3}
Sia $G$ un gruppo finito di ordine pari. Dimostra che $G$ ha un elemento di ordine 2. *Suggerimento.* Metti in coppia ogni elemento con il suo inverso.
:::

::: exercise exr:cos-wilson {level=3}
Sia $p$ un primo.

1. Dimostra che $1$ e $p - 1$ sono gli unici elementi di $U(p)$ che sono il proprio inverso. *Suggerimento.* Se $x^2 \equiv 1$, allora $p$ divide $(x - 1)(x + 1)$.
2. Metti in coppia ogni altro elemento di $U(p)$ con il suo inverso, e dimostra che $(p - 1)! \equiv -1 \pmod p$. Questo è il teorema di Wilson.
:::

::: exercise exr:cos-q8-cosets {level=3}
1. Dimostra che ogni sottogruppo $H$ di $Q_8$ soddisfa $gH = Hg$ per ogni $g$ in $Q_8$. *Suggerimento.* Usa la @fig:cos-q8-lattice e gli indici dei sottogruppi.
2. Dimostra che $D_4$ ha un sottogruppo per cui questa proprietà non vale.
:::

::: exercise exr:cos-finite-field-cyclic {level=4 source=dummitfoote2004}
Sia $F$ un campo e sia $G$ un sottogruppo finito del gruppo moltiplicativo $F^\times$, di ordine $n$. Dimostra che $G$ è ciclico. Puoi usare il fatto che un polinomio di grado $d$ su $F$ ha al più $d$ radici in $F$.

1. Per $d \mid n$, sia $\psi(d)$ il numero di elementi di ordine $d$ in $G$. Se $\psi(d) > 0$, prendi $g$ di ordine $d$. Dimostra che ogni elemento di ordine $d$ è una radice di $x^d - 1$, e quindi appartiene a $\langle g \rangle$. Concludi che $\psi(d) \le \varphi(d)$.
2. Usa la @prop:cos-phi-sum per dimostrare che $\psi(d) = \varphi(d)$ per ogni $d \mid n$, e in particolare $\psi(n) \geq 1$.
3. Trova un generatore di $U(11)$ e di $U(13)$.
:::

::: exercise exr:cos-lagrange-original {level=4 source=roth2001}
Lagrange non aveva i gruppi. Studiò una funzione $f$ di $n$ variabili $x_1, \dots, x_n$, e le funzioni che si ottengono permutando le variabili. Il suo risultato afferma che il numero di funzioni distinte ottenute divide $n!$.

1. Dimostra che le permutazioni $\sigma$ in $S_n$ tali che $f(x_{\sigma(1)}, \dots, x_{\sigma(n)}) = f(x_1, \dots, x_n)$ formano un sottogruppo $H$ di $S_n$.
2. Dimostra che due permutazioni danno la stessa funzione esattamente quando appartengono alla stessa classe laterale sinistra di $H$. Concludi che il numero di funzioni è $n!/|H|$.
3. Trova le tre funzioni ottenute da $f = x_1 x_2 + x_3 x_4$, e il sottogruppo $H$ di ordine 8.
:::
