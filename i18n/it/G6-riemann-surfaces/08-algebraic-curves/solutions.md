---
title: Soluzioni
source: content/G6-riemann-surfaces/08-algebraic-curves/solutions.md
source_hash: "f25730b2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:acrv-examples
1. Gli ordini sono $0, 2, 3, 4, 5, 6, 6$. Solo l'ordine $6$ compare due volte.
2. $x^5$ e $y^2$, tutti e due di ordine $10$.
3. Come polinomio in $x$, l'equazione $x^3 y + x + y^3 = 0$ ha grado $3$, e un valore generico di $y$ è assunto in tre punti. Quindi $y$ ha grado $3$.
:::

::: answer chk:acrv-function-field
1. I valori sopra $t$ sono $t + y$ e $t - y$ con $y^2 = t^5 - 1$. Quindi $c_1 = 2t$ e $c_2 = t^2 - t^5 + 1$.
2. Il grado è $2$, il grado di $z^2$. Con $w = z$ ottieni $P = y^2 - x$.
3. $5$, poiché $y$ ha un polo di ordine $5$.
:::

::: answer chk:acrv-embedding
1. Per $\deg D \geq 1$. Per $\deg D = 0$ l'applicazione è costante, e per $\deg D < 0$ si ha $l(D) = 0$.
2. $l(D) = 2$, e $l(D - p - q) = l(0) = 1 \neq 0$. Per ogni $p$ esiste un $q$ di questo tipo per la @prop:divl-torus-classes. Quindi l'@eq:acrv-separate non vale.
3. $\deg D = 7$ e $n = 4$. La curva ha grado $7$ in $\mathbb{P}^4$.
:::

::: answer chk:acrv-algebraic
1. $f = z^2$, quindi $d = 2$. I valori di $M/L_0 = z$ sulla fibra sopra $t$ sono $\pm \sqrt{t}$, e $G = X_1^2 - X_0 X_2$.
2. Tutte e due le forme si annullano in $\varphi(\infty) = (0 : 0 : 1)$.
3. $X_0 X_2 - X_1^2$ e $X_0 X_3 - X_1 X_2$. In $(1 : 0 : 0 : 0)$ i gradienti sono $(0, 0, 1, 0)$ e $(0, 0, 0, 1)$.
:::

::: answer chk:acrv-equivalence
1. $F(z) = z^3 + 1$, di grado $3$.
2. $Y$ è biolomorfa a $\mathbb{P}^1$, per il @thm:acrv-equivalence.
3. La coniugazione manda la costante $i$ in $-i$, e $F^*$ fissa le costanti.
:::

::: answer chk:acrv-canonical
1. Il genere è $3$, e $\varphi_K = (1 : x : x^2)$. Non è un'immersione nei punti di ramificazione di $x$. Questi sono i sette punti $(e^{2 \pi i k/7}, 0)$ e $\infty$.
2. $3 - 3 = 0$, per la @prop:acrv-nodes.
3. La retta $y = 0$ incontra la curva dove $z^3 x = 0$. Quindi $\operatorname{div} \omega_2 = 3 (1 : 0 : 0) + (0 : 0 : 1)$.
:::

::: answer chk:acrv-cubics
1. Il terzo punto sulla retta è $(2, 3)$, quindi la somma è $(2, -3)$.
2. $O$ e i tre punti $(e_i, 0)$ con $h(e_i) = 0$. $2P = O$ significa $P = -P$, e $-(x, y) = (x, -y)$.
3. La tangente in $O$ è $x + y = 0$. Su di essa $x^3 + y^3 = 0$, quindi l'equazione diventa $z^3 = 0$. I punti $(x : y : z)$, $(y : x : z)$ e $O$ sono allineati, poiché la differenza dei primi due vettori è un multiplo di $(1, -1, 0)$. Quindi $-(x : y : z) = (y : x : z)$ quando i tre punti sono distinti, e per continuità sempre.
:::

## Esercizi

::: solution exr:acrv-p1-field
1. $f$ ha poli di ordine $2$ in $0$ e in $\infty$ e nessun altro, quindi ha grado $4$. Per il @thm:acrv-finite-extension il grado dell'estensione è $4$. L'equazione è $z^4 - f z^2 + 1 = 0$.
2. Per il @thm:acrv-equivalence provengono dagli automorfismi di $\mathbb{P}^1$. Per il @thm:rsurf-automorphisms sono dati da $z \mapsto (az + b)/(cz + d)$ con $ad - bc \neq 0$.
:::

