---
title: Soluzioni
source: content/P1-probability/08-conditional-expectation/solutions.md
source_hash: "f50e2770"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:ce-discrete
1. Dato $X = 0$, gli ultimi due lanci decidono $Y$, quindi $Y$ assume i valori 0, 1, 2 con probabilità $\frac14, \frac12, \frac14$. Dato $Y = 3$, le celle $(1, 3)$ e $(2, 3)$ della @fig:ce-table contengono tutte e due $\frac{2}{16}$, quindi $X$ vale 1 o 2 con probabilità $\frac12$ ognuna.
2. Le sei coppie $(1, 6), \ldots, (6, 1)$ hanno somma 7 e probabilità uguali, quindi $p_{X \mid S}(x \mid 7) = \frac16$ per $x = 1, \ldots, 6$, e $\mathbb{E}[X \mid S = 7] = 3.5$.
3. No. La somma su $y$ è 1 per ogni $x$, ma la somma su $x$ può non esserlo. Nella @fig:ce-table, $p_{Y \mid X}(0 \mid x)$ vale $\frac14, 0, 0$ per $x = 0, 1, 2$, con somma $\frac14$.
:::

::: answer chk:ce-densities
1. $f_X(x) = \int_0^x 2 \, dy = 2x$ per $0 < x < 1$. Quindi $f_{Y \mid X}(y \mid x) = \frac{2}{2x} = \frac1x$ per $0 < y < x$: dato $X = x$, la variabile $Y$ è uniforme su $(0, x)$, e $\mathbb{E}[Y \mid X = x] = \frac x2$.
2. $f_{X,Y}(x, y) = f_X(x) f_{Y \mid X}(y \mid x) = \frac1x$ per $0 < y < x < 1$. Allora $f_Y(y) = \int_y^1 \frac{dx}{x} = -\ln y$ per $0 < y < 1$.
3. $\mathbb{P}(K = 1) = \int_0^1 p \, dp = \frac12$ e $\mathbb{P}(K = 0) = \int_0^1 (1 - p) \, dp = \frac12$.
:::

::: answer chk:ce-tower
1. $\mathbb{E}[XY] = \mathbb{E}[\mathbb{E}[XY \mid X]] = \mathbb{E}[X \, \mathbb{E}[Y \mid X]] = \mathbb{E}[X(X + 1)]$. Qui $X$ è binomiale con $n = 2$ e $p = \frac12$, quindi $\mathbb{E}[X] = 1$ e $\mathbb{E}[X^2] = \frac12 + 1 = \frac32$. Quindi $\mathbb{E}[XY] = \frac52$.
2. Dato $N = n$, la media dell'incasso è $20n$, quindi $\mathbb{E}[\text{incasso}] = \mathbb{E}[20N] = 1000$ euro.
3. Per la linearità e la regola della torre, $\mathbb{E}[Y - \mathbb{E}[Y \mid X]] = \mathbb{E}[Y] - \mathbb{E}[\mathbb{E}[Y \mid X]] = \mathbb{E}[Y] - \mathbb{E}[Y] = 0$.
:::

::: answer chk:ce-variance
1. Gli scarti quadratici dalle medie dei tre terreni 3, 6, 9 sono 1, 0, 0, 1 e 4, 1, 1, 4 e 9, 1, 1, 9, quindi le varianze sono $\frac12$, $\frac52$ e 5. La parte interna è $\frac13 (\frac12 + \frac52 + 5) = \frac83$. La parte tra i gruppi è $\frac13 (9 + 0 + 9) = 6$. I dodici scarti quadratici da 6 danno in totale 104, quindi il totale è $\frac{104}{12} = \frac{26}{3} = \frac83 + 6$.
2. $\mathbb{E}[Y \mid X] = \frac X2$ e $\operatorname{Var}(Y \mid X) = \frac{X^2}{12}$. Quindi $\operatorname{Var}(Y) = \mathbb{E}[\frac{X^2}{12}] + \operatorname{Var}(\frac X2) = \frac{1}{36} + \frac{1}{48} = \frac{7}{144}$.
3. Per $X$ e $Y$ indipendenti, $\mathbb{E}[Y \mid X] = \mathbb{E}[Y]$ è costante, quindi la sua varianza è 0. L'uguaglianza vale solo quando $\operatorname{Var}(Y) = 0$, cioè quando $Y$ è costante con probabilità 1.
:::

