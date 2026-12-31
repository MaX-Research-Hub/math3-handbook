---
title: Soluzioni
source: content/P1-probability/04-expectation/solutions.md
source_hash: "5df4f535"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:exp-discrete
1. $\mathbb{E}[X] = -1 \cdot 0.3 + 0 \cdot 0.5 + 2 \cdot 0.2 = 0.1$.
2. Il guadagno è $998$ con probabilità $0.001$ e $-2$ negli altri casi, quindi il guadagno atteso è $1000 \cdot 0.001 - 2 = -1$ euro.
3. No. $\sum_n n \cdot \frac{6}{\pi^2 n^2} = \frac{6}{\pi^2} \sum_n \frac1n = \infty$ per la @prop:harmonic-diverges. Quindi $\mathbb{E}[X] = \infty$.
:::

::: answer chk:exp-densities
1. La densità è limitata su un intervallo limitato, quindi la media esiste. La funzione integranda $\frac32 x^3$ è dispari, quindi $\mathbb{E}[X] = 0$.
2. $\int_1^\infty x (a - 1) x^{-a} \, dx = (a - 1) \int_1^\infty x^{1 - a} \, dx$ è finito esattamente quando $a > 2$, e allora la media è $\frac{a - 1}{a - 2}$.
3. L'integrale di $|x| f(x)$ diverge, poiché $x f(x)$ decade come $\frac{1}{\pi x}$; la simmetria non aiuta quando tutte e due le metà sono infinite.
:::

::: answer chk:exp-general
1. $\psi_1(1.7) = \min(1, 1.5) = 1$, $\psi_2(1.7) = \min(2, \frac64) = 1.5$ e $\psi_3(1.7) = \min(3, \frac{13}{8}) = 1.625$.
2. No: $\mathbb{E}[|X|] = 3 + \infty = \infty$. Per la @def:expectation-general non ha valore atteso, anche se qualcuno direbbe che vale $-\infty$.
3. $\mathbb{E}[W] = \frac13 \cdot 0 + \frac23 \cdot 1 = \frac23$, con l'argomento dell'@ex:exp-general-bus.
:::

::: answer chk:exp-linearity
1. Dagli esiti: le somme $2, \ldots, 12$ con le frequenze $1, 2, \ldots, 6, \ldots, 1$ danno $\frac{252}{36} = 7$. Per linearità: $3.5 + 3.5 = 7$.
2. Sia $I_k$ l'indicatrice di un sei sul dado $k$. Allora la media è $10 \cdot \frac16 = \frac53$.
3. $\mathbb{E}[1/X] = \frac13 (1 + \frac12 + \frac13) = \frac{11}{18} \approx 0.61$, mentre $1 / \mathbb{E}[X] = \frac12$. Il primo è maggiore.
:::

::: answer chk:exp-variance
1. La media è 5, e $(X - 5)^2 = 25$ sempre, quindi $\operatorname{Var}(X) = 25$ e $\sigma = 5$.
2. La media è $\frac95 \cdot 20 + 32 = 68$ gradi Fahrenheit, e la deviazione standard è $\frac95 \cdot 5 = 9$ gradi Fahrenheit.
3. $\mathbb{E}[X(X - 1)] + \mathbb{E}[X] = \mathbb{E}[X^2]$ per linearità. Sottrai $\mathbb{E}[X]^2$ e usa la @prop:variance-formula.
:::

::: answer chk:exp-inequalities
1. $\mathbb{P}(T \ge 120) \le \frac{60}{120} = \frac12$.
2. $\mathbb{P}(|X - 50| \ge 10) \le \frac{25}{100} = \frac14$, quindi $\mathbb{P}(40 < X < 60) \ge \frac34$.
3. La dimostrazione usa $a \mathbf{1}_A \le X$, che non vale dove $X < 0$. Per $X = \pm 1$ con probabilità uguali, $\mathbb{P}(X \ge 1) = \frac12$, ma $\mathbb{E}[X] / 1 = 0$.
:::

