---
title: Soluzioni
source: content/N7-functional-analysis/07-weak-topologies/solutions.md
source_hash: "7c85ded1"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:wtop-examples
1. $\langle e_n, y \rangle = y_n = (-\frac12)^{n-1}$, che tende a $0$.
2. $\int_0^{2\pi} \sin(n x) \, dx = 0$ e $\int_0^{2\pi} \sin(n x)^2 \, dx = \pi$. Quindi $\lVert \sin(n x) \rVert_2 = \sqrt{\pi}$ per ogni $n$, e la successione non tende a $0$ in norma.
3. Il limite è $\sum_k (-1)^{k+1}/k = \log 2$.
:::

::: answer chk:wtop-weak
1. Per $f \in X^*$, $f(x_n + t y_n) = f(x_n) + t f(y_n) \to f(x) + t f(y) = f(x + t y)$.
2. Il vettore $100 \, e_3$ annulla $f_1$ e $f_2$, quindi appartiene a $U(0; f_1, f_2; \varepsilon)$ per ogni $\varepsilon > 0$.
3. No. Le sue norme $\sqrt{n}$ non sono limitate, quindi la @prop:wtop-bounded esclude un limite debole.
:::

::: answer chk:wtop-mazur
1. Il semispazio è convesso e chiuso in norma, quindi è debolmente chiuso. La sfera unitaria non è debolmente chiusa: la sua chiusura debole è la palla, per la @prop:wtop-sphere-dense.
2. Sì, poiché le medie $\frac1n (e_1 + \dots + e_n)$ hanno norma $1/\sqrt{n}$. No, poiché ogni combinazione convessa di un numero finito di $e_n$ ha somma delle coordinate uguale a $1$.
3. $x_n \rightharpoonup e_1 = x$. Allora $\lVert x_n \rVert = \sqrt2$ per $n \ge 2$, quindi il limite delle norme è $\sqrt2$, e $\lVert x \rVert = 1 < \sqrt2$.
:::

::: answer chk:wtop-weak-star
1. No. Il punto $x \in c_0$ con $x_n = 1/\sqrt{n}$ dà $f_n(x) = \sqrt{n}$, che non converge. La successione non è limitata, poiché $\lVert f_n \rVert_1 = n$.
2. $\int u \, d\nu_n = n \int_0^{1/n} u$ sta tra il valore minimo e il valore massimo di $u$ su $[0, \frac1n]$, quindi tende a $u(0)$. Il limite debole\* è $\delta_0$.
3. Il polare è il quadrato $\{ (a, b) : |a| \le 1, |b| \le 1 \}$.
:::

::: answer chk:wtop-alaoglu
1. Ogni $f \in X^*$ è $f(x) = a x$, con $\lVert f \rVert = |a|$, quindi $\overline{B}_{X^*}$ è $[-1, 1]$. L'insieme $P$ è il rettangolo $[-1, 1] \times [-2, 2]$ e la palla è il segmento dei punti $(a, 2a)$ con $|a| \le 1$, una diagonale del rettangolo.
2. Sì, per il @thm:wtop-alaoglu. Non è compatta in norma, poiché $\lVert e_n - e_m \rVert_1 = 2$ per $n \ne m$ (@cor:nsp-compact-ball).
3. $\tau$ fissa $0$ e $1$. Quindi $\delta_0$ e $\delta_1$ sono misure di probabilità invarianti.
:::

::: answer chk:wtop-reflexive
1. Allora $J$ è suriettiva su $X^{**}$, poiché entrambi gli spazi hanno la stessa dimensione, e $J(\overline{B}_X) = \overline{B}_{X^{**}}$. Il teorema non dice nulla di nuovo.
2. No. Un limite debole di una sottosuccessione sarebbe $0$, poiché ogni coordinata tende a $0$, e per il teorema di Schur la sottosuccessione tenderebbe a $0$ in norma. Ma $\lVert e_n \rVert_1 = 1$. La palla non è debolmente compatta, per il @thm:wtop-reflexive-ball o per il @thm:refl-not-reflexive.
3. $\varphi(x) = \lVert x - e_1 \rVert^2 - 1$. Il suo minimo è $-1$, nel punto $e_1$.
:::

::: answer chk:wtop-krein-milman
1. Il triangolo ha come punti estremi i suoi tre vertici, e il quadrato i suoi quattro angoli.
2. No. Ogni punto del disco aperto è il punto medio di un segmento corto contenuto nel disco, quindi il disco non ha punti estremi. Il disco non è chiuso, quindi non è compatto.
3. La palla è il quadrato con i vertici $\pm (1, 0)$ e $\pm (0, 1)$, ruotato di $45$ gradi. I suoi vertici sono $\pm \delta_1$ e $\pm \delta_2$, come dice la @prop:wtop-extreme-ck.
:::