::: answer chk:ce-best-predictor
1. Il miglior predittore è $\mathbb{E}[Y \mid X] = X + 1$. Il suo errore quadratico medio è $\mathbb{E}[\operatorname{Var}(Y \mid X)] = \frac12$, perché gli ultimi due lanci hanno varianza $\frac12$ qualunque sia $X$.
2. $\mathbb{E}[Y \mid X = 2] = 0.5 \cdot 2 = 1$, con errore quadratico medio $1 - 0.25 = 0.75$. Per simmetria, anche $\mathbb{E}[X \mid Y = 2] = 1$.
3. Il miglior predittore lineare è il migliore nella famiglia più ristretta delle funzioni $a + bX$. Nel disco, $\operatorname{Cov}(X, Y) = 0$, quindi il miglior predittore lineare è la costante $\mathbb{E}[Y] = \frac{4}{3\pi}$, con errore $\operatorname{Var}(Y) \approx 0.0699$. La curva $\frac12 \sqrt{1 - x^2}$ ha errore $\frac{1}{16} = 0.0625$.
:::

::: answer chk:ce-general
1. Per $B = \{x\}$, la proprietà 2 dice $\mathbb{E}[Y \mathbf{1}_{\{X = x\}}] = g(x) \, p_X(x)$. Dividi per $p_X(x) > 0$: $g(x) = \mathbb{E}[Y \mathbf{1}_{\{X = x\}}] / \mathbb{P}(X = x) = \mathbb{E}[Y \mid X = x]$.
2. La funzione $x \mapsto x^3$ ha l'inversa continua $t \mapsto t^{1/3}$, quindi $X$ e $X^3$ decidono gli stessi eventi. La funzione $x \mapsto x^2$ perde il segno. Per $X = \pm 1$ con probabilità $\frac12$ e $Y = X$, si ha $\mathbb{E}[Y \mid X] = X$ ma $\mathbb{E}[Y \mid X^2] = 0$.
3. La fascia ha probabilità $\frac{1}{4\pi} \cdot 2\pi \int_{-\varepsilon}^{\varepsilon} \cos \varphi \, d\varphi = \sin \varepsilon$. I due spicchi hanno probabilità $\frac{1}{4\pi} \cdot 4\varepsilon \int_{-\pi/2}^{\pi/2} \cos \varphi \, d\varphi = \frac{2\varepsilon}{\pi}$.
:::

::: answer chk:ce-random-sums
1. L'incasso è $2N$, con media 60 euro e varianza $4 \cdot 25 = 100$. Con 2 o 3 euro, $\mu = 2.5$ e $\sigma^2 = 0.25$, quindi il @thm:wald-identity dà media $30 \cdot 2.5 = 75$ e varianza $30 \cdot 0.25 + 6.25 \cdot 25 = 163.75$.
2. Sia $N$ il lancio della prima testa, un tempo d'arresto con $\mathbb{E}[N] = 2$. Il numero di croci è $S = X_1 + \cdots + X_N$, e l'identità di Wald dà $\mathbb{E}[S] = 2 \cdot \frac12 = 1$.
3. Per sapere che il lancio $n$ precede la prima testa, bisogna vedere il lancio $n + 1$. L'evento $\{N = n\}$ non è deciso da $X_1, \ldots, X_n$.
:::

## Esercizi

::: solution exr:ce-table
1. La riga $x = 0$ ha somma 0.4, quindi $p_{Y \mid X}(\cdot \mid 0)$ assegna $\frac14, \frac12, \frac14$ a $y = 0, 1, 2$. La riga $x = 1$ ha somma 0.6, quindi $p_{Y \mid X}(\cdot \mid 1)$ assegna $\frac13, \frac16, \frac12$.
2. $\mathbb{E}[Y \mid X = 0] = \frac12 + 2 \cdot \frac14 = 1$ e $\mathbb{E}[Y \mid X = 1] = \frac16 + 2 \cdot \frac12 = \frac76$. Quindi $\mathbb{E}[Y \mid X] = 1 + \frac X6$. La regola della torre dà $0.4 \cdot 1 + 0.6 \cdot \frac76 = 1.1$, e direttamente $\mathbb{E}[Y] = 0.3 + 2 \cdot 0.4 = 1.1$.
3. La colonna $y = 2$ ha somma 0.4, quindi $p_{X \mid Y}(0 \mid 2) = \frac14$ e $p_{X \mid Y}(1 \mid 2) = \frac34$.
4. No: le due leggi condizionate della parte 1 sono diverse. Per esempio, $\mathbb{P}(X = 0, Y = 0) = 0.1$, ma $\mathbb{P}(X = 0) \, \mathbb{P}(Y = 0) = 0.4 \cdot 0.3 = 0.12$.
:::

