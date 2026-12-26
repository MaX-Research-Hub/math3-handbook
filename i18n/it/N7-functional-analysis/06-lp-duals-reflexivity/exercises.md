---
title: Esercizi
source: content/N7-functional-analysis/06-lp-duals-reflexivity/exercises.md
source_hash: "6a618779"
translator: agent
reviewed_by: ""
---

::: exercise exr:refl-norming-x {level=1}
In $L^3[0, 1]$ sia $f(t) = t$. Trova $\lVert f \rVert_3$ e la funzione normante $u_f$ della @def:refl-norming. Verifica che $\lVert u_f \rVert_{3/2} = 1$ e che $\int_0^1 f u_f = \lVert f \rVert_3$. Poi considera $u_f$ come un vettore di $L^{3/2}$ e trova la sua funzione normante in $L^3$.
:::

::: exercise exr:refl-c-attain {level=1}
Sia $\psi(x) = \sum_{k \ge 1} 2^{-k} x_k$.

1. Dimostra che $\psi$ ha norma $1$ su $\ell^\infty$ e sullo spazio $c$ delle successioni convergenti, e che raggiunge la sua norma su entrambi.
2. Sia $x_0 = e_1$. Trova la distanza da $x_0$ a $\ker \psi$ in $c$ e in $c_0$. In ogni spazio, trova tutti i punti di $\ker \psi$ a questa distanza.
3. Lo spazio $c$ non è riflessivo. Spiega perché la parte 1 non contraddice il teorema di James della Sezione 6.7.
4. Sia $\chi(x) = \psi(x) - \lim_k x_k$ su $c$. Dimostra che $\lVert \chi \rVert = 2$, e che $\chi$ non raggiunge la sua norma.
:::

::: exercise exr:refl-finite-dim {level=1}
Sia $X$ uno spazio normato di dimensione finita $n$. Dimostra che $X^*$ e $X^{**}$ hanno dimensione $n$, e che l'immersione canonica $J$ è suriettiva. Dunque $X$ è riflessivo.
:::

::: exercise exr:refl-l1-not-attained {level=1}
Sia $\varphi(f) = \int_0^1 t f(t) \, dt$.

1. Su $L^1[0, 1]$, dimostra che $\lVert \varphi \rVert = 1$, e che nessuna $f$ con $\lVert f \rVert_1 \le 1$ ha $\varphi(f) = 1$.
2. Su $L^p[0, 1]$ con $1 < p < \infty$, trova $\lVert \varphi \rVert$ e la $f$ nella palla unitaria con $\varphi(f) = \lVert \varphi \rVert$.
:::

::: exercise exr:refl-functional-norms {level=1}
Sia $w(t) = \cos(\pi t)$ e $\varphi(f) = \int_0^1 f w$. Trova la norma di $\varphi$ su $L^1[0, 1]$, su $L^2[0, 1]$, su $L^\infty[0, 1]$ e su $C[0, 1]$. Su quali dei quattro spazi $\varphi$ raggiunge la sua norma?
:::

::: exercise exr:refl-half-line {level=1}
Su $(0, \infty)$ con la misura di Lebesgue, sia $\varphi(f) = \int_0^\infty e^{-t} f(t) \, dt$.

1. Per $1 < p < \infty$, trova $\lVert \varphi \rVert$ su $L^p(0, \infty)$ e la $f$ con $\lVert f \rVert_p = 1$ in cui è raggiunta.
2. Trova $\lVert \varphi \rVert$ su $L^1(0, \infty)$ e su $L^\infty(0, \infty)$. È raggiunta?
:::

::: exercise exr:refl-bidual-c {level=2}
Sia $c$ lo spazio delle successioni convergenti con $\lVert \cdot \rVert_\infty$. Per l'@exr:bop-dual-c, ogni $f \in c^*$ è della forma $f_a(x) = a_0 \lim x + \sum_{k \ge 1} a_k x_k$ per un unico $a = (a_0, a_1, \ldots) \in \ell^1(\mathbb{N}_0)$, e $\lVert f_a \rVert = \lVert a \rVert_1$.

