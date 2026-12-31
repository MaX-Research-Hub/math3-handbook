---
title: Funzioni generatrici dei momenti
source: content/P1-probability/09-generating-functions-and-transforms/04-gf-mgf.md
source_hash: "42ee8a62"
translator: agent
reviewed_by: ""
---

Una fgp richiede valori in $\{0, 1, 2, \ldots\}$. Un tempo di attesa o una misura possono assumere qualsiasi valore reale. Ponendo $s = e^t$ in $\mathbb{E}[s^X]$, il risultato $\mathbb{E}[e^{tX}]$ ha senso per ogni variabile aleatoria. Per $X \sim \operatorname{Exp}(\lambda)$ (@def:exponential-law) e $t < \lambda$,
$$ \mathbb{E}[e^{tX}] = \int_0^\infty e^{tx} \lambda e^{-\lambda x} \, dx = \lambda \int_0^\infty e^{-(\lambda - t) x} \, dx = \frac{\lambda}{\lambda - t} . $$
Sviluppiamola come serie geometrica: $\frac{\lambda}{\lambda - t} = \sum_{n \ge 0} t^n / \lambda^n$. Vedremo che il coefficiente di $t^n / n!$ è il momento $\mathbb{E}[X^n]$, quindi $\mathbb{E}[X^n] = n! / \lambda^n$, senza integrazione per parti. Per $t \ge \lambda$ l'integrale è infinito.

## La definizione

::: definition def:mgf (Funzione generatrice dei momenti)
Sia $X$ una variabile aleatoria. La **funzione generatrice dei momenti** di $X$ è
$$ M_X(t) = \mathbb{E}[e^{tX}] , $$
per ogni numero reale $t$ per cui questo valore atteso è finito.
:::

::: lean def:mgf
:::

In breve scriviamo fgm. La variabile $e^{tX}$ è positiva, quindi il suo valore atteso esiste sempre in $[0, \infty]$ (@def:expectation-general), e $M_X(0) = 1$. La fgm dipende solo dalla legge di $X$. Per il @thm:lotus, $M_X(t) = \sum_x e^{tx} p_X(x)$ per una $X$ discreta, e $M_X(t) = \int e^{tx} f_X(x) \, dx$ per una $X$ con densità. Per un conteggio $X$, $M_X(t) = G_X(e^t)$.

L'insieme $D$ dei $t$ con $M_X(t) < \infty$ è un intervallo che contiene 0. Siano $0 < s < t$ con $t \in D$. Allora $e^{sX} \le 1$ dove $X \le 0$, e $e^{sX} \le e^{tX}$ dove $X > 0$. Quindi $e^{sX} \le 1 + e^{tX}$, e $s \in D$. Lo stesso ragionamento vale per valori negativi. L'intervallo può essere tutto $\mathbb{R}$, un intervallo limitato, oppure solo il punto $\{0\}$.

::: example ex:gf-mgf-examples (Esempio: fgm di leggi classiche)
Sia $\lambda > 0$, $0 < p < 1$ e $q = 1 - p$.

1. Per $X \sim \operatorname{Ber}(p)$, $M_X(t) = q + p e^t$. Per $X \sim \operatorname{Poisson}(\lambda)$, $M_X(t) = G_X(e^t) = e^{\lambda (e^t - 1)}$. Tutte e due sono finite per ogni $t$.
2. Per $X \sim \operatorname{Unif}(a, b)$ (@def:uniform-law) e $t \ne 0$, $M_X(t) = \dfrac{1}{b - a} \displaystyle\int_a^b e^{tx} \, dx = \dfrac{e^{tb} - e^{ta}}{t (b - a)}$, e $M_X(0) = 1$.
3. Per $X \sim \operatorname{Exp}(\lambda)$, $M_X(t) = \lambda / (\lambda - t)$ per $t < \lambda$, come sopra.
4. Per $X \sim \operatorname{Gamma}(\alpha, \lambda)$ (@def:gamma-law) e $t < \lambda$, la densità gamma con parametro $\lambda - t$ ha integrale 1, quindi
$$ M_X(t) = \frac{\lambda^\alpha}{\Gamma(\alpha)} \int_0^\infty x^{\alpha - 1} e^{-(\lambda - t) x} \, dx = \frac{\lambda^\alpha}{(\lambda - t)^\alpha} = \Big( \frac{\lambda}{\lambda - t} \Big)^\alpha . $$
:::

