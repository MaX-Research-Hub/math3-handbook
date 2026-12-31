---
title: Soluzioni
source: content/P1-probability/10-laws-of-large-numbers/solutions.md
source_hash: "9a20770f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lln-modes
1. Sì, a 0. Per ogni $\varepsilon > 0$, $|X_n| \le \frac1n < \varepsilon$ per ogni $n > \frac1\varepsilon$, quindi $\mathbb{P}(|X_n| > \varepsilon) = 0$ per questi $n$.
2. $|X_n(\omega) - X(\omega)| = \frac1n \to 0$ per ogni esito $\omega$, quindi la convergenza vale per ogni esito, e a maggior ragione quasi certamente.
3. I pezzi che contengono $0.6$ sono $[\frac12, 1]$ (numero 2), $[\frac12, \frac34]$ (numero 5) e $[\frac12, \frac58]$ (numero 11). Quindi $X_n(0.6) = 1$ per $n = 2, 5, 11$.
:::

::: answer chk:lln-weak-law
1. La maggiorazione è $\frac{16}{n \cdot 1^2} \le 0.01$, quindi $n \ge 1600$.
2. Poisson: sì, poiché la varianza è finita. Cauchy: no, poiché non esiste media. La media di $n$ variabili di Cauchy ha ancora la legge di Cauchy, quindi non si stabilizza.
3. I giri sono indipendenti, quindi la probabilità di nero è la stessa dopo 8 rossi. La legge dei grandi numeri non compensa una serie: la diluisce tra molti giri successivi (@pit:lln-no-compensation).
:::

::: answer chk:lln-exponential-bounds
1. Al massimo 450 teste significa $\overline{X}_n - \frac12 \le -0.05$. La coda inferiore del @thm:hoeffding dà $e^{-2 \cdot 1000 \cdot 0.05^2} = e^{-5} \approx 0.0067$.
2. Il passo $\mathbb{P}(X \ge a) = \mathbb{P}(e^{tX} \ge e^{ta})$ richiede una funzione crescente $x \mapsto e^{tx}$, quindi $t \ge 0$. Per $t < 0$ la funzione decresce, e lo stesso ragionamento dà $\mathbb{P}(X \le a) \le e^{-ta} \, \mathbb{E}[e^{tX}]$, una maggiorazione per la coda inferiore.
3. Serve $2e^{-2n \cdot 10^{-6}} \le 10^{-6}$, quindi $n \ge \frac{\ln(2 \cdot 10^6)}{2 \cdot 10^{-6}} \approx 7.25 \cdot 10^6$.
:::

::: answer chk:lln-strong-law
1. $K = \mathbb{E}[(U - \frac12)^4] = \int_{-1/2}^{1/2} y^4 \, dy = \frac{1}{80}$.
2. In tutti e due i termini, il fattore $Y_2$ (o $Y_3$) ha un indice che non compare in nessun altro fattore. Per indipendenza la media è $\mathbb{E}[Y_1^3] \, \mathbb{E}[Y_2] = 0$, e $\mathbb{E}[Y_1^2] \, \mathbb{E}[Y_2] \, \mathbb{E}[Y_3] = 0$.
3. Le variabili $X_i^2$ sono i.i.d. con media $\mathbb{E}[X_1^2] = 2$, e $\mathbb{E}[X_1^8] = 8!$ è finita, quindi si applica il @thm:strong-law-fourth-moment. Il limite è 2.
:::

::: answer chk:lln-monte-carlo
1. L'integrale è $\mathbb{E}[\sqrt{1 - U^2}]$ con $U$ uniforme su $[0, 1]$, ed è uguale a $\frac\pi4$. I valori appartengono a $[0, 1]$, quindi la barra d'errore è $\sqrt{\ln 40 / (2 \cdot 10^4)} \approx 0.0136$.
2. I valori $4 \cdot \mathbf{1}$ appartengono a $[0, 4]$, quindi serve $4\sqrt{\ln 40 / (2n)} \le 0.001$, cioè $n \ge \frac{16 \ln 40}{2 \cdot 10^{-6}} \approx 2.95 \cdot 10^7$.
3. La maggiorazione di Hoeffding dipende solo da $n$, dall'intervallo dei valori e dal rischio. I punti non devono per forza riempire lo spazio. Una regola su griglia richiede una griglia che riempia lo spazio, e con $n$ punti in dimensione $d$ la distanza tra i punti è solo $n^{-1/d}$.
:::