::: answer chk:exp-jensen
1. La radice quadrata è concava su $(0, \infty)$, quindi $\mathbb{E}[\sqrt X] \le \sqrt{\mathbb{E}[X]}$ (per $X > 0$; il caso con il valore 0 segue allo stesso modo da $[0, \infty)$).
2. $\varphi(\mathbb{E}[X]) = 2.5^2 = 6.25$ e $\mathbb{E}[X^2] = \frac{1 + 4 + 9 + 16}{4} = 7.5$.
3. Per $m = 2$, $c = 1$; per $m = -1$, $c = -1$. Per $m = 0$, ogni $c \in [-1, 1]$ funziona.
:::

::: answer chk:exp-tail
1. $\mathbb{P}(X \ge n) = \frac{7 - n}{6}$ per $n = 1, \ldots, 6$, quindi $\mathbb{E}[X] = \frac{6 + 5 + 4 + 3 + 2 + 1}{6} = 3.5$.
2. $\mathbb{E}[X] = \int_0^\infty (1 + x)^{-2} \, dx = 1$. Con l'esponente 1, $\int_0^\infty (1 + x)^{-1} \, dx = \infty$, quindi la media è infinita.
3. $\sum_{n=1}^{20} 1 + 2^{20} \cdot \mathbb{P}(N > 20) = 20 + 1 = 21$ euro.
:::

## Esercizi

::: solution exr:exp-means-variances
1. $\mathbb{E}[X] = \frac1n \cdot \frac{n(n + 1)}{2} = \frac{n + 1}{2}$ e $\mathbb{E}[X^2] = \frac{(n + 1)(2n + 1)}{6}$. Quindi
$$ \operatorname{Var}(X) = \frac{(n + 1)(2n + 1)}{6} - \frac{(n + 1)^2}{4} = \frac{(n + 1)\big(2(2n + 1) - 3(n + 1)\big)}{12} = \frac{n^2 - 1}{12} . $$
Per $n = 6$ ottieni $\frac{35}{12}$, come nell'@ex:exp-variance-examples.
2. $\mathbb{E}[X] = \int_0^1 3x^3 \, dx = \frac34$ e $\mathbb{E}[X^2] = \int_0^1 3x^4 \, dx = \frac35$, quindi $\operatorname{Var}(X) = \frac35 - \frac{9}{16} = \frac{3}{80}$.
3. $\mathbb{E}[X] = -\frac14 + \frac14 = 0$ e $\operatorname{Var}(X) = \mathbb{E}[X^2] = \frac14 + \frac14 = \frac12$.
:::

::: solution exr:exp-lotus-compute
La densità è $\frac12$ su $[0, 2]$.

- $\mathbb{E}[X^3] = \frac12 \int_0^2 x^3 \, dx = \frac12 \cdot 4 = 2$, contro $1^3 = 1$.
- $\mathbb{E}[e^X] = \frac12 \int_0^2 e^x \, dx = \frac{e^2 - 1}{2} \approx 3.19$, contro $e \approx 2.72$.
- $\mathbb{E}\big[\frac{1}{1 + X}\big] = \frac12 \int_0^2 \frac{dx}{1 + x} = \frac{\ln 3}{2} \approx 0.55$, contro $\frac12$.

In ogni caso la media della funzione è maggiore. Tutte e tre le funzioni sono convesse su $[0, 2]$, e il @thm:jensen lo spiega.
:::

::: solution exr:exp-indicators
1. $\mathbf{1}_A$ assume solo i valori 0 e 1, e $0^k = 0$ e $1^k = 1$. Quindi $\mathbf{1}_A^k = \mathbf{1}_A$, e la sua media è $\mathbb{P}(A)$.
2. $\operatorname{Var}(\mathbf{1}_A) = p(1 - p)$ con $p = \mathbb{P}(A)$. È una parabola con massimo $\frac14$ in $p = \frac12$.
3. Tutti e due i membri di ogni identità sono 0 o 1; controlla i quattro casi di un esito dentro o fuori da $A$ e $B$. La linearità dà $\mathbb{E}[\mathbf{1}_A \mathbf{1}_B] = \mathbb{P}(A \cap B)$ e $\mathbb{P}(A \cup B) = \mathbb{P}(A) + \mathbb{P}(B) - \mathbb{P}(A \cap B)$, la regola del @thm:probability-properties.
:::

