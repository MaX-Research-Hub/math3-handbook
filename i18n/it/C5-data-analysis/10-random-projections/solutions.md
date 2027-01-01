---
title: Soluzioni
source: content/C5-data-analysis/10-random-projections/solutions.md
source_hash: "fb5a2987"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:jll-opening
1. Ciascun pixel di una bitmap è 0 o 1, quindi ogni elemento di $x - y$ è $-1$, 0 o 1. Il suo quadrato è 1 esattamente dove i pixel differiscono, e $\lVert x - y \rVert^2$ somma questi quadrati.
2. Un'applicazione lineare soddisfa $f(x) - f(y) = f(x - y)$. Quindi la distanza al quadrato delle immagini è la lunghezza al quadrato di $f(x - y)$, che in media è uguale a $\lVert x - y \rVert^2$.
3. La differenza tra due punteggi è la proiezione ortogonale di $x - y$ sullo spazio generato dalle prime $k$ direzioni principali, scritta in una base ortonormale. Una proiezione ortogonale non allunga mai un vettore. La media viene sottratta da entrambi i punti, quindi si cancella in $x - y$.
:::

::: answer chk:jll-subgaussian
1. $\operatorname{E} e^{tX} = \frac12 e^t + \frac12 e^{-t} = \cosh t$. La variabile appartiene a $[-1, 1]$, quindi la @prop:jll-gaussian-bounded dà il parametro $2^2/4 = 1$. La variabile $3X$ appartiene a $[-3, 3]$, e la proposizione dà $6^2/4 = 9$, che è anche $3^2 \cdot 1$.
2. In generale no. $X + X = 2X$ appartiene a $\operatorname{subG}(4\sigma^2)$, e per un segno casuale nessun parametro più piccolo funziona (@exr:jll-independence). I due termini non sono indipendenti.
3. $P(\lvert S - 50 \rvert \ge 20) \le 2 e^{-2 \cdot 400/100} = 2 e^{-8}$, che è circa $6.7 \cdot 10^{-4}$.
:::

::: answer chk:jll-norm
1. Per l'@eq:jll-chi, $\lVert f(x) \rVert^2 = \lVert x \rVert^2 Q/k$ con $Q \sim \chi^2(k)$. Quindi la media è $\lVert x \rVert^2$ e la varianza è $\lVert x \rVert^4 \cdot 2k/k^2 = 2 \lVert x \rVert^4 / k$.
2. La stima è 1.318, che è maggiore di 1, e ogni probabilità è al più 1.
3. $(r^{\mathsf T} x)^2 = (r_1 + r_2)^2$ vale 4 quando i due segni coincidono e 0 quando differiscono, ciascuno con probabilità $\frac12$. Quindi $\operatorname{E} (r^{\mathsf T} x)^2 = 2 = \lVert x \rVert^2$, e $\operatorname{E} \lVert Rx \rVert^2 / k = 2$.
:::

::: answer chk:jll-lemma
1. Una coppia con $x_i = x_j$ soddisfa l'@eq:jll-keep con $0 \le 0 \le 0$ per ogni $f$, quindi non fallisce mai. La dimostrazione usa la linearità in $f(x_i) - f(x_j) = f(x_i - x_j)$, che riduce la coppia a una questione su un singolo vettore fisso.
2. Poiché $\ln n^2 = 2 \ln n$, il secondo membro raddoppia. Per $\varepsilon = 0.25$ il denominatore è $\frac1{32} - \frac1{192} = \frac5{192}$ al posto di $\frac1{12}$. Quindi il secondo membro cresce del fattore $\frac{192}{60} = 3.2$.
3. Quando $48 \ln n < 1024$, cioè $n < e^{64/3}$, che è circa $1.8 \cdot 10^9$.
:::

