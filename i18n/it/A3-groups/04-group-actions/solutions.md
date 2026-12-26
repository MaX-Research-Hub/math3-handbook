---
title: Soluzioni
source: content/A3-groups/04-group-actions/solutions.md
source_hash: "bdfac493"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:act-actions
1. In generale no. Si ha $g \cdot (h \cdot x) = g^{-1}h^{-1}x = (hg)^{-1}x$, mentre $(gh) \cdot x = (gh)^{-1} x = h^{-1}g^{-1}x$. I due coincidono per ogni $g$ e $h$ solo quando $G$ è abeliano.
2. $0 \cdot x = x$, e $j \cdot (k \cdot x) = x + k + j = (j + k) \cdot x$. Solo $k = 0$ fissa ogni $x$, quindi il nucleo è $\{0\}$.
3. $r \mapsto (1\ 2\ 3\ 4)$ e $s \mapsto (2\ 4)$.
4. Le diagonali sono $\{1, 3\}$ e $\{2, 4\}$. La rotazione $r$ le scambia, mentre $r^2$, $s = (2\ 4)$ e $r^2 s = (1\ 3)$ lasciano ciascuna invariata. Quindi il nucleo è $\{e, r^2, s, r^2 s\}$, di ordine 4.
:::

::: answer chk:act-orbits
1. $\{1, 3\}$, $\{2, 4, 5\}$ e $\{6\}$.
2. Ciascuna delle due riflessioni diagonali fissa due vertici opposti, quindi $G_1 = \{e, s\}$ con $s = (2\ 4)$, e $G_2 = \{e, r^2 s\}$ con $r^2 s = (1\ 3)$. Poiché $r \cdot 1 = 2$, il punto 2 dice che $G_2 = r G_1 r^{-1} = \{e, rsr^{-1}\}$, e infatti $rsr^{-1} = r^2 s$.
3. Sì: le potenze di $r$ portano già 1 in ogni vertice. L'azione di $\langle r^2 \rangle$ non è transitiva; le sue orbite sono $\{1, 3\}$ e $\{2, 4\}$.
:::

::: answer chk:act-orbit-stabilizer
1. $12/4 = 3$.
2. L'orbita è l'insieme di tutti e 3 gli assi, poiché i quarti di giro attorno agli altri assi portano l'asse verticale su ciascuno di quelli orizzontali. Lo stabilizzatore ha le 4 rotazioni attorno all'asse verticale, i 2 mezzi giri attorno agli assi orizzontali per le facce e i 2 mezzi giri attorno agli assi orizzontali per gli spigoli, quindi 8 elementi, e $24 = 3 \cdot 8$.
3. No. L'orbita avrebbe 6 punti, e 6 non divide 8 (@cor:act-orbit-divides).
:::

::: answer chk:act-cayley
1. Aggiungere 2 manda $0, 1, 2, 3$ in $2, 3, 0, 1$, quindi è $(1\ 3)(2\ 4)$.
2. Il nucleo è l'intersezione dei coniugati di $H$. Sono $\langle (1\ 2) \rangle$, $\langle (1\ 3) \rangle$ e $\langle (2\ 3) \rangle$, che si intersecano in $\{e\}$. Quindi l'azione è fedele, e $S_3$ agisce sulle sue tre classi laterali come tutto $S_3$.
3. L'indice 2 è il più piccolo primo che divide 10, quindi si applica il @cor:act-smallest-prime-index (oppure la @prop:hom-index-two). Un sottogruppo di indice 5 ha ordine 2, e in $D_5$ il sottogruppo $\{e, s\}$ non è normale, poiché $rsr^{-1} = r^2 s \neq s$.
:::

::: answer chk:act-class-equation
1. $Z(Q_8) = \{1, -1\}$, e le altre classi sono $\{i, -i\}$, $\{j, -j\}$ e $\{k, -k\}$. Quindi $8 = 2 + 2 + 2 + 2$.
2. $C_{D_4}(s) = \{e, r^2, s, r^2 s\}$, di indice 2, e la classe di $s$ è $\{s, r^2 s\}$.
3. No. Allora $G/Z(G)$ avrebbe ordine 3, quindi sarebbe ciclico, e $G$ sarebbe abeliano (@exr:hom-center-cyclic-quotient). Ma allora $Z(G) = G$ avrebbe ordine 27.
4. La dimensione di ogni classe divide l'ordine del gruppo, per la @prop:act-class-size, e 3 non divide 10.
:::

