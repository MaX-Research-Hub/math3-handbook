---
title: Esercizi
source: content/N3-real-analysis/06-connectedness/exercises.md
source_hash: "a3098a3f"
translator: agent
reviewed_by: ""
---

::: exercise exr:mcon-which-connected {level=1}
Quali di questi sottoinsiemi di $\mathbb{R}^2$ sono connessi? Dai una separazione per ogni insieme che non lo è, e una ragione per ogni insieme che lo è.

1. L'iperbole $\{ (x, y) : x^2 - y^2 = 1 \}$.
2. Il disco unitario chiuso insieme al segmento $\{ (x, 0) : 1 \le x \le 2 \}$.
3. L'insieme $\{ (x, y) : y = 0 \text{ o } x \in \mathbb{Q} \}$.
4. L'insieme $\{ (x, y) : xy \ge 0 \}$.
5. Il piano privato dell'asse $x$.
:::

::: exercise exr:mcon-components-practice {level=1}
Trova le componenti di questi insiemi e di' quali delle componenti sono aperte nell'insieme.

1. L'insieme $\{ (x, y) \in \mathbb{R}^2 : xy \ne 0 \}$.
2. L'insieme $\mathbb{Z} \times \mathbb{R}$ in $\mathbb{R}^2$.
3. L'insieme $\{ 0 \} \cup \{ 1/n : n \ge 1 \}$ in $\mathbb{R}$.
4. L'insieme $\{ x \in \mathbb{R} : \sin(1/x) > 0 \}$.
:::

::: exercise exr:mcon-annulus-path {level=1}
Sia $A = \{ x \in \mathbb{R}^2 : 1 < \lVert x \rVert < 2 \}$.

1. Scrivi un cammino in $A$ da $(-\tfrac32, 0)$ a $(\tfrac32, 0)$.
2. Dimostra che $A$ è connesso per cammini: muoviti lungo un raggio fino alla circonferenza di raggio $\tfrac32$, poi lungo la circonferenza, poi di nuovo lungo un raggio.
3. Dimostra che $A$ privato del segmento $\{ (x, 0) : 1 < x < 2 \}$ è ancora connesso, e che $A$ privato di questo segmento e del segmento $\{ (x, 0) : -2 < x < -1 \}$ non lo è.
:::

::: exercise exr:mcon-closure-interior {level=2}
1. Dimostra di nuovo la @prop:mcon-closure, usando le separazioni. Siano $U$ e $V$ insiemi aperti che separano $B$. Dimostra che $A$ è contenuto in uno di essi, diciamo $U$, e che allora $V$ non contiene alcun punto di $\overline{A}$.
2. Due dischi chiusi di raggio $1$ in $\mathbb{R}^2$ hanno centri $(-1, 0)$ e $(1, 0)$. Dimostra che la loro unione è connessa e che il suo interno non lo è.
3. Dimostra che il bordo di un insieme connesso non è sempre connesso.
4. Dimostra che l'interno di un sottoinsieme connesso di $\mathbb{R}$ è connesso.
:::

::: exercise exr:mcon-countable {level=2}
Sia $X$ uno spazio metrico connesso con due punti $p \ne q$.

1. Dimostra che la funzione $f(x) = d(x, p)$ assume ogni valore in $[0, d(p, q)]$.
2. Deduci che $X$ è non numerabile.
3. Deduci che ogni spazio metrico numerabile è totalmente disconnesso.
:::

::: exercise exr:mcon-sphere {level=2}
Sia $n \ge 2$ e sia $S = \{ x \in \mathbb{R}^n : \lVert x \rVert = 1 \}$ la sfera unitaria.

1. Dimostra che l'applicazione $x \mapsto x / \lVert x \rVert$ manda $\mathbb{R}^n \setminus \{ 0 \}$ su $S$, e deduci dall'@ex:mcon-line-plane e dalla sua ultima frase che $S$ è connessa.
2. Sia $N = (0, \dots, 0, 1)$. Dimostra che l'applicazione $\sigma(x) = (x_1, \dots, x_{n-1}) / (1 - x_n)$ è un omeomorfismo da $S \setminus \{ N \}$ su $\mathbb{R}^{n-1}$. La sua inversa manda $u$ in $\big( 2u, \lVert u \rVert^2 - 1 \big) / (\lVert u \rVert^2 + 1)$.
3. Deduci che $S$ non ha punti di taglio, e che $S \setminus \{ p \}$ non è omeomorfo a $\mathbb{R}$ quando $n \ge 3$.
:::

