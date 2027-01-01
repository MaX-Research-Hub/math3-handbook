---
title: A-stabilità e L-stabilità
source: content/C1-numerical-analysis/12-stiffness/04-stf-a-stability.md
source_hash: "a0b38fd2"
translator: agent
reviewed_by: ""
---

Un problema rigido ha autovalori $\lambda$ con parti reali negative e grandi in modulo, e vogliamo scegliere $h$ solo in base all'accuratezza. Allora $h \lambda$ può trovarsi ovunque nel semipiano sinistro, e il metodo dovrebbe essere stabile lì. Dahlquist diede un nome a questa proprietà nel 1963 [@dahlquist1963].

::: definition def:stf-a-stable (Metodo A-stabile)
Un metodo è **A-stabile** se la sua regione di stabilità assoluta contiene il semipiano sinistro chiuso:
$$ \mathbb{C}^{-} = \{ z \in \mathbb{C} : \operatorname{Re} z \le 0 \} \subseteq \mathcal{S} . $$
:::

::: lean def:stf-a-stable
:::

Per la @prop:stf-linear-system, un metodo di Runge-Kutta A-stabile applicato a $y' = J y$ con una $J$ diagonalizzabile i cui autovalori soddisfano $\operatorname{Re} \lambda_i \le 0$ dà $\lVert y_n \rVert_2 \le \kappa(V) \lVert y_0 \rVert_2$ per ogni $h > 0$. Nessun vincolo sul passo deriva dalla stabilità.

## Il metodo di Eulero implicito e il metodo dei trapezi

::: proposition prop:stf-trapezoid-a-stable (Due metodi A-stabili)
Il metodo di Eulero implicito e il metodo dei trapezi sono A-stabili. La regione del metodo dei trapezi è esattamente $\mathbb{C}^{-}$, e la regione di Eulero implicito è l'esterno del disco $\lvert z - 1 \rvert < 1$.
:::

::: proof
Per Eulero implicito, $\lvert R(z) \rvert = 1/\lvert 1 - z \rvert \le 1$ se e solo se $\lvert z - 1 \rvert \ge 1$, e ogni $z$ con $\operatorname{Re} z \le 0$ soddisfa $\lvert z - 1 \rvert \ge 1$. Per il metodo dei trapezi,
$$ \lvert R(z) \rvert = \frac{\lvert 2 + z \rvert}{\lvert 2 - z \rvert} = \frac{\lvert z - (-2) \rvert}{\lvert z - 2 \rvert} , $$
che è al più 1 esattamente quando $z$ è almeno tanto vicino a $-2$ quanto a $2$, cioè quando $\operatorname{Re} z \le 0$.
:::

::: lean prop:stf-trapezoid-a-stable
:::

I metodi espliciti non possono farlo. Il motivo è semplice: le loro funzioni di stabilità sono polinomi, e un polinomio non costante è illimitato.

::: theorem thm:stf-explicit-not-a-stable (I metodi espliciti non sono A-stabili)
La regione di stabilità assoluta di un metodo esplicito di Runge-Kutta consistente, o di un metodo lineare a più passi esplicito consistente zero-stabile, è limitata. In particolare nessun metodo di questo tipo è A-stabile.
:::

::: proof
Per un metodo esplicito di Runge-Kutta, $R$ è un polinomio per il @thm:stf-stability-function, e $R(z) = 1 + z + O(z^{2})$ poiché il metodo ha ordine almeno 1. Quindi $R$ non è costante, e $\lvert R(z) \rvert \to \infty$ per $\lvert z \rvert \to \infty$. Allora $\lvert R(z) \rvert > 1$ all'esterno di un certo disco, e $\mathcal{S}$ è contenuto in questo disco.

