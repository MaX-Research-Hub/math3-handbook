---
title: Soluzioni
source: content/G6-riemann-surfaces/06-riemann-roch/solutions.md
source_hash: "a68992ee"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:rroc-examples
1. L'eccesso è $l(n [0]) - n$, che vale $1$ per $n = 0$ e $0$ per $n \geq 1$. Inoltre $l(-n [0])$ vale $1$ per $n = 0$ e $0$ per $n \geq 1$. Questo è coerente con il teorema per $K = 0$.
2. Sia $f \in L(Q_0 + Q_1)$ e $h = (x - x(Q_0))(x - x(Q_1))$. I fattori hanno zeri di ordine $2$ in $Q_0$ e $Q_1$. Quindi $f h$ ha il suo unico polo in $\infty$, di ordine al massimo $4$, e zeri in $Q_0$ e $Q_1$. Per la tabella $fh = a + b x + c x^2$. Questo polinomio ha per radici $x(Q_0)$ e $x(Q_1)$, quindi $f h = c h$ e $f = c$.
3. Tutte e due. Ci sono $1 + 1 + 1 = 3$ costanti, e restano solo le funzioni costanti, quindi le equazioni tolgono $2$.
:::

::: answer chk:rroc-inequality
1. Per l'@eq:rroc-inequality-rank si ha $r = 4 - (l(n \infty) - n + 1)$. Questo dà $2, 3, 3, 4, 4$.
2. Per l'@eq:rroc-inequality-rank si ha $r(D) = \deg D + 1 + g - l(D)$. Quindi $r(0) = g$ e $r(p) = 1 + 1 + g - 1 = g + 1$.
3. $W(2 [0])$ è generato da $dz/z^2$ e $dz/z^3$. Il differenziale $dz/z$ è escluso, poiché il suo residuo in $0$ è $1$. La dimensione è $2 = \deg D + g$.
:::

::: answer chk:rroc-laurent-tails
1. Per la @prop:divl-sphere-spaces e il @thm:divl-dimension-bound si ha $l(D) = \deg D + 1$ per $\deg D \geq -1$. La prima formula con $g = 0$ dà $h^1(D) = l(D) - \deg D - 1 = 0$.
2. L'accoppiamento con $dz$ è $\operatorname{Res}_0 (dz/z) = 1 \neq 0$, quindi la classe in $H^1(0)$ non è $0$. La famiglia appartiene a $\mathcal{R}([0])$, quindi la sua classe in $H^1([0])$ è $0$.
3. L'applicazione $H^1(D) \to H^1(E)$ è suriettiva, quindi $h^1(E) = 0$. Ora usa l'@eq:rroc-invariant.
:::

::: answer chk:rroc-serre-duality
1. $l(-p) = 0$, quindi $h^1(-p) = -(-1 + 1 - g) = g$. Per dualità $l(K + p) = g$. Quindi $\Omega(-p)$ ha dimensione $g$ e coincide con $\Omega(X)$: nessun differenziale ha esattamente un polo semplice e nessun altro polo. Questo segue anche dal teorema dei residui.
2. $\deg(K - D) = 0$, quindi $l(K - D)$ vale $1$ se $K - D$ è principale e $0$ altrimenti. Il teorema dà $l(D) = g - 1 + l(K - D)$.
3. Qui $K = 0$. Per la @prop:divl-torus-spaces si ha $l(D) = 0$ e $l(-D) = 0$, poiché $D$ e $-D$ non sono principali. Il secondo membro è $0 + 1 - 1 = 0$.
:::

::: answer chk:rroc-consequences
1. I gradi sono $2g$ e $2g - 1$, tutti e due maggiori di $2g - 2$. Quindi $l(K + p + q) = g + 1$ e $l(K + p) = l(K + q) = g$. Perciò $\Omega(-p) = \Omega(-q) = \Omega(X)$, e $\Omega(-p - q)$ contiene un differenziale che non sta in $\Omega(X)$. Ha un polo in $p$ oppure in $q$, e per il teorema dei residui li ha in tutti e due.
2. Per $d < 0$ vale $0$, e per $d \geq 3$ vale $d - 1$. Per $d = 0$ si hanno i valori $0$ e $1$, per $d = 1$ anche, e per $d = 2$ i valori $1$ e $2$.
3. Per il teorema di Riemann-Roch $l(K - D) = l(D) - 3 + g \geq 1$. Quindi il teorema di Clifford si applica e dà $l(D) \leq 2$. Perciò $l(D) = 2$.
:::

