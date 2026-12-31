---
title: Dai punti critici ai manici e ritorno
source: content/G9-differential-topology/07-handle-decompositions/03-hndl-morse.md
source_hash: "f65fd4a8"
translator: agent
reviewed_by: ""
---

Il @thm:mrse-cell confronta due insiemi di sottolivello a meno di omotopia. Con il @lem:hndl-recognition la stessa figura dà un diffeomorfismo.

## Un punto critico è un manico

::: theorem thm:hndl-morse (Attraversare un livello critico) {lean="none: Mathlib has no Morse functions"}
Sia $f$ una funzione di Morse su una $n$-varietà $X$ con un campo $\xi$ di tipo gradiente, e sia $a < c < b$. Sia $f^{-1}([a, b])$ compatto e sia $f^{-1}(a)$ che non incontra $\partial X$. L'insieme $f^{-1}([a, b])$ può contenere componenti di $\partial X$ su cui $f = b$, con $f \leq b$ vicino a esse, e non incontra altre componenti di $\partial X$. Siano i punti critici $p_1, \dots, p_k$ in $f^{-1}([a, b])$ tutti sul livello $c$. Sia $\lambda_i$ l'indice di $p_i$.

1. $X_b$ è diffeomorfo a $X_a$ con $k$ manici di indici $\lambda_1, \dots, \lambda_k$. Sono attaccati tutti contemporaneamente a $f^{-1}(a)$, con regioni di attaccamento disgiunte. Il diffeomorfismo può essere scelto come l'identità all'esterno di un dato intorno di $f^{-1}([a, b])$.
2. La sfera di attaccamento del manico $h_i$ è il bordo $S_-(p_i)$ del disco discendente. La sfera di cintura va al bordo $S_+(p_i)$ del disco ascendente.
:::

