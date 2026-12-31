---
title: La legge normale bivariata
source: content/P1-probability/07-joint-distributions/07-jd-bivariate-normal.md
source_hash: "ee2a2e10"
translator: agent
reviewed_by: ""
---

Nel 1886 Francis Galton pubblicò una tabella delle altezze di 928 figli adulti e dei loro genitori [@galton1886]. Tracciò linee attraverso le celle della tabella con conteggi uguali, e trovò ellissi con lo stesso centro. I genitori alti avevano in media figli alti, ma meno alti di loro. La legge congiunta dietro queste tabelle è la legge normale bivariata. Le sue marginali sono normali, e una correlazione fissa la sua dipendenza.

## La densità

Un breve calcolo prima di tutto. Per $-1 < \rho < 1$, completando il quadrato in $y$ si ottiene
$$ x^2 - 2\rho xy + y^2 = (1 - \rho^2) x^2 + (y - \rho x)^2 . $$ {#eq:jd-complete-square}

::: definition def:bivariate-normal (Distribuzione normale bivariata)
Sia $-1 < \rho < 1$. Un vettore aleatorio $(X, Y)$ ha la **distribuzione normale bivariata** standard con correlazione $\rho$ se ha densità congiunta
$$ f_\rho(x, y) = \frac{1}{2\pi\sqrt{1 - \rho^2}} \exp\Big( -\frac{x^2 - 2\rho xy + y^2}{2(1 - \rho^2)} \Big) . $$
Più in generale, per $\mu_1, \mu_2 \in \mathbb{R}$ e $\sigma_1, \sigma_2 > 0$, il vettore $(\mu_1 + \sigma_1 X, \ \mu_2 + \sigma_2 Y)$ ha la distribuzione normale bivariata con medie $\mu_1, \mu_2$, deviazioni standard $\sigma_1, \sigma_2$ e correlazione $\rho$.
:::

::: lean def:bivariate-normal
:::

Per $\rho = 0$ la densità è $\varphi(x) \varphi(y)$, con densità normale standard $\varphi(t) = e^{-t^2/2} / \sqrt{2\pi}$: questa è la figura della @fig:jd-joint-density-surface.

::: proposition prop:jd-bivariate-normal (Proprietà della legge normale bivariata)
Sia $-1 < \rho < 1$ e $s = \sqrt{1 - \rho^2}$.

1. $f_\rho(x, y) = \varphi(x) \cdot \frac1s \varphi\big(\frac{y - \rho x}{s}\big)$, e $f_\rho$ è una densità congiunta.
2. Se $(X, Y)$ ha densità $f_\rho$, allora $X$ e $Y$ sono normali standard, e $\operatorname{Cov}(X, Y) = \rho(X, Y) = \rho$.
3. Se $Z_1$ e $Z_2$ sono indipendenti e normali standard, allora $(Z_1, \ \rho Z_1 + s Z_2)$ ha densità $f_\rho$.
:::

::: proof
1. Dividi l'@eq:jd-complete-square per $2s^2 = 2(1 - \rho^2)$: l'esponente di $f_\rho$ è $-\frac{x^2}{2} - \frac{(y - \rho x)^2}{2s^2}$. La costante $\frac{1}{2\pi s}$ è $\frac{1}{\sqrt{2\pi}} \cdot \frac{1}{s\sqrt{2\pi}}$. Questo dà il prodotto. Per $x$ fisso, la sostituzione $w = (y - \rho x)/s$ dà $\int \frac1s \varphi(\frac{y - \rho x}{s}) \, dy = \int \varphi(w) \, dw = 1$.

3. Sia $Y' = \rho Z_1 + s Z_2$. Per $z$ fisso, $\mathbb{P}(\rho z + s Z_2 \le y) = \int_{-\infty}^{(y - \rho z)/s} \varphi(w) \, dw = \int_{-\infty}^{y} \frac1s \varphi(\frac{v - \rho z}{s}) \, dv$, con $w = (v - \rho z)/s$. Integra sui valori $z \le x$ di $Z_1$, che è indipendente da $Z_2$ e ha densità $\varphi$:
$$ \mathbb{P}(Z_1 \le x, \ Y' \le y) = \int_{-\infty}^{x} \varphi(z) \int_{-\infty}^{y} \frac1s \varphi\Big(\frac{v - \rho z}{s}\Big) dv \, dz = \int_{-\infty}^{x} \int_{-\infty}^{y} f_\rho(z, v) \, dv \, dz , $$
per la parte 1. Quindi $f_\rho$ è una densità congiunta di $(Z_1, Y')$, e in particolare la parte 1 è completa.

2. Per la parte 1 e la @prop:jd-marginal-density, $f_X(x) = \varphi(x) \int \frac1s \varphi(\frac{y - \rho x}{s}) \, dy = \varphi(x)$. La densità è simmetrica in $x$ e $y$, quindi anche $f_Y = \varphi$. Per la parte 3 e il @thm:jd-joint-cdf-determines, $(X, Y)$ ha la legge di $(Z_1, \rho Z_1 + s Z_2)$, e le covarianze dipendono solo dalla legge congiunta. Quindi $\operatorname{Cov}(X, Y) = \rho \operatorname{Var}(Z_1) + s \operatorname{Cov}(Z_1, Z_2) = \rho$, per la @prop:jd-covariance-rules. Tutte e due le varianze sono 1, quindi anche la correlazione è $\rho$.
:::

::: lean prop:jd-bivariate-normal
:::

Per la parte 2 e le regole della covarianza, la legge generale della @def:bivariate-normal ha marginali $\mathcal{N}(\mu_1, \sigma_1^2)$ e $\mathcal{N}(\mu_2, \sigma_2^2)$, e correlazione $\rho$.

## Qui «non correlate» implica «indipendenti»

Per la maggior parte delle coppie, $\rho = 0$ non implica indipendenza (@fig:jd-zero-correlation-dependent). Per la legge normale bivariata invece sì.

::: theorem thm:jd-bivariate-normal-independence (Indipendenza nella legge normale bivariata)
Sia $(X, Y)$ con distribuzione normale bivariata e correlazione $\rho$. Allora $X$ e $Y$ sono indipendenti esattamente quando $\rho = 0$.
:::

::: proof
Se $X$ e $Y$ sono indipendenti, sono non correlate per la @prop:jd-covariance-rules, quindi $\rho = 0$. Viceversa, per $\rho = 0$ la densità standard è $\varphi(x) \varphi(y)$, un prodotto, quindi la coppia standard è indipendente per il @thm:independence-product-density. La coppia generale $(\mu_1 + \sigma_1 X, \mu_2 + \sigma_2 Y)$ è quindi indipendente per la @prop:jd-functions-independent.
:::

::: lean thm:jd-bivariate-normal-independence
:::

La parte 3 della proposizione mostra inoltre che ogni combinazione lineare $aX + bY$ di una coppia normale bivariata standard è normale. Infatti $aX + bY$ ha la legge di $(a + b\rho) Z_1 + b s Z_2$, una somma di due variabili normali indipendenti, che è normale per l'@ex:jd-normal-sum. La sua varianza è $(a + b\rho)^2 + b^2 s^2 = a^2 + 2ab\rho + b^2$, come prevede il @thm:variance-of-sum.

::: example ex:jd-heights (Un esempio svolto: altezze di genitori e figli)
Modella l'altezza $X$ di un padre e l'altezza $Y$ di suo figlio adulto, in centimetri, come una coppia normale bivariata con medie $\mu_1 = \mu_2 = 175$, deviazioni standard $\sigma_1 = \sigma_2 = 7$ e correlazione $\rho = 0.5$. I numeri sono a scopo illustrativo. Qual è la probabilità che il figlio sia più alto del padre? La differenza $Y - X$ è una combinazione lineare della coppia, quindi è normale. La sua media è 0, e la sua varianza è
$$ \operatorname{Var}(Y - X) = 49 + 49 - 2 \cdot 0.5 \cdot 49 = 49 . $$
Quindi $Y - X \sim \mathcal{N}(0, 49)$, e $\mathbb{P}(Y > X) = \frac12$. La probabilità che il figlio sia più di 7 cm più alto è $\mathbb{P}(Y - X > 7) = 1 - \Phi(1) \approx 0.16$. Con $\rho = 0.9$ la varianza sarebbe $9.8$, e questa probabilità $1 - \Phi(2.24) \approx 0.013$.
:::

## Curve di livello

La densità $f_\rho$ è costante sulle curve $x^2 - 2\rho xy + y^2 = c$. Nelle coordinate ruotate dell'angolo $\pi/4$, $u = (x + y)/\sqrt2$ e $v = (y - x)/\sqrt2$, un breve calcolo dà
$$ x^2 - 2\rho xy + y^2 = (1 - \rho) u^2 + (1 + \rho) v^2 . $$
Quindi le curve di livello sono ellissi con gli assi sulle diagonali $y = x$ e $y = -x$, con semiassi $\sqrt{c / (1 - \rho)}$ lungo $y = x$ e $\sqrt{c / (1 + \rho)}$ lungo $y = -x$. Per $\rho > 0$ le ellissi sono allungate lungo $y = x$, per $\rho < 0$ lungo $y = -x$, e per $\rho = 0$ sono circonferenze. Queste sono le ellissi di Galton. La @fig:jd-bivariate-normal-contours mostra tre casi.

::: figure fig:jd-bivariate-normal-contours {fig=p1-bivariate-normal-contours width=1}
Curve di livello della densità normale bivariata standard per $\rho = -0.6$, $\rho = 0$ e $\rho = 0.8$. Le curve racchiudono le probabilità $0.25$, $0.5$, $0.75$ e $0.95$. La linea tratteggiata è la retta $y = \rho x$, che passa per i punti dove le ellissi hanno tangenti verticali.
:::

La probabilità all'interno dell'ellisse $x^2 - 2\rho xy + y^2 \le (1 - \rho^2) c$ è $1 - e^{-c/2}$, la stessa per ogni $\rho$. L'@exr:jd-ellipse-probability lo dimostra con le coordinate polari. Per la probabilità $0.5$, per esempio, $c = 2 \log 2 \approx 1.39$.

La linea tratteggiata è la retta di regressione di Galton. Nel fattore $\frac1s \varphi(\frac{y - \rho x}{s})$ della parte 1 della @prop:jd-bivariate-normal, i valori di $Y$ per un dato $x$ sono centrati in $\rho x$. Il Capitolo 8 mostra che $\rho x$ è la migliore previsione di $Y$ dato $X = x$. Per $0 < \rho < 1$ è più vicina alla media di $x$: questo è il ritorno alla media di Galton.

::: pitfall pit:jd-normal-marginals (Marginali normali non bastano)
Due variabili normali non formano per forza una coppia normale bivariata. Sia $X$ normale standard, $S = \pm 1$ con probabilità $\frac12$ ognuna e indipendente da $X$, e $Y = SX$. Allora $Y$ è normale standard, e $\operatorname{Cov}(X, Y) = \mathbb{E}[S] \, \mathbb{E}[X^2] = 0$. Ma $|Y| = |X|$, quindi $X$ e $Y$ sono dipendenti, e $X + Y$ vale 0 con probabilità $\frac12$, quindi non è normale. Il @thm:jd-bivariate-normal-independence richiede che la legge congiunta sia normale bivariata, non le due marginali.
:::

::: check chk:jd-bivariate-normal
1. Sia $(X, Y)$ normale bivariata standard con $\rho = 0.6$. Calcola $\operatorname{Var}(X + Y)$ e $\mathbb{P}(X + Y > 2)$ con la tabella di $\Phi$.
2. Per quale valore di $a$ le variabili $X$ e $Y - aX$ sono non correlate? Sono allora indipendenti?
3. In che direzione sono orientate le ellissi di livello per $\rho = -0.3$, e qual è il rapporto tra i loro semiassi?
:::