::: answer chk:rroc-weierstrass
1. Si raggiungono i numeri $0, 3, 4, 6, 7, 8, \dots$. Le lacune sono $1, 2, 5$, quindi $g = 3$, e il peso è $8 - 6 = 2$.
2. Per la @prop:rroc-gaps, $2g - 1$ è una lacuna se e solo se qualche $\omega \in \Omega(X)$ ha ordine $2g - 2$ in $p$. Poiché $\deg \omega = 2g - 2$, questo significa che $\operatorname{div} \omega = (2g - 2) p$.
3. $g = 3$, quindi ci sono $8$ punti: $\infty$ e i sette punti con $y = 0$. Ognuno ha peso $3 \cdot 2/2 = 3$. Il totale è $24 = 3^3 - 3$.
:::

## Esercizi

::: solution exr:rroc-sphere-spaces
Qui $g = 0$ e $\deg K = -2$. Per $\deg D \geq -1$ si ha $\deg(K - D) \leq -1$, quindi $l(K - D) = 0$ e $l(D) = \deg D + 1 \geq 0$. Per $\deg D \leq -1$ si ha $l(D) = 0$. In tutti e due i casi $l(D) = \max(0, \deg D + 1)$.
:::

::: solution exr:rroc-torus-terms
Il differenziale $dz$ non ha zeri né poli, quindi $K = 0$ e $l(K) = 1$. Per l'@eq:rroc-serre-dimension si ha $h^1(D) = l(-D)$. Quindi $h^1(0) = l(0) = 1$, $h^1([0]) = l(-[0]) = 0$ e $h^1(-[0]) = l([0]) = 1$.
:::

::: solution exr:rroc-sphere-gaps
Le funzioni $(z - a)^{-k}$ con $0 \leq k \leq n$ stanno in $L(n [a])$. Hanno ordini diversi in $a$, quindi sono indipendenti. Poiché $l(n [a]) = n + 1$, formano una base. Per ogni $n \geq 1$ la funzione $(z - a)^{-n}$ ha un polo di ordine esattamente $n$ in $a$ e nessun altro polo. Quindi $n$ non è una lacuna.
:::

::: solution exr:rroc-h1-sphere
1. Con $K = -2 \infty$, $h^1(n \infty) = l((-2 - n) \infty) = \max(0, -1 - n)$. Vale $0$ per $n \geq -1$, e $1, 2, 3, \dots$ per $n = -2, -3, -4, \dots$.
2. $\Omega(-3 [0])$ è formato dai differenziali il cui unico polo possibile è $0$, di ordine al massimo $3$. Con $w = 1/z$ si ha $dz/z^m = -w^{m - 2} \, dw$, che è olomorfo in $\infty$ esattamente per $m \geq 2$. Quindi una base è $dz/z^2$, $dz/z^3$, il che è coerente con $h^1(-3 [0]) = 2$. Siano $r$ e $s$ con i germi $z$ e $z^2$ in $0$ e $0$ altrove. Allora $\langle r, dz/z^2 \rangle = 1$, $\langle r, dz/z^3 \rangle = 0$, $\langle s, dz/z^2 \rangle = 0$ e $\langle s, dz/z^3 \rangle = 1$. Quindi $r$ e $s$ rappresentano la base duale.
:::

::: solution exr:rroc-base-points
1. Se $\deg D > 2g - 2$, allora $\deg(K - D) < 0$, quindi $l(K - D) = 0$.
2. Per la parte 1, $l(D) = g \geq 1$. Il punto $p$ è un punto base se e solo se $l(D - p) = g$. Poiché $\deg(D - p) = 2g - 2$, il teorema dà $l(D - p) = g - 1 + l(K - D + p)$, dove $K - D + p$ ha grado $0$. Quindi $l(D - p) = g$ se e solo se $K - D + p$ è principale, cioè $D \sim K + p$.
3. Il divisore $K + p$ ha grado $2g - 1$ e il punto base $p$.
:::

::: solution exr:rroc-genus-one-degree-two
1. Per la @prop:rroc-large-degree $l(p + q) = 2$, quindi $L(p + q)$ contiene una funzione non costante $f$. I suoi poli sono limitati da $p + q$. Se avesse un solo polo, di ordine $1$, allora $g = 0$ per il @cor:brc-simple-pole. Quindi il divisore dei poli è $p + q$, e $f$ ha grado $2$.
2. Per la formula di Riemann-Hurwitz $0 = 2 \cdot (-2) + b$. Ogni punto di ramificazione ha molteplicità $2$, quindi ce ne sono $b = 4$. Su un toro con $p = q = 0$ la funzione è $a \wp + c$ con $a \neq 0$, e sono i quattro punti di ordine al massimo $2$.
:::