::: solution exr:ce-density
1. $f_X(x) = \int_0^1 (x + y) \, dy = x + \frac12$, quindi $f_{Y \mid X}(y \mid x) = \frac{x + y}{x + 1/2}$ per $0 \le y \le 1$.
2. $\mathbb{E}[Y \mid X = x] = \frac{\int_0^1 y(x + y) \, dy}{x + 1/2} = \frac{x/2 + 1/3}{x + 1/2} = \frac{3x + 2}{6x + 3}$. La regola della torre dà $\int_0^1 (\frac x2 + \frac13) \, dx = \frac14 + \frac13 = \frac{7}{12}$. Direttamente, $f_Y(y) = y + \frac12$ e $\mathbb{E}[Y] = \frac13 + \frac14 = \frac{7}{12}$.
3. $\mathbb{P}(Y > \frac12 \mid X = 0) = \int_{1/2}^1 2y \, dy = \frac34$ e $\mathbb{P}(Y > \frac12 \mid X = 1) = \frac23 \int_{1/2}^1 (1 + y) \, dy = \frac23 \cdot \frac78 = \frac{7}{12}$.
:::

::: solution exr:ce-dice
1. $X_2$ è indipendente da $X_1$, quindi $\mathbb{E}[S \mid X_1] = X_1 + \mathbb{E}[X_2] = X_1 + \frac72$, e $\operatorname{Var}(S \mid X_1) = \operatorname{Var}(X_2) = \frac{35}{12}$.
2. Le coppie $(3, 6), (4, 5), (5, 4), (6, 3)$ hanno somma 9 e probabilità uguali. Quindi dato $S = 9$, $X_1$ è uniforme su $\{3, 4, 5, 6\}$.
3. Le coppie $(X_1, X_2)$ e $(X_2, X_1)$ hanno la stessa legge congiunta, e $S$ è la stessa funzione di tutte e due. Quindi $X_1$ e $X_2$ hanno la stessa legge condizionata dato $S = s$, e la stessa media condizionata. Allora $2 \, \mathbb{E}[X_1 \mid S] = \mathbb{E}[X_1 + X_2 \mid S] = S$.
:::

::: solution exr:ce-two-heads
1. Se il primo lancio è croce, si ricomincia dopo un lancio: la media è $1 + m$. Se i primi due lanci sono testa, $T = 2$. Se sono testa, croce, si ricomincia dopo due lanci: la media è $2 + m$. Questi casi hanno probabilità $\frac12, \frac14, \frac14$. Quindi $m = \frac12 + \frac m2 + \frac12 + \frac12 + \frac m4$, da cui $\frac m4 = \frac32$ e $m = 6$.
2. Le coppie di lanci $(1, 2), (3, 4), \ldots$ sono indipendenti, e ogni coppia dà due teste con probabilità $\frac14$. Se $T > 2k$, nessuna delle prime $k$ coppie è due teste, quindi $\mathbb{P}(T > 2k) \le (\frac34)^k$. Per la @prop:tail-formula, $\mathbb{E}[T] = \sum_{n \ge 0} \mathbb{P}(T > n) \le 2 \sum_{k \ge 0} (\frac34)^k = 8$.
3. Si aspetta la prima testa (media 2), poi la prima croce (altri 2 in media): la media è 4. Quando aspetti due teste, una croce dopo una testa fa perdere il progresso; quando aspetti testa e poi croce, una seconda testa lo conserva.
4. Con $q = 1 - p$, lo stesso ragionamento dà $m = q(1 + m) + 2p^2 + pq(2 + m)$. Allora $m(1 - q - pq) = q + 2p^2 + 2pq = 1 + p$, e $1 - q - pq = p^2$. Quindi $\mathbb{E}[T] = \frac{1 + p}{p^2}$, che vale 6 per $p = \frac12$.
:::

::: solution exr:ce-normal-regression
1. In unità standard, $x = \frac{189 - 175}{7} = 2$, quindi il figlio ha media $175 + 0.5 \cdot 2 \cdot 7 = 182$ cm. La deviazione standard condizionata è $7 \sqrt{1 - 0.25} \approx 6.06$ cm.
2. $\mathbb{P}(Y > 189 \mid X = 189) = 1 - \Phi\big(\frac{7}{6.06}\big) \approx 1 - \Phi(1.15) \approx 0.125$.
3. La legge è simmetrica in $X$ e $Y$, quindi anche il padre ha media 182 cm.
4. Le due rette di regressione $y - 175 = 0.5(x - 175)$ e $x - 175 = 0.5(y - 175)$ sono rette diverse, e tutte e due si avvicinano alla media, perché $|\rho| < 1$. La dispersione delle altezze resta la stessa, perché le leggi condizionate hanno la loro dispersione.
:::

