---
title: Soluzioni
source: content/N7-functional-analysis/01-banach-spaces/solutions.md
source_hash: "f19cbac9"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:bsp-examples
1. $\lVert x \rVert_1 = \sum_{k \ge 1} 2^{-k} = 1$, $\lVert x \rVert_2 = \big( \sum_{k \ge 1} 4^{-k} \big)^{1/2} = 1/\sqrt3$ e $\lVert x \rVert_\infty = \frac12$.
2. $x_k = 1/k$: $\sum k^{-2}$ converge e $\sum k^{-1}$ diverge.
3. $\lVert f \rVert_\infty = f(0) = 1$ e $\lVert f \rVert_1$ è l'area di un triangolo con base $1/n$ e altezza $1$, quindi vale $1/(2n)$. Al crescere di $n$, $f \to 0$ in $\lVert \cdot \rVert_1$ ma non in $\lVert \cdot \rVert_\infty$. Le due norme danno limiti diversi.
:::

::: answer chk:bsp-complete
1. $\lVert u_k \rVert_\infty = 1/k!$ e $\sum 1/k! = e$, quindi la serie converge assolutamente. La stima della coda del @thm:nsp-absolute-series dà $\lVert e^x - s_n \rVert_\infty \le \sum_{k > n} 1/k! \le 2/(n + 1)!$, poiché ogni termine è al più la metà del termine precedente.
2. No. Le successioni $(1, \frac12, \dots, \frac1N, 0, \ldots)$ formano una successione di Cauchy rispetto a $\lVert \cdot \rVert_2$, poiché $\sum_{k > n} 1/k^2 < 1/n$. Il loro limite $(1/k)$ in $\ell^2$ non appartiene a $c_{00}$ e non appartiene nemmeno a $\ell^1$. Il completamento è $\ell^2$, poiché $c_{00}$ è denso nello spazio di Banach $\ell^2$: per $x \in \ell^2$ le code $\sum_{k > n} |x_k|^2$ tendono a $0$.
3. Per un $K$ fissato la somma su $k \le K$ è finita, quindi si può passare al limite $L \to \infty$ termine a termine, con i limiti $y_k - s^N_k$. Quindi la stima vale per ogni $K$, e $K \to \infty$ è un limite crescente. Nell'altro ordine servirebbe la convergenza in $\ell^p$ che vogliamo dimostrare.
:::

::: answer chk:bsp-finite-dim
1. $a = 1$ e $b = \sqrt n$. La disuguaglianza $\lVert x \rVert_2 \le \lVert x \rVert_1$ è un'uguaglianza per $x = e_1$. La disuguaglianza di Cauchy-Schwarz dà $\lVert x \rVert_1 \le \sqrt n \, \lVert x \rVert_2$, con uguaglianza per $x = (1, \dots, 1)$.
2. $\lVert (1, 1) - t (2, 1) \rVert_1 = |1 - 2t| + |1 - t|$. È lineare tra i punti angolosi $t = \frac12$ e $t = 1$, con i valori $\frac12$ e $1$. Quindi la distanza è $\frac12$, nel punto $(1, \frac12)$.
3. La dimostrazione scrive $c_{00}$ come unione dei sottospazi generati di $e_1, \dots, e_n$. In $\ell^2$ questi sottospazi non ricoprono lo spazio: $(1/k)$ non appartiene a nessuno di essi. Quindi i vettori unitari non sono una base di Hamel di $\ell^2$, e il teorema di Baire non porta a nessuna contraddizione.
:::

::: answer chk:bsp-quotient
1. $\inf_t \big( |2 - t| + |t| \big) = 2$, per ogni $t \in [0, 2]$. Quindi la norma è $2$.
2. Con $L = \lim x_n$, si ha $|x_n - L| \le 2 \lVert x \rVert_\infty$, quindi $\lVert P \rVert \le 2$. Per $x = (-1, 1, 1, \ldots)$, si ha $L = 1$ e $P x = (-2, 0, 0, \ldots)$ ha norma $2 = 2 \lVert x \rVert_\infty$.
3. Se $M$ non è chiuso, prendi $x$ nella chiusura di $M$ ma non in $M$. Allora $\lVert [x] \rVert = 0$ ma $[x] \ne 0$, quindi la norma sul quoziente è solo una seminorma. Un esempio è $c_{00}$ in $c_0$.
:::

