---
title: Soluzioni
source: content/N7-functional-analysis/06-lp-duals-reflexivity/solutions.md
source_hash: "e9069c34"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:refl-examples
1. Sia $f = \mathbf{1}_{[0, 1/2]}$. Allora $\lVert f \rVert_p = 2^{-1/p}$ e $|f|^{p - 1} \operatorname{sgn} f = f$. Quindi $u_f = 2^{(p - 1)/p} f = 2^{1/q} \mathbf{1}_{[0, 1/2]}$.
2. Qui $q = \frac43$, e $\lVert \varphi_g \rVert = \lVert g \rVert_{4/3} = \big( \int_0^1 t^{8/3} \, dt \big)^{3/4} = (\frac{3}{11})^{3/4}$. È raggiunta in $u_g \in L^4$, la funzione normante di $g$ come vettore di $L^{4/3}$. Poiché $q - 1 = \frac13$, si ha $u_g = t^{2/3} / (\frac{3}{11})^{1/4}$.
3. Una funzione con $\int |f|^p \, d\mu < \infty$ ha $f(a) = 0$, quindi $L^p(\mu) = \{ 0 \}$. Il suo duale è $\{ 0 \}$, e anche $L^q(\mu) = \{ 0 \}$. Quindi $g \mapsto \varphi_g$ è un'isometria e non c'è contraddizione.
:::

::: answer chk:refl-lp-dual
1. $\varphi = \varphi_g$ con $g = 1$ su $[0, \frac12]$ e $g = -2$ su $(\frac12, 1]$. Con $q = \frac32$, $\lVert \varphi \rVert = \lVert g \rVert_{3/2} = \big( \frac12 + \frac12 \cdot 2^{3/2} \big)^{2/3} = \big( \frac{1 + 2 \sqrt2}{2} \big)^{2/3}$.
2. Quando diciamo che $\mathbf{1}_A \in L^p$ per ogni $A$, che la convergenza uniforme delle $s_k$ implica la convergenza in $L^p$, che $\int_{E_n} |g|^q \le n^q \mu(E_n)$ è finito e che si può applicare il teorema di Radon-Nikodym.
3. Per $A = [0, x]$, $F(x) = \nu(A) = \int_0^{1/2} \min(t, x) \, dt$. Questa vale $\frac{x}{2} - \frac{x^2}{2}$ per $x \le \frac12$ e $\frac18$ per $x \ge \frac12$. Quindi $g(s) = \frac12 - s$ su $[0, \frac12]$ e $g = 0$ su $(\frac12, 1]$. Con $q = \frac32$, $\lVert \varphi \rVert = \big( \int_0^{1/2} (\frac12 - s)^{3/2} \, ds \big)^{2/3} = \big( \frac25 \cdot 2^{-5/2} \big)^{2/3} = \frac{1}{2 \cdot 5^{2/3}} \approx 0.171$.
:::

::: answer chk:refl-l1-dual
1. $a_n(t) = \frac{1}{2n} \to 0$, quindi $\Lambda(t) = 0$. $a_n(\mathbf{1}_{[0, 1/2]}) = 1$ per $n \ge 2$, quindi $\Lambda = 1$. $\mathbf{1}_{\mathbb{Q} \cap [0, 1]} = 0$ quasi ovunque, quindi $\Lambda = 0$.
2. Il duale di $\ell^p$ è $\ell^q$ per $1 < p < \infty$, e il duale di $\ell^1$ è $\ell^\infty$, come nel @thm:bop-dual-ellp e nel @thm:bop-dual-ell1. La misura di conteggio su $\mathbb{N}$ è σ-finita.
3. Per $n \ge 1/c$, $a_n(f) = a_n(g)$. Quindi $a(f) - a(g)$ ha solo un numero finito di termini $\ne 0$, e il suo $\limsup$ e il suo $\liminf$ sono $0$. Per il @thm:hahn-banach-limit-exists, $L(a(f) - a(g)) = 0$.
:::

::: answer chk:refl-reflexive
1. No. $c_{00}$ non è completo, e uno spazio riflessivo è completo. Direttamente: $c_{00}^*$ è $\ell^1$, e $c_{00}^{**}$ è $\ell^\infty$, come per $c_0$. La successione $\mathbf{1}$ non appartiene a $J(c_{00})$.
2. $b = e_1 + e_2$, poiché $\sum_k a_k b_k = a_1 + a_2$. Sì: $b \in c_0$, ed è $J(e_1 + e_2)$.
3. No. Il duale $c^*$ è isometrico a $\ell^1$ per l'@exr:bop-dual-c, ed è separabile. Quindi il lemma non si applica. Lo spazio $c$ non è riflessivo per il @chk:refl-properties.
:::

::: answer chk:refl-milman-pettis
1. $x = s_n = e_1 + \dots + e_n$. Allora $\lVert s_n \rVert_\infty = 1 = \lVert \Phi \rVert$ e $\varphi_{e_i}(s_n) = 1 = \Phi(\varphi_{e_i})$ per $i \le n$.
2. $\delta_X(1) = 0$. Per $x = (1, 0)$ e $y = (\frac12, \frac12)$, si ha $\lVert x \rVert_1 = \lVert y \rVert_1 = 1$, $\lVert x - y \rVert_1 = 1$ e $\lVert \frac12 (x + y) \rVert_1 = 1$.
3. Quando diciamo che $J(X)$ è chiuso in $X^{**}$: è vero perché $X$ è completo e $J$ conserva le norme. I vettori $J x_0$ distano da $\Phi$ al più $2 \varepsilon$ per ogni $\varepsilon$, quindi $\Phi$ appartiene alla chiusura di $J(X)$.
:::

