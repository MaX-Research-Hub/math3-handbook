---
title: Soluzioni
source: content/N10-dynamical-systems/10-chaos/solutions.md
source_hash: "aa98668a"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:chao-definition
1. No. È transitiva, poiché ogni orbita è densa (@thm:orb-irrational-rotation), ma non ha punti periodici ed è un'isometria, quindi non ha dipendenza sensibile.
2. $T \circ T$ ha quattro tratti, ognuno mandato su $[0, 1]$ con pendenza $\pm 4$, quindi ha un punto fisso in ognuno: $0$, $\frac25$, $\frac23$ e $\frac45$. I punti $\frac25$ e $\frac45$ formano un $2$-ciclo.
3. Alla dimostrazione serve, per ogni $x$, un'intera orbita periodica lontana da $x$, poiché confronta $p$ con $f^{m-k}(q)$ e non sappiamo quanto vale $m - k$. Due punti distinti della stessa orbita non bastano.
:::

::: answer chk:chao-entropy
1. Il massimo su $i < n + 1$ include il massimo su $i < n$. Quindi un insieme $(n, \varepsilon)$-separato è anche $(n + 1, \varepsilon)$-separato.
2. $h(f) = 0$, poiché $d(f(x), f(y)) \le d(x, y)$ dà $d_n = d$ (@exr:chao-rotation-entropy).
3. $\log 3$, e $\log(1 + \sqrt3) = 1.005$, il logaritmo della radice di Perron della matrice con righe $(1, 1, 1)$, $(1, 1, 1)$ e $(1, 1, 0)$, il cui polinomio caratteristico è $-x (x^2 - 2x - 2)$.
:::

::: answer chk:chao-interval-entropy
1. Le due applicazioni sono monotone, quindi $\ell(f^n) = 1$ e $h(f) = 0$ in tutti e due i casi.
2. $\ell(f^n) \le 3^n$, quindi $h(f) \le \log 3$.
3. Il $3$-ciclo attira quasi ogni orbita, ma l'entropia conta tutte le orbite. Da un punto di periodo $3$ seguono punti di tutti i periodi (@thm:logi-sharkovskii), e $3$ non è una potenza di $2$. Le orbite che non tendono al ciclo formano un insieme di Cantor, e sono loro a separarsi.
:::

::: answer chk:chao-lyapunov
1. $\lambda(p_\mu) = \log |f_\mu'(p_\mu)| = \log |2 - \mu|$, che è $0$ per $\mu = 1$ e $\mu = 3$.
2. $\log 3$ e $-\log 2$, per i vettori $(1, 0)$ e $(0, 1)$.
3. Gli esponenti che contano sono quelli sull'attrattore. Nella fase transitoria l'orbita lo raggiunge, così il punto iniziale non falsa la media.
:::

::: answer chk:chao-attractors
1. $\bigcap_n [-2^{-n}, 2^{-n}] = \{ 0 \}$. Per $f(x) = 2x/(1 + x^2)$, $f([-2, 2]) = [-1, 1]$ e $f([-1, 1]) = [-1, 1]$, quindi l'insieme attrattivo è $[-1, 1]$. Contiene il punto fisso repulsivo $0$ e i punti fissi attrattivi $\pm 1$.
2. Vedi l'@exr:chao-henon-basics: l'inversa è $(x, y) \mapsto (y/b, \, x - 1 + a y^2/b^2)$, e le due applicazioni sono continue.
3. Se $f(K)$ è contenuto nell'interno di $K$, allora $f$ manda un intorno di $K$ in $K$, e i punti dell'intorno si avvicinano all'insieme attrattivo. Per l'identità $f(K) = K$, e nessun punto esterno a $K$ si avvicina a $K$.
:::