::: solution exr:acrv-degree-two
1. $1/(x - 1)$. La funzione $x$ ha grado $2$ ed è ramificata in $(1, 0)$, quindi $x - 1$ ha lì uno zero doppio e nessun altro zero.
2. Per la @prop:acrv-hyperelliptic-canonical una funzione di questo tipo è $m \circ x$ con un'applicazione di Möbius $m$. I suoi poli formano una fibra di $x$. Quindi esiste esattamente quando $x(p) = x(q)$, cioè $p = (x_0, y_0)$ e $q = (x_0, -y_0)$ con $y_0 \neq 0$. Allora $1/(x - x_0)$ è una funzione di questo tipo.
3. Non ce n'è nessuna di grado $1$, poiché il genere non è $0$. La funzione $(y + i)/x^2$ ha grado $3$. Vicino a $(0, -i)$ si ha $y + i = x^5/(y - i)$, quindi non c'è un polo lì. In $(0, i)$ c'è un polo di ordine $2$, e in $\infty$ uno di ordine $5 - 4 = 1$.
:::

::: solution exr:acrv-quintic
1. $g = 4 \cdot 3/2 = 6$. Poiché $2H$ è canonico per la @prop:acrv-plane-genus, $l(2H) = 6$.
2. Scegli coordinate con $(0 : 1 : 0) \notin C$, e sia $H$ il divisore di $z = 0$. Un divisore canonico effettivo è $\operatorname{div} \omega$ con $\omega = P \, dx/f_y$ e $\deg P \leq 2$. Sia $Q = z^2 P(x/z, y/z)$. Per la dimostrazione della @prop:acrv-plane-genus, $\operatorname{div} \omega = \operatorname{div}(Q/z^2) + 2H$. Questo è il divisore degli zeri di $Q$ su $C$.
:::

::: solution exr:acrv-genus-table
I risultati sono $6 - 4 = 2$, $3 - 2 = 1$, $10$, $1 - 1 = 0$ e un errore, poiché $3 - 4 < 0$. Per l'@eq:acrv-delta-genus nessuna quartica irriducibile ha punti con $\delta = 3$ e $\delta = 1$.
:::

::: solution exr:acrv-two-functions
La funzione $f^i w^j$ appartiene a $L((i + j) D)$, e $i + j \leq 4d - 2$. Quindi tutti i $4d^2$ monomi appartengono a $L((4d - 2) D)$. Per il @thm:divl-dimension-bound la loro dimensione è al più $(4d - 2) d + 1 = 4d^2 - 2d + 1$. Questo è minore di $4d^2$. Quindi i monomi sono linearmente dipendenti, e una relazione non banale è il polinomio $R$.
:::

::: solution exr:acrv-base-points
1. Per la @prop:rroc-large-degree, $l(D) = \deg D + 1 - g$ e $l(D - p) = \deg D - g$, poiché $\deg(D - p) \geq 2g - 1$. Quindi nessun $p$ è punto base (@eq:divl-base-point-free).
2. Sia $D = K + p$. Allora $l(D) = (2g - 1) + 1 - g = g = l(K) = l(D - p)$, quindi $p$ è punto base.
:::

::: solution exr:acrv-not-plane
1. Per $g = 0, 1, 3, 6, 10$, con $d = 1$ oppure $2$, e $3, 4, 5, 6$. Le curve $x^d + y^d + z^d = 0$ sono lisce, e $(d - 1)(d - 2)/2$ cresce per $d \geq 2$.
2. Il genere è almeno $3$. Per la @prop:rroc-plane-differentials, in coordinate omogenee $\varphi_K$ è dato da tutti i monomi di grado $e = d - 3 \geq 1$. Quindi tutti i quozienti $M L_0^{e - 1}/L_0^e = M/L_0$ di forme lineari $M, L_0$ sono quozienti di differenziali olomorfi. Questi quozienti separano i punti di $\mathbb{P}^2$, e vicino a un punto alcuni di essi sono coordinate affini. Quindi $\varphi_K$ è un embedding, e la curva non è iperellittica per il @thm:acrv-canonical.
:::

