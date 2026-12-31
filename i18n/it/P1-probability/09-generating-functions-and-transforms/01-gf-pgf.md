---
title: Funzioni generatrici delle probabilità
source: content/P1-probability/09-generating-functions-and-transforms/01-gf-pgf.md
source_hash: "ac135854"
translator: agent
reviewed_by: ""
---

Lancia un dado equilibrato e sia $X$ il numero che esce. Scrivi le sei probabilità come coefficienti di un polinomio:
$$ G(s) = \tfrac16 s + \tfrac16 s^2 + \tfrac16 s^3 + \tfrac16 s^4 + \tfrac16 s^5 + \tfrac16 s^6 . $$
Il polinomio contiene tutta la legge di $X$: il coefficiente di $s^k$ è $\mathbb{P}(X = k)$. E dà anche altro. Per $s = 1$ si ottiene la somma dei coefficienti, quindi $G(1) = 1$. La derivata è $G'(s) = \frac16 (1 + 2s + 3s^2 + 4s^3 + 5s^4 + 6s^5)$ e per $s = 1$ vale $\frac{21}{6} = 3.5$, la media di $X$. Nella sezione successiva il polinomio darà anche la legge della somma di due dadi.

## La definizione

Per il @thm:lotus, $G(s)$ è il valore atteso della variabile aleatoria $s^X$. Questa forma ha senso per ogni variabile a valori in $\{0, 1, 2, \ldots\}$.

::: definition def:pgf (Funzione generatrice delle probabilità)
Sia $X$ una variabile aleatoria a valori in $\{0, 1, 2, \ldots\}$ e sia $p_k = \mathbb{P}(X = k)$. La **funzione generatrice delle probabilità** di $X$ è
$$ G_X(s) = \mathbb{E}[s^X] = \sum_{k=0}^{\infty} p_k s^k , $$
per ogni numero reale $s$ per cui la serie converge assolutamente. Qui $s^0 = 1$, anche per $s = 0$.
:::

::: lean def:pgf
:::

In breve scriviamo fgp. Per $|s| \le 1$ si ha $\sum_k p_k |s|^k \le \sum_k p_k = 1$. Quindi la serie converge assolutamente su $[-1, 1]$ e il suo [[radius-of-convergence|raggio di convergenza]] $R$ è almeno 1 (la @prop:ps-radius). La fgp dipende solo dalla legge di $X$, quindi parliamo anche della fgp di una legge.

::: example ex:gf-pgf-examples (Esempio: le fgp delle leggi classiche)
Siano $0 < p < 1$, $q = 1 - p$ e $\lambda > 0$.

1. Per $X \sim \operatorname{Ber}(p)$, $G_X(s) = q + ps$.
2. Per $X \sim \operatorname{Bin}(n, p)$, la formula del binomio dà $G_X(s) = \sum_{k=0}^{n} \binom{n}{k} (ps)^k q^{n-k} = (q + ps)^n$, per ogni $s$.
3. Per $X \sim \operatorname{Poisson}(\lambda)$, la serie esponenziale dà $G_X(s) = \sum_{k \ge 0} e^{-\lambda} (\lambda s)^k / k! = e^{\lambda (s - 1)}$, per ogni $s$.
4. Per $X \sim \operatorname{Geom}(p)$, la serie geometrica dà $G_X(s) = \sum_{k \ge 1} q^{k-1} p s^k = \dfrac{ps}{1 - qs}$ per $|s| < 1/q$. Qui $R = 1/q$.
5. Sia $p_k = \frac{6}{\pi^2 k^2}$ per $k \ge 1$. La loro somma è 1, perché $\sum 1/k^2 = \pi^2/6$. La fgp $\frac{6}{\pi^2} \sum_{k \ge 1} s^k / k^2$ converge per $s = 1$ ma non per $s > 1$, quindi $R = 1$.
:::

Un controesempio: $X$ assume i valori $-1$, 0 e 1 con probabilità $\frac13$ ognuna. Allora $\mathbb{E}[s^X] = \frac13 (s^{-1} + 1 + s)$ per $s \ne 0$, e questa non è una serie di potenze in $s$. Una variabile che assume i valori $\frac12$ e 1 dà $\frac12 (\sqrt{s} + s)$, di nuovo non una serie di potenze. La fgp è uno strumento per i conteggi. Per altre variabili, la @sec:gf-mgf usa invece $\mathbb{E}[e^{tX}]$.

## Probabilità e momenti dalla fgp