::: answer chk:jll-subspace
1. Entrambi i membri dell'@eq:jll-embedding vengono moltiplicati per $c^2$ quando $v$ viene sostituito con $cv$. Quindi la disuguaglianza vale per $v \ne 0$ quando vale per $v / \lVert v \rVert$, e vale per $v = 0$.
2. I due punti sono alla distanza 2. Per $\rho \le 2$ una $\rho$-rete deve contenere entrambi i punti, e per $\rho > 2$ ne basta uno. La stima $1 + 2/\rho$ è almeno 2 esattamente quando $\rho \le 2$.
3. La riga $i$ di $GU$ è $g_i^{\mathsf T} U$, dove $g_i$ è la riga $i$ di $G$. L'elemento $j$ è $g_i^{\mathsf T} u_j$, che è normale con varianza $\lVert u_j \rVert^2 = 1$ per il @thm:normal-affine. Due elementi della stessa riga hanno covarianza $u_j^{\mathsf T} u_l = 0$, e un vettore congiuntamente normale con elementi non correlati ha elementi indipendenti. Righe diverse sono indipendenti.
:::

::: answer chk:jll-sketch
1. $Xb - y = [X \ y] \begin{bmatrix} b \\ -1 \end{bmatrix}$ è una combinazione lineare delle colonne di $[X \ y]$.
2. Il fattore moltiplica $\lVert S(Xb - y) \rVert$ per $1/\sqrt{m}$ per ogni $b$. Un fattore positivo non cambia il $b$ che dà il minimo.
3. Il rapporto al quadrato è al più $(1 + 0.5)/(1 - 0.5) = 3$, quindi il rapporto tra le norme è al più $\sqrt{3}$.
:::