::: answer chk:lln-bernstein
1. $B_n f(x) = \mathbb{E}[(\frac{S_n}{n})^2] = \operatorname{Var}(\frac{S_n}{n}) + x^2 = x^2 + \frac{x(1 - x)}{n}$.
2. $B_n f(x)$ è la media della variabile $f(\frac{S_n}{n}) \ge 0$, e la media di una variabile che è almeno 0 è almeno 0.
3. $B_n f(\frac12) - f(\frac12) = \mathbb{E}[|\frac{S_n}{n} - \frac12|]$, con $S_n$ binomiale con parametri $n$ e $\frac12$. La disuguaglianza di Jensen con $\varphi(y) = y^2$ dà $\mathbb{E}[|Y|]^2 \le \mathbb{E}[Y^2] = \frac{1}{4n}$.
:::

## Esercizi

::: solution exr:lln-sample-size
1. Un dado ha varianza $\frac{35}{12}$. Serve $\frac{35/12}{n \cdot 0.01} \le 0.05$, quindi $n \ge 5833.3$, e $n = 5834$ lanci sono sufficienti.
2. La varianza è $p(1 - p) \le \frac14$. Serve $\frac{1/4}{n \cdot 10^{-4}} \le 0.1$, quindi $n \ge 25000$.
3. Serve $\frac{4}{n \cdot 0.25} \le 0.01$, quindi $n \ge 1600$.
:::

::: solution exr:lln-weak-law-examples
1. Sì: la varianza è 3, e $\overline{X}_n \to 3$.
2. Sì: la varianza è $\frac14$, e $\overline{X}_n \to \frac12$.
3. Sì: la varianza è $\frac23$, e $\overline{X}_n \to 0$.
4. No. La legge di Cauchy non ha media, e $\overline{X}_n$ non converge.
5. La media è $\int_1^\infty \frac32 x^{-3/2} \, dx = 3$, e $\int_1^\infty \frac32 x^{-1/2} \, dx = \infty$. Il @thm:weak-law non si applica, ma si applica la legge debole di Khinchin dell'@exr:lln-truncation, e $\overline{X}_n \to 3$ in probabilità. La legge forte (@thm:strong-law) dà la convergenza quasi certa.
:::

::: solution exr:lln-modes-examples
1. $|X_n| \le \frac1n$, quindi $X_n \to 0$ per ogni esito, e in tutti e tre i modi.
2. Per $U < 1$, $U^n \to 0$, e $\mathbb{P}(U < 1) = 1$. Quindi $X_n \to 0$ quasi certamente, e quindi in probabilità e in distribuzione.
3. Per $U > 0$, $X_n = 0$ appena $\frac1n < U$. Quindi $X_n \to 0$ quasi certamente, e negli altri due modi. Ma $\mathbb{E}[X_n] = n \cdot \frac1n = 1$ per ogni $n$, e il limite ha media 0. La convergenza in probabilità non conserva le medie.
4. $X_n$ è $U$ per $n$ pari e $-U$ per $n$ dispari. Queste hanno leggi diverse, uniforme su $[0, 1]$ e su $[-1, 0]$, quindi le funzioni di ripartizione non convergono, e $X_n$ non converge in nessuno dei tre modi.
:::