## Esercizi

::: solution exr:wtop-unit-vectors
1. Per il @thm:bop-dual-ellp ogni $f \in (\ell^p)^*$ è della forma $f(x) = \sum_k b_k x_k$ con $b \in \ell^q$. Quindi $f(e_n) = b_n \to 0$, poiché $\sum_k |b_k|^q < \infty$.
2. Ogni $f \in c_0^*$ è della forma $f(x) = \sum_k a_k x_k$ con $a \in \ell^1$, quindi $f(e_n) = a_n \to 0$.
3. Il funzionale di $b$ dà $b(e_n) = (-1)^{n+1}$, che non converge. Quindi $(e_n)$ non ha limite debole in $\ell^1$.
:::

::: solution exr:wtop-operators
1. $T x \in U(T x_0; g_1, \dots, g_n; \varepsilon)$ esattamente quando $|g_i(T x) - g_i(T x_0)| < \varepsilon$ per ogni $i$. Quindi la controimmagine è $U(x_0; g_1 \circ T, \dots, g_n \circ T; \varepsilon)$ e $g_i \circ T \in X^*$. Le controimmagini degli insiemi di base sono debolmente aperte, quindi $T$ è continua.
2. Per $g \in Y^*$, $g(T x_n) = (g \circ T)(x_n) \to (g \circ T)(x) = g(T x)$.
3. $\lVert T^n x \rVert^2 = \sum_{k > n} x_k^2 \to 0$, quindi $T^n x \to 0$ in norma e debolmente. Ma $T^n e_{n+1} = e_1$ per ogni $n$, quindi il suo limite è $e_1$.
:::

::: solution exr:wtop-dirac-sequence
1. $|u(1/n) - u(0)| \le L/n$. Per $u(x) = \sqrt{x}$ la differenza è $1/\sqrt{n}$, che non è limitata da una costante per $1/n$. Quindi la velocità con cui $\delta_{1/n}(u) \to \delta_0(u)$ dipende da $u$.
2. $\eta_n(u) = \big( u(1/n) - u(0) \big) / (1/n) \to u'(0)$ per la definizione di derivata. Per $u(x) = \sqrt{x}$, $\eta_n(u) = \sqrt{n}$, che non converge. Quindi $(\eta_n)$ non ha limite debole\*.
3. Sia $N = \{ \frac1n, \frac2n, \dots, 1 \}$. Allora $\mu_n$ è concentrata su $N$ e $\lambda(N) = 0$. Per la @def:radn-total-variation con la partizione $\{ N, [0, 1] \setminus N \}$,
$$ |\mu_n - \lambda|([0, 1]) \ge |\mu_n(N) - \lambda(N)| + |\mu_n([0, 1] \setminus N) - \lambda([0, 1] \setminus N)| = 1 + 1 = 2 . $$
La disuguaglianza triangolare dà $\lVert \mu_n - \lambda \rVert \le 2$. La convergenza debole\* vale per la @prop:rmk-riemann-sums.
:::

::: solution exr:wtop-plane-balls
La palla di $\lVert \cdot \rVert_1$ è un quadrato con vertici $\pm e_1$, $\pm e_2$. La palla di $\lVert \cdot \rVert_\infty$ è il quadrato con vertici $(\pm 1, \pm 1)$. In entrambi i casi i punti estremi sono i quattro vertici: un punto interno o un punto all'interno di un lato è il punto medio di un segmento contenuto nella palla. La palla di $\lVert \cdot \rVert_2$ è il disco, e ogni punto della circonferenza è estremo. Se $u = \frac12 (y + z)$ con $\lVert y \rVert, \lVert z \rVert \le 1$ e $\lVert u \rVert = 1$, la legge del parallelogramma dà $\lVert y - z \rVert^2 = 2 \lVert y \rVert^2 + 2 \lVert z \rVert^2 - 4 \lVert u \rVert^2 \le 0$, quindi $y = z$. Ogni quadrato è l'inviluppo convesso dei suoi vertici, e ogni punto del disco appartiene a una corda che congiunge due punti della circonferenza.
:::

