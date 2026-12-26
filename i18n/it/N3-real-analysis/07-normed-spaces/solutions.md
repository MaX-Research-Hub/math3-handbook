---
title: Soluzioni
source: content/N3-real-analysis/07-normed-spaces/solutions.md
source_hash: "68dc1660"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:nsp-normed
1. La funzione $x - x^2$ è almeno $0$ su $[0, 1]$, con massimo $\tfrac14$ in $x = \tfrac12$. Quindi $\lVert f \rVert_\infty = \tfrac14$ e $\lVert f \rVert_1 = \tfrac12 - \tfrac13 = \tfrac16$.
2. La prima non è una norma, poiché $\lVert (0, 1) \rVert = 0$. La seconda è una norma: è $0$ solo quando $x_1 = x_2 = 0$, è omogenea e la disuguaglianza triangolare vale termine per termine.
3. Le successioni $x^{(n)} = (1, \tfrac12, \dots, \tfrac1n, 0, 0, \dots)$ appartengono a $c_{00}$, e $\lVert x^{(n)} - x \rVert_\infty = \tfrac{1}{n+1}$ per $x = (1/k)$. Quindi $x^{(n)} \to x$ in $\ell^\infty$ e $x$ non appartiene a $c_{00}$. Per il @thm:mtop-closure-limits, $x$ appartiene alla chiusura di $c_{00}$, dunque $c_{00}$ non è chiuso.
:::

::: answer chk:nsp-uniform
1. Per $x > 0$ la derivata $(1 - n x^2)/(1 + n x^2)^2$ si annulla in $x = 1/\sqrt n$ e $f_n$ è dispari. Quindi $\lVert f_n \rVert_\infty = f_n(1/\sqrt n) = 1/(2\sqrt n) \to 0$ e $f_n \to 0$ uniformemente su $\mathbb{R}$.
2. Converge uniformemente a $\gamma(t) = (t, 0)$, poiché $d_2(\gamma_n(t), \gamma(t)) = |\sin nt|/n \le 1/n$.
3. No. Per $m \ne n$ la gobba $f_n$ vale $1$ in $n + \tfrac12$, dove $f_m$ vale $0$. Quindi $\sup |f_n - f_m| = 1$.
:::

::: answer chk:nsp-banach
1. Sì. Se $f_n(0) = 0$ e $f_n \to f$ uniformemente, allora $f(0) = 0$. Quindi l'insieme è un sottospazio chiuso dello spazio di Banach $C[0, 1]$. Il secondo insieme non è un sottospazio: non contiene $0$.
2. Su $[-1, 1]$, $|x^k/k^2| \le 1/k^2 = M_k$, e $\sum M_k$ converge. La stima sulla coda dà $\lVert f - s_{10} \rVert_\infty \le \sum_{k > 10} 1/k^2 < \int_{10}^\infty dx/x^2 = \tfrac{1}{10}$. La coda è $\pi^2/6 - \sum_{k \le 10} 1/k^2 \approx 0.0952$, raggiunta in $x = 1$.
3. Sì. Le norme $\lVert x_k \rVert_1 = 2^{-k}$ hanno somma finita, e $\ell^1$ è completo. La somma parziale $s_n = (\tfrac12, \dots, 2^{-n}, 0, \dots)$ ha distanza $\sum_{k > n} 2^{-k} = 2^{-n}$ da $(2^{-k})$. Quindi la somma è la successione $(\tfrac12, \tfrac14, \tfrac18, \dots)$.
:::

