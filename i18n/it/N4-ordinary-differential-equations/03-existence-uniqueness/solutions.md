---
title: Soluzioni
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/solutions.md
source_hash: "3bca9a12"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:exu-ivp
1. Con $x_1 = y$ e $x_2 = y'$: $x_1' = x_2$ e $x_2' = tx_1 - x_2^3$. Quindi $\mathbf{f}(t, \mathbf{x}) = (x_2, \, tx_1 - x_2^3)$ e $D_{\mathbf{x}}\mathbf{f} = \begin{bmatrix} 0 & 1 \\ t & -3x_2^2 \end{bmatrix}$.
2. Non su $\mathbb{R}^2$: per $t \ne 0$, $|f(t, x) - f(t, 0)|/|x| = |t|/\sqrt{|x|} \to \infty$ per $x \to 0$, e ogni intorno di un punto $(t, 0)$ contiene un tale $t$. Sull'insieme aperto $x > 0$ la funzione è di classe $C^1$, quindi lì è localmente lipschitziana, per la @prop:exu-c1-lipschitz.
3. $\partial f/\partial x = t\cos(tx)$ soddisfa $|t\cos(tx)| \le 2$ sulla striscia, quindi $L = 2$ per il teorema di Lagrange.
:::

::: answer chk:exu-local
1. sul rettangolo $|t| \le 2$, $|y| \le r$ la maggiorazione è $M = 1 + r^2$, quindi $h = \min(2, r/(1 + r^2))$. Per $r = 1$ si ha $h = 1/2$. La funzione $r/(1 + r^2)$ ha massimo $1/2$ in $r = 1$, quindi $r = 1$ dà l'$h$ più grande. La soluzione vera $\tan t$ vive su $(-\pi/2, \pi/2)$.
2. Il @lem:exu-uniqueness richiede soltanto che entrambe le funzioni risolvano @eq:exu-system in $U$ e coincidano in un istante. La palla serve solo a costruire la soluzione, non a confrontarla con altre.
3. La funzione $3y^{2/3}$ non è localmente lipschitziana in $y$ vicino a $y = 0$: $|f(y) - f(0)|/|y| = 3|y|^{-1/3} \to \infty$ per $y \to 0$.
:::

::: answer chk:exu-maximal
1. $y = 1/(1 + t)$ su $(-1, \infty)$. Quando $t \to -1$ da destra, $y \to \infty$.
2. Sia $\mathbf{z}$ la soluzione massimale per $(t_1, \mathbf{x}(t_1))$. Poiché $\mathbf{x}$ è una soluzione per questo punto, il @thm:exu-maximal dà che $\mathbf{x}$ è una restrizione di $\mathbf{z}$. In particolare $t_0$ appartiene all'intervallo di $\mathbf{z}$ e $\mathbf{z}(t_0) = \mathbf{x}_0$, quindi $\mathbf{z}$ è una soluzione del problema in $t_0$ ed è una restrizione di $\mathbf{x}$. Quindi le due coincidono.
3. Se $\omega_+$ appartenesse all'intervallo, allora $(\omega_+, \mathbf{x}(\omega_+)) \in U$, e il @thm:exu-picard-lindelof fornisce una soluzione per questo punto su un intorno di $\omega_+$. Per il @lem:exu-gluing questa prolunga $\mathbf{x}$ oltre $\omega_+$, il che contraddice la massimalità.
:::

::: answer chk:exu-blowup
1. Sì. Il membro di destra è di classe $C^1$ e $|x\cos x + \sin t| \le 1 + |x|$, quindi la @prop:exu-linear-growth si applica con $a = b = 1$.
2. Separando le variabili si ottiene $-1/(2y^2) = t - 1/2$, quindi $y = 1/\sqrt{1 - 2t}$ su $(-\infty, 1/2)$, e $y \to \infty$ per $t \to 1/2$.
3. $\omega_+ = \infty$. Se $\omega_+$ fosse finito, il @cor:exu-blowup-strip darebbe $\lVert \mathbf{x}(t) \rVert \to \infty$ per $t \to \omega_+$.
:::

