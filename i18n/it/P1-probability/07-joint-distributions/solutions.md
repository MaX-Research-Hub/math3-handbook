---
title: Soluzioni
source: content/P1-probability/07-joint-distributions/solutions.md
source_hash: "a1245103"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:jd-random-vectors
1. $F_{X,Y}(3.5, 2) = \mathbb{P}(X \le 3) \, \mathbb{P}(Y \le 2) = \frac{3 \cdot 2}{36} = \frac16$. La formula del rettangolo dà $\mathbb{P}(2 < X \le 4, \ 1 < Y \le 3) = \frac{4 \cdot 3 - 2 \cdot 3 - 4 \cdot 1 + 2 \cdot 1}{36} = \frac{4}{36} = \frac19$.
2. $\{X \le x, X \le y\} = \{X \le \min(x, y)\}$, quindi $F_{X,Y}(x, y) = F_X(\min(x, y))$.
3. $F_X(x) = 1 - e^{-x}$ e $F_Y(y) = 1 - e^{-2y}$ per $x, y \ge 0$. Allora $\mathbb{P}(X \le 1, Y > 1) = F_X(1) - F(1, 1) = (1 - e^{-1}) e^{-2} \approx 0.086$.
:::

::: answer chk:jd-joint-densities
1. $\mathbb{P}(X = Y) = p(0, 0) + p(1, 1) + p(2, 2) = \frac18 + \frac28 + \frac18 = \frac12$ e $\mathbb{P}(Y - X = 1) = p(0, 1) + p(1, 2) + p(2, 3) = \frac12$.
2. $\int_0^1 \int_0^2 xy \, dy \, dx = \frac12 \cdot 2 = 1$, quindi $c = 1$. Allora $f_X(x) = \int_0^2 xy \, dy = 2x$ su $[0, 1]$ e $f_Y(y) = \int_0^1 xy \, dx = \frac{y}{2}$ su $[0, 2]$.
3. La densità vale 2 sul triangolo $0 < x < y < 1$. La parte con $y > 2x$ è il triangolo di vertici $(0, 0)$, $(0, 1)$ e $(\frac12, 1)$, di area $\frac14$. Quindi $\mathbb{P}(Y > 2X) = 2 \cdot \frac14 = \frac12$.
4. $\mathbb{P}(\max(X, Y) = k) = \frac{2k - 1}{36}$, quindi $\mathbb{E}[\max(X, Y)] = \frac{1 + 6 + 15 + 28 + 45 + 66}{36} = \frac{161}{36} \approx 4.47$.
:::

::: answer chk:jd-independence
1. La cella $(0, 2)$: $p(0, 2) = 0$, ma $\mathbb{P}(X = 0) \, \mathbb{P}(Y = 2) = \frac14 \cdot \frac38 > 0$.
2. Sì: $6 e^{-2x - 3y} = 2e^{-2x} \cdot 3 e^{-3y}$, prodotto di due densità, le marginali.
3. No. Se $X + Y > 1.8$, allora $X > 0.8$ e $Y > 0.8$, quindi $|X - Y| < 0.2$. Quindi $\mathbb{P}(X + Y > 1.8, \ X - Y > 0.2) = 0$, ma tutti e due gli eventi hanno probabilità positiva.
:::

::: answer chk:jd-sums
1. $\mathbb{P}(X + Y = s)$ vale $\frac19$, $\frac29$, $\frac39$, $\frac29$, $\frac19$ per $s = 0, 1, 2, 3, 4$.
2. Il numero totale di chiamate è $\operatorname{Poisson}(3)$ per il @thm:jd-poisson-sum, quindi la probabilità è $e^{-3} \approx 0.050$.
3. La densità della somma vale $s$ su $[0, 1]$, quindi $\mathbb{P}(U_1 + U_2 \le 0.5) = \int_0^{0.5} s \, ds = \frac18$. Il triangolo $u_1 + u_2 \le 0.5$ nel quadrato unitario ha area $\frac12 \cdot 0.5^2 = \frac18$.
:::

::: answer chk:jd-covariance
1. $\operatorname{Var}(2X - Y) = 4 \cdot 4 + 9 = 25$ e $\operatorname{Cov}(X + Y, X - Y) = \operatorname{Var}(X) - \operatorname{Var}(Y) = -5$.
2. $\operatorname{Cov}(X, -3X + 5) = -3 \operatorname{Var}(X)$ e $\sigma(-3X + 5) = 3 \sigma(X)$, quindi $\rho = -1$.
3. $T = 10 - H$, quindi $\operatorname{Cov}(H, T) = -\operatorname{Var}(H) = -2.5$ e $\rho(H, T) = -1$.
:::

