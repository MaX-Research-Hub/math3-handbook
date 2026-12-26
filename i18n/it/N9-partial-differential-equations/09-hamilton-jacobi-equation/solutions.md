---
title: Soluzioni
source: content/N9-partial-differential-equations/09-hamilton-jacobi-equation/solutions.md
source_hash: "555608ca"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:phj-opening
1. Sulla retta $x_1 = 0$, dove entrambi i punti sono i più vicini, e nei due punti di $K$. In un punto di $K$ la funzione è $|x - y|$, che non ha derivata in $x = y$.
2. $u(x) = \frac{x_2}{2}$. Allora $|\nabla u| = \frac12 = \frac1c$.
:::

::: answer chk:phj-characteristics
1. Qui $F = p_1 + p_2^2$. Quindi $x_1' = 1$, $x_2' = 2p_2$, $z' = p_1 + 2p_2^2$, e $p_1' = p_2' = 0$. Su una striscia $z' = p_2^2$.
2. Per $u(x, 0) = x$ servono $q_1 = 1$ e $q_1^2 + q_2^2 = 4$, quindi $q = (1, \sqrt3)$ oppure $q = (1, -\sqrt3)$. Per $u(x, 0) = 3x$ servirebbe $q_1 = 3$ e $q_2^2 = -5$, quindi non c'è pendenza e non c'è soluzione.
:::

::: answer chk:phj-envelopes
1. La condizione è $x - \frac{1}{a^2} = 0$, quindi $a = x^{-1/2}$ e $u = 2\sqrt x$. Questa soddisfa $u = xu' + \frac{1}{u'}$.
2. La condizione è $x - at = 0$, quindi $a = \frac xt$ e $u = \frac{x^2}{t} - \frac{x^2}{2t} = \frac{x^2}{2t}$.
:::

::: answer chk:phj-eikonal
1. La normale sinistra punta al centro, e $\kappa = 1$. Tutti i punti focali sono al centro.
2. Serve $\sin \theta_2 = 2 \sin \theta_1 < 1$, quindi $|\theta_1| < 30^\circ$.
:::

::: answer chk:phj-hamilton
1. $x' = p$ e $p' = -1$. Quindi $p = p_0 - t$ e $x = x_0 + p_0t - \frac{t^2}{2}$, il moto di un corpo che cade.
2. Per tutti i tempi. Qui $H' \circ g' = g'$ non decresce, quindi le rette dell'@eq:phj-lines si allontanano tra loro, e il tempo $T$ del @thm:pfo-breaking è infinito.
:::

::: answer chk:phj-duality
1. $L(q) = \max_p \big( p \cdot (q - b) - \frac12 |p|^2 \big) = \frac12 |q - b|^2$.
2. Per $q > 0$ il massimo è in $p = \log q$ e $L(q) = q \log q - q$. Per $q < 0$, $pq - e^p \to \infty$ per $p \to -\infty$. Per $q = 0$ l'estremo superiore $0$ non è raggiunto. La funzione $e^p$ non è superlineare per $p \to -\infty$.
:::

::: answer chk:phj-hopf-lax
1. $L(q) - K|q| = |q| \big( \frac12 |q| - K \big) > 0 = L(0)$ per $|q| > 2K$.
2. Con $q = \frac{x - y}{t}$ vale $u = \min_q \big( tL(q) + b \cdot x - tb \cdot q \big) = b \cdot x - t \max_q (b \cdot q - L(q)) = b \cdot x - tH(b)$. Le caratteristiche dell'@eq:phj-lines hanno pendenza $b$ per ogni $\xi$ e danno $u = b \cdot \xi + t(b \cdot DH(b) - H(b)) = b \cdot x - tH(b)$.
:::

