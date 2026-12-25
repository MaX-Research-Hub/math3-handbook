---
title: Soluzioni
source: content/N4-ordinary-differential-equations/12-poincare-bendixson/solutions.md
source_hash: "c3bbb768"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:pbt-cycles
1. Le circonferenze $r = 1$ e $r = 2$, dove $r' = 0$. Per $0 < r < 1$ si ha $r' < 0$, per $1 < r < 2$ si ha $r' > 0$, e per $r > 2$ di nuovo $r' < 0$. Quindi le soluzioni si allontanano da $r = 1$ da entrambi i lati, e questo ciclo respinge, e si avvicinano a $r = 2$ da entrambi i lati, che attrae.
2. Se $\mathbf{x}(t)$ è una soluzione periodica, lo è anche $c \, \mathbf{x}(t)$ per ogni $c > 0$. Quindi ogni intorno di un'orbita periodica contiene altre orbite periodiche e nessuna di esse è un ciclo limite.
3. $E = \frac12 (x^2 + y^2)$ ha $E' = \mu (1 - x^2) y^2$, che vale $1 \cdot (1 - 4) \cdot 1 = -3$ in $(2, 1)$. L'energia decresce.
:::

::: answer chk:pbt-limit-sets
1. La soluzione è $(\cos t, \sin t)$, quindi $\omega(\boldsymbol{\xi})$ è la circonferenza goniometrica.
2. Ogni soluzione $(x_0 e^{-t}, y_0 e^{t})$ esiste per ogni $t \ge 0$. Se $y_0 \ne 0$ lascia ogni insieme limitato e $\omega(\boldsymbol{\xi})$ è vuoto. Se $y_0 = 0$ tende a $\mathbf{0}$ e $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$.
3. No. La soluzione appartiene allora a un insieme compatto e per il @thm:pbt-limit-set il suo insieme limite è connesso, e un insieme di due punti non lo è.
:::

::: answer chk:pbt-theorem
1. Il suo insieme limite contiene equilibri: i quattro angoli del quadrato vi appartengono.
2. Un'orbita periodica. La chiusura dell'orbita è un insieme compatto del piano, quindi si applica il @thm:pbt-poincare-bendixson e nessun equilibrio può appartenere all'insieme limite.
3. La soluzione $(1 + t, 0)$ non appartiene a nessun insieme compatto e il suo insieme $\omega$-limite è vuoto.
:::

::: answer chk:pbt-transversals
1. Per il primo sistema $\mathbf{f}(s, 0) = (0, -s)$, che è $\mathbf{0}$ all'estremo $s = 0$ del segmento chiuso, quindi non è trasversale. Il segmento $\{ (s, 0) : a < s < 2 \}$ con $a > 0$ lo è. Per $x' = x$, $y' = y$ il campo $(s, 0)$ è parallelo al segmento, quindi non è trasversale.
2. Per gli equilibri. Lì $\mathbf{f} = \mathbf{0}$, e $\mathbf{n} \cdot \mathbf{f} = 0$ per ogni $\mathbf{n}$. Per ogni altro punto ne passa una, come mostrato dopo la @def:pbt-transversal.
3. Se $\mathbf{x}(t^*) = \mathbf{x}(\sigma)$ con $\sigma \in [t_1, t_2]$, allora per l'unicità $\mathbf{x}(t^* - r) = \mathbf{x}(\sigma - r)$. Per $r > 0$ piccolo questo punto appartiene all'arco a meno che $\sigma = t_1$, ma non appartiene a $C$ per la scelta di $t^*$. Quindi l'unico punto dell'arco che la soluzione può raggiungere di nuovo è $\mathbf{q}_1$, che appartiene anche al segmento.
:::

::: answer chk:pbt-trapping
1. Sulla circonferenza $r = 2$, $r' = 2(1 - 4) < 0$, quindi il campo punta strettamente verso l'interno del disco, ed è una regione intrappolante per il @lem:pbt-boundary. Il suo unico equilibrio è $\mathbf{0}$, con matrice jacobiana $\begin{pmatrix} 1 & -1 \\ 1 & 1 \end{pmatrix}$ di traccia $2$ e determinante $2$, quindi respinge. Le ipotesi sono soddisfatte e il teorema trova la circonferenza goniometrica.
2. L'anello non contiene alcun equilibrio, quindi nessun insieme limite di una soluzione che vi sta dentro può contenerne uno.
3. $dE/dt = -x F(x) = -2 \cdot \big( \frac83 - 2 \big) = -\frac43$. L'energia decresce.
:::