Per una traslazione e un cambio di scala la regola è immediata: $M_{a + bX}(t) = \mathbb{E}[e^{at} e^{(bt) X}] = e^{at} M_X(bt)$.

::: proposition prop:mgf-normal (La fgm di una legge normale)
Se $X \sim \mathcal{N}(\mu, \sigma^2)$, allora $M_X(t) = \exp\big( \mu t + \tfrac12 \sigma^2 t^2 \big)$ per ogni $t$ reale.
:::

::: proof
Sia prima $Z \sim \mathcal{N}(0, 1)$. Completiamo il quadrato: $tz - \frac12 z^2 = \frac12 t^2 - \frac12 (z - t)^2$. Quindi
$$ M_Z(t) = \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{tz - z^2/2} \, dz = e^{t^2/2} \cdot \frac{1}{\sqrt{2\pi}} \int_{-\infty}^{\infty} e^{-(z - t)^2/2} \, dz = e^{t^2/2} , $$
perché l'ultimo integrale è l'integrale della densità di $\mathcal{N}(t, 1)$ (@thm:normal-density-integrates). Per il @thm:normal-affine, $X$ ha la stessa legge di $\mu + \sigma Z$. La regola per la traslazione e il cambio di scala dà $M_X(t) = e^{\mu t} M_Z(\sigma t) = e^{\mu t + \sigma^2 t^2 / 2}$.
:::

::: lean prop:mgf-normal
:::

La @fig:gf-mgf-curves mostra le fgm di tutti e due i tipi. Tre leggi con media 0 e varianza 1 hanno fgm che si toccano in $t = 0$ con la stessa pendenza e la stessa curvatura. Le fgm esponenziale e gamma sono finite solo a sinistra di $t = \lambda$.

::: figure fig:gf-mgf-curves {fig=p1-mgf-curves width=1}
Funzioni generatrici dei momenti. (a) Le fgm di $\mathcal{N}(0, 1)$, di $\operatorname{Unif}(-\sqrt3, \sqrt3)$ e della legge con valori $\pm 1$ con probabilità $\frac12$ ognuna: $e^{t^2/2}$, $\sinh(\sqrt3 t)/(\sqrt3 t)$ e $\cosh t$. Tutte e tre le leggi hanno media 0 e varianza 1, quindi le curve coincidono in $t = 0$ fino alla seconda derivata. (b) Le fgm $1/(1 - t)$ di $\operatorname{Exp}(1)$ e $1/(1 - t)^2$ di $\operatorname{Gamma}(2, 1)$. Tutte e due tendono a $\infty$ sulla retta tratteggiata $t = 1$ e sono infinite alla sua destra.
:::

## Momenti dalla fgm

Il nome dice che cosa fa la fgm: genera i momenti (@def:moment). La dimostrazione scambia un valore atteso con una somma infinita. Per termini di un solo segno questo è sempre lecito.

::: lemma lem:gf-series-expectation (Valore atteso di una serie)
Siano $Y_0, Y_1, Y_2, \ldots$ variabili aleatorie con $Y_k \ge 0$, e sia $S = \sum_{k \ge 0} Y_k$, con valori in $[0, \infty]$. Allora $\mathbb{E}[S] = \sum_{k \ge 0} \mathbb{E}[Y_k]$, dove tutti e due i membri possono essere $+\infty$.
:::

::: proof
La dimostrazione generale è in N6. Ecco il caso in cui tutte le $Y_k$ sono funzioni di una variabile discreta $X$, con $Y_k = g_k(X)$. Per il @thm:lotus, $\mathbb{E}[S] = \sum_x \sum_k g_k(x) p_X(x)$. I termini sono non negativi, quindi l'ordine delle due somme non cambia il valore, e il risultato è $\sum_k \sum_x g_k(x) p_X(x) = \sum_k \mathbb{E}[Y_k]$.
:::