::: answer chk:bsp-convexity
1. $\lVert (\frac34, \frac14) \rVert_4 = ((81 + 1)/256)^{1/4} = (41/128)^{1/4} \approx 0.752$. In $\ell^1$ il punto ha norma $1$, come ogni punto del segmento da $x$ a $y$.
2. In $\ell^2$, $\delta = 1 - \sqrt{1 - \frac1{16}} = 1 - \sqrt{15/16} \approx 0.0318$. In $\ell^4$, $\delta = 1 - (1 - (\frac14)^4)^{1/4} = 1 - (255/256)^{1/4} \approx 0.00098$.
3. Il passo 1 richiede $\frac12 (c_m + c_n) \in C$ e il passo 3 richiede $\frac12 (c + c') \in C$.
:::

::: answer chk:bsp-bases
1. $f(0) = 1$ e $f(1) - f(0) = 0$. Al livello $0$, $a_{0,0} = f(\frac12) - \frac12 (f(0) + f(1)) = -1$. Per $j \ge 1$, $f$ è lineare su ogni intervallo di un cappello, quindi $a_{j,k} = 0$. Dunque $f = 1 - h_{0,0}$.
2. Le successioni con tutti gli uni nelle prime $n$ posizioni formano un insieme finito di $2^n$ elementi. L'insieme in questione è l'unione di questi insiemi al variare di $n$, quindi è numerabile. La dimostrazione della @prop:bsp-ellinfty-nonseparable usa tutte le successioni di zeri e uni, e queste formano un insieme non numerabile.
3. Sì. Sia $s_n = e_1 + \dots + e_n$. Per $x \in c_0$, poni $a_n = x_n - x_{n+1}$. Il termine $k$ di $\sum_{n \le N} a_n s_n$ è $x_k - x_{N+1}$ per $k \le N$ e $0$ per $k > N$. Quindi la sua distanza da $x$ è al più $\sup_{k > N} |x_k|$, che tende a $0$. Se $\sum a_n s_n = 0$, allora il termine $k$ dà $\sum_{n \ge k} a_n = 0$ per ogni $k$, quindi ogni $a_k = 0$.
:::

::: answer chk:bsp-isomorphism
1. $L = 1$, quindi $T x = (1, 1, \frac12, \frac13, \ldots)$.
2. $(1, 0, 0, \ldots)$ è il punto medio di $(1, 1, 0, \ldots)$ e $(1, -1, 0, \ldots)$, due punti distinti della palla unitaria di $c$.
3. Sia $T \colon X \to Y$ un isomorfismo con $X$ completo. Se $(y_n)$ è una successione di Cauchy in $Y$, allora $(T^{-1} y_n)$ è una successione di Cauchy in $X$, poiché $\lVert T^{-1} y_n - T^{-1} y_m \rVert \le \lVert T^{-1} \rVert \, \lVert y_n - y_m \rVert$. Converge a un certo $x$, e $y_n \to T x$ perché $T$ è continua. Quindi $Y$ è completo.
:::

## Esercizi

::: solution exr:bsp-harmonic
Per la somma di Eulero $\sum 1/k^2 = \pi^2/6$, si ha $\lVert x \rVert_2 = \pi/\sqrt6 \approx 1.283$. Il termine più grande è $x_1$, quindi $\lVert x \rVert_\infty = 1$. La serie armonica $\sum 1/k$ diverge, quindi $x \notin \ell^1$. Poiché $\sum k^{-p}$ converge esattamente per $p > 1$, si ha $x \in \ell^p$ per $1 < p \le \infty$.
:::

::: solution exr:bsp-pnorm-limit
Con $m = \lVert x \rVert_\infty$, l'algoritmo restituisce $\lVert x \rVert_p = m \, s^{1/p}$, e $1 \le s \le n$ dà $m \le \lVert x \rVert_p \le n^{1/p} m$. Poiché $n^{1/p} \to 1$, si ha $\lVert x \rVert_p \to m$. Per $(3, 4)$ i valori sono $7$, $5$ e $337^{1/4} \approx 4.285$, e tendono a $4$.
:::

::: solution exr:bsp-faber-parabola
$f(0) = 0$ e $f(1) - f(0) = 0$. Al livello $0$, $a_{0,0} = f(\frac12) = \frac14$. Al livello $1$, $a_{1,0} = f(\frac14) - \frac12 (f(0) + f(\frac12)) = \frac3{16} - \frac18 = \frac1{16}$, e anche $a_{1,1} = \frac1{16}$. Poiché $f = x - x^2$, i coefficienti sono lineari in $f$ e $x$ non ha coefficienti a cappello, l'@ex:bsp-faber-square dà $a_{j,k} = 4^{-j-1}$ per ogni $j$ e $k$.
:::

::: solution exr:bsp-quotient-axis
Con la norma del massimo, $\inf_t \max(|1 - t|, 2) = 2$, raggiunto per ogni $t \in [-1, 3]$. Con $\lVert \cdot \rVert_1$, $\inf_t (|1 - t| + 2) = 2$, raggiunto solo in $t = 1$. In entrambi i casi $\lVert [x] \rVert = |x_2|$, e $[x] \mapsto x_2$ è un isomorfismo isometrico di $\mathbb{R}^2 / M$ su $\mathbb{R}$.
:::

::: solution exr:bsp-l1-dense-l2
Per $x \in \ell^1$, $\sum |x_k|^2 \le \big( \sup_k |x_k| \big) \sum |x_k| \le \lVert x \rVert_1^2$. Quindi $\ell^1 \subseteq \ell^2$ con $\lVert x \rVert_2 \le \lVert x \rVert_1$. Il sottospazio $c_{00} \subseteq \ell^1$ è denso in $\ell^2$, poiché le code di un $x \in \ell^2$ tendono a $0$. La successione $(1/k)$ appartiene a $\ell^2$ ma non a $\ell^1$, quindi $\ell^1$ non è chiuso in $\ell^2$.

Se le norme fossero equivalenti su $\ell^1$, avrebbero le stesse successioni di Cauchy e gli stessi limiti. Allora $\ell^1$ con $\lVert \cdot \rVert_2$ sarebbe completo, quindi chiuso in $\ell^2$, e questo è falso. Per $x = e_1 + \dots + e_n$, $\lVert x \rVert_1 / \lVert x \rVert_2 = \sqrt n$.
:::

::: solution exr:bsp-c1-norm
1. $N$ è una somma di due seminorme, quindi soddisfa la disuguaglianza triangolare e $N(\lambda f) = |\lambda| N(f)$. Per il teorema di Lagrange, $|f(x) - f(0)| \le \lVert f' \rVert_\infty$, dunque $\lVert f \rVert_\infty \le N(f)$. Quindi $N(f) = 0$ implica $f = 0$, e $\lVert f \rVert_{C^1} \le 2 N(f)$. Inoltre $N(f) \le \lVert f \rVert_{C^1}$, poiché $|f(0)| \le \lVert f \rVert_\infty$.
2. L'applicazione $\Phi f = (f(0), f')$ è lineare e conserva la norma per la definizione di $N$. Quindi è iniettiva. Per $(a, g)$, la funzione $f(x) = a + \int_0^x g(t) \, dt$ appartiene a $C^1[0, 1]$ con $\Phi f = (a, g)$, per il teorema fondamentale dell'analisi. Quindi $\Phi$ è un isomorfismo isometrico. Una successione di Cauchy in $\mathbb{R} \times C[0, 1]$ è una successione di Cauchy in ogni componente, quindi questo spazio è completo. Allora $C^1[0, 1]$ è completo rispetto a $N$, e quindi rispetto alla norma equivalente $\lVert \cdot \rVert_{C^1}$.
:::