::: answer chk:pbt-poincare-map
1. Un giro moltiplica la distanza per circa $0.2$. Poiché $0.2^k = 10^{-6}$ per $k = 6 / \log_{10} 5 \approx 8.6$, servono circa $9$ giri.
2. La divergenza di $J \nabla H = (H_y, -H_x)$ è $H_{yx} - H_{xy} = 0$, quindi l'integrale è $0$ e $P'(0) = 1$. Questo è coerente con le famiglie di orbite chiuse di questi sistemi.
3. $(3 - 2\ln 2) \cdot 5 = 8.07$, che è $3.54$ in meno di $11.61$. La correzione $7.014 \cdot 5^{-1/3} = 4.10$ porta a $12.17$.
:::

::: answer chk:pbt-next
1. Con $a = 2/3$ la soluzione ritorna al punto di partenza quando sia $t$ sia $\frac23 t$ sono interi, la prima volta in $t = 3$. Quindi ogni orbita è periodica di periodo $3$ e $\omega(\boldsymbol{\xi})$ è l'orbita di $\boldsymbol{\xi}$.
2. Il passo che usa il teorema di Jordan sulle curve nel @thm:pbt-monotone. Una curva chiusa sul toro può non separarlo, quindi la soluzione può tornare sulla trasversale da uno dei due lati rispetto agli attraversamenti precedenti.
3. Il pendolo forzato non è autonomo. Come sistema autonomo si ha il tempo come terza variabile e in tre dimensioni il teorema non vale.
:::

## Esercizi

::: solution exr:pbt-polar-cycle
Il raggio è costante dove $r' = 0$, quindi le orbite periodiche sono le circonferenze $r = 1$, $r = 2$ e $r = 3$. Il segno di $r'$ è positivo su $(0, 1)$, negativo su $(1, 2)$, positivo su $(2, 3)$ e negativo su $(3, \infty)$. Quindi le soluzioni si avvicinano a $r = 1$ e $r = 3$ da entrambi i lati, e questi due cicli attraggono, mentre si allontanano da $r = 2$ su entrambi i lati, e questo ciclo respinge. Per $|\boldsymbol{\xi}| = \frac52$ il raggio cresce fino a $3$, quindi $\omega(\boldsymbol{\xi})$ è la circonferenza $r = 3$. All'indietro nel tempo scende fino a $2$, quindi $\alpha(\boldsymbol{\xi})$ è la circonferenza $r = 2$.
:::

::: solution exr:pbt-linear-omega
Tutte le soluzioni esistono per ogni $t$. Ogni insieme limite di $\mathbf{0}$ è $\{ \mathbf{0} \}$; sia $\boldsymbol{\xi} = (x_0, y_0) \ne \mathbf{0}$.

1. La soluzione $(x_0 e^{-t}, y_0 e^{-2t})$ tende a $\mathbf{0}$, quindi $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$. Per $t \to -\infty$ lascia ogni insieme limitato, quindi $\alpha(\boldsymbol{\xi})$ è vuoto.
2. L'orbita è la circonferenza di raggio $|\boldsymbol{\xi}|$, percorsa con periodo $2\pi$, e $\omega(\boldsymbol{\xi}) = \alpha(\boldsymbol{\xi})$ è questa circonferenza.
3. La soluzione è $(x_0 e^{t}, y_0 e^{-t})$. Si ha $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$ se $x_0 = 0$ ed è vuoto altrimenti. Si ha $\alpha(\boldsymbol{\xi}) = \{ \mathbf{0} \}$ se $y_0 = 0$ ed è vuoto altrimenti.
4. In coordinate polari $r' = -r$ e $\theta' = 1$, quindi $r = r_0 e^{-t}$. Quindi $\omega(\boldsymbol{\xi}) = \{ \mathbf{0} \}$ e $\alpha(\boldsymbol{\xi})$ è vuoto.
:::

::: solution exr:pbt-is-transversal
1. Con $\mathbf{v} = (1, 0)$ e $\mathbf{n} = (0, 1)$ si ottiene $\mathbf{n} \cdot \mathbf{f}(s, 1) = -s - 1$. Non ha zeri su $[-c, c]$ esattamente quando $c < 1$. Quindi il segmento è trasversale per $0 < c < 1$.
2. Qui $\mathbf{n} \cdot \mathbf{f}(s, 0) = -\sin s$. La chiusura del primo segmento contiene l'equilibrio $(0, 0)$, quindi non è trasversale. Su $[\frac12, 1]$ si ha $\sin s > 0$, quindi il secondo lo è.
3. $\mathbf{f}(s, 0) = (0, -s)$. Su un segmento chiuso $[a, b]$ con $0 < a$ non è mai parallelo a $(1, 0)$, e con $\mathbf{n} = (0, -1)$ si ha $\mathbf{n} \cdot \mathbf{f} = s > 0$. Quindi le orbite attraversano da $y > 0$ a $y < 0$, verso il basso, e girano attorno a $\mathbf{0}$ in senso orario.
:::