::: answer chk:nsp-limits
1. In $C[0, 1]$, $\lVert x^n/n \rVert_\infty = 1/n \to 0$. In $C^1[0, 1]$ la successione non converge. Un limite $h$ rispetto a $\lVert \cdot \rVert_{C^1}$ è anche un limite uniforme, quindi $h = 0$. Ma $\lVert x^n/n \rVert_{C^1} \ge \lVert x^{n-1} \rVert_\infty = 1$.
2. In $x = 1$ il valore è $0$, e per $x < 1$ si ha $n x^n \to 0$. Quindi il limite è $0$. La derivata si annulla in $x = n/(n + 1)$ e $\lVert f_n \rVert_\infty = \big( n/(n + 1) \big)^{n+1} \to 1/e$. La convergenza non è uniforme. Ciononostante $\int_0^1 f_n = n/\big( (n + 1)(n + 2) \big) \to 0$. La convergenza uniforme è sufficiente perché il limite degli integrali coincida con l'integrale del limite, ma non è necessaria.
3. La griglia è $0, \tfrac12, 1$, con i valori $0, \tfrac14, 0$. Quindi $m = \tfrac14$. Entrambe le celle danno $(0 + \tfrac14 + \tfrac12)/2 = \tfrac38$, quindi $M = \tfrac38$. Il valore esatto è $\tfrac14$ e $M - m = \tfrac18 \le Lh/2 = \tfrac14$.
:::

::: answer chk:nsp-operators
1. Le somme di riga sono $3$ e $4$, quindi la norma è $4$. Il vettore $(1, 1)$ dà $|3 + 1| = 4$ nella seconda riga.
2. Con la norma del sup non è limitato: $f_n(x) = \sin(nx)$ ha $\lVert f_n \rVert_\infty \le 1$ e $f_n'(0) = n$. Con $\lVert \cdot \rVert_{C^1}$ è limitato, poiché $|f'(0)| \le \lVert f' \rVert_\infty \le \lVert f \rVert_{C^1}$.
3. Qui $T1 = x/2$ e $Tx = x \int_0^1 y^2 \, dy = x/3$. Quindi $T^k 1 = (x/2)(1/3)^{k-1}$ per $k \ge 1$. Per la @sec:nsp-operators, $\lVert T \rVert = \tfrac12$, quindi $\lVert T^k \rVert \le 2^{-k}$. La serie $\sum_k T^k$ converge assolutamente nello spazio di Banach $L(C[0, 1])$, quindi converge per il @thm:nsp-absolute-series.
:::

::: answer chk:nsp-finite-dim
1. Le costanti migliori sono $a = \tfrac13$ e $b = 1$. Il vettore $(1, 1, 1)$ dà l'uguaglianza a sinistra, e $(1, 0, 0)$ a destra.
2. Sì. Lo spazio ha base $1, x, x^2$, quindi è di dimensione finita, e si applica il @cor:nsp-finite-dim.
3. Prendi $x = e_1 = (1, 0, 0, \dots)$. Per $y \in Y$, il primo termine di $x - y$ è $1$, quindi $\lVert x - y \rVert_\infty \ge 1$.
:::

## Esercizi

::: solution exr:nsp-norms-practice
1. Per $f(x) = x^3 - x$: $|f|$ ha il massimo $2/(3\sqrt3) \approx 0.385$ in $x = 1/\sqrt3$, e $\lVert f \rVert_1 = \int_0^1 (x - x^3) \, dx = \tfrac14$. La derivata $3x^2 - 1$ ha estremo superiore $2$, quindi $\lVert f \rVert_{C^1} = 2 + 2/(3\sqrt3)$. Per $f(x) = \sin(\pi x)$: $\lVert f \rVert_\infty = 1$, $\lVert f \rVert_1 = 2/\pi$ e $\lVert f \rVert_{C^1} = 1 + \pi$.
2. $\lVert x \rVert_1 = 1$, $\lVert x \rVert_2 = (\sum 4^{-k})^{1/2} = 1/\sqrt3$ e $\lVert x \rVert_\infty = \tfrac12$.
3. La successione appartiene a $\ell^1$ per $p > 1$, a $\ell^2$ per $p > \tfrac12$, a $\ell^\infty$ per $p \ge 0$ e a $c_0$ per $p > 0$.
:::

::: solution exr:nsp-uniform-or-not
1. Il limite è $0$. Su $[0, 1]$, $\sup |x/n| = 1/n$ e la convergenza è uniforme. Su $\mathbb{R}$ il sup è infinito, quindi non lo è.
2. Il limite è $0$. Il valore in $x = 1/n$ è $\tfrac12$, quindi la convergenza non è uniforme su $[0, 1]$. Su $[1, 2]$ si ha $f_n(x) \le nx/(n^2 x^2) \le 1/n$ e la convergenza è uniforme.
3. Il limite è $|x|$ e $0 \le f_n(x) - |x| \le 1/n$ come nella dimostrazione della @prop:nsp-derivative-limit. La convergenza è uniforme.
4. Il limite è la circonferenza $(\cos t, \sin t)$ e la distanza è $1/n$ per ogni $t$. La convergenza è uniforme.
:::

