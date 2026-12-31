---
title: Soluzioni
source: content/P2-statistics/05-interval-estimation/solutions.md
source_hash: "779bf1ec"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:cint-meaning
1. I dieci eventi sono indipendenti, quindi la probabilità è $0.9^{10} \approx 0.349$.
2. $\alpha^{1/5} = 0.01^{0.2} = 0.398$, quindi l'intervallo è $[4.7, \frac{4.7}{0.398}] = [4.7, 11.81]$. Il livello più alto dà un intervallo più lungo.
3. Il coefficiente di confidenza è $\inf_\theta \gamma(\theta) = 0.93$. L'intervallo non è un intervallo al 95%, perché la sua copertura è inferiore a 0.95 per $\theta \ge 1$.
:::

::: answer chk:cint-pivots
1. $t_{15, 0.025} = 2.131$ e $\frac{s}{\sqrt n} = 0.6$, quindi l'intervallo è $20.3 \pm 1.279 = [19.02, 21.58]$.
2. $\frac{\bar X_n - \mu}{S_n} = \frac{1}{\sqrt n} \cdot \frac{\bar X_n - \mu}{S_n / \sqrt n}$ ha la legge di $\frac{T}{\sqrt n}$ con $T \sim t(n-1)$, che non dipende da $\mu$ né da $\sigma$. La legge di $\bar X_n - \mu$ è $\mathcal N(0, \frac{\sigma^2}{n})$, che dipende da $\sigma$.
3. $s^2 = 1.513$, quindi il limite è $\frac{9 \cdot 1.513}{4.168} = 3.267$.
:::

::: answer chk:cint-two-samples
1. $s_p^2 = \frac{4 \cdot 4 + 6 \cdot 6}{10} = 5.2$, con $5 + 7 - 2 = 10$ gradi di libertà.
2. $w_1 = 0.8$ e $w_2 = 0.857$, quindi $\nu = \frac{1.657^2}{0.8^2/4 + 0.857^2/6} = 9.72$.
3. L'intervallo per dati accoppiati usa la varianza delle differenze, $\sigma_1^2 + \sigma_2^2 - 2\sigma_{12}$. Quando i due valori di una coppia hanno covarianza positiva, questa varianza è molto minore di $\sigma_1^2 + \sigma_2^2$, e il guadagno supera la perdita in gradi di libertà.
:::

::: answer chk:cint-proportion
1. $\hat p = 0.3$ e $\sqrt{\hat p(1 - \hat p)/50} = 0.0648$. L'intervallo di Wald è $0.3 \pm 0.127 = [0.173, 0.427]$. Per Wilson, $c = 0.314$ e $h = 0.123$, quindi l'intervallo è $[0.191, 0.438]$.
2. $c = \frac{n}{n + z^2} \hat p + \frac{z^2}{n + z^2} \cdot \frac12$ è una media ponderata di $\hat p$ e $\frac12$ con pesi positivi, quindi sta tra i due.
3. Il limite superiore risolve $P_p(X \le 0) = (1 - p)^n = \frac\alpha2$. Per $n = 20$, $p = 1 - 0.025^{1/20} = 0.1684$.
:::

::: answer chk:cint-wald
1. $\hat\lambda = \frac{1}{2.4} = 0.4167$ e l'errore standard è $\frac{\hat\lambda}{\sqrt{50}} = 0.0589$. L'intervallo è $0.4167 \pm 0.1155 = [0.301, 0.532]$.
2. $g'(\lambda) = \sqrt{I(\lambda)} = \frac1\lambda$ dà $g(\lambda) = \ln\lambda$, e $\sqrt n (\ln\hat\lambda - \ln\lambda) \to \mathcal N(0, 1)$ in legge.
3. $\ln\hat\lambda \pm \frac{1.96}{\sqrt{50}} = -0.876 \pm 0.277$, e l'applicazione esponenziale dà $[0.316, 0.550]$. Non è simmetrico rispetto a $\hat\lambda$.
:::