::: answer chk:chao-shadowing
1. $\lambda u^u_k - e^u_k = \sum_{j \ge 0} \lambda^{-j} e^u_{k+j} - e^u_k = \sum_{j \ge 0} \lambda^{-(j+1)} e^u_{k+1+j} = u^u_{k+1}$, e $\lambda^{-1} u^s_k - e^s_k = -\sum_{j \ge 0} \lambda^{-j} e^s_{k-j} = u^s_{k+1}$.
2. $u^s_k = 0$ e $u^u_k = \delta/(\lambda - 1)$, quindi $\tilde x_k = \tilde y_k + \frac{\delta}{\lambda - 1} e_u$ e $|u_k| = 0.618\,\delta$.
3. Lungo $e_u$ l'applicazione moltiplica per $\lambda > 1$. In avanti, da un $u^u_0$ fissato, a ogni passo gli errori sono moltiplicati per $\lambda$ e crescono. All'indietro sono divisi per $\lambda$ e la serie converge.
:::

::: answer chk:chao-dimension
1. $1$ e $2$. I punti $1, \frac12, \ldots, \frac1k$ distano almeno $\varepsilon$ tra loro e richiedono $k$ intervalli, e $[0, \frac1k]$ ne richiede circa altri $k$. Quindi $N(\varepsilon) \approx 2k$ e $\log N / \log(1/\varepsilon) \to \frac12$.
2. $D_{KY} = 2 + 0.5/2 = 2.25$. Per l'applicazione del gatto $\lambda_1 + \lambda_2 = 0$, quindi $j = 2$ e $D_{KY} = 2$.
3. Le immagini ricoprono $[0, 1]$, quindi l'attrattore è $[0, 1]$, di dimensione $1 = \log 4 / \log 4$.
:::

## Esercizi

::: solution exr:chao-tripling-exponent
1. $E'(x) = 3$ in ogni punto, quindi ogni termine dell'@eq:chao-mean-log è $\log 3$.
2. $E$ triplica le distanze minori di $\frac16$. I $3^n \cdot 2$ punti $j/(2 \cdot 3^n)$ sono $(n, \frac16)$-separati, poiché una distanza di almeno $1/(2 \cdot 3^n)$ raggiunge $\frac16$ dopo al più $n - 1$ triplicazioni. Viceversa, per $\varepsilon \le \frac16$, due punti che distano meno di $\varepsilon 3^{1-n}$ restano a distanza minore di $\varepsilon$ per $n$ passi, quindi $r(n, \varepsilon) \le 3^{n-1}/\varepsilon + 1$. Quindi $h(E) = \log 3$.
:::

::: solution exr:chao-rotation-entropy
1. $|f^i(x) - f^i(y)| = 2^{-i} |x - y| \le |x - y|$, quindi $d_n = d$, e come nella @prop:chao-rotation $s(n, \varepsilon) = s(1, \varepsilon) \le 1/\varepsilon + 1$.
2. Lo stesso: $d(f^i x, f^i y) \le d(x, y)$ dà $d_n = d$.
:::

::: solution exr:chao-identity
1. Ogni punto è fisso, quindi i punti periodici sono densi. L'identità non è transitiva, poiché $f^n(U) = U$ non incontra un $V$ disgiunto, e $d_n = d$ esclude la dipendenza sensibile.
2. Ogni punto ha periodo $3$, quindi i punti periodici sono densi. Un piccolo arco $U$ ha per immagini $U$, $U + \frac13$ e $U + \frac23$, che non incontrano quasi nessuno dei piccoli archi aperti, quindi $R_{1/3}$ non è transitiva. È un'isometria, quindi non è sensibile.
3. Ha dipendenza sensibile per ogni $\delta$, poiché $|2^n x - 2^n y| = 2^n |x - y|$. Il suo unico punto periodico è $0$, e un'orbita diversa da $0$ non torna mai in un intervallo che ha lasciato, quindi le altre due condizioni non valgono.
:::

::: solution exr:chao-exponent-periodic
1. $T$ ha i punti fissi $0$ e $\frac23$, tutti e due con $|T'| = 2$ ed esponente $\log 2$. $L$ ha $0$ con $L'(0) = 4$, esponente $\log 4$, e $\frac34$ con $L'(\frac34) = -2$, esponente $\log 2$.
2. $p_\mu = 0.6875$ e $f_\mu'(p_\mu) = 2 - \mu = -1.2$, quindi $\lambda = \log 1.2 = 0.182 > 0$, e $p_\mu$ è repulsivo.
3. Un termine di ogni periodo dell'@eq:chao-mean-log è $\log |f_\mu'(\frac12)| = \log 0 = -\infty$.
:::

