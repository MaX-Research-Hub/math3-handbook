---
title: Soluzioni
source: content/A4-rings/11-noetherian-rings/solutions.md
source_hash: "88413615"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:noeth-acc
1. $(90) \subsetneq (45) \subsetneq (15) \subsetneq (5) \subsetneq (1)$. Un passo stretto $(a) \subsetneq (b)$ in $\mathbb{Z}$ significa che $b$ è un divisore proprio di $a$, quindi elimina almeno un fattore primo. Il numero $90 = 2 \cdot 3^2 \cdot 5$ ha quattro fattori primi, contati con molteplicità.
2. $\mathbb{Q}$ è un campo, $\mathbb{Z}/12$ è finito e $\mathbb{R}[x]$ è un dominio a ideali principali, quindi questi tre sono noetheriani. $\mathbb{Z}[x_1, x_2, \dots]$ non lo è, per l'@ex:noeth-infinitely-many.
3. $(n) \subseteq (m)$ esattamente quando $m \mid n$. Quindi $(n)$ è massimale in $\mathcal{S}$ esattamente quando $n$ non ha divisori $m \geq 2$ diversi da $n$. Gli elementi massimali sono gli ideali $(p)$ con $p$ primo.
:::

::: answer chk:noeth-modules
1. È generato dai due elementi $(1, 0)$ e $(0, 1)$, e $\mathbb{Z}$ è noetheriano, quindi è noetheriano per la @prop:noeth-fg-module.
2. Il modulo non è noetheriano: $\mathbb{Z} \subsetneq \tfrac12 \mathbb{Z} \subsetneq \tfrac14 \mathbb{Z} \subsetneq \cdots$ non si ferma mai. L'anello è noetheriano. Se $a/2^k \in J$, allora $a = 2^k \cdot a/2^k \in J \cap \mathbb{Z}$. Quindi $J$ è generato da $J \cap \mathbb{Z} = (n)$, e $J = (n)$. Ogni ideale è principale.
3. Come $R$-modulo è generato da $1, x, x^2$, quindi è un $R$-modulo noetheriano per la @prop:noeth-fg-module. I suoi ideali sono $R$-sottomoduli, quindi ogni catena ascendente di ideali si ferma.
:::

::: answer chk:noeth-hilbert
1. Ogni elemento di $I$ è $2x g + x^2 h$, un multiplo di $x$, quindi $L_0(I) = (0)$. Un elemento di grado $1$ è $2 g(0) x$, poiché gli altri termini hanno grado almeno $2$ o si annullano. Quindi $L_1(I) = (2)$. Il generatore $x^2$ dà $L_2(I) = (1)$.
2. È un quoziente di $\mathbb{Z}[x, y]$, che è noetheriano per il @cor:noeth-polynomials, e un quoziente di un anello noetheriano è noetheriano.
3. Per eliminare il termine direttore di un polinomio di grado $e < N$, servono polinomi di grado al più $e$. I multipli degli $f_{N,j}$ hanno grado almeno $N$. Nell'@ex:noeth-leading, il generatore $2x + 2$ non è nell'ideale generato da $4$ e $x^2 + 3$.
:::

::: answer chk:noeth-dickson
1. In $x^3 y^2 - x y^5$, il termine $x^3 y^2$ è un multiplo di $x^2 y$ e $x y^5$ è un multiplo di $y^4$, quindi il polinomio appartiene all'ideale. In $x^3 y^2 - x y^3$, nessun generatore divide $x y^3$, quindi per il @lem:noeth-monomial-membership il polinomio non appartiene all'ideale.
2. $x^3 y^2$ è un multiplo di $x^2 y$, e $x y^3$ di $y^3$. I generatori minimali sono $x^4$, $x^2 y$ e $y^3$. I monomi standard sono $1, x, x^2, x^3, y, xy, y^2, x y^2$, otto in totale.
3. $x^2 > x y^4 > x y > y^3$.
:::

