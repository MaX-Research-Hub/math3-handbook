---
title: Spazi CAT(0)
source: content/G17-geometric-group-theory/09-cat-zero-spaces/02-catz-definition.md
source_hash: "16e8a5b3"
translator: agent
reviewed_by: ""
---

::: definition def:catz-space (Spazio CAT(0))
Un triangolo in uno spazio geodetico $X$ è **sottile** se $d(u, v) \leq |\bar u - \bar v|$ per tutti i punti $u, v$ sui suoi lati e per i loro punti di confronto $\bar u, \bar v$. Uno **spazio CAT(0)** è uno spazio geodetico in cui ogni triangolo è sottile.
:::

Il nome è dovuto a Gromov. Le lettere stanno per Cartan, Aleksandrov e Toponogov, e $0$ è la curvatura del piano. Qui «sottile» non ha il significato della @def:hypg-slim: non c'è nessuna costante $\delta$, e sono ammessi triangoli piatti grandi quanto vuoi. Per verificare la definizione bastano un vertice e un punto medio (@fig:catz-cn).

::: figure fig:catz-cn {fig=g17-catz-cn width=0.95}
Un triangolo nel modello del disco di $\mathbb{H}^2$ e il suo triangolo di confronto. La mediana $[p, m]$ a sinistra è più corta di quella a destra. La disuguaglianza CN confronta il suo quadrato con i quadrati dei lati.
:::

::: proposition prop:catz-cn (La disuguaglianza CN)
Per uno spazio geodetico $X$ questi enunciati sono equivalenti.