::: solution exr:nsp-matrix-norms
1. Le somme di riga sono $3$ e $4$, quindi $\lVert A \rVert = 4$.
2. Per $\lVert x \rVert_1 \le 1$, $\lVert Ax \rVert_1 \le \sum_i \sum_j |a_{ij}| |x_j| = \sum_j |x_j| \sum_i |a_{ij}|$, che è al più la massima somma di colonna. Il versore $e_j$ di una colonna con la massima somma dà l'uguaglianza. Qui le somme di colonna sono $3$ e $4$, quindi $\lVert A \rVert = 4$.
3. La matrice $A^2$ ha righe $(3, -5)$ e $(5, 8)$. La sua massima somma di riga e la sua massima somma di colonna sono entrambe $13$, e $13 \le 16 = \lVert A \rVert^2$.
:::

::: solution exr:nsp-integral-operator-norm
1. Per $f = 1$, $Tf(x) = \int_a^b k(x, y) \, dy$, quindi $\lVert T1 \rVert_\infty$ è uguale alla stima della @sec:nsp-operators. La stima è al più $\lVert T \rVert$ e $\lVert T \rVert$ è al più la stima.
2. Qui $\int_0^1 |x - y| \, dy = \tfrac12 (x^2 + (1 - x)^2)$, che ha massimo $\tfrac12$ in $x = 0$ e $x = 1$. La funzione $f = -1$ dà $Tf(0) = \int_0^1 y \, dy = \tfrac12$. Quindi $\lVert T \rVert = \tfrac12$.
3. La funzione $f_\varepsilon$ è continua con $|f_\varepsilon| \le 1$. Poiché $k^2/(|k| + \varepsilon) = |k| - \varepsilon |k|/(|k| + \varepsilon) \ge |k| - \varepsilon$,
$$ Tf_\varepsilon(x_0) = \int_a^b \frac{k(x_0, y)^2}{|k(x_0, y)| + \varepsilon} \, dy \ge \int_a^b |k(x_0, y)| \, dy - \varepsilon (b - a) . $$
Quindi $\lVert T \rVert$ è almeno la stima meno $\varepsilon (b - a)$ per ogni $\varepsilon > 0$.
:::

::: solution exr:nsp-c0-closed
1. Le somme e i multipli di successioni che tendono a $0$ tendono a $0$, quindi $c_0$ è un sottospazio. Sia $x^{(n)} \in c_0$ che tende a $x$ in $\ell^\infty$ e sia $\varepsilon > 0$. Scegliamo $n$ tale che $\lVert x^{(n)} - x \rVert_\infty < \varepsilon/2$ e $K$ tale che $|x^{(n)}_k| < \varepsilon/2$ per $k \ge K$. Allora $|x_k| < \varepsilon$ per $k \ge K$, quindi $x \in c_0$. Per il @thm:cmpl-closed-subspace e il @thm:nsp-ck-banach, $c_0$ è uno spazio di Banach.
2. Sia $x \in c_0$ e sia $x^{(n)}$ la successione che conserva i primi $n$ termini di $x$ e sostituisce gli altri con $0$. Allora $\lVert x - x^{(n)} \rVert_\infty = \sup_{k > n} |x_k| \to 0$.
3. Dai punti 1 e 2 la chiusura di $c_{00}$ è contenuta in $c_0$ e contiene $c_0$. Per $x \in c_0$ si ha $|1 - x_k| \to 1$, quindi $\lVert (1, 1, \dots) - x \rVert_\infty \ge 1$. La successione nulla dà distanza $1$, quindi la distanza è $1$.
:::

