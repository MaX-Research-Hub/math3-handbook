---
title: Soluzioni
source: content/N2-multivariable-calculus/02-open-sets-continuity/solutions.md
source_hash: "cb08aac6"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:top-open-sets
1. L'insieme è il disco aperto privato del segmento $x = 0$. È aperto: è l'intersezione del disco aperto con l'insieme aperto $\{x \ne 0\}$. Non è chiuso, poiché i punti $(1/k, 0)$ gli appartengono ma il loro limite $(0, 0)$ no.
2. L'interno è vuoto, poiché ogni palla intorno a un punto del segmento contiene punti con $y \ne 0$. La chiusura è $[0, 1] \times \{0\}$, e anche il bordo è $[0, 1] \times \{0\}$.
:::

::: answer chk:top-sequences
1. Le coordinate tendono a $1/2$ e $1$, quindi il limite è $(1/2, 1)$ per la @prop:coordinatewise-convergence.
2. I punti $(1 - 1/k, 0)$ stanno nel disco e tendono a $(1, 0)$, che non vi appartiene. Per la @prop:top-closed-sequences il disco non è chiuso.
:::

::: answer chk:top-compact
Il quadrato è chiuso e limitato, quindi è compatto. La retta non è limitata. L'ellisse piena $x^2 + 4y^2 \le 4$ è chiusa e contenuta in $\overline{B}(\mathbf{0}, 2)$, quindi è compatta. L'insieme $\{1/k\}$ è limitato ma non chiuso, poiché manca il suo punto di accumulazione 0, quindi non è compatto.
:::

::: answer chk:top-continuity
1. Sull'insieme $\{(x, y) : x \ne y\}$, come rapporto di polinomi.
2. No. Sull'asse $x$ il valore è 1, e sull'asse $y$ è $-1$.
:::

::: answer chk:top-extreme
1. Su $[0, 1]^2$ il valore massimo è $f(1, 1) = 2$. Sul quadrato aperto $f < 2$, ma $f$ assume valori arbitrarily vicini a 2, quindi non esiste un valore massimo.
2. Sì: $|\sin(x + y) - \sin(u + v)| \le |x - u| + |y - v| \le \sqrt 2 \, \lVert (x, y) - (u, v) \rVert$, quindi $\delta = \varepsilon / \sqrt 2$ funziona.
:::

::: answer chk:top-connected
1. È convesso: se $y_1 > x_1^2$ e $y_2 > x_2^2$, allora per la convessità di $t \mapsto t^2$ il punto $(1 - s)(x_1, y_1) + s(x_2, y_2)$ soddisfa $(1 - s)y_1 + s y_2 > (1 - s)x_1^2 + s x_2^2 \ge \big((1 - s)x_1 + s x_2\big)^2$. Quindi è connesso per cammini.
2. No. La funzione $x^2 - y^2$ è continua, assume il valore $1$ in $(1, 0)$ e il valore $-1$ in $(0, 1)$, ma non assume mai il valore 0 sull'insieme.
:::

## Esercizi

::: solution exr:top-open-closed-practice
1. Nessuno dei due. Il punto $(1, 0)$ appartiene all'insieme, ma ogni palla intorno a esso contiene punti con $y < 0$. I punti $(1/k, 1)$ appartengono all'insieme e tendono a $(0, 1)$, che non vi appartiene. Non compatto, poiché non è limitato.
2. Chiuso, come insieme di livello $\{x^2 + y^2 = 1\}$ di una funzione continua, e non aperto. È limitato, quindi è compatto.
3. Chiuso e non aperto. Ogni punto $\mathbf{p}$ esterno a $\mathbb{Z}^2$ ha una distanza positiva $r$ dal punto più vicino di $\mathbb{Z}^2$, e $B(\mathbf{p}, r)$ non incontra $\mathbb{Z}^2$. Non compatto, poiché non è limitato.
4. Aperto, come $\{0 < x\} \cap \{x < 1\}$. Non chiuso e non compatto.
5. Chiuso, come intersezione dei quattro insiemi chiusi $\{x + y + z \le 1\}$, $\{x \ge 0\}$, $\{y \ge 0\}$ e $\{z \ge 0\}$. Ciascuna coordinata appartiene a $[0, 1]$, quindi l'insieme è limitato e compatto. Non aperto.
:::