::: answer chk:cint-likelihood
1. Con $\ell(p) = 7 \ln p + 13 \ln(1 - p)$ e $\hat p = 0.35$, l'intervallo è l'insieme dei $p$ tali che $2\bigl(\ell(0.35) - \ell(p)\bigr) \le 3.841$.
2. Come funzione di $\mu = \frac1\lambda$, la log-verosimiglianza è $-n\ln\mu - \frac{s}{\mu}$, che assume lo stesso valore in $\mu$ che $\ell$ assume in $\lambda = \frac1\mu$. Il valore massimo è lo stesso, quindi i due insiemi della definizione corrispondono con $x \mapsto \frac1x$.
3. Se il conteggio totale $t$ è positivo, allora $\ell(\lambda) = t \ln\lambda - n\lambda \to -\infty$ per $\lambda \to 0$, quindi la disuguaglianza non vale vicino a 0.
:::

::: answer chk:cint-prediction
1. L'intervallo di confidenza è $50 \pm 2.064 \cdot 0.8 = [48.35, 51.65]$. L'intervallo di previsione è $50 \pm 2.064 \cdot 4\sqrt{1.04} = 50 \pm 8.42 = [41.58, 58.42]$, circa cinque volte più largo.
2. $n \ge \frac{1.96^2}{4 \cdot 0.01^2} = 9604$.
3. $n$ dipende solo da $\frac{\sigma}{E}$, quindi non cambia.
:::

::: answer chk:cint-simultaneous
1. $0.95^{12} \approx 0.540$.
2. Ogni intervallo richiede il livello $1 - \frac{0.05}{12} = 0.9958$. Un intervallo normale bilatero usa allora $z_{0.05/24} = 2.865$.
3. $\varepsilon = \sqrt{\frac{\ln(2/0.1)}{800}} = 0.0612$, quindi $2\varepsilon = 0.122$.
:::

## Esercizi

::: solution exr:cint-t-data
Per la marca B, $\bar y = 17.58$, $s_2 = 1.324$ e l'errore standard è 0.419. Con $t_{9, 0.025} = 2.262$, l'intervallo è $[16.63, 18.53]$. Per la marca A, $s_1 = 1.986$, l'errore standard è 0.702 e $t_{7, 0.025} = 2.365$, quindi l'intervallo è $[18.16, 21.49]$. I due intervalli si sovrappongono, da 18.16 a 18.53. Tuttavia l'intervallo combinato del @thm:cint-two-sample-t per $\mu_1 - \mu_2$ è $[0.59, 3.90]$, che esclude 0. La sovrapposizione di due intervalli non dimostra che le medie possano essere uguali, perché l'errore standard di una differenza è minore della somma dei due errori standard.
:::

::: solution exr:cint-variance
$7 s_1^2 = 27.615$, quindi l'intervallo per $\sigma^2$ è $[\frac{27.615}{14.067}, \frac{27.615}{2.167}] = [1.963, 12.74]$ e l'intervallo per $\sigma$ è $[1.401, 3.570]$.
:::

::: solution exr:cint-wilson-eight
$\hat p = 0.4$ e l'errore standard è 0.1095, quindi l'intervallo di Wald è $0.4 \pm 0.215 = [0.185, 0.615]$. Per Wilson, $c = \frac{0.4 + 0.096}{1.192} = 0.416$ e $h = 0.197$, quindi l'intervallo è $[0.219, 0.613]$. Il centro di Wilson è spostato da 0.4 verso $\frac12$ e l'intervallo è più corto.
:::

::: solution exr:cint-sleep-99
L'errore standard è $\frac{1.230}{\sqrt{10}} = 0.389$. L'intervallo al 99% è $1.58 \pm 3.250 \cdot 0.389 = [0.316, 2.844]$. Il limite inferiore è $1.58 - 2.821 \cdot 0.389 = 0.483$. Tutti e due escludono 0, quindi la conclusione regge al livello del 99%.
:::