::: solution exr:exp-markov-chebyshev
1. $\mathbb{P}(X \ge 20) \le \frac{5}{20} = \frac14$.
2. $X \ge 20$ implica $|X - 5| \ge 15$, quindi $\mathbb{P}(X \ge 20) \le \frac{4}{225} \approx 0.018$.
3. $\mathbb{P}(|X - 5| \ge 4) \le \frac{4}{16} = \frac14$, e $\{1 < X < 9\}$ è il complementare di $\{|X - 5| \ge 4\}$. Quindi $\mathbb{P}(1 < X < 9) \ge \frac34$.
:::

::: solution exr:exp-geometric-tail
1. $N \ge n$ significa che i primi $n - 1$ lanci danno croce, quindi $\mathbb{P}(N \ge n) = (1 - q)^{n - 1}$. Per la @prop:tail-formula, $\mathbb{E}[N] = \sum_{n \ge 1} (1 - q)^{n - 1} = \frac{1}{1 - (1 - q)} = \frac1q$.
2. $\min(N, m) \ge n$ vale esattamente quando $N \ge n$ e $n \le m$. Quindi
$$ \mathbb{E}[\min(N, m)] = \sum_{n=1}^{m} (1 - q)^{n - 1} = \frac{1 - (1 - q)^m}{q} . $$
3. Per $q = \frac12$ la media è $2(1 - 2^{-m})$, e $\mathbb{E}[N] = 2$. Serve $1 - 2^{-m} \ge 0.99$, cioè $2^m \ge 100$, quindi $m \ge 7$.
:::

::: solution exr:exp-affine-variance
1. Sia $\mu = \mathbb{E}[X]$. Per linearità, $\mathbb{E}[aX + b] = a\mu + b$, quindi $(aX + b) - (a\mu + b) = a(X - \mu)$. Allora $\operatorname{Var}(aX + b) = \mathbb{E}[a^2 (X - \mu)^2] = a^2 \operatorname{Var}(X)$, sempre per linearità.
2. La deviazione standard di $aX + b$ è $10a$, quindi $a = 1.5$. La media è $1.5 \cdot 50 + b = 100$, quindi $b = 25$.
3. $\mathbb{E}[Z] = (\mu - \mu)/\sigma_X = 0$, e $\operatorname{Var}(Z) = \operatorname{Var}(X)/\sigma_X^2 = 1$ per la parte 1 con $a = 1/\sigma_X$ e $b = -\mu/\sigma_X$.
:::

::: solution exr:exp-empty-boxes
1. Sia $I_k$ l'indicatrice dell'evento «la scatola $k$ è vuota». Ogni pallina evita la scatola $k$ con probabilità $1 - \frac1n$, e le palline sono indipendenti, quindi $\mathbb{P}(I_k = 1) = (1 - \frac1n)^n$. Per linearità il numero atteso di scatole vuote è $n (1 - \frac1n)^n$.
2. $\ln\big((1 - \frac1n)^n\big) = n \ln(1 - \frac1n) = -\frac{\ln(1 - 1/n)}{-1/n} \to -1$, poiché la derivata di $\ln$ in 1 è 1. Per la continuità di $\exp$, $(1 - \frac1n)^n \to e^{-1}$. Quindi circa il $37\%$ delle scatole resta vuoto.
3. La scatola $k$ ha esattamente una pallina quando una delle $n$ palline ci va e le altre $n - 1$ la evitano: la probabilità è $n \cdot \frac1n (1 - \frac1n)^{n-1} = (1 - \frac1n)^{n-1}$. Il numero atteso è $n(1 - \frac1n)^{n-1}$, e anche questo è circa $\frac{n}{e}$.
:::

::: solution exr:exp-best-constant
1. Scrivi $X - c = (X - \mu) + (\mu - c)$ ed espandi:
$$ \mathbb{E}[(X - c)^2] = \mathbb{E}[(X - \mu)^2] + 2(\mu - c) \, \mathbb{E}[X - \mu] + (\mu - c)^2 = \operatorname{Var}(X) + (\mu - c)^2 , $$
poiché $\mathbb{E}[X - \mu] = 0$.
2. Il termine $(\mu - c)^2$ è almeno 0, ed è 0 solo per $c = \mu$. Quindi $c = \mu$ dà l'errore quadratico medio minimo, e questo errore è $\operatorname{Var}(X)$.
3. $\mu = 2$ e $\operatorname{Var}(X) = \frac{4 + 1 + 9}{3} = \frac{14}{3}$. La previsione 1 dà $\frac{14}{3} + 1 = \frac{17}{3}$, che è maggiore.
:::

