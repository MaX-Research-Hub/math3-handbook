---
title: Soluzioni
source: content/A3-groups/10-solvable-nilpotent/solutions.md
source_hash: "fe6c9037"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:solv-solvable
1. In $D_4$ il sottogruppo dei commutatori è $\{e, r^2\}$, che è abeliano, quindi la serie derivata è $D_4 \supseteq \{e, r^2\} \supseteq \{e\}$. In $\mathbb{Z}/2 \times S_3$ i commutatori si calcolano in ciascuna coordinata, quindi il sottogruppo dei commutatori è $\{0\} \times A_3$, e la serie derivata ha ordini $12, 3, 1$.
2. $A_4$ è risolubile con serie derivata $12, 4, 1$, e $\mathbb{Z}/5$ è abeliano, quindi $A_4 \times \mathbb{Z}/5$ è risolubile (@cor:solv-product). Il gruppo $A_5 \times \mathbb{Z}/2$ non è risolubile, poiché contiene una copia di $A_5$ e $A_5' = A_5$.
3. Questa è la @prop:solv-derived-criterion. Se $G^{(i)} \subseteq G_i$, allora $G^{(i+1)} \subseteq G_i'$, e $G_i' \subseteq G_{i+1}$ poiché $G_i/G_{i+1}$ è abeliano.
:::

::: answer chk:solv-closure
1. $S_4$ è risolubile, quindi ciascun suo sottogruppo è risolubile per il punto 1 del @thm:solv-closure.
2. Per $n \geq 5$ le permutazioni pari di $1, \dots, 5$ formano una copia di $A_5$ dentro $S_n$. Se $S_n$ fosse risolubile, questa copia sarebbe risolubile per il punto 1.
3. $75 = 5^2 \cdot 3$ è della forma $p^2 q$, quindi si applica il @cor:solv-pq.
:::

::: answer chk:solv-galois
1. Prendi $p = 3$. Divide $-6$ e $3$, non divide il coefficiente direttivo 1, e $9$ non divide $3$.
2. La derivata $5x^4 - 6$ si annulla in $x = \pm (6/5)^{1/4} \approx \pm 1{,}0466$. I valori in quei punti sono circa $8{,}02 > 0$ e $-2{,}02 < 0$. Come $x^5 - 4x + 2$, il polinomio ha tre radici reali.
3. Il gruppo di Galois è un sottogruppo di $S_4$. Poiché $S_4$ è risolubile, lo è anche ciascun suo sottogruppo (@thm:solv-closure).
:::

::: answer chk:solv-nilpotent
1. La serie centrale inferiore è $D_4 \supseteq \{e, r^2\} \supseteq \{e\}$. La serie centrale superiore è $\{e\} \subseteq \{e, r^2\} \subseteq D_4$, poiché $D_4/\{e, r^2\}$ ha ordine 4 ed è abeliano.
2. $\gamma_2 = S_4' = A_4$. Il sottogruppo $\gamma_3 = [S_4, A_4]$ è normale in $S_4$ e contenuto in $A_4$. Contiene il 3-ciclo $[(1\ 2), (1\ 2\ 3)]$, quindi contiene tutti i 3-cicli, che sono coniugati in $S_4$, e $\gamma_3 = A_4$. La serie non raggiunge mai $\{e\}$, quindi $S_4$ non è nilpotente.
3. $16 = 2^4$, quindi $D_{16}$ ha classe 4 per l'@ex:solv-dihedral.
:::

::: answer chk:solv-finite-nilpotent
1. No. I sottogruppi $\mathbb{Z}/4 \times \langle \tau \rangle$ per le tre trasposizioni $\tau$ di $S_3$ sono tre 2-sottogruppi di Sylow distinti, quindi non sono normali.
2. Per il @thm:solv-finite-nilpotent, $G \cong P_3 \times P_5$ con $|P_3| = 9$ e $|P_5| = 5$. Entrambi sono abeliani (@cor:act-order-p-squared), quindi $G$ è abeliano.
3. $(1\ 2)$ di ordine 2 e $(1\ 2\ 3)$ di ordine 3. I loro due prodotti in $S_4$ sono le trasposizioni, diverse tra loro, $(1\ 3)$ e $(2\ 3)$.
:::