::: solution exr:nsp-dini-fails
1. $K$ non compatto: $x^n$ su $[0, 1)$ decresce verso il limite continuo $0$, con estremo superiore $1$.
2. Le $f_n$ non continue: su $[0, 1]$ sia $f_n = 1$ su $(0, 1/n)$ e $0$ altrove. La successione decresce verso $0$, e ogni $f_n$ ha estremo superiore $1$.
3. Non monotona: su $[0, 1]$ sia $f_n$ la funzione a tenda di altezza $1$ su $[0, 2/n]$ con il vertice in $1/n$. Allora $f_n(0) = 0$, e $f_n(x) = 0$ per $n > 2/x$. Quindi $f_n \to 0$ puntualmente, e ogni $f_n$ ha estremo superiore $1$.
4. Il limite non continuo: $x^n$ su $[0, 1]$ decresce, e il suo limite presenta un salto in $1$. Un limite uniforme sarebbe continuo per il @thm:nsp-uniform-limit.
:::

::: solution exr:nsp-polynomials-incomplete
1. I polinomi $p_n$ convergono uniformemente a $e^x$ su $[0, 1]$, quindi formano una successione di Cauchy. Se $p_n \to p$ in $P$, allora $p = e^x$ su $[0, 1]$. Allora $p^{(k)} = e^x$ su $(0, 1)$ per ogni $k$, ma la derivata di ordine $\deg p + 1$ di $p$ è $0$.
2. I polinomi di grado al più $n$ formano un sottospazio di dimensione $n + 1$, con base $1, x, \dots, x^n$. È chiuso per il @cor:nsp-finite-dim.
3. L'applicazione è lineare. I polinomi $x^n$ hanno norma del sup $1$ su $[0, 1]$, e in $2$ valgono $2^n$. Quindi nessuna costante $M$ dà $|p(2)| \le M \lVert p \rVert_\infty$.
:::

::: solution exr:nsp-power-series-uniform
1. Su $[-1, 1]$, $|x^n/n^2| \le 1/n^2$, quindi si applica la @prop:nsp-m-test e la somma è continua.
2. Su $[-r, r]$, $|x^{n-1}/n| \le r^{n-1}$ e $\sum r^{n-1}$ converge. Applichiamo la @prop:nsp-m-test.
3. Su $[-r, r]$ le somme parziali della serie del punto 1 hanno derivate continue, che convergono uniformemente per il punto 2. Per il @thm:uniform-limit-derivative, $f$ è derivabile su $[-r, r]$ con la derivata indicata. Ogni $x \in (-1, 1)$ appartiene a un opportuno intervallo $[-r, r]$.
:::

::: solution exr:nsp-volterra
1. Per induzione: $|V^0 f| \le \lVert f \rVert_\infty$, e se $|V^k f(t)| \le \lVert f \rVert_\infty t^k/k!$, allora $|V^{k+1} f(x)| \le \int_0^x \lVert f \rVert_\infty t^k/k! \, dt = \lVert f \rVert_\infty x^{k+1}/(k + 1)!$. Prendiamo l'estremo superiore per $x \in [0, 1]$.
2. La costante $1$ dà $V1 = x$, quindi $\lVert V \rVert = 1$ e $\lVert \lambda V \rVert = |\lambda|$. Comunque $\sum_k \lVert \lambda^k V^k \rVert \le \sum_k |\lambda|^k/k! = e^{|\lambda|}$. Lo spazio $L(C[0, 1])$ è completo per il @thm:nsp-bounded-continuous, quindi la serie converge per il @thm:nsp-absolute-series.
3. Sia $S_n = \sum_{k \le n} \lambda^k V^k$. Allora $(I - \lambda V) S_n = S_n (I - \lambda V) = I - \lambda^{n+1} V^{n+1}$, e $\lVert \lambda^{n+1} V^{n+1} \rVert \le |\lambda|^{n+1}/(n + 1)! \to 0$. La composizione con un'applicazione limitata fissa è continua su $L(C[0, 1])$, per la disuguaglianza $\lVert ST \rVert \le \lVert S \rVert \, \lVert T \rVert$. Quindi $(I - \lambda V) S = S (I - \lambda V) = I$. Se $f - \lambda V f = g$, allora $f = S(I - \lambda V) f = Sg$. Viceversa $(I - \lambda V) S g = g$.
4. Qui $V^k 1 = x^k/k!$, quindi $f = \sum_k \lambda^k x^k/k! = e^{\lambda x}$. Verifica: $e^{\lambda x} - \lambda \int_0^x e^{\lambda t} \, dt = 1$.
:::