::: answer chk:exu-peano
1. $y = 0$ e $y = t|t|/4$. Per la seconda, $y' = |t|/2 = \sqrt{|y|}$. La funzione uguale a $0$ per $t \le 0$ e a $t^2/4$ per $t > 0$ è una terza.
2. Sì, $\int_0^1 dr/r^2 = \infty$. Ma $\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le \lVert \mathbf{x} - \mathbf{y} \rVert^2$ rende la derivata di $\mathbf{f}(t, \cdot)$ nulla in ogni punto, quindi su una striscia $\mathbf{f}$ dipende solo da $t$. Il modulo $r^2$ non aggiunge nulla.
3. La soluzione per $(0, 1)$ è $(t + 1)^3$, che è positiva per $t > -1$. Sul semipiano $y > 0$ il membro di destra è localmente lipschitziano, quindi in avanti nel tempo la soluzione è unica e i metodi la seguono. Le soluzioni si diramano solo dove toccano $y = 0$, cosa che questa fa in $t = -1$, nel passato.
:::

::: answer chk:exu-flow
1. $\varphi_t(\xi) = \tan(t + \arctan \xi)$ su $J(\xi) = (-\pi/2 - \arctan \xi, \, \pi/2 - \arctan \xi)$. Per $s \in J(\xi)$ il numero $s + \arctan \xi$ appartiene a $(-\pi/2, \pi/2)$, quindi $\arctan \varphi_s(\xi) = s + \arctan \xi$ e $\varphi_t(\varphi_s(\xi)) = \tan(t + s + \arctan \xi) = \varphi_{t + s}(\xi)$.
2. Se $\mathbf{x}(0) = \mathbf{y}(5)$, allora $t \mapsto \mathbf{y}(t + 5)$ è una soluzione del sistema autonomo con lo stesso valore in $0$ di $\mathbf{x}$. Per l'unicità $\mathbf{y}(t) = \mathbf{x}(t - 5)$: la seconda soluzione è la prima ritardata di $5$ e le due hanno la stessa orbita.
3. Gli equilibri sono $0$ e $1$. Le orbite sono $\{0\}$, $\{1\}$, $(-\infty, 0)$, $(0, 1)$ e $(1, \infty)$. Un intervallo è invariante esattamente quando è unione di orbite, cioè quando ciascuno dei suoi estremi finiti è $0$ o $1$: per esempio $(0, 1)$, $[0, 1]$, $(0, \infty)$ e $\mathbb{R}$.
:::

::: answer chk:exu-time-change
1. $\nabla H \cdot \mathbf{f} = 2x \cdot (-y(1 + x^2)) + 2y \cdot x(1 + x^2) = 0$. Il campo è la rotazione $(-y, x)$ moltiplicata per $g = 1 + x^2 > 0$, quindi per la @prop:exu-time-change le orbite sono quelle della rotazione: l'origine e le circonferenze centrate in essa, percorse in senso antiorario.
2. $x' = 1$ ha come soluzioni $\xi + t$ su $\mathbb{R}$. Le soluzioni di $x' = e^x$ sono $x = -\log(e^{-\xi} - t)$, che esplodono in $t = e^{-\xi}$. Entrambi i sistemi hanno un'unica orbita $\mathbb{R}$.
3. $u - \log u \ge 1$ per $u > 0$, con uguaglianza solo per $u = 1$. Quindi $H(x, y) \ge 2$, con uguaglianza solo quando $x = y = 1$.
:::

## Esercizi

::: solution exr:exu-quadratic-t
Per $c = 0$ la soluzione è $y = 0$ su $\mathbb{R}$. Per $c \ne 0$, la separazione dà $-1/y = t^2 - 1/c$, quindi $y = c/(1 - ct^2)$. Per $c < 0$ il denominatore $1 + |c|t^2$ è positivo, e la soluzione vive su $\mathbb{R}$. Per $c > 0$ l'intervallo massimale è $(-1/\sqrt{c}, 1/\sqrt{c})$, e $y \to \infty$ a entrambi gli estremi. Quindi la soluzione esiste su $\mathbb{R}$ esattamente quando $c \le 0$.
:::

::: solution exr:exu-abs-lipschitz
Per la disuguaglianza triangolare, $||y| - |z|| \le |y - z|$, una condizione di Lipschitz con $L = 1$. Per $c > 0$ la funzione $ce^t$ è positiva e risolve $y' = y = |y|$. Per $c < 0$ la funzione $ce^{-t}$ è negativa e risolve $y' = -y = |y|$. Per $c = 0$ la soluzione è $0$. Per il @thm:exu-maximal queste sono le uniche soluzioni e vivono su $\mathbb{R}$.
:::