::: answer chk:jd-change-of-variables
1. $\mathbb{P}(R \le r) = \frac{\pi r^2}{\pi} = r^2$ per $0 \le r \le 1$, quindi $R$ ha densità $2r$ su $[0, 1]$.
2. $\mathbb{P}(R > 2) = e^{-2} \approx 0.135$. L'angolo è uniforme e indipendente da $R$, quindi $\mathbb{P}(Y > 0, R \le 1) = \frac12 (1 - e^{-1/2}) \approx 0.197$.
3. La corda $2 |\sin(\Delta / 2)|$ è più lunga di 1 quando $|\sin(\Delta/2)| > \frac12$. L'angolo $\Delta / 2$ è uniforme su $[0, \pi)$ e la condizione vale su $(\frac{\pi}{6}, \frac{5\pi}{6})$. Quindi la probabilità è $\frac23$.
:::

::: answer chk:jd-bivariate-normal
1. $\operatorname{Var}(X + Y) = 1 + 1 + 2 \cdot 0.6 = 3.2$ e $X + Y \sim \mathcal{N}(0, 3.2)$. Quindi $\mathbb{P}(X + Y > 2) = 1 - \Phi(2 / \sqrt{3.2}) \approx 1 - \Phi(1.12) \approx 0.13$.
2. $\operatorname{Cov}(X, Y - aX) = \rho - a$, quindi $a = \rho$. Sì, per la parte 3 della @prop:jd-bivariate-normal.
3. Lungo $y = -x$. Il rapporto tra i semiassi è $\sqrt{(1 - \rho)/(1 + \rho)} = \sqrt{1.3 / 0.7} \approx 1.36$.
:::

## Esercizi

::: solution exr:jd-table-marginals
1. $X$ assume i valori $0, 1, 2$ con probabilità $0.3$, $0.5$, $0.2$ e $Y$ assume i valori $0, 1$ con probabilità $0.4$, $0.6$.
2. No: $p(0, 0) = 0.1$, ma $\mathbb{P}(X = 0) \, \mathbb{P}(Y = 0) = 0.12$.
3. $\mathbb{P}(X > Y) = p(1, 0) + p(2, 0) + p(2, 1) = 0.4$. Inoltre $\mathbb{E}[XY] = 1 \cdot 0.3 + 2 \cdot 0.1 = 0.5$, $\mathbb{E}[X] = 0.9$ e $\mathbb{E}[Y] = 0.6$, quindi $\operatorname{Cov}(X, Y) = 0.5 - 0.54 = -0.04$.
:::

::: solution exr:jd-cdf-rectangle
1. $F_X(x) = F(x, 1) = \frac12 x(x + 1)$ per $0 \le x \le 1$.
2. $F(1, 1) - F(\frac12, 1) - F(1, \frac12) + F(\frac12, \frac12) = 1 - \frac38 - \frac38 + \frac18 = \frac38$.
3. $F = \frac12 (x^2 y + x y^2)$, quindi $\frac{\partial F}{\partial x} = xy + \frac12 y^2$ e $\frac{\partial^2 F}{\partial x \, \partial y} = x + y$, la densità dell'@ex:jd-x-plus-y.
:::

::: solution exr:jd-factor-check
1. $f_X(x) = e^{-x}$ e $f_Y(y) = e^{-y}$; $f = f_X f_Y$, quindi sono indipendenti.
2. $f_X(x) = \int_x^1 8xy \, dy = 4x(1 - x^2)$ e $f_Y(y) = \int_0^y 8xy \, dx = 4y^3$ su $(0, 1)$. Il prodotto è positivo per $x > y$, dove $f = 0$, quindi sono dipendenti (@pit:jd-region-not-product).
3. $f_X(x) = \frac14 \int_{-1}^1 (1 + xy) \, dy = \frac12$ su $[-1, 1]$, e anche $f_Y = \frac12$. Il prodotto è $\frac14 \ne f$, quindi sono dipendenti.
:::