::: answer chk:solv-outlook
1. $100 = 2^2 \cdot 5^2$ per Burnside, $105 = 3 \cdot 5 \cdot 7$ per Feit-Thompson, e $225 = 3^2 \cdot 5^2$ per entrambi. L'ordine $120 = 2^3 \cdot 3 \cdot 5$ non è coperto, e $S_5$ ha questo ordine e non è risolubile.
2. Un gruppo semplice non abeliano non è risolubile (@lem:solv-simple). Per Feit-Thompson il suo ordine è pari, e per Burnside ha almeno tre fattori primi distinti.
3. $60 = 2^2 \cdot 3 \cdot 5$ è pari e ha tre fattori primi distinti, quindi nessuno dei due teoremi si applica.
:::

## Esercizi

::: solution exr:solv-derived-small
$S_3' = A_3$, poiché $S_3/A_3$ è abeliano e $S_3$ no, e $A_3' = \{e\}$: ordini $6, 3, 1$. Per $D_4$ e $Q_8$ il sottogruppo dei commutatori è il centro, di ordine 2: ordini $8, 2, 1$. Tutti e tre hanno lunghezza derivata 2.
:::

::: solution exr:solv-which-solvable
1. Risolubile, come prodotto di gruppi risolubili (@cor:solv-product).
2. Non risolubile: contiene $\{e\} \times A_5$, e $A_5$ non è risolubile.
3. Risolubile, come ogni gruppo diedrale.
4. Risolubile: $\mathrm{GL}_2(\mathbb{F}_2)$ ha ordine 6 ed è isomorfo a $S_3$.
5. Non risolubile: $A_6$ è semplice e non abeliano, quindi $A_6' = A_6$ (@thm:solv-sn).
:::

::: solution exr:solv-central-d4
Vedi il @chk:solv-nilpotent. La serie inferiore $D_4 \supseteq \{e, r^2\} \supseteq \{e\}$ e la serie superiore $\{e\} \subseteq \{e, r^2\} \subseteq D_4$ usano gli stessi tre sottogruppi, e la classe è 2.
:::

::: solution exr:solv-abelian-class
La classe è al più 1 esattamente quando $\gamma_2 = G' = \{e\}$, cioè quando $G$ è abeliano. La classe è 0 esattamente quando $\gamma_1 = G = \{e\}$, quindi solo il gruppo banale ha classe 0.
:::

::: solution exr:solv-dihedral
Per i calcoli che precedono l'@ex:solv-dihedral, ogni commutatore di $D_n$ è una potenza di $r^2$, e $[r, s] = r^2$. Quindi $D_n' = \langle r^2 \rangle$. Per $n$ dispari, $r^2$ genera $\langle r \rangle$, e $|D_n'| = n$. Per $n$ pari, $|D_n'| = n/2$. Il gruppo $D_n'$ è ciclico, quindi $D_n'' = \{e\}$. Poiché $D_n$ non è abeliano per $n \geq 3$, $D_n' \neq \{e\}$, e la lunghezza derivata è 2.
:::

::: solution exr:solv-p2q
1. $12 = 2^2 \cdot 3$, $18 = 3^2 \cdot 2$, $20 = 2^2 \cdot 5$ e $45 = 3^2 \cdot 5$ hanno tutti la forma $p^2 q$.
2. In $\mathbb{Z}/12$ ogni sottogruppo è normale. In $D_6$ il 3-sottogruppo di Sylow $\langle r^2 \rangle$ è normale, e ci sono tre 2-sottogruppi di Sylow. In $A_4$ il 2-sottogruppo di Sylow $V$ è normale, e ci sono quattro 3-sottogruppi di Sylow.
:::