::: answer chk:refl-properties
1. No. Lo spazio $c_0$ è un sottospazio chiuso di $c$ e non è riflessivo. Per il @thm:refl-subspace, $c$ non è riflessivo.
2. No. I vettori $(0, y)$ formano un sottospazio chiuso isometrico a $\ell^1$.
3. Per il teorema dell'inverso limitato, $\hat T(x + \ker T) = T x$ è un isomorfismo di $X / \ker T$ su $Y$. Il nucleo è chiuso, quindi $X / \ker T$ è riflessivo per il @cor:refl-quotient e $Y$ è riflessivo per la @prop:refl-isomorphic.
:::

::: answer chk:refl-attain
1. $\lVert \varphi_b \rVert = \lVert b \rVert_2 = \sqrt2$, e la norma è raggiunta in $u = b / \sqrt2$. La dimostrazione della @prop:refl-no-nearest dà $z = x_0 - \frac{\varphi_b(x_0)}{\varphi_b(u)} u = e_1 - \frac12 (e_1 + e_2) = (\frac12, -\frac12, 0, \ldots)$, alla distanza $\frac{1}{\sqrt2}$.
2. Sì. $|\int_0^1 t f(t) \, dt| \le \int_0^1 t \, dt \, \lVert f \rVert_\infty = \frac12 \lVert f \rVert_\infty$, e $f = 1$ dà $\frac12$.
3. $\varphi(t) = \frac18 - \frac38 = -\frac14$, quindi la distanza è $\frac14$ per l'@eq:refl-kernel-distance. Non è raggiunta, poiché $\varphi$ non raggiunge la sua norma.
:::

## Esercizi

::: solution exr:refl-norming-x
$\lVert f \rVert_3 = (\int_0^1 t^3)^{1/3} = 4^{-1/3}$, quindi $u_f = t^2 / \lVert f \rVert_3^2 = 4^{2/3} t^2$. Allora $\lVert u_f \rVert_{3/2}^{3/2} = 4 \int_0^1 t^3 = 1$ e $\int_0^1 t \cdot 4^{2/3} t^2 = 4^{2/3}/4 = 4^{-1/3}$. In $L^{3/2}$ l'esponente è $\frac32 - 1 = \frac12$, quindi la funzione normante di $u_f$ è $|u_f|^{1/2} / \lVert u_f \rVert_{3/2}^{1/2} = 4^{1/3} t = f / \lVert f \rVert_3$.
:::

::: solution exr:refl-c-attain
1. $|\psi(x)| \le \sum_k 2^{-k} |x_k| \le \lVert x \rVert_\infty$, e $\mathbf{1} \in c \subseteq \ell^\infty$ dà $\psi(\mathbf{1}) = 1$.
2. Su entrambi gli spazi $\lVert \psi \rVert = 1$ e $\psi(e_1) = \frac12$, quindi la distanza è $\frac12$ per l'@eq:refl-kernel-distance. Sia $z \in \ker \psi$ con $\lVert e_1 - z \rVert_\infty = \frac12$. Allora $u = 2 (e_1 - z)$ ha $\lVert u \rVert_\infty = 1$ e $\psi(u) = 1$, e questo impone $u_k = 1$ per ogni $k$. Dunque $z = e_1 - \frac12 \mathbf{1} = (\frac12, -\frac12, -\frac12, \ldots)$. In $c$ questo è l'unico punto più vicino. In $c_0$ non ce n'è nessuno, poiché $\mathbf{1} \notin c_0$.
3. Il teorema di James dice che uno spazio non riflessivo ha almeno un funzionale limitato che non raggiunge la sua norma. Non dice che nessun funzionale la raggiunge. Il punto 4 dà un funzionale su $c$ che non la raggiunge.
4. $|\chi(x)| \le \lVert x \rVert_\infty + |\lim x| \le 2 \lVert x \rVert_\infty$. Sia $x^{(n)}$ uguale a $1$ per $k \le n$ e a $-1$ per $k > n$. Allora $\chi(x^{(n)}) = (1 - 2^{-n}) - 2^{-n} + 1 = 2 - 2^{1 - n} \to 2$. Se $\lVert x \rVert_\infty \le 1$ e $\chi(x) = 2$, allora $\psi(x) = 1$ e $\lim x = -1$. Ma $\psi(x) = 1$ impone $x_k = 1$ per ogni $k$.
:::

::: solution exr:refl-finite-dim
Sia $e_1, \dots, e_n$ una base di $X$. Ogni funzionale lineare su $X$ è limitato (@cor:nsp-finite-dim), quindi $X^*$ è il duale algebrico, con base duale $e_1^*, \dots, e_n^*$. Dunque $\dim X^* = n$ e allo stesso modo $\dim X^{**} = n$. L'applicazione $J$ è lineare e conserva le norme (@prop:hahn-bidual-isometry), quindi è iniettiva. Un'applicazione lineare iniettiva tra spazi di dimensione finita uguale è suriettiva.
:::

::: solution exr:refl-l1-not-attained
1. $\lVert \varphi \rVert = \lVert t \rVert_\infty = 1$ per la @prop:refl-holder-norm. Supponi $\lVert f \rVert_1 \le 1$ e $\varphi(f) = 1$. Allora $\int (1 - t) |f| = \int |f| - \int t |f| \le 1 - \varphi(f) = 0$. Dunque $f = 0$ quasi ovunque, e $\varphi(f) = 0$, una contraddizione.
2. $\lVert \varphi \rVert = \lVert t \rVert_q = (q + 1)^{-1/q}$. Per la @prop:refl-holder-norm, il massimo è raggiunto nella funzione normante di $g(t) = t$ come vettore di $L^q$, $f = t^{q - 1} / \lVert t \rVert_q^{q - 1} = (q + 1)^{(q - 1)/q} t^{q - 1}$.
:::