::: solution exr:exu-flow-scalar
Per $x' = x$: $\varphi_t(\xi) = e^t\xi$, e $\varphi_t(\varphi_s(\xi)) = e^te^s\xi = \varphi_{t + s}(\xi)$. L'equilibrio è $0$ e le orbite sono $\{0\}$, $(0, \infty)$ e $(-\infty, 0)$.

Per $x' = -x + 1$: $\varphi_t(\xi) = 1 + (\xi - 1)e^{-t}$, e $\varphi_t(\varphi_s(\xi)) = 1 + (\xi - 1)e^{-s}e^{-t} = \varphi_{t + s}(\xi)$. L'equilibrio è $1$, e le orbite sono $\{1\}$, $(1, \infty)$ e $(-\infty, 1)$.
:::

::: solution exr:exu-tan-interval
$y = \tan(t - t_0 + \arctan y_0)$ su $(t_0 - \pi/2 - \arctan y_0, \, t_0 + \pi/2 - \arctan y_0)$, un intervallo di lunghezza $\pi$. Per il rettangolo centrato in $(t_0, 0)$ con $|y| \le r$, si ha $M = 1 + r^2$ e $h \le r/(1 + r^2) \le 1/2$, con uguaglianza per $r = 1$ e $a \ge 1/2$. Quindi il teorema fornisce un intervallo di lunghezza $1$, contro la lunghezza vera $\pi$.
:::

::: solution exr:exu-t2-y2
Sia $y$ una soluzione massimale su $(\omega_-, \omega_+)$ e sia $\omega_+ > 1$. Per $t \ge 1$ si ha $y' = t^2 + y^2 \ge 1 + y^2$, quindi $(\arctan y)' = y'/(1 + y^2) \ge 1$ su $[1, \omega_+)$. Allora $\arctan y(t) \ge \arctan y(1) + t - 1 > -\pi/2 + t - 1$ e poiché $\arctan y(t) < \pi/2$, segue $t < 1 + \pi$ per ogni $t \in [1, \omega_+)$. Quindi $\omega_+ \le 1 + \pi$. Per $t \le -1$ la stessa maggiorazione dà $\arctan y(t) \le \arctan y(-1) + t + 1 < \pi/2 + t + 1$, e da $\arctan y(t) > -\pi/2$ si ottiene $t > -1 - \pi$. Quindi $\omega_- \ge -1 - \pi$ e l'intervallo massimale è contenuto in $(-1 - \pi, 1 + \pi)$. In particolare nessuna soluzione vive su $\mathbb{R}$.
:::

::: solution exr:exu-sin-global
Il membro di destra è di classe $C^1$, quindi localmente lipschitziano, e $|\sin x + t| \le 1 + |t|$. Per la @prop:exu-linear-growth con $a(t) = 1 + |t|$ e $b = 0$, ogni soluzione massimale vive su $\mathbb{R}$. Se due soluzioni si incontrassero in un istante $\tau$, il @lem:exu-uniqueness le renderebbe uguali su $\mathbb{R}$, quindi avrebbero lo stesso valore in $0$. Lo stesso vale per $\sin(x^2) + t^3$, con $a(t) = 1 + |t|^3$.
:::

::: solution exr:exu-flow-matrix
Per il @thm:lsys-exp-solution, $t \mapsto e^{tA}\boldsymbol{\xi}$ è la soluzione con valore $\boldsymbol{\xi}$ in $0$, ed è definita su $\mathbb{R}$. Quindi $J(\boldsymbol{\xi}) = \mathbb{R}$ e $\varphi_t(\boldsymbol{\xi}) = e^{tA}\boldsymbol{\xi}$. Ora l'@eq:exu-group dice che $e^{tA}e^{sA}\boldsymbol{\xi} = e^{(t + s)A}\boldsymbol{\xi}$ per ogni $\boldsymbol{\xi}$, e dunque $e^{tA}e^{sA} = e^{(t + s)A}$.

