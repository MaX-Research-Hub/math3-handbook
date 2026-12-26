---
title: Soluzioni
source: content/N7-functional-analysis/12-schwartz-distributions/solutions.md
source_hash: "46866ac7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lcvx-examples
1. $g(x) = 2 f(x - 1)$ con $f(x) = \frac12 |x|$. La sostituzione $x = y + 1$ e l'@eq:lcvx-corner per $\varphi(\cdot + 1)$ danno $\int g \, \varphi'' \, dx = 2 \int f(y) \, \varphi''(y + 1) \, dy = 2 \varphi(1)$.
2. No. È una seminorma, ma è $0$ per ogni funzione costante e per ogni funzione di classe $C^1$ che si annulla su $[-1, 1]$.
3. $g' = 2 x$ e $g'' = 2$. Quindi $q_0(g) = 1$, $q_1(g) = \max(1, 2) = 2$ e $q_2(g) = \max(1, 2, 2) = 2$.
:::

::: answer chk:lcvx-seminorms
1. Sì: $|(x_1 + y_1) - (x_2 + y_2)| \le |x_1 - x_2| + |y_1 - y_2|$, e $p(c x) = |c| \, p(x)$. Non è una norma, poiché $p(1, 1) = 0$. L'insieme $p < 1$ è la striscia aperta tra le rette $x_2 = x_1 - 1$ e $x_2 = x_1 + 1$, attorno alla diagonale. È convesso ma non limitato.
2. $T$ è lineare, e $p_k(T g) = \sup_{|x| \le k} |g(2 x)| = \sup_{|y| \le 2 k} |g(y)| = p_{2 k}(g)$. Quindi l'@eq:lcvx-bound vale con $C = 1$ e la seminorma $p_{2 k}$, e $T$ è continuo per la @prop:lcvx-continuity.
3. Sì. $\big| \int_0^5 g \, dx \big| \le 5 \sup_{0 \le x \le 5} |g(x)| \le 5 \, p_5(g)$, quindi $C = 5$ con la seminorma $p_5$.
:::

::: answer chk:lcvx-frechet
1. Per $x = (1, 1, \ldots)$, $d(0, x) = \sum_{k \ge 1} 2^{-k} = 1$. Per $x = (0, 5, 0, \ldots)$ conta solo $k = 2$ e $d(0, x) = 2^{-2} \min(1, 5) = \frac14$.
2. No. La seminorma $p_1$ è continua, quindi una sottosuccessione convergente avrebbe prime coordinate convergenti, ma queste tendono a $j \to \infty$. Tuttavia $d(0, x_j) = \frac12$ per ogni $j$, quindi la successione è limitata rispetto alla metrica. Ognuna di queste metriche $d$ è al più $1$, quindi essere limitata rispetto a $d$ dice poco.
3. Sì. $p_k(g_j) = \sup_{|x| \le k} |x|/j = k/j \to 0$ per ogni $k$, quindi $g_j \to 0$, anche se la convergenza non è uniforme su $\mathbb{R}$.
:::

::: answer chk:lcvx-test-functions
1. $P_1(s) = s^2 (1 - 0) = s^2$, quindi $h'(t) = t^{-2} e^{-1/t}$. Allora $P_2(s) = s^2 (s^2 - 2 s) = s^4 - 2 s^3$.
2. Nessuna delle due converge. Tutte le $\varphi_j$ hanno supporto in $[-1, 1]$ e tendono a $0$ uniformemente, quindi l'unico limite possibile è $0$, e allora ogni derivata deve tendere a $0$ uniformemente. Nella prima successione, $\varphi_j' = \psi' \sin(j x)/j + \psi \cos(j x)$, e $\varphi_j'(0) = \psi(0) = 1/e$ per ogni $j$. Nella seconda, la regola di Leibniz dà $\varphi_j^{(5)}(0) = \sum_i \binom{5}{i} \psi^{(5 - i)}(0) \, j^{i - 5} \sin^{(i)}(0)$. Il termine $i = 5$ è $\psi(0) = 1/e$, e i termini $i = 1$ e $i = 3$ tendono a $0$. Quindi le derivate di ordine $5$ non tendono a $0$.
3. $\varphi(x) = \psi(2 x - 1) + \psi(2 x - 5)$. Il primo termine è positivo esattamente quando $|2 x - 1| < 1$, cioè $0 < x < 1$, e il secondo esattamente quando $2 < x < 3$.
:::