::: solution exr:bsp-basis-c
Sia $x \in c$ con $L = \lim x_n$. La somma parziale $L \mathbf{1} + \sum_{n \le N} (x_n - L) e_n$ differisce da $x$ di $(0, \dots, 0, x_{N+1} - L, x_{N+2} - L, \ldots)$, la cui norma $\sup_{n > N} |x_n - L|$ tende a $0$. Quindi i coefficienti sono $L$, $x_1 - L$, $x_2 - L$, e così via.

Per l'unicità, sia $a \mathbf{1} + \sum b_n e_n = 0$, con la serie in norma. Allora $\sum b_n e_n = -a \mathbf{1}$. Le somme parziali appartengono a $c_0$, che è chiuso, quindi $-a \mathbf{1} \in c_0$ e $a = 0$. Il termine $k$ dà allora $b_k = 0$.
:::

::: solution exr:bsp-c-c0-norms
1. $T_a$ è lineare e $T_a x \in c_0$ poiché $x_n - L \to 0$. Da $|a L| \le a \lVert x \rVert_\infty$ e $|x_n - L| \le 2 \lVert x \rVert_\infty$ si ottiene $\lVert T_a \rVert \le \max(a, 2)$. La successione $x = (-1, 1, 1, \ldots)$ ha norma $1$ e $L = 1$, e $T_a x = (a, -2, 0, 0, \ldots)$ ha norma $\max(a, 2)$. Quindi $\lVert T_a \rVert = \max(a, 2)$. Per $y \in c_0$ sia $(R y)_n = y_{n+1} + y_1/a$. Allora $R y$ converge a $y_1/a$ e $T_a R y = (y_1, y_2, \ldots) = y$. Per $x \in c$, $T_a x$ ha $y_1 = a L$ e $y_{n+1} = x_n - L$, quindi $R T_a x = x$. Quindi $T_a$ è una biiezione con $T_a^{-1} = R$. Inoltre $\lVert R y \rVert_\infty \le (1 + 1/a) \lVert y \rVert_\infty$, e $y = (1, 1, 0, 0, \ldots)$ dà $(R y)_1 = 1 + 1/a$. Quindi $\lVert T_a^{-1} \rVert = 1 + 1/a$.
2. Il prodotto è $\max(a, 2) (1 + 1/a)$. Per $a \le 2$ è $2 + 2/a \ge 3$, con uguaglianza per $a = 2$. Per $a \ge 2$ è $a + 1 \ge 3$. Per la definizione di $d$ come estremo inferiore, $d(c, c_0) \le 3$.
3. Per ogni $x$, $\lVert x \rVert \le \lVert S^{-1} \rVert \, \lVert S x \rVert \le \lVert S^{-1} \rVert \, \lVert S \rVert \, \lVert x \rVert$. Se $\lVert S \rVert \, \lVert S^{-1} \rVert = 1$, entrambe sono uguaglianze, quindi $\lVert S x \rVert = \lVert S \rVert \, \lVert x \rVert$. Allora $S / \lVert S \rVert$ è un isomorfismo isometrico di $c$ su $c_0$, che la @prop:bsp-c-c0 esclude.
:::