La dimostrazione del @thm:exu-flow usa solo il fatto che $t \mapsto e^{tA}\boldsymbol{\xi}$ risolve $\mathbf{x}' = A\mathbf{x}$ con valore $\boldsymbol{\xi}$ in $0$, insieme all'unicità del @lem:exu-uniqueness. Perciò serve solo la derivata $\frac{d}{dt}e^{tA} = Ae^{tA}$, e nulla di più sull'esponenziale. La dimostrazione della @prop:lsys-exp-derivative nel Capitolo 2 usava l'@eq:lsys-group, quindi con quella dimostrazione il ragionamento sarebbe circolare. Derivando la serie termine a termine, come in A1 (@thm:linear-ode), si ottiene invece una seconda dimostrazione.
:::

::: solution exr:exu-log-lipschitz
1. Sia $d = |y - z|$. La funzione $f$ è dispari, quindi basta prendere $0 \le z < y \le e^{-2}$. Se $z = 0$, $|f(y) - f(z)| = d\log(1/d)$. Se $z > 0$, allora $f'(s) = \log(1/s) - 1$ appartiene a $(0, \log(1/s)]$ per $0 < s \le e^{-2}$, dunque
$$ |f(y) - f(z)| \le \int_z^y \log(1/s) \, ds \le \int_0^d \log(1/s) \, ds = d\log(1/d) + d , $$
perché $\log(1/s)$ decresce e l'intervallo $[z, y]$ ha lunghezza $d$. Poiché $d \le e^{-2}$, $\log(1/d) \ge 2$, e la maggiorazione è al massimo $2d\log(1/d)$. Se $y > 0 > z$, allora $|y|, |z| \le d \le 2e^{-2} < e^{-1}$. La funzione $u\log(1/u)$ cresce su $(0, e^{-1})$, quindi $|f(y) - f(z)| \le |f(y)| + |f(z)| \le 2d\log(1/d)$. In tutti i casi vale la maggiorazione $3d\log(1/d)$.
2. Sia $\omega(r) = 3r\log(1/r)$ per $0 < r \le e^{-1}$, $\omega(0) = 0$, e $\omega(r) = 3e^{-1}$ per $r > e^{-1}$. È continua e crescente, e $\int_0^1 dr/\omega(r) = \infty$ per il calcolo che segue la @def:exu-osgood-condition. Per la parte 1, $f$ soddisfa la condizione di Osgood con $\omega$ su $U = \mathbb{R} \times (-e^{-2}, e^{-2})$. Sia $y$ una soluzione con $y(t_1) = 0$. L'insieme dei tempi in cui $y = 0$ è chiuso. Intorno a ciascun suo punto $y$ resta in $(-e^{-2}, e^{-2})$, e il @thm:exu-osgood dà $y = 0$ lì, quindi l'insieme è anche aperto. Dunque è tutto l'intervallo.
3. Per $y > 0$, $u = \log y$ soddisfa $u' = y'/y = -\log y = -u$, quindi $u = e^{-t}\log y_0$ e $y = y_0^{e^{-t}}$. Questa è positiva e definita per ogni $t$, e tende a $y_0^0 = 1$ quando $t \to \infty$. Per l'unicità nel semipiano $y > 0$ è la soluzione massima.
:::

::: solution exr:exu-sqrt-nonunique
Per $y > 0$ le soluzioni sono $(t - b)^2/4$ per $t > b$, e per $y < 0$ sono $-(a - t)^2/4$ per $t < a$. Per $y(0) = 0$ le soluzioni sono, per ogni $a \le 0 \le b$,
$$ y(t) = -\tfrac14 (a - t)^2 \ (t < a) , \qquad 0 \ (a \le t \le b) , \qquad \tfrac14 (t - b)^2 \ (t > b) , $$
con i casi $a = -\infty$ oppure $b = \infty$, in cui un pezzo manca. I pezzi si incontrano con il valore $0$ e la derivata $0$.

Per $y(0) = -1$ la formula $-(a - t)^2/4 = -1$ in $t = 0$ dà $a = 2$. Sul semipiano $y < 0$ il membro di destra è localmente lipschitziano. Una soluzione $z$ con $z(0) = -1$ è crescente, quindi resta sotto $-1$ per $t < 0$. In avanti, sia $T$ l'estremo superiore dei tempi $t \le 2$ tali che $z < 0$ su $[0, t]$. Su $[0, T)$ si ha $z = -(2 - t)^2/4$ per unicità, e se $T < 2$ allora $z(T) = -(2 - T)^2/4 < 0$, il che contraddice la scelta di $T$. Quindi la soluzione su $(-\infty, 2)$ è unica. In $t = 2$ raggiunge $0$ e può restare a $0$ fino a un qualsiasi istante $b \ge 2$, poi seguire $(t - b)^2/4$. Ciò dà infinite soluzioni su $\mathbb{R}$.
:::