::: solution exr:acrv-cusp
1. Con $t = 1/s$ il punto è $(t^3 : 1 : t^5)$, quindi l'applicazione si estende con $\infty \mapsto (0 : 1 : 0)$. Per $s \neq 0, \infty$ si ha $s = y/x^2$ nelle coordinate con $z = 1$, e $0 \mapsto (0 : 0 : 1)$. Quindi l'applicazione è iniettiva. Sia $y^2 = x^5$. Se $x \neq 0$, poni $s = y/x^2$. Allora $s^2 = x$ e $s^5 = s x^2 = y$. Se $z = 0$, allora $x = 0$. Quindi l'applicazione è suriettiva. Poiché $s = y/x^2$, le coordinate generano $\mathbb{C}(s)$, e $\mathbb{P}^1$ è la normalizzazione.
2. Il gradiente di $y^2 z^3 - x^5$ è $(-5 x^4, 2 y z^3, 3 y^2 z^2)$. Si annulla solo in $(0 : 1 : 0)$ e $(0 : 0 : 1)$. Nel primo punto le coordinate sono $a = t^3$ e $b = t^5$, e la dimostrazione della @prop:acrv-hyperelliptic-closure dà $\delta = 4$. Nel secondo sono $s^2$ e $s^5$. Un germe di ordine almeno $4$ è $A_1(s^2) \, s^4 + A_2(s^2) \, s^5$, quindi appartiene a $\mathcal{O}$. Sotto l'ordine $4$ ci sono $1$ e $s^2$. Quindi $\delta = 4 - 2 = 2$.
3. $6 - 4 - 2 = 0$, il genere di $\mathbb{P}^1$.
:::

::: solution exr:acrv-two-branches
1. La funzione $a$ è una carta in tutti e due i punti. Una serie di potenze $H$ dà i germi $h_1 = H(a, \beta_1(a))$ e $h_2 = H(a, \beta_2(a))$. La differenza $h_2 - h_1$ è divisibile per $\beta_2 - \beta_1$, quindi per $a^m$. Viceversa, sia $h_2 - h_1 = a^m u$. Poiché $\beta_2 - \beta_1 = a^m e$ con $e(0) \neq 0$, la serie $H = h_1(a) + (b - \beta_1(a)) \, u(a)/e(a)$ dà la coppia $(h_1, h_2)$. Quindi $\mathcal{O}$ è dato dalle $m$ condizioni indipendenti che i primi $m$ coefficienti di $h_1$ e $h_2$ coincidono. Quindi $\delta_q = m$.
2. Con $a = x/y$ e $b = 1/y$ la curva è $b^2 = a^4 - b^4$. Nei due punti all'infinito $x$ ha un polo semplice e $y$ un polo doppio, quindi $a$ è una carta, e $b/a^2 = y/x^2$ assume i valori $1$ e $-1$. Quindi $\beta_1 - \beta_2 = 2a^2 + \cdots$, e $\delta = 2$. La curva non ha altri punti singolari. La formula dà $3 - 2 = 1$, e la @prop:brc-hyperelliptic-genus dà $\lceil 4/2 \rceil - 1 = 1$.
:::

::: solution exr:acrv-origin
1. Sia $R = P \ast Q$. Per l'@eq:acrv-group-law, $A(R) = s - A(P) - A(Q)$. Poiché $A(O) = 0$, il terzo punto sulla retta per $O$ e $R$ ha immagine $s - A(R) = A(P) + A(Q)$.
2. Siano $P \neq Q$ flessi, quindi $3 A(P) = 3 A(Q) = s$. Per $R = P \ast Q$ ottieni $3 A(R) = 3s - s - s = s$, quindi $R$ è un flesso. Se $R = P$, allora $2 A(P) + A(Q) = s = 3 A(P)$ e $Q = P$: contraddizione. Allo stesso modo $R \neq Q$.
:::

::: solution exr:acrv-prove-extension
1. Un'equazione polinomiale di grado $m < n$ in $w$ su $\mathbb{C}(f)$ darebbe, per $t$ generico vicino a $t_1$, un polinomio non nullo di grado al più $m$ con gli $n$ valori distinti di $w$ su $f^{-1}(t)$ come radici. Questo è impossibile. Quindi l'equazione di grado $n$ ha il grado minimo, è irriducibile, e $1, w, \dots, w^{n - 1}$ è una base di $\mathbb{C}(f, w)$.
2. Per $t$ vicino a $t_1$, escluso un insieme finito, $w$ ha $n$ valori distinti su $f^{-1}(t)$ e lì $h$ assume valori finiti. I numeri $w(p_i) - w(p_j) + c (h(p_i) - h(p_j))$ con $i < j$ non sono $0$, tranne al più per un valore di $c$ per ogni coppia. Per il @lem:acrv-symmetric, $w$ e $h$ soddisfano equazioni di grado $n$, quindi $[\mathbb{C}(f, w, h) : \mathbb{C}(f)] \leq n^2$.
3. Scegli $c$ buono per la parte 2 e per la generazione. Allora $\mathbb{C}(f, w, h) = \mathbb{C}(f, w + ch)$ ha grado $n$ su $\mathbb{C}(f)$ per la parte 1. Contiene $\mathbb{C}(f, w)$, anch'esso di grado $n$. Quindi i campi sono uguali, e $h \in \mathbb{C}(f, w)$. Questo vale per ogni $h$, quindi $\mathcal{M}(X) = \mathbb{C}(f, w)$. Un opportuno $w$ esiste per il @lem:acrv-values.
:::