::: solution exr:rroc-degree-one
Le funzioni $1, f, f^2, \dots, f^n$ stanno in $L(np)$, e i loro ordini in $p$ sono diversi. Quindi $l(np) \geq n + 1$. Per $n > 2g - 2$ la @prop:rroc-large-degree dà $l(np) = n + 1 - g$. Quindi $g \leq 0$, e $g = 0$. La dimostrazione della @prop:rroc-large-degree per la parte 1 non usa il @cor:brc-simple-pole.
:::

::: solution exr:rroc-gaps-seven
1. Gli ordini dei poli di $x$ e $y$ sono $2$ e $7$. Per la @prop:divl-hyperelliptic-basis gli ordini dei poli sono $0, 2, 4, 6, 7, 8, \dots$, quindi le lacune sono $1, 3, 5$. Il peso è $9 - 6 = 3$.
2. Il differenziale $dx/y$ ha divisore $4 \infty$, perché $dx$ ha ordine $-3$ e $y$ ordine $-7$ in $\infty$. Quindi $x^2 \, dx/y$, $x \, dx/y$ e $dx/y$ hanno ordini $0$, $2$ e $4$ in $\infty$.
3. Il punto $(1, 0)$ è un punto di ramificazione di $x$, quindi le sue lacune sono $1, 3, 5$. Il punto $(0, i)$ non lo è, quindi non è un punto di Weierstrass, e le sue lacune sono $1, 2, 3$.
:::

::: solution exr:rroc-genus-two-pairs
1. Per $D = p + q$ il teorema dà $l(D) = 1 + l(K - D)$, con $\deg(K - D) = 0$. Quindi $l(D) = 2$ se $K - D$ è principale, cioè se $D$ è un divisore canonico, e $l(D) = 1$ altrimenti.
2. I divisori canonici effettivi sono gli elementi di $|2 \infty|$. Per l'@ex:divl-genus-two-map sono le fibre $P + \sigma(P)$ di $x$, con $\sigma(x, y) = (x, -y)$. Quindi $q = \sigma(p)$, e $p = q$ succede esattamente in $\infty$ e nei cinque punti con $y = 0$.
:::

::: solution exr:rroc-torus-principal-parts
1. Lo spazio $\Omega(\mathbb{C}/\Lambda)$ è generato da $dz$. Per il @cor:rroc-mittag-leffler la condizione è $\sum_i \operatorname{Res}_{a_i}(c_i \, dz/(z - a_i)) = \sum_i c_i = 0$.
2. In $0$ si ha $\wp' = -2 z^{-3} + O(z)$ e $\wp = z^{-2} + O(z^2)$, quindi il quoziente è $-2/z + O(z)$. La parte principale è $-2/z$. Il denominatore ha gli altri zeri in $\pm a$. Sono distinti e semplici, poiché il denominatore ha grado $2$. In $a$ il numeratore è $2 \wp'(a) \neq 0$ e il denominatore è $\wp'(a)(z - a) + \cdots$, quindi la parte principale è $2/(z - a)$. In $-a$ il numeratore è $\wp'(-a) + \wp'(a) = 0$, quindi non c'è polo. La somma dei coefficienti è $0$.
:::

::: solution exr:rroc-exact-sequence
1. La prima applicazione è l'inclusione. La seconda manda $f$ nella sua classe. La terza manda la classe di $r$ nella sua classe in $H^1(D)$, il che è ben definito poiché $\mathcal{R}(D)$ va a $0$. L'ultima è l'applicazione naturale. *In $L(E)$:* $f \in L(E)$ ha classe $0$ esattamente quando $f \in \mathcal{R}(D) \cap \mathcal{M}(X) = L(D)$. *In $\mathcal{R}(E)/\mathcal{R}(D)$:* $r \in \mathcal{R}(E)$ va a $0$ esattamente quando $r = s + f$ con $s \in \mathcal{R}(D)$ e $f \in \mathcal{M}(X)$. Allora $f = r - s \in L(E)$, quindi $r$ e $f$ hanno la stessa classe. Viceversa le classi di $f \in L(E)$ vanno a $0$. *In $H^1(D)$:* la classe di $r$ va a $0$ in $H^1(E)$ esattamente quando $r = s + f$ con $s \in \mathcal{R}(E)$, cioè quando è la classe di un elemento di $\mathcal{R}(E)$. *In $H^1(E)$:* ogni $r \in \mathcal{R}$ ha una classe in $H^1(D)$, quindi l'applicazione è suriettiva.
2. Il terzo spazio ha dimensione $\deg E - \deg D$. Se uno tra $h^1(D)$, $h^1(E)$ è finito, allora tutti gli spazi hanno dimensione finita, e la somma alternata delle dimensioni è $0$:
$$ l(D) - l(E) + (\deg E - \deg D) - h^1(D) + h^1(E) = 0 . $$
Quindi $l - h^1 - \deg$ ha lo stesso valore per $D$ e per $E$. Si parte da $0$, dove vale $1 - g$, si sale fino a $\max(D, 0)$ e poi si scende a $D$.
:::