::: answer chk:jll-randomized
1. La riga $i$ di $A \Omega$ è $a_i^{\mathsf T} \Omega = (\Omega^{\mathsf T} a_i)^{\mathsf T}$. La matrice $\Omega^{\mathsf T}$ è una matrice $\ell \times n$ a elementi normali standard indipendenti, la stessa per ogni riga. Quindi ogni riga è l'immagine di $a_i$ sotto una singola proiezione casuale gaussiana, senza il fattore $1/\sqrt{\ell}$.
2. La disuguaglianza centrale, $\lVert f(x_i) - f(x_{j'}) \rVert^2 \le \lVert f(x_i) - f(x_j) \rVert^2$.
3. Molte distanze al quadrato tra le bitmap sono uguali. Quindi l'insieme degli indici dei 10 più vicini non è unico, e un vicino alla stessa distanza del decimo è vicino quanto tutti gli altri.
:::

## Soluzioni

::: solution exr:jll-mean-variance
Per l'@eq:jll-chi, $\lVert f(x) \rVert^2 = \lVert x \rVert^2 Q / k$ con $Q \sim \chi^2(k)$, e $Q$ ha media $k$ e varianza $2k$ (@prop:sdist-chi-squared-mgf). Quindi
$$ \operatorname{E} \lVert f(x) \rVert^2 = \lVert x \rVert^2 , \qquad \operatorname{Var} \lVert f(x) \rVert^2 = \frac{\lVert x \rVert^4}{k^2} \cdot 2k = \frac{2 \lVert x \rVert^4}{k} . $$
Il rapporto ha deviazione standard $\sqrt{2/k}$, che è al più 0.1 quando $k \ge 200$.
:::

::: solution exr:jll-million
Per $\varepsilon = 0.1$ il denominatore è $\frac{1}{200} - \frac{1}{3000} = \frac{7}{1500}$, e $4 \ln 10^6 = 24 \ln 10$. Quindi $k \ge 24 \ln 10 \cdot \frac{1500}{7} = 11841.9$, e servono 11842 righe. Per $\varepsilon = 0.2$ il denominatore è $\frac{13}{750}$, e $k \ge 24 \ln 10 \cdot \frac{750}{13} = 3188.2$, quindi 3189 righe. Per $n = 10^9$ e $\varepsilon = 0.1$, $4 \ln n = 36 \ln 10$ e $k \ge 17762.8$, quindi 17763 righe. Mille volte più punti costano la metà delle righe in più. Dimezzare la distorsione costa più del triplo delle righe.
:::

::: solution exr:jll-sign-proxy
$\operatorname{E} X = 0$ e $\operatorname{E} e^{tX} = \cosh t$. Le due serie sono
$$ \cosh t = \sum_{j \ge 0} \frac{t^{2j}}{(2j)!} , \qquad e^{t^2/2} = \sum_{j \ge 0} \frac{t^{2j}}{2^j \, j!} . $$
Il prodotto $(2j)!$ contiene i $j$ fattori pari $2, 4, \dots, 2j$, il cui prodotto è $2^j j!$. Quindi $(2j)! \ge 2^j j!$, ogni termine della prima serie è al più il termine della seconda, e $\cosh t \le e^{t^2/2}$.
:::

::: solution exr:jll-uniform-proxy
1. $\operatorname{E} e^{tU} = \frac12 \int_{-1}^1 e^{tu} \, du = \frac{e^t - e^{-t}}{2t} = \frac{\sinh t}{t}$.
2. Le due serie sono
$$ \frac{\sinh t}{t} = \sum_{j \ge 0} \frac{t^{2j}}{(2j + 1)!} , \qquad e^{t^2/6} = \sum_{j \ge 0} \frac{t^{2j}}{6^j \, j!} . $$
Dimostriamo che $(2j + 1)! \ge 6^j j!$. Per $j = 0$ entrambi i membri valgono 1. Passando da $j$ a $j + 1$ il primo membro guadagna il fattore $(2j + 2)(2j + 3) = 2(j + 1)(2j + 3)$, e il secondo membro il fattore $6(j + 1)$, che non è maggiore poiché $2j + 3 \ge 3$. Tutti i termini sono non negativi, quindi $\sinh(t)/t \le e^{t^2/6}$. Con $\operatorname{E} U = 0$, questo dice $U \in \operatorname{subG}(\frac13)$.
3. Per l'@exr:jll-variance-proxy ogni parametro di varianza è almeno $\operatorname{Var} U = \frac13$.
:::

::: solution exr:jll-coins
Ciascun lancio appartiene a $[0, 1]$, quindi $\sum_i (b_i - a_i)^2 = 1000$, e le due code dell'@eq:jll-hoeffding danno
$$ P(\lvert S - 500 \rvert \ge s) \le 2 e^{-2 s^2 / 1000} = 2 e^{-s^2/500} . $$
Per $s = 50$ la stima è $2 e^{-5} = 0.0135$. La stima è al più 0.01 quando $s^2 \ge 500 \ln 200$, cioè $s \ge 51.47$, quindi il numero intero minimo è $s = 52$. La deviazione standard di $S$ è $\sqrt{250}$, e 52 è compresa tra 3 e 4 deviazioni standard.
:::

::: solution exr:jll-variance-proxy
La stima @eq:jll-subgaussian in $t$ e in $-t$ dà $\operatorname{E} e^{\lvert tX \rvert} \le \operatorname{E} e^{tX} + \operatorname{E} e^{-tX} < \infty$. Quindi la funzione generatrice dei momenti è finita intorno a 0, e
$$ \operatorname{E} e^{tX} = 1 + t \operatorname{E} X + \frac{t^2}{2} \operatorname{E} X^2 + o(t^2) , \qquad e^{\sigma^2 t^2 / 2} = 1 + \frac{\sigma^2 t^2}{2} + o(t^2) . $$
Se $\operatorname{E} X = \mu \ne 0$, allora per $t$ piccolo con il segno di $\mu$ il primo membro è $1 + t\mu + o(t)$, maggiore del secondo membro. Quindi l'@eq:jll-subgaussian impone $\mu = 0$. Poi si sottrae 1, si divide per $t^2$ e si fa $t \to 0$: $\operatorname{E} X^2 \le \sigma^2$. Poiché la media è 0, questa è la varianza.
:::

::: solution exr:jll-tail-moments
$$ \operatorname{E} X^2 = \int_0^\infty 2s \, P(\lvert X \rvert \ge s) \, ds \le \int_0^\infty 4s \, e^{-s^2/2} \, ds = \Big[ -4 e^{-s^2/2} \Big]_0^\infty = 4 . $$
L'@exr:jll-variance-proxy dà la stima migliore $\operatorname{E} X^2 \le 1$. La stima della coda perde un fattore perché dimentica la funzione generatrice dei momenti.
:::

::: solution exr:jll-independence
1. Un segno casuale appartiene a $\operatorname{subG}(1)$ per la @prop:jll-gaussian-bounded, e il @thm:jll-subgaussian-sum con $a_1 = a_2 = 1$ dà $X + X' \in \operatorname{subG}(2)$.
2. $\operatorname{E} e^{2tX} = \frac12 (e^{2t} + e^{-2t}) = \cosh 2t$. Le serie danno
$$ \cosh 2t - e^{t^2} = (1 + 2t^2 + O(t^4)) - (1 + t^2 + O(t^4)) = t^2 + O(t^4) , $$
che è positivo per $t \ne 0$ piccolo. Quindi l'@eq:jll-subgaussian non vale per $\sigma^2 = 2$.
3. È 4: $2X \in \operatorname{subG}(4)$ per scala, e $\operatorname{Var} 2X = 4$, quindi per l'@exr:jll-variance-proxy nessun parametro più piccolo funziona.
:::

::: solution exr:jll-signs-mean
Per una riga $r$, sia $Y = (r^{\mathsf T} x)^2 = \sum_j x_j^2 + 2 \sum_{j < l} r_j r_l x_j x_l$. Ciascun prodotto $r_j r_l$ con $j < l$ è un segno casuale. Due prodotti di coppie diverse sono non correlati, poiché $\operatorname{E} r_j r_l r_{j'} r_{l'} = 0$ a meno che le coppie non coincidano. Quindi $\operatorname{E} Y = \lVert x \rVert^2$ e
$$ \operatorname{Var} Y = 4 \sum_{j < l} x_j^2 x_l^2 = 2 \Big( \lVert x \rVert^4 - \sum_j x_j^4 \Big) . $$
Le $k$ righe sono indipendenti, quindi $\lVert Rx \rVert^2 / k$ ha media $\lVert x \rVert^2$ e varianza $\operatorname{Var} Y / k$. Questa non è mai maggiore della varianza gaussiana $2 \lVert x \rVert^4 / k$. È 0 esattamente quando $\sum_j x_j^4 = \lVert x \rVert^4$, cioè quando $x$ ha al più un elemento non nullo. Allora $\lVert Rx \rVert^2 = k \lVert x \rVert^2$ per ogni $R$.
:::

::: solution exr:jll-inner-products
Per linearità, $f(x)^{\mathsf T} f(y) = \frac14 (\lVert f(x + y) \rVert^2 - \lVert f(x - y) \rVert^2)$. Sottraiamo $x^{\mathsf T} y = \frac14 (\lVert x + y \rVert^2 - \lVert x - y \rVert^2)$:
$$ \lvert f(x)^{\mathsf T} f(y) - x^{\mathsf T} y \rvert \le \frac{\varepsilon}{4} \big( \lVert x + y \rVert^2 + \lVert x - y \rVert^2 \big) = \frac{\varepsilon}{4} \big( 2 \lVert x \rVert^2 + 2 \lVert y \rVert^2 \big) . $$
Applica il @thm:jll-lemma ai $2n$ punti $x_1, \dots, x_n, -x_1, \dots, -x_n$. Le loro differenze includono $x_i - x_j$ e $x_i + x_j$. Per vettori unitari l'errore è allora al più $\varepsilon$, con $\ln (2n)$ al posto di $\ln n$ nell'@eq:jll-bound.
:::

::: solution exr:jll-lean-mgf
Il lemma `mgf_id_gaussianReal` di Mathlib enuncia la funzione generatrice dei momenti di `gaussianReal μ v` come la funzione `fun t => Real.exp (μ * t + v * t ^ 2 / 2)`. Quindi una riscrittura chiude il primo obiettivo. Per la legge normale standard la riscrittura lascia `Real.exp (0 * t + 1 * t ^ 2 / 2) = Real.exp (t ^ 2 / 2)`, a meno della conversione di `v` nei reali. Poi `simp` elimina i fattori 0 e 1.

```lean
import Mathlib.Probability.Distributions.Gaussian.Real

open ProbabilityTheory

theorem jll_mgf_normal (μ : ℝ) (v : NNReal) (t : ℝ) :
    mgf id (gaussianReal μ v) t = Real.exp (μ * t + v * t ^ 2 / 2) := by
  rw [mgf_id_gaussianReal]

theorem jll_mgf_std_normal (t : ℝ) :
    mgf id (gaussianReal 0 1) t = Real.exp (t ^ 2 / 2) := by
  rw [mgf_id_gaussianReal]
  simp
```
:::

::: solution exr:jll-chi-best
1. Sia $\varphi(\lambda) = -\lambda (1 + \varepsilon) k - \frac{k}{2} \ln (1 - 2\lambda)$, il logaritmo della stima. Allora $\varphi'(\lambda) = -(1 + \varepsilon) k + k/(1 - 2\lambda)$ e $\varphi''(\lambda) = 2k/(1 - 2\lambda)^2 > 0$. Quindi $\varphi$ è convessa, ed è minima dove $1 - 2\lambda = 1/(1 + \varepsilon)$, cioè in $\lambda = \varepsilon / (2(1 + \varepsilon))$. Lì $\varphi = -\frac{k}{2} (\varepsilon - \ln (1 + \varepsilon))$, che è l'@eq:jll-chi-upper.
2. Sia $\psi(\lambda) = \lambda (1 - \varepsilon) k - \frac{k}{2} \ln (1 + 2\lambda)$ per $\lambda > 0$. È convessa, e $\psi'(\lambda) = 0$ dà $1 + 2\lambda = 1/(1 - \varepsilon)$, quindi $\lambda = \varepsilon/(2(1 - \varepsilon))$ e $\psi = \frac{k}{2} (\varepsilon + \ln (1 - \varepsilon))$.
3. La stima per la coda inferiore è la più piccola quando $\varepsilon + \ln (1 - \varepsilon) \le -(\varepsilon - \ln (1 + \varepsilon))$, cioè quando $\ln \frac{1 + \varepsilon}{1 - \varepsilon} \ge 2\varepsilon$. Questo vale, poiché $\ln \frac{1 + \varepsilon}{1 - \varepsilon} = 2 \sum_{j \ge 0} \frac{\varepsilon^{2j+1}}{2j+1}$ e ogni termine della serie è positivo. La dimostrazione del @thm:jll-chi-squared mostra che l'esponente inferiore è al più $-\varepsilon^2/2$. L'esponente superiore $\varepsilon - \ln(1 + \varepsilon)$ è minore di $\varepsilon^2/2$, poiché $\ln(1 + \varepsilon) > \varepsilon - \varepsilon^2/2$ per $\varepsilon > 0$. Quindi la coda superiore richiede il termine cubico.
:::

::: solution exr:jll-beta
Con il nuovo $k$, $k (\varepsilon^2/2 - \varepsilon^3/3)/2 \ge (2 + \beta) \ln n$. Quindi una coppia fallisce con probabilità al più $2 e^{-(2 + \beta) \ln n} = 2 n^{-2-\beta}$. Per la disuguaglianza di Boole, la probabilità che almeno una coppia fallisca è al più
$$ \frac{n (n - 1)}{2} \cdot 2 n^{-2-\beta} < n^{-\beta} . $$
Per le bitmap con $\beta = 1$ il secondo membro è $\frac{6}{4}$ volte $359.706$, cioè 539.56, quindi 540 righe.
:::

::: solution exr:jll-net-lower
1. Le palle aperte $B(t, \rho)$ con $t \in T$ coprono $B$. Quindi la somma dei loro volumi è almeno il volume di $B$: $\lvert T \rvert c_d \rho^d \ge c_d$, e $\lvert T \rvert \ge \rho^{-d}$.
2. Prendi un insieme separato massimale $T \subseteq B$, come nella dimostrazione del @thm:jll-net. Se un certo $y \in B$ avesse $\lVert y - t \rVert \ge \rho$ per ogni $t \in T$, potremmo aggiungere $y$ a $T$. Quindi $T$ è una $\rho$-rete. Le palle $B(t, \rho/2)$ sono disgiunte e contenute in $B(0, 1 + \rho/2)$, e i volumi danno $\lvert T \rvert \le (1 + 2/\rho)^d$.
3. La dimensione minima è compresa tra $(1/\rho)^d$ e $(1 + 2/\rho)^d$. Per $\rho < 1$ entrambi sono potenze di un numero maggiore di 1, quindi entrambi crescono esponenzialmente in $d$.
:::

::: solution exr:jll-sketch-coefficients
1. $X \tilde b - y = X (\tilde b - \hat b) + \hat r$. Per le equazioni normali (@thm:normal-equations), $X^{\mathsf T} \hat r = 0$, quindi $(Xc)^{\mathsf T} \hat r = c^{\mathsf T} X^{\mathsf T} \hat r = 0$ per ogni $c$. Il teorema di Pitagora dà l'identità.
2. Per l'@eq:jll-sketch e la parte 1, $\lVert X (\tilde b - \hat b) \rVert^2 \le \big( \frac{1 + \varepsilon}{1 - \varepsilon} - 1 \big) \lVert \hat r \rVert^2 = \frac{2\varepsilon}{1 - \varepsilon} \lVert \hat r \rVert^2$.
3. Sia $\sigma_p$ il valore singolare minimo di $X$. Allora $\lVert Xc \rVert \ge \sigma_p \lVert c \rVert$, quindi
$$ \lVert \tilde b - \hat b \rVert \le \frac{1}{\sigma_p} \sqrt{\frac{2\varepsilon}{1 - \varepsilon}} \, \lVert \hat r \rVert . $$
Quando $X$ è mal condizionato, $\sigma_p$ è piccolo. Una variazione di $b$ lungo il vettore singolare destro di $\sigma_p$ cambia poco $Xb$, quindi il residuo quasi non la vede, e i coefficienti possono spostarsi molto.
:::

::: solution exr:jll-random-subspace
1. Sia $Q_1 = g_1^2 + \dots + g_k^2$ e $Q_2 = g_{k+1}^2 + \dots + g_d^2$. Sono indipendenti, con leggi $\chi^2(k)$ e $\chi^2(d - k)$, e $\lVert g \rVert^2 = Q_1 + Q_2$, quindi $L = Q_1/(Q_1 + Q_2)$. Per simmetria i numeri $\operatorname{E} y_i^2$ sono uguali, e la loro somma è $\operatorname{E} \lVert y \rVert^2 = 1$. Quindi ciascuno vale $1/d$, e $\operatorname{E} L = k/d$.
2. Allora $L = Q_1 / (Q_1 + Q_2) \le (1 + a) k / ((1 - a) d)$.
3. Sia $a = \varepsilon / (2 + \varepsilon)$ e $h(a) = a^2/2 - a^3/3$. Se $L > (1 + \varepsilon) k/d$, allora $Q_1 > (1 + a) k$ oppure $Q_1 + Q_2 < (1 - a) d$. Poiché $Q_1 + Q_2 \sim \chi^2(d)$ e $d \ge k$, il @thm:jll-chi-squared e la disuguaglianza di Boole danno
$$ P\big( L > (1 + \varepsilon) k/d \big) \le e^{-k h(a)/2} + e^{-d h(a)/2} \le 2 e^{-k h(a)/2} . $$
Per la coda inferiore sia $a' = \varepsilon/(2 - \varepsilon)$, in modo che $(1 - a')/(1 + a') = 1 - \varepsilon$. L'evento $L < (1 - \varepsilon) k/d$ richiede $Q_1 < (1 - a') k$ oppure $Q_1 + Q_2 > (1 + a') d$, e la sua probabilità è al più $2 e^{-k h(a')/2}$. Poiché $a \le a'$ e $h$ è crescente su $(0, 1)$, entrambe le code sono al più $2 e^{-k h(a)/2}$.
4. Per una coppia con $x_i \ne x_j$ sia $u = (x_i - x_j) / \lVert x_i - x_j \rVert$. Allora $\lVert \sqrt{d/k} \, P u \rVert^2$ ha la legge di $(d/k) L$, quindi la coppia fallisce con probabilità al più $4 e^{-k h(a)/2}$. Se $k \ge (4 \ln n + 2 \ln 2) / h(\varepsilon/(2 + \varepsilon))$, questa è al più $2/n^2$, e la disuguaglianza di Boole sulle coppie dà probabilità di successo almeno $1/n$, come nel @thm:jll-lemma. Per $\varepsilon$ piccolo, $h(\varepsilon/(2 + \varepsilon))$ è vicino a $\varepsilon^2/8$, quindi questa dimostrazione semplice richiede circa quattro volte le righe dell'@eq:jll-bound. Dasgupta e Gupta stimano direttamente la legge di $L$ e non perdono questo fattore [@dasgupta2003].
:::

::: solution exr:jll-achlioptas
1. Per il teorema multinomiale $(r^{\mathsf T} x)^{2q}$ è una somma di termini $c_\alpha \prod_j (r_j x_j)^{\alpha_j}$ con $c_\alpha > 0$ e $\sum_j \alpha_j = 2q$, e $(g^{\mathsf T} x)^{2q}$ ha gli stessi termini con $g$ al posto di $r$. Per indipendenza, un termine ha valore atteso $c_\alpha \prod_j x_j^{\alpha_j} \operatorname{E} r_j^{\alpha_j}$. Se un certo $\alpha_j$ è dispari, $\operatorname{E} r_j^{\alpha_j} = \operatorname{E} g_j^{\alpha_j} = 0$. Se sono tutti pari, $\prod_j x_j^{\alpha_j} \ge 0$ e $\operatorname{E} r_j^{\alpha_j} = 1 \le \operatorname{E} g_j^{\alpha_j}$. Quindi ogni termine per $r$ è al più il termine per $g$.
2. Per $t \ge 0$, $e^{tY} = \sum_q t^q Y^q / q!$ ha termini non negativi, quindi la parte 1 dà $\operatorname{E} e^{tY} \le \operatorname{E} e^{t (g^{\mathsf T} x)^2}$. La variabile $g^{\mathsf T} x$ è normale standard (@thm:normal-affine), quindi il suo quadrato ha legge $\chi^2(1)$, e il secondo membro è $(1 - 2t)^{-1/2}$. Le righe di $R$ sono indipendenti, quindi $\operatorname{E} e^{t \lVert Rx \rVert^2} \le (1 - 2t)^{-k/2}$, e la dimostrazione della coda superiore del @thm:jll-chi-squared vale senza cambiamenti.
3. I termini misti di $Y$ hanno media 0, quindi $\operatorname{E} Y = \lVert x \rVert^2 = 1$, e la parte 1 dà $\operatorname{E} Y^2 \le \operatorname{E} (g^{\mathsf T} x)^4 = 3$. Quindi $\operatorname{E} e^{-\lambda Y} \le 1 - \lambda + \frac32 \lambda^2$. La disuguaglianza di Markov per $e^{-\lambda \lVert Rx \rVert^2}$, come nella dimostrazione della coda inferiore, dà
$$ P\big( \lVert Rx \rVert^2 \le (1 - \varepsilon) k \big) \le e^{\lambda (1 - \varepsilon) k} \big( \operatorname{E} e^{-\lambda Y} \big)^k \le \Big( e^{\lambda (1 - \varepsilon)} \big( 1 - \lambda + \tfrac32 \lambda^2 \big) \Big)^k . $$
4. Entrambe le code sono ora al più $e^{-k (\varepsilon^2/2 - \varepsilon^3/3)/2}$, quindi l'@eq:jll-one-vector vale per $Rx/\sqrt{k}$, per ogni $x$ dopo normalizzazione a lunghezza 1. La dimostrazione dell'@exr:jll-beta dà quindi probabilità di successo $1 - n^{-\beta}$.
:::

::: hint exr:jll-bitmaps-draws
Usa una singola matrice di 400 righe per ogni seme, e prendine le prime $k$ righe per ogni $k$, come fa la funzione `Extremes`. La distorsione è il maggiore tra $1 - \min r_{ij}$ e $\max r_{ij} - 1$. Ogni seme richiede tutte le 1613706 coppie a ogni $k$, quindi aggiorna le distanze al quadrato riga per riga, come fa `Recall`.
:::