::: solution exr:chao-doubling-devaney
1. $D^n(x) = 2^n x \bmod 1$ è l'applicazione $x \mapsto 2^n x - j$ sull'arco, che ricopre $[0, 1]$.
2. Ogni aperto $U$ contiene un arco di questo tipo per $n$ abbastanza grande, quindi $D^n(U)$ è tutta la circonferenza e incontra ogni $V$. I punti periodici $k/(2^n - 1)$ sono densi per la @prop:orb-doubling-periodic, e la circonferenza è infinita, quindi il @thm:chao-banks dà la dipendenza sensibile.
3. Va bene $\delta = \frac14$: per un punto $y \ne x$ che dista meno di $\varepsilon$ da $x$ vale $d(D^n x, D^n y) = 2^n d(x, y)$ finché questo numero resta sotto $\frac14$, quindi per un certo $n$ la distanza arriva almeno a $\frac14$.
:::

::: solution exr:chao-tent-laps
1. $T^n$ è lineare con pendenza $\pm 2^n$ su ciascuno dei $2^n$ intervalli $[j 2^{-n}, (j + 1) 2^{-n}]$, e le pendenze si alternano di segno.
2. $f$ manda $[0, 1]$ in $[0, f(c)] \subseteq [0, c]$, dove $f$ cresce. Quindi $f^{n-1}$ cresce su $[0, f(c)]$, e $f^n = f^{n-1} \circ f$ ha gli stessi due tratti di $f$. Allora $h(f) = 0$ per il @thm:chao-misiurewicz-szlenk. Per $f_\mu$, $f_\mu(\frac12) = \mu/4 \le \frac12$ significa $\mu \le 2$.
3. La tabella inizia come $[0, 1] \mapsto 1$. Poiché $\frac12$ è interno e $f_4([0, \frac12]) = f_4([\frac12, 1]) = [0, 1]$, il passo 1 dà la tabella $[0, 1] \mapsto 2$. I passi 2 e 3 danno $[0, 1] \mapsto 4$ e $[0, 1] \mapsto 8$, quindi $\ell_1, \ell_2, \ell_3 = 2, 4, 8$.
:::

::: solution exr:chao-two-cycle-exponent
1. L'esponente di un $2$-ciclo è $\frac12 \log |(f^2)'(q_1)|$, e $(f^2)'(q_1) = 5 - (\mu - 1)^2 = 4 + 2\mu - \mu^2$.
2. Il moltiplicatore è $1$ per $\mu = 3$ e $-1$ per $\mu = 1 + \sqrt6$, quindi l'esponente è $0$ in quei valori. È $-\infty$ dove il moltiplicatore è $0$, cioè per $\mu = 1 + \sqrt5$.
3. Nella figura l'esponente scende da $0$ per $\mu = 3$ a una punta verso il basso in $3.236$ e risale a $0$ in $3.449$.
:::

::: solution exr:chao-middle-half
1. $f_1([0, 1]) \cup f_2([0, 1]) = [0, \frac14] \cup [\frac34, 1]$, il primo stadio, e $H$ manda il $k$-esimo stadio nel successivo. Quindi $H^k([0, 1])$ è il $k$-esimo stadio, e il suo limite $C_{1/4}$ è l'attrattore per il @thm:cmap-hutchinson.
2. Il $k$-esimo stadio è formato da $2^k$ intervalli di lunghezza $4^{-k}$, separati da lacune di lunghezza almeno $2 \cdot 4^{-k}$. Come nella @prop:chao-box-cantor, $2^{k-1} \le N(4^{-k}) \le 2^k$, e $\log 2^k / \log 4^k = \frac12$.
:::

::: solution exr:chao-kaplan-yorke
1. L'applicazione del gatto: $2$. L'applicazione di Hénon: $1 + 0.4195/1.6235 = 1.258$. Il sistema di Lorenz: $2 + 0.908/14.57 = 2.062$.
2. La somma parziale $S_j = \lambda_1 + \cdots + \lambda_j$ è almeno $0$, e $S_j + \lambda_{j+1} < 0$, quindi $0 \le S_j / |\lambda_{j+1}| < 1$.
3. $j = 1$, e $D_{KY} = 1 + \lambda_1/|\lambda_2|$ con $0 < \lambda_1 < |\lambda_2|$. Le aree si riducono al tasso $\lambda_1 + \lambda_2 < 0$, quindi l'attrattore ha area $0$.
:::