La @fig:gf-pgf-curve mostra le fgp di tre leggi di Poisson su $[0, 1]$. Ogni curva parte dall'altezza $p_0 = G(0)$, cresce, si piega verso l'alto e arriva al punto $(1, 1)$. La proposizione successiva dimostra questi fatti e mostra che la curva determina la legge.

::: figure fig:gf-pgf-curve {fig=p1-pgf-curve width=1}
Funzioni generatrici delle probabilità su $[0, 1]$. (a) Le fgp $e^{\lambda(s-1)}$ di $\operatorname{Poisson}(\lambda)$ per $\lambda = 0.5$, 1 e 2, con la diagonale $y = s$ tratteggiata. Ogni curva parte da $p_0 = e^{-\lambda}$ e arriva a $(1, 1)$. La curva con $\lambda = 2$ incontra anche la diagonale per $s \approx 0.203$. (b) La tangente in $s = 1$ alla fgp di $\operatorname{Poisson}(2)$ ha pendenza 2, la media.
:::

Serve prima un lemma su una serie di potenze a coefficienti non negativi vicino all'estremo $s = 1$. È una versione del @thm:abel che ammette anche una somma infinita.

::: lemma lem:gf-limit-at-one (Limiti in 1)
Sia $a_k \ge 0$ e sia $f(s) = \sum_{k \ge 0} a_k s^k$ convergente per $0 \le s < 1$. Allora $f(s) \to \sum_{k \ge 0} a_k$ quando $s$ cresce verso 1, dove la somma può essere $+\infty$.
:::

::: proof
Ogni termine $a_k s^k$ cresce con $s$, quindi $f$ è crescente su $[0, 1)$ e il suo limite $L$ in 1 esiste in $[0, \infty]$. Ogni termine è al più $a_k$, quindi $f(s) \le \sum a_k$ e $L \le \sum a_k$. Fissa $N$. Allora $f(s) \ge \sum_{k \le N} a_k s^k$, e questa somma finita tende a $\sum_{k \le N} a_k$ per $s \to 1$. Quindi $L \ge \sum_{k \le N} a_k$ per ogni $N$, e quindi $L \ge \sum a_k$.
:::

::: lean lem:gf-limit-at-one
:::

::: proposition prop:gf-pgf-properties (Proprietà della fgp)
Sia $X$ a valori in $\{0, 1, 2, \ldots\}$, con $p_k = \mathbb{P}(X = k)$ e fgp $G$.

1. $G(0) = p_0$ e $G(1) = 1$. Su $[0, 1]$, $G$ è crescente, convessa e continua, con valori in $[p_0, 1]$.
2. $G$ ha derivate di ogni ordine su $(-1, 1)$, e $p_k = G^{(k)}(0) / k!$ per ogni $k$.
3. Se $Y$ è un'altra variabile di questo tipo e $G_X(s) = G_Y(s)$ per ogni $s$ in un intervallo $[0, \varepsilon)$ con $\varepsilon > 0$, allora $X$ e $Y$ hanno la stessa legge.
:::

::: proof
Punto 2. Il raggio della serie è almeno 1. Quindi il @thm:power-series-differentiable, applicato più volte, dà derivate di ogni ordine su $(-1, 1)$, con $G^{(k)}(s) = \sum_{j \ge k} j (j-1) \cdots (j - k + 1) \, p_j s^{j-k}$. Per $s = 0$ resta solo il termine $j = k$, quindi $G^{(k)}(0) = k! \, p_k$.

Punto 1. I valori in 0 e in 1 seguono dalla definizione. Su $[0, 1)$ le derivate $G'$ e $G''$ sono somme di termini non negativi, quindi lì $G$ è crescente e convessa. Su $[0, 1]$ si ha $0 \le s^k \le 1$, quindi $p_0 \le G(s) \le 1$. La continuità in 1 è il caso $a_k = p_k$ del @lem:gf-limit-at-one. Allora $G$ è crescente e convessa su tutto $[0, 1]$, perché tutte e due le proprietà passano al limite nell'estremo.

Punto 3. Le funzioni $G_X$ e $G_Y$ sono uguali sull'intervallo aperto $(0, \varepsilon)$, quindi anche le loro derivate di ogni ordine sono uguali in questo intervallo. Le derivate di una serie di potenze sono continue all'interno del raggio. Fai tendere $s \to 0$ da destra: $G_X^{(k)}(0) = G_Y^{(k)}(0)$ per ogni $k$. Per la parte 2, $\mathbb{P}(X = k) = \mathbb{P}(Y = k)$ per ogni $k$.
:::

::: lean prop:gf-pgf-properties
:::

Per il dado, $G'(1)$ era la media. Lo stesso vale per ogni fgp, con un limite al posto del valore quando il raggio è 1.