::: exercise exr:mcon-product {level=2}
Siano $X$ e $Y$ connessi, e dota $X \times Y$ della metrica prodotto $d_1$ della @def:ms-product-metric.

1. Dimostra che $X \times \{ y \}$ e $\{ x \} \times Y$ sono connessi per ogni $x \in X$ e $y \in Y$.
2. Fissa $y_0 \in Y$. Dimostra che l'insieme $T_x = (X \times \{ y_0 \}) \cup (\{ x \} \times Y)$ è connesso, e che l'unione degli insiemi $T_x$ è $X \times Y$. Deduci che $X \times Y$ è connesso.
3. Dimostra che se $X \times Y$ è connesso e non vuoto, allora $X$ e $Y$ sono connessi.
4. Dai una seconda dimostrazione che $\mathbb{R}^n$ è connesso.
:::

::: exercise exr:mcon-discrete-values {level=2}
Sia $X$ uno spazio metrico connesso.

1. Chiama localmente costante una funzione $f \colon X \to \mathbb{R}$ tale che ogni punto sia centro di una palla su cui $f$ è costante. Dimostra che una funzione localmente costante su $X$ è costante.
2. Siano $f, g \colon X \to \mathbb{R}$ continue con $f^2 = g^2$ e supponi che $g$ non si annulli mai. Dimostra che $f = g$ oppure $f = -g$.
3. Trova funzioni continue $f, g \colon \mathbb{R} \to \mathbb{R}$ con $f^2 = g^2$ per cui non vale né $f = g$ né $f = -g$.
:::

::: exercise exr:mcon-lean {level=2 lean=true}
Enuncia questi fatti in Lean 4 con Mathlib, e dimostra ciascuno con un lemma della libreria. Mathlib chiama un insieme preconnesso quando non ammette separazione, e connesso quando inoltre non è vuoto.

1. L'immagine di $[a, b]$ tramite una funzione continua $f \colon \mathbb{R} \to \mathbb{R}$ è preconnessa (`IsPreconnected`).
2. Il teorema dei valori intermedi del @cor:mcon-ivt su uno spazio preconnesso.
3. Un insieme connesso per cammini è connesso (@thm:mcon-path-connected).
:::

::: lean exr:mcon-lean
:::

::: exercise exr:mcon-comb {level=3}
Sia $K = ([0, 1] \times \{ 0 \}) \cup \bigcup_{n \ge 1} (\{ 1/n \} \times [0, 1])$, un pettine con una base e denti, e sia $C = K \cup \{ (0, 1) \}$.

1. Dimostra che $K$ è connesso per cammini, e che $C$ è connesso.
2. Sia $\gamma$ un cammino in $C$ con $\gamma(0) = (0, 1)$, e sia $T = \{ t : \gamma(t) = (0, 1) \}$. Dimostra che $T$ è chiuso.
3. Sia $t_0 \in T$. Prendi $\delta > 0$ tale che $\gamma(t)$ stia nella palla di raggio $\tfrac12$ centrata in $(0, 1)$ quando $\lvert t - t_0 \rvert < \delta$. Dimostra che la prima coordinata di $\gamma$ è costante in un intorno di $t_0$, per la @prop:mcon-constant. Deduci che $T$ è aperto in $[0, 1]$.
4. Deduci che $C$ non è connesso per cammini.
:::

::: exercise exr:mcon-injections {level=3}
1. Dimostra che non esiste una funzione continua e iniettiva dalla circonferenza $S$ in $\mathbb{R}$. Usa il @thm:mcont-compact-bijection e l'@ex:mcon-intervals-circle.
2. Dimostra che non esiste una funzione continua e iniettiva da $\mathbb{R}^2$ in $\mathbb{R}$.
3. Sia $I$ un intervallo e $f \colon I \to \mathbb{R}$ una funzione continua e iniettiva. Dimostra che $f$ è strettamente monotona. Se non lo fosse, esisterebbero $p < q$ in $I$ con $f(p) > f(q)$ e $r < s$ in $I$ con $f(r) < f(s)$. Applica il @cor:mcon-ivt a $f(y(t)) - f(x(t))$ su $[0, 1]$, con $x(t) = (1 - t) p + t r$ e $y(t) = (1 - t) q + t s$.
:::

::: exercise exr:mcon-letters {level=3}
Disegna le lettere maiuscole con tratti rettilinei e archi curvi e senza grazie, come nella @fig:mcon-letters. Nella K i due tratti obliqui incontrano il tratto verticale in un punto.