::: solution exr:top-interior-practice
1. L'insieme è aperto, quindi è il proprio interno. La sua chiusura è il disco unitario chiuso e il suo bordo è la circonferenza unitaria insieme all'origine.
2. L'interno è il semipiano $\{y > 0\}$, poiché ogni intorno dell'origine contiene punti con $y < 0$. La chiusura è $\{y \ge 0\}$ e il bordo è l'asse $x$.
3. L'interno è vuoto. La chiusura è l'insieme con l'origine in più, poiché $(1/k, 0) \to (0, 0)$ e ogni altro punto esterno all'insieme ha un intorno che lo esclude. Il bordo è la chiusura.
:::

::: solution exr:top-sequence-practice
1. $(0, e)$, poiché $(1 + 1/k)^k \to e$ per N1.
2. $(0, 0, 1)$, poiché $|\sin k / k| \le 1/k$.
3. $\cos(\pi k) = (-1)^k$, quindi la prima coordinata non ha limite e la successione non ne ha alcuno. I termini pari tendono a $(1, 0)$ e i termini dispari tendono a $(-1, 0)$.
:::

::: solution exr:top-continuity-practice
1. Sull'insieme dei punti con $x^2 + y^2 \ne 1$, il piano privato della circonferenza unitaria.
2. La funzione è continua in $(1, 2)$, quindi il limite è $(2 - 2)/3 = 0$.
3. Con $x = r\cos\theta$ e $y = r\sin\theta$, il rapporto è $r \cos^3\theta$, il cui valore assoluto è al più $r = \lVert (x, y) \rVert$. Quindi $\delta = \varepsilon$ funziona.
:::

::: solution exr:top-connected-practice
1. Convesso, quindi connesso per cammini.
2. Non convesso: il punto medio $(1/2, 1/2)$ di $(1, 0)$ e $(0, 1)$ non appartiene all'insieme. Connesso per cammini: ogni punto è unito all'origine lungo il proprio asse.
3. Né convessa né connessa per cammini. La funzione $f(x, y) = x$ assume i valori $1$ e $-1$ sull'iperbole ma non il valore 0, poiché $xy = 1$ impone $x \ne 0$.
4. Non convesso: il segmento da $(-2, 0)$ a $(2, 0)$ passa per l'origine. Connesso per cammini: si procede lungo raggi e lungo la circonferenza di raggio 2, come per l'annulo nella @sec:top-connected.
:::

::: solution exr:top-closure-ball
Sia $\lVert \mathbf{x} - \mathbf{a} \rVert \le r$ e poniamo $\mathbf{x}_t = \mathbf{a} + t(\mathbf{x} - \mathbf{a})$ per $0 \le t < 1$. Allora $\lVert \mathbf{x}_t - \mathbf{a} \rVert = t \lVert \mathbf{x} - \mathbf{a} \rVert < r$, quindi $\mathbf{x}_t \in B(\mathbf{a}, r)$, e $\lVert \mathbf{x}_t - \mathbf{x} \rVert = (1 - t)\lVert \mathbf{x} - \mathbf{a} \rVert \to 0$ quando $t \to 1$. Dunque $\mathbf{x}$ è un limite di punti della palla e appartiene alla sua chiusura, per la @prop:top-closed-sequences. Così $\overline{B}(\mathbf{a}, r)$ contiene la chiusura. Viceversa, $\overline{B}(\mathbf{a}, r)$ è chiuso e contiene $B(\mathbf{a}, r)$, quindi contiene la chiusura per la @prop:top-interior-closure. La palla aperta è aperta, quindi è il proprio interno, e il bordo è $\overline{B}(\mathbf{a}, r) \setminus B(\mathbf{a}, r)$, la sfera.
:::

::: solution exr:top-unions-fail
1. $F_k = [1/k, 1]$. L'unione è $(0, 1]$, che non è chiuso.
2. $U_k = B(\mathbf{0}, 1/k)$. L'intersezione è $\{\mathbf{0}\}$, che non è aperto.
3. L'unione è la palla aperta $B(\mathbf{0}, 1)$: ogni punto con $\lVert \mathbf{x} \rVert < 1$ soddisfa $\lVert \mathbf{x} \rVert \le 1 - 1/k$ per $k$ sufficientemente grande, e nessun punto con $\lVert \mathbf{x} \rVert \ge 1$ appartiene all'unione. Quindi è aperta e non chiusa.
:::

