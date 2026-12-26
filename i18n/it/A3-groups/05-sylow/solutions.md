---
title: Soluzioni
source: content/A3-groups/05-sylow/solutions.md
source_hash: "371df53d"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:syl-question
1. $40 = 8 \cdot 5$, quindi un 2-sottogruppo di Sylow ha ordine 8 e un 5-sottogruppo di Sylow ha ordine 5.
2. In $\mathbb{Z}/12$ è $\{0, 4, 8\}$, di ordine 3. In $\mathbb{Z}/9$ è tutto il gruppo, poiché $9 = 3^2$.
3. $n_2 = 5$, un sottogruppo $\{e, sr^i\}$ per ogni riflessione, e $n_5 = 1$, le rotazioni.
4. Per ordine 12, $n_3$ divide 4 ed è 1 modulo 3, quindi $n_3 \in \{1, 4\}$. Per ordine 15, $n_3$ divide 5 ed è 1 modulo 3, quindi $n_3 = 1$.
:::

::: answer chk:syl-existence
1. $20 = 4 \cdot 5$, quindi $\binom{20}{4} \equiv 5 \equiv 1 \pmod 2$. Inoltre $10 = 5 \cdot 2$, quindi $\binom{10}{5} \equiv 2 \pmod 5$. Infatti $\binom{20}{4} = 4845$ e $\binom{10}{5} = 252$.
2. $X$ ha $\binom{6}{3} = 20$ elementi, e $20 \equiv 2 \pmod 3$. Lo stabilizzatore di $A_3$ è $A_3$, poiché $gA_3 = A_3$ esattamente quando $g \in A_3$.
3. È lo stabilizzatore del punto $A$ di $X$ per l'azione di $G$ su $X$, e gli stabilizzatori sono sottogruppi per la @prop:act-stabilizer-subgroup.
:::

::: answer chk:syl-conjugacy
1. Un coniugato di un sottogruppo di ordine 7 è un sottogruppo di ordine 7, quindi il sottogruppo è uguale a tutti i suoi coniugati. Questo è anche il @cor:syl-normal-iff-unique, poiché 7 è la più grande potenza di 7 che divide 21.
2. $48 = 16 \cdot 3$. Quindi $n_2$ divide 3 ed è dispari: $n_2 \in \{1, 3\}$. Inoltre $n_3$ divide 16 ed è 1 modulo 3: $n_3 \in \{1, 4, 16\}$.
3. $n_3 = [G : N_G(P)]$, quindi $|N_G(P)| = 24/4 = 6$.
4. La loro intersezione è un sottogruppo di ciascuno, quindi il suo ordine divide 5. Non è 5, poiché i sottogruppi sono distinti. Quindi è 1.
:::

::: answer chk:syl-matrix
1. $(49 - 1)(49 - 7) = 48 \cdot 42 = 2016 = 7 \cdot 288$. I 7-sottogruppi di Sylow hanno ordine 7, e $U_2(\mathbb{F}_7)$ è uno di essi.
2. L'applicazione $b \mapsto \begin{bmatrix} 1 & b \\ 0 & 1 \end{bmatrix}$ è una biiezione da $\mathbb{Z}/p$ a $U_2(\mathbb{F}_p)$, e il prodotto delle matrici per $b$ e $b'$ è la matrice per $b + b'$. Quindi è un isomorfismo.
3. $2^{4 \cdot 3/2} = 2^6 = 64$. Infatti $|\mathrm{GL}_4(\mathbb{F}_2)| = 15 \cdot 14 \cdot 12 \cdot 8 = 20160 = 64 \cdot 315$.
:::

::: answer chk:syl-not-simple
1. $77 = 7 \cdot 11$ e $7 \nmid 10$, quindi si applica la @prop:syl-order-pq-cyclic.
2. No. Il sottogruppo di ordine 7 è normale per il @cor:syl-normal-iff-unique, e non è né $\{e\}$ né tutto il gruppo.
3. L'ordine di un elemento è un solo numero. Un elemento di ordine 3 appartiene a un sottogruppo di ordine 3, e un elemento di ordine 5 a un sottogruppo di ordine 5.
4. 105, 108, 112, 120, 132, 144 e 150.
:::