::: answer chk:act-counting
1. $(16 + 2 + 4 + 2)/4 = 6$. È lo stesso conteggio della griglia, poiché un quarto di giro della griglia sposta le quattro caselle in un 4-ciclo, come la rotazione di una collana.
2. $(81 + 3 + 9 + 3)/4 = 96/4 = 24$.
3. L'identità ha 4 cicli sulle facce. Le 8 rotazioni di un terzo di giro attorno a un asse passante per un vertice e la faccia opposta hanno 2 cicli. I 3 mezzi giri attorno ad assi passanti per i punti medi di spigoli opposti hanno 2 cicli. Quindi il conteggio è $(16 + 8 \cdot 4 + 3 \cdot 4)/12 = 60/12 = 5$: il numero di facce rosse, da 0 a 4, determina la colorazione.
:::

::: answer chk:act-cauchy
1. Sì, per il teorema di Cauchy, poiché 7 divide 35. Il teorema di Cauchy non decide la questione per 35, che non è primo. Il Capitolo 5 mostra che ogni gruppo di ordine 35 è ciclico, quindi la risposta è sì.
2. Un'orbita di 2 elementi è $\{(a, a^{-1}), (a^{-1}, a)\}$ per un elemento $a$ con $a \neq a^{-1}$, cioè un elemento di ordine maggiore di 2.
3. Un numero dispari, poiché il conteggio è congruo a $-1$ modulo 2. Il gruppo ciclico $\mathbb{Z}/10$ ha 1 elemento di ordine 2, e $D_5$ ne ha 5.
:::

## Esercizi

::: solution exr:act-orbits-examples
1. Le orbite sono $\{1, 2, 3\}$, $\{4, 5\}$ e $\{6\}$. Il gruppo ha ordine 6, e $g^k$ fissa 1 esattamente quando $3 \mid k$, quindi lo stabilizzatore è $\{e, g^3\} = \{e, (4\ 5)\}$. Allora $6 = 3 \cdot 2$.
2. Le orbite sono le circonferenze centrate nell'origine e l'origine stessa. Lo stabilizzatore di $(1, 0)$ è solo l'identità.
3. Le orbite sono $\{0\}$ e $\mathbb{R}^2 \setminus \{0\}$. Lo stabilizzatore di $(1, 0)$ è l'insieme delle matrici invertibili $\begin{pmatrix} 1 & b \\ 0 & d \end{pmatrix}$ con $d \neq 0$.
4. Un'orbita, tutti e quattro i lati. Lo stabilizzatore del lato superiore è formato dall'identità e dalla riflessione rispetto all'asse verticale, e $8 = 4 \cdot 2$.
:::

::: solution exr:act-classes-d4
$C_{D_4}(r) = \langle r \rangle$, di indice 2; la classe di $r$ è $\{r, r^3\}$. $C_{D_4}(r^2) = D_4$, di indice 1, poiché $r^2$ è nel centro. $C_{D_4}(s) = \{e, r^2, s, r^2 s\}$, di indice 2; la classe di $s$ è $\{s, r^2 s\}$.
:::

::: solution exr:act-tetrahedron
Sui vertici: l'orbita ha 4 punti. Lo stabilizzatore di un vertice è formato dalle 3 rotazioni attorno all'asse passante per quel vertice e per il centro della faccia opposta, quindi l'ordine è $4 \cdot 3 = 12$. Sulle facce il conteggio è lo stesso, con i medesimi assi. Sugli spigoli: l'orbita ha 6 punti. Lo stabilizzatore di uno spigolo è formato dall'identità e dal mezzo giro attorno all'asse passante per il suo punto medio e per il punto medio dello spigolo opposto. Quindi l'ordine è $6 \cdot 2 = 12$.
:::

::: solution exr:act-check-action
1. Un'azione: $eA = A$ e $g(hA) = (gh)A$.
2. Un'azione, come nel @pit:act-right-multiplication.
3. Un'azione: $0$ non sposta nulla, e spostarsi di $t$ e poi di $s$ sposta di $s + t$.
4. Un'azione: $s \cdot (t \cdot (x, y)) = (x + ty + sy, y) = (s + t) \cdot (x, y)$. Ogni $t$ agisce come una trasvezione.
5. Un'azione, poiché $a^2 b^2 x = (ab)^2 x$ e $1^2 x = x$. Non è fedele: $-1$ agisce come l'identità, e il nucleo è $\{1, -1\}$.
:::

::: solution exr:act-necklaces-count
$N(5, 3) = (3^5 + 4 \cdot 3)/5 = 255/5 = 51$, che è la formula per i numeri primi $(k^p + (p - 1)k)/p$. $N(6, 3) = (3^6 + 3 + 3^2 + 3^3 + 3^2 + 3)/6 = 780/6 = 130$.
:::

