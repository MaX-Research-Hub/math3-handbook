---
title: Esercizi
source: content/A3-groups/07-products/exercises.md
source_hash: "fb5438ca"
translator: agent
reviewed_by: ""
---

::: exercise exr:sdp-orders {level=1}
1. Trova gli ordini di $(1, 1)$, $(2, 3)$ e $(3, 2)$ in $\mathbb{Z}/4 \times \mathbb{Z}/6$. Qual è l'ordine massimo di un elemento?
2. $\mathbb{Z}/2 \times \mathbb{Z}/4$ è ciclico? $\mathbb{Z}/4 \times \mathbb{Z}/9$ è ciclico?
3. Trova un elemento di ordine 6 in $S_3 \times \mathbb{Z}/2$.
:::

::: exercise exr:sdp-recognise {level=1}
Decidi se $G$ è il prodotto diretto interno di $H$ e $K$. Se non lo è, indica quale condizione della @def:sdp-internal-direct non è soddisfatta.

1. $G = \mathbb{Z}/10$, $H = \langle 2 \rangle$, $K = \langle 5 \rangle$.
2. $G = \mathbb{Z}/8$, $H = \langle 2 \rangle$, $K = \langle 4 \rangle$.
3. $G = S_3$, $H = A_3$, $K = \langle (1\ 2) \rangle$.
4. $G = V_4$ come gruppo di permutazioni di $\{1, 2, 3, 4\}$, $H = \langle (1\ 2)(3\ 4) \rangle$, $K = \langle (1\ 3)(2\ 4) \rangle$.
:::

::: exercise exr:sdp-small-semidirect {level=1}
L'elemento invertibile $2$ ha ordine 4 in $U(5)$, quindi $\varphi_h = \mu_{2^h}$ è un'azione di $\mathbb{Z}/4$ su $\mathbb{Z}/5$. In $G = \mathbb{Z}/5 \rtimes_\varphi \mathbb{Z}/4$:

1. calcola $(1, 1)(2, 1)$ e $(2, 1)(1, 1)$;
2. trova gli ordini di $(0, 1)$ e $(1, 1)$;
3. trova l'inverso di $(1, 1)$.
:::

::: exercise exr:sdp-split-or-not {level=1}
Decidi se l'estensione si spezza e, in caso affermativo, trova un complemento.

1. $\mathbb{Z}/6$ su $\langle 2 \rangle$.
2. $\mathbb{Z}/4 \times \mathbb{Z}/2$ su $\langle (1, 0) \rangle$.
3. $\mathbb{Z}/4 \times \mathbb{Z}/2$ su $\langle (2, 0) \rangle$.
4. $\mathbb{Z}/8$ su $\langle 4 \rangle$.
:::

::: exercise exr:sdp-units-16 {level=2}
1. Dimostra che $U(16) = \langle -1 \rangle \times \langle 5 \rangle$ come prodotto diretto interno, quindi $U(16) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$.
2. Usa il @cor:sdp-units-crt per dimostrare che anche $U(20) \cong \mathbb{Z}/2 \times \mathbb{Z}/4$.
3. È vero che $U(16) \cong U(15)$?
:::

::: exercise exr:sdp-dihedral-product {level=2}
Sia $n = 2m$ con $m \geq 3$ dispari. In $D_n$, sia $H = \langle r^2, s \rangle$ e $K = \{e, r^m\}$.

1. Dimostra che $H$ ha ordine $2m$ ed è isomorfo a $D_m$.
2. Dimostra che $H$ e $K$ sono normali e che $H \cap K = \{e\}$.
3. Concludi che $D_n \cong D_m \times \mathbb{Z}/2$. Perché l'argomento non funziona quando $m$ è pari?
:::

::: exercise exr:sdp-compute {level=2 compute=true}
Usa il pacchetto `products` per costruire $G = \mathbb{Z}/3 \rtimes \mathbb{Z}/4$, con il generatore di $\mathbb{Z}/4$ che agisce su $\mathbb{Z}/3$ tramite $x \mapsto -x$. L'azione è `Power(3, 4, 2)`.

1. Trova il numero di elementi di ciascun ordine in $G$ e l'ordine del centro.
2. Usa i conteggi per dimostrare che $G$ non è isomorfo a $\mathbb{Z}/12$, $\mathbb{Z}/6 \times \mathbb{Z}/2$, $D_6$ né $A_4$.
3. Dimostra a mano che $(0, 1)$ ha ordine 4 e che $(0, 2)$ è centrale.
:::

::: exercise exr:sdp-aut-v4 {level=2}
1. Dimostra che ogni automorfismo di $V_4 = \{e, a, b, c\}$ permuta $a$, $b$ e $c$, e che ogni permutazione di $a$, $b$ e $c$ determina un automorfismo. Concludi che $\operatorname{Aut}(V_4) \cong S_3$.
2. Usa il @chk:sdp-extensions per dimostrare che $S_4 \cong V_4 \rtimes_\varphi S_3$, dove $\varphi$ è questo isomorfismo.
:::