::: solution exr:exu-hard-spring
Il sistema è $x' = y$, $y' = -x - x^3$. Allora $\nabla H \cdot \mathbf{f} = (x + x^3)y + y(-x - x^3) = 0$. Poiché $H \ge \frac12 (x^2 + y^2)$, ogni insieme di livello è limitato, ed è chiuso perché è la controimmagine di un punto. Quindi ogni soluzione resta in un insieme compatto e per il @cor:exu-blowup-strip esiste per ogni $t$. La condizione di crescita non vale: $\lVert \mathbf{f}(x, 0) \rVert = |x + x^3|$ non è limitato da $a + b|x|$. Il primo integrale fa ciò che la @prop:exu-linear-growth non può fare.
:::

::: solution exr:exu-blowup-compute
Con $w = 1/y$, $w' = -y'/y^2 = -(y^2 - t)/y^2 = -1 + tw^2$. Un programma risolve per $y$ con passo fisso finché $|y|$ supera $1$, poi risolve per $w$ da $1/y$. Il tempo di esplosione è lo zero di $w$, che il programma trova mediante interpolazione lineare tra due passi in cui $w$ cambia segno. Con il passo $10^{-4}$ i risultati sono:

| $y(0)$ | tempo di esplosione |
|---|---|
| $1$ | $1.1073$ |
| $0.8$ | $1.6461$ |
| $0.75$ | $2.0917$ |
| $0.73$ | $3.0527$ |

Quando $y(0)$ diminuisce fino a $0.7290$, il tempo di esplosione cresce senza limite. La soluzione che parte da $0.7290$ è la curva in colore della @fig:foe-opening, che segue $y = \sqrt{t}$ per ogni tempo, e le soluzioni al di sotto di essa non esplodono. Il passo $10^{-4}$ e il passo $5 \cdot 10^{-5}$ danno le stesse quattro cifre.
:::

::: solution exr:exu-lean

```lean
open Set

theorem exu_unique (f g : ℝ → ℝ) (b : ℝ)
    (hf : ∀ t, HasDerivAt f (f t) t) (hg : ∀ t, HasDerivAt g (g t) t)
    (h0 : f 0 = g 0) : EqOn f g (Icc 0 b) :=
  ODE_solution_unique (v := fun _ y => y) (K := 1)
    (fun _ => LipschitzWith.id)
    (fun t _ => (hf t).continuousAt.continuousWithinAt)
    (fun t _ => (hf t).hasDerivWithinAt)
    (fun t _ => (hg t).continuousAt.continuousWithinAt)
    (fun t _ => (hg t).hasDerivWithinAt)
    h0

example (f : ℝ → ℝ) (b : ℝ) (hf : ∀ t, HasDerivAt f (f t) t) (h1 : f 0 = 1) :
    EqOn f Real.exp (Icc 0 b) :=
  exu_unique f Real.exp b hf (fun t => Real.hasDerivAt_exp t) (by simp [h1])
```
Il campo è $v(t, y) = y$, che è lipschitziano con costante $1$ per ogni $t$. Il teorema richiede la continuità su $[0, b]$ e una derivata destra in ogni punto di $[0, b)$, ed entrambe seguono dalla derivata su $\mathbb{R}$. Per $\exp$ la derivata è `Real.hasDerivAt_exp`, e `simp` dimostra $f(0) = \exp 0$ da $f(0) = 1$.
:::

::: solution exr:exu-comparison
1. Finché $y \ge 1$, si ha $y' \ge y^2 > 0$, quindi $y$ cresce e resta almeno $b \ge 1$ su $[t_0, \omega_+)$. Lì $(-1/y)' = y'/y^2 \ge 1$, dunque $0 < 1/y(t) \le 1/b - (t - t_0)$. Perciò $t - t_0 < 1/b$ per ogni $t \in [t_0, \omega_+)$ e $\omega_+ \le t_0 + 1/b$.
2. Qui $|(\arctan y)'| = |y'|/(1 + y^2) \le 1$, quindi $|\arctan y(t)| \le \arctan|b| + (t - t_0)$ per $t \ge t_0$. Se $\omega_+ < t_0 + \pi/2 - \arctan|b|$, allora $|\arctan y| \le \pi/2 - \varepsilon$ su $[t_0, \omega_+)$ per un opportuno $\varepsilon > 0$ e $y$ è limitata lì. Questo contraddice il @cor:exu-blowup-strip.
3. Qui $y^2 \le f \le 1 + y^2$ e $b = 1$, quindi $\pi/4 \le \omega_+ \le 1$. Una soluzione numerica dà $\omega_+ \approx 0.7937$.
:::