::: solution exr:ce-binning-sim
1. L'evento $\{a \le X < b\}$ ha probabilità $\frac2\pi \int_a^b \sqrt{1 - x^2} \, dx$. Inoltre $\mathbb{E}[Y \mathbf{1}_{\{a \le X < b\}}] = \frac2\pi \int_a^b \int_0^{\sqrt{1 - x^2}} y \, dy \, dx = \frac2\pi \int_a^b \frac{1 - x^2}{2} \, dx$. Dividi la seconda per la prima. Questo è `BinExact` nel pacchetto.
2. Con il seme dei test, l'errore maggiore rispetto a `BinExact` è di circa 0.05 per $10^3$ punti e di circa 0.002 per $10^5$ punti. La media di ogni classe è una media di termini indipendenti, quindi la sua deviazione standard è $\sigma / \sqrt{\text{numero di punti}}$ per il @thm:variance-of-sum. Cento volte più punti danno errori circa dieci volte più piccoli; questo seme è stato un po' fortunato.
3. Una classe contiene circa un quinto dei punti, quindi gli errori crescono di circa $\sqrt 5$, fino a circa 0.01. L'errore maggiore rispetto a `BinExact` cade in una classe centrale, dove $Y$ è più dispersa. Rispetto alla curva nel centro della classe, le classi alle estremità sono le peggiori, perché lì la curva è ripida.
4. Classifica per `y`, con `j := int(y * float64(k))` per $0 \le y < 1$, e aggiungi `math.Abs(x)` a `sum[j]`. Dato $Y = y$, la variabile $X$ è uniforme su $(-\sqrt{1 - y^2}, \sqrt{1 - y^2})$, quindi $|X|$ è uniforme su $(0, \sqrt{1 - y^2})$ e $\mathbb{E}[\,|X| \mid Y = y] = \frac12 \sqrt{1 - y^2}$. È la stessa funzione di prima, perché il semidisco dei punti $(|X|, Y)$ non cambia quando si scambiano gli assi.
:::

::: solution exr:ce-lean-tower
Il teorema in Mathlib è

```lean
theorem MeasureTheory.integral_condExp (hm : m ≤ m₀) [hμm : SigmaFinite (μ.trim hm)] :
    ∫ x, (μ[f | m]) x ∂μ = ∫ x, f x ∂μ
```

Una misura di probabilità è finita, quindi la sua restrizione a `m` è finita e quindi σ-finita; Lean trova questa istanza. La dimostrazione è una riga:

```lean
  exact integral_condExp hm
```

Il teorema non richiede l'integrabilità di `Y`: quando `Y` non è integrabile, tutti e due i membri valgono 0 per le convenzioni di Mathlib.
:::

::: solution exr:ce-prediction
1. Scrivi $\mu_X, \mu_Y$ per le medie. Per un $b$ fissato, il miglior $a$ è la media di $Y - bX$ per l'@exr:exp-best-constant, quindi $a = \mu_Y - b \mu_X$. Allora l'errore è $\mathbb{E}[((Y - \mu_Y) - b(X - \mu_X))^2] = \operatorname{Var}(Y) - 2b \operatorname{Cov}(X, Y) + b^2 \operatorname{Var}(X)$. Questo polinomio di secondo grado in $b$ è minimo per $b = \operatorname{Cov}(X, Y) / \operatorname{Var}(X)$, con valore $\operatorname{Var}(Y) - \operatorname{Cov}(X, Y)^2 / \operatorname{Var}(X) = \operatorname{Var}(Y)(1 - \rho^2)$.
2. La regola della torre dà $\mu_Y = \alpha + \beta \mu_X$. Con la @prop:ce-take-out, $\mathbb{E}[XY] = \mathbb{E}[X(\alpha + \beta X)] = \alpha \mu_X + \beta \mathbb{E}[X^2]$. Sottrai $\mu_X \mu_Y = \alpha \mu_X + \beta \mu_X^2$: $\operatorname{Cov}(X, Y) = \beta \operatorname{Var}(X)$. Quindi $\beta = b$ e $\alpha = a$.
3. $\mathbb{E}[Y \mid X] = X + 1$ è lineare, quindi per la parte 2 il miglior predittore lineare è $1 + X$. Verifica: $\operatorname{Cov}(X, Y) = \operatorname{Var}(X) = \frac12$, quindi $b = 1$ e $a = 2 - 1 = 1$.
:::