::: solution exr:exp-exponential-moments
Per $k = 0$ tutti e due i membri valgono 1. Sia $k \ge 1$. L'integrazione per parti dà
$$ \int_0^b x^k \lambda e^{-\lambda x} \, dx = \Big[-x^k e^{-\lambda x}\Big]_0^b + k \int_0^b x^{k-1} e^{-\lambda x} \, dx . $$
Il termine al bordo $-b^k e^{-\lambda b}$ tende a 0 per $b \to \infty$. Quindi $\mathbb{E}[X^k] = \frac{k}{\lambda} \mathbb{E}[X^{k-1}]$ e per induzione $\mathbb{E}[X^k] = \frac{k}{\lambda} \cdot \frac{(k-1)!}{\lambda^{k-1}} = \frac{k!}{\lambda^k}$.

Con $m = \frac1\lambda$ e per linearità,
$$ \mathbb{E}[(X - m)^3] = \mathbb{E}[X^3] - 3m \, \mathbb{E}[X^2] + 3m^2 \, \mathbb{E}[X] - m^3 = \frac{6 - 6 + 3 - 1}{\lambda^3} = \frac{2}{\lambda^3} . $$
È positivo: la legge esponenziale ha una coda lunga a destra.
:::

::: solution exr:exp-running-means
1. Per ogni $x$, $\tan(\pi(u - \frac12)) \le x$ vale esattamente quando $u \le \frac12 + \frac1\pi \arctan x$, poiché $\tan$ è crescente su $(-\frac\pi2, \frac\pi2)$. Quindi la funzione di ripartizione è $\frac12 + \frac1\pi \arctan x$. La sua derivata è $\frac{1}{\pi(1 + x^2)}$, la densità di Cauchy.
2. La funzione `Means` del pacchetto calcola le medie mobili. Il test `TestTable` le stampa per il seme $(2026, 4)$, e dà la tabella della @sec:exp-densities. La colonna normale tende a 0. La colonna di Cauchy non si stabilizza.
3. La funzione `FarFraction` fa le prove. Con il seme $(2026, 4)$, 197 prove di Cauchy su 400 e nessuna prova normale su 400 finiscono fuori da $[-1, 1]$. La media di 1000 campioni di Cauchy standard ha legge di Cauchy standard, quindi cade fuori da $[-1, 1]$ con probabilità $1 - \frac2\pi \arctan 1 = \frac12$, e 197 è vicino a 200. La media di 1000 campioni normali ha deviazione standard $\frac{1}{\sqrt{1000}} \approx 0.03$. Per la disuguaglianza di Chebyshev, la probabilità che cada fuori da $[-1, 1]$ è al più $0.001$, quindi su 400 prove se ne aspettano al più $0.4$ di questo tipo.
:::

::: solution exr:exp-lean-chebyshev
Il teorema di Mathlib ha questo enunciato:

```lean
theorem ProbabilityTheory.meas_ge_le_variance_div_sq {Ω : Type*} {mΩ : MeasurableSpace Ω}
    {μ : Measure Ω} [IsFiniteMeasure μ] {X : Ω → ℝ} (hX : MemLp X 2 μ) {c : ℝ} (hc : 0 < c) :
    μ {ω | c ≤ |X ω - μ[X]|} ≤ ENNReal.ofReal (variance X μ / c ^ 2)
```

Una misura di probabilità è una misura finita, quindi l'istanza `IsFiniteMeasure P` deriva da `IsProbabilityMeasure P`, e la dimostrazione è di una riga:

```lean
open MeasureTheory ProbabilityTheory

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : Ω → ℝ) (hX : MemLp X 2 P) (t : ℝ) (ht : 0 < t) :
    P {ω | t ≤ |X ω - P[X]|} ≤ ENNReal.ofReal (variance X P / t ^ 2) :=
  meas_ge_le_variance_div_sq hX ht
```

La misura di un insieme è un valore in $[0, \infty]$, quindi il limite è racchiuso in `ENNReal.ofReal`. Il teorema non richiede che l'insieme sia misurabile, per il motivo dato nelle note su Lean del Capitolo 1.
:::