::: solution exr:pbt-annulus
1. $r r' = x x' + y y' = x^2 + y^2 - (x^2 + y^2)(x^2 + 2y^2) = r^2 - r^4 (1 + \sin^2 \theta)$, e $r^2 \theta' = x y' - y x' = x^2 + y^2$, poiché i termini cubici si annullano: $-x y (x^2 + 2y^2) + y x (x^2 + 2y^2) = 0$.
2. Poiché $1 \le 1 + \sin^2 \theta \le 2$, sulla circonferenza $r = \frac12$ si ha $r' \ge \frac12 (1 - \frac12) > 0$, e sulla circonferenza $r = 2$ si ha $r' \le 2 (1 - 4) < 0$. Quindi il campo punta strettamente verso l'interno di $K = \{ \frac12 \le r \le 2 \}$, che è una regione intrappolante per il @lem:pbt-boundary. Poiché $\theta' = 1$, $K$ non ha equilibri. Per il @thm:pbt-poincare-bendixson, $\omega(\boldsymbol{\xi})$ è un'orbita periodica per ogni $\boldsymbol{\xi} \in K$.
3. Nel punto di un'orbita periodica dove $r$ è minimo, $r' = 0$, quindi $r^2 (1 + \sin^2 \theta) = 1$ e $r = (1 + \sin^2 \theta)^{-1/2} \ge 1/\sqrt2$. Nel punto dove $r$ è massimo, si ha ancora $r' = 0$, e $r \le 1$. Quindi l'orbita sta in $1/\sqrt2 \le r \le 1$.
:::

::: solution exr:pbt-polar-map
1. L'equazione radiale è logistica, con soluzione $r(t) = \big( 1 + (r_0^{-1} - 1) e^{-t} \big)^{-1}$. Poiché $\theta' = 1$, il tempo di ritorno è $2\pi$, e
$$ P(r_0) = \big( 1 + (r_0^{-1} - 1) e^{-2\pi} \big)^{-1} . $$
2. Il denominatore decresce quando $r_0$ cresce, quindi $P$ cresce. $P(r_0) = r_0$ significa $(r_0^{-1} - 1)(1 - e^{-2\pi}) = 0$, dunque $r_0 = 1$. La derivata è $P'(r_0) = e^{-2\pi} r_0^{-2} \big( 1 + (r_0^{-1} - 1) e^{-2\pi} \big)^{-2}$, che vale $e^{-2\pi}$ in $r_0 = 1$.
3. Con $\partial r / \partial x = x/r$, la divergenza è $2(1 - r) - x^2/r - y^2/r = 2 - 3r$, che vale $-1$ sulla circonferenza goniometrica. L'@eq:pbt-multiplier dà $P'(1) = e^{-2\pi}$.
:::

