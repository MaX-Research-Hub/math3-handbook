---
title: Soluzioni
source: content/N3-real-analysis/05-continuous-maps/solutions.md
source_hash: "f56af6f8"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:mcont-continuity
1. Le applicazioni $(x, y) \mapsto x$ e $(x, y) \mapsto y$ sono continue per l'@ex:mcont-coordinates, quindi i prodotti $x^2 y$ e $xy$ sono continui per la @prop:mcont-composition. Il seno è continuo su $\mathbb{R}$, dunque $\sin(xy)$ è una composizione di applicazioni continue, e la differenza è continua.
2. Prendi $x_n = -1/n$. Allora $x_n \to 0$ e $f(x_n) = 0$, mentre $f(0) = 1$. Ogni punto di $\mathbb{Z}$ è isolato in $\mathbb{Z}$, quindi ogni applicazione su $\mathbb{Z}$ è continua, in particolare la restrizione di $f$.
3. Per ogni $t$ si ha $f(t) \le g(t) + d_\infty(f, g) \le \max g + d_\infty(f, g)$, dunque $\max f \le \max g + d_\infty(f, g)$. Scambiando $f$ e $g$ si ottiene $|\max f - \max g| \le d_\infty(f, g)$, e funziona $\delta = \varepsilon$.
:::

::: answer chk:mcont-open-preimage
1. L'insieme è l'intersezione della controimmagine di $\{ 1 \}$ tramite $x + y + z$ con le controimmagini di $[0, \infty)$ tramite le tre coordinate. Questi quattro insiemi sono chiusi per il @thm:mcont-open-preimage, e lo è anche la loro intersezione.
2. Prendi $f = \sin$ e $F = \{ 0 \}$. La controimmagine è l'insieme dei multipli di $\pi$, che non è limitato.
3. Sì, per entrambi. L'integrale $I$ è continuo rispetto a $d_1$ e a $d_\infty$ per l'@ex:mcont-integral, e l'insieme è la controimmagine dell'insieme aperto $(0, \infty)$.
:::

::: answer chk:mcont-homeomorphisms
1. L'applicazione $x \mapsto 1/x$ è una biiezione continua da $(0, 1)$ a $(1, \infty)$ ed è la propria inversa. L'esponenziale manda $\mathbb{R}$ su $(0, \infty)$, con inversa continua $\log$.
2. L'applicazione $f(x) = x^3$ è continua e crescente e manda $\mathbb{R}$ su $\mathbb{R}$. La sua inversa, la radice cubica, è continua per il @thm:continuous-inverse. La funzione $d(x, y) = |f(x) - f(y)|$ è una metrica, poiché $f$ è iniettiva, e $f$ è un'isometria da $(\mathbb{R}, d)$ su $(\mathbb{R}, |x - y|)$. Quindi gli insiemi aperti rispetto a $d$ sono le controimmagini tramite $f$ degli aperti usuali. Poiché $f$ è un omeomorfismo rispetto alla metrica usuale, questi sono gli aperti usuali.
3. Un omeomorfismo è una biiezione, quindi uno spazio omeomorfo a uno spazio finito è finito, e uno omeomorfo a uno spazio numerabile è numerabile. La proprietà che ogni palla sia finita non è topologica. Gli spazi $\mathbb{Z}$ e $\{ 1/n : n \ge 1 \}$ hanno solo punti isolati, quindi ogni sottoinsieme è aperto e ogni biiezione fra essi è un omeomorfismo. In $\mathbb{Z}$ ogni palla è finita, mentre la palla $B(1, 1)$ del secondo spazio contiene tutti i suoi punti.
:::

::: answer chk:mcont-compact
1. Per la disuguaglianza di Cauchy-Schwarz, $|x + y| \le \sqrt 2 \sqrt{x^2 + y^2} \le \sqrt 2$ sul disco. Quindi il valore massimo è $\sqrt 2$, in $(1/\sqrt 2, 1/\sqrt 2)$, e il minimo è $-\sqrt 2$, in $(-1/\sqrt 2, -1/\sqrt 2)$.
2. Per il @thm:mcont-extreme-value, $f$ ammette un valore minimo $c = f(p)$, e $c > 0$. Su $(0, 1]$ ciò non vale: $f(x) = x$ è positiva, con estremo inferiore $0$.
3. Sia $(t_n)$ una successione in $[0, 2\pi)$. Una sottosuccessione converge a un $t \in [0, 2\pi]$ rispetto alla metrica usuale. Se $t < 2\pi$, converge a $t$ anche rispetto a $d$, poiché $d(s, t) \le |s - t|$. Se $t = 2\pi$, allora $d(t_n, 0) = 2\pi - t_n \to 0$ lungo la sottosuccessione. Quindi lo spazio è sequenzialmente compatto. L'applicazione $f$ è una biiezione su $S$, e $|f(s) - f(t)| \le d(s, t)$, poiché una corda è minore o uguale all'arco. Per il @thm:mcont-compact-bijection è un omeomorfismo.
:::