::: answer chk:syl-frattini
1. Prendi $x = (1\ 2)$, che fissa 4. Allora $h = (1\ 4)(1\ 2) = (1\ 2\ 4)$ è pari, e $(1\ 2\ 4)(1\ 2) = (1\ 4)$.
2. $P$ è l'unico $p$-sottogruppo di Sylow di $H$, per il @cor:syl-normal-iff-unique. Per $g \in G$ il coniugato $gPg^{-1}$ appartiene a $H$, poiché $H$ è normale, ed è un $p$-sottogruppo di Sylow di $H$. Quindi $gPg^{-1} = P$.
3. Dice $G = G \, N_G(P)$, il che è vero per qualsiasi sottogruppo. L'argomento ha senso solo quando $H$ è più piccolo di $G$.
:::

## Esercizi

::: solution exr:syl-small-groups
1. Come nell'@ex:syl-examples: $n_2 = 3$ con i sottogruppi $\{e, (1\ 2)\}$, $\{e, (1\ 3)\}$, $\{e, (2\ 3)\}$, e $n_3 = 1$ con $A_3$. Qui 3 divide 3 ed è dispari, e 1 divide 2.
2. $|D_5| = 10$. I 2-sottogruppi di Sylow sono $\{e, sr^i\}$ per $i = 0, \dots, 4$, quindi $n_2 = 5$, che divide 5 ed è dispari. Il 5-sottogruppo di Sylow è $\langle r \rangle$, quindi $n_5 = 1$.
3. $\mathbb{Z}/12$ è ciclico, quindi ha un sottogruppo per ogni ordine. Il 2-sottogruppo di Sylow è $\{0, 3, 6, 9\}$ e il 3-sottogruppo di Sylow è $\{0, 4, 8\}$.
:::

::: solution exr:syl-admissible-orders
1. $20 = 4 \cdot 5$: $n_2 \in \{1, 5\}$ e $n_5 = 1$. Il 5-sottogruppo di Sylow è normale.
2. $42 = 2 \cdot 3 \cdot 7$: $n_2 \in \{1, 3, 7, 21\}$, $n_3 \in \{1, 7\}$ e $n_7 = 1$. Il 7-sottogruppo di Sylow è normale.
3. $63 = 9 \cdot 7$: $n_3 \in \{1, 7\}$ e $n_7 = 1$. Il 7-sottogruppo di Sylow è normale.
4. $100 = 4 \cdot 25$: $n_2 \in \{1, 5, 25\}$ e $n_5 = 1$. Il 5-sottogruppo di Sylow è normale.
:::

::: solution exr:syl-gl2-f2
Sia $A = \begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$, $B = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$, $C = \begin{bmatrix} 0 & 1 \\ 1 & 0 \end{bmatrix}$ e $D = \begin{bmatrix} 0 & 1 \\ 1 & 1 \end{bmatrix}$. Ciascuno tra $A$, $B$, $C$ ha quadrato uguale a $I$, quindi i 2-sottogruppi di Sylow sono $\{I, A\}$, $\{I, B\}$ e $\{I, C\}$, e $n_2 = 3$. La matrice $D$ ha $D^2 = \begin{bmatrix} 1 & 1 \\ 1 & 0 \end{bmatrix}$ e $D^3 = I$, quindi il 3-sottogruppo di Sylow è $\{I, D, D^2\}$. Il sottogruppo $U_2(\mathbb{F}_2)$ è $\{I, A\}$.
:::

::: solution exr:syl-order-45
$45 = 9 \cdot 5$. Il numero $n_3$ divide 5 ed è 1 modulo 3; poiché $5 \equiv 2$, $n_3 = 1$. Il numero $n_5$ divide 9 ed è 1 modulo 5; poiché $3 \equiv 3$ e $9 \equiv 4$, $n_5 = 1$. Entrambi i sottogruppi di Sylow sono normali per il @cor:syl-normal-iff-unique.
:::