::: solution exr:top-limits-two-var
1. Nessun limite. Sulla retta $y = mx$ il valore è $m / (1 + m^2)$, che dipende da $m$.
2. Il limite è 0, poiché $x^2 \le x^2 + y^2$ dà $0 \le x^2 y^2 / (x^2 + y^2) \le y^2$.
3. Nessun limite. Sugli assi il valore è 0, mentre sulla parabola $y = x^2$ è $x^4 / (2x^4) = 1/2$.
4. Il limite è 1. Poniamo $t = x^2 + y^2$; allora $t \to 0$ e $(\sin t)/t \to 1$ quando $t \to 0$.
:::

::: solution exr:top-extension
Ponendo $r = \lVert (x, y) \rVert$ si ha $|x|^3 \le r x^2$ e $|y|^3 \le r y^2$, quindi $|f(x, y)| \le r (x^2 + y^2) / r^2 = r$. Dunque il limite nell'origine è 0. Ponendo $f(0, 0) = 0$ la funzione è continua nell'origine, ed è continua negli altri punti in quanto rapporto di polinomi. La funzione dell'@ex:top-limit-along-lines non ha limite nell'origine, quindi nessun valore assegnato nell'origine la rende continua lì.
:::

::: solution exr:top-graph-closed
1. La funzione $h(x, y) = y - g(x)$ è continua su $\mathbb{R}^2$ per la @prop:top-continuity-rules, e il grafico è $h^{-1}(\{0\})$, che è chiuso per la @prop:top-preimages.
2. La regione è $h^{-1}\big((0, \infty)\big)$, che è aperta.
3. Sia $g(x) = 1/x$ per $x \ne 0$ e $g(0) = 0$. Il grafico è l'iperbole $xy = 1$ insieme all'origine, unione di due insiemi chiusi, quindi è chiuso.
:::

::: solution exr:top-uniform-practice
1. Per la disuguaglianza triangolare inversa, $\big| \lVert \mathbf{x} \rVert - \lVert \mathbf{y} \rVert \big| \le \lVert \mathbf{x} - \mathbf{y} \rVert$, quindi $\delta = \varepsilon$ funziona.
2. Prendiamo $\mathbf{x}_k = (1/k, 0)$ e $\mathbf{y}_k = (1/(k + 1), 0)$ per $k \ge 2$. La loro distanza tende a 0, ma $f(\mathbf{y}_k) - f(\mathbf{x}_k) = (k + 1)^2 - k^2 = 2k + 1 \ge 1$. Quindi nessun $\delta$ funziona per $\varepsilon = 1$.
3. Sì. La corona circolare è chiusa e limitato, quindi è compatto, e $f$ è continua su di esso. Per il @thm:uniform-continuity-rn $f$ vi è uniformemente continua.
:::

::: solution exr:top-compact-lean
Mathlib dimostra entrambi gli enunciati per ogni spazio metrico compatto, e `EuclideanSpace ℝ (Fin 2)` lo è:

```lean
example (a : EuclideanSpace ℝ (Fin 2)) (r : ℝ) :
    IsCompact (Metric.closedBall a r) :=
  isCompact_closedBall a r

example (K : Set (EuclideanSpace ℝ (Fin 2)))
    (hc : IsClosed K) (hb : Bornology.IsBounded K) : IsCompact K :=
  Metric.isCompact_of_isClosed_isBounded hc hb
```

Uno spazio metrico è proprio quando ogni palla chiusa è compatta, quindi il primo enunciato è la definizione, e il secondo segue perché un insieme limitato è contenuto in una palla chiusa. Mathlib dimostra che ogni spazio normato reale di dimensione finita è proprio, e la dimostrazione si riduce alla compattezza degli intervalli chiusi e limitati, come nel @thm:bolzano-weierstrass-rn. Le due direzioni del @thm:heine-borel insieme sono `Metric.isCompact_iff_isClosed_bounded`.
:::