::: solution exr:bsp-dist-c0
Sia $l = \limsup_n |x_n|$. Per $y \in c_0$, $|x_n - y_n| \ge |x_n| - |y_n|$ e $y_n \to 0$, quindi $\lVert x - y \rVert_\infty \ge \limsup_n |x_n| = l$. Viceversa, sia $\varepsilon > 0$ e scegli $N$ tale che $|x_n| \le l + \varepsilon$ per $n > N$. Allora $y = (x_1, \dots, x_N, 0, \ldots) \in c_0$ e $\lVert x - y \rVert_\infty \le l + \varepsilon$. Dunque la distanza è $l$. Per la @def:bsp-quotient-norm, questa distanza è la norma di $[x]$.
:::

::: solution exr:bsp-quotient-open
Se $\lVert x \rVert < 1$, allora $\lVert \pi x \rVert \le \lVert x \rVert < 1$. Viceversa, sia $\xi = [x]$ con $\lVert \xi \rVert < 1$. Poiché $\lVert \xi \rVert$ è un estremo inferiore, esiste $m \in M$ tale che $\lVert x - m \rVert < 1$, e $\pi(x - m) = \xi$. Per linearità, $\pi$ manda la palla aperta $B(x, r)$ sulla palla aperta di centro $\pi x$ e raggio $r$. Quindi se $U$ è aperto e $x \in U$, con $B(x, r) \subseteq U$, allora $\pi(U)$ contiene la palla di centro $\pi x$ e raggio $r$, e dunque $\pi(U)$ è aperto.
:::