::: exercise exr:sdp-wreath-action {level=2}
Sia $G$ un gruppo che agisce su un insieme $X$, e sia $H \leq S_n$. Per $(g, \sigma) \in G \wr H$ e un punto $x$ nella copia $i$ di $X$, poni
$$ (g, \sigma) \cdot (i, x) = (\sigma(i), \ g_{\sigma(i)} \cdot x) . $$
1. Dimostra che questa è un'azione di $G \wr H$ sull'insieme $\{1, \dots, n\} \times X$.
2. Dimostra che l'azione è fedele quando l'azione di $G$ su $X$ è fedele.
3. Concludi che $\mathbb{Z}/2 \wr S_n$ si immerge in $S_{2n}$ e confronta con il test `TestHyperoctahedral`.
:::

::: exercise exr:sdp-normal-sylow {level=2}
Sia $P$ un $p$-sottogruppo di Sylow normale di un gruppo finito $G$, e supponi che $[G : P] = q^b$ per un primo $q \neq p$. Dimostra che ogni $q$-sottogruppo di Sylow di $G$ è un complemento di $P$. Applica il risultato a un gruppo di ordine $p^a q$ in cui il $p$-sottogruppo di Sylow è normale.
:::

::: exercise exr:sdp-cube-rotations {level=2}
Sia $R$ il sottogruppo di $B_3$ formato dalle matrici di determinante 1, cioè le rotazioni del cubo.

1. Dimostra che $-I$ appartiene al centro di $B_3$ e che $\det(-I) = -1$.
2. Dimostra che $B_3$ è il prodotto diretto interno di $R$ e $\{I, -I\}$.
3. Il gruppo delle rotazioni del cubo è isomorfo a $S_4$. Concludi che $B_3 \cong S_4 \times \mathbb{Z}/2$.
:::

::: exercise exr:sdp-rubik-positions {level=2}
Usa il risultato $G = K$ della @sec:sdp-wreath per decidere quali posizioni del cubo di Rubik sono raggiungibili dal cubo risolto. In ogni caso ogni cubetto non menzionato si trova nella sua posizione originale e non è ruotato.

1. Un angolo ruotato di $1$ e un altro angolo ruotato di $2$.
2. Tutti e dodici gli spigoli ribaltati.
3. Due angoli scambiati.
4. Due angoli scambiati e due spigoli scambiati.
:::

::: exercise exr:sdp-coprime-split {level=3}
Sia $G$ un gruppo abeliano di ordine $mn$ con $\gcd(m, n) = 1$. Sia $H = \{g \in G : g^m = e\}$ e $K = \{g \in G : g^n = e\}$.

1. Dimostra che $H$ e $K$ sono sottogruppi e che $H \cap K = \{e\}$.
2. Scrivi $1 = um + vn$ con interi $u$ e $v$. Dimostra che $g = g^{um} g^{vn}$ con $g^{um} \in K$ e $g^{vn} \in H$, quindi $G = HK$.
3. Usa il teorema di Cauchy per dimostrare che $|H| = m$ e $|K| = n$.
:::

::: exercise exr:sdp-projection {level=3}
Sia $G = N \rtimes_\varphi H$. Dimostra che le seguenti condizioni sono equivalenti.

1. L'azione $\varphi$ è banale: $\varphi_h$ è l'identità per ogni $h$.
2. Il sottogruppo $\{(e, h) : h \in H\}$ è normale in $G$.
3. L'applicazione $(n, h) \mapsto n$ è un omomorfismo da $G$ a $N$.

Concludi che $G$ è il prodotto diretto interno delle sue copie di $N$ e $H$ esattamente quando $\varphi$ è banale.
:::

::: exercise exr:sdp-eight-by-two {level=3}
Per $a \in U(8)$, sia $G_a = \mathbb{Z}/8 \rtimes \mathbb{Z}/2$ con $(n, h)(n', h') = (n + a^h n', h + h')$.

1. Dimostra che $(n, 1)^2 = ((1 + a) n, 0)$.
2. Conta gli elementi di ordine 2 in $G_a$ per $a = 1, 3, 5, 7$.
3. Trova il centro di $G_a$ per $a = 1, 3, 5, 7$.
4. Concludi che i quattro gruppi sono a due a due non isomorfi.
:::

::: exercise exr:sdp-many-factors {level=3}
Siano $H_1, \dots, H_k$ sottogruppi normali di $G$ con $G = H_1 H_2 \cdots H_k$, e supponi che per ogni $i$
$$ H_i \cap H_1 \cdots H_{i-1} H_{i+1} \cdots H_k = \{e\} . $$
Dimostra che $(h_1, \dots, h_k) \mapsto h_1 h_2 \cdots h_k$ è un isomorfismo da $H_1 \times \dots \times H_k$ a $G$. Mostra con un esempio in $V_4$ che la condizione $H_i \cap H_j = \{e\}$ per ogni $i \neq j$ non è sufficiente.
:::