::: solution exr:ce-poisson-split
1. $\mathbb{P}(K = k, L = l) = \mathbb{P}(N = k + l) \binom{k + l}{k} p^k q^l = e^{-\lambda} \frac{\lambda^{k + l}}{(k + l)!} \cdot \frac{(k + l)!}{k! \, l!} p^k q^l$. Scrivi $e^{-\lambda} = e^{-p\lambda} e^{-q\lambda}$ per ottenere la formula. È un prodotto di una funzione di $k$ e una funzione di $l$, quindi $K$ e $L$ sono indipendenti e di Poisson con medie $p\lambda$ e $q\lambda$.
2. Dato $N = n$, $K$ è binomiale con $n$ e $p$, quindi $\mathbb{E}[K \mid N] = pN$. Inoltre $N = K + L$ con $L$ indipendente da $K$, quindi $\mathbb{E}[N \mid K] = K + q\lambda$.
:::

::: solution exr:ce-general-check
1. Sia $B$ un boreliano. L'evento $\{W \in B\}$ è l'unione di $\{U \le \frac12\}$, se $\frac12 \in B$, e di $\{U > \frac12, U \in B\}$. Sul secondo evento $g(W) = W = U$, quindi i due membri della proprietà 2 coincidono lì. Sul primo evento, $\mathbb{E}[U \mathbf{1}_{\{U \le 1/2\}}] = \int_0^{1/2} u \, du = \frac18$ e $\mathbb{E}[g(W) \mathbf{1}_{\{U \le 1/2\}}] = \frac14 \cdot \frac12 = \frac18$.
2. Sì. $\mathbb{P}(W = 0.7) = \mathbb{P}(U = 0.7) = 0$, quindi $\tilde g(W) = g(W)$ con probabilità 1, e le medie nella proprietà 2 non cambiano.
3. No. L'insieme $B = \{\frac12\}$ dà $\frac18 = g(\frac12) \cdot \frac12$, quindi $g(\frac12) = \frac14$ è obbligato, perché $\mathbb{P}(W = \frac12) = \frac12 > 0$.
:::

::: solution exr:ce-variance-zero
1. Sia $g(x) = \mathbb{E}[Y \mid X = x]$. Nel caso discreto, $\mathbb{E}[\operatorname{Var}(Y \mid X)] = \sum_x p_X(x) \sum_y (y - g(x))^2 p_{Y \mid X}(y \mid x) = \sum_{x, y} (y - g(x))^2 p_{X,Y}(x, y) = \mathbb{E}[(Y - g(X))^2]$. Con una densità, sostituisci le somme con integrali. Questa è la regola della torre per $h(X, Y) = (Y - g(X))^2$.
2. Per il @thm:total-variance, l'uguaglianza vale esattamente quando $\mathbb{E}[\operatorname{Var}(Y \mid X)] = 0$, cioè quando $\mathbb{E}[(Y - \mathbb{E}[Y \mid X])^2] = 0$ per la parte 1. Una variabile non negativa ha media 0 solo quando vale 0 con probabilità 1, per il @thm:markov-inequality.
:::

::: hint exr:ce-slice-limit
Scrivi $\mathbb{P}(Y \le y, \, x \le X \le x + h) = \int_x^{x + h} F(s) \, ds$ e $\mathbb{P}(x \le X \le x + h) = \int_x^{x + h} f_X(s) \, ds$. Dividi tutti e due per $h$. Per continuità in $x$, i due rapporti tendono a $F(x)$ e $f_X(x) > 0$, e $\frac{F(x)}{f_X(x)} = \int_{-\infty}^{y} \frac{f(x, t)}{f_X(x)} \, dt$.
:::

::: hint exr:ce-random-sum-variance
1. Per la legge di Poisson, $\mathbb{E}[N] = \operatorname{Var}(N) = \lambda$, quindi il @thm:wald-identity dà $\lambda \sigma^2 + \mu^2 \lambda = \lambda \, \mathbb{E}[X_1^2]$.
2. $\{N = n\}$ è l'evento che $X_1 = \cdots = X_{n-1} = 0$ e $X_n = 1$. La somma delle prime $N$ indicatrici conta le teste fino alla prima testa, quindi $S = 1$ e $\operatorname{Var}(S) = 0$. Con $\mu = \frac12$, $\sigma^2 = \frac14$, $\mathbb{E}[N] = 2$ e $\operatorname{Var}(N) = 2$, la formula dà $\frac12 + \frac12 = 1$.
3. La dimostrazione usa che, dato $N = n$, i termini conservano la loro legge. Qui, dato $N = n$, i primi $n$ termini sono fissati.
:::