::: solution exr:syl-pq-examples
1. $3 \nmid 4$, $3 \nmid 10$ e $5 \nmid 6$, quindi la @prop:syl-order-pq-cyclic si applica a $15$, $33$ e $35$.
2. Per $21 = 3 \cdot 7$ il conteggio $n_7 = 1$ vale ancora. Ma $n_3$ divide 7 e $7 \equiv 1 \pmod 3$, quindi $n_3 = 7$ è ammesso, e la dimostrazione non può concludere che il sottogruppo di ordine 3 sia normale.
3. Per un primo $q > 3$ la condizione è $3 \nmid q - 1$, cioè $q \equiv 2 \pmod 3$: $q = 5, 11, 17, 23, \dots$. Per $q = 2$ il gruppo $S_3$ di ordine 6 non è ciclico, e per $q = 3$ il gruppo $\mathbb{Z}/3 \times \mathbb{Z}/3$ di ordine 9 non è ciclico.
:::

::: solution exr:syl-not-simple-orders
1. $20 = 4 \cdot 5$: $n_5$ divide 4 ed è 1 modulo 5, quindi $n_5 = 1$, e il 5-sottogruppo di Sylow è normale.
2. $80 = 16 \cdot 5$: $n_5 \in \{1, 16\}$. Se $n_5 = 16$, ci sono $16 \cdot 4 = 64$ elementi di ordine 5. Un 2-sottogruppo di Sylow ha 16 elementi, nessuno di ordine 5, quindi è composto dai 16 elementi rimanenti, e $n_2 = 1$. In entrambi i casi un sottogruppo di Sylow è normale.
3. $105 = 3 \cdot 5 \cdot 7$: $n_5 \in \{1, 21\}$ e $n_7 \in \{1, 15\}$. Se entrambi sono maggiori di 1, ci sono $21 \cdot 4 = 84$ elementi di ordine 5 e $15 \cdot 6 = 90$ di ordine 7, e $84 + 90 > 105$.
:::

::: solution exr:syl-units
$U(13)$ è l'insieme delle 12 classi non nulle modulo 13. Il suo 2-sottogruppo di Sylow è $\{1, 5, 8, 12\}$: $5^2 = 25 \equiv 12$, $5^3 \equiv 60 \equiv 8$ e $5^4 \equiv 1$, quindi è ciclico, generato da 5. Il suo 3-sottogruppo di Sylow è $\{1, 3, 9\}$.

$U(28) = \{1, 3, 5, 9, 11, 13, 15, 17, 19, 23, 25, 27\}$. Gli elementi con $x^2 \equiv 1 \pmod{28}$ sono $1, 13, 15, 27$: per esempio $13^2 = 169 = 6 \cdot 28 + 1$. Formano il 2-sottogruppo di Sylow, che non è ciclico, poiché non ha elementi di ordine 4. Il 3-sottogruppo di Sylow è $\{1, 9, 25\}$, poiché $9^2 = 81 \equiv 25$ e $9^3 \equiv 225 \equiv 1$.
:::

::: solution exr:syl-gl2-f3
1. $U_2(\mathbb{F}_3)$ è composto dalle matrici $\begin{bmatrix} 1 & b \\ 0 & 1 \end{bmatrix}$ per $b = 0, 1, 2$. Il coniugio con la matrice di scambio $W$, che è la propria inversa, scambia sia le righe sia le colonne, quindi il coniugato è composto dalle matrici $\begin{bmatrix} 1 & 0 \\ b & 1 \end{bmatrix}$ per $b = 0, 1, 2$.
2. Ciascuno dei 4 3-sottogruppi di Sylow ha 2 elementi di ordine 3, e due di essi si intersecano solo in $I$. Quindi $G$ ha 8 elementi di ordine 3.
3. $48 = 16 \cdot 3$, quindi $n_2$ divide 3 ed è dispari: $n_2 \in \{1, 3\}$. Il valore 3 è ammesso.
:::

