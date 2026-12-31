---
title: Soluzioni
source: content/P1-probability/06-continuous-distributions/solutions.md
source_hash: "9253248b"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cl-uniform
1. L'evento $\lvert E \rvert > 0.4$ è l'unione di due intervalli di lunghezza 0.1. Per la @prop:cl-uniform-facts la sua probabilità è $0.2$. La deviazione standard è $1/\sqrt{12} \approx 0.289$ centesimi.
2. L'attesa $W$ è $\operatorname{Unif}(0, 15)$. Quindi $\mathbb{P}(W > 10) = \frac{5}{15} = \frac13$ e l'attesa media è 7.5 minuti.
3. $\mathbb{E}[X^3] = \int_0^2 \frac{x^3}{2} \, dx = 2$. La funzione $x \mapsto 1 - x/2$ è affine e decrescente, e trasforma $(0, 2)$ in $(0, 1)$. Per il @thm:density-transform, $1 - X/2$ ha densità $2 \cdot \frac12 = 1$ su $(0, 1)$, quindi è $\operatorname{Unif}(0, 1)$.
:::

::: answer chk:cl-exponential
1. $\mathbb{P}(X > 1) = e^{-2} \approx 0.135$, $\mathbb{P}(1 < X \le 2) = e^{-2} - e^{-4} \approx 0.117$ e la mediana è $\ln 2 / 2 \approx 0.347$.
2. Il tasso è $\frac14$ all'anno. Per il @thm:exponential-memoryless la probabilità è $\mathbb{P}(X > 2) = e^{-1/2} \approx 0.607$. I 3 anni di lavoro non contano.
3. I tassi sono $0.1$, $0.05$ e $0.05$ al giorno. Per la @prop:cl-exponential-minimum il primo guasto è $\operatorname{Exp}(0.2)$, con media 5 giorni.
:::

::: answer chk:cl-normal
1. Qui $\sigma = 2$. Quindi $\mathbb{P}(X \le 13) = \Phi(1.5) \approx 0.9332$, $\mathbb{P}(8 < X \le 12) = 2\Phi(1) - 1 \approx 0.6826$ e $\mathbb{P}(X > 6) = 1 - \Phi(-2) = \Phi(2) \approx 0.9772$.
2. Per il @thm:normal-affine, $3 - 2Z \sim \mathcal{N}(3, 4)$. L'equazione $2\Phi(c) - 1 = 0.95$ dà $\Phi(c) = 0.975$, quindi $c \approx 1.96$.
3. Da $n = 16$ a $n = 128$ il numero di intervalli raddoppia tre volte. Ogni raddoppio divide l'errore per circa $2^4 = 16$, poiché l'errore è circa una costante per $h^4$. Quindi l'errore è circa $5.5 \cdot 10^{-7} / 4096 \approx 1.3 \cdot 10^{-10}$.
:::

::: answer chk:cl-gamma-beta
1. $\mathbb{E}[X] = \frac42 = 2$ e $\operatorname{Var}(X) = \frac44 = 1$. Per il @thm:gamma-mean-variance con $s = -1$, $\mathbb{E}[1/X] = \frac{\Gamma(3)}{\Gamma(4)} \cdot 2 = \frac{2 \cdot 2}{6} = \frac23$.
2. Per la @prop:cl-beta-function, $\mathrm{B}(2, 3) = \frac{1! \, 2!}{4!} = \frac{1}{12}$. Quindi la densità è $12 x (1 - x)^2$ su $(0, 1)$. La media è $\frac25$. La derivata $12(1 - x)(1 - 3x)$ si annulla in $x = \frac13$, quindi il valore massimo è $f(\frac13) = 12 \cdot \frac13 \cdot \frac49 = \frac{16}{9} \approx 1.78$.
3. Il massimo $M$ ha funzione di ripartizione $x^{10}$ su $[0, 1]$, quindi $M \sim \operatorname{Beta}(10, 1)$. Allora $\mathbb{P}(M < 0.8) = 0.8^{10} \approx 0.107$.
:::