Per un metodo a più passi esplicito, $\beta_k = 0$ e $\alpha_k = 1$, quindi $\rho - z \sigma$ ha grado $k$ e coefficiente direttivo 1 per ogni $z$. La consistenza dà $\sigma(1) = \rho'(1)$, e la zero-stabilità rende la radice 1 di $\rho$ semplice, quindi $\sigma(1) \ne 0$. Sia $\beta_m \ne 0$ il coefficiente non nullo di $\sigma$ con indice $m$ più grande; allora $m < k$. Il coefficiente di $\zeta^{m}$ in $\rho - z \sigma$ è $\alpha_m - z \beta_m$. Per le formule di Viète, a meno del segno, è uguale alla somma dei prodotti di $k - m$ tra le $k$ radici. Se tutte le radici fossero nel disco unitario chiuso, questa somma avrebbe modulo al più $\binom{k}{m}$. Ma $\lvert \alpha_m - z \beta_m \rvert \to \infty$ per $\lvert z \rvert \to \infty$. Quindi per $\lvert z \rvert$ grande almeno una radice sta all'esterno del disco, e $z \notin \mathcal{S}$.
:::

::: lean thm:stf-explicit-not-a-stable
:::

## Il test del principio di massimo

Per verificare l'A-stabilità di una funzione razionale $R$ non è necessario testare ogni punto del semipiano. Basta il bordo.