::: answer chk:mcont-uniform
1. Per $x, y \ge 1$, $|1/x - 1/y| = |x - y|/(xy) \le |x - y|$. Quindi $L = 1$ è una costante di Lipschitz e $f$ è uniformemente continua.
2. Per $|x|$, la disuguaglianza triangolare inversa dà $\big||x| - |y|\big| \le |x - y|$, con uguaglianza per $x, y \ge 0$, quindi $\omega(\delta) = \delta$. Per il seno, $\sin x - \sin y = 2 \cos\tfrac{x + y}{2} \sin\tfrac{x - y}{2}$. Per $|x - y| \le \delta \le \pi$ il valore assoluto è al massimo $2 \sin(\delta/2)$, con uguaglianza per $x = \delta/2$, $y = -\delta/2$. Quindi $\omega(\delta) = 2 \sin(\delta/2)$.
3. Scegli $\delta$ per $\varepsilon = 1$. Un numero finito di punti $p_1, \dots, p_N$ di $(0, 1)$ basta perché ogni punto di $(0, 1)$ sia a distanza minore di $\delta$ da uno di essi. Allora $|f(x)| \le \max_k |f(p_k)| + 1$ per ogni $x$.
:::

::: answer chk:mcont-urysohn
1. Qui $d(x, A) = |x|$ e $d(x, B) = |x - 1|$. Quindi $g(x) = -x/(1 - 2x)$ su $(-\infty, 0]$, $g(x) = x$ su $[0, 1]$ e $g(x) = x/(2x - 1)$ su $[1, \infty)$.
2. La funzione $|\sin(\pi x)|$ è continua e i suoi zeri sono gli interi.
3. La funzione $f(x, y) = \min(1, |xy|)$ è continua, vale $0$ sull'asse $x$ e $1$ sull'iperbole. Nessuna funzione $f$ di questo tipo è uniformemente continua: i punti $(n, 0)$ e $(n, 1/n)$ distano $1/n$ e $f$ assume su di essi i valori $0$ e $1$.
:::

## Esercizi

::: solution exr:mcont-epsilon-delta
1. Sia $d_\infty((x, y), (a, b)) < \delta$ con $\delta \le 1$. Allora $|y| \le |b| + 1$ e $|xy - ab| \le |x - a|\, |y| + |a|\, |y - b| < \delta (|a| + |b| + 1)$. Quindi funziona $\delta = \min(1, \varepsilon / (|a| + |b| + 1))$.
2. Sia $|x - a| < \delta \le a/2$. Allora $x > a/2$ e $|1/x - 1/a| = |x - a|/(xa) < 2\delta/a^2 \le \varepsilon$ quando $\delta \le a^2\varepsilon/2$.
3. Abbiamo $x \le u + |x - u| \le \max(u, v) + d_\infty$ e nello stesso modo $y \le \max(u, v) + d_\infty$, dove $d_\infty = d_\infty((x, y), (u, v))$. Quindi $\max(x, y) \le \max(u, v) + d_\infty$ e per simmetria $|\max(x, y) - \max(u, v)| \le d_\infty$.
:::

::: solution exr:mcont-evaluation-lipschitz
1. $|f(0) + f(1) - g(0) - g(1)| \le |f(0) - g(0)| + |f(1) - g(1)| \le 2 d_\infty(f, g)$. Per $f = 1$ e $g = 0$ entrambi i membri valgono $2$, quindi nessuna costante minore funziona.
2. Questo è il punto 3 del @chk:mcont-continuity.
3. $\big|\int f^2 - \int g^2\big| \le \int |f - g|\, |f + g| \le d_\infty(f, g) (d_\infty(f, 0) + d_\infty(g, 0))$. Fissato $f$ e con $d_\infty(f, g) < 1$ l'ultimo fattore è al più $2 d_\infty(f, 0) + 1$, il che dà la continuità in $f$. Per le costanti $c$ e $c + h$ la differenza dei valori è $2ch + h^2$, e il rapporto $(2ch + h^2)/h = 2c + h$ non è limitato al crescere di $c$.
:::