::: solution exr:jd-exponential-sum
1. $f_{X+Y}(s) = \int_0^s \lambda e^{-\lambda x} \lambda e^{-\lambda (s - x)} \, dx = \lambda^2 e^{-\lambda s} \int_0^s dx = \lambda^2 s e^{-\lambda s}$ per $s > 0$.
2. La somma $S_n$ delle prime $n$ variabili è indipendente da $X_{n+1}$ per la @prop:jd-functions-independent. Se $S_n$ ha la densità indicata, allora $f_{S_{n+1}}(s) = \int_0^s \frac{\lambda^n x^{n-1} e^{-\lambda x}}{(n-1)!} \lambda e^{-\lambda (s - x)} dx = \frac{\lambda^{n+1} e^{-\lambda s}}{(n-1)!} \cdot \frac{s^n}{n}$, che è la formula per $n + 1$.
3. Con $\lambda = 1$, $\mathbb{P}(X + Y > 3) = \int_3^\infty s e^{-s} \, ds = (1 + 3) e^{-3} \approx 0.199$.
:::

::: solution exr:jd-indicator-covariance
1. Tutti gli ordini delle palline sono equiprobabili, quindi al passo $i$ ogni pallina esce con probabilità $\frac1N$, e ai passi $i$ e $j$ ogni coppia ordinata esce con probabilità $\frac{1}{N(N-1)}$. Conta le palline rosse e le coppie ordinate di palline rosse.
2. $\operatorname{Cov}(I_i, I_j) = \frac{K(K-1)}{N(N-1)} - \frac{K^2}{N^2} = -\frac{p(1 - p)}{N - 1}$. Una pallina rossa al passo $i$ lascia meno palline rosse per il passo $j$.
3. $\operatorname{Var}\big( \sum_i I_i \big) = np(1-p) - n(n-1) \frac{p(1-p)}{N-1} = np(1 - p) \frac{N - n}{N - 1}$.
:::

::: solution exr:jd-min-max
1. $\mathbb{E}[m] = \int_0^1 x \cdot 2(1 - x) \, dx = \frac13$ e $\mathbb{E}[M] = \int_0^1 y \cdot 2y \, dy = \frac23$.
2. $\{m, M\} = \{U, V\}$, quindi $mM = UV$ e $\mathbb{E}[mM] = \mathbb{E}[U] \, \mathbb{E}[V] = \frac14$. Quindi $\operatorname{Cov}(m, M) = \frac14 - \frac29 = \frac{1}{36}$.
3. $\mathbb{E}[m^2] = \int_0^1 x^2 \cdot 2(1 - x) \, dx = \frac16$, quindi $\operatorname{Var}(m) = \frac16 - \frac19 = \frac{1}{18}$. Allo stesso modo $\operatorname{Var}(M) = \frac12 - \frac49 = \frac{1}{18}$. Quindi $\rho(m, M) = \frac{1/36}{1/18} = \frac12$.
:::

::: solution exr:jd-binomial-sum
1. Con $q = 1 - p$, $\mathbb{P}(X + Y = j) = \sum_k \binom{m}{k} p^k q^{m-k} \binom{n}{j-k} p^{j-k} q^{n-j+k} = p^j q^{m+n-j} \sum_k \binom{m}{k} \binom{n}{j-k} = \binom{m+n}{j} p^j q^{m+n-j}$.
2. Un gruppo di $j$ persone ha $k$ donne e $j - k$ uomini per un dato $k$, e ci sono $\binom{m}{k} \binom{n}{j-k}$ gruppi così fatti.
3. Sia $X$ il numero di successi nelle prime $m$ prove su $m + n$ prove indipendenti e $Y$ nelle ultime $n$. Sono indipendenti per la @prop:jd-functions-independent e $X + Y$ conta tutti i successi.
:::

::: solution exr:jd-lean-covariance
```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] {μ : Measure Ω} {X Y : Ω → ℝ}
    (h : IndepFun X Y μ) (hX : MemLp X 2 μ) (hY : MemLp Y 2 μ) :
    cov[X, Y; μ] = 0 := by
  exact h.covariance_eq_zero hX hY
```

`MemLp X 2 μ` dice che $X$ è misurabile, a meno di un insieme di misura nulla, e che $\mathbb{E}[X^2] < \infty$: il secondo momento finito della @prop:jd-covariance-rules.
:::