::: solution exr:pbt-multiplier
1. La derivata del flusso di $r' = r h(r)$ rispetto a $r_0$ risolve l'equazione lineare $u' = \big( h(r) + r h'(r) \big) u$, $u(0) = 1$, lungo la soluzione. Per $r = \rho$ il coefficiente è $\rho h'(\rho)$ e il tempo di ritorno è $2\pi$, quindi $P'(\rho) = e^{2\pi \rho h'(\rho)}$.
2. Il campo è $x' = x h(r) - y$, $y' = y h(r) + x$. La divergenza è $2h(r) + x h'(r) \frac{x}{r} + y h'(r) \frac{y}{r} = 2h(r) + r h'(r)$. Su $r = \rho$ vale $\rho h'(\rho)$ e il suo integrale sul periodo $2\pi$ dà il punto 1.
3. $h(r) = (1 - r^2)(r^2 - 4)$ ha $h'(r) = -2r(r^2 - 4) + 2r(1 - r^2)$, quindi $h'(1) = 6$ e $h'(2) = -12$. I moltiplicatori sono $e^{12\pi}$ per $r = 1$, che respinge, e $e^{-48\pi}$ per $r = 2$, che attrae.
:::

::: solution exr:pbt-connected
Scriviamo $\mathbf{f} = J \nabla H - \varepsilon H \nabla H$ con $\nabla H = \big( -\frac{2x}{1 + y^2}, -\frac{2y (1 - x^2)}{(1 + y^2)^2} \big)$.

1. Sulla retta $x = 1$ si ha $H = 0$ e $H_y = 0$, quindi $\mathbf{f} = (H_y, -H_x) = (0, \frac{2}{1 + y^2})$. La funzione $(1, y(t))$ con $y + y^3/3 = 2t + c$ è una soluzione, e $y$ percorre tutto $\mathbb{R}$, quindi la retta è un'orbita. La retta $x = -1$ è un'orbita percorsa verso il basso. Una soluzione che parte da $S$ non può raggiungere queste rette, perché allora sarebbe una di queste orbite, quindi $S$ è invariante.
2. $\frac{d}{dt} H = \nabla H \cdot J \nabla H - \varepsilon H \lVert \nabla H \rVert^2 = -\varepsilon H \lVert \nabla H \rVert^2$. I vettori $J \nabla H$ e $\nabla H$ sono ortogonali e hanno la stessa lunghezza, quindi $\mathbf{f} = \mathbf{0}$ solo dove $\nabla H = \mathbf{0}$. In $S$ questo significa $x = 0$ e $y = 0$.
3. In $S$ vale $0 < H < 1$ tranne in $\mathbf{0}$, dove $H = 1$. Lungo la soluzione $H$ decresce, quindi ha un limite $h \le H(\boldsymbol{\xi}) < 1$. Se $\mathbf{q} \in \omega(\boldsymbol{\xi}) \cap S$, allora $H = h$ su tutta l'orbita di $\mathbf{q}$, che sta in $\omega(\boldsymbol{\xi})$ per invarianza. Quindi lì $\frac{d}{dt} H = 0$, $\nabla H(\mathbf{q}) = \mathbf{0}$ e $\mathbf{q} = \mathbf{0}$, il che contraddice $H(\mathbf{0}) = 1 > h$.
4. Per il punto 3, $\omega(\boldsymbol{\xi})$ sta in $\bar S \setminus S$, unione delle due rette. Un punto $(1, y_0)$ vi appartiene se la soluzione gli si avvicina sempre più in tempi sempre più grandi. I giri si avvicinano quanto si vuole alla retta $x = 1$ lungo tratti che raggiungono valori di $|y|$ sempre maggiori, quindi questo vale per ogni $y_0$, e allo stesso modo su $x = -1$. L'insieme limite non è connesso, ma la soluzione non è limitata, quindi il @thm:pbt-limit-set non si applica.
:::

::: solution exr:pbt-torus
1. Se $\{ j a \} = \{ k a \}$ con $j < k$, allora $(k - j) a$ è un intero e $a$ è razionale.
2. Gli $N + 1$ numeri $\{ k a \}$, $0 \le k \le N$, stanno negli $N$ intervalli $[\frac{i}{N}, \frac{i + 1}{N})$, quindi due di essi, $\{ j a \}$ e $\{ k a \}$ con $j < k$, stanno nello stesso intervallo. Sia $m = k - j \ge 1$. Allora $\{ m a \}$ è uguale a $\{ k a \} - \{ j a \}$ oppure a $1 + \{ k a \} - \{ j a \}$, quindi appartiene a $[0, \frac1N)$ oppure a $(1 - \frac1N, 1)$. Non è $0$ per il punto 1.
3. Sia $\delta = \{ m a \} \in (0, \frac1N)$. I numeri $\{ i m a \} = i \delta$, $0 \le i < 1/\delta$, percorrono $[0, 1)$ con passi di ampiezza $\delta$, quindi ogni intervallo di lunghezza $\frac1N$ ne contiene uno. Se $\{ m a \} = 1 - \delta$, i numeri $\{ i m a \} = 1 - i \delta$ fanno lo stesso. Poiché $N$ è arbitrario, l'insieme è denso. I numeri $\{ k a \}$ con $k \ge K$ sono i numeri $\{ K a \} + \{ k a \}$ modulo $1$, una rotazione dello stesso insieme, quindi anch'essi sono densi. Ora sia $(u, v)$ un punto del toro e $\boldsymbol{\xi} = (\theta_1, \theta_2)$. Prendiamo $\tau \in [0, 1)$ con $\theta_1 + \tau \equiv u$. Agli istanti $t = \tau + k$ la soluzione si trova in $(u, \theta_2 + \tau a + k a)$, e per infiniti valori di $k$ la seconda coordinata dista da $v$ modulo $1$ meno di quanto si vuole. Quindi $(u, v) \in \omega(\boldsymbol{\xi})$.
:::

::: solution exr:pbt-glycolysis-corners
1. Sul lato sinistro $x' = a y$ si annulla solo in $(0, 0)$. Sul lato superiore $y' = -x^2 b/a$ si annulla solo in $(0, b/a)$. Sul lato obliquo $(x + y)' = b - x$ si annulla solo in $(b, b/a)$. Sul lato verticale $x = x_c$, la derivata $x' = -x_c + y (a + x_c^2)$ si annulla solo in cima $(x_c, y_c)$ con $y_c = x_c / (a + x_c^2)$. In fondo $y' = b > 0$.
2. In $(0, 0)$ il campo è $(0, b)$, e lì $x'' = -x' + a y' + 2 x x' y + x^2 y' = a b > 0$. Quindi $y \approx b t$ e $x \approx \frac12 a b t^2$, all'interno di $K$. In $(0, b/a)$, $x' = b > 0$ e $y' = 0$. Derivando $y' = b - a y - x^2 y$ si ottiene $y'' = -a y' - 2 x x' y - x^2 y' = 0$ e $y''' = -a y'' - 2 x'^2 y - 4 x x' y' - 2 x x'' y - x^2 y'' = -2 b^2 \cdot \frac{b}{a} < 0$. Quindi $y(t) = \frac{b}{a} - \frac{b^3}{3a} t^3 + O(t^4)$ scende sotto il lato superiore mentre $x$ cresce, all'interno di $K$. In $(b, b/a)$ il campo è $\frac{b^3}{a} (1, -1)$, lungo il lato obliquo, e $(x + y)'' = -x' < 0$, quindi $x + y$ scende sotto $b + b/a$ mentre $x$ supera $b$ e $y$ scende sotto $b/a$. In $(x_c, y_c)$, $x' = 0$ e $y' = b - y_c (a + x_c^2) = b - x_c < 0$. Allora $x'' = -x' + y' (a + x^2) + 2 x x' y = (b - x_c)(a + x_c^2) < 0$, quindi $x$ scende sotto $x_c$, e $y$ scende sotto $y_c$ con $(x + y)' < 0$. In ogni caso la soluzione resta in $K$ per $t > 0$ piccolo, e si può applicare il @lem:pbt-boundary.
3. Il punto soddisfa $x + x / (a + x^2) = b + b/a = 8.1$. Per $x = 7.9$ il membro di sinistra è $8.0264 < 8.1$, e per $x = 8$ è $8.1248 > 8.1$. Il metodo di bisezione dà $x_c = 7.9748$ e $y_c = 0.1252$.
:::

::: solution exr:pbt-compute
Con l'@alg:pbt-poincare-map sul semiasse $x$ positivo, passi $h$ da $0.004$ per $\mu \le 1$ a $0.0005$ per $\mu = 10$, e il metodo delle secanti su $P(s) - s$:

| $\mu$ | $s^*$ | $T$ | $(3 - 2\ln 2)\mu$ | $\int_0^T \operatorname{div} \mathbf{f}$ |
|---|---|---|---|---|
| $0.1$ | $2.0001$ | $6.2871$ | $0.161$ | $-0.629$ |
| $0.5$ | $2.0025$ | $6.3807$ | $0.807$ | $-3.240$ |
| $1$ | $2.0086$ | $6.6633$ | $1.614$ | $-7.059$ |
| $2$ | $2.0199$ | $7.6299$ | $3.227$ | $-18.18$ |
| $5$ | $2.0215$ | $11.612$ | $8.069$ | $-85.45$ |
| $10$ | $2.0143$ | $19.078$ | $16.137$ | $-311.8$ |

1. Per $\mu$ piccolo il periodo è vicino a $2\pi = 6.2832$, e per $\mu$ grande tende lentamente a $(3 - 2\ln 2)\mu$: per $\mu = 10$ il termine principale sbaglia di $2.94$, cioè del $15\%$.
2. Il valore massimo di $x$ si ha dove $x' = y = 0$, quindi è $s^*$, e per simmetria anche il massimo di $|x|$ è $s^*$. Per tutti questi valori di $\mu$ resta entro $0.022$ da $2$.
3. Per $\mu \le 2$ una differenza centrata di $P$ con $\delta = 10^{-3}$ dà gli stessi numeri dell'integrale fino a tre cifre. Per $\mu = 5$ e $\mu = 10$ il moltiplicatore $e^{-85}$ oppure $e^{-312}$ è ben al di sotto dell'errore di arrotondamento di $P$, e il rapporto incrementale dà solo rumore di arrotondamento: il moltiplicatore si ottiene solo dall'integrale.
:::

::: solution exr:pbt-lean
Il campo radiale si annulla in $r = 1$, come verifica `norm_num`. La derivata di una costante è $0$, `hasDerivAt_const`, e riscrivendo la tesi con il primo teorema si conclude il secondo. Per l'insieme limite, `mem_omegaLimit_iff_frequently` afferma che $\mathbf{p}$ appartiene a `omegaLimit atTop ϕ {p}` quando ogni intorno $n$ di $\mathbf{p}$ interseca $\varphi_t(\{ \mathbf{p} \})$ per valori di $t$ arbitrariamente grandi. Qui $\varphi_t(\mathbf{p}) = \mathbf{p} \in n$ per ogni $t$. Il file è stato verificato con Mathlib.

```lean
import Mathlib

open Filter Topology

theorem radial_field_one : (1 : ℝ) * (1 - 1 ^ 2) = 0 := by norm_num

theorem radius_one_solves (t : ℝ) :
    HasDerivAt (fun _ : ℝ => (1 : ℝ)) ((1 : ℝ) * (1 - 1 ^ 2)) t := by
  rw [radial_field_one]
  exact hasDerivAt_const t 1

theorem fixed_mem_omegaLimit {α : Type*} [TopologicalSpace α]
    (ϕ : ℝ → α → α) (p : α) (h : ∀ t, ϕ t p = p) :
    p ∈ omegaLimit atTop ϕ {p} := by
  rw [mem_omegaLimit_iff_frequently]
  intro n hn
  refine Frequently.of_forall fun t => ⟨p, rfl, ?_⟩
  show ϕ t p ∈ n
  rw [h t]
  exact mem_of_mem_nhds hn
```
:::

::: solution exr:pbt-semistable
1. $r' = 0$ per $r = 1$, quindi la circonferenza goniometrica è un'orbita periodica. Per $0 < r < 1$, $r' > 0$ e $r$ cresce fino a un limite $\le 1$, che deve essere uno zero di $r(1 - r)^2$, quindi è $1$. Per $r_0 > 1$, $r' \ge r_0 (r_0 - 1)^2 > 0$ finché $r \ge r_0$, quindi $r$ cresce senza limite.
2. Qui $h(r) = (1 - r)^2$ e $h'(1) = 0$, quindi $P'(1) = e^0 = 1$ per l'@exr:pbt-multiplier. La divergenza $2h + r h' = 2(1 - r)^2 - 2r(1 - r)$ si annulla per $r = 1$, quindi anche l'@eq:pbt-multiplier dà $1$.
3. È un ciclo limite, poiché l'anello $\frac12 < r < 2$ non contiene altre orbite periodiche. Non è attrattivo, poiché le soluzioni che partono dall'esterno lasciano ogni insieme limitato. Non è repulsivo, poiché le soluzioni che partono dall'interno vi si avvicinano.
:::

::: solution exr:pbt-omega-intersection
Scriviamo $T_s = \{ \varphi_t(\boldsymbol{\xi}) : t \ge s \}$.

1. Se $\varphi_{t_k}(\boldsymbol{\xi}) \to \mathbf{q}$ con $t_k \to \infty$, allora per ogni $s$ tutti tranne un numero finito di questi punti appartengono a $T_s$, quindi $\mathbf{q} \in \overline{T_s}$. Viceversa, se $\mathbf{q} \in \overline{T_k}$ per ogni intero $k$, esiste un $t_k \ge k$ tale che $|\varphi_{t_k}(\boldsymbol{\xi}) - \mathbf{q}| < 1/k$, quindi $\mathbf{q} \in \omega(\boldsymbol{\xi})$.
2. Un'intersezione di insiemi chiusi è chiusa.
3. Le code di $\varphi_s(\boldsymbol{\xi})$ sono $T_{s + s'}$, con $s' \ge 0$. Poiché le code decrescono, l'intersezione delle chiusure di $T_u$ per $u \ge s$ coincide con quella per $u \ge 0$.
4. Se la soluzione di $\boldsymbol{\xi}$ appartiene a $K$ per ogni $t \le 0$, allora $\alpha(\boldsymbol{\xi})$ è un sottoinsieme non vuoto, compatto, connesso e invariante di $K$, e $\operatorname{dist}(\varphi_t(\boldsymbol{\xi}), \alpha(\boldsymbol{\xi})) \to 0$ per $t \to -\infty$. La soluzione di $\mathbf{y}' = -\mathbf{f}(\mathbf{y})$ che parte da $\boldsymbol{\xi}$ è $\mathbf{y}(t) = \varphi_{-t}(\boldsymbol{\xi})$, che appartiene a $K$ per $t \ge 0$. Il suo insieme $\omega$-limite è $\alpha(\boldsymbol{\xi})$, e le orbite dei due campi sono gli stessi insiemi, quindi il @thm:pbt-limit-set per $-\mathbf{f}$ dà l'enunciato.
:::

::: solution exr:pbt-encloses
1. Consideriamo un qualsiasi $\boldsymbol{\xi} \in K$. La sua soluzione resta in $K$ e $\omega(\boldsymbol{\xi}) \subseteq K$ non contiene equilibri, quindi è un'orbita periodica $\Gamma$ per il @thm:pbt-poincare-bendixson.
2. Per il @thm:phpl-orbit-encloses l'interno di $\Gamma$ contiene un equilibrio, che non sta in $K$. L'insieme $\{ r > b \}$ è connesso, non limitato e disgiunto da $\Gamma$, quindi sta all'esterno di $\Gamma$. Quindi l'equilibrio sta nel disco $r < a$. Questo disco è connesso e disgiunto da $\Gamma$ e interseca l'interno di $\Gamma$, quindi sta all'interno di $\Gamma$.
3. Per l'@exr:phpl-dulac-annulus con $B = 1$ sull'anello $D = \{ a' < r < b' \}$, con $a'$ poco minore di $a$ e $b'$ poco maggiore di $b$, dove la divergenza è ancora negativa, $D$ contiene al massimo un'orbita chiusa. Il punto 1 ne dà una.
:::

::: solution exr:pbt-saddle-square
Sia $\mathbf{f} = J \nabla H - \varepsilon H \nabla H$ con $H = \sin x \sin y$. La sua derivata è $D\mathbf{f} = J D^2 H - \varepsilon (H D^2 H + \nabla H \nabla H^{\mathsf{T}})$.

1. Ciascun lato di $Q$ è unione di orbite: gli angoli sono equilibri e i lati aperti sono orbite, come si mostra dopo l'@eq:pbt-saddle-cycle. Una soluzione che parte dal bordo vi resta, e il @lem:pbt-boundary mostra che l'insieme compatto $Q$ è una regione intrappolante.
2. In $\mathbf{c}$, $\nabla H = \mathbf{0}$, $H = 1$ e $D^2 H = -I$, quindi $D\mathbf{f} = -J + \varepsilon I = \begin{pmatrix} \varepsilon & -1 \\ 1 & \varepsilon \end{pmatrix}$, con autovalori $\varepsilon \pm i$: un fuoco repulsivo. In $(0, 0)$, $H = 0$, $\nabla H = \mathbf{0}$ e $D^2 H = \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, quindi $D\mathbf{f} = J D^2 H = \begin{pmatrix} 1 & 0 \\ 0 & -1 \end{pmatrix}$, un punto di sella. Negli altri angoli $D^2 H = \pm \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix}$, quindi anche quelli sono punti di sella.
3. All'interno di $Q$, $\frac{d}{dt} H = -\varepsilon H \lVert \nabla H \rVert^2 < 0$ lontano da $\mathbf{c}$. Su un'orbita periodica $H$ tornerebbe al suo valore, il che è impossibile per una funzione strettamente decrescente. Il bordo è composto di equilibri e di orbite non chiuse.
4. Gli angoli sono equilibri in $Q$ che non respingono, quindi il @thm:pbt-trapping non si applica.
:::

::: solution exr:pbt-lienard-apply
1. $g(x) = \mu (x^4 - 1)$ è pari e $h(x) = x$ è dispari e positivo per $x > 0$. $G(x) = \mu (x^5/5 - x) = \mu x (x^4/5 - 1)$ è negativa su $(0, a)$ con $a = 5^{1/4}$. Su $(a, \infty)$ è positiva, crescente poiché $G' = g > 0$ per $x > 1$, e tende a $\infty$. Per la @prop:pbt-lienard esiste una e una sola orbita periodica.
2. Il sistema di Rayleigh è $x' = y$, $y' = -x + (1 - y^2) y$. Per l'@exr:phpl-lienard, lungo le sue soluzioni $u = \sqrt3 \, y$ e $w = u'$ soddisfano il sistema di van der Pol con $\mu = 1$. L'applicazione $(x, y) \mapsto (u, w) = \big( \sqrt3 \, y, \sqrt3 (-x + (1 - y^2) y) \big)$ è un diffeomorfismo del piano, con inversa $y = u/\sqrt3$ e $x = (1 - y^2) y - w/\sqrt3$, e lascia fisso $\mathbf{0}$. Trasforma orbite in orbite. Quindi l'unicità e l'attrattività del ciclo di van der Pol valgono anche per l'equazione di Rayleigh.
3. $G(x) = x^5/5 - \frac53 x^3 + 4x = x \big( \frac15 z^2 - \frac53 z + 4 \big)$ con $z = x^2$. Il polinomio di secondo grado ha discriminante $\frac{25}{9} - \frac{16}{5} = -\frac{19}{45} < 0$, quindi è positivo, e $G > 0$ su $(0, \infty)$, senza cambio di segno. Non esiste uno zero positivo $a$, e le ipotesi non sono soddisfatte. In questo caso non esiste affatto alcuna orbita periodica: nel piano di Liénard $E = \frac12 (x^2 + y^2)$ ha $E' = -x G(x) \le 0$, con uguaglianza solo sull'asse $y$, quindi $E$ non può tornare al suo valore lungo un'orbita chiusa.
:::

::: solution exr:pbt-bendixson-paper
1. Bendixson considera una semicurva integrale che resta in una regione limitata. Mostra che i suoi punti limite formano una curva integrale chiusa quando nessuno di essi è un punto singolare. Quando ci sono solo un numero finito di punti singolari, l'insieme limite può anche essere costituito da punti singolari uniti da curve integrali. Sono il @thm:pbt-poincare-bendixson e il @cor:pbt-general. Le sue $X$ e $Y$ sono continue con derivate parziali prime continue, ipotesi più debole rispetto alle funzioni analitiche di Poincaré.
2. Bendixson prende un segmento che le curve attraversano in una sola direzione, come nella @def:pbt-transversal. Chiude un arco della curva fra due attraversamenti con un pezzo del segmento e osserva che la curva non può tornare nella parte limitata. Dà per noto che questa curva chiusa separa il piano, come era usuale all'epoca; la prima dimostrazione rigorosa del teorema di Jordan sulle curve, di Veblen, apparve nel 1905.
3. Il suo criterio dice che se $\frac{\partial X}{\partial x} + \frac{\partial Y}{\partial y}$ ha segno costante e non è identicamente $0$ in una regione semplicemente connessa, allora lì non ci sono curve integrali chiuse. La dimostrazione è il teorema di Green applicato alla regione interna alla curva. Il @thm:phpl-dulac è questo criterio per il campo $B \mathbf{f}$, e il caso di Bendixson è $B = 1$.
:::

::: solution exr:pbt-vanderpol-paper
1. Van der Pol scrive $\ddot v - \varepsilon (1 - v^2) \dot v + v = 0$ per un circuito a triodo, dopo aver riscalato la tensione e il tempo. Questa è l'@eq:pbt-van-der-pol con $x = v$ e $\mu = \varepsilon$. Il parametro misura l'intensità dello smorzamento non lineare, che immette energia ad ampiezza piccola e la toglie ad ampiezza grande, a confronto con la forza di richiamo del circuito oscillante.
2. L'isoclina di pendenza $k$ è la curva $-x + (1 - x^2) y = k y$, cioè $y = x / (1 - x^2 - k)$. Per $k = 0$ è $y = x / (1 - x^2)$, con asintoti in $x = \pm 1$, e l'isoclina di pendenza infinita è l'asse $x$. Tracciando brevi tratti di pendenza $k$ su queste curve per $k = 0, \pm 1, \pm 2$ e seguendole da $(0.5, 0)$ e $(3, 0)$ si ottiene una curva chiusa passante per $(\pm 2.01, 0)$ vicina alla @fig:pbt-opening.
3. Per $\varepsilon$ grande van der Pol trova che il periodo cresce in proporzione a $\varepsilon$, il tempo di rilassamento, e disegna le lente salite e i salti rapidi della @fig:pbt-relaxation. Il termine principale $(3 - 2\ln 2)\mu$ dà $8.07$ per $\mu = 5$ e $16.14$ per $\mu = 10$, contro i valori calcolati $11.61$ e $19.08$. Con la correzione $7.014 \, \mu^{-1/3}$ della @sec:pbt-poincare-map le stime sono $12.17$ e $19.39$, che sbagliano rispettivamente del $5\%$ e dell'$1.6\%$.
:::