::: answer chk:phj-uniqueness
1. Entrambe sì. Un minimo di funzioni lineari ha costante $0$, poiché il primo membro dell'@eq:phj-semiconcave è al più $0$. Per $\cos x$ la derivata seconda è al più $1$, quindi $C = 1$ funziona.
2. Nei punti $(0, t)$ con $t > 0$. Lì il primo membro è $2|z|$ per $z$ piccolo. Per $|x| = \frac t2$ il punto angoloso è rivolto verso l'alto.
:::

::: answer chk:phj-computing
1. $U = \frac12 \sqrt2 = 0.7071$. Questa è la distanza dalla retta per i due vicini con valore $0$.
2. Inizia in $-\infty$, e ogni intersezione è un numero finito. Quindi l'intersezione è sempre a destra del punto in cui inizia.
:::

## Soluzioni

::: solution exr:phj-square-hamiltonian
Qui $H(p) = p^2$ e $H'(p) = 2p$. Per l'@eq:phj-lines la caratteristica da $\xi$ è $x = \xi + 2pt$ con $p = g'(\xi)$, e $u = g(\xi) + t(2p^2 - p^2) = g(\xi) + p^2t$. Per $g = x^2$ vale $p = 2\xi$ e $x = \xi(1 + 4t)$, quindi
$$ u = \xi^2 + 4\xi^2t = \xi^2(1 + 4t) = \frac{x^2}{1 + 4t} . $$
Verifica: $u_t = -\frac{4x^2}{(1 + 4t)^2}$ e $(u_x)^2 = \frac{4x^2}{(1 + 4t)^2}$.
:::

::: solution exr:phj-quartic
La funzione $pq - \frac{p^4}{4}$ è massima in $p^3 = q$. Quindi $L(q) = q^{4/3} - \frac14 q^{4/3} = \frac34 |q|^{4/3}$. Questo è l'@ex:phj-powers con $a = 4$ e $b = \frac43$. Per il secondo massimo, $pq - \frac34 |q|^{4/3}$ è concava in $q$ con derivata $p - q^{1/3}$, dove la radice ha il segno di $q$. È $0$ in $q = p^3$, e il valore è $p^4 - \frac34 p^4 = \frac{p^4}{4} = H(p)$.
:::

::: solution exr:phj-outside-disc
La pendenza sulla circonferenza è normale alla circonferenza e ha lunghezza $1$, quindi nel punto $y$ è $y$ oppure $-y$. Le caratteristiche sono le rette $x = (1 + s)y$ oppure $x = (1 - s)y$ con $u = s$. Questo dà $u = |x| - 1$ oppure $u = 1 - |x|$. Quindi esistono due sole soluzioni di classe $C^2$ per $|x| \ge 1$. Infatti $\nabla u(y) \cdot y$ è continua sulla circonferenza e assume solo i valori $1$ e $-1$, quindi ha segno costante. Allora la @prop:phj-characteristics determina $u$ su ogni raggio, poiché la caratteristica con pendenza $\pm y$ è proprio quel raggio, per $s$ positivo o per $s$ negativo, e resta nella regione.
:::

::: solution exr:phj-parabola-data
Minimizza $\frac{(x - y)^2}{2t} + y^2$ rispetto a $y$. La derivata è $\frac{y - x}{t} + 2y$, che è $0$ in $y = \frac{x}{1 + 2t}$. Allora $x - y = \frac{2tx}{1 + 2t}$ e
$$ u = \frac{2tx^2}{(1 + 2t)^2} + \frac{x^2}{(1 + 2t)^2} = \frac{x^2}{1 + 2t} . $$
Verifica: $u_t = -\frac{2x^2}{(1 + 2t)^2}$ e $\frac12 (u_x)^2 = \frac12 \cdot \frac{4x^2}{(1 + 2t)^2}$. Il minimo esiste poiché la funzione tende a $\infty$ al crescere di $|y|$. La condizione di Lipschitz serviva solo per limitare la regione dei punti di minimo.
:::