::: solution exr:rroc-period-proof
1. Prendi $\sigma = \theta_2 \in \Omega(X) \subseteq W(D)$. Allora $\tilde\sigma$ e $\theta_2$ differiscono per una forma esatta. Poiché $\beta$ è chiusa, $\int_X \tilde\sigma \wedge \beta = \int_X \theta_2 \wedge \beta$. Poiché $\theta_2 \wedge \theta_1 = 0$, questo dà $0 = \int_X \theta_2 \wedge \bar\theta_2$. Con $\theta_2 = h \, dz$ questa forma è $-2i |h|^2 \, dx \wedge dy$, quindi $\theta_2 = 0$.
2. Sia $X_\varepsilon$ la superficie $X$ privata di dischi piccoli $|z_i| < \varepsilon$, sui quali $\tilde\sigma = 0$. Su $X_\varepsilon$ si ha $\sigma \wedge \theta = 0$, poiché tutti e due hanno tipo $(1, 0)$. Quindi $\tilde\sigma \wedge \theta = - \sum_i d(\chi_i G_i \theta)$. Le circonferenze sono percorse in senso orario in $\partial X_\varepsilon$, quindi per il teorema di Stokes si ha $\int_X \tilde\sigma \wedge \theta = + \sum_i \int_{|z_i| = \varepsilon} G_i \theta = 2 \pi i \sum_i \operatorname{Res}_{p_i}(G_i \theta)$, con circonferenze percorse in senso antiorario.
3. La forma bilineare $([\alpha], [\beta]) \mapsto \int_X \alpha \wedge \beta$ su $H^1(X; \mathbb{C})$ è non degenere: per un differenziale armonico $\alpha \neq 0$ la forma $\beta = \star \bar\alpha$ è chiusa e $\int_X \alpha \wedge \star \bar\alpha > 0$. Quindi la codimensione dell'immagine di $W(D)$ è la dimensione dello spazio delle classi $[\beta]$ con $\int_X \tilde\sigma \wedge \beta = 0$ per ogni $\sigma \in W(D)$. Per il @thm:hodg-dimension possiamo prendere $\beta = \theta_1 + \bar\theta_2$, e per la parte 1 $\beta = \theta$ è olomorfa. Sia $D = \sum n_i p_i$. Per $\sigma = \sigma_{i, m}$ con $1 \leq m \leq n_i$ la primitiva è $G_i = - z_i^{-m}/m$ più una funzione olomorfa vicino a $p_i$, ed è olomorfa vicino agli altri punti. Quindi per la parte 2 la condizione dice che il coefficiente di $z_i^{m - 1}$ in $\theta$ è $0$ per $1 \leq m \leq n_i$. Per tutti gli $i$ e $m$ questo significa che $\theta \in \Omega(D)$. Quindi $2g - r(D) = \dim \Omega(D) = l(K - D)$, e l'@eq:rroc-inequality-rank diventa il teorema.
:::

