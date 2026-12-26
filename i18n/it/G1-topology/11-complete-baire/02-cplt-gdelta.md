---
title: Insiemi $G_\delta$
source: content/G1-topology/11-complete-baire/02-cplt-gdelta.md
source_hash: "cd49830d"
translator: agent
reviewed_by: ""
---

Un sottospazio di uno spazio metrico completo è completo se e solo se è chiuso. Se si può cambiare metrica, i sottospazi completi sono di più. Quali sono? La risposta è la classe degli insiemi [[g-delta-set|$G_\delta$]], le intersezioni numerabili di insiemi aperti (@def:baire-g-delta). Ogni insieme chiuso $F$ di uno spazio metrico è un insieme $G_\delta$, l'intersezione degli insiemi aperti $\{ x : d(x, F) < 1/n \}$.

::: theorem thm:cplt-open-subset (Insiemi aperti)
Sia $(X, d)$ uno spazio metrico completo e sia $U \ne X$ un insieme aperto con complementare $F$. Allora
$$ \rho(x, y) = d(x, y) + \left| \frac{1}{d(x, F)} - \frac{1}{d(y, F)} \right| $$
è una metrica completa su $U$ che induce la topologia di $U$ come sottospazio di $X$.
:::

::: proof
Per $x \in U$ vale $d(x, F) > 0$, poiché $F$ è chiuso. Quindi $g(x) = 1/d(x, F)$ è una funzione continua su $U$, e $\rho(x, y) = d(x, y) + |g(x) - g(y)|$ è una metrica. Poiché $d \le \rho$, ogni palla rispetto a $d$ contiene la palla rispetto a $\rho$ con lo stesso raggio. Poiché $g$ è continua, per $x \in U$ e $\varepsilon > 0$ esiste un $\delta \le \varepsilon/2$ tale che $|g(x) - g(y)| < \varepsilon/2$ quando $d(x, y) < \delta$, e allora $\rho(x, y) < \varepsilon$. Quindi le due metriche hanno gli stessi insiemi aperti.

Sia $(x_n)$ una successione di Cauchy rispetto a $\rho$. È una successione di Cauchy rispetto a $d$, quindi $x_n \to x$ per qualche $x \in X$. I numeri $g(x_n)$ formano una successione di Cauchy in $\mathbb{R}$, quindi sono limitati da un certo $M$. Allora $d(x_n, F) \ge 1/M$ per ogni $n$, e $d(x, F) \ge 1/M$, poiché $d(\cdot, F)$ è continua. Quindi $x \in U$, e $x_n \to x$ in $U$. Le due metriche hanno le stesse successioni convergenti, quindi $\rho(x_n, x) \to 0$.
:::

::: lean thm:cplt-open-subset
:::

Il termine $|g(x) - g(y)|$ è grande per due punti vicini a $F$ ma a distanze diverse. Una successione che tende al bordo di $U$ non è più una successione di Cauchy (@fig:cplt-open-subset).

::: figure fig:cplt-open-subset {fig=g1-cplt-open-subset width=0.9}
La metrica del @thm:cplt-open-subset per un disco aperto $U$ nel piano. (a) I punti $x_n$ tendono alla circonferenza $F$ che fa da bordo, e sono vicini rispetto a $d$. (b) Il grafico di $g(x) = 1/d(x, F)$ lungo un raggio: i valori $g(x_n)$ crescono senza limite, quindi i punti $x_n$ sono lontani rispetto a $\rho$.
:::

::: theorem thm:cplt-alexandrov (Aleksandrov e Hausdorff)
Un sottoinsieme $G_\delta$ di uno spazio completamente metrizzabile è completamente metrizzabile.
:::

::: proof
Sia $d$ una metrica completa compatibile su $X$, e sia $G = \bigcap_n U_n$ con ogni $U_n$ aperto. Puoi supporre $U_n \ne X$; sia $F_n = X \setminus U_n$ e $g_n(x) = 1/d(x, F_n)$ su $G$. Poni
$$ \rho(x, y) = d(x, y) + \sum_{n \ge 1} 2^{-n} \min \bigl( |g_n(x) - g_n(y)|, 1 \bigr) . $$
Come nel @thm:metz-countable-product e nel @thm:cplt-open-subset, $\rho$ è una metrica su $G$ con la topologia di $G$, poiché ogni $g_n$ è continua su $G$. Sia $(x_k)$ una successione di Cauchy rispetto a $\rho$. È di Cauchy rispetto a $d$, quindi $x_k \to x$ in $X$. Per ogni $n$ i numeri $g_n(x_k)$ formano una successione di Cauchy, quindi sono limitati, e come prima $x \in U_n$. Quindi $x \in G$, e $\rho(x_k, x) \to 0$.
:::