::: solution exr:nsp-lean
Le variabili dichiarano spazi normati reali $E$, $F$ e $G$.

```lean
variable {E F G : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E]
  [NormedAddCommGroup F] [NormedSpace ℝ F] [NormedAddCommGroup G] [NormedSpace ℝ G]

example (T : E →L[ℝ] F) (x : E) : ‖T x‖ ≤ ‖T‖ * ‖x‖ :=
  T.le_opNorm x

example (T : E →L[ℝ] F) {M : ℝ} (hM : 0 ≤ M) (h : ∀ x, ‖T x‖ ≤ M * ‖x‖) : ‖T‖ ≤ M :=
  T.opNorm_le_bound hM h

example (S : F →L[ℝ] G) (T : E →L[ℝ] F) : ‖S.comp T‖ ≤ ‖S‖ * ‖T‖ :=
  S.opNorm_comp_le T

example [CompleteSpace E] (x : ℕ → E) (h : Summable fun k => ‖x k‖) : Summable x :=
  h.of_norm
```
:::

::: solution exr:nsp-certified-sup-compute
1. Il pacchetto `examples/N3/supnorm` fa questo. I suoi test eseguono la griglia per $n = 1, 2, 5, 20$ e per $10$, $100$ e $1000$ celle. I test verificano che il massimo esatto stia in $[m, M]$ e che $M - m \le Lh/2$.
2. Per $n = 20$ il massimo è $0.017947\dots$ e $L = 41$. Uno scarto di $10^{-6}$ richiede $20.5$ milioni di valori sulla griglia, mentre la versione adattiva ne usa $54441$. Per $n = 1$ e $\tau = 10^{-3}$ i conteggi sono $1500$ e $209$. La versione adattiva suddivide le celle solo vicino alla cresta, dove la stima è vicina al valore massimo.
3. La funzione $s_n - f$ ha costante di Lipschitz $\sum_{k \le n} 1/k + \pi/2$. Il programma trova $0.3949341$, $0.1813230$ e $0.0951663$ per $n = 2, 5, 10$, con $73$, $161$ e $293$ valori. Questi numeri coincidono con le code $t_n$, come prevede l'@ex:nsp-cosine-series.
:::

::: solution exr:nsp-absolute-series
1. Scegli $n_1$ dalla condizione di Cauchy con $\varepsilon = \tfrac12$, poi ogni $n_{j+1} > n_j$ con $\varepsilon = 2^{-(j+1)}$.
2. Per il punto 1, $\lVert x_{n_{j+1}} - x_{n_j} \rVert < 2^{-j}$, quindi la serie converge assolutamente e per ipotesi converge. Le sue somme parziali sono $x_{n_{j+1}} - x_{n_1}$, dunque $(x_{n_j})$ converge.
3. Una successione di Cauchy con una sottosuccessione convergente converge allo stesso limite, per la @prop:cmpl-cauchy-bounded.
4. In $\ell^1$ sia $\sum \lVert x^{(j)} \rVert_1 = S$ finito. Per ogni $k$, $\sum_j |x^{(j)}_k| \le S$, quindi la somma $y_k = \sum_j x^{(j)}_k$ esiste. Per ogni $K$, $\sum_{k \le K} |y_k - \sum_{j \le n} x^{(j)}_k| \le \sum_{j > n} \lVert x^{(j)} \rVert_1$. Per $K \to \infty$ si ottiene $y \in \ell^1$ e le somme parziali tendono a $y$.
:::

