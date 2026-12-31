---
title: Errori standard e verosimiglianza di profilo
source: content/P2-statistics/04-maximum-likelihood/08-mle-standard-errors.md
source_hash: "0dff1e4e"
translator: agent
reviewed_by: ""
---

Una stima ha bisogno di una misura della sua precisione. Per il @thm:mle-asymptotic-normal, l'MLE ha approssimativamente la varianza $\frac{1}{n I(\theta_0)}$. Il valore vero $\theta_0$ è sconosciuto, quindi vi sostituiamo una stima. Questa sezione confronta due modi per farlo e poi tratta modelli con più di un parametro.

## Due errori standard

::: definition def:mle-observed-information (Informazione osservata)
L'**informazione osservata** di un campione è $J_n(\theta) = -\ell_n''(\theta)$, la curvatura della log-verosimiglianza. Nel punto dell'MLE scriviamo $J_n(\hat\theta)$. Per un parametro vettoriale, $J_n(\theta) = -\nabla^2 \ell_n(\theta)$ è meno la matrice hessiana.
:::

::: lean def:mle-observed-information
:::

L'informazione attesa $I_n(\theta) = E_\theta J_n(\theta)$ è la media dell'informazione osservata, per il @thm:mle-information-identity. Tutte e due portano a un [[standard-error|errore standard]] dell'MLE:
$$ \operatorname{se}_I = \frac{1}{\sqrt{I_n(\hat\theta)}} , \qquad \operatorname{se}_J = \frac{1}{\sqrt{J_n(\hat\theta)}} . $$
Se $I$ è continua e $\hat\theta_n$ è consistente, allora $\frac{I(\hat\theta_n)}{I(\theta_0)} \to 1$ in probabilità. Quindi $\frac{\hat\theta_n - \theta_0}{\operatorname{se}_I}$ tende a $\mathcal N(0, 1)$ per il @thm:sdist-slutsky, e nelle condizioni del @thm:mle-asymptotic-normal vale lo stesso per $\operatorname{se}_J$. Allora
$$ P_{\theta_0}\big( |\hat\theta_n - \theta_0| \le 1.96 \, \operatorname{se} \big) \to 0.95 , $$
e $\hat\theta_n \pm 1.96 \, \operatorname{se}$ è un intervallo approssimato al 95% per $\theta_0$. Il Capitolo 5 studia questi intervalli in generale.

::: example ex:mle-seeds-se
Per i semi di Minh, $\hat p = 0.35$ e $n = 20$. Nel modello di Bernoulli le due informazioni coincidono nel punto dell'MLE: $J_{20}(\hat p) = \frac{7}{\hat p^2} + \frac{13}{(1 - \hat p)^2} = \frac{20}{\hat p(1 - \hat p)} = I_{20}(\hat p)$. Quindi $\operatorname{se} = \sqrt{\frac{0.35 \cdot 0.65}{20}} \approx 0.107$ e l'intervallo approssimato al 95% è $0.35 \pm 0.21$, da $0.14$ a $0.56$. Per i tempi di chiamata di Lan, $I_n(\lambda) = \frac{n}{\lambda^2}$ dà $\operatorname{se} = \frac{\hat\lambda}{\sqrt 5} \approx 0.34$ attorno a $\hat\lambda = 0.77$. Cinque osservazioni dicono poco su un tasso.
:::

Nelle famiglie esponenziali con il parametro naturale i due errori standard sono uguali, per la @prop:mle-fisher-scoring. Altrove differiscono. Per i dati di Ana con la legge di Cauchy, $I_6 = 3$ dà $\operatorname{se}_I = 0.577$. La curvatura in $\hat\theta = 0.509$ è $J_6(\hat\theta) = 2.55$, che dà $\operatorname{se}_J = 0.626$. La curvatura osservata descrive il campione che abbiamo. Qui quattro dei sei punti distano più di 1 da $\hat\theta$, e per la legge di Cauchy questi punti riducono la curvatura.

::: pitfall pit:mle-se-boundary (Un errore standard pari a 0)
Tom verifica 15 pezzi e tutti passano. L'MLE del tasso di guasto è $\hat p = 0$, e l'errore standard ottenuto per sostituzione è $\sqrt{\frac{0 \cdot 1}{15}} = 0$. L'intervallo $0 \pm 0$ afferma che nessun pezzo si guasta mai, cosa che 15 controlli non possono dimostrare. La teoria asintotica richiede $\theta_0$ interno a $\Theta$ e dati sufficienti per la forma normale. Sul bordo, usa la verosimiglianza stessa: $L(p) = (1 - p)^{15}$ scende a $e^{-1.92}$ del suo massimo in $p = 1 - e^{-1.92/15} \approx 0.12$.
:::

## Più parametri e parametri di disturbo