::: proposition prop:gf-pgf-moments (Momenti da una fgp)
Sia $X$ a valori in $\{0, 1, 2, \ldots\}$ e sia $G$ la sua fgp. Quando $s$ cresce verso 1,
$$ G'(s) \to \mathbb{E}[X] \qquad \text{e} \qquad G''(s) \to \mathbb{E}[X (X - 1)] , $$
dove i limiti possono essere $+\infty$. Indichiamo con $G'(1)$ e $G''(1)$ questi limiti. Se $\mathbb{E}[X^2] < \infty$, allora
$$ \operatorname{Var}(X) = G''(1) + G'(1) - G'(1)^2 . $$
:::

::: proof
Per $0 \le s < 1$, $G'(s) = \sum_{k \ge 1} k p_k s^{k-1}$, una serie a coefficienti non negativi. Per il @lem:gf-limit-at-one il suo limite è $\sum_k k p_k = \mathbb{E}[X]$. Allo stesso modo $G''(s) = \sum_{k \ge 2} k (k-1) p_k s^{k-2}$ tende a $\sum_k k(k-1) p_k = \mathbb{E}[X(X-1)]$ (@thm:lotus). Se $\mathbb{E}[X^2] < \infty$, allora $\mathbb{E}[X^2] = \mathbb{E}[X(X-1)] + \mathbb{E}[X]$ per linearità, e la @prop:variance-formula dà $\operatorname{Var}(X) = \mathbb{E}[X^2] - \mathbb{E}[X]^2$.
:::

::: lean prop:gf-pgf-moments
:::

Se $R > 1$, allora $G$ è derivabile in 1 e i limiti sono i valori $G'(1)$ e $G''(1)$. Allo stesso modo la $k$-esima derivata in 1 dà il momento fattoriale $\mathbb{E}[X (X-1) \cdots (X - k + 1)]$.

::: example ex:gf-poisson-geometric-moments (Esempio: due medie e due varianze dalle fgp)
Per $X \sim \operatorname{Poisson}(\lambda)$, $G(s) = e^{\lambda(s-1)}$, quindi $G' = \lambda G$ e $G'' = \lambda^2 G$. In $s = 1$ danno $\mathbb{E}[X] = \lambda$ e $\mathbb{E}[X(X-1)] = \lambda^2$. Quindi $\operatorname{Var}(X) = \lambda^2 + \lambda - \lambda^2 = \lambda$, come nel @thm:poisson-mean-variance.

Per $X \sim \operatorname{Geom}(p)$, $G(s) = ps / (1 - qs)$. La regola del quoziente dà
$$ G'(s) = \frac{p}{(1 - qs)^2} , \qquad G''(s) = \frac{2pq}{(1 - qs)^3} . $$
Per $s = 1$ si ha $1 - q = p$, quindi $\mathbb{E}[X] = 1/p$ e $\mathbb{E}[X(X-1)] = 2q/p^2$. Allora $\operatorname{Var}(X) = \frac{2q}{p^2} + \frac{1}{p} - \frac{1}{p^2} = \frac{2q + p - 1}{p^2} = \frac{q}{p^2}$. Nel Capitolo 5 serviva per questo una somma con $k^2$ (@prop:dl-geometric-mean-variance); qui bastano due derivate.
:::

::: pitfall pit:gf-infinite-mean (Una fgp può essere finita in 1 quando la media è infinita)
Ogni fgp ha $G(1) = 1$, ma $G'(1)$ può essere $+\infty$. Sia $p_k = \frac{1}{k(k+1)}$ per $k \ge 1$. La loro somma è 1, perché $\frac{1}{k(k+1)} = \frac1k - \frac{1}{k+1}$. Ma $\mathbb{E}[X] = \sum_k \frac{1}{k+1} = \infty$ e $G'(s) \to \infty$ per $s \to 1$. Quindi non calcolare $G'(1)$ da una formula valida solo per $s < 1$ senza controllare il limite.
:::

::: check chk:gf-pgf
1. La variabile $X$ ha fgp $G(s) = (1 + s)^3 / 8$. Di quale legge si tratta e quanto valgono $\mathbb{P}(X = 2)$ e $\mathbb{E}[X]$?
2. Trova la fgp di una variabile uniforme su $\{0, 1, \ldots, n\}$, come quoziente per $s \ne 1$.
3. Quali di queste funzioni sono fgp: (a) $s^2$; (b) $\frac12 (2 + s - s^2)$; (c) $s \, e^{s - 1}$? Per ogni fgp, descrivi la legge.
:::
