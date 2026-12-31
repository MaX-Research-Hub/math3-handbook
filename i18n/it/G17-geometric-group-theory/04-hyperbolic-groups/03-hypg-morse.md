---
title: Le quasi-geodetiche restano vicine
source: content/G17-geometric-group-theory/04-hyperbolic-groups/03-hypg-morse.md
source_hash: "3d43c8d3"
translator: agent
reviewed_by: ""
---

Nel piano una quasi-geodetica può allontanarsi molto dal segmento che unisce i suoi estremi (@prop:qiso-spiral). In uno spazio iperbolico questo non può succedere, poiché un percorso attorno a una palla grande è esponenzialmente lungo. Una semicirconferenza di raggio $D$ in $\mathbb{H}^2$ ha lunghezza $\pi \sinh D$ (@fig:hypg-morse).

::: figure fig:hypg-morse {fig=g17-hypg-morse width=1.0}
(a) Una quasi-geodetica nel disco e la geodetica tra i suoi estremi. La regione è l'intorno di raggio $1$ della geodetica. (b) Percorsi attorno ai dischi di raggio $1$, $2$ e $3$ con centro su una geodetica. Le loro lunghezze sono $3.69$, $11.39$ e $31.47$, e i diametri hanno lunghezza $2$, $4$ e $6$.
:::

## Lemma di Morse

Qui un cammino è continuo e ha lunghezza finita.

::: lemma lem:hypg-exponential (I cammini brevi restano vicini)
Sia $X$ $\delta$-iperbolico e sia $c$ un cammino da $p$ a $q$ di lunghezza al più $2^N$ per un intero $N \geq 0$. Allora ogni $x \in [p, q]$ ha distanza al più $N\delta + \frac12$ dall'immagine di $c$.
:::

::: proof
Se la lunghezza è al più $1$, allora $d(p, q) \leq 1$ e $x$ è entro $\frac12$ da $p$ o da $q$. Procediamo per induzione. Sia $m$ il punto che divide $c$ in due metà. Il triangolo $p, m, q$ è sottile, quindi $x$ è entro $\delta$ da un punto $x'$ di $[p, m]$ o di $[m, q]$. Ogni metà ha lunghezza al più $2^{N-1}$, quindi $x'$ è entro $(N-1)\delta + \frac12$ dall'immagine di $c$.
:::

Una quasi-geodetica può presentare salti, quindi la sostituiamo con un cammino.

::: lemma lem:hypg-taming (Quasi-geodetiche e cammini)
Sia $\gamma \colon [a, b] \to X$ una quasi-geodetica con le costanti $(L, C)$ in uno spazio geodetico. Esiste un cammino $c$ da $\gamma(a)$ a $\gamma(b)$ con le seguenti proprietà.

1. Ogni punto di $c$ è entro $L + C$ da un punto di $\gamma$, e ogni punto di $\gamma$ è entro $L + C$ da un punto di $c$.
2. La parte di $c$ tra due suoi punti qualsiasi $x, y$ ha lunghezza al più $k_1 d(x, y) + k_2$, dove $k_1 = L(L + C)$ e $k_2 = (L + C)(3L(L + C) + 2)$.
:::

::: proof
I nodi sono $a$, $b$ e gli interi compresi tra loro. Sia $c$ composto dalle geodetiche tra le immagini di nodi consecutivi. Ognuna di queste ha lunghezza al più $L + C$. Questo dà la proprietà 1.

Siano $m$ e $n$ i nodi estremi dei pezzi contenenti $x$ e $y$, in modo che la parte di $c$ da $\gamma(m)$ a $\gamma(n)$ contenga tutti e due. Ha al più $|m - n| + 2$ pezzi. Inoltre $d(\gamma(m), \gamma(n)) \leq d(x, y) + 2(L + C)$, quindi
$$ |m - n| \leq L\bigl( d(x, y) + 2(L + C) + C \bigr) \leq L \, d(x, y) + 3L(L + C) . $$
Moltiplica $|m - n| + 2$ per $L + C$.
:::