::: solution exr:exu-bounded-global
1. Se $\omega_+ < \infty$, il @cor:exu-blowup-strip dà $\lVert \mathbf{x}(t) \rVert \to \infty$ per $t \to \omega_+$, quindi $\mathbf{x}$ non è limitato su $[0, \omega_+)$.
2. $\mathbf{x}'(t) = \mathbf{f}(\mathbf{x}(t)) \to \mathbf{f}(\mathbf{p})$. Se una componente $c = f_i(\mathbf{p})$ non è $0$, allora $|x_i'(t)| \ge |c|/2$ con il segno di $c$ per $t \ge T$. Quindi $|x_i(t) - x_i(T)| \ge |c|(t - T)/2 \to \infty$ e $\mathbf{x}$ non converge.
3. $x' = -y$, $y' = x$ con soluzione $(\cos t, \sin t)$.
:::

::: solution exr:exu-periodic
La funzione $\mathbf{y}(t) = \mathbf{x}(t + T)$ è una soluzione massimale su $(\omega_- - T, \omega_+ - T)$, e $\mathbf{y}(t_1) = \mathbf{x}(t_2) = \mathbf{x}(t_1)$. Per il @thm:exu-maximal le due soluzioni massimali sono uguali, con lo stesso intervallo. Quindi $\omega_+ - T = \omega_+$, il che impone $\omega_+ = \infty$, e nello stesso modo $\omega_- = -\infty$. Quindi $\mathbf{x}$ vive su $\mathbb{R}$ e $\mathbf{x}(t + T) = \mathbf{x}(t)$. Ogni $t$ è della forma $s + kT$ con $s \in [t_1, t_2)$ e $k \in \mathbb{Z}$, quindi l'orbita è $\mathbf{x}([t_1, t_2])$, una curva chiusa poiché $\mathbf{x}(t_1) = \mathbf{x}(t_2)$.

I periodi $p$, con $\mathbf{x}(t + p) = \mathbf{x}(t)$ per ogni $t$, formano un sottogruppo $P$ di $\mathbb{R}$. È chiuso, poiché $\mathbf{x}$ è continua, e contiene $T$. Sia $p_0$ l'estremo inferiore dei suoi elementi positivi. Se $p_0 = 0$, $P$ contiene elementi positivi arbitrariamente piccoli, quindi è denso ed essendo chiuso coincide con $\mathbb{R}$. Allora $\mathbf{x}(t) = \mathbf{x}(0)$ per ogni $t$. Se $\mathbf{x}$ non è costante, allora $p_0 > 0$ e $p_0 \in P$ poiché $P$ è chiuso. Questo è il periodo minimo.
:::

::: solution exr:exu-sublevel
1. Sia $H(\boldsymbol{\xi}) \le c$ e sia $\mathbf{x}$ la soluzione con $\mathbf{x}(0) = \boldsymbol{\xi}$. Allora $\frac{d}{dt}H(\mathbf{x}(t)) = \nabla H \cdot \mathbf{f} \le 0$, quindi $H(\mathbf{x}(t)) \le c$ per $t \in [0, \omega_+)$. Quindi $\{ H \le c \}$ è positivamente invariante. È compatto, quindi $\mathbf{x}$ è limitato su $[0, \omega_+)$, e il @cor:exu-blowup-strip dà $\omega_+ = \infty$.
2. Sia $\lVert \boldsymbol{\xi} \rVert \le R$ e sia $\lVert \mathbf{x}(t_1) \rVert > R$ per un certo $t_1 > 0$. Sia $s$ l'ultimo istante in $[0, t_1]$ tale che $\lVert \mathbf{x}(s) \rVert \le R$. Allora $\lVert \mathbf{x}(s) \rVert = R$ e $\lVert \mathbf{x}(t) \rVert > R$ su $(s, t_1]$. Ma $r(t) = \lVert \mathbf{x}(t) \rVert^2$ ha $r'(s) = 2\mathbf{x}(s) \cdot \mathbf{f}(\mathbf{x}(s)) < 0$, quindi $r(t) < R^2$ per $t$ leggermente maggiore di $s$, una contraddizione.
3. $\mathbf{x} \cdot \mathbf{f} = x(-x + y^2) + y(-y - xy) = -x^2 - y^2 < 0$ per $(x, y) \ne \mathbf{0}$. Il punto 2 dà l'invarianza positiva di ogni palla. Il punto 1 con $H = x^2 + y^2$ dà l'esistenza globale per $t \ge 0$.
:::

