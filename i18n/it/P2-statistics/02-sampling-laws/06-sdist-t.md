---
title: La t di Student
source: content/P2-statistics/02-sampling-laws/06-sdist-t.md
source_hash: "765a930c"
translator: agent
reviewed_by: ""
---

Per un campione normale, $\frac{\sqrt n(\overline{X} - \mu)}{\sigma}$ è normale standard. Quando $\sigma$ è ignoto, il passo naturale è sostituirlo con $S$. Il nuovo rapporto non è normale: $S$ è aleatorio e a volte è molto più piccolo di $\sigma$, il che rende grande il rapporto. Gosset incontrò questo problema con campioni di quattro o dieci numeri nel birrificio Guinness di Dublino e lo risolse nel 1908 [@student1908]. Questa sezione ricava la sua legge.

## La definizione e la densità

::: definition def:sdist-t (La legge $t$)
Siano $Z$ e $V$ indipendenti, con $Z \sim \mathcal{N}(0, 1)$ e $V \sim \chi^2(k)$. La legge di
$$ T = \frac{Z}{\sqrt{V / k}} $$
è la **legge t** con $k$ gradi di libertà, detta anche legge $t$ di Student. Scrivi $T \sim t(k)$.
:::

::: lean def:sdist-t
:::

Il denominatore $\sqrt{V/k}$ ha media dei quadrati $\mathbb{E}[\frac{V}{k}] = 1$ ed è vicino a 1 per $k$ grande. Per $k$ piccolo è spesso piccolo, e allora $T$ è grande.