::: hint exr:exp-jensen-cases
1. Prendi la retta di supporto $\varphi(m) + c(x - m)$ del @lem:exp-supporting-line in $m = \mathbb{E}[X]$, che appartiene a $I$ come nella dimostrazione del @thm:jensen. Moltiplica $\varphi(x) \ge \varphi(m) + c(x - m)$ per $p_X(x)$ e somma su $x$; le serie convergono assolutamente.
2. Lo stesso con $f_X(x) \, dx$ al posto di $p_X(x)$, e con integrali impropri.
3. Per una $\varphi$ strettamente convessa, la disuguaglianza $\varphi(x) \ge \varphi(m) + c(x - m)$ è stretta per $x \ne m$. Se $\mathbb{P}(X \ne m) > 0$, la differenza $\varphi(X) - \varphi(m) - c(X - m) \ge 0$ è positiva con probabilità positiva, quindi la sua media è positiva (usa la continuità della probabilità sugli eventi in cui la differenza è almeno $\frac1n$).
:::

::: hint exr:exp-cauchy-no-mean
1. La funzione integranda è dispari.
2. $\int_{-b}^{2b} = \int_{b}^{2b}$ per la parte 1, e $\int_b^{2b} \frac{x \, dx}{\pi(1 + x^2)} = \frac{1}{2\pi} \ln \frac{1 + 4b^2}{1 + b^2}$.
3. Usa gli estremi $-b$ e $kb$ per una costante $k > 0$, che danno $\frac{\ln k}{\pi}$; scegli $k = e^{\pi L}$.
4. $|x|^r f(x)$ è limitato intorno a 0 e decade come $|x|^{r - 2}$, e $r - 2 < -1$.
:::

::: hint exr:exp-lyapunov
Poni $Y = |X|^r \ge 0$ e $p = s/r > 1$; la funzione $y^p$ è convessa su $[0, \infty)$. Jensen dà $\mathbb{E}[Y]^p \le \mathbb{E}[Y^p] = \mathbb{E}[|X|^s]$. Anche l'argomento della retta di supporto funziona su $[0, \infty)$, oppure applica Jensen a $Y + \varepsilon$ e fai tendere $\varepsilon \to 0$. Prendi la potenza $1/s$ di tutti e due i membri.
:::

::: hint exr:exp-tail-moments
1. $k^2 = \sum_{n=1}^{k} (2n - 1)$. Scrivi $\mathbb{E}[N^2] = \sum_k k^2 p(k)$ e cambia l'ordine della doppia somma non negativa, come nella dimostrazione della @prop:tail-formula.
2. Integra per parti come nella dimostrazione della parte 2 della @prop:tail-formula, con $-x^k (1 - F(x))$ al posto di $-x(1 - F(x))$.
3. $\mathbb{E}[N^2] = \sum_n (2n - 1)(1 - q)^{n-1} = \frac{2 - q}{q^2}$, quindi $\operatorname{Var}(N) = \frac{1 - q}{q^2}$.
:::

::: hint exr:exp-st-petersburg
1. $\mathbb{P}(Y > b) \le \frac2b$ dalla @sec:exp-tail, e la disuguaglianza di Boole dà al più $\frac{2n}{b_n} = \frac{2}{\log_2 n}$.
2. Il premio troncato conserva i lanci con $2^k \le b_n$, ognuno dei quali aggiunge 1 alla media e $2^k$ a $\mathbb{E}[Y'^2]$. Una somma geometrica dà $\mathbb{E}[Y'^2] \le 2 b_n$.
3. $\operatorname{Var}(S_n') \le 2 n b_n$, quindi $\mathbb{P}(|S_n' - n \mathbb{E}[Y']| > \varepsilon b_n) \le \frac{2}{\varepsilon^2 \log_2 n}$. Inoltre $n \mathbb{E}[Y'] / b_n \to 1$, e $S_n = S_n'$ fuori dall'evento della parte 1. Questo è il metodo di Feller [@feller1945].
4. Un prezzo di $\log_2 n$ euro per ognuna di $n$ partite è equo nel senso che il rapporto tra il premio totale e il prezzo totale tende a 1 in probabilità. Il prezzo equo cresce con il numero di partite.
:::