::: lean lem:gf-series-expectation
:::

::: theorem thm:mgf-moments (Momenti dalla fgm)
Sia $h > 0$, e sia $M_X(t) < \infty$ per ogni $t$ in $(-h, h)$. Allora tutti i momenti di $X$ sono finiti, e per $|t| < h$,
$$ M_X(t) = \sum_{n \ge 0} \frac{\mathbb{E}[X^n]}{n!} \, t^n . $$
Quindi $M_X$ ha derivate di ogni ordine su $(-h, h)$, e $M_X^{(n)}(0) = \mathbb{E}[X^n]$ per ogni $n$.
:::

::: proof
Fissa $t$ con $|t| < h$, e poni $u = |t|$. Poiché $e^{u|X|} \le e^{uX} + e^{-uX}$, si ha $\mathbb{E}[e^{u|X|}] \le M_X(u) + M_X(-u) < \infty$. La serie $e^{u|X|} = \sum_n u^n |X|^n / n!$ ha termini non negativi, quindi il @lem:gf-series-expectation dà
$$ \sum_{n \ge 0} \frac{u^n \, \mathbb{E}[|X|^n]}{n!} = \mathbb{E}[e^{u|X|}] < \infty . $$
In particolare ogni $\mathbb{E}[|X|^n]$ è finito. Ora spezza ogni termine di $e^{tX} = \sum_n (tX)^n / n!$ nella sua parte positiva $P_n$ e nella sua parte negativa $N_n$, così che $(tX)^n / n! = P_n - N_n$ e $P_n + N_n = u^n |X|^n / n!$. Applica il @lem:gf-series-expectation a $\sum P_n$ e a $\sum N_n$. Tutti e due i valori attesi sono finiti, quindi la linearità (@thm:linearity-expectation) dà
$$ M_X(t) = \mathbb{E}\Big[ \sum_n P_n \Big] - \mathbb{E}\Big[ \sum_n N_n \Big] = \sum_n \big( \mathbb{E}[P_n] - \mathbb{E}[N_n] \big) = \sum_n \frac{t^n \, \mathbb{E}[X^n]}{n!} . $$
Quindi $M_X$ è una [[power-series|serie di potenze]] con raggio di convergenza almeno $h$. Per il @thm:power-series-differentiable la funzione ha derivate di ogni ordine su $(-h, h)$, e la $n$-esima derivata in 0 è $n!$ volte il coefficiente di $t^n$, cioè $\mathbb{E}[X^n]$.
:::

::: lean thm:mgf-moments
:::

Quindi $\mathbb{E}[X] = M_X'(0)$ e $\operatorname{Var}(X) = M_X''(0) - M_X'(0)^2$. La @fig:gf-mgf-moments mostra i primi due termini della serie per la legge esponenziale.

::: example ex:gf-mgf-moments (Esempio: momenti dalle fgm)
1. Per $X \sim \operatorname{Exp}(\lambda)$, $M_X(t) = \sum_n t^n / \lambda^n$ per $|t| < \lambda$. Il coefficiente di $t^n$ è $\mathbb{E}[X^n] / n!$, quindi $\mathbb{E}[X^n] = n! / \lambda^n$. In particolare $\mathbb{E}[X] = 1/\lambda$ e $\operatorname{Var}(X) = 2/\lambda^2 - 1/\lambda^2 = 1/\lambda^2$.
2. Per $Z \sim \mathcal{N}(0, 1)$, $e^{t^2/2} = \sum_k t^{2k} / (2^k k!)$. I momenti dispari sono 0, e $\mathbb{E}[Z^{2k}] = (2k)! / (2^k k!) = 1 \cdot 3 \cdot 5 \cdots (2k - 1)$. Quindi $\mathbb{E}[Z^2] = 1$ e $\mathbb{E}[Z^4] = 3$.
3. Per $X \sim \operatorname{Poisson}(\lambda)$, $M_X'(t) = \lambda e^t M_X(t)$ e $M_X''(t) = (\lambda e^t + \lambda^2 e^{2t}) M_X(t)$. In 0 queste danno $\mathbb{E}[X] = \lambda$ e $\mathbb{E}[X^2] = \lambda + \lambda^2$, quindi $\operatorname{Var}(X) = \lambda$, come nel @thm:poisson-mean-variance.
:::