::: solution exr:wtop-norms
1. Poiché $x_n \rightharpoonup x$, si ha $\langle x_n, x \rangle \to \langle x, x \rangle = \lVert x \rVert^2$. Quindi
$$ \lVert x_n - x \rVert^2 = \lVert x_n \rVert^2 - 2 \langle x_n, x \rangle + \lVert x \rVert^2 \to \lVert x \rVert^2 - 2 \lVert x \rVert^2 + \lVert x \rVert^2 = 0 . $$
2. Sia $y \in \ell^2$. Allora $\langle x_n, y \rangle = y_1 + t_n y_n$. Se $(t_n)$ è limitata, $t_n y_n \to 0$ e $x_n \rightharpoonup e_1$. Se $x_n \rightharpoonup e_1$, le norme $\lVert x_n \rVert = \sqrt{1 + t_n^2}$ sono limitate per la @prop:wtop-bounded. Quindi $x_n \rightharpoonup e_1$ esattamente quando $(t_n)$ è limitata. Sia $\lVert x_n \rVert \to 1$ sia $\lVert x_n - e_1 \rVert = |t_n| \to 0$ valgono esattamente per $t_n \to 0$, come prevede il punto 1.
3. Sia $f \in c_0^*$ dato da un elemento $a \in \ell^1$. Allora $f(x_n) = a_1 + a_n \to a_1 = f(e_1)$, quindi $x_n \rightharpoonup e_1$. Per $n \ge 2$, $\lVert x_n \rVert_\infty = 1$. Ma $\lVert x_n - e_1 \rVert_\infty = \lVert e_n \rVert_\infty = 1$.
:::

::: solution exr:wtop-ball-c
1. Sia $\lVert x \rVert_\infty \le 1$. Se $|x_N| < 1$ per qualche $N$, poni $\varepsilon = 1 - |x_N|$. Allora $x \pm \varepsilon e_N$ appartengono a $\overline{B}_c$ e hanno punto medio $x$, quindi $x$ non è estremo. Se $|x_k| = 1$ per ogni $k$, allora $|x_k - x_m|$ vale $0$ oppure $2$, e $x$ è una successione di Cauchy, quindi $x_k = x_m$ per ogni $k$ e $m$ abbastanza grandi. Viceversa, sia $x_k \in \{ -1, 1 \}$ per ogni $k$, e sia $x = \frac12 (y + z)$ nella palla. Allora $|y_k|, |z_k| \le 1$ e $\frac12 (y_k + z_k) = x_k = \pm 1$ dà $y_k = z_k = x_k$. Quindi $x$ è estremo. Un isomorfismo isometrico manda i punti estremi della palla nei punti estremi della palla. La palla di $c$ ha punti estremi, come $(1, 1, \ldots)$, e quella di $c_0$ non ne ha (@prop:wtop-c0-not-dual).
2. Lo stesso ragionamento mostra che i punti estremi di $\overline{B}_{\ell^\infty}$ sono tutte le successioni con $x_k \in \{ -1, 1 \}$ per ogni $k$.
3. Sia $\lVert x \rVert_1 \le 1$. Se $\lVert x \rVert_1 < 1$, allora $x$ è il punto medio di $x \pm \varepsilon e_1$ con $\varepsilon = 1 - \lVert x \rVert_1$. Sia $\lVert x \rVert_1 = 1$, e siano $x_j \ne 0$ e $x_k \ne 0$ con $j \ne k$. Poni $\varepsilon = \min(|x_j|, |x_k|)$ e $d = \varepsilon (\operatorname{sign}(x_j) \, e_j - \operatorname{sign}(x_k) \, e_k)$. Allora $\lVert x + d \rVert_1 = \lVert x - d \rVert_1 = 1$, e $x$ è il punto medio di $x \pm d$. Quindi un punto estremo ha una sola coordinata diversa da $0$, ed è $\pm e_n$. Viceversa, sia $e_n = \frac12 (y + z)$ nella palla. Allora $y_n = z_n = 1$, quindi le altre coordinate di $y$ e $z$ sono $0$, e $y = z = e_n$. Lo stesso vale per $-e_n$. Un punto $x$ con un numero finito di coordinate diverse da $0$ e $\lVert x \rVert_1 \le 1$ è la combinazione convessa $\sum_k |x_k| \operatorname{sign}(x_k) \, e_k + (1 - \lVert x \rVert_1) \big( \frac12 e_1 + \frac12 (-e_1) \big)$ dei $\pm e_k$. Questi punti sono densi nella palla. Questo è coerente con il @thm:wtop-krein-milman, poiché la palla di $\ell^1 = c_0^*$ è compatta nella topologia debole\*, e la chiusura debole\* contiene la chiusura in norma.
:::