1. Dimostra che $c^{**}$ è isometrico a $\ell^\infty(\mathbb{N}_0)$, dove $b$ agisce tramite $f_a \mapsto \sum_{k \ge 0} a_k b_k$.
2. Trova la successione $b$ che corrisponde a $J x$ per $x \in c$.
3. Dimostra che $J(c)$ è l'insieme dei $b$ con $b_k \to b_0$. Trova un $b$ fuori da $J(c)$, e il funzionale su $c^*$ che questo $b$ determina.
4. Sia $T x = (\lim x, x_1 - \lim x, x_2 - \lim x, \ldots)$ l'isomorfismo di $c$ su $c_0$ della @prop:bsp-c-c0. Per la parte 1 e la @prop:refl-c0-bidual, $T^{**}$ manda $\ell^\infty(\mathbb{N}_0)$ in $\ell^\infty$. Trova $T^{**} b$, e dimostra che $T^{**}$ manda $J(c)$ su $J(c_0) = c_0$. Deduci di nuovo che $c$ non è riflessivo.
5. Sia $b = (0, 1, 1, \ldots)$. Dimostra che la distanza da $b$ a $J(c)$ è $\frac12$. Trova la distanza da $T^{**} b$ a $c_0$ in $\ell^\infty$, e confrontala con la distanza da $\mathbf{1}$ a $c_0$. Deduci che $\lVert T^{**} \rVert \ge 2$.
:::

::: exercise exr:refl-l1-dual {level=2}
Dimostra il @thm:refl-l1-dual per la misura di Lebesgue su $[0, 1]$. Sia $\varphi \in L^1[0, 1]^*$.

1. Dimostra che $\nu(A) = \varphi(\mathbf{1}_A)$ è una misura con segno con $\nu \ll m$, e trova una $g$ integrabile con $\varphi(\mathbf{1}_A) = \int_A g$.
2. Dimostra che $|g| \le \lVert \varphi \rVert$ quasi ovunque.
3. Dimostra che $\varphi = \varphi_g$ e $\lVert g \rVert_\infty = \lVert \varphi \rVert$.
4. Sia $\mu$ la misura di conteggio sugli insiemi di Borel di $[0, 1]$, che non è σ-finita, e sia $N \subseteq [0, 1]$ un insieme che non è di Borel. Dimostra che $\varphi(f) = \sum_{t \in N} f(t)$ è un funzionale limitato su $L^1(\mu)$, e che non è $\varphi_g$ per nessuna $g \in L^\infty(\mu)$.
:::

::: exercise exr:refl-subspace {level=2}
Dimostra il @thm:refl-subspace. Sia $\Phi \in M^{**}$.

1. Dimostra che $\tilde\Phi(f) = \Phi(f|_M)$ definisce un $\tilde\Phi \in X^{**}$, dunque $\tilde\Phi = J x$ per qualche $x \in X$.
2. Dimostra che $x \in M$. Se $x \notin M$, usa la @prop:hahn-distance.
3. Dimostra che $\Phi = J_M x$, dove $J_M$ è l'immersione canonica di $M$. Ogni $h \in M^*$ si estende a $X$ per il @thm:hahn-norming.
:::

::: exercise exr:refl-ell1-explicit {level=2}
Per il @thm:bop-dual-ell1, $(\ell^1)^{**}$ è $(\ell^\infty)^*$, e $J x$ è $\varphi_x(b) = \sum_k x_k b_k$. Per l'@exr:hahn-ellinfty-annihilator, ogni $\Phi \in (\ell^\infty)^*$ è della forma $\Phi = \varphi_x + \Psi$ in modo unico, con $x_k = \Phi(e_k)$, $x \in \ell^1$, e $\Psi = 0$ su $c_0$.

1. Dimostra che $\lVert \Phi \rVert = \lVert x \rVert_1 + \lVert \Psi \rVert$.
2. Dimostra che la distanza da $\Phi$ a $J(\ell^1)$ è $\lVert \Psi \rVert$, e che $J x$ è l'unico punto più vicino.
3. Sia $\Phi$ un limite di Banach. Trova $x$, $\lVert \Phi - J x \rVert$ e la distanza da $\Phi$ a $J(\ell^1)$. Deduci che $\ell^1$ non è riflessivo.
4. Per la misura di conteggio su $\mathbb{N}$, il @thm:refl-ba esprime $\Phi$ tramite la funzione d'insieme $\lambda(A) = \Phi(\mathbf{1}_A)$. Dimostra che $\lambda$ è numerabilmente additiva esattamente quando $\Psi = 0$.
:::