::: solution exr:lln-chernoff-binomial
1. Per $t \ge 0$, il @thm:chernoff-bound dà $\mathbb{P}(S_n \ge an) \le e^{-tan} (1 - p + pe^t)^n = e^{-n g(t)}$ con $g(t) = ta - \ln(1 - p + pe^t)$. Poi $g'(t) = 0$ quando $\frac{pe^t}{1 - p + pe^t} = a$, cioè $e^t = \frac{a(1 - p)}{p(1 - a)}$, che è maggiore di 1 poiché $a > p$. Sostituisci questo valore in $g$: $1 - p + pe^t = \frac{1 - p}{1 - a}$, e $g(t) = a \ln \frac{a(1 - p)}{p(1 - a)} - \ln\frac{1 - p}{1 - a} = D(a \| p)$.
2. $D(p \| p) = 0$. Come funzione di $a$, $\frac{\partial D}{\partial a} = \ln\frac ap - \ln\frac{1 - a}{1 - p}$, che è 0 in $a = p$, e $\frac{\partial^2 D}{\partial a^2} = \frac{1}{a(1 - a)} \ge 4$. Per il teorema di Taylor in $a$ attorno a $p$, $D(a \| p) \ge \frac12 \cdot 4 (a - p)^2 = 2(a - p)^2 > 0$. Quindi la maggiorazione di Chernoff è almeno buona quanto quella di Hoeffding $e^{-2n(a - p)^2}$.
3. $D(0.2 \| 0.1) = 0.2 \ln 2 + 0.8 \ln\frac89 \approx 0.0444$, e la maggiorazione è $e^{-4.44} \approx 0.012$. Chebyshev dà $\frac{100 \cdot 0.09}{10^2} = 0.09$. Il valore esatto è $0.0020$. Chernoff è 6 volte troppo grande, e Chebyshev 45 volte.
:::

::: solution exr:lln-chernoff-poisson
1. Per $t \ge 0$, $\mathbb{P}(X \ge a) \le e^{-ta + \lambda(e^t - 1)}$. L'esponente è minimo in $e^t = \frac a\lambda > 1$, dove vale $-a \ln\frac a\lambda + a - \lambda$. Quindi $\mathbb{P}(X \ge a) \le e^{-\lambda} e^a \left(\frac\lambda a\right)^a = e^{-\lambda} \left(\frac{e\lambda}{a}\right)^a$.
2. $e^{-2} (e/3)^6 \approx 0.075$. Il valore esatto è $0.0166$, e la disuguaglianza di Markov dà $\frac26 \approx 0.33$.
:::

::: solution exr:lln-chernoff-normal
1. $\mathbb{P}(Z \ge a) \le e^{-ta + t^2/2}$ per $t \ge 0$, e $t = a$ dà $e^{-a^2/2}$.
2. $e^{-4.5} \approx 0.0111$ è circa 8 volte il valore vero $0.00135$. Chebyshev dà $\mathbb{P}(|Z| \ge 3) \le \frac19 \approx 0.111$, contro il valore vero $0.0027$.
3. $\overline{Z}_n$ ha funzione generatrice dei momenti $e^{t^2/(2n)}$ per il @thm:mgf-sum-independent, quindi $\mathbb{P}(\overline{Z}_n \ge \varepsilon) \le e^{-t\varepsilon + t^2/(2n)}$, e $t = n\varepsilon$ dà $e^{-n\varepsilon^2/2}$.
:::

::: solution exr:lln-typewriter
1. La generazione $k$ ha i $2^k$ pezzi di lunghezza $2^{-k}$, e hanno i numeri $n = 2^k - 1, \ldots, 2^{k+1} - 2$, cioè $n + 1 = 2^k + j$ con $0 \le j < 2^k$. Il pezzo $j$ della generazione è $[\frac{j}{2^k}, \frac{j+1}{2^k}]$. Quindi $\mathbb{P}(X_n \ne 0) = 2^{-k}$, e $k \to \infty$ per $n \to \infty$. Per ogni $\varepsilon > 0$, $\mathbb{P}(|X_n| > \varepsilon) \le 2^{-k} \to 0$.
2. I pezzi della generazione $k$ coprono $[0, 1]$, quindi $\omega$ appartiene a uno di questi, e allora $X_n(\omega) = 1$ per il suo numero $n$. Per $k \ge 2$, qualche pezzo della generazione $k$ non contiene $\omega$, quindi $X_n(\omega) = 0$ per qualche $n$ della generazione. Quindi la sequenza assume tutti e due i valori 0 e 1 infinite volte, e non converge.
3. Prendi $n_k = 2^k - 1$, il primo pezzo $[0, 2^{-k}]$ di ogni generazione. Per $\omega > 0$, $X_{n_k}(\omega) = 0$ appena $2^{-k} < \omega$. Quindi $X_{n_k} \to 0$ tranne che su $\{0\}$, un evento di probabilità 0.
:::