::: answer chk:noeth-varieties
1. $V(xy, x + y - 2)$ è formato dai due punti $(2, 0)$ e $(0, 2)$. $V(x^2 - y^2)$ è formato dalle due rette $y = x$ e $y = -x$.
2. $V(x^2 - y^2) = V(x - y) \cup V(x + y)$, per la @prop:noeth-variety-operations, e ogni retta è irriducibile.
3. $f = x^2 + y^2$. In $\mathbb{C}^2$ non esiste un tale $f$. Un $f$ costante dà $\emptyset$ o $\mathbb{C}^2$. Se $f$ contiene $y$ con grado $d \geq 1$, scriviamo il suo coefficiente di $y^d$ come $c(x)$. Per ognuno degli infiniti $x_0$ con $c(x_0) \neq 0$, il polinomio $f(x_0, y)$ ha una radice in $\mathbb{C}$. Se $f$ contiene solo $x$, allora $V(f)$ contiene un'intera retta $x = x_0$. In ogni caso $V(f)$ è infinito.
:::

::: answer chk:noeth-factorization
1. No. L'anello non è un dominio d'integrità, poiché $\varepsilon^2 = 0$ per la classe $\varepsilon$ di $x$, e la proposizione riguarda i domini d'integrità.
2. La dimostrazione della @prop:noeth-factorization-exists usa solo ideali principali. Nel dominio a fattorizzazione unica $F[x_1, x_2, \dots]$ le catene di ideali principali si fermano. La catena nella domanda è formata da ideali che non sono principali.
3. $(2, x)$, poiché $\mathbb{Z}[x]/(2, x) \cong \mathbb{F}_2$ è un campo. Anche l'ideale $(3, x)$ funziona.
:::

::: answer chk:noeth-primary
1. $(12)$ non è primario, per la @prop:noeth-primary-z: $12$ ha i due fattori primi $2$ e $3$. $(49) = (7^2)$ è primario.
2. $(72) = (8) \cap (9)$.
3. Il radicale è $(x, y)$. L'ideale è primario. Il quoziente ha come base $1, x, x^2, y, xy, x^2 y$. Ogni monomio di grado $4$ è un multiplo di $x^3$ o di $y^2$, quindi ogni elemento $n$ dell'ideale $(x, y)$ del quoziente soddisfa $n^4 = 0$. Un elemento $c + n$ con $c \in F$ non nullo è un elemento invertibile, con inverso $c^{-1}(1 - n/c + n^2/c^2 - n^3/c^3)$. Quindi i divisori dello zero hanno $c = 0$, e sono nilpotenti.
:::

::: answer chk:noeth-artinian
1. $\mathbb{Z}/12 \supsetneq (2) \supsetneq (4) \supsetneq (0)$, con $12$, $6$, $3$ e $1$ elementi. Ogni passo stretto divide il numero di elementi per un numero maggiore di $1$, quindi consuma un fattore primo di $12 = 2 \cdot 2 \cdot 3$. Nessuna catena ha più di tre passi.
2. $\mathbb{Q}$, $\mathbb{Z}/8 \times \mathbb{Z}/9$ e $\mathbb{Q}[x]/(x^3)$ sono artiniani. $\mathbb{Z}[x]$ non lo è: $(2) \supsetneq (4) \supsetneq \cdots$ non si ferma mai.
3. Gli ideali primi corrispondono agli ideali primi di $\mathbb{Q}[x]$ che contengono $x^2 (x - 1)$, cioè $(x)$ e $(x - 1)$. Entrambi i quozienti sono $\mathbb{Q}$, un campo, quindi entrambi gli ideali primi sono massimali.
:::

## Esercizi

::: solution exr:noeth-generators-monomial
1. $x^2 y^3$ è un multiplo di $x^2 y^2$. I generatori minimali sono $x^5$, $x^3 y$, $x^2 y^2$ e $x y^4$.
2. $x^4 y$ è un multiplo di $x^3 y$, e $x y^5$ di $x y^4$, quindi $x^4 y + x y^5 \in I$. Nessun generatore divide $x^4$, quindi $x^4 + x y^5 \notin I$ per il @lem:noeth-monomial-membership.
3. No: ogni generatore è un multiplo di $x$. I monomi $1, y, y^2, \dots$ sono standard, quindi $F[x, y]/I$ ha dimensione infinita per la @prop:noeth-standard-basis.
:::