::: exercise exr:refl-compute {level=2 compute=true}
Usa il pacchetto dell'@alg:refl-modulus.

1. Calcola $\delta_X(\varepsilon)$ per $\ell^p$ nel piano con $p = 3$ e $p = 4$, per $\varepsilon = \frac12$, $1$ e $\frac32$. Confronta con il numero $1 - (1 - (\varepsilon/2)^p)^{1/p}$ della dimostrazione della @prop:bsp-clarkson.
2. Fai lo stesso per $p = \frac32$, e confronta con la stima data dalla seconda disuguaglianza di Clarkson, che è la stessa formula con $q = 3$ al posto di $p$.
3. Calcola $\delta_X(1)$ per $p = 1.1$, $1.01$ e $1.001$, e spiega la tendenza con lo spazio $\ell^1$ del @chk:refl-milman-pettis.
:::

::: exercise exr:refl-lean {level=2 lean=true}
In Lean con Mathlib, sia `E` uno spazio normato reale. L'immersione canonica nel biduale è `NormedSpace.inclusionInDoubleDual ℝ E`. Dimostra che conserva la norma di ogni `x : E`, come nella @prop:hahn-bidual-isometry, e che è iniettiva.
:::

::: exercise exr:refl-hexagon {level=2}
Nel piano sia $\lVert \cdot \rVert_H$ la norma la cui palla unitaria è l'esagono regolare con vertici $(\pm 1, 0)$ e $(\pm \frac12, \pm \frac{\sqrt3}{2})$.

1. Dimostra che ogni lato dell'esagono ha lunghezza $1$ nella norma $\lVert \cdot \rVert_H$.
2. Dimostra che $\delta_X(\varepsilon) = 0$ per $0 < \varepsilon \le 1$ e $\delta_X(\varepsilon) > 0$ per $1 < \varepsilon \le 2$.
3. Sia $x = (1, 0)$ e $y = (-\frac12, -\frac{\sqrt3}{2})$. Dimostra che $\lVert x - y \rVert_H = 2$, e trova $\lVert \frac12 (x + y) \rVert_H$. Perché $\delta_X(2) = 1$ per $\ell^p$ con $1 < p < \infty$, ma non qui?
4. Lo spazio è riflessivo? È uniformemente convesso?
:::

::: exercise exr:refl-product {level=2}
Siano $X$ e $Y$ spazi normati, e dai a $X \times Y$ la norma $\lVert x \rVert + \lVert y \rVert$.

1. Dimostra che $(f, g) \mapsto \big( (x, y) \mapsto f(x) + g(y) \big)$ è un isomorfismo isometrico di $X^* \times Y^*$, con la norma $\max(\lVert f \rVert, \lVert g \rVert)$, su $(X \times Y)^*$.
2. Siano $X$ e $Y$ riflessivi. Dimostra che $X \times Y$ è riflessivo.
3. Dimostra che $L^2[0, 1] \times \ell^3$ è riflessivo, e che $\ell^2 \times c_0$ non lo è.
:::

::: exercise exr:refl-kernel-l1 {level=2}
In $L^1[0, 1]$ sia $\varphi(f) = \int_0^1 t f(t) \, dt$, come nell'@exr:refl-l1-not-attained, e sia $x_0 = 1$. Trova la distanza da $x_0$ a $\ker \varphi$. Dimostra che nessuna $f \in \ker \varphi$ la raggiunge, e trova $f_n \in \ker \varphi$ con $\lVert x_0 - f_n \rVert_1$ tendente alla distanza.
:::

::: exercise exr:refl-lp-dual-convex {level=3}
Questo esercizio dimostra il @thm:refl-lp-dual per $1 < p < \infty$ e per ogni misura, con la convessità uniforme e senza il teorema di Radon-Nikodym. Sia $\varphi \in (L^p)^*$ con $\lVert \varphi \rVert = 1$.