::: solution exr:phj-exponential
Sull'asse $u = 1$ e $u_x = 0$, quindi $u_y = 1$ oppure $u_y = -1$. Per il @thm:phj-local ogni scelta dà una soluzione vicino a un punto dell'asse. La funzione $v = \log u$ è definita vicino all'asse, poiché lì $u > 0$, e $\nabla v = \frac{\nabla u}{u}$. Quindi $|\nabla v| = 1$ e $v = 0$ sull'asse. Le soluzioni sono $v = \pm y$, e $u = e^y$ oppure $u = e^{-y}$. Sono due.
:::

::: solution exr:phj-clairaut-plane
1. Il gradiente del piano è $(a, b)$, e $xa + yb + f(a, b)$ è $u$.
2. La condizione dell'@eq:phj-envelope è $(x, y) = -\nabla f(a, b)$. Per la prima $f$ dà $(a, b) = (x, y)$ e $u = x^2 + y^2 - \frac12 (x^2 + y^2) = \frac12 (x^2 + y^2)$. Per la seconda $f$ sia $w = \sqrt{1 + a^2 + b^2}$. Allora $(x, y) = -\frac{(a, b)}{w}$, quindi $1 - x^2 - y^2 = \frac{1}{w^2}$, e
$$ u = -\frac{a^2 + b^2}{w} + w = \frac1w = \sqrt{1 - x^2 - y^2} . $$
I piani sono i piani tangenti alla semisfera superiore della sfera unitaria.
:::

::: solution exr:phj-smooth-duality
Fissato $q$, la funzione $p \cdot q - H(p)$ è continua e tende a $-\infty$ per $|p| \to \infty$, quindi ha un punto di massimo $p$. Lì $DH(p) = q$. Quindi $DH$ è suriettiva. È iniettiva, perché per $p \ne r$
$$ (DH(p) - DH(r)) \cdot (p - r) = \int_0^1 (p - r) \cdot D^2H(r + s(p - r))(p - r) \, ds > 0 . $$
La matrice $D^2H$ è invertibile, quindi l'inversa $P$ è di classe $C^1$ (@thm:inverse-function). Ora $L(q) = P(q) \cdot q - H(P(q))$. Deriva:
$$ L_{q_i} = P_i + \sum_k \big( q_k - H_{p_k}(P) \big) \frac{\partial P_k}{\partial q_i} = P_i , $$
poiché $DH(P(q)) = q$. Quindi $DL = P$, $L$ è di classe $C^2$ e $D^2L(q) = D^2H(P(q))^{-1}$, che è di nuovo definita positiva. Quindi $L$ è convessa. È superlineare, poiché $L(q) \ge M|q| - \max_{|p| = M} H(p)$ per ogni $M > 0$. Perciò $p \cdot q - L(q)$ ha un massimo in $q$ per $p$ fissato. Lì $p = DL(q) = P(q)$, quindi $q = DH(p)$, e il valore è $p \cdot q - (p \cdot q - H(p)) = H(p)$. La parte 2 vale con $q = DH(p)$ (@prop:ext-convex-tangent), poiché $H$ è convessa.
:::

::: solution exr:phj-ellipse
Sia $\gamma = (a\cos\theta, b\sin\theta)$ e $w = \sqrt{a^2\sin^2\theta + b^2\cos^2\theta}$, la lunghezza di $\gamma'$. Il versore normale interno è $-\frac1w (b\cos\theta, a\sin\theta)$, e la curvatura è $\frac{ab}{w^3}$. Quindi il punto focale è
$$ \gamma - \frac{w^2}{ab}(b\cos\theta, a\sin\theta) = \Big( \frac{a^2 - w^2}{a}\cos\theta , \; \frac{b^2 - w^2}{b}\sin\theta \Big) = \Big( \frac{a^2 - b^2}{a}\cos^3\theta , \; -\frac{a^2 - b^2}{b}\sin^3\theta \Big) . $$
Questo punto soddisfa $(aX)^{2/3} + (bY)^{2/3} = (a^2 - b^2)^{2/3}$. La distanza dalla curva lungo la normale è $\frac{w^3}{ab}$. È minima dove $\sin\theta = 0$, con valore $\frac{b^2}{a}$. Quindi i primi punti focali sono $\big( {\pm\frac{a^2 - b^2}{a}}, 0 \big)$. Per $a = 2$ e $b = 1$ la distanza è $\frac12$, e i punti sono $(\pm\frac32, 0)$, gli estremi del segmento spesso.
:::