::: figure fig:gf-mgf-moments {fig=p1-mgf-moments width=1}
La fgm $1/(1 - t)$ di $\operatorname{Exp}(1)$ vicino a $t = 0$, con la tangente $1 + t$ e la parabola $1 + t + t^2$. La pendenza in 0 è la media $\mathbb{E}[X] = 1$, e il coefficiente di $t^2$ è $\mathbb{E}[X^2]/2! = 1$.
:::

## Somme di variabili indipendenti

La regola del prodotto del @thm:pgf-sum-independent vale per le fgm con la stessa dimostrazione.

::: theorem thm:mgf-sum-independent (La fgm di una somma)
Siano $X$ e $Y$ variabili aleatorie indipendenti. Allora $M_{X+Y}(t) = M_X(t) \, M_Y(t)$ per ogni $t$ in cui sia $M_X(t)$ sia $M_Y(t)$ sono finite. Per $X_1, \ldots, X_n$ indipendenti, la fgm di $X_1 + \cdots + X_n$ è il prodotto delle $n$ fgm.
:::

::: proof
Per la @prop:jd-functions-independent, $e^{tX}$ e $e^{tY}$ sono indipendenti. I loro valori attesi sono finiti, quindi il @thm:expectation-product-independent dà $\mathbb{E}[e^{tX} e^{tY}] = \mathbb{E}[e^{tX}] \, \mathbb{E}[e^{tY}]$, e $e^{tX} e^{tY} = e^{t(X+Y)}$. Per $n$ variabili, la somma $X_1 + \cdots + X_{n-1}$ è indipendente da $X_n$, quindi l'induzione su $n$ dà la seconda affermazione.
:::

::: lean thm:mgf-sum-independent
:::

Ad esempio, siano $X_1$ e $X_2$ indipendenti con legge $\operatorname{Exp}(1)$. La fgm di $X_1 + X_2$ è $1/(1 - t)^2$ per $t < 1$, la fgm di $\operatorname{Gamma}(2, 1)$ (@fig:gf-mgf-sum). La sezione successiva mostra che questo fatto determina la legge della somma.

::: figure fig:gf-mgf-sum {fig=p1-mgf-sum width=1}
La somma di due variabili $\operatorname{Exp}(1)$ indipendenti. (a) La densità $e^{-x}$ di $\operatorname{Exp}(1)$ e la densità $x e^{-x}$ di $\operatorname{Gamma}(2, 1)$. (b) Le loro fgm $1/(1 - t)$ e $1/(1 - t)^2$ su $(-1, 0.6)$. La seconda curva è il quadrato della prima.
:::

::: pitfall pit:gf-mgf-infinite (La fgm può essere infinita)
Non ogni legge ha una fgm intorno a 0. Per la legge di Cauchy standard (@def:cauchy-law) e per $t > 0$, la funzione integranda $e^{tx} / (\pi (1 + x^2))$ tende a $\infty$ per $x \to \infty$, quindi $M_X(t) = \infty$. Lo stesso vale per $t < 0$. Qui l'intervallo $D$ è $\{0\}$ e il @thm:mgf-moments non dice niente. Una legge con tutti i momenti finiti può comunque avere $M_X(t) = \infty$ per ogni $t > 0$, come mostra la @sec:gf-uniqueness.
:::

::: check chk:gf-mgf
1. Trova la fgm della legge con $\mathbb{P}(X = -1) = \mathbb{P}(X = 1) = \frac12$, e usala per trovare $\mathbb{E}[X^4]$.
2. Sia $X \sim \mathcal{N}(0, 4)$. Trova $M_X(t)$ e $\mathbb{E}[X^2]$.
3. Sia $M_X(t) = (1 - 2t)^{-3}$ per $t < \frac12$. Trova $\mathbb{E}[X]$.
:::
