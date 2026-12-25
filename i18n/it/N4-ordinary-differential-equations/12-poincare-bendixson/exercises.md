---
title: Esercizi
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/exercises.md
source_hash: "f8f0e63f"
translator: agent
reviewed_by: ""
---

::: exercise exr:pbt-polar-cycle {level=1}
Trova le orbite periodiche del sistema $r' = r (r - 1)(r - 2)(3 - r)$, $\theta' = 1$, e di' per ciascuna se attrae, respinge o nessuna delle due. Quanto vale $\omega(\boldsymbol{\xi})$ per un punto $\boldsymbol{\xi}$ con $|\boldsymbol{\xi}| = \frac52$, e quanto vale $\alpha(\boldsymbol{\xi})$?
:::

::: exercise exr:pbt-linear-omega {level=1}
Trova $\omega(\boldsymbol{\xi})$ e $\alpha(\boldsymbol{\xi})$, dove sono definiti, per ogni $\boldsymbol{\xi}$ e per ciascun sistema lineare.

1. $x' = -x$, $y' = -2y$.
2. $x' = y$, $y' = -x$.
3. $x' = x$, $y' = -y$.
4. $x' = -x - y$, $y' = x - y$.
:::

::: exercise exr:pbt-is-transversal {level=1}
1. Per quali valori di $c > 0$ il segmento aperto $\{ (s, 1) : -c < s < c \}$ è trasversale per $x' = y$, $y' = -x - y$?
2. $\{ (s, 0) : 0 < s < 1 \}$ è trasversale per il pendolo $x' = y$, $y' = -\sin x$? E $\{ (s, 0) : \frac12 < s < 1 \}$?
3. Per l'@eq:pbt-van-der-pol, dimostra che ogni segmento del semiasse $x$ positivo la cui chiusura evita $\mathbf{0}$ è trasversale, e trova la direzione in cui le orbite lo attraversano.
:::

::: exercise exr:pbt-annulus {level=2}
Considera $x' = x - y - x(x^2 + 2y^2)$, $y' = x + y - y(x^2 + 2y^2)$.

1. Dimostra che $r' = r \big( 1 - r^2 (1 + \sin^2 \theta) \big)$ e $\theta' = 1$.
2. Trova un anello $a \le r \le b$ che sia una regione intrappolante senza equilibri, e concludi che il sistema ha un'orbita periodica.
3. Dimostra che ogni orbita periodica sta nell'anello $1/\sqrt2 \le r \le 1$.
:::

::: exercise exr:pbt-polar-map {level=2}
Considera $r' = r (1 - r)$, $\theta' = 1$, che è il sistema $x' = x (1 - r) - y$, $y' = y (1 - r) + x$ con $r = \sqrt{x^2 + y^2}$.

1. Risolvi l'equazione radiale e scrivi in forma chiusa l'applicazione di Poincaré $P$ sul semiasse $x$ positivo, con parametro $r_0$.
2. Dimostra che $P$ è crescente, che il suo unico punto fisso è $1$ e che $P'(1) = e^{-2\pi}$.
3. Calcola la divergenza del campo e verifica $P'(1)$ con il @thm:pbt-cycle-stability.
:::

::: exercise exr:pbt-multiplier {level=2}
Sia $h$ di classe $C^1$ su $(0, \infty)$ e considera $r' = r h(r)$, $\theta' = 1$, con $h(\rho) = 0$ per un certo $\rho > 0$.

1. Linearizza l'equazione radiale in $\rho$ e dimostra che l'applicazione di Poincaré della circonferenza $r = \rho$ ha $P'(\rho) = e^{2\pi \rho h'(\rho)}$.
2. Dimostra che la divergenza del campo è $2h(r) + r h'(r)$, e verifica il punto 1 con l'@eq:pbt-multiplier.
3. Trova i moltiplicatori dei due cicli di $r' = r(1 - r^2)(r^2 - 4)$, $\theta' = 1$.
:::

::: exercise exr:pbt-connected {level=2}
Sia $S$ la striscia $|x| < 1$, $\varepsilon > 0$, $H(x, y) = (1 - x^2)/(1 + y^2)$, e considera $\mathbf{x}' = J \nabla H - \varepsilon H \nabla H$ con $J$ come nell'@eq:pbt-saddle-cycle.