::: solution exr:chao-henon-basics
1. Da $X = 1 - a x^2 + y$ e $Y = b x$ ottieni $x = Y/b$ e $y = X - 1 + a Y^2/b^2$, quindi l'inversa esiste ed è continua.
2. $DH = \begin{pmatrix} -2ax & 1 \\ b & 0 \end{pmatrix}$ ha determinante $-b$. Il prodotto degli elementi diagonali di $R_1, \ldots, R_n$ è $|\det DH^n| = |b|^n$, quindi le due medie nell'@eq:chao-qr danno esattamente $\log |b|$.
3. $x = 1 - a x^2 + bx$ dà $1.4 x^2 + 0.7 x - 1 = 0$, quindi $x = 0.6314$ oppure $x = -1.1314$, con $y = 0.3x$: i punti $(0.6314, 0.1894)$ e $(-1.1314, -0.3394)$.
:::

::: solution exr:chao-lyapunov-compute
1. Da $(0, 0)$ dopo $1000$ passi il primo esponente è $0.4083, 0.4267, 0.4180, 0.4195$ per $n = 10^3, \ldots, 10^6$. Si stabilizza lentamente, come $n^{-1/2}$, la rapidità di una media di valori casuali. La somma differisce da $\log 0.3$ solo per l'arrotondamento, sotto $10^{-13}$, per l'@exr:chao-henon-basics.
2. Con $h = 0.01$ e $T = 1000$: $0.9053, -0.0008, -14.571$. Con $h = 0.005$: $0.9019, -0.0012, -14.567$ per $T = 1000$ e $0.9080, -0.0001, -14.5745$ per $T = 4000$. Solo la prima cifra decimale di $\lambda_1$ e due di $\lambda_3$ sono stabili. La somma è $-\frac{41}{3} = -13.6667$ con precisione $10^{-5}$ per $h = 0.005$ e $2 \cdot 10^{-4}$ per $h = 0.01$, molto meglio, poiché l'errore sulla somma dipende solo dal passo di Runge-Kutta.
3. $D_{KY} = 1.258$ per l'applicazione di Hénon e $2.062$ per il sistema di Lorenz. Il valore $1.23$ trovato con i quadretti è minore di $1.258$. I conteggi convergono lentamente al loro limite, e l'@eq:chao-kaplan-yorke è una congettura per questo attrattore.
:::

::: solution exr:chao-lean
```lean
import Mathlib.Analysis.Calculus.Deriv.Comp
import Mathlib.Analysis.Calculus.Deriv.Mul

/-- The map `x ↦ 2x` on the real line. -/
def dbl (x : ℝ) : ℝ := 2 * x

theorem dbl_hasDerivAt (x : ℝ) : HasDerivAt dbl 2 x := by
  show HasDerivAt (fun y : ℝ => 2 * y) 2 x
  simpa using (hasDerivAt_id' x).const_mul (2 : ℝ)

/-- At the fixed point `0`, by the chain rule along the orbit. -/
theorem dbl_iterate_hasDerivAt_zero (n : ℕ) : HasDerivAt dbl^[n] (2 ^ n) 0 :=
  HasDerivAt.iterate (hf := dbl_hasDerivAt 0) (hx := by simp [dbl]) (n := n)

theorem dbl_iterate (n : ℕ) : dbl^[n] = fun x => 2 ^ n * x := by
  induction n with
  | zero => funext x; simp
  | succ n ih =>
    funext x
    rw [Function.iterate_succ_apply', ih]
    simp only [dbl]
    ring

/-- At every point. -/
theorem dbl_iterate_hasDerivAt (n : ℕ) (x : ℝ) : HasDerivAt dbl^[n] (2 ^ n) x := by
  rw [dbl_iterate]
  simpa using (hasDerivAt_id' x).const_mul ((2 : ℝ) ^ n)
```

Il file è stato verificato rispetto a Mathlib. A `HasDerivAt.iterate` serve un punto fisso, poiché moltiplica la stessa derivata $n$ volte; negli altri punti è la formula per l'iterata a fare il lavoro.
:::