::: answer chk:cl-normal-functions
1. $\mathbb{E}[V] = 4$ e $\operatorname{Var}(V) = 8$. La legge $\chi^2(4)$ è $\operatorname{Gamma}(2, \frac12)$, con densità $\frac14 x e^{-x/2}$. Per integrazione per parti ottieni $\mathbb{P}(V > 4) = e^{-2}(1 + 2) = 3e^{-2} \approx 0.406$.
2. Per la @prop:cl-cauchy-tangent, $F(x) = \frac14$ significa $\arctan\big( (x - 1)/2 \big) = -\frac\pi4$, quindi $x = -1$. Allo stesso modo il quartile superiore è $3$. Quindi $\mathbb{P}(X > 3) = \frac14$.
3. $Y = e^X$ con $X \sim \mathcal{N}(0, 1)$. Quindi $\mathbb{P}(Y \le 1) = \mathbb{P}(X \le 0) = \frac12$ e $\mathbb{P}(Y > e^2) = \mathbb{P}(X > 2) = 1 - \Phi(2) \approx 0.0228$.
:::

::: answer chk:cl-sampling
1. $-1 + 4U$ è $\operatorname{Unif}(-1, 3)$, per la @prop:cl-uniform-facts. La formula $-2 \ln(1 - U)$ dà $\operatorname{Exp}(\frac12)$, e lo stesso vale per $-2 \ln U$.
2. La funzione di ripartizione è $F(x) = x^2$ su $[0, 1]$, quindi $F^{-1}(u) = \sqrt u$. Per $U = 0.25$ il campione è $0.5$.
3. La varianza 9 dà $\sigma = 3$. Quindi prendi $10 + 3 Z$, dove $Z$ è il risultato di `Normal`. Per il @thm:normal-affine questa è $\mathcal{N}(10, 9)$.
:::

## Esercizi

::: solution exr:cl-normal-table
1. $\mathbb{P}(X > 130) = 1 - \Phi(2) \approx 0.0228$.
2. $\mathbb{P}(85 < X \le 115) = 2\Phi(1) - 1 \approx 0.6826$.
3. $\mathbb{P}(X \le 92.5) = \Phi(-0.5) = 1 - 0.6915 = 0.3085$.
4. $\Phi(1.645) = 0.95$, quindi il punteggio è $100 + 15 \cdot 1.645 \approx 124.7$.
:::

::: solution exr:cl-exponential-waits
1. $\lambda = \frac15 = 0.2$ al minuto.
2. $\mathbb{P}(W > 10) = e^{-2} \approx 0.135$ e $\mathbb{P}(W \le 1) = 1 - e^{-0.2} \approx 0.181$.
3. Per il @thm:exponential-memoryless la probabilità è $\mathbb{P}(W \ge 5) = e^{-1} \approx 0.368$. Gli 8 minuti di attesa non cambiano niente.
:::

::: solution exr:cl-uniform-basics
1. $f(x) = \frac16$ per $2 \le x \le 8$ e $f(x) = 0$ altrimenti. $F(x) = 0$ per $x < 2$, $F(x) = (x - 2)/6$ per $2 \le x \le 8$ e $F(x) = 1$ per $x > 8$.
2. $\mathbb{P}(3 < X \le 5) = \frac26 = \frac13$. La media è 5 e la varianza è $\frac{36}{12} = 3$.
3. $\mathbb{P}(X > 5 \mid X > 3) = \frac{3/6}{5/6} = \frac35$, mentre $\mathbb{P}(X > 4) = \frac46 = \frac23$. Sono diversi. Il limite in 8 si avvicina col passare del tempo, quindi la legge uniforme ha memoria.
:::

::: solution exr:cl-gamma-beta-values
1. $\Gamma(5) = 4! = 24$ e $\Gamma(\frac52) = \frac32 \cdot \frac12 \cdot \Gamma(\frac12) = \frac{3\sqrt\pi}{4} \approx 1.329$.
2. $\mathrm{B}(3, 3) = \frac{2! \, 2!}{5!} = \frac{4}{120} = \frac{1}{30}$. Inoltre $\Gamma(3)\Gamma(3)/\Gamma(6) = 4/120$.
3. Per la legge gamma la media è $3 / \frac12 = 6$ e la varianza è $3 / \frac14 = 12$. Per la legge beta la media è $\frac12$ e la varianza è $\frac{9}{36 \cdot 7} = \frac{1}{28}$.
:::