::: hint exr:top-image-compact
1. Sia $(\mathbf{y}_k)$ una successione in $\mathbf{f}(K)$ e scegli $\mathbf{x}_k \in K$ tale che $\mathbf{f}(\mathbf{x}_k) = \mathbf{y}_k$. Una sottosuccessione di $(\mathbf{x}_k)$ converge in $K$; applica $\mathbf{f}$.
2. L'insieme $f(K) \subseteq \mathbb{R}$ è compatto, quindi è limitato e chiuso. Il suo estremo superiore è un limite di punti di $f(K)$, quindi appartiene a $f(K)$.
3. Proietta l'iperbole $xy = 1$ sull'asse $x$ tramite $(x, y) \mapsto x$. L'immagine è $\mathbb{R} \setminus \{0\}$.
:::

::: hint exr:top-distance-closed-set
1. Per ogni $\mathbf{y} \in F$, $d_F(\mathbf{x}) \le \lVert \mathbf{x} - \mathbf{y} \rVert \le \lVert \mathbf{x} - \mathbf{z} \rVert + \lVert \mathbf{z} - \mathbf{y} \rVert$. Prendi l'estremo inferiore rispetto a $\mathbf{y}$, poi scambia $\mathbf{x}$ e $\mathbf{z}$.
2. Fissa $\mathbf{y}_0 \in F$. L'estremo inferiore su $F$ coincide con l'estremo inferiore sull'insieme compatto $F \cap \overline{B}(\mathbf{x}, \lVert \mathbf{x} - \mathbf{y}_0 \rVert)$, quindi si applica la @thm:extreme-value-rn.
3. Usa la parte 2.
4. La funzione $d_F$ è continua e positiva su $K$ per la parte 3, quindi ammette un minimo positivo $\delta$ su $K$. Per due insiemi chiusi, prendi l'asse $x$ e l'iperbole $xy = 1$.
:::

::: hint exr:top-open-connected
Se $\mathbf{b} \in V$ e $B(\mathbf{b}, r) \subseteq U$, allora ogni punto della palla è unito a $\mathbf{b}$ mediante un segmento, e quindi a $\mathbf{a}$: unisci i due percorsi uno dopo l'altro. Dunque $V$ è aperto. Se $\mathbf{b} \in U \setminus V$ e $B(\mathbf{b}, r) \subseteq U$, allora nessun punto della palla appartiene a $V$, per lo stesso ragionamento. L'insieme $V$ contiene $\mathbf{a}$, quindi $U \setminus V$ è vuoto.
:::

::: hint exr:top-sine-curve
1. La mappa $x \mapsto (x, \sin(1/x))$ è un cammino su ogni intervallo $[s, 1]$. Per la chiusura, i punti $(1/(2\pi k + \theta), \sin\theta)$ tendono a $(0, \sin\theta)$.
2. Supponi che $\boldsymbol{\gamma} = (\gamma_1, \gamma_2)$ sia un tale cammino e sia $t_0$ il più grande $t$ con $\gamma_1(t) = 0$. Per $t > t_0$ il punto $\boldsymbol{\gamma}(t)$ appartiene a $G$. In ogni intervallo $(t_0, t_0 + \delta)$ la funzione $\gamma_1$ assume tutti i valori in un qualche $(0, \eta)$, per il @thm:intermediate-value, quindi $\gamma_2$ assume lì sia il valore $1$ sia quello $-1$. Ciò contraddice la continuità di $\gamma_2$ in $t_0$.
:::

::: hint exr:top-lebesgue-number
1. In caso contrario, esistono punti $\mathbf{x}_k \in K$ tali che nessun insieme di $\mathcal{U}$ contiene $B(\mathbf{x}_k, 1/k)$. Una sottosuccessione converge a un punto $\mathbf{x} \in K$, e $B(\mathbf{x}, r) \subseteq U$ per qualche $U \in \mathcal{U}$ e $r > 0$. Per $k_j$ sufficientemente grande, $B(\mathbf{x}_{k_j}, 1/k_j) \subseteq B(\mathbf{x}, r)$.
2. Scegli i punti $\mathbf{x}_1, \mathbf{x}_2, \dots$ di $K$ uno alla volta, ciascuno a distanza almeno $\lambda$ dai precedenti, fintanto che le palline $B(\mathbf{x}_i, \lambda)$ non coprono $K$. Se la scelta non si interrompe mai, la successione non ha sottoserie convergenti. Quando si interrompe, ogni pallina $B(\mathbf{x}_i, \lambda)$ è contenuta in un insieme di $\mathcal{U}$, e questi finiti insiemi coprono $K$.
:::