::: solution exr:chao-banks-finite
1. Ogni punto è periodico, e ogni insieme $\{ x \}$ è aperto. Poiché $f$ è un unico ciclo, qualche $f^n$ manda $x$ in un dato $y$, quindi $f$ è transitiva. Se $\varepsilon$ è minore della minima distanza tra due punti, l'unico $y$ con $d(x, y) < \varepsilon$ è $x$ stesso, quindi non c'è dipendenza sensibile. La dimostrazione si ferma al primo passo: $X$ è finito, e c'è una sola orbita periodica.
2. $|2^n x - 2^n y| = 2^n |x - y|$ cresce senza limite. L'applicazione $\log$ la coniuga a $u \mapsto u + \log 2$ su $\mathbb{R}$, un'isometria.
3. Sia $h \colon X \to Y$ una coniugazione da $f$ a $g$, e sia $\delta$ la costante di $f$. L'applicazione $h^{-1}$ è uniformemente continua, quindi esiste $\delta' > 0$ tale che $d(h^{-1} u, h^{-1} v) < \delta$ quando $d(u, v) < \delta'$. Per $u \in Y$ e $\varepsilon > 0$, scegli $\eta$ tale che $d(h x, h y) < \varepsilon$ quando $d(x, y) < \eta$. La sensibilità di $f$ in $x = h^{-1}(u)$ con $\eta$ dà $y$ e $n$, e allora $v = h(y)$ dista meno di $\varepsilon$ da $u$, con $d(g^n u, g^n v) \ge \delta'$.
:::

::: solution exr:chao-entropy-power
1. Fissa $m$ e scrivi $n = qm + r$ con $0 \le r < m$. Allora $a_n \le q a_m + a_r$ (con $a_0 = 0$), e $\limsup a_n/n \le a_m/m$. L'estremo inferiore su $m$ dà $\limsup a_n / n \le \inf a_m/m \le \liminf a_n/n$.
2. Scrivi $g = f^k$, con le metriche $d^g_n$ e $d^f_n$. Poiché $d^g_n \le d^f_{nk}$, un insieme $(n, \varepsilon)$-separato per $g$ è $(nk, \varepsilon)$-separato per $f$, quindi $h(g) \le k h(f)$. Viceversa, per continuità uniforme esiste $\eta$ tale che $d(f^i x, f^i y) < \varepsilon$ per $i < k$ quando $d(x, y) < \eta$. Allora un insieme $(n, \eta)$-ricoprente per $g$ è $(nk, \varepsilon)$-ricoprente per $f$. Con l'@eq:chao-r-s, $s_f(nk, 2\varepsilon) \le r_f(nk, \varepsilon) \le r_g(n, \eta) \le s_g(n, \eta)$, quindi $k h(f, 2\varepsilon) \le h(g, \eta) \le h(g)$.
3. $h(f_\mu^2) = 2 h(f_\mu)$ è un caso della parte 2, e $h(L^3) = 3 \log 2$.
:::

::: solution exr:chao-doubling-shadowing
1. Scegli i sollevamenti come nel @thm:chao-shadowing e poni $e_k = 0$ per $k \ge N$. Allora $2u_k - e_k = \sum_{j \ge 1} 2^{-j} e_{k+j} = u_{k+1}$, quindi $\tilde x_k = \tilde y_k + u_k$ soddisfa $\tilde x_{k+1} = 2 \tilde x_k$, e $|u_k| \le \delta \sum_{j \ge 0} 2^{-(j+1)} = \delta$.
2. Per una pseudo-orbita finita, l'orbita vera della parte 1 ha $|u_k| \le (1 - 2^{k-N}) \delta$, poiché $e_j = 0$ per $j \ge N$. Un punto che dista al più $2^{-N} \delta$ da $x_0$ si allontana dall'orbita di $x_0$ al più di $2^{k-N} \delta$ al passo $k \le N$. Quindi segue anche lui la pseudo-orbita a distanza $\delta$, e il punto non è unico. Per $k \ge 0$, due punti che seguono la stessa pseudo-orbita distano per sempre al più $2\delta < \frac14$, e $D$ raddoppia queste distanze, quindi coincidono.
3. Raddoppiare un numero binario in virgola mobile e scartare la parte intera è esatto. Quindi il programma calcola l'orbita vera del numero memorizzato, un razionale diadico, che raggiunge $0$ dopo tanti passi quante sono le sue cifre binarie. Questa orbita segue se stessa, e non è tipica.
:::