::: solution exr:acrv-prove-embedding
1. Un divisore canonico ha grado $2g - 2$. I divisori $K - D$, $K - D + p$ e $K - D + p + q$ hanno grado al più $-3$, $-2$ e $-1$, quindi i loro spazi sono $0$. Quindi $l(D) = \deg D + 1 - g$, $l(D - p) = l(D) - 1$ e $l(D - p - q) = l(D) - 2$.
2. La prima equazione dice che non ci sono punti base. Sia $p \neq q$. Esiste un $f \in L(D - q)$ che non appartiene a $L(D - p - q)$. L'iperpiano di $f$ contiene $\varphi_D(q)$ e non $\varphi_D(p)$. Per $p = q$ esiste un $f \in L(D - p)$ che non appartiene a $L(D - 2p)$. Il pullback del suo iperpiano è un divisore con coefficiente $1$ in $p$. Sia $L$ la sua forma lineare e $L'$ una con $L'(\varphi_D(p)) \neq 0$. Allora $(L/L') \circ \varphi_D$ ha uno zero semplice in $p$, quindi la derivata di $\varphi_D$ in $p$ non è $0$.
:::

::: solution exr:acrv-prove-canonical
Siano $\Omega(-p)$ e $\Omega(-p - q)$ gli spazi degli $\omega \in \Omega(X)$ che si annullano in $p$, e in $p$ e $q$ (doppiamente in $p$ se $p = q$). Sono isomorfi a $L(K - p)$ e $L(K - p - q)$. Per la @prop:rroc-canonical, $\Omega(-p)$ ha dimensione $g - 1$. Se i due spazi sono uguali, allora $l(K - p - q) = g - 1$, e il @thm:rroc-riemann-roch dà $l(p + q) = 2 + 1 - g + g - 1 = 2$. Quindi esiste una funzione non costante con al più i poli $p + q$. Il suo grado è $2$, poiché il grado $1$ darebbe genere $0$. Quindi $X$ è iperellittica. Se $X$ non è iperellittica, allora per ogni $p, q$ qualche $\omega$ si annulla in $p$ e non in $q$ (oppure, per $p = q$, di ordine esattamente $1$ in $p$). Quindi $\varphi_K$ è iniettiva e un'immersione, come nella soluzione dell'@exr:acrv-prove-embedding.

Viceversa, sia $f$ di grado $2$, e sia $p + q$ il divisore dei suoi poli. Allora $l(p + q) \geq 2$ e $l(K - p - q) = l(p + q) - 3 + g \geq g - 1$. Quindi ogni $\omega$ che si annulla in $p$ si annulla anche in $q$, o doppiamente in $p$. Quindi $\varphi_K(p) = \varphi_K(q)$, oppure la derivata di $\varphi_K$ in $p$ è $0$.
:::

::: solution exr:acrv-genus-three-quartic
1. $x, y, 1 \in L(K)$, quindi i prodotti di quattro di essi appartengono a $L(4K)$. Il suo grado è $16 \geq 2g - 1$, quindi $l(4K) = 16 + 1 - 3 = 14 < 15$.
2. Per il @thm:acrv-canonical $\varphi_K$ è un embedding. Siano $L_0, L_1$ forme lineari senza zeri comuni sulla curva canonica. Allora $L_1/L_0$ ha grado $\deg K = 4$, e per tutti tranne un numero finito di $t$ la retta $L_1 = t L_0$ incontra la curva in $4$ punti distinti. Se una forma $G$ di grado minore di $4$ si annulla sulla curva, allora si annulla su ognuna di queste rette. La loro unione è densa in $\mathbb{P}^2$, quindi $G = 0$.
3. Se $F = AB$ con fattori di grado minore, allora $A(x, y, 1) \, B(x, y, 1) = 0$ nel campo $\mathcal{M}(X)$, quindi un fattore si annulla in $(x, y, 1)$, contro la parte 2. Quindi $F$ è irriducibile. Dopo un cambiamento lineare di coordinate $x$ non è costante e $F$ contiene $Y^4$. Una fibra generica di $x$ è fatta di punti con $y$ distinti. Per il @thm:acrv-primitive ogni forma che si annulla sulla curva è un multiplo di $F$. Per la parte 1 del @thm:acrv-algebraic la curva è l'insieme degli zeri comuni di queste forme, cioè $F = 0$. Per il @lem:acrv-plane-image è liscia.
:::