::: solution exr:noeth-is-noetherian
1. Sì: è un quoziente di $\mathbb{Z}[x, y]$ (@cor:noeth-polynomials).
2. No, per l'@ex:noeth-infinitely-many.
3. Sì: è l'immagine di $\mathbb{Z}[x, y]$ tramite $x \mapsto \tfrac13$, $y \mapsto i$, quindi un quoziente di $\mathbb{Z}[x, y]$.
4. Sì: è finito. È anche un quoziente di $\mathbb{F}_2[x]$.
5. Sì. Sia $J$ un ideale non nullo, e sia $k$ la più piccola potenza di $2$ nei numeratori dei suoi elementi, in forma ridotta. Un elemento $2^k u$ con $u$ elemento invertibile dell'anello appartiene a $J$, e ogni elemento di $J$ è un multiplo di $2^k$. Quindi $J = (2^k)$, e l'anello è un dominio a ideali principali. L'@exr:noeth-fractions fornisce una seconda dimostrazione.
:::

::: solution exr:noeth-small-varieties
1. $V(x^2 - y^2)$ è formato dalle due rette $y = \pm x$. $V(x^2 + y^2)$ è l'origine.
2. $V(xy, x - 1) = \{ (1, 0) \}$. $V(xy, x^2 + y^2 - 4)$ è formato dai quattro punti $(\pm 2, 0)$ e $(0, \pm 2)$.
3. $V(y - x^2, y - 1) = \{ (1, 1), (-1, 1) \}$. $V((y - x^2)(y - 1))$ è l'unione della parabola e della retta $y = 1$.
:::

::: solution exr:noeth-fractions
1. $R$ è un sottoanello di $S^{-1}R$, quindi $J \cap R$ è un ideale di $R$. Se $a/s \in J$, allora $a = s \cdot (a/s) \in J \cap R$. Viceversa, se $a \in J \cap R$ e $s \in S$, allora $a/s = (1/s) \cdot a \in J$.
2. Una catena $J_1 \subseteq J_2 \subseteq \cdots$ in $S^{-1}R$ dà la catena $J_k \cap R$ in $R$, che si ferma. Per il punto 1, $J_k$ è determinato da $J_k \cap R$, quindi anche la prima catena si ferma. Per $\mathbb{Z}_{(p)}$ prendiamo $S$ formato dagli interi positivi non divisibili per $p$, e per $\mathbb{Z}[\tfrac1n]$ le potenze di $n$.
:::

::: solution exr:noeth-minimal-generators
1. $x^2 y^2$ è un multiplo di $x^2 y$. I generatori minimali sono $y^4$, $x y^3$, $x^2 y$ e $x^3$, i quattro angoli della scalinata.
2. I monomi standard sono $1, x, x^2, y, xy, y^2, x y^2, y^3$. Quindi $\dim F[x, y]/I = 8$, per la @prop:noeth-standard-basis.
3. $(x, y)^3 = (x^3, x^2 y, x y^2, y^3)$, con i monomi standard $1, x, y, x^2, xy, y^2$.
:::