1. $X$ è uno spazio CAT(0).
2. Per ogni $p \in X$ e ogni geodetica $c \colon [0, L] \to X$ la funzione $s \mapsto d(p, c(s))^2 - s^2$ è convessa.
3. Per tutti $p, x, y \in X$ e ogni punto medio $m$ di una geodetica $[x, y]$ si ha
$$ d(p, m)^2 \leq \tfrac12 d(p, x)^2 + \tfrac12 d(p, y)^2 - \tfrac14 d(x, y)^2 . $$ {#eq:catz-cn}
:::

::: proof
Per $s = (1 - t)a + tb$ si ha $s^2 = (1 - t)a^2 + tb^2 - t(1 - t)(a - b)^2$. Quindi l'enunciato 2 dice che per ogni punto $z$ alla frazione $t$ di una geodetica $[x, y]$
$$ d(p, z)^2 \leq (1 - t)\, d(p, x)^2 + t\, d(p, y)^2 - t(1 - t)\, d(x, y)^2 . $$ {#eq:catz-fraction}
Per l'@eq:catz-stewart il secondo membro è $|\bar p - \bar z|^2$. Quindi 1 implica 2, e 2 implica 3 con $t = \frac12$.

*3 implica 2.* Per 3 la funzione $f(s) = d(p, c(s))^2 - s^2$ soddisfa $f(\frac{a+b}{2}) \leq \frac12 f(a) + \frac12 f(b)$. Per induzione su $k$ ottieni $f((1 - t)a + tb) \leq (1 - t)f(a) + tf(b)$ per tutte le frazioni $t = \frac{j}{2^k}$ in $[0, 1]$. Poiché $f$ è continua, questo vale per ogni $t \in [0, 1]$.

*2 implica 1.* Siano $u$ e $v$ punti sui lati di un triangolo $p, x, y$. Se tutti e due stanno sullo stesso lato, allora $d(u, v) = |\bar u - \bar v|$. Quindi supponi $u \in [p, x]$ e $v \in [p, y]$, con $u$ alla frazione $t$. Prima di tutto $d(x, v) \leq |\bar x - \bar v|$ per l'@eq:catz-fraction applicata al vertice $x$ e al lato $[p, y]$. Poi l'@eq:catz-fraction per il punto $v$ e la geodetica $[p, x]$ dà
$$ d(u, v)^2 \leq (1 - t)\, d(v, p)^2 + t\, d(v, x)^2 - t(1 - t)\, d(p, x)^2 . $$
Se sostituisci $d(v, x)$ con $|\bar v - \bar x|$, il secondo membro non diminuisce e per l'@eq:catz-stewart diventa $|\bar u - \bar v|^2$.
:::

L'@eq:catz-cn è la **disuguaglianza CN** di Bruhat e Tits. Nel piano è un'uguaglianza. Basta trovare per ogni $x, y$ un punto medio $m$ che la soddisfi per ogni $p$: se $m'$ fosse un altro punto medio, allora per $p = m'$ avremmo $d(m', m)^2 \leq 0$, quindi $m' = m$.

Useremo spesso la conseguenza seguente. Siano $p, q, r, s \in X$ e sia $m$ il punto medio di $[p, r]$. Allora $d(q, s)^2 \leq (d(q, m) + d(m, s))^2 \leq 2d(q, m)^2 + 2d(m, s)^2$, e la disuguaglianza CN per $q$ e per $s$ dà
$$ d(p, r)^2 + d(q, s)^2 \leq d(p, q)^2 + d(q, r)^2 + d(r, s)^2 + d(s, p)^2 . $$ {#eq:catz-four-points}
Per un parallelogramma nel piano vale l'uguaglianza.

::: proposition prop:catz-geodesics (Geodetiche negli spazi CAT(0))
Sia $X$ uno spazio CAT(0).

1. Due punti qualsiasi $x, y$ sono uniti da un'unica geodetica $[x, y]$.
2. Siano $z$ e $z'$ i punti alla frazione $t$ rispettivamente di $[x, y]$ e di $[x', y']$. Allora
$$ d(z, z') \leq (1 - t)\, d(x, x') + t\, d(y, y') . $$ {#eq:catz-convex}
3. Quindi $z$ dipende continuamente da $x$, $y$ e $t$, le palle sono convesse e $X$ è contraibile.
4. Sia $I$ un intervallo e sia $c \colon I \to X$ una geodetica locale: ogni $s \in I$ ha un intorno in $I$ su cui $c$ conserva le distanze. Allora $c$ conserva tutte le distanze.
:::

::: proof
1. Siano $c$ e $c'$ geodetiche da $x$ a $y$. Il triangolo con vertice $p = c'(s)$ e lato $c$ ha come triangolo di confronto un segmento. Lì $p$ e $c(s)$ hanno lo stesso punto di confronto, quindi $c'(s) = c(s)$.
2. Per $x = x'$ i due punti stanno su due lati del triangolo $x, y, y'$. La distanza dei loro punti di confronto è $t\,d(y, y')$. Il caso generale segue con una diagonale (@exr:catz-convex-distance).
3. La prima affermazione segue dall'@eq:catz-convex. Per $x' = y' = p$ la disuguaglianza dà $d(z, p) \leq \max(d(x, p), d(y, p))$, quindi $B(p, r)$ è convessa. Fissato $o \in X$, manda $(x, t)$ nel punto alla frazione $t$ di $[o, x]$. Questa è un'omotopia da un'applicazione costante all'identità.
4. Possiamo supporre $I = [0, L]$. Sia $b$ il più grande numero tale che $c$ conserva le distanze su $[0, b]$. Supponi che $b < L$. Si ha $b > 0$ e $c$ conserva le distanze su $[b - \epsilon, b + \epsilon]$ per un $\epsilon > 0$ con $\epsilon < b$ e $b + \epsilon \leq L$. Per la @prop:catz-cn la funzione $f(s) = d(c(0), c(s))^2 - s^2$ è convessa su questo intervallo. È $0$ per $s \leq b$, quindi $f(s) \geq 0$ per $s > b$. Quindi $d(c(0), c(b + \epsilon)) \geq b + \epsilon$. Per $0 \leq s \leq s' \leq b + \epsilon$ gli estremi dei tre pezzi di $c$ hanno distanze al più $s$, $s' - s$ e $b + \epsilon - s'$, poiché $c$ è una geodetica locale. La loro somma è almeno $b + \epsilon$, quindi tutte e tre sono uguaglianze e $d(c(s), c(s')) = s' - s$. Questo contraddice la scelta di $b$.
:::

Un insieme $C \subseteq X$ è convesso se $[x, y] \subseteq C$ per ogni $x, y \in C$. Per la parte 2, date due geodetiche con lo stesso intervallo di parametri, la funzione $s \mapsto d(c(s), c'(s))$ è convessa.

::: proposition prop:catz-examples (Esempi)
Questi spazi sono CAT(0).

1. Uno spazio vettoriale reale con un prodotto scalare, quindi $E^n$ e ogni spazio di Hilbert reale.
2. Un albero con lati di lunghezza $1$, anche se in un vertice si incontrano infiniti lati.
3. Il piano iperbolico $\mathbb{H}^2$.
4. Il prodotto $X \times Y$ di due spazi CAT(0) con la distanza $d((x, y), (x', y'))^2 = d(x, x')^2 + d(y, y')^2$.
:::

::: proof
1. I segmenti sono geodetiche e l'@eq:catz-stewart vale in ogni spazio con prodotto scalare con la stessa dimostrazione. Il suo caso $t = \frac12$ è l'@eq:catz-cn con il segno di uguale per il punto medio $m = \frac{x + y}{2}$.
2. Due punti $x, y$ sono uniti da un cammino senza ritorni, che è la geodetica. Sia $o$ l'ultimo punto comune ai cammini da $p$ a $x$ e da $p$ a $y$. Poni $a = d(p, o)$, $b = d(x, o)$ e $c = d(y, o)$, con $b \geq c$. Il punto medio $m$ di $[x, y]$ sta su $[x, o]$ alla distanza $\frac{b - c}{2}$ da $o$. Quindi $d(p, m) = a + \frac{b - c}{2}$ e
$$ \tfrac12(a + b)^2 + \tfrac12(a + c)^2 - \tfrac14(b + c)^2 - \bigl( a + \tfrac{b - c}{2} \bigr)^2 = 2ac \geq 0 . $$
3. Prendi un triangolo in $\mathbb{H}^2$ con lati $a, b, c$ e angolo $\gamma$ opposto a $c$. Dimostriamo che $c^2 \geq a^2 + b^2 - 2ab\cos\gamma$. La funzione $\varphi(w) = \cosh\sqrt w = \sum_{k \geq 0} \frac{w^k}{(2k)!}$ è crescente e convessa per $w \geq 0$. Quindi $h(s) = \varphi(a^2 + b^2 - 2abs)$ è convessa per $s \in [-1, 1]$, con valori $h(\pm 1) = \cosh(a \mp b) = \cosh a \cosh b \mp \sinh a \sinh b$ agli estremi. Una funzione convessa sta sotto la sua corda. Con $s = \cos\gamma$ e l'@eq:qiso-cosine
$$ \varphi(a^2 + b^2 - 2ab\cos\gamma) \leq \cosh a \cosh b - \cos\gamma \sinh a \sinh b = \cosh c = \varphi(c^2) , $$
e l'affermazione segue, poiché $\varphi$ è crescente. Ora sia $m$ il punto medio di $[x, y]$ e sia $\gamma$ l'angolo tra $[m, p]$ e $[m, x]$. L'angolo tra $[m, p]$ e $[m, y]$ è $\pi - \gamma$. Somma le due affermazioni per i triangoli $p, m, x$ e $p, m, y$. I termini con $\cos\gamma$ si cancellano e ottieni l'@eq:catz-cn.
4. Due geodetiche di lunghezze $a$ e $b$, percorse con velocità costanti $\frac{a}{L}$ e $\frac{b}{L}$ con $L = \sqrt{a^2 + b^2} > 0$, formano una geodetica di $X \times Y$. Quindi i punti medi $m$ di $[x, x']$ e $n$ di $[y, y']$ danno un punto medio $(m, n)$. La somma delle disuguaglianze CN per $X$ e per $Y$ è quella per $(m, n)$.
:::

Quindi il prodotto di due alberi e il prodotto di un albero e una retta sono CAT(0). Una circonferenza, una sfera e il piano con la norma del massimo non sono CAT(0), poiché alcuni punti sono uniti da più di una geodetica.

::: check chk:catz-definition
1. Per quali punti $p, x, y$ di un albero l'@eq:catz-cn è un'uguaglianza?
2. Siano $x, y$ punti di uno spazio CAT(0) con $d(x, y) = 2$, e siano $d(p, x) \leq 1.1$ e $d(p, y) \leq 1.1$. Quanto può essere lontano $p$ dal punto medio di $[x, y]$?
:::