1. Siano $\lVert f_n \rVert_p \le 1$ con $\varphi(f_n) \to 1$. Dimostra che $(f_n)$ è una successione di Cauchy, per la @prop:bsp-clarkson. Il suo limite $f$ ha $\lVert f \rVert_p = 1$ e $\varphi(f) = 1$.
2. Sia $h \in L^p$. Dimostra che $t \mapsto \lVert f + t h \rVert_p^p$ è derivabile in $t = 0$, con derivata $p \int |f|^{p - 1} \operatorname{sgn} f \, h \, d\mu$. Usa la convergenza dominata.
3. Usa $1 + t \varphi(h) = \varphi(f + t h) \le \lVert f + t h \rVert_p$ per dimostrare che $\varphi = \varphi_{u_f}$.
:::

::: exercise exr:refl-helly {level=3}
Dimostra il @lem:refl-helly.

1. Dimostra che la condizione 1 implica la condizione 2.
2. Supponi la condizione 2 e che $f_1, \dots, f_n$ siano linearmente indipendenti. Sia $T x = (f_1(x), \dots, f_n(x))$, e sia $U$ l'immagine tramite $T$ della palla aperta di raggio $M + \eta$. Dimostra che $U$ è convesso e aperto in $\mathbb{R}^n$. Se $c = (c_1, \dots, c_n) \notin U$, separa $c$ da $U$ con un funzionale lineare su $\mathbb{R}^n$, e arriva a una contraddizione.
3. Togli l'ipotesi di indipendenza lineare.
:::

::: exercise exr:refl-milman-pettis-seq {level=3}
Questo esercizio dimostra di nuovo il @thm:refl-milman-pettis, con una successione di vettori al posto di un vettore per ogni $\varepsilon$. Sia $X$ uno spazio di Banach uniformemente convesso, sia $\Phi \in X^{**}$ con $\lVert \Phi \rVert = 1$, e scegli $f_n \in X^*$ con $\lVert f_n \rVert = 1$ e $\Phi(f_n) \to 1$.

1. Per il @lem:refl-helly, scegli $x_n$ con $\lVert x_n \rVert \le 1 + \frac1n$ e $f_k(x_n) = \Phi(f_k)$ per $k \le n$. Dimostra che $(x_n)$ è una successione di Cauchy. Considera $f_n \big( \frac12 (x_n + x_m) \big)$ per $m \ge n$.
2. Sia $x$ il limite, e sia $f \in X^*$. Scegli $y_n$ con $\lVert y_n \rVert \le 1 + \frac1n$, $f(y_n) = \Phi(f)$ e $f_k(y_n) = \Phi(f_k)$ per $k \le n$. Dimostra che $\lVert x_n - y_n \rVert \to 0$, e deduci che $\Phi = J x$.
:::

::: exercise exr:refl-strict-not-enough {level=3}
Su $c_0$ sia
$$ |||x||| = \lVert x \rVert_\infty + \Big( \sum_{k \ge 1} 2^{-k} x_k^2 \Big)^{1/2} . $$

1. Dimostra che $|||\cdot|||$ è una norma con $\lVert x \rVert_\infty \le |||x||| \le 2 \lVert x \rVert_\infty$.
2. Dimostra che $(c_0, |||\cdot|||)$ è strettamente convesso. Usa il caso di uguaglianza nella disuguaglianza triangolare per il secondo termine.
3. Dimostra che $(c_0, |||\cdot|||)$ non è uniformemente convesso.
:::

::: exercise exr:refl-linfty-dual-hb {level=3}
Questo esercizio mostra con il teorema di Hahn-Banach, e senza un limite di Banach, che l'immagine di $L^1[0, 1]$ in $L^\infty[0, 1]^*$ è un sottospazio proprio. Poi misura quanto il funzionale $\Lambda$ della Sezione 6.3 si discosta da questa immagine. Considera $C[0, 1]$ come un sottospazio chiuso di $L^\infty[0, 1]$.