::: solution exr:mcont-half-line
1. L'applicazione $x \mapsto x/(1 - x)$ è continua e crescente su $(0, 1)$, con limiti $0$ e $+\infty$ agli estremi. Risolvendo $y = x/(1 - x)$ si ottiene l'inversa $y \mapsto y/(1 + y)$, che è continua su $(0, \infty)$.
2. L'applicazione $x \mapsto \log(x/(1 - x))$ è una composizione di omeomorfismi $(0, 1) \to (0, \infty) \to \mathbb{R}$.
3. L'applicazione $x \mapsto x/(1 - |x|)$, con $|x| = d_2(x, 0)$, è continua sul disco aperto. Essa trasforma ogni semiretta uscente da $0$ in se stessa e dilata il segmento di lunghezza $1$ nell'intera semiretta, come nell'@ex:mcont-line-homeomorphism. L'inversa $y \mapsto y/(1 + |y|)$ è continua su $\mathbb{R}^2$.
:::

::: solution exr:mcont-distance-continuous
1. Per la disuguaglianza triangolare, $d(x, y) \le d(x, x') + d(x', y') + d(y', y)$, quindi $d(x, y) - d(x', y') \le d(x, x') + d(y, y')$. Scambiando i punti con e senza apice si ottiene l'altro segno.
2. Se $x_n \to x$ e $y_n \to y$, allora $d_1((x_n, y_n), (x, y)) \to 0$, e il punto 1 dà $|d(x_n, y_n) - d(x, y)| \to 0$.
3. La diagonale è l'insieme degli zeri della funzione continua $d$ su $X \times X$, quindi è chiusa per il @thm:mcont-open-preimage.
:::

::: solution exr:mcont-lipschitz-uniform
1. $d(g(f(x)), g(f(y))) \le L_2\, d(f(x), f(y)) \le L_2 L_1\, d(x, y)$.
2. Sia $d(f(x), f(y)) \le C d(x, y)^\alpha$ con $C > 0$. Per $\varepsilon > 0$ poni $\delta = (\varepsilon/C)^{1/\alpha}$. Allora $d(x, y) < \delta$ implica $d(f(x), f(y)) < C\delta^\alpha = \varepsilon$.
3. Per $h \ne 0$, $|f(x + h) - f(x)|/|h| \le C |h|^{\alpha - 1}$, che tende a $0$. Quindi $f'(x) = 0$ in ogni punto, e $f$ è costante per il teorema di Lagrange (@thm:mean-value).
4. Sia $D$ un maggiorante delle distanze. Per $\beta < \alpha$, $d(x, y)^\alpha = d(x, y)^\beta d(x, y)^{\alpha - \beta} \le D^{\alpha - \beta} d(x, y)^\beta$. Quindi la costante $C D^{\alpha - \beta}$ funziona con l'esponente $\beta$.
:::

::: solution exr:mcont-square-not-uniform
1. I punti $n$ e $n + 1/n$ distano $1/n$ e $(n + 1/n)^2 - n^2 = 2 + 1/n^2 > 2$. Quindi nessun $\delta$ va bene per $\varepsilon = 2$.
2. Per $|x - y| = s$ in $[-R, R]$ si ha $|x^2 - y^2| = s\, |x + y| \le s(2R - s)$, con uguaglianza per $x = R$, $y = R - s$. La funzione $s(2R - s)$ cresce fino a $s = R$. Quindi $\omega(\delta) = 2R\delta - \delta^2$ per $\delta \le R$ e $\omega(\delta) = R^2$ per $\delta \ge R$. Tende a $0$ per $\delta \to 0$.
3. I punti $x_n = 1/(2\pi n + \pi/2)$ e $y_n = 1/(2\pi n)$ si avvicinano tra loro, mentre $\sin(1/x_n) - \sin(1/y_n) = 1$. La funzione $x \sin(1/x)$ si estende a una funzione continua su $[0, 1]$ con valore $0$ in $0$, poiché $|x \sin(1/x)| \le x$. Sull'insieme compatto $[0, 1]$ è uniformemente continua per il @thm:mcont-heine-cantor, e lo è anche la sua restrizione.
4. Per l'@ex:mcont-powers, $|\sqrt x - \sqrt y| \le |x - y|^{1/2}$ su $[0, \infty)$, quindi $\sqrt x$ è hölderiana con esponente $\tfrac12$ e uniformemente continua. Non è una funzione lipschitziana, per l'@ex:mcont-sqrt-modulus.
:::