::: solution exr:syl-dihedral
1. $|D_n| = 2n$ con $n$ dispari. Ogni elemento il cui ordine è una potenza di $p$ è una rotazione, poiché le riflessioni hanno ordine 2. Quindi i $p$-sottogruppi di Sylow stanno nel gruppo ciclico $\langle r \rangle$, che ha un solo sottogruppo per ogni ordine. Quindi $n_p = 1$. La più grande potenza di 2 che divide $2n$ è 2, e ciascuna delle $n$ riflessioni dà un sottogruppo $\{e, sr^i\}$ di ordine 2.
2. $|D_6| = 12 = 4 \cdot 3$. La rotazione $r^3$ commuta con ogni elemento, poiché $sr^3 = r^{-3}s = r^3 s$. Quindi $\{e, r^3, sr^i, sr^{i+3}\}$ è un sottogruppo di ordine 4 per $i = 0, 1, 2$, e questi sono tre sottogruppi distinti. Per il @thm:syl-third $n_2 \in \{1, 3\}$, quindi $n_2 = 3$, e ciascun sottogruppo è il proprio normalizzatore, poiché $[D_6 : N] = 3$ dà $|N| = 4$.
:::

::: solution exr:syl-compute
1. Chiama `Admissible(n, p)` per ogni $n$ e ogni $p$ in `Primes(n)`. Per $p = 2$ il valore massimo, 12, si ottiene per $n = 630 = 2 \cdot 315$ e $n = 990 = 2 \cdot 495$: le parti dispari 315 e 495 hanno ciascuna 12 divisori, e tutti sono dispari, quindi tutti sono ammissibili.
2. `Open(999)` restituisce 92 ordini, da 12 a 992. Gli ordini 60, 168, 360, 504 e 660 sono tra questi.
:::

::: solution exr:syl-binomial-proof
1. $\binom{n}{p^k} = \frac{n (n - 1) \cdots (n - p^k + 1)}{p^k (p^k - 1) \cdots 1}$. Il fattore $n / p^k = m$ proviene dai primi termini, e gli altri termini si accoppiano come $(n - i)/(p^k - i)$ per $1 \leq i < p^k$.
2. Poiché $i < p^k$, si ha $v < k$. Scrivi $n - i = p^v (n/p^v - i/p^v)$. Qui $n/p^v$ è un multiplo di $p$, poiché $p^k$ divide $n$ e $v < k$, mentre $i/p^v$ non lo è. Quindi $n/p^v - i/p^v$ non è un multiplo di $p$. Lo stesso vale per $p^k - i$.
3. Sia $a_i = (n - i)/p^v$ e $b_i = (p^k - i)/p^v$. Entrambi sono congrui a $-i/p^v$ modulo $p$, quindi $a_i \equiv b_i \not\equiv 0$.
4. Siano $A$ e $B$ i prodotti degli $a_i$ e dei $b_i$. Il punto 1 dà $\binom{n}{p^k} B = m A$, e $A \equiv B \not\equiv 0 \pmod p$ per il punto 3 e il lemma di Euclide. Quindi $\binom{n}{p^k} B \equiv m B$, e possiamo semplificare $B$, poiché $p \nmid B$: $\binom{n}{p^k} \equiv m \pmod p$.
:::

::: solution exr:syl-normalizer-overgroup
Sia $M = N_G(H)$, quindi $H$ è normale in $M$. $P$ è un $p$-sottogruppo di Sylow di $H$, poiché $P \subseteq N_G(P) \subseteq H$. Per la @prop:syl-frattini nel gruppo $M$, $M = H \, N_M(P)$. Ma $N_M(P) \subseteq N_G(P) \subseteq H$, quindi $M \subseteq H$. Poiché $H \subseteq M$, $M = H$. Per $H = N_G(P)$ si ottiene la @prop:syl-normalizer-self.
:::