::: solution exr:cl-normal-moments
1. Tutti i momenti esistono, poiché $\lvert t \rvert^k \varphi(t) \le C_k e^{-t^2/4}$ per una costante $C_k$. Scrivi $t^{n+2} \varphi(t) = t^{n+1} \cdot \big( -\varphi'(t) \big)$ e integra per parti su $[-b, b]$. I termini di bordo $\mp b^{n+1} \varphi(b)$ tendono a 0 per $b \to \infty$, e l'integrale rimanente è $(n + 1) \int_{-b}^{b} t^n \varphi(t) \, dt$. Quindi $\mathbb{E}[Z^{n+2}] = (n + 1) \, \mathbb{E}[Z^n]$.
2. $\mathbb{E}[Z^3] = 2 \, \mathbb{E}[Z] = 0$ e $\mathbb{E}[Z^4] = 3 \, \mathbb{E}[Z^2] = 3$. Per induzione, $\mathbb{E}[Z^{2m}] = (2m - 1)(2m - 3) \cdots 3 \cdot 1 = \frac{(2m)!}{2^m \, m!}$.
3. $\mathbb{E}[\lvert Z \rvert] = 2 \int_0^\infty t \varphi(t) \, dt = 2 \big[ -\varphi(t) \big]_0^\infty = 2\varphi(0) = \sqrt{2/\pi} \approx 0.798$.
:::

::: solution exr:cl-exponential-min-max
1. $\min(X, Y) \sim \operatorname{Exp}(2\lambda)$, per la @prop:cl-exponential-minimum.
2. $M \le t$ esattamente quando $X \le t$ e $Y \le t$. Per indipendenza, $F_M(t) = (1 - e^{-\lambda t})^2$ per $t \ge 0$, e $F_M(t) = 0$ per $t < 0$.
3. $\mathbb{E}[M] = \int_0^\infty \big( 1 - (1 - e^{-\lambda t})^2 \big) \, dt = \int_0^\infty (2 e^{-\lambda t} - e^{-2\lambda t}) \, dt = \frac2\lambda - \frac{1}{2\lambda} = \frac{3}{2\lambda}$.
4. Con $\lambda = \frac{1}{1000}$ la media è 1500 ore. La probabilità che tutte e due funzionino dopo 1000 ore è $e^{-1} \cdot e^{-1} = e^{-2} \approx 0.135$.
:::

::: solution exr:cl-geometric-rounding
1. Per un intero $n \ge 0$, $\lceil T \rceil > n$ esattamente quando $T > n$. Quindi $\mathbb{P}(N > n) = e^{-\lambda n} = q^n$ con $q = e^{-\lambda}$. Inoltre $N \ge 1$ con probabilità 1, poiché $\mathbb{P}(T = 0) = 0$. Allora $\mathbb{P}(N = n) = q^{n-1} - q^n = q^{n-1}(1 - q)$ per $n \ge 1$, che è $\operatorname{Geom}(1 - e^{-\lambda})$.
2. $\mathbb{E}[N] = \frac{1}{1 - e^{-\lambda}}$. Quindi
$$ \mathbb{E}[N] - \mathbb{E}[T] = \frac{\lambda - 1 + e^{-\lambda}}{\lambda (1 - e^{-\lambda})} = \frac{\lambda^2/2 - \lambda^3/6 + \cdots}{\lambda^2 - \lambda^3/2 + \cdots} \to \frac12 . $$
Arrotondare per eccesso aggiunge in media circa mezza unità, quando l'unità è piccola rispetto alla media.
3. $\lambda = 0.1$, quindi $\mathbb{P}(N = 1) = 1 - e^{-0.1} \approx 0.0952$.
:::

::: solution exr:cl-lognormal
1. $\exp$ è strettamente crescente, quindi $\mathbb{P}(Y \le e^\mu) = \mathbb{P}(X \le \mu) = \frac12$. La funzione di ripartizione di $Y$ è continua e strettamente crescente su $(0, \infty)$, quindi $e^\mu$ è l'unica mediana.
2. Per il @thm:lotus, $\mathbb{E}[e^{sX}] = \int e^{sx} \frac{1}{\sigma\sqrt{2\pi}} e^{-(x - \mu)^2/(2\sigma^2)} \, dx$. L'esponente è
$$ sx - \frac{(x - \mu)^2}{2\sigma^2} = -\frac{(x - \mu - s\sigma^2)^2}{2\sigma^2} + s\mu + \frac{s^2 \sigma^2}{2} . $$
Ciò che resta sotto l'integrale è la densità di $\mathcal{N}(\mu + s\sigma^2, \sigma^2)$, il cui integrale è 1 per il @thm:normal-density-integrates.
3. Con $s = 1$ e $s = 2$: $\mathbb{E}[Y] = e^{\mu + \sigma^2/2}$ e $\mathbb{E}[Y^2] = e^{2\mu + 2\sigma^2}$. Quindi $\operatorname{Var}(Y) = e^{2\mu + \sigma^2} (e^{\sigma^2} - 1)$.
4. La mediana è 1 e la media è $e^{0.02} \approx 1.020$. Metà degli esiti perde denaro, ma il guadagno medio è del 2%.
:::

::: solution exr:cl-normalcdf-compute
1. Il test `TestErrorTable` del pacchetto stampa la tabella della @sec:cl-normal con `go test -v`. Verifica inoltre che da $n = 8$ in poi ogni raddoppio di $n$ riduca l'errore di un fattore compreso tra 12 e 20.
2. Il più piccolo $n$ pari con errore inferiore a $10^{-10}$ è 138. La maggiorazione scende sotto $10^{-10}$ solo da $n = 358$ in poi. Il rapporto $(358/138)^4 \approx 45$ è il fattore con cui la maggiorazione sovrastima l'errore, come nel confronto $9.6 \cdot 10^{-8}$ contro $2.1 \cdot 10^{-9}$ per $n = 64$.
3. Per $x = 5$, `1 - Phi(5, 64)` dà $2.86685 \cdot 10^{-7}$, mentre `PhiErf(-5)` dà $2.86652 \cdot 10^{-7}$. Il piccolo errore della regola di Simpson è grande rispetto alla coda. Per $x = 10$, `1 - Phi(10, 64)` dà $2.2 \cdot 10^{-16}$, mentre il valore esatto è $7.62 \cdot 10^{-24}$. Vicino a 1, un `float64` ha un passo di circa $10^{-16}$, quindi la differenza perde tutte le cifre della coda.
:::

::: solution exr:cl-lean-normal-integrates
Il teorema `ProbabilityTheory.integral_gaussianPDFReal_eq_one` ha questo enunciato in Mathlib:

```lean
lemma integral_gaussianPDFReal_eq_one (μ : ℝ) {v : ℝ≥0} (hv : v ≠ 0) :
    ∫ x, gaussianPDFReal μ v x = 1
```

Quindi la dimostrazione sta in una riga:

```lean
open MeasureTheory ProbabilityTheory NNReal

example (μ : ℝ) (v : ℝ≥0) (hv : v ≠ 0) :
    ∫ x, gaussianPDFReal μ v x = 1 := by
  exact integral_gaussianPDFReal_eq_one μ hv
```

L'ipotesi `hv` esclude la varianza 0. In Lean $0^{-1} = 0$, quindi per $v = 0$ la funzione è 0 ovunque e il suo integrale è 0. Il libro esclude questo caso con $\sigma > 0$ nella @def:normal-law.
:::

::: hint exr:cl-memoryless-characterization
1. Scrivi la probabilità condizionata come rapporto e usa $\{T > s + t\} \subseteq \{T > s\}$. Con $s = t = 0$ si ha $G(0) = G(0)^2$ e $G(0) > 0$.
2. Per induzione, $G(mt) = G(t)^m$. Con $t = 1/n$ e $m = n$, $G(1/n)$ è l'$n$-esima radice positiva di $q$.
3. Per i razionali $r < t < r'$, $q^{r'} \le G(t) \le q^r$. Fai tendere $r$ e $r'$ a $t$.
4. $q > 0$ per ipotesi. Se $q = 1$, allora $G = 1$ ovunque, ma $G(t) \to 0$ per $t \to \infty$ per il @thm:cdf-properties. Quindi $1 - G$ è la funzione di ripartizione di $\operatorname{Exp}(\lambda)$, e il @thm:cdf-determines-distribution determina la legge.
:::