::: proposition prop:stf-maximum-principle (Test sull'asse immaginario) {lean="none: the proof needs the maximum modulus principle for a rational function on the left half plane, and it is long"}
Un metodo di Runge-Kutta con funzione di stabilità $R$ è A-stabile se e solo se $R$ non ha poli in $\mathbb{C}^{-}$ e $\lvert R(i y) \rvert \le 1$ per ogni $y$ reale.
:::

::: proof
Se il metodo è A-stabile, allora $\lvert R \rvert \le 1$ su $\mathbb{C}^{-}$, quindi $R$ non ha poli lì, e l'asse immaginario appartiene a $\mathbb{C}^{-}$. Viceversa, supponi che valgano le due condizioni. Allora $R$ è olomorfa su un aperto che contiene $\mathbb{C}^{-}$. Poiché $R$ è razionale, il limite $R(\infty) = \lim_{\lvert z \rvert \to \infty} R(z)$ esiste in $\mathbb{C} \cup \{ \infty \}$, e $\lvert R(\infty) \rvert = \lim_{y \to \infty} \lvert R(i y) \rvert \le 1$. Sia $\varepsilon > 0$, e scegli $r$ abbastanza grande che $\lvert R(z) \rvert \le 1 + \varepsilon$ per $\lvert z \rvert \ge r$. Sul semidisco chiuso $\{ \lvert z \rvert \le r , \ \operatorname{Re} z \le 0 \}$ per il principio del massimo modulo $\lvert R \rvert$ non supera il suo massimo sul bordo. Questo massimo è al più $1 + \varepsilon$: sul segmento dell'asse immaginario è al più 1, e sull'arco al più $1 + \varepsilon$. Poiché $\varepsilon$ e $r$ sono arbitrari, $\lvert R(z) \rvert \le 1$ su $\mathbb{C}^{-}$.
:::

Per il metodo di Gauss a due stadi della @sec:stf-implicit-rk, $R(z) = (1 + z/2 + z^{2}/12)/(1 - z/2 + z^{2}/12)$. Il denominatore ha radici $3 \pm i \sqrt{3}$, nel semipiano destro. Sull'asse immaginario il numeratore in $i y$ è il complesso coniugato del denominatore in $i y$, quindi $\lvert R(i y) \rvert = 1$. Per la @prop:stf-maximum-principle il metodo è A-stabile, di ordine 4.

## L-stabilità

L'A-stabilità non basta a far scomparire le componenti rapide. Il metodo dei trapezi ha $R(z) \to -1$ per $z \to -\infty$. Su una componente con $h \lambda = -1000$ moltiplica l'errore per $R(-1000) = -0.996$ a ogni passo: l'errore cambia segno a ogni passo e decade lentamente, mentre la componente esatta è sparita dopo un passo. Eulero implicito ha $R(-1000) = 1/1001$.

::: definition def:stf-l-stable (Metodo L-stabile)
Un metodo di Runge-Kutta è **L-stabile** se è A-stabile e $\lim_{z \to \infty} R(z) = 0$.
:::

::: lean def:stf-l-stable
:::

Eulero implicito è L-stabile. Il metodo dei trapezi e tutti i metodi di Gauss non lo sono. La @fig:stf-l-stability confronta $\lvert R(-x) \rvert$ con $e^{-x}$ per quattro metodi. Per $x \le 1$ tutti e quattro coincidono con l'esponenziale, e differiscono per $x$ grande, dove solo i metodi L-stabili smorzano. Lo smorzamento di un metodo L-stabile può essere debole per $x$ moderato: Radau IIA di ordine 5 ha $R(z) \approx -3/z$, più grande del valore $1/(1 + x)$ di Eulero implicito per $x > 15$, ma tende a 0.

::: figure fig:stf-l-stability {fig=c1-stf-l-stability width=0.8}
$\lvert R(-x) \rvert$ per $0.1 \le x \le 10^{4}$ in scala logaritmica sui due assi, con $e^{-x}$ (in grigio). Eulero implicito dà $1/(1 + x)$, e Radau IIA di ordine 5 decade come $3/x$. Il metodo dei trapezi si annulla in $x = 2$ e poi tende a 1. Il metodo di Gauss di ordine 4 ha il suo valore minimo $0.072$ in $x = 3.46$ e poi tende a 1.
:::

## A($\alpha$)-stabilità

Per i metodi a più passi la seconda barriera della @sec:stf-second-barrier esclude l'A-stabilità oltre l'ordine 2. O. Widlund propose una proprietà più debole [@widlund1967]. Molti problemi rigidi hanno autovalori vicini all'asse reale negativo, quindi un settore attorno a esso spesso basta.

::: definition def:stf-a-alpha (Metodo A(α)-stabile)
Sia $0 < \alpha \le \pi/2$. Un metodo è **A(α)-stabile** se la sua regione contiene il settore $\{ z \ne 0 : \lvert \arg(-z) \rvert \le \alpha \}$.
:::

::: lean def:stf-a-alpha
:::

L'A-stabilità è l'A($\pi/2$)-stabilità. Nella @fig:stf-bdf-regions i raggi tratteggiati indicano il più grande settore di questo tipo per BDF1-BDF6. L'angolo è il valore minimo di $\lvert \arg(-z) \rvert$ sui punti $z$ del luogo di frontiera che stanno nel semipiano sinistro. BDF1 e BDF2 sono A-stabili, e BDF3-BDF6 hanno $\alpha = 86.03°$, $73.35°$, $51.84°$ e $17.84°$. Un $\alpha$ piccolo è un limite vero: un autovalore con $\arg(-\lambda)$ vicino a $90°$, come in un'oscillazione poco smorzata, può risultare instabile con BDF6 per un passo moderato.

::: pitfall pit:stf-a-stable-not-enough (A-stabile non equivale a buono)
Un metodo A-stabile non cresce sui problemi lineari rigidi, ma può comunque dare risposte poco accurate. Con il metodo dei trapezi e un passo grande, le componenti rapide cambiano segno a ogni passo e decadono lentamente, come nella @fig:stf-l-stability. Un risolutore per problemi rigidi ha bisogno di un forte smorzamento all'infinito, un metodo L-stabile, oppure un avvio più liscio.
:::

::: check chk:stf-a-stability
1. Calcola $\lvert R(i y) \rvert$ per Eulero implicito. Il metodo è L-stabile?
2. Dimostra che il metodo $\theta$ $y_{n + 1} = y_n + h ((1 - \theta) f_n + \theta f_{n + 1})$ ha $R(z) = (1 + (1 - \theta) z)/(1 - \theta z)$, e trova $R(\infty)$.
3. Un sistema ha autovalori $-10^{4}$ e $-1 \pm 100 i$. BDF5 è stabile su di esso per ogni $h > 0$?
:::