::: solution exr:act-cube-faces
1. Una rotazione diversa dall'identità sposta qualche faccia, quindi non fissa nessuna colorazione con sei colori diversi. Burnside dà $6!/24 = 720/24 = 30$.
2. L'identità fissa $\binom{6}{3} = 20$ colorazioni. Una colorazione fissa è unione di cicli, con 3 facce in totale. I quarti di giro hanno cicli di lunghezze $1, 1, 4$: nessuna. I mezzi giri attorno agli assi per le facce hanno $1, 1, 2, 2$: 4 ciascuno, 12 in totale. I giri attorno agli assi per gli spigoli hanno $3, 3$: 2 ciascuno, 16 in totale. I mezzi giri attorno agli assi per gli spigoli hanno $2, 2, 2$: nessuna. Quindi il conteggio è $(20 + 12 + 16)/24 = 2$: o le tre facce rosse si incontrano in un vertice, oppure due di esse sono opposte.
:::

::: solution exr:act-normalizers-s4
$N(\langle (1\ 2\ 3) \rangle)$ è il gruppo delle permutazioni di $\{1, 2, 3\}$, di ordine 6, quindi ci sono $24/6 = 4$ coniugati, che contengono gli 8 3-cicli, due ciascuno. $N(\langle (1\ 2\ 3\ 4) \rangle)$ è la copia di $D_4$ generata da $(1\ 2\ 3\ 4)$ e $(1\ 3)$, di ordine 8, quindi ci sono 3 coniugati, che contengono i 6 4-cicli. $C((1\ 2)) = \{e, (1\ 2), (3\ 4), (1\ 2)(3\ 4)\}$, di ordine 4, quindi ci sono $24/4 = 6$ coniugati di $\langle (1\ 2) \rangle$, una per ogni trasposizione. Per un sottogruppo di ordine 2 il normalizzatore è il centralizzatore del suo generatore.
:::

::: solution exr:act-order-p-cubed
1. Per la @prop:act-p-group-center, $|Z(G)|$ è $p$, $p^2$ o $p^3$. Non è $p^3$, poiché $G$ non è abeliano. Se fosse $p^2$, allora $G/Z(G)$ avrebbe ordine $p$ e sarebbe ciclico, e $G$ sarebbe abeliano per l'@exr:hom-center-cyclic-quotient.
2. $G/Z(G)$ ha ordine $p^2$, quindi è abeliano per il @cor:act-order-p-squared, e non è ciclico per l'@exr:hom-center-cyclic-quotient. Quindi ogni elemento diverso dall'identità ha ordine $p$. Scegli $a \neq e$ e $b \notin \langle a \rangle$. I due sottogruppi $\langle a \rangle$ e $\langle b \rangle$ di ordine $p$ si intersecano solo in $e$, quindi $(i, j) \mapsto a^i b^j$ è un omomorfismo $\mathbb{Z}/p \times \mathbb{Z}/p \to G/Z(G)$ con nucleo banale. Entrambi i membri hanno $p^2$ elementi, quindi è un isomorfismo.
3. $Z(D_4) = \{e, r^2\}$, e $D_4/Z(D_4)$ ha quattro elementi di ordine al più 2. $Z(Q_8) = \{1, -1\}$, e $Q_8/\{1, -1\}$ è il gruppo di Klein a quattro elementi (@chk:hom-quotients).
:::

::: solution exr:act-heisenberg
Scrivi $M(a, b, c)$ per la matrice. Moltiplicando si ottiene $M(a, b, c) M(a', b', c') = M(a + a', b + b', c + c' + ab')$.

1. Ci sono $p$ scelte per ciascuno di $a$, $b$, $c$. $M(1, 0, 0) M(0, 1, 0) = M(1, 1, 1)$, ma $M(0, 1, 0) M(1, 0, 0) = M(1, 1, 0)$.
2. La formula del prodotto mostra che $M(a, b, c)$ commuta con $M(x, y, z)$ esattamente quando $ay = xb$. Questo vale per ogni $x, y$ esattamente quando $a = b = 0$.
3. Un calcolo dà $M(x, y, z) M(a, b, c) M(x, y, z)^{-1} = M(a, b, c + xb - ya)$. Se $(a, b) \neq (0, 0)$, allora $xb - ya$ assume ogni valore in $\mathbb{Z}/p$, quindi la classe di $M(a, b, c)$ è l'insieme delle $p$ matrici $M(a, b, c')$. Ci sono $p^2 - 1$ classi di questo tipo, e $p^3 = p + (p^2 - 1) p$.
4. Per $p = 2$: $8 = 2 + 2 + 2 + 2$, lo stesso di $D_4$, che è $8 = 1 + 1 + 2 + 2 + 2$ con le due classi centrali unite. Infatti $H \cong D_4$ per $p = 2$.
:::