::: solution exr:nsp-norms-induction
1. Su $Y$ le coordinate danno la norma $\lVert \cdot \rVert_1$ di dimensione $n - 1$. Per ipotesi è equivalente a $\lVert \cdot \rVert$ su $Y$, quindi $Y$ è completo come $\mathbb{R}^{n-1}$. Un sottospazio completo è chiuso per il @thm:cmpl-closed-subspace.
2. Se $\delta = 0$, ci sono punti di $Y$ arbitrariamente vicini a $e_n$, e $e_n$ appartiene all'insieme chiuso $Y$, il che è falso. Per $c \ne 0$, $\lVert y + c e_n \rVert = |c| \, \lVert e_n - (-y/c) \rVert \ge |c| \delta$.
3. Sia $x = y + c e_n$. Dal punto 2, $|c| \le \lVert x \rVert/\delta$, quindi $\lVert y \rVert \le \lVert x \rVert + |c| \, \lVert e_n \rVert \le (1 + \lVert e_n \rVert/\delta) \lVert x \rVert$. L'ipotesi dà un $a' > 0$ con $\lVert y \rVert \ge a' \lVert y \rVert_1$. Dunque $\lVert x \rVert_1 = \lVert y \rVert_1 + |c| \le \big( (1 + \lVert e_n \rVert/\delta)/a' + 1/\delta \big) \lVert x \rVert$.
:::

::: solution exr:nsp-dual-c0
1. La serie converge assolutamente, poiché $|\varphi_a(x)| \le \sum |a_k| |x_k| \le \lVert a \rVert_1 \lVert x \rVert_\infty$. Per l'altra disuguaglianza, la successione $s$ formata dai segni di $a_1, \dots, a_n$, seguita da zeri, ha $\lVert s \rVert_\infty \le 1$ e $\varphi_a(s) = \sum_{k \le n} |a_k|$.
2. Con la stessa $s$, $\varphi(s) = \sum_{k \le n} \pm a_k = \sum_{k \le n} |a_k| \le \lVert \varphi \rVert$. Per $n \to \infty$, si ha $a \in \ell^1$ e $\lVert a \rVert_1 \le \lVert \varphi \rVert$.
3. Le due applicazioni $\varphi$ e $\varphi_a$ coincidono su ogni $e_k$, e quindi su $c_{00}$ per linearità. Sono entrambe continue e $c_{00}$ è denso in $c_0$ per l'@exr:nsp-c0-closed. Quindi coincidono su $c_0$.
:::

::: solution exr:nsp-riesz-best
1. Sia $d$ la distanza e prendi $y_n \in Y$ con $\lVert v - y_n \rVert \to d$. Gli $y_n$ formano una successione limitata, e le palle chiuse di $Y$ sono compatte per il @cor:nsp-finite-dim. Una sottosuccessione converge a qualche $y_0 \in Y$ e $\lVert v - y_0 \rVert = d$. Allora la dimostrazione del lemma di Riesz con $\lVert v - y_0 \rVert = d$ dà $\lVert x - y \rVert \ge 1$.
2. L'insieme $Y$ è la controimmagine di $\{ 0 \}$ tramite un'applicazione continua, quindi è chiuso. Per $y \in Y$, $|\varphi(x)| = |\varphi(x - y)| \le \lVert \varphi \rVert \, \lVert x - y \rVert$, quindi la distanza è almeno $|\varphi(x)|/\lVert \varphi \rVert$. Viceversa, prendi $z$ con $\lVert z \rVert \le 1$ e $\varphi(z) > \lVert \varphi \rVert - \varepsilon$. Allora $y = x - (\varphi(x)/\varphi(z)) z$ appartiene a $Y$ e $\lVert x - y \rVert \le |\varphi(x)|/(\lVert \varphi \rVert - \varepsilon)$.
3. Per l'@exr:nsp-dual-c0, $\lVert \varphi \rVert = \sum 2^{-k} = 1$. Sia $x \in c_0$ con $\lVert x \rVert_\infty = 1$. Allora $|x_k| < 1$ per $k$ abbastanza grande, quindi $|\varphi(x)| \le \sum 2^{-k} |x_k| < 1$. Per il punto 2 la distanza da $x$ a $Y$ è minore di $1$.
:::