::: answer chk:lcvx-distributions
1. La prima non è lineare: $2 \varphi$ dà $4 \varphi'(0)^2$. La seconda è $\varphi(1) - \varphi(0) = \langle \delta_1 - \delta_0, \varphi \rangle$. È lineare con $|\cdot| \le 2 \, p_0(\varphi)$, quindi è una distribuzione.
2. $[0, 1] \cup \{3\}$. La distribuzione si annulla sull'insieme aperto $\mathbb{R} \setminus ([0, 1] \cup \{3\})$. Vicino a un punto di $[0, 1]$ o vicino a $3$, una funzione test $\varphi \ge 0$ con $\varphi > 0$ in quel punto e con supporto piccolo assume un valore positivo.
3. $0$. Per $\varphi$ pari la funzione $\varphi(x)/x$ è dispari, quindi ogni integrale su $|x| \ge \varepsilon$ nell'@eq:lcvx-pv è $0$.
:::

::: answer chk:lcvx-derivatives
1. $\langle \delta'', \varphi \rangle = \varphi''(0)$. Quindi $\langle x \delta'', \varphi \rangle = (x \varphi)''(0) = \big( 2 \varphi'(x) + x \varphi''(x) \big) \big|_{x = 0} = 2 \varphi'(0) = - 2 \langle \delta', \varphi \rangle$. Dunque $x \delta'' = - 2 \delta'$.
2. $|x| = 2 \cdot \frac12 |x|$, quindi $|x|'' = 2 \delta$ per la @prop:lcvx-heaviside.
3. Tutte e due convergono a $0$. $\langle \cos(n x), \varphi \rangle = - \frac1n \int \sin(n x) \, \varphi'(x) \, dx$, il cui modulo è al più $\lVert \varphi' \rVert_1 / n$. Inoltre $n \cos(n x) = (\sin(n x))'$ e $\langle n \cos(n x), \varphi \rangle = - \int \sin(n x) \, \varphi'(x) \, dx \to 0$ per la @prop:lcvx-limits applicata a $\varphi'$.
:::

::: answer chk:lcvx-fundamental
1. $\frac12 \operatorname{sign} x = H - \frac12$ quasi ovunque, quindi la sua derivata è $H' = \delta$ per la @prop:lcvx-heaviside. Poi $(c H + d)' = c \, \delta$. Dunque $c H + d$ è una soluzione fondamentale esattamente quando $c = 1$, per ogni $d$.
2. Con $r^2 = x^2 + y^2$, si ha $\partial_x \log r = x/r^2$ e $\partial_x^2 \log r = (r^2 - 2 x^2)/r^4 = (y^2 - x^2)/r^4$. Allo stesso modo $\partial_y^2 \log r = (x^2 - y^2)/r^4$. La somma è $0$.
3. $(H * f)(x) = \langle H, f(x - \cdot) \rangle = \int_0^\infty f(x - y) \, dy = \int_{-\infty}^x f(t) \, dt$. La sua derivata è $f(x)$ per il teorema fondamentale del calcolo, come prevede la @prop:lcvx-solve con $H' = \delta$.
:::

::: answer chk:lcvx-link-n5
1. $|e^z| = e^{\operatorname{Re} z}$, quindi $p_n(e^z) = e^n$ in $z = n$. Inoltre $p_n(z^k) = n^k$.
2. Non in $H(\mathbb{C})$: $p_2(z^k) = 2^k$ non è limitato. In $H(D)$ è limitato: ogni $K_n$ è un sottoinsieme compatto di $D$, quindi $K_n \subseteq \{ |z| \le r_n \}$ per qualche $r_n < 1$, e $p_n(z^k) \le r_n^k \le 1$.
3. Sì, $z^k \to 0$ in $H(D)$, poiché $p_n(z^k) \le r_n^k \to 0$ per ogni $n$.
:::

## Esercizi

::: solution exr:lcvx-seminorm-examples
1. Una seminorma: è la somma dei moduli di due funzionali lineari. Non è una norma: $f(x) = x^2$ dà $0$.
2. Una seminorma, non una norma: è $0$ per le funzioni costanti.
3. Non è una seminorma: $|2 f(0)|^2 = 4 |f(0)|^2$, quindi $p(2 f) \ne 2 p(f)$ quando $f(0) \ne 0$.
4. Una seminorma, poiché è il modulo di un funzionale lineare. Non è una norma: $f(x) = x - \frac12$ dà $0$.

Quindi tre sono seminorme, e nessuna di queste è una norma.
:::

::: solution exr:lcvx-jump
La funzione $\{ g' \}$ è limitata su ogni intervallo limitato, quindi è localmente integrabile. Sia $\varphi$ una funzione test. Su ogni intervallo $[a_i, a_{i+1}]$, l'integrazione per parti con il prolungamento di classe $C^1$ di $g$ dà
$$ - \int_{a_i}^{a_{i+1}} g \, \varphi' \, dx = g(a_i +) \, \varphi(a_i) - g(a_{i+1} -) \, \varphi(a_{i+1}) + \int_{a_i}^{a_{i+1}} \{ g' \} \, \varphi \, dx , $$
dove i termini di bordo in $\pm \infty$ sono $0$ poiché $\varphi$ ha supporto compatto. La somma su $i = 0, \dots, k$ è
$$ \langle g', \varphi \rangle = - \int g \, \varphi' \, dx = \int \{ g' \} \, \varphi \, dx + \sum_{i = 1}^k \big( g(a_i +) - g(a_i -) \big) \, \varphi(a_i) . $$
Per $g(x) = (x + 1) \mathbf{1}_{[0, 1]}(x)$, i punti sono $0$ e $1$, con salti $1 - 0 = 1$ e $0 - 2 = -2$, e $\{ g' \} = \mathbf{1}_{(0, 1)}$. Quindi $g' = \mathbf{1}_{(0, 1)} + \delta_0 - 2 \delta_1$.
:::

::: solution exr:lcvx-max
$\max(x, 0)$ è continua, con derivata $H$ per $x \ne 0$. Per l'@exr:lcvx-jump senza salto, la sua derivata è $H$. Allora la derivata seconda è $H' = \delta$ per la @prop:lcvx-heaviside, e la terza è $\delta'$.
:::

::: solution exr:lcvx-delta-support
1. $\operatorname{supp} \delta_a = \{a\}$. Se $\operatorname{supp} \varphi$ non contiene $a$, allora $\langle \delta_a, \varphi \rangle = 0$. In ogni intorno di $a$ la funzione a campana centrata in $a$ con raggio piccolo dà $\varphi(a) > 0$. Poi $\operatorname{supp} \delta' = \{0\}$. Si annulla fuori da $0$ per lo stesso motivo, e $\varphi(x) = x \chi(x)$, con una funzione di taglio $\chi = 1$ vicino a $0$ e supporto piccolo, dà $\langle \delta', \varphi \rangle = - \varphi'(0) = -1$. Infine, $\operatorname{supp} H = [0, \infty)$. $H$ si annulla su $(-\infty, 0)$ e, per ogni insieme aperto che interseca $(0, \infty)$, una funzione test $\varphi \ge 0$, non identicamente nulla, con supporto in questo insieme e in $(0, \infty)$ dà $\int H \varphi > 0$.
2. $\langle x \delta', \varphi \rangle = \langle \delta', x \varphi \rangle = - (x \varphi)'(0) = - \varphi(0)$, quindi $x \delta' = - \delta$. La funzione $a(x) = x$ si annulla su $\operatorname{supp} \delta' = \{0\}$, ma $a \delta' \ne 0$.
:::

::: solution exr:lcvx-pv-derivative
Per l'@eq:lcvx-derivative e l'@eq:lcvx-pv, $\langle (\operatorname{pv} \frac1x)', \varphi \rangle = - \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \varphi'(x)/x \, dx$. L'integrazione per parti su $[\varepsilon, \infty)$ e su $(-\infty, -\varepsilon]$ dà
$$ \int_{|x| \ge \varepsilon} \frac{\varphi'(x)}{x} \, dx = \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x^2} \, dx - \frac{\varphi(\varepsilon) + \varphi(-\varepsilon)}{\varepsilon} . $$
Per la formula di Taylor, $|\varphi(\varepsilon) + \varphi(-\varepsilon) - 2 \varphi(0)| \le \varepsilon^2 \sup |\varphi''|$. Quindi nel limite $\varphi(\varepsilon) + \varphi(-\varepsilon)$ si può sostituire con $2 \varphi(0)$, e questo dà la prima formula.

Per la seconda, $\int_{|x| \ge \varepsilon} \varphi/x^2 \, dx = \int_\varepsilon^\infty (\varphi(x) + \varphi(-x))/x^2 \, dx$ e $2 \varphi(0)/\varepsilon = \int_\varepsilon^\infty 2 \varphi(0)/x^2 \, dx$. Quindi l'espressione nel limite diventa $\int_\varepsilon^\infty (\varphi(x) + \varphi(-x) - 2 \varphi(0))/x^2 \, dx$. L'integranda è limitata da $\sup |\varphi''|$ vicino a $0$ e da $4 \sup |\varphi| / x^2$ per $x$ grande. Quindi è integrabile su $(0, \infty)$ e il limite è l'integrale su $(0, \infty)$.
:::

::: solution exr:lcvx-x-pv
$\langle x \operatorname{pv} \frac1x, \varphi \rangle = \langle \operatorname{pv} \frac1x, x \varphi \rangle = \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \varphi(x) \, dx = \int \varphi \, dx$. Quindi $x \operatorname{pv} \frac1x$ è la funzione costante $1$. Inoltre $\langle x \delta, \varphi \rangle = (x \varphi)(0) = 0$, quindi $x \delta = 0$, e $x (\operatorname{pv} \frac1x + c \, \delta) = 1$.
:::

::: solution exr:lcvx-delta-prime-order
L'ordine è al più $1$, poiché $|\langle \delta', \varphi \rangle| = |\varphi'(0)| \le p_1(\varphi)$. Supponi che sia $0$. Allora per $K = [-1, 1]$ esiste una costante $C$ tale che $|\varphi'(0)| \le C \, p_0(\varphi)$ per $\varphi \in \mathcal{D}_K$. Prendi una funzione di taglio $\chi$ con supporto in $K$ e $\chi = 1$ vicino a $0$, e poni $\varphi_\lambda(x) = \chi(x) \sin(\lambda x)/\lambda$ per $\lambda \ge 1$. Allora $p_0(\varphi_\lambda) \le \sup |\chi| / \lambda$, mentre $\varphi_\lambda'(0) = \chi(0) = 1$. Quindi $1 \le C \sup |\chi| / \lambda$ per ogni $\lambda$, e questo è falso.
:::

::: solution exr:lcvx-approx-identity
1. La sostituzione $x = \varepsilon y$ dà $\langle g_\varepsilon, \varphi \rangle = \int g(y) \, \varphi(\varepsilon y) \, dy$. Per $\varepsilon \to 0$, $\varphi(\varepsilon y) \to \varphi(0)$ per ogni $y$, e $|g(y) \varphi(\varepsilon y)| \le \sup |\varphi| \, |g(y)|$. Per la convergenza dominata l'accoppiamento tende a $\varphi(0) \int g = \varphi(0)$. Le gaussiane della @fig:lcvx-delta sono $g_s$ con $g(x) = e^{-x^2/2} / \sqrt{2 \pi}$, $\int g = 1$, e $\varepsilon = s$. Quindi tendono a $\delta$ per $s \to 0$.
2. Sia $M = \sup |\varphi''|$. La formula di Taylor dà $\varphi(x) = \varphi(0) + x \varphi'(0) + r(x)$ con $|r(x)| \le M x^2 / 2$. Quindi
$$ \int_{-1/n}^0 \varphi \, dx - \int_0^{1/n} \varphi \, dx = - \frac{\varphi'(0)}{n^2} + R_n , \qquad |R_n| \le \frac{M}{3 n^3} . $$
Moltiplicato per il fattore $n^2$, l'accoppiamento tende a $- \varphi'(0) = \langle \delta', \varphi \rangle$.
:::

::: solution exr:lcvx-smooth-no-norm
Supponi che una norma $\lVert \cdot \rVert$ dia la topologia. L'applicazione identità è continua nei due versi, e $q_0 \le q_1 \le \cdots$. Per la @prop:lcvx-continuity esistono $k$ e $C$ tali che $\lVert g \rVert \le C q_k(g)$, e poi un $C'$ con $q_{k+1}(g) \le C' \lVert g \rVert$. Quindi $q_{k+1} \le C C' q_k$. Per $g_j(x) = \sin(j x)$ con $j \ge 2$, si ha $q_k(g_j) \le j^k$, e $q_{k+1}(g_j) \ge \sup_{0 \le x \le 1} |g_j^{(k+1)}(x)| = j^{k+1}$, poiché $|\sin|$ e $|\cos|$ assumono il valore $1$ su $[0, j]$. Quindi $j^{k+1} \le C C' j^k$ per ogni $j$, e questo è falso.
:::

::: solution exr:lcvx-constant
Fissa $\theta \in C_c^\infty(\mathbb{R})$ con $\int \theta = 1$. Per una funzione test $\varphi$, poni $\eta = \varphi - (\int \varphi) \theta$, così $\int \eta = 0$. Poni $\chi(x) = \int_{-\infty}^x \eta(t) \, dt$. Allora $\chi$ è liscia con $\chi' = \eta$. Se $\varphi$ e $\theta$ si annullano fuori da $[-R, R]$, allora $\chi(x) = 0$ per $x < -R$, e $\chi(x) = \int \eta = 0$ per $x > R$. Quindi $\chi$ è una funzione test, e
$$ \langle u, \eta \rangle = \langle u, \chi' \rangle = - \langle u', \chi \rangle = 0 . $$
Dunque $\langle u, \varphi \rangle = \langle u, \theta \rangle \int \varphi \, dx$, e $u$ è la funzione costante $c = \langle u, \theta \rangle$.
:::

::: solution exr:lcvx-smooth-complete
Le $q_k$ sono norme, quindi la famiglia è separante, e il @thm:lcvx-frechet-metric dà una metrica. Sia $(g_j)$ una successione di Cauchy. Per la parte 3 del @thm:lcvx-frechet-metric, $q_k(g_i - g_j) \to 0$ per ogni $k$. Dunque per ogni $m$ le derivate $g_j^{(m)}$ formano una successione di Cauchy uniforme su $[0, 1]$ e convergono uniformemente a una funzione continua $G_m$. In
$$ g_j^{(m)}(x) = g_j^{(m)}(0) + \int_0^x g_j^{(m+1)}(t) \, dt $$
il limite per $j \to \infty$ dà $G_m(x) = G_m(0) + \int_0^x G_{m+1}(t) \, dt$. Quindi $G_m$ è di classe $C^1$ con $G_m' = G_{m+1}$. Per induzione $G_0 \in C^\infty[0, 1]$ e $G_0^{(m)} = G_m$. Allora $q_k(g_j - G_0) \to 0$ per ogni $k$, quindi $g_j \to G_0$ nella metrica.
:::

::: solution exr:lcvx-density-c1
Sia $g \in C^1_0(\mathbb{R})$. Passo 1, il taglio. Prendi una funzione test $\chi$ con $0 \le \chi \le 1$, $\chi = 1$ su $[-1, 1]$ e supporto in $[-2, 2]$, e poni $g_R(x) = \chi(x/R) g(x)$. La differenza $g - g_R$ si annulla su $[-R, R]$, e
$$ (g - g_R)' = (1 - \chi(x/R)) \, g' - \frac1R \chi'(x/R) \, g . $$
Quindi $\sup |g - g_R| + \sup |(g - g_R)'| \le (2 + \sup |\chi'|) \big( \sup_{|x| \ge R} |g| + \sup_{|x| \ge R} |g'| \big)$, per $R \ge 1$, e questo tende a $0$ al crescere di $R$.

Passo 2, il mollificatore. Sia $f = g_R$, una funzione di classe $C^1$ a supporto compatto. Per la parte 1 del @thm:lcvx-mollifier-density, $f * \rho_\varepsilon$ è liscia a supporto compatto. Un'integrazione per parti dà $(f * \rho_\varepsilon)' = f * \rho_\varepsilon' = f' * \rho_\varepsilon$. Per la parte 2, applicata alle funzioni continue $f$ e $f'$ a supporto compatto, si ha $f * \rho_\varepsilon \to f$ e $f' * \rho_\varepsilon \to f'$ uniformemente. Quindi $f * \rho_\varepsilon \to g_R$ nella norma, e i due passi danno la densità.
:::

::: solution exr:lcvx-heat
Sia $K_t(x) = (4 \pi t)^{-1/2} e^{-x^2/(4 t)}$ per $t > 0$. Allora $E \ge 0$ e $\int K_t \, dx = 1$, quindi l'integrale di $E$ su $[0, T] \times \mathbb{R}$ è $T$ e $E$ è localmente integrabile. Un calcolo diretto dà
$$ \partial_t K_t = \partial_x^2 K_t = \Big( \frac{x^2}{4 t^2} - \frac{1}{2 t} \Big) K_t . $$
Sia $\varphi$ una funzione test su $\mathbb{R}^2$. Per la convergenza dominata,
$$ \langle (\partial_t - \partial_x^2) E, \varphi \rangle = - \int_0^\infty \!\! \int K_t \, (\partial_t \varphi + \partial_x^2 \varphi) \, dx \, dt = - \lim_{\varepsilon \to 0} \int_\varepsilon^\infty \!\! \int K_t \, (\partial_t \varphi + \partial_x^2 \varphi) \, dx \, dt . $$
Per $t \ge \varepsilon$, due integrazioni per parti in $x$ spostano $\partial_x^2$ su $K_t$, e una in $t$ dà un termine di bordo in $t = \varepsilon$. Per l'equazione del calore soddisfatta da $K_t$, gli integrali doppi si cancellano, e
$$ \langle (\partial_t - \partial_x^2) E, \varphi \rangle = \lim_{\varepsilon \to 0} \int K_\varepsilon(x) \, \varphi(\varepsilon, x) \, dx . $$
Qui $|\varphi(\varepsilon, x) - \varphi(0, x)| \le \varepsilon \sup |\partial_t \varphi|$, e $K_\varepsilon = g_s$ con $s = \sqrt{\varepsilon}$ e $g = K_1$, quindi l'@exr:lcvx-approx-identity dà $\int K_\varepsilon(x) \, \varphi(0, x) \, dx \to \varphi(0, 0)$. Quindi $(\partial_t - \partial_x^2) E = \delta$.
:::

::: solution exr:lcvx-x-power
Se $j < k$, ogni termine di $(x^k \varphi)^{(j)}$ per la regola di Leibniz contiene un fattore $x^{k - i}$ con $i \le j < k$, quindi $\langle x^k \delta^{(j)}, \varphi \rangle = (-1)^j (x^k \varphi)^{(j)}(0) = 0$. Dunque $u = \sum_{j < k} c_j \delta^{(j)}$ soddisfa $x^k u = 0$.

Viceversa, supponi $x^k u = 0$. Se $\operatorname{supp} \varphi$ non contiene $0$, allora $\varphi / x^k$ è una funzione test, e $\langle u, \varphi \rangle = \langle x^k u, \varphi / x^k \rangle = 0$. Quindi $\operatorname{supp} u \subseteq \{0\}$, e per la @prop:lcvx-point-support si ha $u = \sum_{j \le m} c_j \delta^{(j)}$. Per $j \ge k$ in $0$ resta solo il termine con $k$ derivate applicate a $x^k$, e
$$ \langle x^k \delta^{(j)}, \varphi \rangle = (-1)^j \frac{j!}{(j - k)!} \varphi^{(j - k)}(0) , \qquad x^k \delta^{(j)} = (-1)^k \frac{j!}{(j - k)!} \delta^{(j - k)} . $$
Quindi $0 = x^k u = \sum_{j = k}^m (-1)^k \frac{j!}{(j - k)!} c_j \delta^{(j - k)}$. Le $\delta^{(i)}$ sono linearmente indipendenti: con una funzione di taglio $\chi = 1$ vicino a $0$, $\langle \delta^{(l)}, x^i \chi \rangle$ vale $(-1)^i i!$ per $l = i$ e $0$ altrimenti. Quindi $c_j = 0$ per $j \ge k$.
:::

::: solution exr:lcvx-schwartz1950
Sia $I = (a, b)$ e $K = [a, b]$, con lunghezza $|I| = b - a$. Siano $C$ e $m$ le costanti dell'@eq:lcvx-distribution-bound per $K$. Per $\varphi$ con supporto in $I$, si ha $\varphi^{(j)}(x) = \int_a^x \varphi^{(j+1)}$, dunque $\sup |\varphi^{(j)}| \le \lVert \varphi^{(j+1)} \rVert_1 \le |I| \sup |\varphi^{(j+1)}|$. Per induzione ottieni $\sup |\varphi^{(j)}| \le |I|^{m - j} \lVert \varphi^{(m+1)} \rVert_1$ per $j \le m$, quindi
$$ |\langle u, \varphi \rangle| \le C' \lVert \varphi^{(m+1)} \rVert_1 , \qquad C' = C \max(1, |I|)^m . $$
Se $\varphi^{(m+1)} = 0$, allora $\varphi$ è un polinomio con supporto compatto, quindi $\varphi = 0$. Quindi $\ell(\varphi^{(m+1)}) = \langle u, \varphi \rangle$ è un funzionale lineare ben definito su un sottospazio di $L^1(I)$, con $|\ell| \le C' \lVert \cdot \rVert_1$. Per il @thm:hahn-complex $\ell$ si estende a $L^1(I)$ con la stessa maggiorazione. Nello spazio reale $L^1(I)$, la parte reale e la parte immaginaria dell'estensione sono funzionali lineari reali limitati. Per il @thm:refl-l1-dual sono rappresentati da funzioni reali $g_1, g_2 \in L^\infty(I)$, e $g = g_1 + i g_2$ dà l'estensione anche sulle funzioni complesse, poiché è lineare nel senso complesso. Quindi
$$ \langle u, \varphi \rangle = \int_I g \, \varphi^{(m+1)} \, dx . $$
Poni $g = 0$ fuori da $I$ e $G_1(x) = \int_a^x g$, una funzione continua. L'integrazione per parti dà $\int g \, \varphi^{(m+1)} = - \int G_1 \varphi^{(m+2)}$. Con $N = m + 2$ e $G = (-1)^{m+1} G_1$, questo diventa $(-1)^N \int G \varphi^{(N)} \, dx$. Dunque $u = G^{(N)}$ su $I$.
:::

::: solution exr:lcvx-malgrange1956
1. $\langle (D - \lambda)(H e^{\lambda x}), \varphi \rangle = - \int_0^\infty e^{\lambda x} \varphi' \, dx - \lambda \int_0^\infty e^{\lambda x} \varphi \, dx$. L'integrazione per parti trasforma il primo termine in $\varphi(0) + \lambda \int_0^\infty e^{\lambda x} \varphi \, dx$, quindi il risultato è $\varphi(0)$.
2. Per l'@exr:lcvx-jump, $D(H y^{(j)}) = H y^{(j+1)} + y^{(j)}(0) \, \delta$. Poiché $y^{(j)}(0) = 0$ per $j \le k - 2$, per induzione ottieni $D^j (H y) = H y^{(j)}$ per $j \le k - 1$, e $D^k (H y) = H y^{(k)} + \delta$. Con $a_k = 1$, $P(D)(H y) = \sum_j a_j D^j (H y) = H \, P(D) y + \delta = \delta$.
3. La funzione $y = \sum_j e^{\lambda_j x} / P'(\lambda_j)$ risolve $P(D) y = 0$, e $y^{(i)}(0) = \sum_j \lambda_j^i / P'(\lambda_j)$. Per un polinomio $Q$ di grado al più $k - 1$, la formula di Lagrange è $Q(z) = \sum_j Q(\lambda_j) \prod_{l \ne j} (z - \lambda_l)/(\lambda_j - \lambda_l)$, e $\prod_{l \ne j} (\lambda_j - \lambda_l) = P'(\lambda_j)$. Quindi il coefficiente di $z^{k-1}$ in $Q$ è $\sum_j Q(\lambda_j) / P'(\lambda_j)$. Per $Q = z^i$ vale $0$ per $i \le k - 2$ e $1$ per $i = k - 1$. Quindi $y$ ha le condizioni iniziali della parte 2, ed è la $y$ della parte 2 per l'unicità della soluzione.
4. $P(z) = z^2 + 1$ ha le radici $\pm i$ e $P'(z) = 2 z$. Quindi $y = e^{i x}/(2 i) - e^{-i x}/(2 i) = \sin x$, e $H(x) \sin x$ è una soluzione fondamentale di $D^2 + 1$.
:::

::: solution exr:lcvx-rates
1. I valori, ottenuti con la regola di Simpson in doppia precisione, sono:

| $n$ | $a_n$ | $a_n - 1/e$ | $n^2 (a_n - 1/e)$ |
| --- | --- | --- | --- |
| $10$ | $0.366649488831658$ | $-1.229952 \times 10^{-3}$ | $-0.122995$ |
| $100$ | $0.367867178155515$ | $-1.226302 \times 10^{-5}$ | $-0.122630$ |
| $1000$ | $0.367879318544925$ | $-1.226265 \times 10^{-7}$ | $-0.122627$ |

Poiché $\psi$ è pari, $\psi(x) = \psi(0) + \frac12 \psi''(0) x^2 + O(x^4)$, e $a_n = \psi(0) + \psi''(0)/(6 n^2) + O(n^{-4})$. Con $\psi''(0) = -2/e$ la costante è $-1/(3 e) = -0.122626$. La pendenza di $\log |a_n - 1/e|$ rispetto a $\log n$ tra $n = 10$ e $n = 1000$ è $-2.0007$.

2. $\psi$ è pari e $\sin(n x)$ è dispari, quindi $\int \psi(x) \sin(n x) \, dx = 0$ per ogni $n$. Il prodotto $x \psi(x) \sin(n x)$ è pari, quindi dà una prova significativa. I valori, ottenuti con la formula dei trapezi, sono:

| $n$ | $b_n$ | $k_n$ |
| --- | --- | --- |
| $20$ | $2.4305 \times 10^{-3}$ | $3.41$ |
| $40$ | $2.2788 \times 10^{-4}$ | $4.84$ |
| $80$ | $7.9508 \times 10^{-6}$ | $5.64$ |
| $160$ | $1.5960 \times 10^{-7}$ | $9.04$ |
| $320$ | $-3.0335 \times 10^{-10}$ | $11.00$ |
| $640$ | $-1.4851 \times 10^{-13}$ | |

Qui $k_n$ confronta $b_n$ con $b_{2n}$. Poiché $x \psi$ è una funzione test, $j$ integrazioni per parti danno $|b_n| \le n^{-j} \lVert (x \psi)^{(j)} \rVert_1$ per ogni $j$. Supponi che $k_n \le k$ per ogni $n = 20 \cdot 2^i$. Allora $|b_{2n}| \ge 2^{-k} |b_n|$, quindi $|b_n| \ge |b_{20}| \, (n/20)^{-k} = c \, n^{-k}$ lungo questi $n$, con $c > 0$. Per $n$ grande questo contraddice la stima con $j = k + 1$. Dunque i $k_n$ non sono limitati e $b_n$ decresce più rapidamente di ogni potenza di $n$. Questa è la velocità della parte 1 della @prop:lcvx-limits per una funzione test liscia.
:::

::: solution exr:lcvx-lean
```lean
example {E : Type*} [AddCommGroup E] [Module ℝ E] (p : Seminorm ℝ E) (x y : E) :
    p (x + y) ≤ p x + p y :=
  map_add_le_add p x y

example {E : Type*} [AddCommGroup E] [Module ℝ E] (p : Seminorm ℝ E) : p 0 = 0 :=
  map_zero p
```
I due esempi compilano con Mathlib. I lemmi `map_add_le_add` e `map_zero` valgono per ogni classe di applicazioni subadditive che mandano $0$ in $0$, e `Seminorm` è una classe di questo tipo.
:::