::: solution exr:syl-p-subgroup-normalizer
1. Per $q \in Q$ si ha $qP = Pq$, poiché $q$ normalizza $P$. Quindi $QP = PQ$, e allora $(QP)(QP) = Q(PQ)P = Q(QP)P = QP$, e $(QP)^{-1} = P^{-1}Q^{-1} = PQ = QP$. Quindi $QP$ è un sottogruppo. Per la @prop:cos-product-formula, $|QP| = |Q| \, |P| / |Q \cap P|$, una potenza di $p$.
2. $QP$ è un $p$-sottogruppo che contiene $P$. Il suo ordine è una potenza di $p$ che divide $|G|$, quindi è al più $p^k = |P|$. Quindi $QP = P$, e $Q \subseteq P$.
3. Un punto fisso $Q$ dell'azione di $P$ soddisfa $P \subseteq N_G(Q)$. Per il punto 2, scambiando i ruoli di $P$ e $Q$, $P \subseteq Q$. Entrambi hanno ordine $p^k$, quindi $P = Q$. Quindi $P$ è l'unico punto fisso, e $n_p \equiv 1 \pmod p$ per la @prop:act-fixed-points-mod-p.
:::

::: solution exr:syl-p2q
1. $n_p$ divide $q$ e $n_p \equiv 1 \pmod p$. Poiché $1 < q < p$, il numero $q$ non è 1 modulo $p$. Quindi $n_p = 1$, e il $p$-sottogruppo di Sylow è normale.
2. $n_q$ divide $p^2$, quindi $n_q \in \{1, p, p^2\}$. Poiché $1 < p < q$, $p \not\equiv 1 \pmod q$. Quindi $n_q > 1$ implica $n_q = p^2$, e $q$ divide $p^2 - 1 = (p - 1)(p + 1)$. Poiché $0 < p - 1 < q$, il lemma di Euclide dà $q \mid p + 1$. Poiché $q > p$, $q = p + 1$. Due primi che differiscono di 1 sono 2 e 3.
3. L'ordine è allora $2^2 \cdot 3 = 12$, e il caso 1 della dimostrazione della @prop:syl-not-simple mostra che $n_3 = 1$ oppure $n_2 = 1$.
:::

::: solution exr:syl-a5-counts
1. $n_5 \in \{1, 6\}$, e $n_5 = 1$ darebbe un sottogruppo normale di ordine 5. Quindi $n_5 = 6$, con $6 \cdot 4 = 24$ elementi di ordine 5.
2. $n_3 \in \{1, 4, 10\}$, e $n_3 \neq 1$. Se $n_3 = 4$, il coniugio sui quattro 3-sottogruppi di Sylow dà un omomorfismo $G \to S_4$. Il suo nucleo è normale, non è $G$ poiché l'azione è transitiva, e non è $\{e\}$ poiché $60 > 24$. Questo contraddice la semplicità, quindi $n_3 = 10$.
3. $n_2 \in \{1, 3, 5, 15\}$. Se $n_2 = 3$, l'azione dà $G \to S_3$, con un nucleo che non è né $G$ né $\{e\}$, poiché $60 > 6$. In $A_5$, nell'@ex:syl-counts si è trovato $n_5 = 6$ e $n_3 = 10$.
:::

::: solution exr:syl-order-132
Supponiamo che $G$ sia semplice di ordine 132. Allora $n_{11} \in \{1, 12\}$ dà $n_{11} = 12$, e quindi $12 \cdot 10 = 120$ elementi di ordine 11. Poi $n_3 \in \{1, 4, 22\}$ dà $n_3 \geq 4$, e quindi almeno $8$ elementi di ordine 3. Se $n_3 = 22$, ce ne sono 44, e $120 + 44 > 132$. Quindi $n_3 = 4$, con 8 elementi di ordine 3, e restano 4 elementi. Un 2-sottogruppo di Sylow ha 4 elementi, nessuno di ordine 3 o 11, quindi è costituito da questi 4 elementi, e $n_2 = 1$. Ciò contraddice la semplicità.
:::