::: solution exr:solv-s4-series
1. Una trasposizione è la propria inversa, quindi $[(1\ 2), (1\ 3)] = ((1\ 2)(1\ 3))^2$. Il prodotto $(1\ 2)(1\ 3)$ è un 3-ciclo, e lo è anche il suo quadrato. Un coniugato di un commutatore è un commutatore, e tutti i 3-cicli sono coniugati in $S_4$, quindi $S_4'$ contiene tutti i 3-cicli. Questi generano $A_4$ (@prop:alt-three-cycles-generate), quindi $A_4 \subseteq S_4'$. Poiché $S_4/A_4$ è abeliano, $S_4' \subseteq A_4$.
2. Il commutatore di due permutazioni pari è pari, e un breve calcolo mostra che $[(1\ 2\ 3), (1\ 2\ 4)]$ è un prodotto di due trasposizioni disgiunte. Poiché $A_4/V$ ha ordine 3 ed è abeliano, $A_4' \subseteq V$. Per il @lem:solv-derived-normal applicato al coniugio per elementi di $S_4$, $A_4'$ è normale in $S_4$, quindi contiene tutti e tre i prodotti di due trasposizioni disgiunte. Quindi $A_4' = V$.
:::

::: solution exr:solv-heisenberg-class
1. Per induzione: $(na, nb + \binom{n}{2} ac, nc)(a, b, c) = ((n+1)a, (n+1)b + (\binom{n}{2} + n) ac, (n+1)c)$, e $\binom{n}{2} + n = \binom{n+1}{2}$.
2. Per $n = p$ dispari, $p$ divide $\binom{p}{2} = p(p-1)/2$, quindi $x^p = e$ per ogni $x$.
3. In $H_2$, $(1, 0, 1)^2 = (0, 1, 0) \neq e$, quindi $(1, 0, 1)$ ha ordine 4. Gli elementi di ordine 4 sono $(1, b, 1)$, due di essi. Un gruppo di ordine 8 non abeliano con esattamente due elementi di ordine 4 è $D_4$, poiché $Q_8$ ne ha sei.
:::

::: solution exr:solv-upper-d8
1. $r^j$ commuta con $s$ esattamente quando $r^{2j} = e$, cioè quando $j = 0$ o $j = 4$. Nessuna riflessione è centrale, poiché $r \, r^j s = r^{j+1} s$ e $r^j s \, r = r^{j-1} s$ sono diversi.
2. $D_8/\{e, r^4\}$ è un gruppo diedrale di ordine 8 con centro generato dall'immagine di $r^2$, quindi $Z_2 = \langle r^2 \rangle$, di ordine 4. Il quoziente $D_8/\langle r^2 \rangle$ ha ordine 4, quindi è abeliano, e $Z_3 = D_8$.
3. La serie inferiore è $D_8 \supseteq \langle r^2 \rangle \supseteq \langle r^4 \rangle \supseteq \{e\}$. Le due serie usano gli stessi sottogruppi in ordine opposto.
:::

::: solution exr:solv-generate-s5
1. Sia $\tau = (a\ b)$. Una qualche potenza $\sigma^k$ con $1 \leq k \leq 4$ manda $a$ in $b$. Poiché 5 è primo, $\sigma^k$ è ancora un 5-ciclo. Numera i punti in modo che $\sigma^k = (1\ 2\ 3\ 4\ 5)$ e $a = 1$, $b = 2$.
2. Per l'@exr:alt-two-generators, $(1\ 2)$ e $(1\ 2\ 3\ 4\ 5)$ generano $S_5$, ed entrambi appartengono a $\langle \sigma, \tau \rangle$.
3. L'unica potenza di $(1\ 2\ 3\ 4)$ che manda 1 in 3 è $(1\ 3)(2\ 4)$, che non è un 4-ciclo. Il punto 1 non funziona perché 4 non è primo. Le due permutazioni generano il gruppo diedrale del quadrato con vertici $1, 2, 3, 4$, di ordine 8.
:::

::: solution exr:solv-compute
1. Il gruppo ha ordine 20, la serie derivata $20, 5, 1$ e la serie centrale inferiore $20, 5$, poi l'ordine resta 5. È risolubile e non nilpotente.
2. Il gruppo ha ordine 21, la serie derivata $21, 7, 1$ e la serie centrale inferiore $21, 7$. È risolubile e non nilpotente.
3. Il programma dà ordine 60 e la serie derivata $60$ con $G' = G$. Il gruppo è $A_5$, poiché consiste di permutazioni pari di cinque punti e ha ordine 60.
:::