::: solution exr:nsp-power-series-trace
1. Sia $\varepsilon > 0$ e prendi $N$ tale che $|f_n(x) - f_m(x)| < \varepsilon$ per $m, n \ge N$ e $x \in (a, b)$. In $x = a$ la funzione $f_n - f_m$ è il limite dei suoi valori nei punti di $(a, b)$, quindi $|f_n(a) - f_m(a)| \le \varepsilon$. Lo stesso vale in $b$.
2. Le somme parziali sono polinomi, quindi il punto 1 mostra che sono uniformemente di Cauchy su $[-1, 1]$. Per la @prop:nsp-uniformly-cauchy convergono uniformemente su $[-1, 1]$. In particolare la serie converge in $1$ e in $-1$.
3. La serie $\sum 1/n$ diverge, quindi per il punto 2 la serie $\sum x^n/n$ non può convergere uniformemente su $(-1, 1)$. Il punto 1 su $[0, 1]$ mostra lo stesso per $[0, 1)$. Per $\sum (-1)^n x^n/n$ e $0 \le x \le 1$, i termini decrescono in modulo, e il @thm:alternating-series-test limita la coda dopo $n$ termini con $x^{n+1}/(n + 1) \le 1/(n + 1)$.
:::

::: solution exr:nsp-parallelogram
1. Espandi $\langle x \pm y, x \pm y \rangle$ e somma i due risultati.
2. In $\ell^1$, $\lVert e_1 + e_2 \rVert^2 + \lVert e_1 - e_2 \rVert^2 = 8$ e $2 \lVert e_1 \rVert^2 + 2 \lVert e_2 \rVert^2 = 4$. In $\ell^\infty$ il primo membro è $2$ e il secondo è $4$. In $C[0, 1]$ prendi $f$ e $g$ di norma del sup $1$, con $f = 0$ su $[\tfrac12, 1]$ e $g = 0$ su $[0, \tfrac12]$. Allora $\lVert f \pm g \rVert_\infty = 1$, e i due membri sono $2$ e $4$.
3. La forma dà $\tfrac14 \lVert 2x \rVert^2 = \lVert x \rVert^2$. È simmetrica poiché $\lVert x - y \rVert = \lVert y - x \rVert$.
4. La legge per $(x + y, z)$ dà $\lVert x + z + y \rVert^2 + \lVert x - z + y \rVert^2 = 2 \lVert x + y \rVert^2 + 2 \lVert z \rVert^2$. La legge per $(x - y, z)$ dà la stessa cosa con $-y$ al posto di $y$. Sottrai la seconda equazione dalla prima. Il primo membro diventa $4 \langle x + z, y \rangle + 4 \langle x - z, y \rangle$, e il secondo diventa $8 \langle x, y \rangle$. Con $z = x$ si ottiene $\langle 2x, y \rangle = 2 \langle x, y \rangle$, poiché $\langle 0, y \rangle = 0$. Ora poni $u = x + z$ e $u' = x - z$. Allora $\langle u, y \rangle + \langle u', y \rangle = 2 \langle (u + u')/2, y \rangle = \langle u + u', y \rangle$.
5. L'additività dà la tesi per i numeri interi positivi, e $\langle -x, y \rangle = -\langle x, y \rangle$ per definizione. Per $c = p/q$, $q \langle c x, y \rangle = \langle p x, y \rangle = p \langle x, y \rangle$. Entrambi i membri di $\langle cx, y \rangle = c \langle x, y \rangle$ sono continui in $c$, poiché la norma è continua. I razionali sono densi in $\mathbb{R}$, quindi la tesi vale per ogni $c$ reale.
:::

::: solution exr:nsp-riesz-compact
1. L'insieme $N$ è la controimmagine di $\{ 0 \}$ tramite l'applicazione lineare continua $I - T$, quindi è un sottospazio chiuso.
2. Se $x \in N$ e $\lVert x \rVert \le 1$, allora $x = Tx$ appartiene all'immagine della palla unitaria. Dunque la palla unitaria chiusa di $N$ è un sottoinsieme chiuso di un insieme compatto, ed è quindi compatta.
3. Per il @cor:nsp-compact-ball applicato allo spazio normato $N$, lo spazio $N$ è di dimensione finita.
4. L'identità manda la palla unitaria in se stessa. La palla unitaria chiusa è compatta solo in dimensione finita, per il @cor:nsp-compact-ball.
:::