::: solution exr:mcont-closed-graph
1. Sia $(x_n, f(x_n)) \to (x, y)$ in $X \times Y$. Allora $x_n \to x$, quindi $f(x_n) \to f(x)$ per continuità, e inoltre $f(x_n) \to y$. I limiti sono unici, dunque $y = f(x)$ e $(x, y)$ appartiene al grafico. Per il @thm:mtop-closed-sequential il grafico è chiuso.
2. Il grafico è l'unione dell'iperbole $xy = 1$ e del punto $(0, 0)$. Entrambi sono chiusi, poiché l'iperbole è un insieme di livello di $xy$. La funzione non è continua in $0$, dato che $f(1/n) = n$.
3. Sia $x_n \to x$. Per la compattezza di $Y$, una sottosuccessione di $f(x_n)$ ammette una sottosuccessione che converge a un $y$. Lungo questa, $(x_n, f(x_n)) \to (x, y)$, quindi $(x, y)$ appartiene al grafico chiuso e $y = f(x)$. Una successione di cui ogni sottosuccessione ha una ulteriore sottosuccessione con limite $f(x)$ converge a $f(x)$. Altrimenti esisterebbero un $\varepsilon > 0$ e una sottosuccessione che resta a distanza almeno $\varepsilon$ da $f(x)$. Per la @prop:mcont-sequential, $f$ è continua.
:::

::: solution exr:mcont-pasting
1. Sia $F$ chiuso in $Y$. Allora $f^{-1}(F) = (A \cap f^{-1}(F)) \cup (B \cap f^{-1}(F))$. Il primo insieme è chiuso in $A$, quindi è della forma $A \cap C$ per un insieme chiuso $C$ di $X$, ed è chiuso in $X$ poiché $A$ è chiuso. Lo stesso vale per il secondo insieme. L'unione di due insiemi chiusi è chiusa.
2. Con $A$ e $B$ aperti, lo stesso ragionamento funziona con il punto (2) del @thm:mcont-open-preimage e gli insiemi aperti.
3. Sia $A = (-\infty, 0]$ e $B = (0, \infty)$, e sia $f = 0$ su $A$ e $f = 1$ su $B$. Le restrizioni sono costanti, quindi sono continue, e $f$ non è continua in $0$.
4. Le due formule coincidono in $1$, e $[0, 1]$ e $[1, 2]$ sono chiusi. Si applica il punto 1.
:::

::: solution exr:mcont-lean
Il primo enunciato combina la continuità dell'identità e di una costante. Il secondo e il terzo sono lemmi di Mathlib. L'ultimo riscrive la continuità con `Metric.continuous_iff`:

```lean
example {X : Type*} [MetricSpace X] (p : X) : Continuous fun x : X => dist x p :=
  continuous_id.dist continuous_const

example {X : Type*} [MetricSpace X] : Continuous fun q : X × X => dist q.1 q.2 :=
  continuous_dist

example {X Y : Type*} [MetricSpace X] [MetricSpace Y] {f : X → Y} {K : NNReal}
    (hf : LipschitzWith K f) : Continuous f :=
  hf.continuous

example {X Y : Type*} [MetricSpace X] [MetricSpace Y] {f : X → Y} (hf : Continuous f) :
    ∀ b, ∀ ε > 0, ∃ δ > 0, ∀ a, dist a b < δ → dist (f a) (f b) < ε :=
  Metric.continuous_iff.mp hf
```
:::