::: proposition prop:sdist-t-density (La densità della legge $t$) {lean="none: Mathlib has no Student law and no density of a quotient of independent variables; the proof is long"}
La legge $t(k)$ ha densità
$$ f_k(t) = \frac{\Gamma\big(\frac{k + 1}{2}\big)}{\sqrt{k\pi} \, \Gamma\big(\frac{k}{2}\big)} \Big(1 + \frac{t^2}{k}\Big)^{-(k+1)/2} , \qquad t \in \mathbb{R} . $$ {#eq:sdist-t-density}
:::

::: proof
La coppia $(Z, V)$ ha densità congiunta $\varphi(z) g_k(v)$ su $\mathbb{R} \times (0, \infty)$, dove $g_k$ è la densità $\chi^2(k)$ dell'@eq:sdist-chi-squared-density. Cambiamo variabili in $t = \frac{z}{\sqrt{v/k}}$ e $w = v$. L'applicazione inversa $z = t\sqrt{w/k}$, $v = w$ è una biiezione di $\mathbb{R} \times (0, \infty)$ con jacobiano $\sqrt{w/k}$. Per il @thm:jd-change-of-variables, la coppia $(T, W)$ ha densità $\varphi(t\sqrt{w/k}) \, g_k(w) \sqrt{w/k}$. Integra rispetto a $w$:
$$ f_k(t) = \frac{1}{\sqrt{2\pi k} \, 2^{k/2} \, \Gamma(k/2)} \int_0^\infty w^{\frac{k+1}{2} - 1} \exp\Big(-\frac{w}{2}\Big(1 + \frac{t^2}{k}\Big)\Big) \, dw . $$
L'integrale gamma $\int_0^\infty w^{a-1}e^{-cw} \, dw = \Gamma(a)c^{-a}$, con $a = \frac{k+1}{2}$ e $c = \frac12(1 + \frac{t^2}{k})$, dà $\Gamma(\frac{k+1}{2}) \, 2^{(k+1)/2} (1 + \frac{t^2}{k})^{-(k+1)/2}$. Le potenze di 2 lasciano $\frac{\sqrt 2}{\sqrt{2\pi k}} = \frac{1}{\sqrt{k\pi}}$, che è l'@eq:sdist-t-density.
:::

La densità è simmetrica rispetto a 0, con forma a campana, ma le sue code decrescono come $|t|^{-(k+1)}$ e non come $e^{-t^2/2}$. Quindi $\mathbb{E}[|T|^r]$ è finito solo per $r < k$. Per $k > 2$, l'indipendenza di $Z$ e $V$ e il valore $\mathbb{E}[\frac1V] = \frac{1}{k - 2}$ della legge gamma danno
$$ \operatorname{Var}(T) = k \, \mathbb{E}[Z^2] \, \mathbb{E}\Big[\frac1V\Big] = \frac{k}{k - 2} . $$
Per $k = 1$ la costante nell'@eq:sdist-t-density è $\frac{\Gamma(1)}{\sqrt\pi \, \Gamma(1/2)} = \frac1\pi$, e $f_1(t) = \frac{1}{\pi(1 + t^2)}$: la legge $t(1)$ è la legge di Cauchy di P1 (@def:cauchy-law), che non ha valore atteso. All'altro estremo, $t(k)$ si avvicina a $\mathcal{N}(0, 1)$.

::: corollary cor:sdist-t-limit (La legge $t$ tende alla legge normale)
Sia $T_k \sim t(k)$. Allora $\mathbb{P}(T_k \le x) \to \Phi(x)$ per ogni reale $x$ per $k \to \infty$.
:::

::: proof
Fissato $V = v$, la variabile $Z$ è ancora normale standard, quindi la regola della torre (@thm:tower-rule) dà $\mathbb{P}(T_k \le x) = \mathbb{E}[\Phi(x\sqrt{V/k})]$. Fissa $x$ e $\varepsilon > 0$, e prendi $\delta > 0$ tale che $|\Phi(x\sqrt u) - \Phi(x)| < \varepsilon$ per $|u - 1| < \delta$. La differenza è al più 1 per ogni $u$, quindi per la disuguaglianza di Chebyshev (@thm:chebyshev-inequality) con $\operatorname{Var}(\frac Vk) = \frac2k$,
$$ |\mathbb{P}(T_k \le x) - \Phi(x)| \le \varepsilon + \mathbb{P}\Big(\Big|\frac Vk - 1\Big| \ge \delta\Big) \le \varepsilon + \frac{2}{k\delta^2} , $$
che è minore di $2\varepsilon$ per ogni $k$ abbastanza grande.
:::

::: lean cor:sdist-t-limit
:::

La @fig:sdist-t-densities confronta le densità. Al centro le curve sono vicine per $k \ge 10$. Nelle code differiscono di fattori grandi, come mostra la scala logaritmica del riquadro destro. La coda $\mathbb{P}(T > 3)$ è 0.102 per $k = 1$, 0.0288 per $k = 3$, 0.0067 per $k = 10$ e 0.00135 per la legge normale.

::: figure fig:sdist-t-densities {fig=p2-sdist-t-densities width=1}
A sinistra: le densità di $t(1)$, $t(3)$, $t(10)$ e $\mathcal{N}(0, 1)$. Le densità $t$ sono più basse in 0 e più alte nelle code. A destra: la coda superiore $\mathbb{P}(T > x)$ per $0 \le x \le 6$ in scala logaritmica. La coda normale decresce come $e^{-x^2/2}$, quella $t(k)$ come $x^{-k}$.
:::

## La media studentizzata

::: corollary cor:sdist-t-normal-sample (La media studentizzata di un campione normale)
Siano $X_1, \ldots, X_n$ i.i.d. $\mathcal{N}(\mu, \sigma^2)$ con $n \ge 2$. Allora
$$ \frac{\sqrt n \, (\overline{X} - \mu)}{S} \sim t(n - 1) . $$ {#eq:sdist-studentized}
:::

::: proof
Poni $Z = \frac{\sqrt n(\overline{X} - \mu)}{\sigma}$ e $V = \frac{(n - 1)S^2}{\sigma^2}$. Per il @thm:sdist-normal-sample, $Z \sim \mathcal{N}(0, 1)$ e $V \sim \chi^2(n - 1)$, e sono indipendenti, poiché $Z$ è funzione di $\overline{X}$ e $V$ di $S^2$. Quindi $\frac{Z}{\sqrt{V/(n-1)}} \sim t(n - 1)$. In questo rapporto $\sigma$ si semplifica:
$$ \frac{Z}{\sqrt{V/(n - 1)}} = \frac{\sqrt n(\overline{X} - \mu)/\sigma}{S/\sigma} = \frac{\sqrt n(\overline{X} - \mu)}{S} . $$
:::

::: lean cor:sdist-t-normal-sample
:::

La quantità nell'@eq:sdist-studentized è la **media studentizzata**: l'errore della media diviso per il suo errore standard stimato $\frac{S}{\sqrt n}$. La sua legge non dipende da $\mu$ né da $\sigma$, quindi è il pivot dei Capitoli 5 e 6. Con il quantile superiore $t_{k,\alpha}$, definito da $\mathbb{P}(T > t_{k,\alpha}) = \alpha$ per $T \sim t(k)$, e per la simmetria della legge,
$$ \mathbb{P}\Big(\Big|\frac{\sqrt n(\overline{X} - \mu)}{S}\Big| \le t_{n-1,\alpha/2}\Big) = 1 - \alpha . $$
I punti $t_{k,0.025}$ valgono 12.706, 4.303, 2.571, 2.042 e 1.984 per $k = 1, 2, 5, 30, 100$, e decrescono verso $z_{0.025} = 1.960$, come afferma il @cor:sdist-t-limit.

::: example ex:sdist-sleep (I dati sul sonno di Student)
Le pagine iniziali del libro raccontavano la storia dei dati che Gosset usò nel 1908. Dieci pazienti dormirono in media 1.58 ore in più con un farmaco rispetto all'altro, e le dieci differenze avevano $s = 1.23$ ore. Se i farmaci agiscono allo stesso modo, le differenze costituiscono un campione da $\mathcal{N}(0, \sigma^2)$ e, per il @cor:sdist-t-normal-sample, la media studentizzata
$$ t = \frac{\sqrt{10} \cdot 1.58}{1.23} = 4.06 $$
è un valore di $t(9)$. La probabilità che $|T| \ge 4.06$ con $T \sim t(9)$ è 0.0028, quindi è difficile spiegare la differenza come effetto del caso. La legge normale darebbe $\mathbb{P}(|Z| \ge 4.06) \approx 0.00005$, una probabilità cinquanta volte più piccola: con dieci numeri, la legge normale fa sembrare i dati più convincenti di quanto sono.
:::

::: check chk:sdist-t
1. Sia $T \sim t(10)$. Usa $t_{10,0.025} = 2.228$ per trovare $\mathbb{P}(-2.228 \le T \le 2.228)$ e $\mathbb{P}(T < -2.228)$.
2. Lan misura 9 bottiglie: $\overline{x} = 502.1$ ml e $s = 2.4$ ml. Calcola la media studentizzata per $\mu = 500$, e confrontala con $t_{8,0.025} = 2.306$.
3. Perché $t(2)$ non ha varianza, benché abbia un valore atteso?
:::