::: solution exr:act-cube-axes-s3
1. Un quarto di giro attorno all'asse verticale scambia i due assi orizzontali e fissa quello verticale, quindi l'immagine contiene una trasposizione. Un giro di un terzo attorno a un asse per un vertice permuta i tre assi in un 3-ciclo. Una trasposizione e un 3-ciclo generano $S_3$.
2. Per il primo teorema di isomorfismo il nucleo ha $24/6 = 4$ elementi. L'identità e i tre mezzi giri attorno agli assi delle facce lasciano ogni asse invariato, quindi costituiscono il nucleo.
3. Sulle quattro diagonali, i tre mezzi giri attorno agli assi delle facce agiscono come prodotti di due trasposizioni disgiunte, per l'@ex:act-cube-s4. Quindi il nucleo è il sottogruppo normale $V$, e $S_4/V \cong S_3$, come nell'@ex:hom-s4-mod-v.
:::

::: solution exr:act-necklaces-compute
1. Per $n = 1, \dots, 12$ i conteggi sono $2, 3, 4, 6, 8, 14, 20, 36, 60, 108, 188, 352$, e coincidono con l'@eq:act-necklaces. Genera $\mathbb{Z}/n$ con la rotazione $i \mapsto i + 1 \bmod n$, prendi `Elements`, applica `Induced` con $k = 2$ a ogni elemento e chiama `CountOrbits`.
2. Aggiungi la riflessione $i \mapsto -i \bmod n$ come secondo generatore. Ci sono 13 braccialetti. Le collane delle stringhe $001011$ e $001101$, con tre grani scuri non distribuiti in modo uniforme, sono immagini simmetriche l'una dell'altra e diventano un unico braccialetto. Ogni altra collana è la propria immagine simmetrica.
:::

::: solution exr:act-smallest-prime-proof
1. $K \subseteq H$, quindi $[G : K] = [G : H][H : K] = p \, [H : K]$. Il gruppo $G/K$ è isomorfo a un sottogruppo di $S_p$, quindi $[G : K]$ divide $p!$ per il teorema di Lagrange.
2. Dividendo per $p$: $[H : K]$ divide $(p - 1)!$. E $[H : K]$ divide $|H|$, che divide $|G|$.
3. Un primo che divide $[H : K]$ divide $(p - 1)!$, quindi è minore di $p$, e divide $|G|$. Un tale primo non esiste, poiché $p$ è il più piccolo primo che divide $|G|$. Quindi $[H : K] = 1$ e $H = K$, che è normale in quanto nucleo.
:::

::: solution exr:act-index-two-odd
1. Sia $\lambda_t$ la permutazione $x \mapsto tx$. Non ha punti fissi, poiché $tx = x$ dà $t = e$, e $\lambda_t^2 = \lambda_{t^2}$ è l'identità. Quindi scambia i $2m$ elementi in $m$ coppie $\{x, tx\}$, ed è un prodotto di $m$ trasposizioni disgiunte.
2. Il suo segno è $(-1)^m = -1$. Quindi $\operatorname{sgn} \circ \lambda : G \to \{1, -1\}$ è un omomorfismo suriettivo, e il suo nucleo è normale di indice 2.
3. Per $m > 1$ il nucleo ha ordine $m$, con $1 < m < 2m$, quindi è un sottogruppo normale diverso da $\{e\}$ e $G$. In $D_5$ è il gruppo delle rotazioni.
:::

::: solution exr:act-cauchy-count
Nella dimostrazione le tuple fisse sono $(a, \dots, a)$ con $a^p = e$. Il loro numero è congruo a 0 modulo $p$. Una di esse è $(e, \dots, e)$, e le altre sono gli elementi di ordine $p$, quindi il loro numero è congruo a $-1$. Ciascun sottogruppo di ordine $p$ contiene $p - 1$ elementi di ordine $p$, e due sottogruppi di questo tipo si intersecano solo in $e$. Con $s$ sottogruppi, $s(p - 1) \equiv -1$, quindi $-s \equiv -1$ e $s \equiv 1 \pmod p$. In $S_4$ ci sono $6 + 3 = 9$ elementi di ordine 2 in 9 sottogruppi, e $9 \equiv 1 \pmod 2$. Ci sono 8 elementi di ordine 3 in 4 sottogruppi, e $8 \equiv -1$, $4 \equiv 1 \pmod 3$.
:::