::: lean thm:cplt-alexandrov
:::

Il viceversa vale in ogni spazio metrico.

::: theorem thm:cplt-gdelta-converse (I sottospazi completamente metrizzabili sono insiemi $G_\delta$)
Sia $Y$ un sottospazio di uno spazio metrico $(X, d)$. Se $Y$ è completamente metrizzabile, allora $Y$ è un insieme $G_\delta$ di $X$.
:::

::: proof
Sia $\rho$ una metrica completa compatibile su $Y$, e sia $\overline{Y}$ la chiusura di $Y$ in $X$. Per $n \ge 1$, sia $W_n$ l'unione degli insiemi aperti $V$ di $X$ di diametro rispetto a $d$ minore di $1/n$ che incontrano $Y$ in un insieme di diametro rispetto a $\rho$ minore di $1/n$. Ogni $W_n$ è aperto. Ogni $y \in Y$ appartiene a $W_n$. La palla rispetto a $\rho$ di raggio $1/(3n)$ centrata in $y$ è aperta in $Y$, quindi coincide con $V \cap Y$ per qualche aperto $V$ di $X$, e si può restringere $V$ in modo che il suo diametro rispetto a $d$ sia minore di $1/n$.

Quindi $Y \subseteq \overline{Y} \cap \bigcap_n W_n$. Sia $x$ un elemento del secondo membro. Scegli gli insiemi aperti $V_n \ni x$ come nella definizione di $W_n$, e prendi $y_n \in V_1 \cap \dots \cap V_n \cap Y$, che esiste poiché $x \in \overline{Y}$. Per $m \ge n$ i punti $y_m$ e $y_n$ appartengono a $V_n \cap Y$, quindi $\rho(y_m, y_n) < 1/n$. Quindi $(y_n)$ è di Cauchy rispetto a $\rho$ e converge a un $y \in Y$, anche rispetto a $d$. Ma $d(y_n, x) < 1/n$, quindi $x = y \in Y$. Quindi $Y = \overline{Y} \cap \bigcap_n W_n$. L'insieme chiuso $\overline{Y}$ è un insieme $G_\delta$, quindi lo è anche $Y$.
:::

::: theorem thm:cplt-irrationals (I numeri irrazionali)
L'insieme $\mathbb{P} = \mathbb{R} \setminus \mathbb{Q}$ dei numeri irrazionali è completamente metrizzabile.
:::

::: proof
L'insieme $\mathbb{P}$ è l'intersezione degli insiemi aperti $\mathbb{R} \setminus \{ q \}$ con $q \in \mathbb{Q}$, che sono una quantità numerabile. Usa il @thm:cplt-alexandrov.
:::

::: lean thm:cplt-irrationals
:::

::: proposition prop:cplt-rationals (I numeri razionali)
Lo spazio $\mathbb{Q}$ non è completamente metrizzabile.
:::

::: proof
Se lo fosse, sarebbe un insieme $G_\delta$ di $\mathbb{R}$ per il @thm:cplt-gdelta-converse. Per la @prop:baire-rationals non lo è. Una dimostrazione diretta usa il @cor:cplt-baire: gli insiemi $\mathbb{Q} \setminus \{ q \}$ sono una quantità numerabile di aperti densi di $\mathbb{Q}$, con intersezione vuota.
:::

::: check chk:cplt-gdelta
1. Scrivi $[0, 1)$ come intersezione numerabile di insiemi aperti di $\mathbb{R}$.
2. Per $U = (0, \infty)$ in $\mathbb{R}$, qual è la metrica $\rho$ del @thm:cplt-open-subset?
3. L'insieme dei numeri irrazionali in $[0, 1]$ è completamente metrizzabile? E l'insieme dei numeri razionali in $[0, 1]$?
:::
