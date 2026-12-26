---
title: Una popolazione con età
source: content/N9-partial-differential-equations/02-transport-characteristics/06-pfo-population.md
source_hash: "f21720c9"
translator: agent
reviewed_by: ""
---

Sia $u(a, t)$ la densità di una popolazione per età: $\int_{a_1}^{a_2} u(a, t) \, da$ è il numero di individui con età compresa tra $a_1$ e $a_2$ al tempo $t$. Dopo un anno tutti quelli che vivono hanno un anno in più. Quindi la densità trasla lungo l'asse delle età con velocità $1$. Se gli individui di età $a$ muoiono al tasso $\mu(a)$, allora
$$ u_t + u_a = -\mu(a) u , \qquad a > 0 , \; t > 0 . $$ {#eq:pfo-age}
Al tempo $0$ la densità $u(a, 0) = g(a)$ è nota. C'è un secondo bordo, all'età $a = 0$. Gli individui vi entrano per nascita, e il numero delle nascite dipende dalla popolazione stessa:
$$ u(0, t) = \int_0^\infty \beta(a) u(a, t) \, da , $$ {#eq:pfo-births}
dove $\beta(a)$ è il tasso con cui un individuo di età $a$ genera prole.

Le caratteristiche sono le rette $a - t = \text{const}$, le linee di vita degli individui. La @fig:pfo-ages mostra che partono da due assi diversi. Una retta sopra la diagonale appartiene a qualcuno nato dopo il tempo $0$, e una sotto la diagonale a qualcuno che era già vivo al tempo $0$. Lungo ogni retta $z' = -\mu(a)z$. Sia
$$ S(a) = \exp \Big( -\int_0^a \mu(s) \, ds \Big) , $$
la frazione dei neonati che raggiunge l'età $a$.

::: figure fig:pfo-ages {fig=n9-pfo-ages width=0.7}
Linee di vita nel piano $(a, t)$. Sotto la diagonale $a = t$ partono dalla popolazione iniziale, per $t = 0$. Sopra la diagonale partono dalle nascite, in $a = 0$. Ogni retta è l'insieme degli individui con un dato istante di nascita $t - a$.
:::

::: proposition prop:pfo-population (Età e crescita) {lean="none: Mathlib has no solution of the age-structured population model with the renewal equation"}
Siano $\mu, \beta \colon [0, \infty) \to [0, \infty)$, con $\mu$ continua. Sia $\beta$ limitata e continua a tratti, nulla fuori da un intervallo $[0, A]$, con $\int \beta > 0$.

1. Sia $u$ una soluzione $C^1$ dell'@eq:pfo-age su $[0, \infty) \times [0, \infty)$ con $u(a, 0) = g(a)$, e sia $B(t) = u(0, t)$. Allora
$$ u(a, t) = \begin{cases} g(a - t) \, \dfrac{S(a)}{S(a - t)} & \text{se } a \ge t , \\ B(t - a) \, S(a) & \text{se } a < t . \end{cases} $$ {#eq:pfo-age-solution}
2. Sia $r \in \mathbb{R}$ e sia $w \in C^1([0, \infty))$ con $w(0) = 1$. La funzione $e^{rt}w(a)$ soddisfa l'@eq:pfo-age e l'@eq:pfo-births se e solo se $w(a) = e^{-ra}S(a)$ e
$$ \int_0^\infty e^{-ra} \beta(a) S(a) \, da = 1 . $$ {#eq:pfo-lotka}
3. L'@eq:pfo-lotka ha una e una sola radice reale $r_0$. È positiva, nulla o negativa insieme a $R_0 - 1$, dove $R_0 = \int_0^\infty \beta(a) S(a) \, da$.
4. Sia $w_0(a) = e^{-r_0 a} S(a)$. Se $u$ è come nella parte 1 e soddisfa l'@eq:pfo-births, e se $c_1 w_0 \le g \le c_2 w_0$ con costanti $0 \le c_1 \le c_2$, allora $c_1 e^{r_0 t}w_0(a) \le u(a, t) \le c_2 e^{r_0 t}w_0(a)$ per ogni $a, t \ge 0$.
:::

::: proof
Parte 1. Lungo una linea di vita la funzione $z(s) = u(a_0 + s, t_0 + s)$ soddisfa $z' = -\mu(a_0 + s)z$, quindi $z(s) = z(0) \frac{S(a_0 + s)}{S(a_0)}$. Per $a \ge t$ prendi $(a_0, t_0) = (a - t, 0)$ e $s = t$. Per $a < t$ prendi $(a_0, t_0) = (0, t - a)$ e $s = a$, e usa $S(0) = 1$.

Parte 2. Per $u = e^{rt} w(a)$ l'@eq:pfo-age diventa $w' = -(r + \mu(a))w$. Con $w(0) = 1$ la sua soluzione è $w = e^{-ra}S(a)$. Allora l'@eq:pfo-births divisa per $e^{rt}$ dà l'@eq:pfo-lotka.

Le parti 3 e 4 sono l'oggetto dell'@exr:pfo-population.
:::

Il numero $R_0$ è il numero medio di figli di un neonato nel corso della sua vita. La parte 4 dice che la popolazione cresce come $e^{r_0 t}$ quando parte tra due multipli positivi di $w_0$. Quindi il tasso di crescita è determinato dalla sola @eq:pfo-lotka, in cui l'incognita è un numero, e non è necessario risolvere l'@eq:pfo-age.

::: example ex:pfo-constant-death (Un tasso di mortalità costante)
Sia $\mu > 0$ costante, quindi $S(a) = e^{-\mu a}$. Prima sia $\beta = \beta_0$ costante a tutte le età. Questo $\beta$ non è nullo per età elevate, ma l'integrale nell'@eq:pfo-lotka converge per $r > -\mu$, e l'equazione diventa $\frac{\beta_0}{r + \mu} = 1$. Quindi $r_0 = \beta_0 - \mu$, nascite meno morti.

Ora supponi che le nascite avvengano solo tra le età $15$ e $45$, con $\beta = 0.1$ all'anno in quell'intervallo, e sia $\mu = 0.01$ all'anno. Allora
$$ R_0 = 0.1 \, \frac{e^{-0.15} - e^{-0.45}}{0.01} = 2.2308 . $$
Più di due nascite seguono una nascita, ma solo dopo circa $30$ anni. Con $\sigma = r + 0.01$ l'@eq:pfo-lotka è $0.1 (e^{-15\sigma} - e^{-45\sigma}) = \sigma$. La sua radice positiva è $\sigma = 0.03845$, quindi $r_0 = 0.0284$. La popolazione cresce del fattore $e^{r_0} = 1.0289$ in un anno, e raddoppia in $\frac{\log 2}{r_0} = 24.4$ anni.
:::

Le due formule dell'@eq:pfo-age-solution devono combaciare sulla diagonale $a = t$. Una soluzione $C^1$ soddisfa $g(0) = B(0)$, quindi $g(0) = \int \beta g$. Richiede anche $g'(0) + \mu(0)g(0) = \int \beta(a) \big( g'(a) + \mu(a)g(a) \big) \, da$, che viene dall'@eq:pfo-age in $(0, 0)$ e dalla derivata dell'@eq:pfo-births per $t = 0$. Se la popolazione iniziale non soddisfa la prima condizione, allora $u$ salta attraverso la diagonale, e il salto si propaga lungo la linea di vita del primo neonato. La sezione successiva precisa in che senso una funzione è comunque una soluzione, per l'equazione $u_t + b \cdot \nabla u = 0$ su tutto lo spazio.

::: check chk:pfo-population
1. Sia $\mu = 0$ e supponi che nessuno nasca dopo $t = 0$. Quanto vale $u(a, t)$?
2. Sia $\mu$ costante e $\beta = \beta_0$ a tutte le età, e sia il totale $P(t) = \int_0^\infty u \, da$ finito. Integra l'@eq:pfo-age rispetto ad $a$, per una soluzione con $u \to 0$ per $a \to \infty$ e con integrali derivabili, e trova $P(t)$.
3. Il tasso di natalità $\beta$ viene raddoppiato a tutte le età. Raddoppia anche $r_0$?
:::