1. Dimostra che le rette $x = 1$ e $x = -1$ sono invarianti, che ciascuna di esse è un'orbita, e che $S$ è invariante.
2. Dimostra che $\frac{d}{dt} H = -\varepsilon H \lVert \nabla H \rVert^2$ e che $\mathbf{0}$ è l'unico equilibrio in $S$.
3. Sia $\boldsymbol{\xi} \in S$, $\boldsymbol{\xi} \ne \mathbf{0}$. Dimostra che $\omega(\boldsymbol{\xi})$ non contiene alcun punto di $S$.
4. Un calcolo mostra che la soluzione da $(0, 1)$ con $\varepsilon = 0.1$ percorre giri che si avvicinano a entrambe le rette e raggiungono valori di $|y|$ sempre maggiori. Spiega perché $\omega(\boldsymbol{\xi})$ è allora l'unione delle due rette, e perché questo non contraddice il @thm:pbt-limit-set.
:::

::: exercise exr:pbt-torus {level=2}
Sia $a$ irrazionale, e sia $\{ t \}$ la parte frazionaria di $t$.

1. Dimostra che i numeri $\{ k a \}$, $k = 0, 1, 2, \dots$, sono distinti.
2. Dato $N \ge 1$, dimostra con il principio dei cassetti che due tra $\{ 0 \cdot a \}, \dots, \{ N a \}$ distano a meno di $1/N$, e deduci che qualche $\{ m a \}$ con $m \ge 1$ appartiene a $(0, 1/N)$ oppure a $(1 - 1/N, 1)$.
3. Concludi che $\{ k a \}$, $k \ge 0$, è denso in $[0, 1]$, e che ogni orbita del flusso della @sec:pbt-next sul toro ha il toro intero come insieme $\omega$-limite.
:::

::: exercise exr:pbt-glycolysis-corners {level=2}
Nell'@ex:pbt-glycolysis il campo è tangente al bordo del pentagono $K$ in alcuni punti.