::: solution exr:mcont-closed-map
1. Sia $F$ chiuso nel compatto $K$. Allora $F$ è compatto (@prop:cpt-closed-subset), quindi $f(F)$ è compatto (@thm:mcont-compact-image) e chiuso (@prop:cpt-closed-bounded).
2. Per una biiezione $f$ con inversa $g$, la controimmagine $g^{-1}(F)$ è $f(F)$. Se $f$ è un'applicazione chiusa, le controimmagini di insiemi chiusi tramite $g$ sono chiuse e $g$ è continua. Con il punto 1 si ottiene il @thm:mcont-compact-bijection.
3. L'insieme $[\pi, 2\pi)$ è chiuso in $[0, 2\pi)$, come intersezione di $[0, 2\pi)$ con l'insieme chiuso $[\pi, 2\pi]$. La sua immagine è la semicirconferenza inferiore private del punto $(1, 0)$. Questo punto è limite di $f(2\pi - 1/n)$, quindi l'immagine non è chiusa.
4. L'iperbole $xy = 1$ è chiusa e la sua proiezione è $\mathbb{R} \setminus \{ 0 \}$, che non è chiusa. Sia $K$ compatto e $F$ chiuso in $\mathbb{R} \times K$, e sia $x_n \to x$ con $(x_n, k_n) \in F$. Una sottosuccessione di $(k_n)$ converge a un $k \in K$. Lungo di essa $(x_n, k_n) \to (x, k)$, quindi $(x, k) \in F$ e $x$ appartiene alla proiezione di $F$.
:::

::: solution exr:mcont-heine-cantor-lebesgue
1. Ciascun $U_x$ è aperto per il @thm:mcont-open-preimage, e contiene $x$.
2. Sia $d(y, z) < \delta$. La palla $B(y, \delta)$ contiene $z$ ed è contenuta in qualche $U_x$. Quindi sia $f(y)$ sia $f(z)$ appartengono a $B(f(x), \varepsilon/2)$ e $d(f(y), f(z)) < \varepsilon$.
3. Lo spazio $(0, 1]$ non è compatto, e il ricoprimento del punto 1 per $1/x$ non ha numero di Lebesgue. Intorno a $0$ gli insiemi $U_x$ diventano più corti di qualsiasi $\delta$ fissato.
:::

::: solution exr:mcont-circle-interval
1. Poiché $h$ è suriettiva, esistono punti $a, b \in S$ tali che $h(a) = 0$ e $h(b) = 1$. Sono distinti da $p$ e dividono la circonferenza in due archi, uno dei quali non contiene $p$. Sia $\gamma$ un cammino lungo quell'arco da $a$ a $b$, dato da $t \mapsto (\cos(\theta_0 + t\theta), \sin(\theta_0 + t\theta))$ per opportuni angoli.
2. La funzione $h \circ \gamma$ è continua su $[0, 1]$, con valore $0$ in $0$ e valore $1$ in $1$. Per il @thm:intermediate-value assume il valore $\tfrac12$ per un opportuno $t$. Allora $h(\gamma(t)) = h(p)$, quindi $\gamma(t) = p$ poiché $h$ è iniettiva. Ciò contraddice la scelta dell'arco.
3. Sia $h \colon \mathbb{R}^2 \to \mathbb{R}$ un omeomorfismo, $p$ un punto e $c = h(p)$. Scegli $a$ e $b$ con $h(a) < c < h(b)$. Un cammino da $a$ a $b$ composto da uno o due segmenti evita $p$. Il teorema dei valori intermedi per $h$ lungo il cammino fornisce un punto del cammino con valore $c$, e quindi il punto $p$, il che è una contraddizione.
4. L'intervallo $[0, 1]$ è compatto mentre $[0, 1)$ non lo è, quindi si applica la @prop:mcont-topological. Sia $h \colon [0, 1) \to (0, 1)$ un omeomorfismo e $c = h(0)$. Da ciascuna parte di $c$ ci sono punti di $(0, 1)$, e sono $h(a)$ e $h(b)$ con $a, b > 0$. Il segmento tra $a$ e $b$ evita $0$, e il teorema dei valori intermedi per $h$ su di esso porta a una contraddizione come nel punto 2.
:::

::: solution exr:mcont-totally-bounded-image
1. Sia $\varepsilon > 0$, e scegli il $\delta$ corrispondente per la continuità uniforme. Sia $\{ a_1, \dots, a_n \}$ una $\delta$-rete di $A$ con punti di $A$ (@prop:cpt-net-inside). Per $x \in A$ qualche $a_i$ soddisfa $d(x, a_i) < \delta$, quindi $d(f(x), f(a_i)) < \varepsilon$. Dunque i punti $f(a_i)$ formano una $\varepsilon$-rete finita di $f(A)$.
2. La funzione $1/x$ manda l'insieme totalmente limitato $(0, 1]$ su $[1, \infty)$, che non è limitato.
3. Un insieme limitato di $\mathbb{R}^m$ è totalmente limitato per la @prop:cpt-rm-totally-bounded. La sua immagine è totalmente limitata per il punto 1, e quindi è limitata.
4. L'insieme $(0, 1)$ è denso in $[0, 1]$ e $\mathbb{R}$ è completo. Per il @thm:cmpl-extension, $f$ si estende a una funzione uniformemente continua su $[0, 1]$.
:::