::: solution exr:refl-functional-norms
Su $L^1$: $\lVert w \rVert_\infty = 1$, e la norma non è raggiunta, come nell'@exr:refl-l1-not-attained, poiché $|w| < 1$ su $(0, 1)$. Su $L^2$: $\lVert w \rVert_2 = 1/\sqrt2$, raggiunta in $\sqrt2 \cos(\pi t)$. Su $L^\infty$: $\lVert w \rVert_1 = \int_0^1 |\cos(\pi t)| \, dt = 2/\pi$, raggiunta in $\operatorname{sgn} w$, che vale $1$ su $[0, \frac12)$ e $-1$ su $(\frac12, 1]$. Su $C[0, 1]$: la norma è di nuovo $2/\pi$, per la parte 2 dell'@exr:bop-riesz-1909. Non è raggiunta: $\int f w = \int |w|$ con $|f| \le 1$ impone $f = \operatorname{sgn} w$ dove $w \ne 0$, e questa ha un salto in $\frac12$. Quindi $\varphi$ raggiunge la sua norma su $L^2$ e su $L^\infty$.
:::

::: solution exr:refl-half-line
1. Qui $\varphi = \varphi_g$ con $g(t) = e^{-t}$, e la misura di Lebesgue su $(0, \infty)$ è σ-finita. Per la @prop:refl-holder-norm, $\lVert \varphi \rVert = \lVert g \rVert_q = \big( \int_0^\infty e^{-q t} \, dt \big)^{1/q} = q^{-1/q}$. La norma è raggiunta in $u_g = e^{-(q - 1) t} / \lVert g \rVert_q^{q - 1} = q^{(q - 1)/q} e^{-(q - 1) t}$.
2. Su $L^1$ la norma è $\lVert g \rVert_\infty = 1$. Non è raggiunta: $\varphi(f) = 1$ con $\lVert f \rVert_1 \le 1$ dà $\int (1 - e^{-t}) |f| \le 0$, quindi $f = 0$. Su $L^\infty$ la norma è $\lVert g \rVert_1 = 1$, raggiunta in $f = 1$.
:::