::: exercise exr:sdp-sylow-symmetric {level=3}
In $S_9$, sia $a = (1\ 2\ 3)$, $b = (4\ 5\ 6)$, $c = (7\ 8\ 9)$ e $d = (1\ 4\ 7)(2\ 5\ 8)(3\ 6\ 9)$, e sia $P = \langle a, b, c, d \rangle$.

1. Dimostra che $d a d^{-1} = b$ e $d b d^{-1} = c$, e che $P \cong \mathbb{Z}/3 \wr \mathbb{Z}/3$.
2. Dimostra che $|P| = 81$ e che $P$ è un 3-sottogruppo di Sylow di $S_9$.
3. Dimostra che $ad$ è un 9-ciclo.
4. Dimostra che il centro di $P$ è $\langle abc \rangle$, di ordine 3.
:::

::: exercise exr:sdp-order-eight {level=3}
Sia $G$ un gruppo di ordine 8. Dimostra che $G$ è isomorfo a uno tra $\mathbb{Z}/8$, $\mathbb{Z}/4 \times \mathbb{Z}/2$, $(\mathbb{Z}/2)^3$, $D_4$ e $Q_8$, come segue.

1. Se $G$ ha un elemento di ordine 8, è ciclico. Se ogni elemento diverso da $e$ ha ordine 2, dimostra che $G$ è abeliano e che $G \cong (\mathbb{Z}/2)^3$.
2. Altrimenti sia $a$ di ordine 4 e sia $b \notin \langle a \rangle$. Dimostra che $b a b^{-1} \in \{a, a^{-1}\}$ e che $b^2 \in \{e, a^2\}$.
3. Identifica $G$ in ciascuno dei quattro casi. Nel caso $b a b^{-1} = a$ e $b^2 = a^2$, sostituisci $b$ con $ab$.
:::

::: exercise exr:sdp-schur-zassenhaus-abelian {level=4 source=rotman1995}
Dimostra il teorema di Schur-Zassenhaus quando $N$ è abeliano. Sia $|N| = m$ e $[G : N] = k$ con $\gcd(m, k) = 1$. Un trasversale è un insieme $S$ con esattamente un elemento $s_Q$ in ogni classe laterale $Q$ di $N$. Per i trasversali $S$ e $T$, poni $d(S, T) = \prod_Q s_Q t_Q^{-1}$, un prodotto in $N$.

1. Dimostra che $d(S, T) \, d(T, U) = d(S, U)$, e che $d(nS, S) = n^k$ per $n \in N$.
2. Chiama $S$ e $T$ equivalenti quando $d(S, T) = e$. Dimostra che $G$ agisce sulle classi per moltiplicazione a sinistra, usando $d(gS, gT) = g \, d(S, T) \, g^{-1}$.
3. Usa $\gcd(m, k) = 1$ per dimostrare che $N$ agisce sulle classi liberamente e transitivamente.
4. Dimostra che lo stabilizzatore di una classe è un complemento di $N$.
:::

::: exercise exr:sdp-order-twelve {level=4 source=dummitfoote2004}
Dimostra che esistono esattamente cinque gruppi di ordine 12 a meno di isomorfismo.

1. Se il 3-sottogruppo di Sylow è normale, usa l'@ex:sdp-order-12 e dimostra che i quattro gruppi trovati lì sono distinti.
2. Se non lo è, dimostra che ci sono quattro 3-sottogruppi di Sylow, che gli elementi esterni a essi formano un 2-sottogruppo di Sylow normale $V$, che $G \cong V \rtimes \mathbb{Z}/3$ con un'azione non banale, e che $V \cong V_4$.
3. Dimostra che tutte le azioni non banali di $\mathbb{Z}/3$ su $V_4$ danno gruppi isomorfi, e che $A_4$ è uno di essi.
:::

::: exercise exr:sdp-sylow-iterated {level=4 source=kaloujnine1948}
Sia $p$ un numero primo. Poni $P_1 = \langle (1\ 2\ \cdots\ p) \rangle \leq S_p$, e sia $P_k = P_{k-1} \wr \mathbb{Z}/p$ che agisce su $p$ blocchi di $p^{k-1}$ punti, come nell'@exr:sdp-wreath-action.

1. Dimostra che $|P_k| = p^{1 + p + \dots + p^{k-1}}$.
2. Dimostra che la più grande potenza di $p$ che divide $(p^k)!$ è $p^{1 + p + \dots + p^{k-1}}$, e concludi che $P_k$ è un $p$-sottogruppo di Sylow di $S_{p^k}$.
3. Scrivi $n = a_0 + a_1 p + \dots + a_r p^r$ in base $p$. Dimostra che un prodotto di $a_i$ copie di $P_i$ per ogni $i$, su insiemi di punti disgiunti, è un $p$-sottogruppo di Sylow di $S_n$. Qui $P_0$ è il gruppo banale su un punto.
:::