Per un parametro $\theta \in \mathbb R^k$, la matrice di covarianza asintotica è $\frac1n I(\theta_0)^{-1}$, e l'errore standard della coordinata $\hat\theta_j$ è la radice quadrata dell'elemento diagonale $(I_n(\hat\theta)^{-1})_{jj}$ oppure $(J_n(\hat\theta)^{-1})_{jj}$. Spesso solo una coordinata ci interessa, e le altre sono parametri di disturbo. Nel modello gamma dell'@ex:mle-gamma-shape, l'informazione di un'osservazione in $(a, b)$ è
$$ I(a, b) = \begin{pmatrix} \psi'(a) & -1/b \\ -1/b & a/b^2 \end{pmatrix} , \qquad (I^{-1})_{11} = \frac{a}{a\psi'(a) - 1} . $$
Per il campione simulato con $n = 500$ e $\hat a = 2.623$, questo dà $\operatorname{se}(\hat a) = 0.157$, il valore che `GammaFit` restituisce. Se il tasso fosse noto, l'errore standard sarebbe $\frac{1}{\sqrt{n\psi'(\hat a)}} = 0.066$. Non conoscere $b$ più che raddoppia l'errore su $a$, perché i due parametri si bilanciano: una forma maggiore con un tasso maggiore mantiene fissa la media $\frac ab$.

## Verosimiglianza di profilo

::: definition def:mle-profile (Verosimiglianza di profilo)
Sia il parametro $(\psi, \lambda)$, dove $\psi$ è il parametro che interessa e $\lambda$ è un parametro di disturbo. La **verosimiglianza di profilo** di $\psi$ è
$$ \ell_p(\psi) = \sup_{\lambda} \ell_n(\psi, \lambda) . $$
:::

::: lean def:mle-profile
:::

Il massimo di $\ell_p$ è nell'MLE $\hat\psi$, poiché massimizzare su $\lambda$ e poi su $\psi$ equivale a massimizzare su tutti e due. Nel modello gamma, $n\,p(a)$ dell'@ex:mle-gamma-shape è la log-verosimiglianza di profilo della forma. La sua curvatura $n(\psi'(\hat a) - \frac{1}{\hat a})$ è l'inverso di $(I_n^{-1})_{11}$ qui sopra. Questo vale in generale: la curvatura del profilo nel suo massimo dà l'errore standard che tiene conto dei parametri di disturbo.

Il profilo dà anche intervalli che non richiedono l'approssimazione normale. L'insieme dei valori entro $1.92$ dal massimo,
$$ \{ \psi : \ell_p(\psi) \ge \ell_p(\hat\psi) - 1.92 \} , $$
è un intervallo approssimato al 95%. Il numero $1.92$ è la metà di $3.84$, il quantile 0.95 della legge chi-quadrato con un grado di libertà. Il Capitolo 6 spiega perché. Quando $\ell_p$ è una parabola, questo insieme è l'intervallo $\hat\psi \pm 1.96\,\operatorname{se}$. Quando $\ell_p$ è asimmetrico, l'insieme segue l'asimmetria.

::: example ex:mle-profile-sigma
Per i dieci pesi di Sara, prendi $\psi = \sigma$ e il parametro di disturbo $\mu$. Per ogni $\sigma$ il miglior $\mu$ è $\bar x$, quindi $\ell_p(\sigma) = -10 \ln\sigma - \frac{15.54}{2\sigma^2}$, a meno di una costante. È massimo in $\hat\sigma = 1.247$. La @fig:mle-profile lo disegna. L'insieme dei valori entro 1.92 dal massimo è l'intervallo da $0.850$ a $2.081$. L'errore standard ottenuto per sostituzione, da $I(\sigma) = \frac{2}{\sigma^2}$ per un'osservazione, è $\frac{\hat\sigma}{\sqrt{20}} = 0.279$, e $\hat\sigma \pm 1.96 \cdot 0.279$ è l'intervallo da $0.700$ a $1.793$. L'intervallo di profilo si estende più in alto, dove la verosimiglianza cala lentamente, e meno in basso.
:::

::: figure fig:mle-profile {fig=p2-mle-profile width=1}
La log-verosimiglianza di profilo di $\sigma$ per i dieci pesi di Sara, traslata in modo che il suo massimo sia 0. I valori di $\sigma$ entro 1.92 dal massimo formano l'intervallo da 0.85 a 2.08, che non è simmetrico rispetto a $\hat\sigma = 1.25$.
:::

Per i semi, la stessa regola su $\ell(p) = 7\ln p + 13 \ln(1 - p)$ dà l'intervallo da $0.168$ a $0.568$, vicino a quello dell'errore standard, da $0.14$ a $0.56$, ma spostato lontano da 0. I due metodi concordano quando il campione è grande, e il profilo è migliore quando è piccolo o il parametro è vicino a un bordo.

::: check chk:mle-standard-errors
1. I quattro conteggi di Kenji 2, 0, 3, 1 hanno $\hat\lambda = 1.5$. Calcola $\operatorname{se}_I$ e $\operatorname{se}_J$.
2. In un modello con $I(\theta) = \begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$ per un'osservazione, calcola la varianza asintotica di $\hat\theta_1$, e quella quando $\theta_2$ è noto.
3. Perché l'intervallo di profilo per $\sigma$ nell'@ex:mle-profile-sigma è più lungo sopra $\hat\sigma$ che sotto?
:::