::: solution exr:solv-series-proof
1. $H \cap G_{i+1} = (H \cap G_i) \cap G_{i+1}$, e $G_{i+1}$ è normale in $G_i$, quindi è normale in $H \cap G_i$. L'applicazione $H \cap G_i \to G_i/G_{i+1}$, $x \mapsto x G_{i+1}$, è un omomorfismo con nucleo $H \cap G_{i+1}$. Per il primo teorema di isomorfismo, $(H \cap G_i)/(H \cap G_{i+1})$ è isomorfo alla sua immagine, un sottogruppo di un gruppo abeliano.
2. $G_i N$ è un sottogruppo poiché $N$ è normale. Per $g \in G_i$, $g G_{i+1} N g^{-1} = G_{i+1} N$, e gli elementi di $N$ appartengono a $G_{i+1}N$, quindi $G_{i+1}N$ è normale in $G_i N$. Per i teoremi di corrispondenza e di isomorfismo, $(G_i N/N)/(G_{i+1}N/N) \cong G_i N / G_{i+1} N$. L'applicazione $G_i \to G_i N/G_{i+1} N$, $g \mapsto g G_{i+1} N$, è suriettiva e contiene $G_{i+1}$ nel suo nucleo, quindi il fattore è un quoziente di $G_i/G_{i+1}$ ed è abeliano.
:::

::: solution exr:solv-order-p-cubed
1. $Z(G) \neq \{e\}$ per la @prop:act-p-group-center, e $Z(G) \neq G$. Se $|Z(G)| = p^2$, allora $G/Z(G)$ ha ordine $p$ ed è ciclico, e $G$ sarebbe abeliano (@exr:hom-center-cyclic-quotient). Quindi $|Z(G)| = p$.
2. $G/Z(G)$ ha ordine $p^2$, quindi è abeliano (@cor:act-order-p-squared), e $G' \subseteq Z(G)$. Poiché $G$ non è abeliano, $G' \neq \{e\}$, quindi $G' = Z(G)$. Allora $\gamma_2 = Z(G)$ e $\gamma_3 = [G, Z(G)] = \{e\}$, e la classe è 2.
3. In $D_4$ e $Q_8$ il centro e il sottogruppo dei commutatori coincidono come sottogruppo di ordine 2. In $H_p$ entrambi sono $\{(0, b, 0)\}$, di ordine $p$.
:::

::: solution exr:solv-maximal-normal
1. $M \subsetneq N_G(M)$, e nessun sottogruppo sta strettamente tra $M$ e $G$, quindi $N_G(M) = G$.
2. Per il teorema di corrispondenza, i sottogruppi di $G/M$ sono le immagini dei sottogruppi compresi tra $M$ e $G$, quindi $G/M$ ha solo due sottogruppi. Ogni elemento diverso dall'identità genera $G/M$, quindi è ciclico, e un gruppo ciclico con esattamente due sottogruppi ha ordine primo (@thm:cos-cyclic-subgroups).
3. $\langle (1\ 2) \rangle$ ha indice 3 in $S_3$, quindi è massimale, e non è normale.
:::

::: solution exr:solv-every-order
Scrivi $|G| = p_1^{a_1} \cdots p_k^{a_k}$ e $d = p_1^{e_1} \cdots p_k^{e_k}$ con $e_j \leq a_j$. Per la @prop:jh-p-group-series, il sottogruppo di Sylow $P_j$ ha un sottogruppo $Q_j$ di ordine $p_j^{e_j}$. Sotto l'isomorfismo $G \cong P_1 \times \dots \times P_k$ del @thm:solv-finite-nilpotent, $Q_1 \times \dots \times Q_k$ è un sottogruppo di ordine $d$. Il gruppo $A_4$ non ha alcun sottogruppo di ordine 6 (@prop:cos-a4-no-six).
:::