::: solution exr:cint-pooled
1. $s_p^2 = \frac{11 \cdot 0.64 + 14 \cdot 0.81}{25} = 0.735$ e l'errore standard è $\sqrt{0.735 (\frac1{12} + \frac1{15})} = 0.332$. Con $t_{25, 0.025} = 2.060$, l'intervallo è $0.6 \pm 0.684 = [-0.084, 1.284]$.
2. $w_1 = 0.0533$ e $w_2 = 0.054$, quindi l'errore standard è 0.328 e $\nu = 24.7$. Con $t_{24.7, 0.025} \approx 2.061$, l'intervallo è $[-0.075, 1.275]$. I due intervalli quasi coincidono, perché le varianze e le dimensioni sono vicine. Tutti e due contengono 0.
:::

::: solution exr:cint-welch-df
Poni $a = w_1$ e $b = w_2$, così che $\nu = \frac{(a + b)^2}{a^2/(m-1) + b^2/(n-1)}$. Per la disuguaglianza di Cauchy-Schwarz,
$$ (a + b)^2 \le \Bigl(\frac{a^2}{m-1} + \frac{b^2}{n-1}\Bigr)\bigl((m - 1) + (n - 1)\bigr), $$
quindi $\nu \le m + n - 2$, con uguaglianza quando $\frac{a}{m-1} = \frac{b}{n-1}$. Con $k = \min(m, n) - 1$, il denominatore è al più $\frac{a^2 + b^2}{k} \le \frac{(a+b)^2}{k}$, quindi $\nu \ge k$.
:::

::: solution exr:cint-plan
1. $n \ge \frac{1.96^2}{4 \cdot 0.02^2} = 2401$. Per il 99%, $n \ge \frac{2.576^2}{4 \cdot 0.02^2} = 4147.4$, quindi 4148.
2. $n \ge \bigl(\frac{1.96 \cdot 15}{2}\bigr)^2 = 216.1$, quindi 217 sacchi.
:::

::: solution exr:cint-zero
$\hat p = 0$, quindi l'intervallo di Wald è il singolo punto $\{0\}$. L'intervallo di Wilson è $[0, 0.278]$ e l'intervallo di Clopper-Pearson è $[0, 1 - 0.025^{1/10}] = [0, 0.3085]$. Riporta quello di Wilson o di Clopper-Pearson. L'intervallo di Wald pretende una certezza che dieci osservazioni non possono dare.
:::

::: solution exr:cint-exponential-mean
L'intervallo per il tasso è $[\frac{\chi^2_{10, 0.975}}{13}, \frac{\chi^2_{10, 0.025}}{13}]$ e $x \mapsto \frac1x$ è decrescente. Quindi l'intervallo per $\frac1\lambda$ è $[\frac{13}{20.483}, \frac{13}{3.247}] = [0.635, 4.004]$ minuti. Il limite inferiore è $\frac{13}{18.307} = 0.710$ minuti.
:::

::: solution exr:cint-coverage-curves
1. Le curve sono quelle della @fig:cint-coverage. Su $p \in [0.01, 0.99]$, la copertura media è 0.889 per Wald, 0.953 per Wilson e 0.973 per Clopper-Pearson.
2. Per $n = 100$ il minimo della copertura di Wald sulla griglia è 0.633, e per $n = 1000$ è 0.914, tutti e due vicino agli estremi. La curva di Wald tende a 0.95 per ogni $p$ fissato, ma non uniformemente in $p$.
3. Un `Method` per Agresti e Coull calcola $\tilde p = \frac{k+2}{n+4}$ e restituisce $\tilde p \pm z\sqrt{\tilde p(1 - \tilde p)/(n+4)}$. Per $n = 30$ la sua copertura media è 0.959 e il minimo è 0.934, contro 0.953 e 0.899 per Wilson. È un po' più conservativo dell'intervallo di Wilson.
:::