::: proof
*I manici.* Prendi carte di Morse disgiunte nei punti $p_i$ con $\xi = (-\mathbf{x}, \mathbf{y})$, e $\varepsilon > 0$ tale che ogni carta contenga la palla $|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 3\varepsilon$ e $a < c - \varepsilon$, $c + \varepsilon < b$. Nella carta di $p_i$ sia
$$ h_i(x, y) = (\mathbf{x}, \mathbf{y}) = \Bigl( \sqrt{\varepsilon \bigl( 1 + \tfrac12 |y|^2 \bigr)} \; x , \ \sqrt{\varepsilon/2} \; y \Bigr) . $$ {#eq:hndl-morse-model}
Su $D^{\lambda_i} \times D^{n - \lambda_i}$ si ha $|\mathbf{x}|^2 + |\mathbf{y}|^2 \leq 2\varepsilon$, quindi $h_i$ è un embedding di un intorno di questo prodotto. Il valore di $f$ è
$$ f(h_i(x, y)) = c - |\mathbf{x}|^2 + |\mathbf{y}|^2 = c - \varepsilon - \varepsilon \bigl( 1 + \tfrac12 |y|^2 \bigr) \bigl( |x|^2 - 1 \bigr) . $$ {#eq:hndl-morse-level}
Quindi $f \leq c - \varepsilon$ esattamente quando $|x| \geq 1$. Questa è la condizione @eq:hndl-inside per $W = X_{c - \varepsilon}$. Nel manico $f \leq c + \varepsilon/2$, quindi i manici stanno all'interno di $Y = X_{c + \varepsilon}$. La @fig:hndl-cross mostra questa regione.

*Il campo.* L'insieme $K = \overline{Y \setminus Z}$ è contenuto in $f^{-1}([c - \varepsilon, c + \varepsilon])$, quindi è compatto. I punti critici sono punti interni dei manici, quindi $\xi f > 0$ in un intorno di $K$. Poni $\eta = \xi$ e $g = f$. Il campo $\xi$ punta verso l'esterno di $W$ e di $Y$, poiché $f$ cresce. Lungo di esso $|\mathbf{y}|^2$ cresce con velocità $2|\mathbf{y}|^2 > 0$, quindi punta verso l'esterno dei manici. Per il @lem:hndl-recognition $X_{c+\varepsilon}$ è $X_{c-\varepsilon}$ con i manici $h_1, \dots, h_k$. Se $X$ ha bordo, esso non incontra $K$, poiché $a < c - \varepsilon$ e $c + \varepsilon < b$. Quindi applichiamo il lemma in $X \setminus \partial X$ o in una varietà leggermente più grande.

*Gli altri livelli.* Per il @thm:mrse-regular-interval le parti tra $a$ e $c - \varepsilon$ e tra $c + \varepsilon$ e $b$ sono prodotti lungo le linee di flusso di $\xi$. Quindi $X_b \cong X_{c + \varepsilon}$, ed esiste un diffeomorfismo da $X_{c-\varepsilon}$ a $X_a$ che trasporta $f^{-1}(c - \varepsilon)$ in $f^{-1}(a)$ lungo le linee di flusso. Lo usiamo per la parte 3 del @lem:hndl-side.

*Parte 2.* L'anima di $h_i$ è $\{ \mathbf{y} = \mathbf{0}, |\mathbf{x}|^2 \leq \varepsilon \}$. Per la dimostrazione della @prop:mrse-discs questa è la parte di $D_-(p_i)$ sopra il livello $c - \varepsilon$, e le linee di flusso per il suo bordo terminano su $S_-(p_i)$. La coanima $\{ \mathbf{x} = \mathbf{0}, |\mathbf{y}|^2 \leq \varepsilon/2 \}$ è una parte di $D_+(p_i)$. Il diffeomorfismo del @lem:hndl-recognition sposta il suo bordo lungo le linee di flusso, e queste terminano su $S_+(p_i)$.
:::

::: figure fig:hndl-cross {fig=g9-hndl-cross width=0.9}
La regione tra i livelli $c - \varepsilon$ e $c + \varepsilon$ vicino a un punto critico, con il manico dell'@eq:hndl-morse-model e le linee di flusso di $\xi$. L'asse orizzontale è $\mathbf{x}$ e l'asse verticale è $\mathbf{y}$. Le linee di flusso lasciano la parte inferiore e il manico e riempiono il resto della regione fino al livello $c + \varepsilon$.
:::

## Decomposizioni in manici

::: definition def:hndl-decomposition (Decomposizione in manici) {lean="none: Mathlib has no gluing of manifolds along a boundary"}
Sia $W$ una varietà compatta con $\partial W = V \sqcup V'$, dove $V$ e $V'$ sono unioni di componenti e possono essere vuote. Una **decomposizione in manici** di $W$ relativa a $V$ consiste di varietà
$$ V \times [0, 1] \cong W_0 \subset W_1 \subset \dots \subset W_m \cong W . $$
Qui $W_j$ si ottiene da $W_{j-1}$ attaccando un manico al *bordo superiore* $\partial_+W_{j-1} = \partial W_{j-1} \setminus V$, e i diffeomorfismi sono l'identità su $V = V \times 0$. Per $V = \emptyset$ si ha $W_0 = \emptyset$ e si parla di una decomposizione in manici di $W$.
:::

::: corollary cor:hndl-existence (Le decomposizioni in manici esistono) {lean="none: Mathlib has no Morse functions"}
Sia $W$ una varietà compatta con $\partial W = V \sqcup V'$ come sopra. Allora $W$ ammette una decomposizione in manici relativa a $V$. Per ogni funzione di Morse $f \colon W \to [0, 1]$ come nel @cor:mrse-cobordism ce n'è una con un $\lambda$-manico per ogni punto critico di indice $\lambda$, nell'ordine dei valori.
:::

::: proof
Il @cor:mrse-cobordism dà $f$. Siano $c_1 < \dots < c_m$ i valori critici, e scegli livelli regolari $a_0 < c_1 < a_1 < \dots < c_m < a_m$ in $(0, 1)$. Per il @thm:mrse-regular-interval $W_{a_0} \cong V \times [0, a_0]$ e $W_{a_m} \cong W$, con applicazioni che sono l'identità su $V$. Per il @thm:hndl-morse $W_{a_j}$ è $W_{a_{j-1}}$ con un manico.
:::

Vale anche il viceversa.

::: proposition prop:hndl-function (Dai manici a una funzione) {lean="none: Mathlib has no Morse functions"}
Sia $W$ dotata di una decomposizione in manici relativa a $V$ con i manici $h_1, \dots, h_m$ di indici $\lambda_1, \dots, \lambda_m$. Allora esistono una funzione di Morse $f \colon W \to [0, m + 1]$ e un campo $\xi$ di tipo gradiente per $f$ con $f^{-1}(0) = V$ e $f^{-1}(m + 1) = V'$ e con le proprietà seguenti. I punti critici sono $p_1, \dots, p_m$, con $f(p_j) = j$ e indice $\lambda_j$. L'insieme $\{ f \leq j + \tfrac12 \}$ è $W_j$ a meno di un diffeomorfismo. Il manico che il @thm:hndl-morse dà in $p_j$ ha la sfera di attaccamento e il framing di $h_j$.
:::

::: proof
*Un manico su un collare.* Sia $N = \partial_+W_{j-1}$, sia $\varphi \colon S^{\lambda-1} \times D^{n-\lambda} \to N$ l'applicazione di attaccamento di $h = h_j$, e sia $P = (N \times [-1, 0]) \cup_\varphi h$, incollato lungo $N \times 0$. Indichiamo con $s$ la coordinata in $[-1, 0]$, e usiamo il collare $\kappa(q, s') = (q, -s')$ nel @lem:hndl-side. Quindi vicino alla regione di attaccamento $s$ e $t$ sono le coordinate dell'@eq:hndl-brick-coordinates, con $s = 1 - |x|^2$ e $t = |y|^2 - 1$ sul manico. Scegli una funzione liscia $\beta \geq 0$ su $N$ con $\beta(\varphi(u, y)) = |y|^2$ e con $\beta = 1 + t$ vicino a $C$ dall'altra parte di $C$. Sia
$$ F_0 = -|x|^2 + |y|^2 \ \text{ su } h , \qquad F_0 = s - 1 + \beta \ \text{ su } N \times [-1, 0] . $$ {#eq:hndl-glued-function}
Vicino a $\varphi(S^{\lambda-1} \times D^{n-\lambda})$ tutte e due le formule danno $s + t$. Quindi $F_0$ è liscia su $P$ all'infuori dello spigolo $C$. Il suo unico punto critico è il centro di $h$, poiché $\partial F_0/\partial s = 1$ su $N \times [-1, 0]$. È non degenere di indice $\lambda$.

*Un campo.* Su $h$ sia $\xi = (-x, y)$. Allora $\xi s = 2(1 - s)$ e $\xi t = 2(1 + t)$. Su $N \times [-1, 0]$ sia $\xi = 2(1 - s) \, \partial/\partial s + \zeta$, dove $\zeta$ è il campo $y \, \partial/\partial y$ sulla regione di attaccamento, e fuori da essa il campo $2(1+t) \, \partial/\partial t$ moltiplicato per una funzione che vale $1$ vicino a $C$ e ha supporto vicino a $C$. Allora $\zeta\beta \geq 0$, quindi $\xi F_0 > 0$ all'infuori del centro di $h$. Il campo $\xi$ è liscio fuori da $C$. Punta verso l'esterno di $P$ sul bordo superiore fuori da $C$ e verso l'interno di $P$ lungo $N \times \{-1\}$.

*Bordo liscio.* Come nel Passo 2 della dimostrazione del @lem:hndl-recognition, $P$ è diffeomorfo a una parte $P_\delta$ di $P$ che non incontra $C$ e il cui bordo superiore è trasversale a $\xi$. Il diffeomorfismo è l'identità all'infuori del bordo superiore di $P$. Su $P_\delta$ sia $F_0$ sia $\xi$ sono lisce.

*Valori al bordo costanti.* Siano $(q, r)$ con $-\varepsilon \leq r \leq 0$ coordinate vicino al bordo superiore di $P_\delta$ tali che $r = 0$ sul bordo e $\xi = \partial/\partial r$. Scegli $M > \varepsilon + \max |F_0|$, e una funzione liscia $\mu(r)$ con $\mu' \geq 0$ che vale $0$ vicino a $-\varepsilon$ e $1$ vicino a $0$. Sostituisci lì $F_0$ con
$$ F = (1 - \mu) F_0 + \mu \cdot (M + r) , \qquad \xi F = (1 - \mu) \, \xi F_0 + \mu + \mu' \cdot (M + r - F_0) > 0 . $$ {#eq:hndl-level-top}
Vicino al bordo $F = M + r$. Allo stesso modo rendiamo $F = -M + r'$ vicino al bordo inferiore, dove $r' \geq 0$ è il tempo lungo $\xi$ a partire dal bordo inferiore. Quindi $F$ è una funzione di Morse su $P_\delta \cong P$ con un solo punto critico, $\xi$ è di tipo gradiente per essa, e $F$ è costante su tutti e due i bordi. Il disco discendente del punto critico è l'anima insieme alle rette da $\varphi(u, 0)$ verso il basso, poiché lì $\zeta = 0$. Quindi il suo bordo è la sfera di attaccamento. Il framing del manico del @thm:hndl-morse è dato dalle coordinate $\mathbf{y}$ della carta, come per $h$.

*Tutti i manici.* Taglia un collare da $W_{j-1}$. Allora $W_j$ è $W_{j-1}$ e una copia $P_j$ di $P$, incollata lungo $\partial_+W_{j-1}$. Componi $F$ su $P_j$ con un diffeomorfismo crescente di $\mathbb{R}$, in modo che i valori vadano da $j - \frac12$ a $j + \frac12$, il valore critico sia $j$, e vicino a tutte e due le estremità $F$ sia una costante più $r$. Su $W_0 = V \times [0, 1]$ prendi una funzione dal valore $0$ a $\frac12$ della seconda coordinata, con la stessa forma vicino all'estremità superiore, e aggiungi un collare con valori da $m + \frac12$ a $m + 1$ in fondo. Usiamo le linee di flusso di $\xi$ vicino ai bordi come collari. Allora le funzioni e i campi si incollano in funzioni lisce.
:::

::: example ex:hndl-spheres (Sfere e spazi proiettivi)
L'altezza su $S^n$ ha due punti critici, di indice $0$ e $n$. Quindi $S^n$ è uno 0-manico con un $n$-manico: due palle, incollate lungo il bordo. La funzione dell'@ex:mrse-rpn su $\mathbb{R}P^2$ ha un punto critico per ogni indice $0, 1, 2$. L'1-manico deve essere la striscia con un mezzo giro. Un disco con una striscia diritta ha due circonferenze di bordo, e un solo coperchio non chiude tutti e due. Questo è in accordo con la tabella della Sezione 7.1.

La funzione dell'@ex:mrse-torus sul toro ha gli indici $0, 1, 1, 2$. Su $\mathbb{C}P^n$ esiste una funzione con gli indici $0, 2, 4, \dots, 2n$ (@ex:mrse-cpn). Quindi $\mathbb{C}P^n$ non ha manici di indice dispari in questa scomposizione.
:::

Per il @lem:hndl-core ogni manico attacca una cella. Quindi $W$ è, a meno di omotopia, $V$ con una $\lambda$-cella per ogni $\lambda$-manico. In particolare
$$ \chi(W) = \chi(V) + \sum_{\lambda=0}^{n} (-1)^\lambda c_\lambda , $$ {#eq:hndl-euler}
dove $c_\lambda$ è il numero di $\lambda$-manici.

::: check chk:hndl-morse
1. Perché abbiamo bisogno dell'@eq:hndl-morse-model con il fattore $1 + \frac12|y|^2$, e non del prodotto $\{ |\mathbf{x}|^2 \leq \varepsilon, |\mathbf{y}|^2 \leq \varepsilon/2 \}$?
2. Quale manico entra in un massimo locale di $f$? Che cosa succede all'insieme di livello?
3. Un cobordismo non ha manici. Che cos'è?
4. L'ordine dei manici nel @cor:hndl-existence dipende da $f$?
:::