::: hint exr:cl-normal-square
1. $\{Z^2 \le y\} = \{-\sqrt y \le Z \le \sqrt y\}$, e $\Phi(-\sqrt y) = 1 - \Phi(\sqrt y)$.
2. La regola della catena dà $2 \varphi(\sqrt y) \cdot \frac{1}{2\sqrt y}$. Confronta con la @def:cl-chi-squared per $k = 1$, con $\Gamma(\frac12) = \sqrt\pi$.
3. $\mathbb{P}(R \le r) = 1 - e^{-r^2/2}$, quindi $f_R(r) = r e^{-r^2/2}$ per $r > 0$. La media è $\int_0^\infty r^2 e^{-r^2/2} \, dr = \frac12 \sqrt{2\pi} \, \mathbb{E}[Z^2] = \sqrt{\pi/2} \approx 1.25$.
:::

::: hint exr:cl-mills-ratio
1. Usa la regola del prodotto e $\varphi'(t) = -t\varphi(t)$.
2. Integra le tre funzioni $(1 - 3t^{-4})\varphi(t) < \varphi(t) < (1 + t^{-2})\varphi(t)$ su $[x, \infty)$. I termini di bordo all'infinito tendono a 0.
3. Per $x = 2$: $0.0203 < 0.0228 < 0.0270$. Per $x = 3$: $0.00131 < 0.00135 < 0.00148$. Per $x = 4$: $3.14 \cdot 10^{-5} < 3.17 \cdot 10^{-5} < 3.35 \cdot 10^{-5}$.
4. Moltiplica le maggiorazioni per $x/\varphi(x)$: il rapporto sta tra $1 - x^{-2}$ e 1.
:::