::: solution exr:exu-osgood-paper
1. Per $a, b > 0$, la concavità e $\omega(0) = 0$ danno $\omega(a) \ge \frac{a}{a + b}\omega(a + b)$ e $\omega(b) \ge \frac{b}{a + b}\omega(a + b)$, quindi $\omega(a + b) \le \omega(a) + \omega(b)$. Per $a \ge b$ ciò dà $0 \le \omega(a) - \omega(b) \le \omega(a - b)$. Allora $|f(y) - f(z)| \le \omega(||y| - |z||) \le \omega(|y - z|)$, poiché $\omega$ cresce.
2. Sia $F(y) = \int_0^y dr/\omega(r)$ per $y \ge 0$. È finita, continua e strettamente crescente, con $F(0) = 0$ e $F' = 1/\omega$ su $(0, \infty)$. Sia $y$ la sua inversa su $[0, F(\infty))$, e $y = 0$ per $t < 0$. Allora $F(y(t)) = t$ dà $y' = \omega(y)$ per $t > 0$. Per $t = 0$ il teorema di Lagrange dà $y(t)/t = \omega(y(c))$ per un opportuno $c \in (0, t)$, che tende a $0 = \omega(0)$. Quindi $y$ risolve $y' = \omega(|y|)$, $y(0) = 0$, ed è positiva per $t > 0$.
3. $\int_0^1 r^{-\alpha} \, dr = \infty$ esattamente quando $\alpha \ge 1$. Per $\alpha > 1$ la condizione forza $\mathbf{f}$ a essere costante in $\mathbf{x}$, come in «Verifica se hai capito». Quindi tra le potenze solo $\alpha = 1$, la condizione di Lipschitz, è utile, e per $\alpha < 1$ la parte 2 dà due soluzioni.
:::

::: solution exr:exu-lindelof-paper
Sia $\varphi_0 = y_0$ e $\varphi_{k+1}(t) = y_0 + \int_{t_0}^t f(s, \varphi_k(s)) \, ds$ per $|t - t_0| \le h$. Se $\varphi_k$ resta nel rettangolo, allora $|\varphi_{k+1}(t) - y_0| \le M|t - t_0| \le Mh \le b$, quindi anche $\varphi_{k+1}$ vi resta. Per $k = 0$, $|\varphi_1(t) - \varphi_0(t)| \le M|t - t_0|$. Se la disuguaglianza vale per $k$, allora
$$ |\varphi_{k+2}(t) - \varphi_{k+1}(t)| \le L \left| \int_{t_0}^t \frac{M L^k |s - t_0|^{k+1}}{(k + 1)!} \, ds \right| = \frac{M L^{k+1} |t - t_0|^{k+2}}{(k + 2)!} . $$
La serie $\sum_k M L^k h^{k+1}/(k + 1)! = (M/L)(e^{Lh} - 1)$ converge. Per il criterio M le iterate convergono uniformemente su $[t_0 - h, t_0 + h]$ a una funzione continua $\varphi$. Poiché $|f(s, \varphi_k(s)) - f(s, \varphi(s))| \le L|\varphi_k(s) - \varphi(s)|$, anche gli integrali convergono e $\varphi$ risolve l'equazione integrale sull'intero intervallo.

In N3 la norma pesata $\lVert \cdot \rVert_K$ con $K > L$ rende l'applicazione di Picard una contrazione con costante $L/K$ sull'intero intervallo. Il fattoriale svolge lo stesso lavoro in un altro modo: l'iterata $k$-esima dell'applicazione ha costante di Lipschitz $(Lh)^k/k!$, che è minore di $1$ per $k$ abbastanza grande.
:::