::: solution exr:mcont-distance-compact-closed
1. La funzione $(a, b) \mapsto d(a, b)$ è continua sullo spazio compatto $K \times L$, per l'@exr:mcont-distance-continuous e la @prop:cpt-product-two. Ammette un valore minimo per il @thm:mcont-extreme-value.
2. Sia $r = d(K, F)$ e sia $F'$ l'insieme dei $b \in F$ tali che $d(b, K) \le r + 1$. È chiuso, come intersezione di $F$ con un insieme chiuso, e non vuoto. È limitato, poiché $K$ è limitato. Dunque $F'$ è compatto per il @thm:cpt-heine-borel, e $d(K, F') = r$. Il punto 1 fornisce i punti.
3. I punti $x_n = (1 + 1/n) e^{(n)}$ soddisfano $d_2(x_m, x_n) > \sqrt 2$ per $m \ne n$. Quindi nessuna successione di punti distinti di $F = \{ x_n \}$ converge, e $F$ è chiuso. Le distanze $d_2(0, x_n) = 1 + 1/n$ hanno estremo inferiore $1$, che nessun punto di $F$ raggiunge.
:::

::: solution exr:mcont-tietze
1. Sia $A_- = \{ x \in A : u(x) \le -c/3 \}$ e $A_+ = \{ x \in A : u(x) \ge c/3 \}$. Sono chiusi in $A$, e quindi chiusi in $X$ poiché $A$ è chiuso, e sono disgiunti. Se entrambi sono non vuoti, sia $g$ la funzione della @prop:mcont-urysohn per essi e poni $v = (c/3)(2g - 1)$. Su $A_-$ si ha $v = -c/3$ e $u \in [-c, -c/3]$. Su $A_+$ si ha $v = c/3$ e $u \in [c/3, c]$. Altrove su $A$ entrambi stanno in $[-c/3, c/3]$. In ogni caso $|u - v| \le 2c/3$. Se solo $A_+$ è vuoto, prendi $v = -c/3$, se solo $A_-$ è vuoto, prendi $v = c/3$, e se entrambi sono vuoti, prendi $v = 0$.
2. Applica il punto 1 a $u_0 = f$ con $c = 1$, e ottieni $v_1$. L'errore $u_1 = f - v_1$ su $A$ ha valori in $[-\tfrac23, \tfrac23]$. Applica il punto 1 a $u_1$ con $c = \tfrac23$, e così via. Al passo $n$ l'errore $u_{n-1}$ è limitato da $(\tfrac23)^{n-1}$, e $v_n$ da $\tfrac13 (\tfrac23)^{n-1}$.
3. La serie converge in ogni punto, per confronto con una serie geometrica, e $|F| \le \sum_n \tfrac13 (\tfrac23)^{n-1} = 1$. Su $A$, la limitazione dell'errore $(\tfrac23)^n$ tende a $0$, quindi $F = f$. Sia $S_N = v_1 + \dots + v_N$. Allora $|F - S_N| \le (\tfrac23)^N$ su $X$. Dati $x$ e $\varepsilon > 0$, scegli $N$ tale che $(\tfrac23)^N < \varepsilon/3$, e poi $\delta$ tale che $|S_N(y) - S_N(x)| < \varepsilon/3$ per $d(x, y) < \delta$. Allora $|F(y) - F(x)| < \varepsilon$.
4. Sia $\varphi(y) = y/(1 + |y|)$, un omeomorfismo da $\mathbb{R}$ su $(-1, 1)$. Il punto 3 estende $\varphi \circ f$ a una funzione continua $F \colon X \to [-1, 1]$. L'insieme $D$ in cui $|F| = 1$ è chiuso e disgiunto da $A$. Se $D$ è vuoto, poni $G = F$. Altrimenti sia $g$ la funzione della @prop:mcont-urysohn con $g = 0$ su $A$ e $g = 1$ su $D$, e poni $G = (1 - g) F$. Allora $G = F$ su $A$, e $|G| < 1$ ovunque. La funzione $\varphi^{-1} \circ G$ è continua su $X$ ed estende $f$.
:::