::: hint exr:cl-beta-order-statistics
1. $U_{(k)} \le x$ esattamente quando almeno $k$ degli $U_i$ sono minori o uguali a $x$. Il numero di questi $U_i$ è $\operatorname{Bin}(n, x)$.
2. Usa $j \binom{n}{j} = n \binom{n-1}{j-1}$ e $(n - j) \binom{n}{j} = n \binom{n-1}{j}$. Quindi $n \binom{n-1}{k-1} = 1/\mathrm{B}(k, n + 1 - k)$ per la @prop:cl-beta-function.
3. $\mathbb{E}[U_{(k)}] = \frac{k}{n + 1}$, per la @prop:cl-beta-moments. Gli $n$ punti dividono $[0, 1]$ in $n + 1$ pezzi, che per simmetria hanno tutti la stessa lunghezza media. Il $k$-esimo punto si trova alla fine dei primi $k$ pezzi.
:::

::: hint exr:cl-maxwell
1. Con $y = z = 0$, $H(s) = h(\sqrt s) + 2h(0)$, quindi $H$ è derivabile per $s > 0$. La derivata rispetto a $x$ dà $h'(x) = 2x H'(x^2 + y^2 + z^2)$. Per due valori $x$ e $x'$, scegli $y$ e $z$ in modo che le due somme di quadrati siano uguali.
2. $h'(x) = -2ax$ dà $h(x) = h(0) - ax^2$. La densità $g$ deve avere integrale 1, quindi $a > 0$ e $\sigma^2 = 1/(2a)$.
3. $S^2/\sigma^2 \sim \chi^2(3)$. Applica il @thm:density-transform con $g(w) = \sigma\sqrt w$. La densità è $f_S(s) = \sqrt{2/\pi} \, s^2 e^{-s^2/(2\sigma^2)} / \sigma^3$ per $s > 0$, e $\mathbb{E}[S] = 2\sigma\sqrt{2/\pi} \approx 1.60\,\sigma$.
4. Questa parte è aperta. Un approccio studia le collisioni tra molecole e si chiede quale legge delle velocità non cambi sotto le collisioni.
:::