::: solution exr:jd-bertrand-sim
1. Con il seme $(2026, 7)$ il test del pacchetto stampa la tabella della @sec:jd-change-of-variables.
2. Una funzione di modello estrae un punto nel disco con il metodo del rifiuto, come nel modello del punto medio, e un angolo $\varphi$ uniforme in $[0, \pi)$. La distanza della corda dal centro è $|x \sin \varphi - y \cos \varphi|$. Con $10^6$ corde e il seme $(2026, 11)$ la frequenza delle corde lunghe è $0.6081$.
3. La corda è lunga quando $R |\sin \Phi| < \frac12$. Per $R \le \frac12$ questo vale sempre. Per $R = r > \frac12$ ha probabilità $\frac{2}{\pi} \arcsin \frac{1}{2r}$. Con la densità $2r$ di $R$ e un'integrazione per parti,
$$ \frac14 + \int_{1/2}^1 2r \cdot \frac{2}{\pi} \arcsin \frac{1}{2r} \, dr = \frac13 + \frac{\sqrt3}{2\pi} \approx 0.6090 . $$
La simulazione è entro 2 deviazioni standard, $0.0005$ ognuna, da questo valore. Ogni nuovo modello dà una nuova risposta.
:::

::: hint exr:jd-convolution-general
1. $\mathbb{P}(S \le t) = \int_{-\infty}^{\infty} \int_{-\infty}^{t - x} f(x, y) \, dy \, dx$. Poni $y = s - x$ nell'integrale interno e scambia l'ordine.
2. Per $s \le 1$ la funzione integranda $f(x, s - x) = s$ è non nulla per $0 \le x \le s$; per $s \ge 1$, per $s - 1 \le x \le 1$.
3. $\mathbb{E}[S] = \frac76$, e anche $\mathbb{E}[X] + \mathbb{E}[Y] = 2 \cdot \frac{7}{12}$.
:::

::: hint exr:jd-uncorrelated-dependent
1. $\mathbb{E}[XY] = \frac12 \mathbb{E}[\sin 2\Theta] = 0$, ma $X^2 + Y^2 = 1$.
2. Se $X = a + bI$ e $Y = c + dJ$ con indicatrici $I$, $J$, allora $\operatorname{Cov}(I, J) = 0$ dà $\mathbb{P}(I = 1, J = 1) = \mathbb{P}(I = 1) \, \mathbb{P}(J = 1)$. Le altre tre celle seguono per sottrazione.
3. Prendi $(X, Y)$ uniforme sui quattro punti $(\pm 1, 0)$ e $(0, \pm 1)$.
:::

::: hint exr:jd-ratio-cauchy
1. $X = R \cos \Theta$ e $Y = R \sin \Theta$.
2. La tangente ha periodo $\pi$, quindi $\tan \Theta$ ha la legge di $\tan$ di un angolo uniforme in $(-\frac{\pi}{2}, \frac{\pi}{2})$. Allora $\mathbb{P}(\tan \Theta \le t) = \frac12 + \frac{1}{\pi} \arctan t$.
3. $X$ è spesso vicino a 0, quindi il rapporto è spesso grande.
:::

::: hint exr:jd-ellipse-probability
1. La parte 3 della @prop:jd-bivariate-normal dà a $(X, W)$ la legge di $(Z_1, Z_2)$.
2. Usa l'@eq:jd-complete-square.
3. La regione è $X^2 + W^2 \le c$; usa l'@ex:jd-polar-normal.
4. $c = -2 \log(1 - q)$ per la probabilità $q$: $0.58$, $1.39$, $2.77$ e $5.99$.
:::

::: hint exr:jd-bertrand
1. Con $\ell \in [0, 2]$: nel modello degli estremi $\mathbb{P}(L \le \ell) = \frac{2}{\pi} \arcsin \frac{\ell}{2}$; nel modello del raggio $1 - \sqrt{1 - \ell^2/4}$; nel modello del punto medio $\ell^2 / 4$. Per $\ell = \sqrt 3$ si ottengono $\frac23$, $\frac12$ e $\frac34$, e le probabilità di una corda lunga sono $1 - \frac23 = \frac13$, $1 - \frac12 = \frac12$ e $1 - \frac34 = \frac14$.
2. Jaynes chiede che la risposta non cambi quando si ruota, si ingrandisce o si sposta un po' la circonferenza rispetto alle cannucce. Solo il modello del raggio, con la risposta $\frac12$, supera il test, e il suo esperimento con le cannucce lo confermò [@jaynes1973].
3. Conta le corde lunghe e confronta la frazione con $\frac13$, $\frac12$ e $\frac14$ con la deviazione standard $\sqrt{p(1-p)/n}$.
:::