::: solution exr:wtop-not-norm
1. Integra per parti:
$$ \nu_n(u) = \frac{u(0) - u(1)}{2 \pi n} + \frac{1}{2 \pi n} \int_0^1 u'(x) \cos(2 \pi n x) \, dx , $$
quindi $|\nu_n(u)| \le (2 \lVert u \rVert_\infty + \lVert u' \rVert_\infty) / (2 \pi n) \to 0$.
2. Per la @prop:radn-density-parts, $|\nu_n|$ ha densità $|\sin(2 \pi n x)|$. La sostituzione $y = n x$ e il periodo $1$ danno $\int_0^1 |\sin(2 \pi n x)| \, dx = \int_0^1 |\sin(2 \pi y)| \, dy = 2 \int_0^{1/2} \sin(2 \pi y) \, dy = \frac{2}{\pi}$.
3. Sia $u \in C[0, 1]$ e $\varepsilon > 0$. Per il @thm:sw-weierstrass esiste un polinomio $p$ tale che $\lVert u - p \rVert_\infty < \varepsilon$. Allora $|\nu_n(u)| \le \lVert \nu_n \rVert \, \varepsilon + |\nu_n(p)| < \varepsilon + |\nu_n(p)|$, e $\nu_n(p) \to 0$ per il punto 1. Quindi $\nu_n \to 0$ debolmente. Un limite in norma sarebbe anche un limite debole, quindi sarebbe $0$. Ma $\lVert \nu_n \rVert = 2/\pi$.
:::

::: solution exr:wtop-sphere-l2
1. Per il @thm:hahn-norming, $\lVert x \rVert = \sup \{ |f(x)| : f \in X^*, \lVert f \rVert \le 1 \}$. Quindi $\overline{B}_X$ è l'intersezione degli insiemi debolmente chiusi $\{ x : |f(x)| \le 1 \}$ ed è debolmente chiusa. Contiene $S$, quindi contiene la chiusura debole di $S$. Viceversa, sia $\lVert x_0 \rVert < 1$ e sia $U = U(x_0; f_1, \dots, f_n; \varepsilon)$. Come nella Sezione 7.2, esiste $y \ne 0$ tale che $f_i(y) = 0$ per ogni $i$, quindi $x_0 + t y \in U$ per ogni $t \in \mathbb{R}$. La funzione $t \mapsto \lVert x_0 + t y \rVert$ è continua, vale meno di $1$ in $t = 0$ ed è almeno $t \lVert y \rVert - \lVert x_0 \rVert$. Quindi assume il valore $1$ per qualche $t > 0$ e $x_0 + t y \in U \cap S$. Dunque ogni intorno debole di $x_0$ incontra $S$ e la chiusura debole di $S$ è $\overline{B}_X$. Se $B_X$ fosse debolmente aperta, sarebbe un intorno debole di $0$ che non incontra $S$.
2. $\lVert x + t e_n \rVert^2 = \lVert x \rVert^2 + 2 t x_n + t^2$, quindi $t_n = -x_n + \sqrt{x_n^2 + 1 - \lVert x \rVert^2}$ è una radice positiva. Poiché $x_n \to 0$, si ha $t_n \to \sqrt{1 - \lVert x \rVert^2}$ e la successione $(t_n)$ è limitata. Per $y \in \ell^2$, $\langle t_n e_n, y \rangle = t_n y_n \to 0$. Quindi $x + t_n e_n \rightharpoonup x$.
3. Per il teorema di Schur, $x_n \to x$ in norma, quindi $\lVert x \rVert = \lim_n \lVert x_n \rVert = 1$. In $\ell^1$ i limiti deboli di successioni in $S$ appartengono a $S$, ma la chiusura debole di $S$ è tutta la palla. Quindi la chiusura debole di un insieme può essere più grande dell'insieme dei limiti deboli delle sue successioni. Per descriverla servono le reti.
:::

::: solution exr:wtop-direct-nearest
1. $\lVert (1, t) \rVert_\infty = \max(1, |t|) \ge 1$, con uguaglianza esattamente quando $|t| \le 1$. Quindi ogni punto $(1, t)$ con $|t| \le 1$ è il più vicino a $0$.
2. Sia $g(f) = \int_0^1 t f(t) \, dt$, un funzionale limitato su $L^1[0, 1]$ con $|g(f)| \le \lVert f \rVert_1$. Allora $A = \{ g = 1 \}$ è chiuso e convesso. Se $f \in A$, allora $1 = g(f) \le \int_0^1 t |f(t)| \, dt \le \lVert f \rVert_1$. L'uguaglianza nell'ultimo passaggio impone $\int_0^1 (1 - t) |f(t)| \, dt = 0$, quindi $f = 0$ quasi ovunque, e questo è falso per $f \in A$. Quindi ogni punto di $A$ ha norma maggiore di $1$. Sia $f_m = a_m m \mathbb{1}_{[1 - 1/m, 1]}$, con $a_m = (1 - \frac{1}{2m})^{-1}$. Allora $g(f_m) = a_m (1 - \frac{1}{2m}) = 1$, e $\lVert f_m \rVert_1 = a_m \to 1$. Quindi la distanza è $1$.
3. Sia $g(x) = \sum_k (1 - 2^{-k}) x_k$ su $\ell^1$. Se $g(x) = 1$, allora $1 \le \sum_k (1 - 2^{-k}) |x_k| < \lVert x \rVert_1$, poiché $x \ne 0$. I punti $e_k / (1 - 2^{-k})$ appartengono ad $A$, con norme tendenti a $1$. Quindi la distanza è $1$ e non è raggiunta. Né $L^1[0, 1]$ né $\ell^1$ è riflessivo, e la @prop:wtop-direct-method non si applica.
:::

::: solution exr:wtop-mazur
1. Sia $C_n = \overline{\operatorname{conv}} \{ x_n, x_{n+1}, \ldots \}$. È convessa e chiusa in norma, quindi è debolmente chiusa per la parte 1. Se $x \notin C_n$, il complementare di $C_n$ è un intorno debole di $x$, quindi contiene $x_m$ per ogni $m$ abbastanza grande, e questo è falso. Dunque $x \in C_n$, ed esiste $y_n \in \operatorname{conv} \{ x_n, x_{n+1}, \ldots \}$ con $\lVert y_n - x \rVert < \frac1n$.
2. Sia $|u_n| \le M$. Per il @thm:rmk-dual ogni $f \in C[0, 1]^*$ è della forma $f(u) = \int u \, d\nu$ per una misura di Radon con segno $\nu = \nu^+ - \nu^-$. La costante $M$ è integrabile rispetto alle misure finite $\nu^\pm$, quindi per la convergenza dominata si ha $\int u_n \, d\nu^\pm \to 0$. Dunque $f(u_n) \to 0$.
3. Le funzioni a tenda $u_n$ sono nulle fuori da $[\frac{1}{n+1}, \frac1n]$, e questi intervalli si incontrano solo agli estremi, dove le tende sono nulle. Dunque $y_n = \frac1n (u_n + u_{n+1} + \dots + u_{2n-1})$ ha $\lVert y_n \rVert_\infty = \frac1n \to 0$. Per la parte 2, $u_n \rightharpoonup 0$, e $y_n$ è una combinazione convessa di $u_n, u_{n+1}, \ldots$.
4. Ogni insieme $\{ \varphi \le c \}$ è convesso e chiuso in norma, quindi è debolmente chiuso per il @thm:wtop-mazur. Sia $x_n \rightharpoonup x$ e supponi che $\varphi(x) > c > \liminf_n \varphi(x_n)$ per qualche $c \in \mathbb{R}$. Infiniti $x_n$ appartengono a $\{ \varphi \le c \}$, e formano una sottosuccessione che tende debolmente a $x$, quindi $\varphi(x) \le c$, e questo è falso. Per $\varphi(x) = \sum_k k x_k^2$, ogni somma parziale $\varphi_N(x) = \sum_{k \le N} k x_k^2$ è convessa e continua, e $\varphi = \sup_N \varphi_N$, poiché i termini sono almeno $0$. Dunque $\varphi$ è convessa, e $\{ \varphi \le c \} = \bigcap_N \{ \varphi_N \le c \}$ è chiuso. I punti $e_n / \sqrt{n}$ tendono a $0$ in norma, e $\varphi(e_n / \sqrt{n}) = 1$ per ogni $n$, mentre $\varphi(0) = 0$. Dunque $\varphi$ non è continua in $0$, e il @cor:wtop-lower-semicontinuous non si applica. Se $x_n \rightharpoonup x$ e $\varphi(x_n) \le C$, allora $\varphi(x) \le \liminf_n \varphi(x_n) \le C$.
:::

::: solution exr:wtop-polar-compact
1. Sia $f \in U^\circ$. Se $\lVert x \rVert < r$, allora $x \in U$ e $|f(x)| \le 1$. Quindi $\lVert f \rVert \le 1/r$. Come nella Sezione 7.4, $U^\circ$ è chiuso nella topologia debole\*. È un sottoinsieme chiuso nella topologia debole\* di $\frac1r \overline{B}_{X^*}$, che è compatto nella topologia debole\* per il @thm:wtop-alaoglu, quindi è compatto nella topologia debole\*.
2. Per ogni $x$, l'applicazione $f \mapsto f(x)$ è continua nella topologia debole\* sull'insieme compatto $C$, quindi $\sup_{f \in C} |f(x)| < \infty$. Per il @thm:baire-uniform-boundedness, $\sup_{f \in C} \lVert f \rVert < \infty$.
3. Sia $M$ lo spazio generato da $x_1, \dots, x_n$. Ha dimensione finita, quindi è chiuso (@cor:nsp-finite-dim), e $M \ne X$. Prendi $x \notin M$. Per il @cor:hahn-closed-convex esiste $f \in X^*$ con $\sup_M f < f(x)$. Poiché $M$ è un sottospazio, $f = 0$ su $M$. Quindi $t f$ appartiene al polare di $\{ x_1, \dots, x_n \}$ per ogni $t \in \mathbb{R}$. L'applicazione $g \mapsto g(x)$, continua nella topologia debole\*, assume i valori $t f(x)$ sul polare, e non sono limitati. Quindi il polare non è compatto nella topologia debole\*.
4. $X^*$ è uno spazio di Banach (@prop:bop-dual-complete). Per il @thm:wtop-reflexive-ball applicato a $X^*$, la sua palla è debolmente compatta esattamente quando $X^*$ è riflessivo. Per il @thm:refl-dual-reflexive, questo vale esattamente quando $X$ è riflessivo.
:::

::: solution exr:wtop-sequential
1. Ogni termine della serie è al più $2^{-k} \cdot 2$, quindi $d$ è finita. È simmetrica e soddisfa la disuguaglianza triangolare, termine a termine. Se $d(f, g) = 0$, allora $f = g$ sull'insieme denso dei $x_k$ in $\overline{B}_X$, quindi $f = g$ su $\overline{B}_X$ per continuità, e su $X$ per linearità.
2. Fissa $g$. Ogni somma finita $\sum_{k \le N} 2^{-k} |f(x_k) - g(x_k)|$ è debolmente\* continua in $f$, e il resto della serie è al più $2^{1-N}$. Quindi $f \mapsto d(f, g)$ è un limite uniforme di funzioni debolmente\* continue, ed è debolmente\* continua. Quindi ogni palla rispetto a $d$ è debolmente\* aperta, e l'applicazione identità è continua. Il suo dominio è compatto per il @thm:wtop-alaoglu, e la sua immagine è uno spazio metrico, quindi di Hausdorff. Per il @thm:tcpt-homeomorphism è un omeomorfismo.
3. Una successione limitata sta in un insieme $r \overline{B}_{X^*}$, che è l'immagine di $\overline{B}_{X^*}$ tramite l'omeomorfismo debole\* $f \mapsto r f$. Quindi sta in uno spazio metrico compatto, e il @thm:cpt-sequential-equivalence dà una sottosuccessione convergente.
:::

::: solution exr:wtop-minkowski
1. Il caso $n = 1$ è un segmento, l'inviluppo convesso dei suoi due estremi. Sia $n \ge 2$ e $p \in A$. Se $p$ sta sul bordo di $A$, scegli $q_j \notin A$ con $q_j \to p$. Per il @thm:hahn-separation-strict esistono funzionali lineari $\psi_j$ di norma $1$ con $\psi_j(q_j) > \max_A \psi_j$. Una sottosuccessione di $(\psi_j)$ tende a qualche $\psi$ di norma $1$, e $\psi(p) \ge \max_A \psi$. La faccia $A_\psi$ è compatta e convessa e sta nell'iperpiano $\{ \psi = \psi(p) \}$, che è una copia di $\mathbb{R}^{n-1}$. Per induzione $p \in \operatorname{conv}(\operatorname{ext} A_\psi)$, e $\operatorname{ext} A_\psi \subseteq \operatorname{ext} A$, come nel passo 3 della dimostrazione del @thm:wtop-krein-milman. Se $p$ è un punto interno, una retta per $p$ interseca $A$ in un segmento i cui due estremi $a$, $b$ sono punti di bordo, e $p \in \operatorname{conv} \{ a, b \}$. Ognuno dei due punti $a$ e $b$ è una combinazione convessa di punti estremi.
2. I punti $(0, 0, \pm 1)$ e i punti della circonferenza diversi da $0$ sono estremi. Per un punto $c$ della circonferenza, il funzionale $\psi(x, y, z) = (c_1 - 1) x + c_2 y$ raggiunge il suo massimo su $A$ solo in $c$, quando $c \ne 0$. Ma $0$ è il punto medio di $(0, 0, 1)$ e $(0, 0, -1)$, quindi non è estremo, ed è limite di punti della circonferenza.
3. Sia $E$ lo spazio con la sua topologia, come nella dimostrazione del @thm:wtop-krein-milman, e sia $u \in \operatorname{ext} A \setminus F$. Gli insiemi di base delle Sezioni 7.2 e 7.4 con $\le$ al posto di $<$ sono intorni convessi chiusi di $0$. Poiché $F$ è chiuso, uno di essi, $V$, soddisfa $(u + V) \cap F = \emptyset$, e $V = -V$. Allora $u \notin F + V$: se $u = x + v$ con $x \in F$ e $v \in V$, allora $x = u - v \in u + V$. L'insieme $F$ è compatto, quindi è contenuto in un numero finito di insiemi $x_i + V$ con $x_i \in F$, $i = 1, \dots, m$. Sia $A_i$ la chiusura di $\operatorname{conv}(F \cap (x_i + V))$. È convesso e compatto, e $A_i \subseteq A \cap (x_i + V)$, poiché $x_i + V$ è chiuso e convesso. L'inviluppo convesso di $A_1 \cup \dots \cup A_m$ è l'immagine del compatto formato dai punti $(a_1, \dots, a_m, t_1, \dots, t_m)$ con $a_i \in A_i$, $t_i \ge 0$ e $\sum_i t_i = 1$ tramite l'applicazione continua che ha per valore $\sum_i t_i a_i$. Quindi è compatto, ed è chiuso. È convesso, contiene $F$ e sta in $A$, quindi è $A$. Quindi $u = \sum_i t_i a_i$ con $a_i \in A_i$. Poiché $u$ è estremo, $u = a_i$ per ogni $i$ con $t_i > 0$, per induzione sul numero di questi $i$. Quindi $u \in A_i \subseteq x_i + V \subseteq F + V$, e questo è assurdo.
:::

::: solution exr:wtop-not-metrizable
1. Sia $Q x = (f_1(x), \dots, f_n(x))$. Il nucleo di $Q$ contiene il nucleo di $f$, quindi $f = g \circ Q$ per una $g$ lineare su $Q(X) \subseteq \mathbb{R}^n$. Estendi $g$ linearmente a $\mathbb{R}^n$, quindi $g(y) = \sum_i c_i y_i$, e $f = \sum_i c_i f_i$.
2. Sia $f \in X^*$. L'insieme $\{ |f| < 1 \}$ è un intorno debole di $0$, quindi contiene una palla di raggio $\frac1m$ centrata in $0$, e contiene un insieme di base $U_m = U(0; f_{m, 1}, \dots, f_{m, k_m}; \varepsilon_m)$. Se $f_{m, i}(x) = 0$ per ogni $i$, allora $t x \in U_m$ per ogni $t \in \mathbb{R}$, quindi $|t f(x)| < 1$ per ogni $t$, e $f(x) = 0$. Per la parte 1, $f$ è una combinazione lineare delle $f_{m, i}$.
3. Quindi $X^*$ è l'unione degli spazi generati $F_m$ da $f_{m, 1}, \dots, f_{m, k_m}$. Ogni $F_m$ è chiuso (@cor:nsp-finite-dim), e $X^*$ è completo (@prop:bop-dual-complete). Per il @thm:baire-category qualche $F_m$ contiene una palla, e un sottospazio che contiene una palla è l'intero spazio. Quindi $X^*$ ha dimensione finita $d$. Se $g_1, \dots, g_d$ è una base, l'applicazione $x \mapsto (g_1(x), \dots, g_d(x))$ è iniettiva per il @cor:hahn-separates-points, quindi $X$ ha dimensione al più $d$. Questo contraddice l'ipotesi.
:::

::: solution exr:wtop-alaoglu-1940
1. Per la @prop:fil-image-ultrafilter, l'immagine di $\mathcal{U}$ è un ultrafiltro sull'intervallo compatto $I_x = [-\lVert x \rVert, \lVert x \rVert]$. Per il @thm:fil-compact-ultrafilters converge, e il limite è unico, poiché $I_x$ è di Hausdorff.
2. Ognuno degli insiemi $\{ g : |g(z) - f(z)| < \varepsilon \}$ per $z = x, y, x + y$ appartiene a $\mathcal{U}$, per la parte 1. La loro intersezione appartiene a $\mathcal{U}$, quindi contiene qualche $g$. Poiché $g$ è lineare, $|f(x + y) - f(x) - f(y)| < 3 \varepsilon$. Dunque $f$ è additiva, e con lo stesso ragionamento si ha $f(t x) = t f(x)$. Inoltre $|f(x)| \le \lVert x \rVert$, poiché $f(x) \in I_x$.
3. un insieme di base $V(f; x_1, \dots, x_n; \varepsilon)$ è l'intersezione di $n$ insiemi di $\mathcal{U}$, quindi appartiene a $\mathcal{U}$. Così $\mathcal{U}$ converge a $f$. Ogni ultrafiltro su $\overline{B}_{X^*}$ converge, e $\overline{B}_{X^*}$ è compatta per il @thm:fil-compact-ultrafilters. La dimostrazione usa gli ultrafiltri al posto del teorema di Tychonoff. Tutti e due si basano sull'assioma di scelta.
:::

::: solution exr:wtop-de-branges-1959
1. Come nella dimostrazione del @thm:wtop-de-branges, $|\mu|(K) = 1$, e per ogni $h \in \mathcal{A}$ con $\lVert h \rVert_\infty \le 1$ la misura $|\mu|$ è $0$ su $\{ h \ne r_h \}$. L'insieme $P$ di quella dimostrazione soddisfa $|\mu|(K \setminus P) = 0$, e ogni $h \in \mathcal{A}$ è costante su $P$, poiché un multiplo di $h$ ha norma al più $1$. Quindi nessun $h \in \mathcal{A}$ separa due punti di $P$, e $u$ è costante su $P$, con un valore $b$. Allora $\int u \, d\mu = b \, \mu(P) = b \int 1 \, d\mu = 0$, poiché $1 \in \mathcal{A}$.
2. L'applicazione $\nu \mapsto \int u \, d\nu$ è lineare e debolmente\* continua su $C(K)^*$. È $0$ su $\operatorname{ext} W$ per la parte 1, quindi è $0$ su $\operatorname{conv}(\operatorname{ext} W)$ e sulla sua chiusura debole\*, che è $W$ per il @thm:wtop-krein-milman.
3. Se $u \notin \overline{\mathcal{A}}$, la dimostrazione del @thm:wtop-de-branges dà un punto $\nu \in W$ con $\int u \, d\nu \ne 0$, in contraddizione con la parte 2. Quindi $\overline{\mathcal{A}}$ è l'insieme di tutte le funzioni $u \in C(K)$ che sono costanti su ogni insieme $\{ s : h(s) = h(t) \text{ per ogni } h \in \mathcal{A} \}$. Un limite uniforme di funzioni di questo tipo è ancora una funzione di questo tipo, quindi questo insieme è esattamente la chiusura. Se $\mathcal{A}$ separa i punti, questi insiemi sono punti singoli, e $\overline{\mathcal{A}} = C(K)$.
:::

::: solution exr:wtop-empirical-compute
1. Il programma dà questi valori, con le stime dell'@eq:wtop-geometric tra parentesi.

| $n$ | $c_1$ | $c_2$ | $c_3$ | $c_4$ | $c_5$ |
| --- | --- | --- | --- | --- | --- |
| $10^2$ | $0.01006$ $(0.01037)$ | $0.00923$ $(0.01948)$ | $0.01066$ $(0.01448)$ | $0.00944$ $(0.01135)$ | $0.01477$ $(0.04516)$ |
| $10^3$ | $0.00052$ $(0.00104)$ | $0.00058$ $(0.00195)$ | $0.00041$ $(0.00145)$ | $0.00041$ $(0.00114)$ | $0.00095$ $(0.00452)$ |
| $10^4$ | $0.00003$ $(0.00010)$ | $-0.00003$ $(0.00019)$ | $0.00012$ $(0.00014)$ | $0.00011$ $(0.00011)$ | $-0.00013$ $(0.00045)$ |

Ogni valore rispetta la sua stima, e le stime decrescono come $1/n$.
2. Incolla gli estremi di $[0, 1]$ formando una circonferenza. Per la @prop:wtop-sequential, ogni sottosuccessione delle misure empiriche ha una sua sottosuccessione che tende debolmente\* a una misura di probabilità $\mu$. I suoi integrali di $\cos(2 \pi k x)$ e $\sin(2 \pi k x)$ sono $0$ per $k \ge 1$, come per la misura di Lebesgue $\lambda$. I polinomi trigonometrici formano un'algebra che contiene le costanti e separa i punti della circonferenza, quindi sono densi nelle funzioni continue sulla circonferenza per il @thm:sw-stone-weierstrass. Dunque $\mu = \lambda$. Ogni sottosuccessione ha una sua sottosuccessione che tende a $\lambda$, quindi l'intera successione tende a $\lambda$ nella metrica della @prop:wtop-sequential.
3. L'orbita è $0, \frac25, \frac45, \frac15, \frac35$, con periodo $5$. I valori esatti sono $c_1 = c_2 = c_3 = c_4 = 0$ e $c_5 = 1$, poiché i punti $e^{2 \pi i k x_j}$ percorrono una volta ciascuno le radici quinte dell'unità, per $k = 1, \dots, 4$. Il programma stampa $0.00000$ per $c_1$ e $c_2$, $-0.00000$ per $c_3$ e $c_4$, dove l'arrotondamento lascia un piccolo valore negativo, e $1.00000$ per $c_5$. Le misure empiriche tendono a $\frac15 (\delta_0 + \delta_{1/5} + \delta_{2/5} + \delta_{3/5} + \delta_{4/5})$.
:::

::: solution exr:wtop-lean
```lean
import Mathlib.Analysis.Normed.Module.WeakDual

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]

example : IsCompact (WeakDual.toStrongDual ⁻¹' Metric.closedBall (0 : StrongDual ℝ E) 1) :=
  WeakDual.isCompact_closedBall (𝕜 := ℝ) 0 1
```

`WeakDual ℝ E` è il duale con la topologia debole\*, e `WeakDual.toStrongDual` è l'applicazione identità verso il duale con la norma. Quindi l'insieme è la palla unitaria chiusa del duale, vista nella topologia debole\*. Mathlib dimostra il teorema con il teorema di Tychonoff, come nella Sezione 7.5.
:::