::: solution exr:lln-subsequence
Per ogni $k$, $\mathbb{P}(|X_n - X| > 2^{-k}) \to 0$ per $n \to \infty$, quindi possiamo scegliere $n_k > n_{k-1}$ con $\mathbb{P}(|X_{n_k} - X| > 2^{-k}) \le 2^{-k}$. Sia $A_k$ questo evento. Allora $\sum_k \mathbb{P}(A_k) \le 1 < \infty$, e per il @thm:borel-cantelli-first solo un numero finito di $A_k$ si verifica, quasi certamente. Fuori dall'evento «infiniti $A_k$», si ha $|X_{n_k} - X| \le 2^{-k}$ per ogni $k$ sufficientemente grande, quindi $X_{n_k} \to X$.
:::

::: solution exr:lln-constant-limit
La costante $c$ ha funzione di ripartizione $F(x) = 0$ per $x < c$ e $F(x) = 1$ per $x \ge c$, e ogni $x \ne c$ è un punto di continuità. Sia $\varepsilon > 0$. Allora
$$ \mathbb{P}(|X_n - c| > \varepsilon) \le F_n(c - \varepsilon) + 1 - F_n(c + \varepsilon) . $$
Per $n \to \infty$, $F_n(c - \varepsilon) \to 0$ e $F_n(c + \varepsilon) \to 1$. Quindi il secondo membro tende a 0.
:::

::: solution exr:lln-uncorrelated
1. $\operatorname{Var}(S_n) = \sum_i \operatorname{Var}(X_i) + \sum_{i \ne j} \operatorname{Cov}(X_i, X_j) \le n\sigma^2$. Quindi la disuguaglianza di Chebyshev dà $\mathbb{P}(|\overline{X}_n - \mu| \ge \varepsilon) \le \frac{\sigma^2}{n\varepsilon^2} \to 0$, come nella dimostrazione del @thm:weak-law.
2. Ogni $X_n$ vale $\pm 1$ con probabilità $\frac12$, quindi $\mathbb{E}[X_n] = 0$ e $\operatorname{Var}(X_n) = 1$. Il prodotto di due termini diversi è un prodotto di $Y$ in cui qualche $Y_i$ compare esattamente una volta: per esempio $Y_1 \cdot Y_1 Y_2 = Y_2$. La sua media è 0, quindi i termini sono a due a due non correlati. Non sono indipendenti: $X_1 X_2 X_3 = Y_1^2 Y_2^2 = 1$ per ogni esito, mentre per termini indipendenti $\mathbb{E}[X_1 X_2 X_3] = \mathbb{E}[X_1] \, \mathbb{E}[X_2] \, \mathbb{E}[X_3] = 0$. Per la parte 1, $\overline{X}_n \to 0$ in probabilità.
3. $\operatorname{Var}(S_n) \le n\sigma^2 + 2n \sum_{k \ge 1} c^k = n\left(\sigma^2 + \frac{2c}{1 - c}\right)$, quindi la maggiorazione della parte 1 vale con una costante maggiore.
:::

::: solution exr:lln-hoeffding-poll
1. Chebyshev: $\frac{1/4}{n \cdot 0.0004} \le 0.01$ dà $n \ge 62500$. Hoeffding: $2e^{-2n \cdot 0.0004} \le 0.01$ dà $n \ge \frac{\ln 200}{0.0008} \approx 6623$.
2. La semilarghezza è $\sqrt{\ln 40 / 5000} \approx 0.027$, quindi l'intervallo è $[0.493, 0.547]$. Contiene valori inferiori a $\frac12$, quindi, con questo rischio, il sondaggio non permette di dire che la maggior parte delle persone è d'accordo.
3. La disuguaglianza di Boole dà $20 \cdot 0.05 = 1$, che non dice niente. Se i sondaggi sono indipendenti, la probabilità che tutti e 20 gli intervalli contengano il rispettivo $p$ è almeno $0.95^{20} \approx 0.36$, quindi qualche intervallo non contiene il suo $p$ con probabilità fino a $0.64$. Per avere un rischio $0.05$ su tutto l'anno, ogni sondaggio deve avere rischio $0.0025$.
:::