::: solution exr:act-union-conjugates
Sia $m = [G : H] \geq 2$. Per la @prop:act-class-size, $H$ ha $[G : N_G(H)]$ coniugati, e questo è al più $m$, poiché $H \subseteq N_G(H)$. Ciascun coniugato ha $|H|$ elementi, e tutti contengono $e$. Quindi l'unione ha al più $m(|H| - 1) + 1 = |G| - m + 1 < |G|$ elementi.
:::

::: solution exr:act-stabilizer-conjugate
1. Se $h \in G_x$, allora $(ghg^{-1}) \cdot (g \cdot x) = g \cdot (h \cdot x) = g \cdot x$, quindi $g G_x g^{-1} \subseteq G_{g \cdot x}$. Applica questo a $g^{-1}$ e al punto $g \cdot x$ per ottenere l'altra inclusione.
2. Se $g \cdot x = x$, allora $(hgh^{-1}) \cdot (h \cdot x) = h \cdot x$. Quindi $h \cdot X^g \subseteq X^{hgh^{-1}}$, e l'altra inclusione segue con $h^{-1}$. L'applicazione $x \mapsto h \cdot x$ è una biiezione, quindi i due insiemi hanno la stessa dimensione.
3. Il nucleo è l'intersezione di tutti gli stabilizzatori $G_y$. Quando l'azione è transitiva, ogni $y$ è $g \cdot x$ per un certo $g$, e $G_{g \cdot x} = g G_x g^{-1}$ per il punto 1.
:::

::: solution exr:act-polya
1. Una colorazione è fissata da $g$ esattamente quando è costante su ogni ciclo di $g$, quindi $g$ fissa $k^{c_1(g) + c_2(g) + \cdots}$ colorazioni. Questo è il termine per $g$ con ogni $x_i = k$. Applica il lemma di Burnside.
2. Dall'elenco dell'@ex:act-cube-colourings:
$$ Z = \tfrac{1}{24} \left( x_1^6 + 6 x_1^2 x_4 + 3 x_1^2 x_2^2 + 8 x_3^2 + 6 x_2^3 \right) . $$
3. I coefficienti di $r^3 b^3$ nei cinque termini sono $20$, $0$, $4$, $2$ e $0$. Quindi il coefficiente è $(20 + 3 \cdot 4 + 8 \cdot 2)/24 = 48/24 = 2$, la risposta dell'@exr:act-cube-faces.
4. L'insieme $X_j$ delle colorazioni con $j$ facce rosse è conservato da ogni rotazione. Una colorazione in $X_j$ fissata da $g$ è rossa su alcuni cicli di $g$ e blu sugli altri, con $j$ facce rosse. In $\prod_i (r^i + b^i)^{c_i(g)}$ ogni fattore è un ciclo, e scegliere $r^i$ o $b^i$ lo colora di rosso o di blu. Quindi il coefficiente di $r^j b^{n - j}$ è $|X_j^g|$. Fai la media su $g$ e applica il lemma di Burnside a $X_j$.
:::

::: solution exr:act-commuting-probability
1. Per l'azione di $G$ su sé stesso per coniugio, le orbite sono le $k$ classi e i punti fissi di $x$ formano $C_G(x)$. Il lemma di Burnside dà $\sum_x |C_G(x)| = k \, |G|$. La somma conta le coppie che commutano, quindi la probabilità è $k/|G|$.
2. $G/Z(G)$ non è ciclico, per l'@exr:hom-center-cyclic-quotient. Quindi il suo ordine non è 1 e non è primo (@cor:cos-prime-order), ed è almeno 4.
3. Ci sono $|Z(G)|$ classi di dimensione 1, e le altre classi hanno ognuna almeno 2 elementi, quindi ce ne sono al più $(|G| - |Z(G)|)/2$. Così
$$ \frac{k}{|G|} \leq \frac{1}{2} + \frac{|Z(G)|}{2 |G|} \leq \frac{1}{2} + \frac{1}{8} = \frac{5}{8} . $$
4. $D_4$ e $Q_8$ hanno ordine 8 e 5 classi, quindi la probabilità è $5/8$. $S_3$ ha 3 classi, che dà $3/6 = 1/2$, e $S_4$ ne ha 5, che dà $5/24$.
:::