::: solution exr:bsp-completion-proof
1. Se $(x_n)$ è una successione di Cauchy, allora $|\lVert x_n \rVert - \lVert x_m \rVert| \le \lVert x_n - x_m \rVert$, quindi $\lim \lVert x_n \rVert$ esiste. Se $\lVert x_n - x'_n \rVert \to 0$, i limiti coincidono. Le somme $(x_n + y_n)$ e i multipli $(\lambda x_n)$ di successioni di Cauchy sono successioni di Cauchy, e $\lVert (x_n + y_n) - (x'_n + y'_n) \rVert \le \lVert x_n - x'_n \rVert + \lVert y_n - y'_n \rVert$. Quindi successioni equivalenti danno somme equivalenti, e allo stesso modo multipli equivalenti.
2. Le regole di uno spazio vettoriale valgono termine a termine, con la classe di $(0, 0, \ldots)$ come elemento zero. La disuguaglianza triangolare e $\lVert \lambda x_n \rVert = |\lambda| \, \lVert x_n \rVert$ passano al limite. Se $\lim \lVert x_n \rVert = 0$, allora $(x_n)$ è equivalente a $0$. La metrica di questa norma è $\lim \lVert x_n - y_n \rVert$, la metrica $\widehat{d}$ del @thm:cmpl-completion-exists. Quindi $\widehat{X}$ è completo e $\iota(X)$ è denso in $\widehat{X}$. L'applicazione $\iota$, che manda $x$ nella classe di $(x, x, \ldots)$, è lineare e conserva la norma.
3. Sia $z = \lim \iota x_n$ e $w = \lim \iota y_n$ in $\widehat{X}$. L'applicazione $\varphi$ è un'isometria, quindi è continua, e $\varphi \circ \iota = j$ con $j$ lineare. Quindi $\varphi(z + w) = \lim \varphi(\iota(x_n + y_n)) = \lim (j x_n + j y_n) = \varphi(z) + \varphi(w)$. Allo stesso modo $\varphi(\lambda z) = \lambda \varphi(z)$.
:::

::: solution exr:bsp-quotient-proof
Sia $\xi_k \in X/M$ con $\sum \lVert \xi_k \rVert < \infty$. Poiché $\lVert \xi_k \rVert$ è l'estremo inferiore delle norme degli elementi di $\xi_k$, esiste $x_k \in \xi_k$ tale che $\lVert x_k \rVert < \lVert \xi_k \rVert + 2^{-k}$. Allora $\sum \lVert x_k \rVert \le \sum \lVert \xi_k \rVert + 1 < \infty$. Poiché $X$ è completo, il @thm:nsp-absolute-series dà una somma $x = \sum x_k$ in $X$. Ora $\pi$ è lineare con $\lVert \pi \rVert \le 1$, quindi
$$ \Big\lVert \sum_{k \le n} \xi_k - \pi x \Big\rVert = \Big\lVert \pi \Big( \sum_{k \le n} x_k - x \Big) \Big\rVert \le \Big\lVert \sum_{k \le n} x_k - x \Big\rVert \to 0 . $$
Dunque ogni serie assolutamente convergente in $X/M$ converge, e $X/M$ è completo per il @thm:nsp-absolute-series.
:::

::: solution exr:bsp-faber-rates
1. Sia $t$ il punto medio di $[l, r]$, con $t - l = r - t = 2^{-j-1}$. Allora $a_{j,k} = \frac12 (f(t) - f(l)) + \frac12 (f(t) - f(r))$, quindi $|a_{j,k}| \le L 2^{-j-1}$. Su una cella $[u, v]$ di ampiezza $w = 2^{-n}$,
$$ L_n f(x) - f(x) = \frac{(v - x)(f(u) - f(x)) + (x - u)(f(v) - f(x))}{w} , $$
quindi $|L_n f(x) - f(x)| \le 2 L (x - u)(v - x)/w \le L w / 2 = L 2^{-n-1}$.
2. Sia $g = L_n f - f$ su una cella $[u, v]$ e fissa $x \in (u, v)$. La funzione $\phi(t) = g(t) - c \, (t - u)(v - t)$ con $c = g(x)/((x - u)(v - x))$ si annulla in $u$, $x$ e $v$. Per il teorema di Rolle usato due volte, $\phi''(\xi) = -f''(\xi) + 2c = 0$ per un $\xi$. Quindi $g(x) = \frac12 f''(\xi)(x - u)(v - x)$ e $|g(x)| \le \lVert f'' \rVert_\infty w^2/8 = \lVert f'' \rVert_\infty 4^{-n}/8$. Per $f = x^2$ si ha $f'' = 2$ e la stima è $4^{-n-1}$, l'errore dell'@ex:bsp-faber-square.
:::