::: solution exr:rroc-genus-two-equation
1. Le lacune in $p$ sono $1$ e $3$ per la @prop:rroc-genus-two. Quindi esistono funzioni $x$ e $y$ con poli di ordine $2$ e $5$ in $p$ e nessun altro. Per la @prop:rroc-large-degree $l(10 p) = 9$. Le dieci funzioni $1, x, x^2, x^3, x^4, x^5, y, xy, x^2 y, y^2$ stanno in $L(10p)$. I loro ordini dei poli sono $0, 2, 4, 6, 8, 10, 5, 7, 9, 10$. Quindi esiste una relazione non banale, e poiché solo $x^5$ e $y^2$ hanno lo stesso ordine, compaiono tutti e due. Dopo una divisione, $y^2 + q(x) \, y = k(x)$ con $\deg q \leq 2$ e $\deg k = 5$. Sostituisci $y$ con $y + \frac{1}{2} q(x)$, che ha di nuovo un polo di ordine $5$. Allora $y^2 = h(x)$ con $h = k + \frac{1}{4} q^2$ di grado $5$.
2. Supponi che $h = (x - a)^2 k_1(x)$, e sia $w = y/(x - a)$. Allora $w^2 = k_1(x)$ con $\deg k_1 = 3$, quindi $w$ ha il suo unico polo in $p$, di ordine $3$. Ma $3$ è una lacuna.
3. Sia $Y$ la superficie compatta di $y^2 = h(x)$. L'applicazione $q \mapsto (x(q), y(q))$ è olomorfa da $X \setminus \{ p \}$ alla curva affine, poiché $x$ oppure $y$ è una carta in ogni punto di questa curva. Per $q \to p$ si ha $x(q) \to \infty$, quindi l'applicazione si estende continuamente con $p \mapsto \infty$, e l'estensione $\Phi \colon X \to Y$ è olomorfa per il teorema di Riemann sulle singolarità eliminabili. La funzione $x$ su $X$ è $x_Y \circ \Phi$ con la funzione $x_Y$ su $Y$. Tutte e due hanno grado $2$, e i gradi si moltiplicano. Quindi $\Phi$ ha grado $1$, ed è biolomorfa.
:::

::: solution exr:rroc-clifford-cases
1. Se $l(D) = 0$, non c'è nulla da dimostrare. Se $l(D) > 0$ e $l(K - D) > 0$, usa la @prop:rroc-clifford. Se $l(K - D) = 0$, allora $l(D) = \deg D + 1 - g$. Questo è al massimo $\frac{1}{2} \deg D + 1$, poiché $\deg D \leq 2g$.
2. Per la @prop:rroc-hyperelliptic-weierstrass i numeri da $0$ a $2k \leq 2g - 2$ che non sono lacune sono $0, 2, \dots, 2k$. Ce ne sono $k + 1$.
3. Se $X$ è iperellittica, sia $f$ un'applicazione olomorfa di grado $2$ in $\mathbb{P}^1$ e $D$ il divisore dei suoi poli. Allora $1, f \in L(D)$, quindi $l(D) \geq 2$, e $l(D) = 2$ per la parte 1. Viceversa sia $\deg D = 2$ e $l(D) = 2$. Per un $h \in L(D)$ non nullo il divisore $E = \operatorname{div} h + D$ è effettivo di grado $2$ e $l(E) = 2$. Una funzione non costante $f \in L(E)$ ha al massimo due poli, contati con molteplicità. Non ne ha esattamente uno, poiché $g \neq 0$. Quindi il suo grado è $2$.
4. Su una superficie iperellittica di genere $3$ ci sono punti di Weierstrass di peso $3$, con le lacune $1, 3, 5$. Su una quartica piana liscia ogni punto ha le lacune $1, 2, m + 1$ per l'@eq:rroc-quartic-weight.
:::