::: solution exr:phj-lipschitz-slope
1. Per ogni $y$ il valore $tL(\frac{x - y}{t}) + g(y)$ è al più quello con $g_1$. Quindi i minimi hanno lo stesso ordine.
2. Sia $r = |x - y| > 0$ e $y' = y + \lambda(x - y)$ con $0 < \lambda < 1$. Allora $|x - y'| = (1 - \lambda)r$ e $g(y') \le g(y) + K\lambda r$. Poiché $y$ è un punto di minimo,
$$ \frac{r^2}{2t} + g(y) \le \frac{(1 - \lambda)^2r^2}{2t} + g(y) + K\lambda r . $$
Quindi $(2\lambda - \lambda^2)\frac{r^2}{2t} \le K\lambda r$. Dividi per $\lambda r$ e fai tendere $\lambda \to 0$. Questo dà $\frac rt \le K$.
:::

::: solution exr:phj-steps
1. Per $m = 1$ questa è la definizione. Supponila per $m - 1$ passi. Per l'@eq:phj-steps con $s = t - \frac tm$ ottieni $u(x, t) = \min_{y_{m-1}} \big\{ \frac tm L\big( \frac mt (x - y_{m-1}) \big) + u(y_{m-1}, s) \big\}$. Per $u(y_{m-1}, s)$ inserisci la formula con $m - 1$ passi, di lunghezza $\frac{s}{m - 1} = \frac tm$.
2. In un passo $u(0, 1) = \min_y \{ (y^2 - 1)^2 + 2|y| \}$. Per $r = |y| \le 1$ il valore è $1 + 2r(1 - r) + r^4 \ge 1$, e per $r \ge 1$ è almeno $2$. Quindi $u(0, 1) = 1$, in $y = 0$. Con due passi si va da $y_0 = 0$ a $y_1 = \frac12$ e di nuovo a $0$. Le velocità sono $1$ e $-1$, con $L = 0$, e $g(0) = 0$. Quindi il valore è $0$, e non può essere minore, poiché $L$ e $g$ non sono negative. La velocità media di questo percorso è $0$, e $L(0) = 1 > \frac12 L(1) + \frac12 L(-1)$. Per una $L$ convessa un cambio di direzione non aiuta mai.
:::

::: solution exr:phj-stability
Sia $c = \sup |g - g_1|$, e supponi che sia finito. Allora $g \le g_1 + c$. La formula con $g_1 + c$ dà $v + c$. Per la parte 1 dell'@exr:phj-lipschitz-slope, la cui dimostrazione vale per ogni $H$ di questo tipo, $u \le v + c$. Scambia $g$ e $g_1$ e ottieni $|u - v| \le c$.

Sia $H$ di classe $C^2$ e uniformemente convessa. I dati sono le funzioni lipschitziane limitate $g$ con la distanza $\sup |g - g_1|$. Le soluzioni sono le funzioni lipschitziane, limitate per $t = 0$ e con le proprietà 2 e 3 del @thm:phj-unique. La loro distanza è $\sup |u - v|$ su $\mathbb{R}^n \times [0, \infty)$, che è finita per la maggiorazione. Per ogni $g$ esiste una e una sola soluzione, e dipende in modo continuo da $g$ per la maggiorazione.
:::

::: solution exr:phj-semiconcave-data
Sia $y$ un punto di minimo per $u(x, t)$. Per $x + z$ usa $y + z$, e per $x - z$ usa $y - z$. Tutte e tre le velocità sono $\frac{x - y}{t}$, quindi i termini con $L$ si cancellano:
$$ u(x + z, t) - 2u(x, t) + u(x - z, t) \le g(y + z) - 2g(y) + g(y - z) \le C|z|^2 . $$
Non serve nessuna stima di $L$, quindi $H$ può non essere uniformemente convessa. Nella @prop:phj-semiconcave tutti e tre i percorsi partono dallo stesso $y$, e la convessità di $H$ dà la maggiorazione.
:::

::: solution exr:phj-oscillator
Le equazioni sono $x' = p$ e $p' = -x$. Con $x(0) = \xi$ e $p(0) = g'(\xi) = 0$ ottieni $x = \xi\cos t$ e $p = -\xi\sin t$. Il valore soddisfa $z' = p^2 - H = \frac12 (p^2 - x^2) = -\frac12 \xi^2\cos 2t$, quindi $z = -\frac14 \xi^2\sin 2t = -\frac12 \xi^2\sin t\cos t$. Con $\xi = \frac{x}{\cos t}$ questo diventa
$$ u(x, t) = -\tfrac12 x^2\tan t . $$
Verifica: $u_t = -\frac{x^2}{2\cos^2 t}$ e $\frac12 (u_x^2 + x^2) = \frac12 x^2(\tan^2 t + 1) = \frac{x^2}{2\cos^2 t}$. Per $t = \frac\pi2$ tutte le caratteristiche si incontrano in $x = 0$, e $u(x, t) \to -\infty$ per ogni $x \ne 0$. La soluzione liscia finisce per tutti gli $x$ nello stesso istante.
:::

::: solution exr:phj-many-solutions
1. $u_m(x, t) = \min(0, m|x| - m^2t)$. Dove è negativa e $x \ne 0$, $u_t = -m^2$ e $u_x = \pm m$. Dove $|x| > mt$ vale $0$. Gli altri punti stanno su tre semirette. È lipschitziana con $u_m(x, 0) = 0$.
2. Quasi ovunque $u_t = -(u_x)^2 \le 0$. Per il teorema di Fubini, per quasi ogni $x$ questo vale per quasi ogni $t$. Per un $x$ di questo tipo la funzione lipschitziana $u(x, \cdot)$ è l'integrale della sua derivata (@thm:ldiff-ftc), quindi $u(x, t) \le u(x, 0) = 0$. Questi $x$ sono densi e $u$ è continua, quindi $u \le 0$ ovunque.
:::

::: solution exr:phj-hamilton1828
1. Se $\nu = \nabla V$ con $V \in C^2$, allora $D\nu = D^2V$ è simmetrica. Se $D\nu$ è simmetrica, allora $\nu$ è un campo chiuso su una palla, e il @thm:poincare-lemma dà un potenziale $V$. È di classe $C^2$, poiché il suo gradiente è di classe $C^1$. Allora $|\nabla V| = |\nu| = 1$. Per la @prop:phj-characteristics con $F = \frac12 (|p|^2 - 1)$ le caratteristiche soddisfano $x' = p$ e $p' = 0$. Quindi sono le rette nella direzione $\nu(x)$, e $\nu$ è costante lungo ciascuna di esse.
2. Sia $w(x) \in S$ il punto di riflessione del raggio che raggiunge $x$. Supponi che $w$ sia di classe $C^1$. Allora $V(x) = |w - O| + |x - w|$, con $e = \frac{w - O}{|w - O|}$ e $e' = \frac{x - w}{|x - w|}$. Per un vettore $h$ sia $\dot w = Dw(x)h$, che è tangente a $S$. La derivata di $V$ nella direzione $h$ è
$$ e \cdot \dot w + e' \cdot (h - \dot w) = e' \cdot h + (e - e') \cdot \dot w = e' \cdot h , $$
poiché $e - e'$ è normale a $S$. Quindi $\nabla V = e'$.
3. L'enunciato da cercare è che i raggi riflessi intersecano le superfici $V = \text{costante}$ ortogonalmente. Confronta il modo in cui Hamilton lo ricava con la parte 2.
:::

::: solution exr:phj-hopf1965
1. Il gradiente in $x$ è $p$ e la derivata in $t$ è $-H(p)$.
2. Per ogni $y$ e $p$ vale $tL(\frac{x - y}{t}) \ge p \cdot (x - y) - tH(p)$ e $g(y) \ge p \cdot y - G(p)$. La somma è $\ge p \cdot x - G(p) - tH(p)$. Quindi il valore di Hopf-Lax è almeno il secondo membro per ogni $p$. Ora sia $y$ un punto di minimo, $q = \frac{x - y}{t}$ e $p = \nabla g(y)$. Poiché $g$ è convessa, $g(r) \ge g(y) + p \cdot (r - y)$ per ogni $r$, quindi $G(p) = p \cdot y - g(y)$. Affermiamo che $L(q) + H(p) = p \cdot q$. Sia $q'$ un vettore e sia $0 < \lambda < 1$. Per il punto $y - \lambda t(q' - q)$ la velocità è $q + \lambda(q' - q)$. Il minimo in $y$ e la convessità di $L$ danno
$$ \lambda t \big( L(q') - L(q) \big) \ge tL(q + \lambda(q' - q)) - tL(q) \ge g(y) - g\big( y - \lambda t(q' - q) \big) . $$
Dividi per $\lambda t$ e fai tendere $\lambda \to 0$: $L(q') - L(q) \ge p \cdot (q' - q)$. Quindi $p \cdot q - L(q)$ è il massimo di $p \cdot q' - L(q')$, che è $H(p)$. Con questo $p$ entrambe le disuguaglianze sono uguaglianze.
3. Il punto da cercare è che la formula dà una soluzione quasi ovunque, anche se $H$ non è convessa. Il passo principale è breve. Sia $u$ differenziabile in $(x, t)$, e sia $p$ un punto di massimo per $(x, t)$. La funzione $p \cdot x' - G(p) - t'H(p)$ è al più $u(x', t')$, con uguaglianza in $(x, t)$. Quindi in quel punto hanno le stesse derivate, cioè $\nabla u = p$ e $u_t = -H(p)$.
:::

::: solution exr:phj-points
Il programma `Distance` in `examples/N9/hopflax/hopflax.go` dà questi numeri.

| $h$ | errore massimo | errore diviso per $h \lvert\log h\rvert$ | giri |
| --- | --- | --- | --- |
| $\frac{1}{20}$ | $0.0341$ | $0.228$ | $3$ |
| $\frac{1}{40}$ | $0.0221$ | $0.239$ | $3$ |
| $\frac{1}{80}$ | $0.0136$ | $0.249$ | $3$ |
| $\frac{1}{160}$ | $0.0082$ | $0.258$ | $3$ |

L'errore è un po' più grande di un multiplo di $h$, come per una sola sorgente. Il numero di giri non cresce, e l'ultimo giro conferma solo che niente cambia. L'errore è massimo sul bordo inferiore vicino a $x_1 = 0.54$, lontano dalle sorgenti e vicino alla retta sulla quale due di loro sono alla stessa distanza.
:::

::: solution exr:phj-lean
Il quadrato della norma di $p - q$ non è negativo, e `norm_sub_sq_real` lo espande.

```lean
import Mathlib.Analysis.InnerProductSpace.Basic
import Mathlib.Tactic.Linarith

theorem young_half {E : Type*} [NormedAddCommGroup E] [InnerProductSpace ℝ E]
    (p q : E) : inner ℝ p q ≤ ‖p‖ ^ 2 / 2 + ‖q‖ ^ 2 / 2 := by
  have h := norm_sub_sq_real p q
  linarith [sq_nonneg ‖p - q‖]
```
:::