::: solution exr:bsp-l1-nearest
La distanza da $(1, 0)$ a $(t, t)$ è $|1 - t| + |t| \ge |(1 - t) + t| = 1$, con uguaglianza esattamente quando $0 \le t \le 1$. Quindi tutti i punti del segmento da $(0, 0)$ a $(1, 1)$ sono punti più vicini. La palla di raggio $1$ centrata in $(1, 0)$ è un quadrato, e uno dei suoi lati sta sulla retta. Il piano con $\lVert \cdot \rVert_1$ non è strettamente convesso (@prop:bsp-not-strictly-convex), quindi il teorema non si applica. Con $\lVert \cdot \rVert_2$ il punto più vicino è la proiezione ortogonale $(\frac12, \frac12)$, a distanza $1/\sqrt2$. Con $\lVert \cdot \rVert_\infty$, $\max(|1 - t|, |t|)$ è minimo solo per $t = \frac12$, con valore $\frac12$. Quindi, per questo punto e questa retta, l'unicità del punto più vicino non richiede la convessità uniforme.
:::

::: solution exr:bsp-banach-1922
1. $F(0) = F(0 + 0) = 2 F(0)$, quindi $F(0) = 0$ e $F(-x) = -F(x)$. Per induzione $F(n x) = n F(x)$ per interi $n \ge 0$. Per $q \ge 1$, $F(x) = F(q \cdot x/q) = q F(x/q)$. Quindi $F(\frac{p}{q} x) = \frac{p}{q} F(x)$ per tutti gli interi $p$ e $q \ge 1$.
2. Se $\lVert x \rVert \le 1/n$, allora $\lVert n x \rVert \le 1$, e $\lVert F(x) \rVert = \lVert F(n x) \rVert / n \le B/n$. Quindi $F(x_k) \to 0$ per $x_k \to 0$. Allora $\lVert F(y) - F(x) \rVert = \lVert F(y - x) \rVert \to 0$ per $y \to x$, quindi $F$ è continua.
3. Per $\lambda$ reale prendi i razionali $r_n \to \lambda$. Allora $r_n x \to \lambda x$, e per la parte 1 e la continuità di $F$, $F(\lambda x) = \lim F(r_n x) = \lim r_n F(x) = \lambda F(x)$. Quindi $F$ è lineare. Un'applicazione additiva limitata sulla palla unitaria è continua per la parte 2, quindi è lineare, e un'applicazione lineare continua è limitata (@thm:nsp-bounded-continuous).
:::