::: solution exr:chao-entropy-factor
1. Per $x \le \frac12$, $T(T x) = T(2x) = T(D x)$. Per $x \ge \frac12$, $T(T x) = T(2 - 2x) = T(2x - 1) = T(D x)$, poiché $T(1 - y) = T(y)$. L'applicazione $T$ è continua sulla circonferenza, dato che $T(0) = T(1)$, ed è suriettiva.
2. $h(T) \le h(D) = \log 2$ per il @thm:chao-entropy-conjugacy e l'@ex:chao-doubling-entropy.
3. $\pi(s) = \sum_i s_i 2^{-i-1}$ è continua, suriettiva, e $\pi \circ \sigma = D \circ \pi$, per l'@eq:orb-doubling-binary. Non è una coniugazione, poiché $\pi(0111\ldots) = \pi(1000\ldots)$.
:::

::: solution exr:chao-akm
1. Un ricoprimento di $X$ con insiemi di $\mathcal{U}_m$ e uno con insiemi di $\mathcal{U}_n$, riportati indietro con $f^m$, danno con le intersezioni un ricoprimento con insiemi di $\mathcal{U}_{m+n}$, quindi $N(\mathcal{U}_{m+n}) \le N(\mathcal{U}_m) N(\mathcal{U}_n)$. La parte 1 dell'@exr:chao-entropy-power vale per $\log N(\mathcal{U}_n)$.
2. Sia $\mathcal{U}$ un ricoprimento con aperti di diametro minore di $\varepsilon$. Due punti di un insieme $(n, \varepsilon)$-separato non stanno mai nello stesso insieme di $\mathcal{U}_n$, quindi $s(n, \varepsilon) \le N(\mathcal{U}_n)$. Viceversa, sia $\varepsilon$ un numero di Lebesgue di $\mathcal{U}$. Ogni palla rispetto a $d_n$ di raggio $\frac\varepsilon3$ centrata in un punto di un insieme $(n, \frac\varepsilon3)$-ricoprente sta in un insieme di $\mathcal{U}_n$, quindi $N(\mathcal{U}_n) \le r(n, \frac\varepsilon3)$. Il passaggio ai limiti dà $h(f) = h_{AKM}(f)$.
3. Una coniugazione $h$ manda i ricoprimenti aperti finiti di $X$ in quelli di $Y$, e $h(\mathcal{U}_n) = (h \mathcal{U})_n$.
:::

::: solution exr:chao-lorenz-paper
1. Sia $x_0, \ldots, x_{p-1}$ un ciclo. Per la regola della catena con le derivate laterali nei punti angolosi, $|(g^p)'| > 1$ dalle due parti di $x_0$, quindi i punti vicini si allontanano, e il ciclo è repulsivo. Ogni ciclo dell'applicazione di Lorenz è quindi repulsivo, il che suggerisce che le soluzioni sull'attrattore non sono periodiche, come sosteneva Lorenz.
2. Da $(1, 1, 1)$, la coordinata $x$ della soluzione di Eulero differisce da quella della soluzione di Runge-Kutta di più di $1$ già per $t = 0.23$, nella prima oscillazione rapida. Il metodo di Heun, del secondo ordine come quello di Lorenz, resta a distanza minore di $1$ fino a $t = 10.5$. Ogni passo produce un errore, e gli errori crescono come perturbazioni del punto iniziale, al tasso $\lambda_1$.
3. Una soluzione calcolata è una pseudo-orbita dell'applicazione al tempo $0.01$ con errori piccoli. Se valesse lo shadowing, sarebbe vicina a una soluzione vera, e la forma dell'attrattore sarebbe corretta. L'attrattore di Lorenz contiene l'equilibrio nell'origine e non è un insieme iperbolico, quindi il @thm:chao-shadowing e il lemma di Bowen non valgono direttamente.
:::