::: solution exr:noeth-surjective-injective
1. Se $\varphi^k(m) = 0$, allora $\varphi^{k+1}(m) = 0$. La catena si ferma poiché $M$ è noetheriano: $\ker \varphi^n = \ker \varphi^{n+1}$ per un certo $n$.
2. $\varphi^n$ è suriettiva, quindi $m = \varphi^n(m')$ per un certo $m'$. Allora $\varphi^{n+1}(m') = \varphi(m) = 0$, quindi $m' \in \ker \varphi^{n+1} = \ker \varphi^n$, e $m = \varphi^n(m') = 0$.
3. La moltiplicazione per $2$. È suriettiva, poiché la classe di $a/2^k$ è $2$ volte la classe di $a/2^{k+1}$. La classe di $\tfrac12$ appartiene al suo nucleo. Il modulo non è noetheriano: le classi dei multipli di $1/2^k$ formano una catena che non si ferma mai.
:::

::: solution exr:noeth-z-x-squared
1. $R$ è un quoziente di $\mathbb{Z}[x]$, che è noetheriano. Inoltre $R$ è generato da $1$ e $\varepsilon$ come $\mathbb{Z}$-modulo, quindi è un $\mathbb{Z}$-modulo noetheriano. I suoi ideali sono sottomoduli.
2. Supponiamo $(2, \varepsilon) = (g)$ con $g = a + b\varepsilon$. L'omomorfismo $R \to \mathbb{Z}$ con $\varepsilon \mapsto 0$ manda $(2, \varepsilon)$ in $(2)$ e $(g)$ in $(a)$, quindi $a = \pm 2$. Scriviamo $\varepsilon = g(c + d\varepsilon) = ac + (bc + ad)\varepsilon$. Allora $ac = 0$ dà $c = 0$, e $1 = ad = \pm 2d$ è impossibile.
3. $R/(\varepsilon) \cong \mathbb{Z}$ è un dominio d'integrità, quindi $(\varepsilon)$ è primo, e quindi primario.
:::

::: solution exr:noeth-ideal-of-points
1. Ogni $f$ si può scrivere come $f(a) + \sum (x_i - a_i) g_i$, sviluppando $f$ in potenze delle $x_i - a_i$. Quindi $f(a) = 0$ esattamente quando $f \in (x_1 - a_1, \dots, x_n - a_n)$. La valutazione in $a$ manda $F[x_1, \dots, x_n]$ sul campo $F$ con questo nucleo, quindi l'ideale è massimale per il @thm:rquo-first-isomorphism.
2. Ogni punto $\{a\} = V(x_1 - a_1, \dots, x_n - a_n)$ è una varietà. Un'unione finita di varietà è una varietà per la @prop:noeth-variety-operations. La dimostrazione della @prop:noeth-varieties-stop mostra che $V(I(X)) = X$ per ogni varietà $X$.
3. $f = xy$ e $g = x^2 + y^2 - x - y$. Se $x = 0$, allora $y^2 - y = 0$, e se $y = 0$, allora $x^2 - x = 0$.
:::

::: solution exr:noeth-power-series
1. Se $f = a x^d + \cdots$ e $g = b x^d + \cdots$ appartengono a $I$, allora $f - g = (a - b) x^d + \cdots$ e $rf = ra x^d + \cdots$ appartengono a $I$. Quindi $L_d$ è un ideale. Poiché $xf = a x^{d+1} + \cdots$, si ha $L_d \subseteq L_{d+1}$. La catena si ferma per un certo $N$. Per ogni $d \leq N$ scegliamo $f_{d,1}, \dots, f_{d,k_d}$ in $I$ con termini iniziali $c_{d,j} x^d$, dove i $c_{d,j}$ generano $L_d$.
2. Se il termine iniziale di $f$ è $a x^e$ con $e < N$, allora $a = \sum_j r_j c_{e,j}$, e $f - \sum_j r_j f_{e,j}$ ha il suo termine iniziale in un grado superiore. Dopo al più $N$ passi di questo tipo si raggiunge un $g \in I$ il cui termine iniziale ha grado almeno $N$, oppure $g = 0$.
3. Se il termine iniziale di $g$ è $a x^e$ con $e \geq N$, allora $a \in L_N$, quindi $a = \sum_j r_{e,j} c_{N,j}$. Sottraiamo $\sum_j r_{e,j} x^{e-N} f_{N,j}$ e ripetiamo con $e + 1, e + 2, \dots$. Il passo per $e$ cambia solo i coefficienti di grado almeno $e$. Quindi le serie formali $h_j = \sum_{e \geq N} r_{e,j} x^{e-N}$ sono ben definite, e $g - \sum_j h_j f_{N,j}$ ha ogni coefficiente nullo. Quindi $f$ appartiene all'ideale generato dagli $f_{d,j}$, che sono in numero finito.
:::

::: solution exr:noeth-hilbert-contradiction
1. $f_{k+1}$ appartiene a $I \setminus (f_1, \dots, f_{k-1})$, dove $f_k$ ha il grado minimo. Quindi $\deg f_k \leq \deg f_{k+1}$. Le scelte sono possibili poiché $I$ non è finitamente generato.
2. La catena di ideali di $R$ si ferma, quindi $(a_1, \dots, a_k) = (a_1, \dots, a_{k+1})$ per un certo $k$. Allora $a_{k+1} \in (a_1, \dots, a_k)$.
3. Scriviamo $d_j = \deg f_j$. Il polinomio $g = f_{k+1} - \sum_{j \leq k} r_j x^{d_{k+1} - d_j} f_j$ appartiene a $I$, e il suo coefficiente di $x^{d_{k+1}}$ è $a_{k+1} - \sum r_j a_j = 0$. Quindi $\deg g < d_{k+1}$. Se $g \in (f_1, \dots, f_k)$, allora anche $f_{k+1}$ vi appartiene. Quindi $g \in I \setminus (f_1, \dots, f_k)$ ha grado minore di $f_{k+1}$, il che contraddice la scelta di $f_{k+1}$.
:::

::: solution exr:noeth-dickson-induction
1. Sia $i_1$ un indice in cui la successione assume il suo valore minimo. Sia $i_2 > i_1$ un indice in cui i termini dopo $i_1$ assumono il loro valore minimo, e così via. Ogni valore minimo esiste, poiché ogni insieme non vuoto di numeri naturali ha un elemento minimo. Un valore minimo successivo è calcolato su un insieme di termini più piccolo, quindi è almeno uguale a quello precedente.
2. Per $n = 1$, il punto 1 dà $i < j$ con $\alpha(i) \leq \alpha(j)$. Per $n > 1$, passiamo a una sottosuccessione le cui prime componenti non decrescono. Per l'ipotesi induttiva per $n - 1$, due termini $i < j$ della sottosuccessione hanno le ultime $n - 1$ componenti in ordine. Le loro prime componenti sono anch'esse in ordine.
3. Se i monomi $x^{\alpha(1)}, \dots, x^{\alpha(k)}$ non generano $I$, allora qualche monomio di $I$ non è nel loro ideale, e lo scegliamo come $x^{\alpha(k+1)}$. Se questo non si ferma mai, allora per il punto 2 esistono $i < j$ con $\alpha(i) \leq \alpha(j)$, e $x^{\alpha(j)}$ appartiene all'ideale dei monomi precedenti, una contraddizione. Quindi un numero finito di monomi di $I$ lo genera. Sostituiamo ciascuno di essi con un monomio di $M$ che lo divide.
:::

::: solution exr:noeth-subring-not-noetherian
1. Un prodotto di $a \geq 1$ generatori $x y^{k}$ è $x^a y^b$ con $b$ un numero naturale qualsiasi. Viceversa, ogni monomio di $S$ è un prodotto di generatori. Quindi i monomi di $S$ sono $1$ e gli $x^a y^b$ con $a \geq 1$, e $S$ è generato da essi.
2. Un elemento di $I_k$ è $\sum_{j \leq k} s_j x y^j$ con $s_j \in S$. I monomi di $s_j$ sono $1$ o hanno grado in $x$ almeno $1$. Quindi i monomi con grado in $x$ uguale a $1$ a destra sono tra $x, xy, \dots, x y^k$, e $x y^{k+1}$ non compare.
3. $S$ è un sottoanello dell'anello noetheriano $F[x, y]$, e $S$ non è noetheriano.
:::

::: solution exr:noeth-two-decompositions
1. Se $m \in M$, allora $m^k \in M^k$. Se $a \notin M$, allora $M + (a) = R$, poiché $M$ è massimale. Quindi $ab = 1 - m$ per un certo $b \in R$ e $m \in M$. Allora $ab(1 + m + \dots + m^{k-1}) = 1 - m^k$, quindi $a$ è un elemento invertibile modulo $M^k$. Un divisore dello zero di $R/M^k$ non è un elemento invertibile, quindi è la classe di un elemento di $M$, ed è nilpotente. Inoltre $M^k \neq R$. Quindi $M^k$ è primario, e il suo radicale è $M$.
2. Per il @lem:noeth-monomial-membership, l'intersezione di due ideali monomiali è un ideale monomiale, e un monomio vi appartiene quando un generatore di ciascun ideale lo divide. Per $(x)$ e $(x^2, y)$ questi monomi sono i multipli di $x^2$ o di $xy$. Per $(x)$ e $(x^2, xy, y^2)$ sono i multipli di $x^2$, $xy$ o $x y^2$, quindi ancora di $x^2$ o $xy$. L'ideale $(x)$ è primo, e $(x, y)^2$ è primario per il punto 1, poiché $(x, y)$ è massimale.
3. L'automorfismo $\sigma$ di $F[x, y]$ con $x \mapsto x$ e $y \mapsto y + cx$ manda $(x)$ in $(x)$, $(x^2, y)$ in $(x^2, y + cx)$, e $I$ in $(x^2, xy + cx^2) = I$. L'automorfismo conserva le intersezioni e gli ideali primari. Gli ideali $(x^2, y + cx)$ sono diversi per valori di $c$ diversi: i termini di grado $1$ di un elemento $g x^2 + h (y + cx)$ sono $h(0, 0)(y + cx)$, quindi $x$ e $y + c'x$ con $c' \neq c$ non appartengono all'ideale.
:::

::: solution exr:noeth-hilbert1890
1. Sia $J$ l'ideale generato da tutti gli $F_k$. Per il @cor:noeth-polynomials ha un numero finito di generatori, e ciascuno di essi è una combinazione di un numero finito di $F_k$. Sia $m$ l'indice massimo che compare. Allora $J = (F_1, \dots, F_m)$, e ogni $F_k$ vi appartiene.
2. Sia $J$ generato da un insieme di forme. Se nessun sottoinsieme finito genera $J$, scegliamo $F_1$ nell'insieme e poi $F_{k+1}$ nell'insieme con $F_{k+1} \notin (F_1, \dots, F_k)$. L'enunciato di Hilbert dà $F_{m+1} \in (F_1, \dots, F_m)$, una contraddizione. Ora sia $J$ generato dalle forme $f^h$ con $f \in I$. Allora $J = (f_1^h, \dots, f_r^h)$ con $f_i \in I$. Per $f \in I$, scriviamo $f^h = \sum A_i f_i^h$ e poniamo $x_0 = 1$. Poiché $f^h(1, x_1, \dots, x_n) = f$, si ottiene $f = \sum A_i(1, x_1, \dots, x_n) f_i$. Quindi $I = (f_1, \dots, f_r)$.
3. Prendiamo $F_k = x_k$. L'omomorfismo che manda $x_1, \dots, x_m$ in $0$ e fissa le altre variabili annulla $(x_1, \dots, x_m)$, ma non $x_{m+1}$.
:::

::: solution exr:noeth-noether1921
1. Sia $P = K \cap L$ con $K \neq P$ e $L \neq P$. Scegliamo $k \in K \setminus P$ e $l \in L \setminus P$. Allora $kl \in K \cap L = P$, e $P$ non è primo.
2. $(0) = (a) \cap (b)$ implica $a = 0$ oppure $b = 0$, poiché $(a) \cap (b) = (\operatorname{lcm}(a, b))$. Gli ideali che contengono $(p^k)$ sono gli $(p^j)$ con $j \leq k$, una catena, quindi l'intersezione di due di essi è il più piccolo. Se $n > 1$ ha due fattori primi, allora $n = p^k m$ con $p \nmid m$ e $m > 1$, e $(n) = (p^k) \cap (m)$ con entrambi gli ideali più grandi di $(n)$.
3. Come nell'@exr:noeth-two-decompositions, i monomi in entrambi gli ideali sono i multipli di $x^2$, $xy$ o $y^2$. Quindi l'intersezione è $(x, y)^2$, che è primario ma non irriducibile.
:::

::: solution exr:noeth-lasker1905
1. I monomi in $(x) \cap (y)$ sono i multipli di $xy$. I monomi in $(xy) \cap (x^2, y^2)$ sono i multipli di $x^2 y$ o $x y^2$. Gli ideali $(x)$ e $(y)$ sono primi. In $F[x, y]/(x^2, y^2)$, con base $1, x, y, xy$, ogni elemento $n$ dell'ideale $(x, y)$ soddisfa $n^3 = 0$, e un elemento $c + n$ con $c \neq 0$ è un elemento invertibile. Quindi $(x^2, y^2)$ è primario rispetto a $(x, y)$.
2. $(x) \cap (y) = (xy)$ contiene $xy$, che non appartiene a $I$. $(x) \cap (x^2, y^2)$ contiene $x^2$, e $(y) \cap (x^2, y^2)$ contiene $y^2$. Nessuno dei due appartiene a $I$.
3. $V(x^2 y, x y^2)$ è l'unione dei due assi. La varietà di $(x^2, y^2)$ è l'origine, che appartiene agli assi, quindi la varietà non «vede» questo ideale.
:::

::: solution exr:noeth-compute
1. I generatori minimali sono $x^4$, $y^3$, $z^2$, $x^2 y^2$, $xyz$ e $x^3 z$. La funzione elimina $x^2 y^2 z$, un multiplo di $x^2 y^2$.
2. La dimensione è $15$. Il livello $z^0$ ha i $10$ monomi $1, x, x^2, x^3, y, xy, x^2 y, x^3 y, y^2, x y^2$. Il livello $z^1$ ha i $5$ monomi $z, xz, x^2 z, yz, y^2 z$.
3. I monomi $yz$ e $y^2 z$ vengono eliminati, e restano $13$ monomi standard. Il generatore $xyz$ è ora un multiplo di $yz$ e cessa di essere minimale.
:::