1. Dimostra che C, I, L, M, N, S, U, V, W e Z sono omeomorfe a $[0, 1]$.
2. Dimostra che E, F, T e Y sono omeomorfe tra loro, ma non alle lettere del punto 1.
3. Dimostra che K e X sono omeomorfe.
4. Dimostra che D e O sono omeomorfe, e che H non è omeomorfa a nessuna delle lettere nominate sopra.
:::

::: exercise exr:mcon-countable-complement {level=3}
Sia $A \subseteq \mathbb{R}^2$ numerabile.

1. Siano $x, y \notin A$ con $x \ne y$, e sia $L$ la retta dei punti equidistanti da $x$ e $y$. Per $z \in L$, sia $P_z$ il cammino poligonale da $x$ a $z$ a $y$. Dimostra che ogni $a \in A$ appartiene a $P_z$ per al più due valori di $z$.
2. Deduci che $\mathbb{R}^2 \setminus A$ è connesso per cammini.
3. Deduci che $\mathbb{R}^2 \setminus \mathbb{Q}^2$ è connesso, mentre $\mathbb{R} \setminus \mathbb{Q}$ è totalmente disconnesso.
:::

::: exercise exr:mcon-epsilon-chains {level=3}
Sia $K$ uno spazio metrico compatto.

1. Supponi che per ogni $\varepsilon > 0$ due punti qualsiasi di $K$ siano uniti da una ε-catena. Dimostra che $K$ è connesso. Se $(U, V)$ è una separazione, mostra che $U$ e $V$ sono compatti e usa il punto 3 del @cor:mcont-nearest-point.
2. Con la @prop:mcon-epsilon-chain, deduci che $K$ è connesso esattamente quando due suoi punti qualsiasi sono uniti da una ε-catena per ogni $\varepsilon > 0$.
3. Mostra con $\mathbb{Q} \cap [0, 1]$ che il punto 1 non vale senza compattezza.
4. Dimostra che nell'insieme di Cantor ci sono due punti che nessuna ε-catena unisce, per $\varepsilon = \tfrac13$.
:::

::: exercise exr:mcon-sierpinski {level=4 source=sierpinski1918}
Sierpiński dimostrò nel 1918 che uno spazio metrico compatto e connesso non è unione di una quantità numerabile di insiemi chiusi non vuoti a due a due disgiunti, quando ce ne sono almeno due. Questo esercizio lo dimostra per $[0, 1]$. Supponi che $[0, 1] = \bigcup_{k \ge 1} F_k$, con insiemi chiusi $F_k$ a due a due disgiunti, e che almeno due di essi siano non vuoti.

1. Dimostra che non c'è nulla di più da dimostrare quando solo un numero finito di $F_k$ è non vuoto.
2. Siano $a < b$ appartenenti a insiemi diversi della famiglia, e sia $k \ge 1$. Dimostra che esistono $a' < b'$ in $[a, b]$, appartenenti a insiemi diversi della famiglia, con $[a', b'] \cap F_k = \emptyset$. Se $a \notin F_k$ e $F_k$ interseca $[a, b]$, sia $c$ il punto più piccolo di $F_k \cap [a, b]$, sia $a \in F_i$, e sia $a'$ il punto più grande di $F_i \cap [a, c]$. Prendi $b'$ in $(a', c)$.
3. Applica il punto 2 con $k = 1, 2, 3, \dots$ a turno, e usa la @prop:reals-nested-intervals per trovare un punto di $[0, 1]$ che non appartiene a nessun $F_k$.
4. Dimostra che il risultato vale per $\mathbb{R}$ e non vale per $\mathbb{Q}$.
:::

::: exercise exr:mcon-epsilon-components-compute {level=2 compute=true}
1. Scrivi un programma per l'@alg:mcon-epsilon-chains. Verificalo sui $2^{11}$ estremi degli intervalli dello stadio $10$ della costruzione di Cantor, dove il conteggio è $2^j$ per $3^{-(j+1)} < \varepsilon \le 3^{-j}$ e $j < 10$.
2. Prendi due circonferenze di raggio $1$ con centri $(0, 0)$ e $(3, 0)$, e $100$ punti equidistanti su ciascuna, a partire dall'angolo $0$. Trova il numero delle ε-componenti per $\varepsilon = 0.5$ e $\varepsilon = 1.5$ e spiega i risultati.
3. Prendi $n$ punti casuali nel quadrato unitario, per $n = 100, 1000$ e $10000$. Trova il più piccolo $\varepsilon$ per cui esiste una sola ε-componente. Come varia al variare di $n$?
:::