::: solution exr:rroc-weil
1. Se $\varphi_1$ e $\varphi_2$ sono $0$ su $\mathcal{R}(D_1)$ e $\mathcal{R}(D_2)$, allora tutte e due sono $0$ su $\mathcal{R}(\min(D_1, D_2))$, e lo è anche la somma. Se $\varphi = 0$ su $\mathcal{R}(D)$ e $f \in L(A)$, allora $f \varphi = 0$ su $\mathcal{R}(D - A)$, e $f \varphi = 0$ su $\mathcal{M}(X)$. Quindi $\mathcal{W}$ è uno spazio vettoriale su $\mathcal{M}(X)$. Non è $0$: per $\deg D < \min(0, g - 1)$ la prima formula dà $h^1(D) = - \deg D - 1 + g > 0$. Per due elementi non nulli scegli $D$ tale che tutti e due siano $0$ su $\mathcal{R}(D)$. Per il @lem:rroc-functionals sono dipendenti.
2. Per $f \in L(D)$ il funzionale $f \varphi$ è $0$ su $\mathcal{R}(D - D) = \mathcal{R}(0)$, quindi è un funzionale su $H^1(0)$. Se $f \neq 0$, allora $f \varphi \neq 0$, poiché ogni famiglia è $f r$ per qualche $r$. Quindi $f \mapsto f \varphi$ è iniettiva, e $l(D) \leq h^1(0) = g$. Per la prima formula $\deg D \leq l(D) - 1 + g \leq 2g - 1$.
3. Si ha $\mathcal{R}(D) + \mathcal{R}(E) = \mathcal{R}(\max(D, E))$, come si vede in ogni punto. Quindi con $D$ ed $E$ anche $\max(D, E)$ appartiene all'insieme. Per la parte 2 i gradi sono limitati. Sia $W$ un elemento di grado massimo. Per ogni altro elemento $E$, $\max(W, E) \geq W$ non ha grado maggiore, quindi è $W$, e $E \leq W$. Viceversa $\varphi = 0$ su $\mathcal{R}(E)$ per ogni $E \leq W$. Ora $f \varphi = 0$ su $\mathcal{R}(E)$ se e solo se $\varphi = 0$ su $f \mathcal{R}(E) = \mathcal{R}(E - \operatorname{div} f)$, cioè $E - \operatorname{div} f \leq W$. Quindi $\operatorname{div}(f \varphi) = \operatorname{div} f + W$.
4. Le funzioni su $H^1(D)$ sono gli elementi di $\mathcal{W}$ che sono $0$ su $\mathcal{R}(D)$. Per la parte 1 sono gli $f \varphi$ con $f \in \mathcal{M}(X)$, e per la parte 3 la condizione è $f = 0$ oppure $\operatorname{div} f + W \geq D$. Questo significa che $f \in L(W - D)$. Quindi $h^1(D) = l(W - D)$. Per $D = 0$ ottieni $l(W) = h^1(0) = g$. Per $D = W$ ottieni $h^1(W) = l(0) = 1$, e la prima formula dà $g - 1 = \deg W + 1 - g$.
:::

::: solution exr:rroc-brill-noether
1. Il differenziale $\sum_j c_j \omega_j$ sta in $\Omega(D)$ se e solo se $\sum_j h_{ij}(p_i) c_j = 0$ per ogni $i$. Quindi $l(K - D) = g - \operatorname{rank} B$, e il teorema dà $l(D) = d + 1 - g + g - \operatorname{rank} B$.
2. Poiché $K - D \sim D'$, $l(D) - l(D') = \deg D + 1 - g$. Da $\deg D + \deg D' = 2g - 2$ si ricava $\frac{1}{2} (\deg D - \deg D') = \deg D - (g - 1)$.
3. Scegli le coordinate in modo che i punti abbiano $Z \neq 0$. Una base di $\Omega(C)$ è $dx/f_y$, $x \, dx/f_y$, $y \, dx/f_y$ per la @prop:rroc-plane-differentials, e $dx/f_y$ non ha zeri lì. Quindi la riga $i$ di $B$ è un multiplo non nullo di $(1, x(p_i), y(p_i))$. Il rango è $2$ per punti su una retta e $3$ per tre punti non allineati. I tre valori di $l(D)$ sono $3 + 1 - 2 = 2$, $3 + 1 - 3 = 1$ e $4 + 1 - 2 = 3$.
:::

::: solution exr:rroc-compute
1. Il programma chiama `Table(g, 4*g)`. Le righe relative a $l(n \infty)$ sono $1, 1, 2, 3, 4$ per $g = 1$, poi $1, 1, 2, 2, 3, 4, 5, 6, 7$ per $g = 2$, poi $1, 1, 2, 2, 3, 3, 4, 5, 6, 7, 8, 9, 10$ per $g = 3$, e $1, 1, 2, 2, 3, 3, 4, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13$ per $g = 4$. Il test `TestTable` verifica il teorema in ogni riga.
2. Una lacuna è un $n$ per cui la riga non cresce. Sono $1, 3, \dots, 2g - 1$.
3. Il numero è $l(K - n \infty)$, il numero di lacune maggiori di $n$. È massimo in $n = 0$, dove vale $4$, e vale $0$ per la prima volta in $n = 7 = 2g - 1$.
:::

::: solution exr:rroc-lean-count
```lean
import Mathlib.Data.Finset.Prod

example : ((Finset.range 6 ×ˢ Finset.range 2).filter
    (fun p => 2 * p.1 + 5 * p.2 ≤ 10)).card = 9 := by
  decide
```

Vengono contati i sei monomi $1, x, \dots, x^5$ e i tre monomi $y, xy, x^2 y$.
:::