1. Dimostra che la distanza da $\mathbf{1}_{[0, 1/2]}$ a $C[0, 1]$ in $L^\infty$ è $\frac12$.
2. Deduci un $\Theta \in L^\infty[0, 1]^*$ che si annulla su $C[0, 1]$ e ha $\Theta(\mathbf{1}_{[0, 1/2]}) = \frac12$.
3. Dimostra che $\Theta \ne \varphi_h$ per ogni $h \in L^1[0, 1]$.
4. Dimostra che $\lVert \Lambda - \varphi_h \rVert = 1 + \lVert h \rVert_1$ per ogni $h \in L^1[0, 1]$. Trova la distanza da $\Lambda$ all'immagine di $L^1[0, 1]$.
:::

::: exercise exr:refl-small-p {level=3}
Sia $0 < p < 1$, e sia $L^p[0, 1]$ lo spazio delle classi di funzioni misurabili $f$ con $d(f) = \int_0^1 |f|^p < \infty$. È uno spazio vettoriale, e $d(f - g)$ è una metrica su questo spazio. Sia $\varphi \colon L^p[0, 1] \to \mathbb{R}$ lineare e continua rispetto a questa metrica.

1. Dimostra che esiste $r > 0$ tale che $d(f) < r$ implica $|\varphi(f)| < 1$.
2. Sia $\varphi(f) = 1$. Spezza $[0, 1]$ in un punto $s$ con $\int_0^s |f|^p = \frac12 d(f)$, e dimostra che per una delle due $f_1 \in \{ 2 f \mathbf{1}_{[0, s]}, 2 f \mathbf{1}_{(s, 1]} \}$ vale $\varphi(f_1) \ge 1$ e $d(f_1) = 2^{p - 1} d(f)$.
3. Deduci che $\varphi = 0$. Dunque il duale di $L^p[0, 1]$ è $\{ 0 \}$, e nessuna norma su $L^p[0, 1]$ dà questa metrica.
:::

::: exercise exr:refl-riesz1910 {level=4 source=riesz1910}
Riesz trovò il duale di $L^p[a, b]$ nel 1910 con le differenze di una funzione integrale, senza misure [@riesz1910]. Questo esercizio segue la sua strada su $[0, 1]$. Sia $1 < p < \infty$, sia $q$ l'esponente coniugato di $p$, sia $\varphi \in L^p[0, 1]^*$, e sia $F(x) = \varphi(\mathbf{1}_{[0, x]})$.

1. Sia $0 = x_0 < x_1 < \dots < x_m = 1$, e siano $\Delta F_i = F(x_i) - F(x_{i - 1})$ e $\Delta x_i = x_i - x_{i - 1}$. Dimostra che
$$ \sum_{i=1}^m \frac{|\Delta F_i|^q}{(\Delta x_i)^{q - 1}} \le \lVert \varphi \rVert^q . $$
Applica $\varphi$ a una funzione a gradini.
2. Dimostra che $F$ è assolutamente continua, con la disuguaglianza di Hölder per le somme.
3. Sia $g = F'$, come nel @thm:ldiff-ftc. Dimostra che $\lVert g \rVert_q \le \lVert \varphi \rVert$. Usa le partizioni diadiche, il lemma di Fatou, e i punti di Lebesgue di $g$.
4. Dimostra che $\varphi = \varphi_g$.
:::

::: exercise exr:refl-james1951 {level=4 source=james1951}
Sia $Z$ lo spazio di James della Sezione 6.4, con la norma data lì.

1. Dimostra che $\lVert \cdot \rVert$ è una norma, e che $\lVert x \rVert_\infty \le \lVert x \rVert \le 2 \lVert x \rVert_2$. Dunque $\ell^2 \subseteq Z \subseteq c_0$.
2. Sia $s_n = e_1 + \dots + e_n$. Dimostra che $\lVert s_n \rVert = 1$, e che $\lVert s_m - s_n \rVert = \sqrt2$ per $m > n$.
3. James dimostrò che $\lim_n f(s_n)$ esiste per ogni $f \in Z^*$. Supponilo, e sia $\Phi(f) = \lim_n f(s_n)$. Dimostra che $\Phi \in Z^{**}$ e $\Phi \notin J(Z)$.
4. Dimostra che nessuna sottosuccessione di $(s_n)$ converge in norma.
:::
