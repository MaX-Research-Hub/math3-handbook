---
title: Curve canoniche e curve piane
source: content/G6-riemann-surfaces/08-algebraic-curves/06-acrv-canonical.md
source_hash: "ea5f490f"
translator: agent
reviewed_by: ""
---

Gli embedding visti finora dipendono da un divisore. I differenziali olomorfi di una superficie di genere $g \geq 2$ danno un'applicazione nello spazio proiettivo senza nessuna scelta.

## L'applicazione canonica

::: definition def:acrv-canonical-map (Applicazione canonica) {lean="none: the definition needs that the canonical system has no base points, which rests on the Riemann-Roch theorem, and maps to projective space, and Mathlib has neither"}
Sia $X$ una superficie di Riemann compatta di genere $g \geq 2$, e sia $\omega_1, \dots, \omega_g$ una base di $\Omega(X)$. L'**applicazione canonica di una superficie di Riemann** $X$ è l'applicazione olomorfa
$$ \varphi_K \colon X \to \mathbb{P}^{g - 1} , \qquad \varphi_K(p) = (\omega_1(p) : \dots : \omega_g(p)) , $$ {#eq:acrv-canonical-map}
dove in una carta $z$ vicino a $p$ il differenziale $\omega_j = F_j \, dz$ viene sostituito con $F_j$. Se $\varphi_K$ è un embedding, la sua immagine è una *curva canonica*.
:::

Un'altra carta moltiplica tutte le $F_j$ per lo stesso fattore, e per la @prop:rroc-canonical le $F_j$ non hanno zeri comuni. Sia $K = \operatorname{div} \omega$ per un $\omega \in \Omega(X)$ non nullo. Allora $f \mapsto f \omega$ è un isomorfismo da $L(K)$ a $\Omega(X)$, quindi $\varphi_K$ è l'applicazione del sistema $|K|$ nel senso della Sezione 5.6. Il sistema è privo di punti base. Un'altra base cambia $\varphi_K$ di un'applicazione lineare.

::: theorem thm:acrv-canonical (Applicazione canonica) {lean="none: the proof uses the canonical map and the Riemann-Roch theorem, which Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $g \geq 2$. L'applicazione canonica è un embedding se e solo se $X$ non è iperellittica.
:::

::: proof
Poiché $|K|$ è privo di punti base, $\varphi_K$ è un embedding se e solo se $l(K - p - q) = g - 2$ per ogni $p, q \in X$ (@prop:acrv-separate). Per il @thm:rroc-riemann-roch, $l(p + q) - l(K - p - q) = 3 - g$. Quindi la condizione dice che $l(p + q) = 1$ per ogni $p, q$. Se non vale, esiste una funzione $f$ non costante in $L(p + q)$. Il suo grado è $1$ oppure $2$, e non è $1$ per il @cor:brc-simple-pole, poiché $g \neq 0$. Quindi $X$ è iperellittica. Viceversa, se $f$ ha grado $2$ e poli $p, q$, allora $1, f \in L(p + q)$ e $l(p + q) \geq 2$.
:::

::: proposition prop:acrv-hyperelliptic-canonical (Caso iperellittico) {lean="none: the proof uses the theorem on the canonical map, which rests on the Riemann-Roch theorem that Mathlib does not have"}
Sia $X$ iperellittica di genere $g \geq 2$, e sia $f$ una funzione di grado $2$ su $X$. In una base opportuna di $\Omega(X)$,
$$ \varphi_K = (1 : f : f^2 : \dots : f^{g - 1}) . $$ {#eq:acrv-hyperelliptic-canonical}
Quindi $\varphi_K$ è $f$ seguita dall'embedding di $\mathbb{P}^1$ come curva razionale normale di grado $g - 1$. Ogni altra funzione di grado $2$ su $X$ è $(af + b)/(cf + e)$ con $ae - bc \neq 0$.
:::

::: proof
Sia $E$ il divisore dei poli di $f$, di grado $2$. Le funzioni $1, f, \dots, f^{g - 1}$ stanno in $L((g - 1) E)$ e sono indipendenti, quindi $l((g - 1) E) \geq g$. Per il @thm:rroc-riemann-roch, $l(K - (g - 1) E) = l((g - 1) E) - 2(g - 1) - 1 + g \geq 1$. Il divisore $K - (g - 1) E$ ha grado $0$, e una funzione non nulla nel suo spazio $L$ mostra che è equivalente a un divisore effettivo di grado $0$. Quindi $K \sim (g - 1) E$, e $l((g - 1) E) = l(K) = g$. Le $g$ funzioni formano una base di $L((g - 1) E)$. Divisori equivalenti hanno la stessa applicazione a meno di un'applicazione lineare, poiché $L(D') = u L(D)$ per una funzione $u$. Questo dà l'@eq:acrv-hyperelliptic-canonical, e la seconda affermazione è l'@ex:divl-rational-normal-curve.

Sia $f'$ un'altra funzione di grado $2$. Le fibre di $f$ e di $f'$ sono tutte e due le fibre di $\varphi_K$, quindi $f' = m \circ f$ con una biiezione $m$ di $\mathbb{P}^1$. Vicino a un punto di $\mathbb{P}^1$ che non è punto di diramazione di $f$, $m$ è $f'$ composta con un'inversa locale di $f$, quindi è olomorfa. È un omeomorfismo, poiché $f$ e $f'$ sono aperte e continue. Quindi le singolarità che restano sono eliminabili, e $m$ è un automorfismo di $\mathbb{P}^1$ (@thm:rsurf-automorphisms).
:::

Per $g = 2$ il codominio è $\mathbb{P}^1$, e $\varphi_K$ è una funzione di grado $2$. Quindi ogni superficie di genere $2$ è iperellittica, come nella @prop:rroc-genus-two. Per $y^2 = h(x)$ la base è $x^j \, dx/y$ con $0 \leq j \leq g - 1$ (@prop:sdf-hyperelliptic-differentials). Per $g = 3$ l'immagine è una conica, coperta due volte (@fig:acrv-canonical-hyperelliptic).

::: figure fig:acrv-canonical-hyperelliptic {fig=g6-acrv-canonical-hyperelliptic width=0.8}
L'applicazione canonica di $y^2 = - (x^2 - 1)(x^2 - 4)(x^2 - 9)(x^2 - 16)$, di genere $3$, disegnata per i punti reali. Sopra, la curva reale con i suoi quattro ovali; l'asse $y$ è compresso. Sotto, l'immagine $(1 : x : x^2)$, una conica. I due punti con la stessa $x$ vanno in un punto della conica. Gli archi spessi sono le immagini degli ovali.
:::

::: proposition prop:acrv-genus-three (Genere 3) {lean="none: the proof uses the theorem on the canonical map, which rests on the Riemann-Roch theorem that Mathlib does not have"}
Sia $X$ una superficie di Riemann compatta di genere $3$ non iperellittica. La sua applicazione canonica è un'applicazione biolomorfa su una curva proiettiva piana liscia di grado $4$.
:::

::: proof
Per il @thm:acrv-canonical, $\varphi_K \colon X \to \mathbb{P}^2$ è un embedding. Siano $L_0, L_1$ forme lineari senza zeri comuni su $\varphi_K(X)$. Per la parte 3 del @thm:divl-linear-system-map vengono da $f_0, f_1 \in L(K)$ tali che i divisori effettivi $D_j = \operatorname{div} f_j + K$ non hanno punti comuni. Quindi $D_0$ è il divisore dei poli di $L_1/L_0 = f_1/f_0$, e il grado di questa funzione è $\deg K = 4$. L'affermazione è il @lem:acrv-plane-image.
:::

## Curve piane lisce

Il Capitolo 2 ha trovato il genere di una curva piana liscia contando i punti di diramazione. Il divisore canonico dà un secondo punto di vista. Sia $C$ una curva proiettiva piana liscia $F = 0$ di grado $d$ con coordinate omogenee $(x : y : z)$. Sia $L = 0$ una retta, con $L$ non nulla su tutta $C$. Il suo divisore $H$ su $C$ ha in ogni punto l'ordine dello zero di $L/L'$, dove $L'$ è una forma lineare non nulla lì.

::: proposition prop:acrv-plane-genus (Divisore canonico di una curva piana) {lean="none: the proof uses the differentials on a plane curve and the normalization of a plane curve, which Mathlib does not have"}
Sia $C$ una curva proiettiva piana liscia di grado $d$, e sia $H$ il divisore di una retta. Allora $\deg H = d$, e $(d - 3) H$ è un divisore canonico. Quindi il genere $g$ di $C$ soddisfa $2g - 2 = d(d - 3)$, cioè
$$ g = \frac{(d - 1)(d - 2)}{2} . $$ {#eq:acrv-plane-genus}
:::

::: proof
I divisori di due rette differiscono per il divisore di $L_1/L_2$, quindi possiamo prendere una retta qualsiasi. Scegli le coordinate in modo che $(0 : 1 : 0) \notin C$ e sia $H$ il divisore di $z = 0$. Allora $f(x, y) = F(x, y, 1)$ ha grado $d$ in $y$, con coefficiente direttivo costante. La funzione $x$ su $C$ ha grado $d$. Dove $z = 0$ si ha $x \neq 0$, quindi $H$ è il divisore dei poli di $x$ e $\deg H = d$. Sia $\omega = dx/f_y$. La funzione $f_y$ non è $0$ ovunque su $C$, poiché i $d$ valori di $y$ sopra un $x$ generico sono distinti. Quindi $\omega$ è definita e non è $0$.

*Punti con $z \neq 0$.* Da $f_x \, dx + f_y \, dy = 0$ si ottiene anche $\omega = - dy/f_x$. Dove $f_y \neq 0$, $x$ è una carta. Dove $f_x \neq 0$, $y$ è una carta. Quindi $\omega$ non ha zeri né poli qui.

*Punti con $z = 0$.* Qui $x \neq 0$, e si usano $u = 1/x$, $v = y/x$ e $\hat{f}(u, v) = F(1, v, u)$. Da $f(x, y) = x^d \hat{f}(u, v)$ ottieni $f_y = x^{d - 1} \hat{f}_v$, e $dx = - du/u^2$. Quindi $\omega = - u^{d - 3} \, du/\hat{f}_v$. Come prima, $du/\hat{f}_v$ non ha zeri né poli. La funzione $u = z/x$ ha ordine $H(p)$ in ogni punto $p$ di questo tipo. Quindi $\operatorname{div} \omega = (d - 3) H$. Il suo grado è $2g - 2$ per il @thm:sdf-degree.
:::

Questa è la **formula del genere per le curve piane**. I valori per $d = 1, 2, 3, 4, 5, 6$ sono $0, 0, 1, 3, 6, 10$.

::: proposition prop:acrv-not-plane (Il genere 2 non è piano) {lean="none: the proof uses the genus of a smooth plane curve, which Mathlib does not have"}
Nessuna superficie di Riemann compatta di genere $2$ è biolomorfa a una curva proiettiva piana liscia.
:::

::: proof
Per $d = 1$ il genere è $0$. Per $d \geq 2$ il numero $(d - 1)(d - 2)/2$ cresce con $d$, e salta da $1$ per $d = 3$ a $3$ per $d = 4$.
:::

Per $d = 4$ il divisore $H$ è canonico. Le funzioni $x, y, 1$ in $L(H)$ sono indipendenti, poiché $C$ non sta su nessuna retta, e $l(H) = 3$. Quindi l'inclusione $C \to \mathbb{P}^2$ è l'applicazione canonica in una base adatta: ogni quartica piana liscia è la propria curva canonica. Per il @thm:acrv-canonical non è iperellittica. Quindi le superfici di genere $3$ non iperellittiche sono le quartiche piane lisce.

::: example ex:acrv-klein-canonical (I differenziali della quartica di Klein)
Per $f = x^3 y + y^3 + x$ i differenziali olomorfi sono $P \, dx/f_y$ con $\deg P \leq 1$ (@prop:rroc-plane-differentials). Con $f_y = x^3 + 3 y^2$ la base $\omega_1 = x \, dx/f_y$, $\omega_2 = y \, dx/f_y$, $\omega_3 = dx/f_y$ dà $\varphi_K = (x : y : 1)$. Quindi le coordinate omogenee sono i tre differenziali, a meno di un fattore comune. La retta $x = 0$ incontra la curva dove $y^3 z = 0$. Vicino a $(0 : 0 : 1)$ si ha $x = - y^3 + \cdots$, e vicino a $(0 : 1 : 0)$ la coordinata $x$ è una carta. Quindi $\operatorname{div} \omega_1 = 3 (0 : 0 : 1) + (0 : 1 : 0)$, di grado $4 = 2g - 2$. Un automorfismo della superficie agisce su $\Omega(X)$ come un'applicazione lineare invertibile. Quindi ogni automorfismo della quartica di Klein è la restrizione di un'applicazione lineare di $\mathbb{P}^2$.
:::

## Curve piane con punti singolari

Sia $F$ un polinomio omogeneo irriducibile in $x, y, z$ di grado $d$, e sia $C$ il suo insieme degli zeri in $\mathbb{P}^2$. Un punto di $C$ è singolare se $\nabla F = 0$ lì. Supponi che $f(x, y) = F(x, y, 1)$ abbia grado positivo in $y$; questo vale dopo un cambiamento lineare di coordinate. Sia $X$ la superficie compatta di $f$ del @thm:brc-algebraic-function, e sia $\nu = (x : y : 1) \colon X \to \mathbb{P}^2$. La coppia di $X$ e $\nu$ è la *normalizzazione* di $C$.

::: lemma lem:acrv-normalization (Normalizzazione) {lean="none: the proof uses the theorem that a compact Riemann surface is an algebraic curve, which Mathlib does not have"}
L'immagine di $\nu$ è $C$, e $\nu$ è iniettiva fuori da un insieme finito. Sopra un punto $q \in C$ non singolare c'è un solo punto di $X$, e $\nu$ manda un suo intorno biolomorficamente su un intorno di $q$ in $C$.
:::

::: proof
$F(x, y, 1) = 0$ su $X$, quindi $\nu(X) \subseteq C$. Sia $G$ un polinomio omogeneo che si annulla su $\nu(X)$. Per il @thm:acrv-primitive, $f$ divide $G(x, y, 1)$. Poiché $z$ non divide $F$, $F$ divide $G$. Quindi $G$ si annulla su $C$. Per la parte 1 del @thm:acrv-algebraic, $C \subseteq \nu(X)$. Fuori da un numero finito di punti di $X$, un punto è determinato dai suoi valori $(x, y)$.

Vicino a un punto $q$ non singolare, $C$ è una superficie di Riemann per il @thm:rsurf-affine-curve, applicato in una carta affine. Vicino a un punto $p$ sopra $q$ l'applicazione $\nu$, a valori in $C$, è olomorfa e non costante, quindi la sua immagine contiene un intorno di $q$. Se ci fossero due punti sopra $q$, o se $\nu$ avesse molteplicità almeno $2$ in $p$, allora infiniti punti di $C$ avrebbero due controimmagini.
:::

Il campo $\mathcal{M}(X)$ è generato dai quozienti delle coordinate, quindi altre coordinate danno una superficie biolomorfa per il @thm:acrv-equivalence. La chiusura di una curva $y^2 = h(x)$ mostra che i punti singolari possono abbassare il genere sotto $(d - 1)(d - 2)/2$. Per misurare la perdita si confrontano due anelli di funzioni vicino a un punto singolare.

::: definition def:acrv-delta (Il numero δ di un punto) {lean="none: the definition counts the points of the normalization over a singular point, and Mathlib has no normalization of a plane curve as a Riemann surface"}
Sia $q \in C$, siano $p_1, \dots, p_r$ i punti di $X$ sopra $q$, e siano $a, b$ coordinate affini di $\mathbb{P}^2$ centrate in $q$. Sia $\tilde{\mathcal{O}}$ l'anello delle $r$-uple $(h_1, \dots, h_r)$, dove $h_i$ è un germe in $p_i$ di una funzione olomorfa su $X$. Sia $\mathcal{O} \subseteq \tilde{\mathcal{O}}$ il sottoanello delle coppie di germi di $H(a, b) \circ \nu$ nei $p_i$, per tutte le serie di potenze convergenti $H$ in due variabili. Allora
$$ \delta_q = \dim_{\mathbb{C}} \tilde{\mathcal{O}}/\mathcal{O} . $$ {#eq:acrv-delta}
:::

In un punto non singolare, $a$ oppure $b$ è una carta nell'unico punto $p_1$, quindi $\delta_q = 0$. Un *nodo* è un punto $q$ con due punti $p_1, p_2$ di $X$ sopra, tali che $\nu$ è un'immersione in tutti e due e le due rette tangenti sono diverse.

::: proposition prop:acrv-nodes (Nodi) {lean="none: the proof uses the number delta of a point and the genus of a plane curve, which Mathlib does not have"}
Un nodo ha $\delta_q = 1$. Se tutti i punti singolari di $C$ sono nodi e ce ne sono $k$, allora $X$ ha genere $(d - 1)(d - 2)/2 - k$.
:::

::: proof
*Il numero $\delta$.* Scegli $a, b$ tali che la retta tangente in $p_1$ sia $b = 0$ e quella in $p_2$ sia $a = 0$. L'immagine vicino a $p_1$ è un grafico $b = \beta(a)$ con $\beta'(0) = 0$, e vicino a $p_2$ è $a = \alpha(b)$ con $\alpha'(0) = 0$. Per il teorema della funzione inversa $a_1 = a - \alpha(b)$ e $b_1 = b - \beta(a)$ sono coordinate olomorfe di $\mathbb{C}^2$ vicino a $0$. Le serie di potenze in $a, b$ sono le serie di potenze in $a_1, b_1$. Vicino a $p_1$ si ha $b_1 = 0$, e $a_1$ è una carta. Vicino a $p_2$ si ha $a_1 = 0$, e $b_1$ è una carta. Quindi una coppia $(h_1, h_2)$ con $h_1(p_1) = h_2(p_2) = c$ è la coppia di $H = h_1(a_1) + h_2(b_1) - c$. Ogni coppia in $\mathcal{O}$ ha valori uguali in $p_1$ e $p_2$. Quindi $\mathcal{O}$ è dato da una condizione lineare, e $\delta_q = 1$.

*Il genere.* Scegli le coordinate in modo che $(0 : 1 : 0) \notin C$, nessun nodo stia su $z = 0$ e nessuna retta tangente a un ramo in un nodo passi per $(0 : 1 : 0)$. Sia $\omega = dx/f_y$ su $X$. Per il @lem:acrv-normalization la dimostrazione della @prop:acrv-plane-genus vale nei punti di $X$ che non stanno sopra nodi. La funzione $x$ ha grado $d$ su $X$, quindi questi punti contribuiscono con $d(d - 3)$ al grado di $\operatorname{div} \omega$. Siano $p_1, p_2$ due punti sopra il nodo $(x_0, y_0)$. Lì $x$ è una carta in tutti e due e, vicino a questi punti, $y = y_1(x)$ e $y = y_2(x)$ con $y_1'(x_0) \neq y_2'(x_0)$. Per $t$ vicino a $x_0$ siano $p_1(t), \dots, p_d(t)$ i punti sopra $t$. Allora
$$ f(t, T) = A \prod_{i = 1}^d (T - y(p_i(t))) $$ {#eq:acrv-node-product}
con una costante $A \neq 0$, per $t$ generico per la definizione di $X$ e per ogni $t$ per continuità. Quindi per $T = y_1(t)$ si ha $f_y = A (y_1(t) - y_2(t)) \prod_{i \geq 3} (y_1(t) - y(p_i(t)))$. Il primo fattore ha uno zero semplice in $x_0$. Gli altri non sono $0$ lì, poiché solo $p_1$ e $p_2$ stanno sopra il nodo. Quindi $\omega$ ha un polo semplice in $p_1$ e, nello stesso modo, in $p_2$. Perciò $2g - 2 = d(d - 3) - 2k$.
:::

Per esempio, la cubica $y^2 = x^3 + x^2$ della @fig:acrv-projection ha un nodo, e la sua normalizzazione è $\mathbb{P}^1$, di genere $1 - 1 = 0$.

Per ogni curva piana irriducibile $C$ di grado $d$ i numeri $\delta_q$ sono finiti, e
$$ g = \frac{(d - 1)(d - 2)}{2} - \sum_{q} \delta_q , $$ {#eq:acrv-delta-genus}
dove la somma è sui punti singolari. Enunciamo questa formula generale senza dimostrazione. Spesso si chiama formula di Noether [@kirwan1992]. L'@alg:acrv-genus la usa. Nell'esempio che segue calcoliamo $\delta$ e il genere è noto, quindi la formula si può verificare.

::: proposition prop:acrv-hyperelliptic-closure (Chiusura di una superficie di genere 2)
La chiusura proiettiva $C$: $y^2 z^3 = x^5 - z^5$ della curva $y^2 = x^5 - 1$ ha un punto singolare, $q = (0 : 1 : 0)$. C'è un solo punto di $X$ sopra $q$, e $\delta_q = 4$.
:::

::: proof
Sia $F = y^2 z^3 - x^5 + z^5$. Allora $F_x = -5 x^4$, $F_y = 2 y z^3$ e $F_z = 3 y^2 z^2 + 5 z^4$. In uno zero comune $x = 0$. Se $z \neq 0$, allora $y = 0$ e $F_z = 5 z^4 \neq 0$. Quindi $z = 0$, e il punto è $q$, che sta su $C$. La normalizzazione $X$ è la superficie di $y^2 = x^5 - 1$, e solo $\infty$ sta sopra $q$.

Le coordinate affini in $q$ sono $a = x/y$ e $b = z/y = 1/y$. In $\infty$ hanno ordini $-2 + 5 = 3$ e $5$. Il monomio $a^i b^j$ ha ordine $3i + 5j$. Questi ordini sono
$$ 0, \ 3, \ 5, \ 6, \ 8, \ 9, \ 10, \ 11, \dots , $$ {#eq:acrv-semigroup}
tutti i numeri interi $m \geq 0$ tranne $1, 2, 4, 7$. Sia $\tilde{\mathcal{O}}_8$ lo spazio dei germi in $\infty$ di ordine almeno $8$.

*$\tilde{\mathcal{O}}_8 \subseteq \mathcal{O}$.* Sia $s$ una carta in $\infty$ con $s^3 = a$. Ordinando gli esponenti di una serie di potenze in $s$ secondo i resti modulo $3$, si vede che ogni germe in $\tilde{\mathcal{O}}_8$ è $A_1(a) s^8 + A_2(a) s^9 + A_3(a) s^{10}$ con serie di potenze convergenti $A_i$. I germi $e_1 = ab$, $e_2 = a^3$, $e_3 = b^2$ in $\mathcal{O}$ hanno ordini $8, 9, 10$. Scrivili in questa forma. La matrice dei nove coefficienti è triangolare in $a = 0$, con diagonale non nulla. Quindi ha un'inversa i cui elementi sono serie di potenze convergenti in $a$. Quindi $s^8, s^9, s^{10}$ sono combinazioni di $e_1, e_2, e_3$ con questi coefficienti, e stanno in $\mathcal{O}$.

*La dimensione.* Lo spazio $\tilde{\mathcal{O}}/\tilde{\mathcal{O}}_8$ ha dimensione $8$. L'immagine di $\mathcal{O}$ in questo quoziente è generata dai monomi di ordine minore di $8$, che sono $1, a, b, a^2$. I loro ordini $0, 3, 5, 6$ sono distinti, quindi sono indipendenti. Quindi $\delta_q = 8 - 4 = 4$.
:::

::: lean prop:acrv-hyperelliptic-closure
:::

Il grado è $5$, e l'@eq:acrv-delta-genus dà $6 - 4 = 2$, il genere noto di $X$. Qui $\delta$ è il numero delle *lacune* $1, 2, 4, 7$ nell'@eq:acrv-semigroup. L'equazione vicino a $q$ è $b^3 = a^5 - b^5$, e la cuspide $b^3 = a^5$ ha lo stesso $\delta$ (@exr:acrv-cusp).

::: algorithm alg:acrv-genus (Il genere di una curva piana)
In ingresso: il grado $d \geq 1$ di una curva piana irriducibile $C$, e i numeri $\delta_q$ dei suoi punti singolari.

In uscita: il genere della normalizzazione di $C$, oppure un errore.

1. Sia $g = (d - 1)(d - 2)/2$.
2. Sottrai $\delta_q$ da $g$ per ogni punto singolare $q$.
3. Se $g < 0$, segnala un errore: nessuna curva irriducibile ha questi dati. Altrimenti restituisci $g$.
:::

::: lean alg:acrv-genus
:::

*Correttezza.* Questa è l'@eq:acrv-delta-genus, dimostrata qui per curve i cui punti singolari sono nodi e citata in generale. La funzione `Genus` nel pacchetto `curves` è questo algoritmo.

::: check chk:acrv-canonical
1. Per $y^2 = x^7 - 1$, scrivi l'applicazione canonica e trova i punti in cui non è un'immersione.
2. Una curva piana di grado $4$ ha tre nodi e nessun altro punto singolare, e il suo polinomio è irriducibile. Qual è il genere della sua normalizzazione?
3. Trova $\operatorname{div} \omega_2$ per la quartica di Klein.
:::