::: solution exr:cint-one-sided-exact
1. $F_p(x) = P_p(X \le x)$ decresce in $p$ per $x < n$. Quindi $p > p_U^1(x)$ vale se e solo se $F_p(x) < \alpha$. Sia $x^*$ il più grande $x$ tale che $F_p(x) < \alpha$. Allora $P_p(p > p_U^1(X)) = P_p(X \le x^*) = F_p(x^*) < \alpha$. Se non esiste un $x$ di questo tipo, la probabilità è 0.
2. $P_p(X \le 0) = (1 - p)^n = \alpha$ dà $p_U^1(0) = 1 - \alpha^{1/n}$. Poiché $\alpha^{1/n} = e^{(\ln\alpha)/n} \approx 1 + \frac{\ln\alpha}{n}$, si ha $p_U^1(0) \approx \frac{-\ln 0.05}{n} = \frac{2.996}{n}$. Per $n = 10$ il limite esatto è 0.259, e per $n = 100$ è 0.0295.
:::

::: solution exr:cint-arcsine
1. Applica il metodo delta (@prop:sdist-delta-method) a $\sqrt n(\hat p - p) \to \mathcal N(0, p(1-p))$ con $g(p) = \arcsin\sqrt p$. Allora $g'(p) = \frac{1}{2\sqrt{p(1-p)}}$ e $g'(p)^2 p(1 - p) = \frac14$.
2. $\arcsin\sqrt{0.4} = 0.6847$ e la semiampiezza è $\frac{1.96}{2\sqrt{20}} = 0.219$. L'intervallo $[0.466, 0.904]$ si riporta con $u \mapsto \sin^2 u$ in $[0.202, 0.617]$. È vicino all'intervallo di Wilson $[0.219, 0.613]$.
:::

::: solution exr:cint-wald-low
Se $X = 0$, allora $\hat p = 0$ e l'intervallo di Wald è $\{0\}$, che non copre nessun $p > 0$. Quindi la copertura in $p$ è al più $1 - (1 - p)^n$. Per $0 < p < 1 - 0.05^{1/n}$, $(1 - p)^n > 0.05$ e la copertura è inferiore a 0.95.
:::

::: solution exr:cint-predict-exponential
1. $2\lambda X_{n+1} \sim \chi^2(2)$ e $2\lambda n\bar X_n \sim \chi^2(2n)$, e sono indipendenti. Quindi $\frac{X_{n+1}}{\bar X_n} = \frac{2\lambda X_{n+1}/2}{2\lambda n\bar X_n/(2n)}$ ha legge $F(2, 2n)$, che non dipende da $\lambda$.
2. Per il @thm:cint-pivot-interval, $[\bar X_n F_{2, 2n, 1-\alpha/2}, \bar X_n F_{2, 2n, \alpha/2}]$ contiene $X_{n+1}$ con probabilità $1 - \alpha$.
3. $[1.3 \cdot 0.0254, 1.3 \cdot 5.456] = [0.033, 7.09]$ minuti. L'intervallo è tutt'altro che simmetrico rispetto a $\bar x$, come ci si aspetta per la legge esponenziale.
:::

::: hint exr:cint-neyman
Cerca due funzioni del campione, un limite inferiore e uno superiore. Cerca la condizione per cui la probabilità dell'evento «limite inferiore $\le \theta \le$ limite superiore» sia uguale a un dato numero per ogni valore di $\theta$. Chiediti poi a cosa si riferisca quella probabilità una volta noto il campione.
:::

::: hint exr:cint-brown
Per $p = 0.2$ la copertura minima tra $n = 10$ e $n = 100$ è 0.815, a $n = 15$, e la copertura è 0.946 a $n = 30$ ma 0.905 a $n = 40$. Al crescere di $n$, l'insieme dei $k$ il cui intervallo copre $p$ cambia di un valore alla volta, e la massa binomiale agli estremi di quell'insieme sale e scende.
:::

::: hint exr:cint-wilson-1927
Wilson scrive l'evento $|\hat p - p| \le z\sqrt{p(1-p)/n}$, eleva al quadrato e risolve l'equazione di secondo grado in $p$, come nella dimostrazione della @prop:cint-wilson-solves. Confronta il centro $c$ con la regola di Laplace $\frac{x+1}{n+2}$.
:::