::: hint exr:ce-wald-proof
1. $\{N \ge i\}$ è il complementare di $\{N \le i - 1\}$, che è deciso da $X_1, \ldots, X_{i-1}$. Questi sono indipendenti da $X_i$.
2. Per la parte 1, $\mathbb{E}[X_i \mathbf{1}_{\{N \ge i\}}] = \mu \, \mathbb{P}(N \ge i)$. Somma su $i \le m$ e usa la @prop:tail-formula: $\sum_{i \ge 1} \mathbb{P}(N \ge i) = \mathbb{E}[N]$.
3. $\min(N, m)$ è un tempo d'arresto limitato, quindi $\mathbb{E}[X_1 + \cdots + X_{\min(N, m)}] = \mu \, \mathbb{E}[\min(N, m)]$. Tutti e due i membri crescono con $m$. A destra, il limite è $\mu \, \mathbb{E}[N]$ per la formula della coda. A sinistra, le somme crescono verso $S$, e le medie convergono a $\mathbb{E}[S]$ per il teorema della convergenza monotona, che N6 dimostra.
:::

::: hint exr:ce-mean-independence
1. Questa è la @prop:independent-conditioning.
2. $\mathbb{E}[XY] = \mathbb{E}[X \, \mathbb{E}[Y \mid X]] = \mathbb{E}[X] \, \mathbb{E}[Y]$ per la @prop:ce-take-out.
3. $\operatorname{Cov}(X, X^2) = \mathbb{E}[X^3] - 0 = 0$, ma $\mathbb{E}[Y \mid X] = X^2$ non è costante. Dato $Y = 1$, $X = \pm 1$ con probabilità $\frac12$, e dato $Y = 0$, $X = 0$. Quindi $\mathbb{E}[X \mid Y] = 0 = \mathbb{E}[X]$, e $X$ è indipendente in media da $Y$.
4. In quell'esempio $\mathbb{E}[Y \mid X] = 0 = \mathbb{E}[Y]$, ma $\mathbb{P}(X = 0, Y = 0) = \frac13 \ne \frac13 \cdot \frac13$.
:::

::: hint exr:ce-conditional-jensen
1. Per ogni $x$ con $p_X(x) > 0$, applica il @thm:jensen a una variabile con legge $p_{Y \mid X}(\cdot \mid x)$. La sua media è $g(x) = \mathbb{E}[Y \mid X = x]$, quindi $\varphi(g(x)) \le \mathbb{E}[\varphi(Y) \mid X = x]$.
2. Prendi $\varphi(t) = t^2$ e $\varphi(t) = |t|$, e prendi le medie con la regola della torre.
3. $\mathbb{E}[Y \mid X]$ è il piede della perpendicolare da $Y$ nella @fig:ce-projection, quindi la sua lunghezza $\sqrt{\mathbb{E}[\mathbb{E}[Y \mid X]^2]}$ è al massimo la lunghezza di $Y$.
:::

::: hint exr:ce-borel-kolmogorov
1. Un piccolo rettangolo di angoli ha area $\cos \varphi \, d\lambda \, d\varphi$, e la sfera ha area $4\pi$.
2. Dato $|\Phi| < \varepsilon$, la variabile $\Lambda$ ha densità $\frac{1}{\sin \varepsilon} \int_{-\varepsilon}^{\varepsilon} \frac{\cos \varphi}{4\pi} \, d\varphi = \frac{1}{2\pi}$. È uniforme per ogni $\varepsilon$.
3. Dato $|\Lambda| < \varepsilon$, la variabile $\Phi$ ha densità $\frac12 \cos \varphi$ per ogni $\varepsilon$, con maggiore peso vicino all'equatore.
4. Dopo la rotazione, gli spicchi diventano due fusi attorno al nuovo equatore, sottili ai vecchi poli. Si riducono alla stessa circonferenza della fascia, con una larghezza diversa lungo di essa.
5. Un dispositivo di latitudine dà la fascia e la legge uniforme; un dispositivo di longitudine dà gli spicchi e la densità $\frac12 \cos \varphi$.
:::