::: solution exr:acrv-noether
1. I sei prodotti sono indipendenti, poiché una forma quadratica che si annulla sulla curva canonica è $0$ per la parte 2 dell'@exr:acrv-genus-three-quartic. Inoltre $l(2K) = 8 + 1 - 3 = 6$.
2. Il pullback di un piano è un divisore canonico, di grado $2g - 2 = 6$. Ci sono $10$ monomi quadratici in quattro variabili, e $l(2K) = 12 + 1 - 4 = 9$. Quindi qualche forma quadratica $Q \neq 0$ si annulla su $C$. Se $Q$ è un prodotto di forme lineari, una di esse si annulla su $C$, ma la base di $\Omega(X)$ è indipendente. Quindi $Q$ è irriducibile. Ci sono $20$ monomi cubici e $l(3K) = 18 + 1 - 4 = 15$. Quindi le forme cubiche che si annullano su $C$ hanno dimensione almeno $5$, e i multipli di $Q$ hanno dimensione $4$.
3. Le forme quadratiche in $g$ variabili hanno dimensione $g(g + 1)/2$. Per il teorema la loro immagine è tutto uno spazio di dimensione $l(2K) = 4g - 4 + 1 - g = 3g - 3$. Il nucleo ha dimensione $g(g + 1)/2 - 3g + 3 = (g - 2)(g - 3)/2$. Questo vale $0, 1, 3$ per $g = 3, 4, 5$.
:::

::: solution exr:acrv-chow
1. Supponi che $A$ sia infinito. Poiché $\mathbb{P}^1$ è compatto, $A$ ha un punto di accumulazione $q$, e $q \in A$. Vicino a $q$ le funzioni che definiscono $A$ hanno zeri che tendono a $q$, quindi sono tutte $0$, e $A$ contiene un intorno di $q$. Quindi l'insieme dei punti di accumulazione di $A$ è aperto. È anche chiuso e non vuoto, quindi è $\mathbb{P}^1$.
2. La parte 1 del @thm:acrv-algebraic.
3. Sia $R(z, e^z) = 0$ con $R = \sum_{j \leq m} r_j(z) w^j$ e $r_m \neq 0$. Allora $\sum_j r_j(z) e^{(j - m) z} = 0$. Per $z$ reale che tende a $\infty$ i termini con $j < m$ tendono a $0$, quindi $r_m(z) \to 0$, e il polinomio $r_m$ è $0$: contraddizione. L'insieme non è chiuso: per $z = -n$ i punti $(-n : e^{-n} : 1)$ tendono a $(1 : 0 : 0)$, che non appartiene all'insieme.
:::

::: solution exr:acrv-compute
1. I risultati sono $\wp'^2 - 4 \wp^3 + 4 \wp = 0$ e $y^2 - x^5 + 1 = 0$, una relazione in ogni caso.
2. Ci sono $7 + 4 + 2 = 13$ monomi, con $j = 0, 1, 2$, e $2$ relazioni. Sono $y^2 - x^5 + 1 = 0$ e il suo prodotto per $x$. Tutti i $13$ monomi appartengono a $L(12 \infty)$, di dimensione $12 - 1 = 11$. Questo lascia almeno $2$ relazioni. Per il @thm:acrv-primitive ogni relazione è un multiplo di $y^2 - x^5 + 1$, e solo i fattori $\alpha + \beta x$ mantengono l'ordine al più $12$.
3. $\wp'' = z^{-4} (6 + 6 G_4 z^4 + \cdots)$. Con $a = 2$, $b = 4$ e $N = 4$ la relazione è $\wp'' - 6 \wp^2 + 30 G_4 = 0$, che qui è $\wp'' = 6 \wp^2 - 2$.
:::

::: solution exr:acrv-lean
Tutte e due le parti sono calcoli con numeri naturali.

```lean
import Mathlib.Tactic.NormNum

example : (4 - 1) * (4 - 2) / 2 = 3 ∧ (5 - 1) * (5 - 2) / 2 - 4 = 2 := by
  norm_num
```
:::