::: solution exr:mcont-hilbert-curve
1. Sia $m \ge n$ e $t \in [0, 1]$. Scegli $k$ tale che $t \in I_{n,k}$. L'intervallo $I_{n,k}$ è l'unione di $4^{m-n}$ intervalli $I_{m,j}$, e $t$ appartiene a uno di essi. Poiché i quadrati stanno uno dentro l'altro, $Q_{m,j} \subseteq Q_{n,k}$. Quindi sia $h_m(t)$ che $h_n(t)$ appartengono a $Q_{n,k}$, il cui diametro è $\sqrt 2 \cdot 2^{-n}$.
2. Per il punto 1, le coordinate di $h_n$ formano successioni di Cauchy rispetto a $d_\infty$ in $C[0, 1]$, che è completo (@cor:cmpl-continuous-functions). Quindi $h_n \to h$ uniformemente, e $h$ è continua. Per $t \in I_{n,k}$, i punti $h_m(t)$ con $m \ge n$ appartengono all'insieme chiuso $Q_{n,k}$, e lo stesso vale per il loro limite.
3. L'immagine $h([0, 1])$ è compatta per il @thm:mcont-compact-image, quindi è chiusa. Interseca ogni $Q_{n,k}$, per il punto 2. Ogni punto di $Q$ appartiene a qualche $Q_{n,k}$ per ogni $n$, quindi dista al più $\sqrt 2 \cdot 2^{-n}$ dall'immagine. Dunque l'immagine è densa e chiusa, e coincide con tutto $Q$.
4. Se $|s - t| \le 4^{-n}$, allora $s$ e $t$ appartengono allo stesso intervallo $I_{n,k}$ oppure a due intervalli consecutivi. Le loro immagini appartengono a un quadrato o a due quadrati con un lato in comune, che formano un rettangolo di diametro $\sqrt 5 \cdot 2^{-n}$. Dati $s \ne t$, scegli $n$ tale che $4^{-n-1} < |s - t| \le 4^{-n}$. Allora $2^{-n} < 2|s - t|^{1/2}$, quindi $d_2(h(s), h(t)) \le 2\sqrt 5\, |s - t|^{1/2}$.
5. Se $h$ fosse iniettiva, sarebbe un omeomorfismo da $[0, 1]$ su $Q$ per il @thm:mcont-compact-bijection. Sia $p = h(\tfrac12)$. Un cammino composto da uno o due segmenti in $Q$ da $h(0)$ a $h(1)$ evita $p$. La sua immagine tramite $h^{-1}$ è una funzione reale continua da $0$ a $1$ che non assume mai il valore $\tfrac12$. Questo contraddice il teorema dei valori intermedi.
:::

::: solution exr:mcont-modulus-compute
1. Il pacchetto `examples/N3/modulus` fa questo. I suoi test recuperano $\omega(\delta) = \sqrt{\delta}$ nei passi $k/1024$ per $k = 1, 2, 4, \dots, 1024$ con un errore inferiore a $10^{-15}$. Su un cammino casuale con $600$ punti, la finestra mobile e il controllo di tutte le coppie danno lo stesso numero per sette passi da $0$ a $1000$.
2. La funzione $f$ è convessa, quindi $f(x + \delta) - f(x)$ cresce con $x$. Il suo valore più negativo è in $x = 0$, dove vale $\delta \log \delta$. Il suo valore massimo è in $x = 1 - \delta$, dove vale circa $\delta$. Quindi $\omega(\delta) = \delta \log(1/\delta)$ per questi passi, e il programma lo trova con cinque cifre decimali: $0.34657, 0.25993, 0.17329, 0.10830, \dots, 0.00677$. La pendenza della retta è $0.72$. La funzione non è lipschitziana, poiché $\omega(\delta)/\delta = \log(1/\delta)$ non è limitata. È hölderiana con esponente $\tfrac12$, poiché $\delta^{1/2} \log(1/\delta)$ è limitata su $(0, 1]$. Infatti è hölderiana con ogni esponente minore di $1$, e la pendenza tende a $1$ quando i passi diventano più piccoli.
3. I valori negli stessi passi sono $3.04, 2.18, 1.62, 1.17, 0.82, 0.56, 0.38, 0.25, 0.17$, e la pendenza è $0.52$. Ogni dimezzamento del passo divide il modulo per circa $\sqrt 2$. Con infiniti termini la somma è hölderiana con esponente $\tfrac12$ e con nessun esponente maggiore, e non è derivabile in nessun punto.
:::