1. Trova questi punti: i vertici $(0, 0)$, $(0, b/a)$ e $(b, b/a)$, e il vertice superiore del lato verticale sulla nullclina.
2. Dimostra che in ciascuno la soluzione resta in $K$ per $t \ge 0$ piccolo, così che il @lem:pbt-boundary si applica. In $(0, b/a)$ calcola $x'$, $y'$, $y''$ e $y'''$.
3. Dimostra che per $a = 0.08$ e $b = 0.6$ il lato verticale si trova in $x \approx 7.97$, dove la retta $x + y = b + b/a$ incontra la nullclina $y = x/(a + x^2)$.
:::

::: exercise exr:pbt-compute {level=2 compute=true}
Calcola il ciclo di van der Pol per $\mu = 0.1, 0.5, 1, 2, 5, 10$ con il pacchetto Go `poincare` oppure con un tuo risolutore.

1. Trova il punto $(s^*, 0)$ dove il ciclo attraversa il semiasse $x$ positivo, e il periodo $T(\mu)$. Confronta $T$ con $2\pi$ per $\mu$ piccolo e con $(3 - 2\ln 2)\mu$ per $\mu$ grande.
2. Confronta il valore massimo di $|x|$ sul ciclo con $2$.
3. Calcola $\log P'(s^*)$ con un rapporto incrementale e con l'@eq:pbt-multiplier, integrando $\mu (1 - x^2)$ lungo un periodo.
:::

::: exercise exr:pbt-lean {level=2 lean=true}
Dimostra in Lean che la funzione costante $r(t) = 1$ risolve $r' = r(1 - r^2)$, usando `norm_num` per il valore del campo e `hasDerivAt_const`. Poi dimostra che un punto fisso $\mathbf{p}$ di un flusso $\varphi \colon \mathbb{R} \to \alpha \to \alpha$ su uno spazio topologico appartiene al proprio insieme $\omega$-limite `omegaLimit atTop ϕ {p}` di Mathlib.
:::

::: lean exr:pbt-lean
:::

::: exercise exr:pbt-semistable {level=3}
Considera $r' = r (1 - r)^2$, $\theta' = 1$.

1. Dimostra che la circonferenza goniometrica $\Gamma$ è un'orbita periodica, che le soluzioni interne vi tendono e che quelle esterne abbandonano ogni insieme limitato.
2. Dimostra che $P'(1) = 1$ per la sua applicazione di Poincaré, sia con l'@exr:pbt-multiplier sia dalla divergenza.
3. $\Gamma$ è un ciclo limite nel senso della @def:pbt-limit-cycle? È attrattiva?
:::

::: exercise exr:pbt-omega-intersection {level=3}
Supponiamo che la soluzione di $\boldsymbol{\xi}$ esista per ogni $t \ge 0$.

1. Dimostra l'@eq:pbt-omega-intersection.
2. Deduci che $\omega(\boldsymbol{\xi})$ è chiuso, senza alcuna ipotesi di limitatezza sulla soluzione.
3. Dimostra che $\omega(\varphi_s(\boldsymbol{\xi})) = \omega(\boldsymbol{\xi})$ per $s \ge 0$.
4. Supponiamo che la soluzione di $\boldsymbol{\xi}$ stia in un insieme compatto $K \subseteq W$ per ogni $t \le 0$. Enuncia e dimostra l'analogo del @thm:pbt-limit-set per $\alpha(\boldsymbol{\xi})$, usando il campo $-\mathbf{f}$.
:::

::: exercise exr:pbt-encloses {level=3}
Sia $\mathbf{f}$ di classe $C^2$ su $\mathbb{R}^2$, e sia $K = \{ a \le r \le b \}$ una regione intrappolante senza equilibri.

1. Dimostra che $K$ contiene un'orbita periodica $\Gamma$.
2. Dimostra che l'interno di $\Gamma$ contiene un equilibrio e che $\Gamma$ avvolge il disco $r < a$.
3. Dimostra che se $\operatorname{div} \mathbf{f} < 0$ su $K$, allora $K$ contiene una sola orbita periodica.
:::

::: exercise exr:pbt-saddle-square {level=3}
Considera l'@eq:pbt-saddle-cycle sul quadrato $Q = [0, \pi]^2$ con $\varepsilon > 0$.

1. Dimostra che $Q$ è una regione intrappolante.
2. Dimostra che il centro $\mathbf{c} = (\pi/2, \pi/2)$ è un fuoco repulsivo e che i quattro vertici sono punti di sella.
3. Dimostra che $Q$ non contiene orbite periodiche.
4. Quale ipotesi del @thm:pbt-trapping non è soddisfatta?
:::

::: exercise exr:pbt-lienard-apply {level=3}
1. Dimostra che $x'' + \mu (x^4 - 1) x' + x = 0$ con $\mu > 0$ soddisfa le ipotesi della @prop:pbt-lienard, e trova $a$.
2. L'equazione di Rayleigh $x'' - (1 - x'^2) x' + x = 0$ non è della forma di Liénard. Con l'@exr:phpl-lienard dimostra che ha una sola orbita periodica, e che questa orbita attrae tutte le altre orbite tranne $\mathbf{0}$.
3. Per $g(x) = (x^2 - 1)(x^2 - 4)$ e $h(x) = x$, calcola $G$ e dimostra che le ipotesi non sono soddisfatte. Conta i cambi di segno di $G$ su $(0, \infty)$.
:::

::: exercise exr:pbt-bendixson-paper {level=4 source=bendixson1901}
La memoria di Bendixson del 1901 [@bendixson1901] studia le curve integrali di $\frac{dy}{dx} = \frac{Y(x, y)}{X(x, y)}$.

1. Leggi la parte sui limiti di una semiorbita, ed enuncia il suo risultato nella notazione del @thm:pbt-poincare-bendixson. Quali ipotesi fa su $X$ e $Y$, e quali ipotesi fa sui punti singolari?
2. Confronta il suo ragionamento sugli attraversamenti monotoni con la dimostrazione del @thm:pbt-monotone. Che cosa usa al posto del teorema di Jordan sulle curve?
3. Trova il suo criterio per l'assenza di curve chiuse, e confrontalo con il @thm:phpl-dulac.
:::

::: exercise exr:pbt-vanderpol-paper {level=4 source=vanderpol1926}
L'articolo di Van der Pol del 1926 sulle oscillazioni di rilassamento [@vanderpol1926] studia l'equazione che porta il suo nome.

1. Leggi l'articolo e scrivi la sua equazione nella forma @eq:pbt-van-der-pol. Qual è il significato fisico di $\mu$ nel suo circuito?
2. Van der Pol traccia le curve integrali con il metodo delle isocline. Disegna le isocline di $\frac{dy}{dx} = \frac{-x + \mu (1 - x^2) y}{y}$ per $\mu = 1$ e disegna il ciclo a mano.
3. Stima il periodo per $\mu$ grande. Confronta la sua stima con $(3 - 2\ln 2)\mu$ e con i periodi calcolati $11.61$ per $\mu = 5$ e $19.08$ per $\mu = 10$.
:::