::: solution exr:lln-hoeffding-sum
1. Qui $\sum (b_i - a_i)^2 = 100$, e le due code insieme danno $\mathbb{P}(|S| \ge s) \le 2e^{-2s^2/100}$. Per $s = 10$ si ha $2e^{-2} \approx 0.27$, e per $s = 20$ si ha $2e^{-8} \approx 0.00067$.
2. $\operatorname{Var}(S) = \frac{100}{12} \approx 8.33$. Chebyshev dà $\frac{8.33}{100} \approx 0.083$ per $s = 10$ e $\frac{8.33}{400} \approx 0.021$ per $s = 20$.
3. Chebyshev è migliore per 10 euro, e Hoeffding per 20 euro. La disuguaglianza di Hoeffding usa solo l'intervallo di ogni errore, e un intervallo di lunghezza 1 consente una varianza fino a $\frac14$, tre volte la varianza vera. La disuguaglianza di Chebyshev usa la varianza vera, ma la sua maggiorazione decresce solo come $\frac{1}{s^2}$. Lontano nella coda, il decadimento esponenziale vince.
:::

::: solution exr:lln-monte-carlo-ball
1. La funzione `BallVolume` del pacchetto fa questo, e il test `TestBallVolume` lo esegue con il seme $(2026, 10)$. Restituisce $3.174 \pm 13.9$ per $n = 10^4$, $2.734 \pm 4.40$ per $n = 10^5$ e $2.557 \pm 1.39$ per $n = 10^6$. Il volume vero è $2.550$.
2. La maggiorazione di Hoeffding usa solo l'intervallo $[0, 1024]$ dei valori. La maggior parte dei valori è 0, e la varianza $1024^2 \hat p(1 - \hat p)$ è circa 400 volte più piccola del quadrato dell'intervallo. La barra del Capitolo 11 usa la varianza, e il test stampa $1.12$, $0.33$ e $0.10$. La barra della disuguaglianza di Hoeffding vale per ogni $n$, e la barra del Capitolo 11 vale solo nel limite.
3. Il test `TestPiCoverageSmall` fa questo con il seme $(2026, 11)$: 998 su 1000 intervalli contengono $\pi$. La garanzia è 900 in media, e la maggiorazione non è precisa.
:::

::: solution exr:lln-lean-strong-law
Il teorema di Mathlib ha le stesse condizioni, scritte con la notazione `X i ⟂ᵢ[μ] X j` per `IndepFun (X i) (X j) μ`. Quindi la dimostrazione è una sola riga:

```lean
open MeasureTheory ProbabilityTheory Filter Topology Finset

example {Ω : Type*} [MeasurableSpace Ω] (P : Measure Ω) [IsProbabilityMeasure P]
    (X : ℕ → Ω → ℝ) (hint : Integrable (X 0) P)
    (hindep : Pairwise fun i j => IndepFun (X i) (X j) P)
    (hident : ∀ i, IdentDistrib (X i) (X 0) P P) :
    ∀ᵐ ω ∂P, Tendsto (fun n : ℕ => (∑ i ∈ range n, X i ω) / n) atTop (𝓝 P[X 0]) :=
  strong_law_ae_real X hint hindep hident
```

Il teorema `MeasureTheory.tendstoInMeasure_of_tendsto_ae` afferma che la convergenza quasi certa implica la convergenza in misura, per una misura finita, se ogni funzione è fortemente misurabile quasi ovunque. Questo è la @prop:as-implies-probability, e trasforma la legge forte nella legge debole. Mathlib richiede solo l'indipendenza a due a due. La dimostrazione di Etemadi dà questa forma più forte [@etemadi1981].
:::