::: theorem thm:hypg-morse (Lemma di Morse)
Per ogni $\delta \geq 0$, $L \geq 1$ e $C \geq 0$ esiste un numero $R$ con questa proprietà. Sia $X$ $\delta$-iperbolico, sia $\gamma \colon [a, b] \to X$ una quasi-geodetica con le costanti $(L, C)$ e sia $[p, q]$ una geodetica da $p = \gamma(a)$ a $q = \gamma(b)$. Allora ogni punto di $[p, q]$ è entro $R$ da un punto di $\gamma$, e ogni punto di $\gamma$ è entro $R$ da un punto di $[p, q]$. Questo è il **lemma di Morse per le quasi-geodetiche**.
:::

::: proof
Prendi il cammino $c$ del @lem:hypg-taming. Sia $D$ la massima distanza di un punto di $[p, q]$ dall'immagine di $c$ e sia $x$ un punto con questa distanza.

*Una maggiorazione per $D$.* Sia $y \in [p, x]$ con distanza $2D$ da $x$, oppure sia $y = p$ se $d(p, x) < 2D$. Sia $y'$ un punto di $c$ con $d(y, y') \leq D$, e sia $y' = p$ se $y = p$. Prendi $z \in [x, q]$ e $z'$ allo stesso modo. Andiamo da $y$ a $y'$ lungo una geodetica, poi lungo $c$ fino a $z'$, poi lungo una geodetica fino a $z$. Questo cammino resta all'esterno della palla aperta di raggio $D$ centrata in $x$. Per $c$ questa è la scelta di $D$, e per $y \neq p$ i punti di $[y, y']$ hanno distanza almeno $2D - D$ da $x$. Poiché $d(y', z') \leq 6D$, la sua lunghezza è al più $\Lambda = 2D + 6k_1D + k_2$. Sia $N$ il più piccolo intero con $N \geq 0$ e $2^N \geq \Lambda$. Poiché $\Lambda \geq k_2 \geq 1$, si ha $N \leq \log_2 \Lambda + 1$. Per il @lem:hypg-exponential
$$ D \leq \delta \bigl( \log_2( (6k_1 + 2)D + k_2 ) + 1 \bigr) + \tfrac12 . $$ {#eq:hypg-morse-bound}
Il secondo membro cresce più lentamente di $D$. Quindi $D$ è limitato da un numero $D_0$ che dipende solo da $\delta, L, C$.

*Il cammino resta vicino a $[p, q]$.* Sia $u$ un punto di $c$. Divide $c$ in due parti. Ogni punto di $[p, q]$ è entro $D_0$ da una di queste due parti, i punti che corrispondono a ogni parte formano un insieme chiuso, e i due insiemi contengono $p$ e $q$. Poiché $[p, q]$ è connesso, qualche $w \in [p, q]$ è entro $D_0$ da un punto $v_1$ della prima parte e da un punto $v_2$ della seconda. Allora $d(v_1, v_2) \leq 2D_0$ e $u$ sta tra loro su $c$. Quindi $u$ ha distanza al più $\frac12(2k_1D_0 + k_2)$ da $v_1$ o $v_2$, e al più $D_0(1 + k_1) + \frac12 k_2$ da $w$. Il numero $R = D_0(1 + k_1) + \frac12 k_2 + L + C$ ha tutte e due le proprietà.
:::

::: corollary cor:hypg-invariant (Spazi iperbolici e quasi-isometrie)
Sia $f \colon X \to Y$ un embedding quasi-isometrico di spazi geodetici con le costanti $(L, C)$. Se $Y$ è $\delta$-iperbolico, allora $X$ è iperbolico con costante $L(2R + \delta + C)$, dove $R$ è il numero del @thm:hypg-morse. Quindi se due spazi geodetici sono quasi-isometrici, tutti e due sono iperbolici oppure nessuno lo è.
:::

::: proof
Sia $p$ un punto del lato $[x, y]$ di un triangolo $x, y, z$ in $X$. L'applicazione $f$ manda ogni lato su una quasi-geodetica con le costanti $(L, C)$. Quindi $f(p)$ è entro $R$ da un punto di $[f(x), f(y)]$. Questo punto è entro $\delta$ da un punto di $[f(y), f(z)]$ o di $[f(x), f(z)]$, e quest'ultimo è entro $R$ da $f(q)$ per un punto $q$ di $[y, z]$ o di $[x, z]$. Quindi $d(f(p), f(q)) \leq 2R + \delta$ e $d(p, q) \leq L(2R + \delta + C)$. L'ultima frase segue dalla @prop:qiso-inverse.
:::

Quindi $\mathbb{R}^2$ non ha embedding quasi-isometrici in $\mathbb{H}^2$ né in un albero.

## Raggi e rette

Un raggio è una geodetica $[0, \infty) \to X$, e una retta geodetica è una geodetica $\mathbb{R} \to X$.

::: lemma lem:hypg-limit (Limiti di geodetiche)
Sia $X$ uno spazio metrico proprio e sia $I$ uguale a $[0, \infty)$ o a $\mathbb{R}$. Siano $c_n \colon I_n \to X$ geodetiche su intervalli $I_n \subseteq I$ tali che ogni compatto di $I$ sia contenuto in $I_n$ per ogni $n$ sufficientemente grande. Se i punti $c_n(0)$ appartengono a una palla, allora una sottosuccessione converge a una geodetica $c \colon I \to X$, uniformemente su ogni compatto di $I$.
:::

::: proof
Per ogni razionale $t \in I$ i punti $c_n(t)$ appartengono a una palla compatta. Per un ragionamento diagonale una sottosuccessione converge per tutti i $t$ razionali. Sia $J \subseteq I$ un compatto e $\epsilon > 0$. Un numero finito di razionali di $I$ sono entro $\epsilon$ da ogni punto di $J$. Le $c_n$ non aumentano le distanze, quindi per $m, n$ grandi si ha $d(c_m(t), c_n(t)) \leq 3\epsilon$ per ogni $t \in J$. Uno spazio proprio è completo, quindi la successione converge uniformemente su $J$. Il limite conserva le distanze.
:::

::: corollary cor:hypg-rays (Lemma di Morse per raggi e rette)
Sia $X$ proprio e $\delta$-iperbolico e sia $\gamma \colon I \to X$ una quasi-geodetica con le costanti $(L, C)$, dove $I$ è $[0, \infty)$ o $\mathbb{R}$. Allora esiste una geodetica $c \colon I \to X$ tale che ogni punto di $c$ è entro $R + 1$ da un punto di $\gamma$, e ogni punto di $\gamma$ è entro $R + 1$ da un punto di $c$. Per $I = [0, \infty)$ puoi prendere $c(0) = \gamma(0)$.
:::

::: proof
Sia $c_n$ una geodetica da $\gamma(0)$ a $\gamma(n)$. Per $I = \mathbb{R}$ prendila da $\gamma(-n)$ a $\gamma(n)$, con il parametro scelto in modo che $d(c_n(0), \gamma(0)) \leq R$. Le distanze $d(\gamma(0), \gamma(\pm n))$ tendono a $\infty$, quindi il @lem:hypg-limit si applica e dà $c$ come limite di una sottosuccessione. Ogni $c_n(t)$ è entro $R$ da un punto di $\gamma$, quindi $c(t)$ è entro $R + 1$ da uno. Sia $t \in I$. Per $n \geq |t|$ il punto $\gamma(t)$ è entro $R$ da un qualche $c_n(s_n)$. Gli $s_n$ sono limitati, quindi per la convergenza uniforme $\gamma(t)$ è entro $R + 1$ da $c(s_n)$ per $n$ sufficientemente grande.
:::

## Gruppi iperbolici

::: definition def:hypg-group (Gruppo iperbolico)
Un **gruppo iperbolico** è un gruppo finitamente generato $G$ tale che il grafo di Cayley $\mathrm{Cay}(G, S)$ è iperbolico per qualche insieme finito di generatori $S$.
:::

I grafi di Cayley relativi a due insiemi finiti di generatori sono quasi-isometrici (@prop:qiso-first). Per il @cor:hypg-invariant uno è iperbolico esattamente quando lo è l'altro, ma $\delta$ può cambiare. Quando diciamo che $G$ è $\delta$-iperbolico, è fissato un insieme finito $S$. Un gruppo finitamente generato che è quasi-isometrico a un gruppo iperbolico è iperbolico.

::: example ex:hypg-groups (Primi esempi)
1. I gruppi finiti sono iperbolici, poiché i loro grafi di Cayley sono limitati. I gruppi liberi di rango finito hanno come grafo di Cayley un albero, quindi sono iperbolici.
2. Un gruppo che agisce geometricamente su uno spazio geodetico iperbolico proprio è iperbolico, per il @thm:qiso-svarc-milnor. Quindi $\pi_1(M_g)$ è iperbolico per $g \geq 2$ (@thm:qiso-octagon).
3. Un sottogruppo di indice finito in $G$ è iperbolico esattamente quando lo è $G$ (@exr:hypg-finite-index).
4. $\mathbb{Z}^2$ non è iperbolico, per l'@ex:hypg-lattice.
5. Sia $G = \mathbb{Z}/2 * \mathbb{Z}/3$ con generatori $c, u$ di ordine $2$ e $3$. Il suo grafo di Cayley semplice diventa un albero $T$ se riduci a un punto ogni triangolo per $u$ (@exr:wmet-triangle-tree). Siano $x, y$ vertici con immagini a distanza $n$ in $T$. Un cammino minimo tra loro ha $n$ lati per $c$ e al più un lato in ognuno degli $n + 1$ triangoli. Quindi $n \leq d(x, y) \leq 2n + 1$, il grafo è quasi-isometrico a un albero e $G$ è iperbolico.
:::

## Cammini geodetici su pezzi brevi

In uno spazio iperbolico i pezzi brevi di un cammino dicono qualcosa sull'intero cammino. Nel piano questo non vale: una circonferenza grande è quasi retta vicino a ogni punto. Sia $k > 0$. Una $k$-geodetica locale è un'applicazione $c \colon [a, b] \to X$ con $d(c(s), c(t)) = |s - t|$ per ogni $s, t$ con $|s - t| \leq k$.

::: theorem thm:hypg-local-geodesic (Geodetiche locali)
Sia $X$ $\delta$-iperbolico, $k > 8\delta$ e sia $c \colon [a, b] \to X$ una $k$-geodetica locale. Sia $\sigma$ una geodetica da $c(a)$ a $c(b)$.

1. Ogni punto di $c$ è entro $2\delta$ da $\sigma$.
2. Ogni punto di $\sigma$ è entro $3\delta$ da $c$.
3. Per ogni $s, t \in [a, b]$ si ha $\bigl( 1 - \frac{4\delta}{k} \bigr) |s - t| - 2\delta \leq d(c(s), c(t)) \leq |s - t|$. Quindi $c$ è una quasi-geodetica con le costanti $(2, 2\delta)$.
4. Se $a < b$, allora $c(a) \neq c(b)$.
:::

::: proof
Se $b - a \leq k$, allora $c$ è una geodetica. Allora valgono 3 e 4, e valgono anche 1 e 2 con $\delta$, poiché $c$ e $\sigma$ sono due lati di un triangolo con terzo lato di lunghezza $0$. Quindi supponi $b - a > k$.

1. Sia $x = c(t)$ il punto a massima distanza da $\sigma$. Scegli due punti $y = c(t_1)$ e $z = c(t_2)$ con $t_1 \leq t \leq t_2$ e $t_2 - t_1 \leq k$, tali che $t - t_1 > 4\delta$ oppure $t_1 = a$, e $t_2 - t > 4\delta$ oppure $t_2 = b$. Questo è possibile poiché $k > 8\delta$. Siano $y'$ e $z'$ i punti di $\sigma$ più vicini a $y$ e $z$. La parte di $c$ da $y$ a $z$ è una geodetica. Nel quadrilatero $y, z, z', y'$ essa è un lato, quindi $x$ è entro $2\delta$ da un punto $w$ su uno degli altri tre lati. Supponi che $w \in [y, y']$ e $t_1 > a$. Allora
$$ d(x, y') - d(y, y') \leq d(x, w) - d(w, y) \leq 2d(x, w) - d(x, y) < 4\delta - 4\delta = 0 . $$
Quindi $x$ è più vicino a $\sigma$ di $y$, una contraddizione. Il caso $w \in [z, z']$ con $t_2 < b$ è analogo. Se $t_1 = a$ oppure $t_2 = b$, allora $y = y'$ oppure $z = z'$ appartiene a $\sigma$. Quindi in tutti i casi $w \in \sigma$.

2. Sia $p \in \sigma$. I punti di $[a, b]$ la cui immagine è entro $2\delta$ dalla parte di $\sigma$ che precede $p$ formano un insieme chiuso contenente $a$. La parte successiva a $p$ dà un insieme chiuso contenente $b$. Per la parte 1 i due insiemi coprono $[a, b]$. Quindi qualche $x = c(t)$ è entro $2\delta$ da un punto $u$ che precede $p$ e da un punto $v$ che segue $p$. Nel triangolo $x, u, v$ il punto $p \in [u, v]$ è entro $\delta$ da $[x, u]$ o da $[x, v]$, quindi entro $3\delta$ da $x$.

3. La maggiorazione vale poiché ogni intervallo è unione di intervalli di lunghezza al più $k$. Ogni restrizione di $c$ è anch'essa una $k$-geodetica locale, quindi per la minorazione poni $s = a$ e $t = b$. Per $t \in [a, b]$ sia $h(t)$ la distanza da $c(a)$ a un punto di $\sigma$ entro $2\delta$ da $c(t)$, con $h(a) = 0$ e $h(b) = d(c(a), c(b))$. Per $|s - t| \leq k$ i numeri $|h(s) - h(t)|$ e $|s - t|$ differiscono al più di $4\delta$. Poni $g(t) = h(t + k) - h(t)$ per $a \leq t \leq b - k$. Allora $|g(t)| \geq k - 4\delta$. Se $|s - t| \leq \epsilon$, allora $|g(s) - g(t)| \leq 2\epsilon + 8\delta$, e per $\epsilon$ piccolo questo è minore di $2(k - 4\delta)$. Quindi $g(s)$ e $g(t)$ hanno lo stesso segno. Quindi tutte le $g(t)$ hanno il segno di $g(a) = h(a + k) \geq 0$, e $g(t) \geq k - 4\delta$. Scrivi $b - a = mk + r$ con un intero $m$ e $0 \leq r < k$. Poiché $h(a + r) \geq r - 2\delta$,
$$ d(c(a), c(b)) = h(b) \geq r - 2\delta + m(k - 4\delta) \geq \bigl( 1 - \tfrac{4\delta}{k} \bigr)(b - a) - 2\delta . $$

4. Se $c(a) = c(b)$, allora $\sigma$ è un solo punto e per la parte 1 ogni $c(t)$ è entro $2\delta$ da $c(a)$. Ma $d(c(a), c(a + k)) = k > 2\delta$.
:::

::: check chk:hypg-morse
1. Poni $\delta = 0$. Che cosa dice l'@eq:hypg-morse-bound per una quasi-geodetica continua in un albero?
2. In un albero, che cosa dice il @thm:hypg-local-geodesic per un $k$ piccolo?
3. Il cammino che percorre $n$ volte una circonferenza di lunghezza $1$ è una $\frac12$-geodetica locale, e la circonferenza è iperbolica. Perché il @thm:hypg-local-geodesic non si applica?
:::