::: solution exr:solv-below-sixty
1. I prodotti di tre primi distinti sono $30 = 2 \cdot 3 \cdot 5$, $42 = 2 \cdot 3 \cdot 7$, poi $66$ e successivi, e $2^2 \cdot 3 \cdot 5 = 60$. Quindi gli ordini sono 30 e 42.
2. $n_3$ divide 10 ed è $1 \bmod 3$, quindi $n_3 \in \{1, 10\}$, e $n_5 \in \{1, 6\}$. Se $n_3 = 10$ e $n_5 = 6$, allora $G$ ha $20$ elementi di ordine 3 e $24$ di ordine 5, più di 30. Quindi qualche sottogruppo di Sylow $N$ è normale, di ordine 3 o 5. Allora $G/N$ ha ordine 10 o 6, quindi è risolubile (@cor:solv-pq), e $G$ è risolubile (@thm:solv-closure).
3. $n_7$ divide 6 ed è $1 \bmod 7$, quindi $n_7 = 1$. Il sottogruppo normale di ordine 7 ha un quoziente di ordine 6, e $G$ è risolubile.
4. Un ordine inferiore a 60 è 1, una potenza di un primo, un prodotto $p^a q^b$, 30 o 42. I gruppi di ordine potenza di un primo sono nilpotenti, quindi risolubili. Burnside copre $p^a q^b$, e i punti 2 e 3 coprono 30 e 42.
:::

::: solution exr:solv-burnside-proof
1. Il centralizzatore di $z$ contiene $Q$, quindi il numero $[G : C_G(z)]$ degli elementi della classe di $z$ divide $[G : Q] = p^a$.
2. Se la classe ha un solo elemento, $z \in Z(G)$, quindi $Z(G) \neq \{e\}$. O $Z(G) \neq G$ è un sottogruppo normale diverso da $\{e\}$ e $G$, oppure $G$ è abeliano di ordine non primo. In entrambi i casi $G$ non è semplice. Se la classe ha $p^k > 1$ elementi, il lemma si applica.
3. Induzione su $|G|$. Se $a = 0$ o $b = 0$, $G$ è un $p$-gruppo o un $q$-gruppo ed è nilpotente, quindi risolubile. Altrimenti $G$ non è semplice per il punto 2, quindi ha un sottogruppo normale $N$ diverso da $\{e\}$ e $G$. Sia $N$ sia $G/N$ hanno ordini minori della forma $p^{a'} q^{b'}$, quindi sono risolubili per induzione, e $G$ è risolubile per il punto 3 del @thm:solv-closure.
:::

::: solution exr:solv-hall
1. $A_4 \times \{0\}$ ha ordine 12, $\langle (1\ 2\ 3) \rangle \times \mathbb{Z}/5$ ha ordine 15, e $V \times \mathbb{Z}/5$ ha ordine 20.
2. L'azione sulle tre classi laterali dà un omomorfismo $A_5 \to S_3$. Il suo nucleo è normale. L'immagine ha al più 6 elementi, quindi il nucleo non è $\{e\}$. L'azione è transitiva, quindi l'immagine non è banale, e il nucleo non è $A_5$. Questo contraddice il @thm:alt-a5-simple.
3. Un sottogruppo di ordine 15 ha indice 4, e l'azione sulle sue classi laterali dà $A_5 \to S_4$ con un nucleo di ordine almeno $60/24 > 1$ e immagine non banale. Il teorema di Hall richiede un gruppo risolubile, e $A_5$ non è risolubile.
:::

::: solution exr:solv-twice-odd
1. Per il teorema di Cauchy (@thm:act-cauchy) $G$ ha un elemento $t$ di ordine 2. La moltiplicazione a sinistra per $t$ non ha punti fissi, poiché $tx = x$ dà $t = e$, ed ha ordine 2. Quindi scompone i $2m$ elementi in $m$ coppie $\{x, tx\}$, ed è un prodotto di $m$ trasposizioni disgiunte.
2. Poiché $m$ è dispari, $t$ agisce come una permutazione dispari. Il segno dell'azione è un omomorfismo $G \to \{\pm 1\}$ che è suriettivo, e il suo nucleo è un sottogruppo normale di indice 2, di ordine $m$.
3. Il nucleo ha ordine dispari $m$, quindi è risolubile per il @thm:solv-feit-thompson. Il quoziente ha ordine 2. Per il punto 3 del @thm:solv-closure, $G$ è risolubile.
:::