::: hint exr:lln-strong-law-details
1. Sviluppa $T_n^4$. Solo i termini $Y_i^4$ e $Y_i^2 Y_j^2$ con $i \ne j$ hanno media non nulla, come nella dimostrazione del @thm:strong-law-fourth-moment, e ce ne sono, nell'ordine, $n$ e $3n(n - 1)$.
2. $T_2$ assume i valori $2, 0, 0, -2$, quindi $\mathbb{E}[T_2^4] = 8 = 2 \cdot 1 + 3 \cdot 2 \cdot 1$.
3. $\mathbb{P}(|\overline{X}_{k^2} - \mu| > \varepsilon) \le \frac{\sigma^2}{k^2 \varepsilon^2}$, e $\sum_k \frac{1}{k^2} < \infty$.
4. Per $X_i \ge 0$, $S_{k^2} \le S_n \le S_{(k+1)^2}$. Dividi per $n$, e usa $\frac{(k + 1)^2}{k^2} \to 1$.
:::

::: hint exr:lln-bernstein-lipschitz
1. $|B_n f(x) - f(x)| \le L \, \mathbb{E}[|\frac{S_n}{n} - x|]$, e la disuguaglianza di Jensen con $y^2$ dà $\mathbb{E}[|Y|] \le \sqrt{\mathbb{E}[Y^2]}$.
2. Usa lo sviluppo di Taylor dell'@ex:lln-bernstein-sine. Il termine del primo ordine ha media 0, e il secondo è al massimo $\frac12 \lVert f'' \rVert \frac{x(1 - x)}{n}$.
3. Per $\sin(2\pi x)$, la parte 2 dà $\frac{4\pi^2}{8n} \approx \frac{4.93}{n}$, e gli errori calcolati sono vicini a $\frac{3.9}{n}$.
:::


::: hint exr:lln-truncation
1. La disuguaglianza di Boole dà la prima affermazione. Per la seconda, $cn \, \mathbf{1}_{\{|X_1| > cn\}} \le |X_1| \mathbf{1}_{\{|X_1| > cn\}}$, e la media del secondo membro tende a 0 per $n \to \infty$, poiché $X_1$ è integrabile.
2. $|\mathbb{E}[Y_{n,1}] - \mu| \le \mathbb{E}[|X_1| \mathbf{1}_{\{|X_1| > \varepsilon^3 n\}}] \to 0$.
3. $Y_{n,1}^2 \le \varepsilon^3 n \, |X_1|$.
4. $\mathbb{P}(|\frac1n \sum_i Y_{n,i} - \mathbb{E}[Y_{n,1}]| > \varepsilon) \le \frac{\varepsilon^3 n \, \mathbb{E}[|X_1|]}{n \varepsilon^2} = \varepsilon \, \mathbb{E}[|X_1|]$. Insieme alle parti 1 e 2, $\limsup_n \mathbb{P}(|\overline{X}_n - \mu| > 2\varepsilon) \le \varepsilon \, \mathbb{E}[|X_1|]$ per ogni $\varepsilon$. Questo è il metodo di Khinchin [@khinchin1929].
:::

::: hint exr:lln-borel-normal
1. L'evento $\{D_1 = d_1, \ldots, D_k = d_k\}$ è un intervallo di lunghezza $10^{-k}$.
2. Applica il @cor:lln-frequency agli eventi $\{D_i = d\}$.
3. Per un blocco $w$ di lunghezza $k$ e una classe $r$, gli eventi «il blocco $w$ inizia alla posizione $mk + r$», per $m = 0, 1, 2, \ldots$, usano insiemi di cifre disgiunti. Quindi sono indipendenti, ognuno con probabilità $10^{-k}$. La frequenza su tutte le posizioni è la media delle $k$ frequenze di classe.
4. Un'unione numerabile di eventi di probabilità 0 ha probabilità 0. Ogni numero razionale non è normale in base 10, poiché le sue cifre si ripetono; per esempio $\frac13 = 0.333\ldots$. L'articolo di Borel del 1909 è la fonte [@borel1909].
:::