::: solution exr:syl-sylow-1872
1. Un gruppo finito $G$ è isomorfo a un gruppo di permutazioni $G'$, per il @thm:act-cayley. Un isomorfismo trasforma i sottogruppi in sottogruppi dello stesso ordine e i coniugati in coniugati. Quindi ogni enunciato per $G'$ dà lo stesso enunciato per $G$.
2. Un $p$-sottogruppo di Sylow di $S_p$ ha ordine $p$, poiché $p$ è la più grande potenza di $p$ che divide $p!$. Gli elementi di ordine $p$ in $S_p$ sono i $p$-cicli, e ce ne sono $(p - 1)!$. Ciascun sottogruppo di ordine $p$ contiene $p - 1$ di essi, e due di questi sottogruppi si intersecano solo in $e$. Quindi $n_p = (p - 1)!/(p - 1) = (p - 2)!$. Per il @thm:syl-third, $(p - 2)! \equiv 1 \pmod p$. Moltiplica per $p - 1 \equiv -1$: $(p - 1)! \equiv -1 \pmod p$.
3. I multipli di $p$ in $\{1, \dots, p^2\}$ sono $p, 2p, \dots, p \cdot p$. Ciascuno dà un fattore $p$, e l'ultimo, $p^2$, ne dà un altro. Gli altri numeri non sono divisibili per $p$. Quindi la potenza è $p^{p + 1}$.
4. I $c_i$ spostano blocchi disgiunti, quindi commutano, e i prodotti $c_1^{a_1} \cdots c_p^{a_p}$ con $0 \leq a_i < p$ sono distinti. Formano un sottogruppo $C$ di ordine $p^p$ che lascia invariato ogni blocco. La permutazione $t$ porta il blocco $i$ nel blocco $i + 1$, ciclicamente, e $t c_i t^{-1} = c_{i+1}$, quindi $tCt^{-1} = C$. Le potenze $t^j$ con $0 < j < p$ spostano ogni blocco, quindi non stanno in $C$. Quindi le classi laterali $C, tC, \dots, t^{p-1}C$ sono distinte, e $C \langle t \rangle = \bigcup_j t^j C$ è un sottogruppo, poiché $t$ normalizza $C$ e $t^p = e$. Il suo ordine è $p \cdot p^p = p^{p+1}$, che per il punto 3 è l'ordine di un $p$-sottogruppo di Sylow.
:::

::: solution exr:syl-wielandt-general
1. $\binom{n}{p^j} = \frac{n}{p^j} \binom{n - 1}{p^j - 1}$, e $n/p^j = p^{k-j} m$. In $\binom{n - 1}{p^j - 1} = \prod_{i=1}^{p^j - 1} \frac{n - i}{i}$, il punto 2 dell'@exr:syl-binomial-proof mostra che $n - i$ e $i$ hanno la stessa più grande potenza di $p$, poiché $i < p^j \leq p^k$. Quindi il prodotto dei numeratori e il prodotto dei denominatori hanno la stessa più grande potenza di $p$, e $p$ non divide il loro quoziente.
2. Per il punto 1, $p^{k-j}$ divide $|X|$ ma $p^{k-j+1}$ non lo divide. Se $p^{k-j+1}$ dividesse la cardinalità di ogni orbita, dividerebbe $|X|$.
3. Sia $A$ in un'orbita così e sia $H$ il suo stabilizzatore. Allora $|G| = |G \cdot A| \, |H|$, e la potenza di $p$ in $|G \cdot A|$ è al più $p^{k-j}$, quindi $p^j$ divide $|H|$. Come nella dimostrazione del @thm:syl-first, $|H| \leq |A| = p^j$. Quindi $|H| = p^j$.
4. Per induzione su $k$; per $k = 0$ non c'è nulla da dimostrare. Sia $|P| = p^k$ con $k \geq 1$. Il suo centro non è $\{e\}$ (@prop:act-p-group-center), quindi per il teorema di Cauchy ha un elemento $z$ di ordine $p$, e $Z = \langle z \rangle$ è normale in $P$. Per $1 \leq j \leq k$, il gruppo $P/Z$ di ordine $p^{k-1}$ ha un sottogruppo di ordine $p^{j-1}$ per induzione, e la sua immagine inversa tramite $P \to P/Z$ è un sottogruppo di ordine $p^j$ per il @thm:hom-correspondence.
:::