::: solution exr:bsp-clarkson-1936
1. Se $X$ non è uniformemente convesso, esistono $\varepsilon > 0$ e $x_n$, $y_n$ nella palla unitaria con $\lVert x_n - y_n \rVert \ge \varepsilon$ e $\lVert \frac12 (x_n + y_n) \rVert > 1 - \frac1n$. La palla unitaria è compatta (per il @cor:nsp-finite-dim), quindi per una sottosuccessione $x_n \to x$ e $y_n \to y$. Allora $\lVert x - y \rVert \ge \varepsilon$ e $1 = \lVert \frac12 (x + y) \rVert \le \frac12 (\lVert x \rVert + \lVert y \rVert) \le 1$. Dunque $\lVert x \rVert = \lVert y \rVert = 1$ con $x \ne y$, in contraddizione con la convessità stretta.
2. Per l'@exr:bsp-l1-dense-l2, $\lVert x \rVert_2 \le \lVert x \rVert_1$, quindi $\lVert x \rVert_1 \le N(x) \le 2 \lVert x \rVert_1$. Come somma di due norme, $N$ è una norma. Sia $N(x) = N(y) = N(\frac12 (x + y)) = 1$. Ciascuna delle due disuguaglianze triangolari diventa allora un'uguaglianza, in particolare $\lVert x + y \rVert_2 = \lVert x \rVert_2 + \lVert y \rVert_2$. Elevando al quadrato si ottiene $\langle x, y \rangle = \lVert x \rVert_2 \lVert y \rVert_2$, quindi $y = \lambda x$ con $\lambda > 0$ per la disuguaglianza di Cauchy-Schwarz. Allora $N(y) = \lambda N(x)$ dà $\lambda = 1$ e $x = y$.
3. $\lVert x \rVert_1 = \lVert y \rVert_1 = 1$ e $\lVert x \rVert_2 = \lVert y \rVert_2 = n^{-1/2}$. Sia $a = 1 + n^{-1/2}$, $u = x/a$ e $v = y/a$, così $N(u) = N(v) = 1$. Allora $N(u - v) \ge \lVert u - v \rVert_1 = 2/a \ge 1$. Il vettore $\frac12 (x + y)$ ha $2n$ termini uguali a $\frac1{2n}$, quindi $N(\frac12 (u + v)) = (1 + (2n)^{-1/2})/(1 + n^{-1/2}) \to 1$. Dunque nessun $\delta > 0$ va bene per $\varepsilon = 1$.
:::

::: solution exr:bsp-compute
Per $x^2$, `Faber` dà $a_0 = 0$, $a_1 = 1$ e $a_{j,k} = -4^{-j-1}$ a ogni livello, come nell'@ex:bsp-faber-square. Per $e^x$ dà $a_0 = 1$, $a_1 = e - 1 \approx 1.71828$, $a_{0,0} \approx -0.21042$ e $a_{1,0} \approx -0.04034$, $a_{1,1} \approx -0.06650$. Al livello $j$ il coefficiente è vicino a $-e^t 4^{-j}/8$, con $t$ punto medio del cappello.

`SupError` sulla griglia di $2^{22} + 1$ punti ha prodotto questi errori.

| $n$ | $e^x$ | rapporto | $x^2$ |
|---|---|---|---|
| 1 | $6.6617 \cdot 10^{-2}$ | | $6.2500 \cdot 10^{-2}$ |
| 2 | $1.8774 \cdot 10^{-2}$ | $3.548$ | $1.5625 \cdot 10^{-2}$ |
| 4 | $1.2866 \cdot 10^{-3}$ | $3.878$ | $9.7656 \cdot 10^{-4}$ |
| 6 | $8.2310 \cdot 10^{-5}$ | $3.969$ | $6.1035 \cdot 10^{-5}$ |
| 8 | $5.1746 \cdot 10^{-6}$ | $3.992$ | $3.8147 \cdot 10^{-6}$ |
| 10 | $3.2389 \cdot 10^{-7}$ | $3.998$ | $2.3842 \cdot 10^{-7}$ |
| 12 | $2.0250 \cdot 10^{-8}$ | $3.9995$ | $1.4901 \cdot 10^{-8}$ |

Il rapporto è l'errore al livello $n - 1$ diviso per l'errore al livello $n$. Per $x^2$ è esattamente $4$, con errori $4^{-n-1}$. Per $e^x$ sale a $4$. La parte 2 dell'@exr:bsp-faber-rates maggiora l'errore con $e \cdot 4^{-n}/8$, e per $n = 12$ l'errore coincide con questa maggiorazione nelle prime quattro cifre. La differenza massima sta nell'ultima cella, dove $e^x$ è più grande.
:::

::: solution exr:bsp-lean
In Mathlib, `lp E p` è lo spazio delle funzioni `f` con `f i` in `E i` le cui norme hanno una $p$-esima potenza sommabile. L'istanza `lp.completeSpace` lo rende completo quando ogni `E i` è completo e $1 \le p$.

```lean
import Mathlib.Analysis.Normed.Lp.lpSpace

open scoped ENNReal

example (p : ℝ≥0∞) [Fact (1 ≤ p)] :
    CompleteSpace (lp (fun _ : ℕ => ℝ) p) :=
  inferInstance
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::