::: solution exr:refl-bidual-c
1. L'applicazione $a \mapsto f_a$ è un isomorfismo isometrico di $\ell^1(\mathbb{N}_0)$ su $c^*$. Per il @thm:bop-dual-ell1, sull'insieme degli indici $\mathbb{N}_0$, ogni funzionale su $\ell^1(\mathbb{N}_0)$ è della forma $a \mapsto \sum_{k \ge 0} a_k b_k$ per un $b \in \ell^\infty(\mathbb{N}_0)$, con norma $\lVert b \rVert_\infty$. Componi le due applicazioni e ottieni la tesi.
2. $(J x)(f_a) = f_a(x) = a_0 \lim x + \sum_{k \ge 1} a_k x_k$. Quindi $b_0 = \lim x$ e $b_k = x_k$ per $k \ge 1$.
3. Per il punto 2, ogni $J x$ soddisfa $b_k = x_k \to \lim x = b_0$. Viceversa, se $b_k \to b_0$, allora $x = (b_1, b_2, \ldots) \in c$ ha $J x = b$. La successione $b = (0, 1, 1, \ldots)$ ha $b_k \to 1 \ne 0$, quindi sta fuori da $J(c)$. Dà il funzionale $f_a \mapsto \sum_{k \ge 1} a_k$. Dunque $c$ non è riflessivo.
4. Ogni $a \in \ell^1$ agisce su $c_0$ tramite $z \mapsto \sum_{k \ge 1} a_k z_k$. Allora $(T^* a)(x) = a_1 \lim x + \sum_{k \ge 1} a_{k + 1} (x_k - \lim x)$, quindi $T^* a = f_{a'}$ con $a'_0 = a_1 - \sum_{k \ge 2} a_k$ e $a'_k = a_{k + 1}$ per $k \ge 1$. Per $b \in \ell^\infty(\mathbb{N}_0)$,
$$ (T^{**} b)(a) = \sum_{k \ge 0} a'_k b_k = a_1 b_0 + \sum_{k \ge 2} a_k (b_{k - 1} - b_0) . $$
Quindi $T^{**} b = (b_0, b_1 - b_0, b_2 - b_0, \ldots)$, la formula di $T$ con $b_0$ al posto di $\lim x$. È suriettiva su $\ell^\infty$, con inversa $z \mapsto (z_1, z_2 + z_1, z_3 + z_1, \ldots)$. Per il punto 3, $b \in J(c)$ esattamente per $b_k \to b_0$, cioè quando $T^{**} b \in c_0$. Quindi $T^{**}$ manda $J(c)$ su $c_0$ e il resto di $c^{**}$ su $\ell^\infty \setminus c_0$. Questo insieme non è vuoto, dunque $J(c) \ne c^{**}$.
5. Sia $\beta \in J(c)$, quindi $\beta_k \to \beta_0$. Allora $\lVert b - \beta \rVert_\infty \ge \max \big( |\beta_0|, \lim_k |1 - \beta_k| \big) = \max(|\beta_0|, |1 - \beta_0|) \ge \frac12$, e $\beta = \frac12 \mathbf{1}$ dà $\frac12$. Per il punto 4, $T^{**} b = (0, 1, 1, \ldots)$. Ogni $z \in c_0$ ha $\lVert T^{**} b - z \rVert_\infty \ge \lim_k |1 - z_k| = 1$, e $z = 0$ dà $1$. Lo stesso ragionamento dà la distanza $1$ da $\mathbf{1}$ a $c_0$. Poiché $T^{**}$ manda $J(c)$ su $c_0$, si ha $1 = \operatorname{dist}(T^{**} b, c_0) \le \lVert T^{**} \rVert \operatorname{dist}(b, J(c)) = \frac12 \lVert T^{**} \rVert$. Quindi $T^{**}$ raddoppia questa distanza, e $\lVert T^{**} \rVert \ge 2$.
:::

::: solution exr:refl-l1-dual
1. Ogni $\mathbf{1}_A$ appartiene a $L^1$ e $\nu$ è additiva poiché $\varphi$ è lineare. Per $A_k$ disgiunti con unione $A$ e $B_n = A_1 \cup \dots \cup A_n$, si ha $\lVert \mathbf{1}_A - \mathbf{1}_{B_n} \rVert_1 = m(A \setminus B_n) \to 0$, quindi $\nu(B_n) \to \nu(A)$. Se $m(A) = 0$, allora $\mathbf{1}_A = 0$ in $L^1$ e $\nu(A) = 0$. Il teorema di Radon-Nikodym (@thm:radn-radon-nikodym) dà $g$.
2. Sia $c > \lVert \varphi \rVert$ e supponi che $B = \{ |g| > c \}$ abbia $m(B) > 0$. La funzione $f = m(B)^{-1} \mathbf{1}_B \operatorname{sgn} g$ soddisfa $\lVert f \rVert_1 = 1$. La parte 1 e la linearità danno $\varphi(f) = m(B)^{-1} \int_B |g| > c$, e questo è impossibile.
3. Per la parte 1 e la linearità, $\varphi(s) = \int s g$ per ogni funzione semplice $s$. Sia $\varphi$ sia $\varphi_g$ sono limitati, per la parte 2 e la disuguaglianza di Hölder, e le funzioni semplici sono dense in $L^1$ (@thm:lsp-dense). Quindi $\varphi = \varphi_g$. La parte 2 dà $\lVert g \rVert_\infty \le \lVert \varphi \rVert$, e la disuguaglianza di Hölder dà $\lVert \varphi \rVert \le \lVert g \rVert_\infty$.
4. Una funzione di Borel $f$ con $\int |f| \, d\mu = \sum_t |f(t)| < \infty$ è diversa da $0$ solo in un insieme al più numerabile di punti. Quindi la somma converge assolutamente e $|\varphi(f)| \le \sum_t |f(t)| = \lVert f \rVert_1$. L'unico insieme di misura $\mu$ nulla è $\varnothing$, quindi $L^\infty(\mu)$ è lo spazio delle funzioni di Borel limitate. Se $\varphi = \varphi_g$, allora $g(t) = \varphi_g(\mathbf{1}_{\{t\}}) = \varphi(\mathbf{1}_{\{t\}}) = \mathbf{1}_N(t)$ per ogni $t$. Quindi $g = \mathbf{1}_N$, che non è una funzione di Borel: una contraddizione.
:::

::: solution exr:refl-subspace
1. La restrizione $f \mapsto f|_M$ è lineare da $X^*$ a $M^*$, con $\lVert f|_M \rVert \le \lVert f \rVert$. Quindi $|\tilde\Phi(f)| \le \lVert \Phi \rVert \lVert f \rVert$. Poiché $X$ è riflessivo, $\tilde\Phi = J x$.
2. Se $x \notin M$, allora $\operatorname{dist}(x, M) > 0$ poiché $M$ è chiuso, e la @prop:hahn-distance dà $f \in M^0$ con $f(x) > 0$. Ma $f|_M = 0$, quindi $f(x) = \tilde\Phi(f) = \Phi(0) = 0$.
3. Sia $h \in M^*$ e sia $f \in X^*$ un'estensione di $h$ (@thm:hahn-norming). Allora $\Phi(h) = \Phi(f|_M) = \tilde\Phi(f) = f(x) = h(x)$, poiché $x \in M$. Quindi $\Phi = J_M x$.
:::

::: solution exr:refl-ell1-explicit
1. La disuguaglianza triangolare e $\lVert \varphi_x \rVert = \lVert x \rVert_1$ danno $\le$. Sia $\eta > 0$. Scegli $n$ tale che $\sum_{k > n} |x_k| < \eta$, e $b$ tale che $\lVert b \rVert_\infty \le 1$ e $\Psi(b) > \lVert \Psi \rVert - \eta$. Sia $b'_k = \operatorname{sgn} x_k$ per $k \le n$ e $b'_k = b_k$ per $k > n$. Allora $\lVert b' \rVert_\infty \le 1$, e $b' - b$ ha solo un numero finito di termini $\ne 0$, quindi $\Psi(b') = \Psi(b)$. Inoltre $\varphi_x(b') \ge \sum_{k \le n} |x_k| - \sum_{k > n} |x_k| \ge \lVert x \rVert_1 - 2 \eta$. Perciò $\Phi(b') \ge \lVert x \rVert_1 + \lVert \Psi \rVert - 3 \eta$.
2. Per $y \in \ell^1$, $\Phi - J y = \varphi_{x - y} + \Psi$ è la decomposizione di $\Phi - J y$. Per la parte 1, $\lVert \Phi - J y \rVert = \lVert x - y \rVert_1 + \lVert \Psi \rVert$. Questo è almeno $\lVert \Psi \rVert$, con uguaglianza esattamente quando $y = x$.
3. $\Phi(e_k) = 0$ per il @thm:hahn-banach-limit-exists, poiché $e_k \to 0$. Quindi $x = 0$ e $\Psi = \Phi$. Poiché $|\Phi(b)| \le \lVert b \rVert_\infty$ e $\Phi(\mathbf{1}) = 1$, si ha $\lVert \Phi - J x \rVert = \lVert \Phi \rVert = 1$, e per la parte 2 la distanza da $\Phi$ a $J(\ell^1)$ è $1$. Quindi $\Phi \notin J(\ell^1)$ e $\ell^1$ non è riflessivo.
4. $\lambda(A) = \sum_{k \in A} x_k + \Psi(\mathbf{1}_A)$. Il primo termine è numerabilmente additivo, poiché $x \in \ell^1$. Quindi $\lambda$ è numerabilmente additiva esattamente quando lo è $\lambda_\Psi(A) = \Psi(\mathbf{1}_A)$. Se $\Psi = 0$, lo è. Sia $\Psi \ne 0$. Le successioni con un numero finito di valori non nulli sono dense in $\ell^\infty$, quindi $\lambda_\Psi(A) \ne 0$ per qualche $A$. Ma $\lambda_\Psi(\{ k \}) = \Psi(e_k) = 0$ per ogni $k$. Se $\lambda_\Psi$ fosse numerabilmente additiva, allora $\lambda_\Psi(A) = \sum_{k \in A} \lambda_\Psi(\{ k \}) = 0$.
:::

::: solution exr:refl-compute
1. Con $K = 720$ angoli, `Modulus` ha dato $0.00524$, $0.04354$, $0.16694$ per $p = 3$ e $0.00098$, $0.01601$, $0.09072$ per $p = 4$. Per $p = 4$, i valori in $\varepsilon = \frac12$ e $\varepsilon = 1$ sono i numeri del @chk:bsp-convexity e dell'@ex:bsp-delta-numbers. La formula dà gli stessi numeri entro $2 \cdot 10^{-5}$. Per $p \ge 2$ la stima della dimostrazione della @prop:bsp-clarkson è il modulo del piano.
2. Per $p = \frac32$ il programma ha dato $0.01588$, $0.06712$, $0.17378$, e la stima con $q = 3$ dà $0.00524$, $0.04353$, $0.16694$. Il modulo è maggiore, e la stima non è ottimale per $p < 2$.
3. Il programma ha dato $\delta_X(1) \approx 0.0132$, $0.00131$ e $0.000131$. Il modulo tende a $0$ per $p \to 1$, all'incirca come $0.13 (p - 1)$. Per $\ell^1$ nel piano, $\delta_X(1) = 0$ per il @chk:refl-milman-pettis.
:::

::: solution exr:refl-lean
In Mathlib, `NormedSpace.inclusionInDoubleDualLi` è l'immersione canonica come isometria lineare. Per dimostrare che conserva la norma, Mathlib usa `exists_dual_vector''`, un funzionale normante come nel @thm:hahn-norming. Un'isometria lineare è iniettiva.

```lean
import Mathlib.Analysis.Normed.Module.DoubleDual

variable {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]

example (x : E) : ‖NormedSpace.inclusionInDoubleDual ℝ E x‖ = ‖x‖ :=
  (NormedSpace.inclusionInDoubleDualLi (E := E) ℝ).norm_map x

example : Function.Injective (NormedSpace.inclusionInDoubleDual ℝ E) :=
  (NormedSpace.inclusionInDoubleDualLi (E := E) ℝ).injective
```

Il codice è stato verificato con Lean 4.36.0 e Mathlib.
:::

::: solution exr:refl-hexagon
1. Il lato da $(1, 0)$ a $(\frac12, \frac{\sqrt3}{2})$ è il vettore $(-\frac12, \frac{\sqrt3}{2})$, che è un vertice dell'esagono. Quindi la sua norma è $1$, e gli altri lati si ottengono per simmetria.
2. Per $\varepsilon \le 1$ sia $x = (1, 0)$ e $y = x + \varepsilon (-\frac12, \frac{\sqrt3}{2})$. Entrambi appartengono a uno stesso lato, e anche il loro punto medio. Quindi $\lVert \frac12 (x + y) \rVert_H = 1$ e $\delta_X(\varepsilon) = 0$. Sia $\varepsilon > 1$. Le coppie $(x, y)$ della palla unitaria con $\lVert x - y \rVert_H \ge \varepsilon$ formano un insieme compatto, quindi l'estremo inferiore è raggiunto. Se fosse $0$, allora $\lVert x + y \rVert_H = 2$, e un funzionale normante $f$ di $\frac12 (x + y)$ soddisfa $f(x) = f(y) = 1$. Quindi il segmento da $x$ a $y$ sta nella retta $f = 1$ e sul bordo dell'esagono, quindi su un lato. Allora $\lVert x - y \rVert_H \le 1$, una contraddizione.
3. La norma $\lVert v \rVert_H$ è il prodotto scalare massimo di $v$ con i sei vettori di lunghezza $\frac{2}{\sqrt3}$ negli angoli $30^\circ, 90^\circ, \dots, 330^\circ$, cioè le normali esterne dei lati. Per $x - y = (\frac32, \frac{\sqrt3}{2})$ il massimo è a $30^\circ$ ed è $2$. Per $\frac12 (x + y) = (\frac14, -\frac{\sqrt3}{4})$ è $\frac12$. Quindi $\delta_X(2) \le \frac12$. In uno spazio strettamente convesso, $\lVert x \rVert, \lVert y \rVert \le 1$ e $\lVert x - y \rVert = 2$ impongono $y = -x$, quindi il punto medio è $0$ e $\delta_X(2) = 1$. L'esagono non è strettamente convesso.
4. Lo spazio è riflessivo, poiché la sua dimensione è finita (@exr:refl-finite-dim). Non è uniformemente convesso, per la parte 2.
:::

::: solution exr:refl-product
1. Sia $h_{(f, g)}(x, y) = f(x) + g(y)$. Allora $|h_{(f, g)}(x, y)| \le \max(\lVert f \rVert, \lVert g \rVert) (\lVert x \rVert + \lVert y \rVert)$. I vettori $(x, 0)$ e $(0, y)$ mostrano che $\lVert h_{(f, g)} \rVert \ge \lVert f \rVert$ e $\ge \lVert g \rVert$. Ogni $h \in (X \times Y)^*$ è $h_{(f, g)}$ con $f(x) = h(x, 0)$ e $g(y) = h(0, y)$.
2. Sia $\Phi \in (X \times Y)^{**}$. Per la parte 1, $f \mapsto \Phi(h_{(f, 0)})$ è un funzionale limitato su $X^*$, quindi è $J x$ per qualche $x \in X$. Allo stesso modo $g \mapsto \Phi(h_{(0, g)})$ è $J y$. Allora $\Phi(h_{(f, g)}) = f(x) + g(y) = h_{(f, g)}(x, y)$, quindi $\Phi$ è l'immagine di $(x, y)$ tramite l'immersione canonica.
3. $L^2[0, 1]$ e $\ell^3$ sono riflessivi (@prop:refl-ellp), quindi il loro prodotto è riflessivo per la parte 2. In $\ell^2 \times c_0$ i vettori $(0, y)$ formano un sottospazio chiuso isometrico a $c_0$. Per il @thm:refl-not-reflexive, la @prop:refl-isomorphic e il @thm:refl-subspace, $\ell^2 \times c_0$ non è riflessivo.
:::

::: solution exr:refl-kernel-l1
Per l'@exr:refl-l1-not-attained, $\lVert \varphi \rVert = 1$ e $\varphi$ non raggiunge la sua norma. Poiché $\varphi(x_0) = \frac12$, l'@eq:refl-kernel-distance dà la distanza $\frac12$, e per la @prop:refl-no-nearest nessun punto di $\ker \varphi$ la raggiunge. Sia $u_n = n \mathbf{1}_{[1 - 1/n, 1]}$, con $\lVert u_n \rVert_1 = 1$ e $\varphi(u_n) = 1 - \frac{1}{2n}$. Come nella dimostrazione della @prop:refl-no-nearest, $f_n = x_0 - c_n u_n$ con $c_n = \varphi(x_0) / \varphi(u_n) = \frac{n}{2n - 1}$ appartiene a $\ker \varphi$, e $\lVert x_0 - f_n \rVert_1 = c_n \to \frac12$.
:::

::: solution exr:refl-lp-dual-convex
1. $\varphi \big( \frac12 (f_n + f_m) \big) \to 1$ per $n, m \to \infty$, e $\lVert \frac12 (f_n + f_m) \rVert_p \ge \varphi \big( \frac12 (f_n + f_m) \big)$. Se $\lVert f_n - f_m \rVert_p \ge \varepsilon$ per $n, m$ abbastanza grandi, allora $\lVert \frac12 (f_n + f_m) \rVert_p \le 1 - \delta(\varepsilon)$, con $\delta(\varepsilon) > 0$ per la @prop:bsp-clarkson. Quindi $(f_n)$ è una successione di Cauchy. Il suo limite $f$ soddisfa $\lVert f \rVert_p \le 1$ e $\varphi(f) = 1$, dunque $\lVert f \rVert_p = 1$.
2. Per $a, b$ reali, la derivata di $t \mapsto |a + t b|^p$ è $p |a + t b|^{p - 1} \operatorname{sgn}(a + t b) \, b$. Per $|t| \le 1$ il suo valore assoluto è al più $p (|a| + |b|)^{p - 1} |b|$. La funzione $(|f| + |h|)^{p - 1} |h|$ è integrabile per la disuguaglianza di Hölder, poiché $(|f| + |h|)^{p - 1} \in L^q$. Per il teorema di Lagrange e la convergenza dominata, i rapporti incrementali di $\int |f + t h|^p$ convergono a $p \int |f|^{p - 1} \operatorname{sgn} f \, h$.
3. Sia $G(t) = \lVert f + t h \rVert_p$. Per il punto 2 e $G(0) = 1$, si ha $G'(0) = \int |f|^{p - 1} \operatorname{sgn} f \, h = \int u_f h$. La funzione $G(t) - 1 - t \varphi(h)$ è $\ge 0$ e vale $0$ in $t = 0$. Quindi la sua derivata in quel punto è $0$, e $\varphi(h) = \int u_f h$. Per un $\varphi \ne 0$ di norma qualsiasi, applica questo risultato a $\varphi / \lVert \varphi \rVert$. Nel ragionamento non serve che la misura sia σ-finita.
:::

::: solution exr:refl-helly
1. Con $x$ come nella condizione 1, $|\sum_i a_i c_i| = |(\sum_i a_i f_i)(x)| \le (M + \eta) \lVert \sum_i a_i f_i \rVert$. Sia $\eta \to 0$.
2. L'applicazione $T$ è suriettiva su $\mathbb{R}^n$: altrimenti qualche $a \ne 0$ sarebbe ortogonale a $T(X)$ e allora $\sum_i a_i f_i = 0$. Scegli $x_j$ con $T x_j = e_j$. L'insieme $U$ è convesso. Se $x$ sta nella palla aperta, allora anche $x + \sum_j t_j x_j$ ci sta per $t$ piccoli, e $T$ lo manda in $T x + t$. Quindi $U$ è aperto. Se $c \notin U$, allora il @thm:hahn-separation-open in $\mathbb{R}^n$ dà $a \ne 0$ con $\sum_i a_i u_i < \sum_i a_i c_i$ per $u \in U$. L'estremo superiore del primo membro su $U$ è $(M + \eta) \lVert \sum_i a_i f_i \rVert$. Con la condizione 2, $(M + \eta) \lVert \sum_i a_i f_i \rVert \le M \lVert \sum_i a_i f_i \rVert$, quindi $\sum_i a_i f_i = 0$ e $a = 0$ per l'indipendenza. Dunque $c \in U$.
3. Se tutti gli $f_i$ sono $0$, la condizione 2 dà $c = 0$ e $x = 0$ va bene. Altrimenti scegli una sottofamiglia indipendente massimale $f_{i_1}, \dots, f_{i_r}$ e scrivi $f_j = \sum_l \lambda_{j l} f_{i_l}$. La condizione 2 con $a = e_j - \sum_l \lambda_{j l} e_{i_l}$ dà $c_j = \sum_l \lambda_{j l} c_{i_l}$. Il vettore $x$ della parte 2 per la sottofamiglia soddisfa allora $f_j(x) = c_j$ per ogni $j$.
:::

::: solution exr:refl-milman-pettis-seq
1. Sia $\varepsilon > 0$ e $\delta = \delta_X(\varepsilon) > 0$. Per $m \ge n$ si ha $f_n(x_m) = \Phi(f_n) = f_n(x_n)$, quindi $\lVert \frac12 (x_n + x_m) \rVert \ge \Phi(f_n)$. I vettori $u = x_n / (1 + \frac1n)$ e $v = x_m / (1 + \frac1n)$ appartengono alla palla unitaria, e $\lVert \frac12 (u + v) \rVert \ge \Phi(f_n) / (1 + \frac1n)$. Per $n$ grande questo è $> 1 - \delta$, quindi $\lVert u - v \rVert < \varepsilon$ e $\lVert x_n - x_m \rVert < 2 \varepsilon$.
2. Ora $f_n(y_n) = \Phi(f_n) = f_n(x_n)$, quindi $\lVert \frac12 (x_n + y_n) \rVert \ge \Phi(f_n)$. Il ragionamento del punto 1 dà $\lVert x_n - y_n \rVert < 2 \varepsilon$ per $n$ grande. Dunque $y_n \to x$, e $f(x) = \lim_n f(y_n) = \Phi(f)$. Poiché $f$ era arbitraria, $\Phi = J x$. Un $\Phi \ne 0$ di qualsiasi norma è $\lVert \Phi \rVert$ volte uno di norma $1$, quindi $J$ è suriettiva.
:::

::: solution exr:refl-strict-not-enough
1. Sia $N(x) = (\sum_k 2^{-k} x_k^2)^{1/2}$. È la norma di un prodotto scalare pesato, e $N(x) \le (\sum_k 2^{-k})^{1/2} \lVert x \rVert_\infty = \lVert x \rVert_\infty$. Quindi $|||\cdot|||$ è una norma, con le due disuguaglianze.
2. Sia $|||x||| = |||y||| = 1$ e $|||x + y||| = 2$. Entrambe le disuguaglianze triangolari, per $\lVert \cdot \rVert_\infty$ e per $N$, devono essere uguaglianze. Per $N$, l'uguaglianza nella disuguaglianza di Cauchy-Schwarz dà $y = \lambda x$ con $\lambda \ge 0$, poiché $x \ne 0$. Allora $|||y||| = \lambda |||x|||$ dà $\lambda = 1$, quindi $x = y$.
3. Per il punto 1 l'identità è un isomorfismo di $(c_0, \lVert \cdot \rVert_\infty)$ su $(c_0, |||\cdot|||)$. Per il @thm:refl-not-reflexive e la @prop:refl-isomorphic, il nuovo spazio non è riflessivo. Per il @thm:refl-milman-pettis, non è uniformemente convesso.
:::

::: solution exr:refl-linfty-dual-hb
1. La costante $\frac12$ si trova alla distanza $\frac12$. Sia $f$ continua, sia $v = f(\frac12)$ e sia $\eta > 0$. Per continuità, $|1 - f| > |1 - v| - \eta$ su un intervallo a sinistra di $\frac12$, e $|f| > |v| - \eta$ su un intervallo a destra. Entrambi gli intervalli hanno misura positiva. Quindi $\lVert \mathbf{1}_{[0, 1/2]} - f \rVert_\infty \ge \max(|1 - v|, |v|) - \eta \ge \frac12 - \eta$.
2. Per la @prop:hahn-distance esiste $\Theta \in L^\infty[0, 1]^*$ con $\Theta = 0$ su $C[0, 1]$, $\lVert \Theta \rVert \le 1$ e $\Theta(\mathbf{1}_{[0, 1/2]}) = \frac12$.
3. Supponi che $\Theta = \varphi_h$. Allora $\int f h = 0$ per ogni $f$ continua. Ogni $\mathbf{1}_{[a, b]}$ è il limite punto per punto di funzioni continue $f_n$ con $|f_n| \le 1$. Per la convergenza dominata $\int_a^b h = 0$. Quindi $\int_0^x h = 0$ per ogni $x$, e $h = 0$ quasi ovunque per il @thm:ldiff-ftc. Allora $\varphi_h(\mathbf{1}_{[0, 1/2]}) = 0 \ne \frac12$.
4. $\lVert \Lambda - \varphi_h \rVert \le \lVert \Lambda \rVert + \lVert \varphi_h \rVert = 1 + \lVert h \rVert_1$, per la @prop:refl-linfty-dual e la @prop:refl-holder-norm. Sia $\eta > 0$ e scegli $c \in (0, 1)$ con $\int_0^c |h| < \eta$, per la convergenza dominata. Sia $f = \mathbf{1}_{[0, c]} - \mathbf{1}_{(c, 1]} \operatorname{sgn} h$, con $\lVert f \rVert_\infty \le 1$. Per $n > 1/c$, $a_n(f) = 1$, quindi $\Lambda(f) = 1$. Inoltre $\int f h = \int_0^c h - \int_c^1 |h| \le 2 \eta - \lVert h \rVert_1$. Quindi $(\Lambda - \varphi_h)(f) \ge 1 + \lVert h \rVert_1 - 2 \eta$. La distanza da $\Lambda$ all'immagine di $L^1$ è $1$, raggiunta solo per $h = 0$. Questo dimostra di nuovo la seconda affermazione della @prop:refl-linfty-dual.
:::

::: solution exr:refl-small-p
1. $\varphi$ è continua in $0$ e $\varphi(0) = 0$. Quindi esiste $r > 0$ tale che $|\varphi(f)| < 1$ ogni volta che $d(f) = d(f - 0) < r$.
2. La funzione $x \mapsto \int_0^x |f|^p$ è continua, per la convergenza dominata, e passa da $0$ a $d(f)$. Quindi un $s$ di questo tipo esiste. Poiché $\varphi(f \mathbf{1}_{[0, s]}) + \varphi(f \mathbf{1}_{(s, 1]}) = 1$, uno dei due termini è almeno $\frac12$, e il doppio della parte corrispondente è $f_1$. Il suo valore è $d(2 f \mathbf{1}_A) = 2^p \cdot \frac12 d(f) = 2^{p - 1} d(f)$.
3. Supponi $\varphi \ne 0$ e scegli $f$ con $\varphi(f) = 1$. Applica il punto 2 a $f_k / \varphi(f_k)$ più volte. Poiché $\varphi(f_k) \ge 1$, dividere per questo numero non aumenta $d$, quindi $\varphi(f_k) \ge 1$ e $d(f_k) \le 2^{k (p - 1)} d(f)$. Poiché $p < 1$, si ha $d(f_k) < r$ per $k$ abbastanza grande, in contraddizione con il punto 1. Una norma soddisfa $\lVert 2 f \rVert = 2 \lVert f \rVert$, ma $d(2 f) = 2^p d(f)$. Inoltre, uno spazio normato $\ne \{ 0 \}$ ha funzionali $\ne 0$ per il @thm:hahn-norming.
:::

::: solution exr:refl-riesz1910
1. Sia $c_i = |\Delta F_i|^{q - 1} \operatorname{sgn}(\Delta F_i) / (\Delta x_i)^{q - 1}$ e $f = \sum_i c_i \mathbf{1}_{(x_{i - 1}, x_i]}$. Poiché $\mathbf{1}_{(x_{i - 1}, x_i]} = \mathbf{1}_{[0, x_i]} - \mathbf{1}_{[0, x_{i - 1}]}$ quasi ovunque, $\varphi(f) = \sum_i c_i \Delta F_i = S$, la somma a sinistra. Con $(q - 1) p = q$, $\lVert f \rVert_p^p = \sum_i |c_i|^p \Delta x_i = S$. Quindi $S \le \lVert \varphi \rVert S^{1/p}$ e $S^{1/q} \le \lVert \varphi \rVert$.
2. Sia $(a_j, b_j)$ una famiglia di intervalli disgiunti in $[0, 1]$. Aggiungi gli intervalli rimasti scoperti per ottenere una partizione. La parte 1 maggiora la somma sugli intervalli scelti, poiché gli altri termini sono $\ge 0$. Con $q/p = q - 1$, la disuguaglianza di Hölder dà
$$ \sum_j |\Delta F_j| = \sum_j \frac{|\Delta F_j|}{(\Delta x_j)^{1/p}} (\Delta x_j)^{1/p} \le \lVert \varphi \rVert \Big( \sum_j (b_j - a_j) \Big)^{1/p} . $$
Quindi $F$ è assolutamente continua.
3. $F(0) = \varphi(0) = 0$, quindi $F(x) = \int_0^x g$ per il @thm:ldiff-ftc. Sulla partizione diadica di livello $n$, sia $D_n$ la funzione a gradini uguale a $\Delta F_i / \Delta x_i$, la media di $g$ sull'intervallo. In un punto di Lebesgue $x$ di $g$, l'intervallo diadico $I \ni x$ di lunghezza $2^{-n}$ è contenuto in $B(x, 2^{-n})$, quindi $|D_n(x) - g(x)|$ è al più il doppio della media di $|g - g(x)|$ su questa palla. Quindi $D_n \to g$ quasi ovunque. Per la parte 1, $\int |D_n|^q \le \lVert \varphi \rVert^q$ e il lemma di Fatou dà $\int |g|^q \le \lVert \varphi \rVert^q$.
4. $\varphi(\mathbf{1}_{[0, x]}) = F(x) = \int \mathbf{1}_{[0, x]} g$, quindi $\varphi = \varphi_g$ sulle funzioni a gradini. Entrambi sono limitati su $L^p$ e le funzioni a gradini sono dense (@thm:lsp-dense). Quindi $\varphi = \varphi_g$.
:::

::: solution exr:refl-james1951
1. Per una catena fissata, $x \mapsto (x_{k_i} - x_{k_{i + 1}})_i$ è lineare in $\mathbb{R}^{n - 1}$ e la norma euclidea del suo valore è una seminorma. Un estremo superiore di seminorme è una seminorma. Se $\lVert x \rVert = 0$, tutti gli $x_k$ sono uguali e $x = 0$ poiché $x_k \to 0$. La catena $k < m$ dà $|x_k - x_m| \le \lVert x \rVert$ e con $m \to \infty$ si ottiene $|x_k| \le \lVert x \rVert$. Ogni indice compare in al più due quadrati e $(s - t)^2 \le 2 s^2 + 2 t^2$. Quindi la somma è al più $4 \lVert x \rVert_2^2$.
2. Lungo una catena, $(s_n)_{k_i} - (s_n)_{k_{i + 1}}$ è $\ne 0$ solo dove la catena passa da $k_i \le n$ a $k_{i + 1} > n$, al più una volta, e allora vale $1$. La catena $(n, n + 1)$ dà $1$. Per $s_m - s_n = e_{n + 1} + \dots + e_m$ ci sono al più due passi di questo tipo e la catena $(n, n + 1, m + 1)$ ne ha due.
3. $\Phi$ è lineare e $|f(s_n)| \le \lVert f \rVert$ per la parte 2, quindi $\lVert \Phi \rVert \le 1$. Il funzionale coordinata $y \mapsto y_k$ è limitato per la parte 1. Se $\Phi = J x$, allora $x_k = \lim_n (s_n)_k = 1$ per ogni $k$ e $x$ non è una successione infinitesima.
4. Per la parte 2, $\lVert s_m - s_n \rVert = \sqrt2$ per $m \ne n$. Quindi nessuna sottosuccessione è una successione di Cauchy.
:::
