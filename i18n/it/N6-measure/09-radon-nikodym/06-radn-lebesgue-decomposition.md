---
title: La decomposizione di Lebesgue
source: content/N6-measure/09-radon-nikodym/06-radn-lebesgue-decomposition.md
source_hash: "3d10d8a9"
translator: agent
reviewed_by: ""
---

Una misura può non essere né assolutamente continua né singolare rispetto a $\mu$. La misura $\delta_0 + m$ su $\mathbb{R}$ non è né l'una né l'altra cosa rispetto a $m$, ma è la somma di una parte assolutamente continua e di una parte singolare. Questo accade sempre.

::: theorem thm:radn-lebesgue-decomposition (Decomposizione di Lebesgue)
Siano $\mu$ e $\nu$ misure σ-finite su $(X, \mathcal{A})$. Esistono due misure $\nu_a$ e $\nu_s$, e sono uniche, tali che
$$ \nu = \nu_a + \nu_s , \qquad \nu_a \ll \mu , \qquad \nu_s \perp \mu . $$
:::

::: proof
Sia $\rho = \mu + \nu$, una misura σ-finita. Poiché $\mu \ll \rho$, per il @thm:radn-radon-nikodym si ha $u = \frac{d\mu}{d\rho} \ge 0$. Sia $S = \{u = 0\}$ e poniamo $\nu_s(A) = \nu(A \cap S)$ e $\nu_a(A) = \nu(A \setminus S)$. Allora $\mu(S) = \int_S u \, d\rho = 0$ e $\nu_s(X \setminus S) = 0$, quindi $\nu_s \perp \mu$. Se $\mu(A) = 0$, allora $\int_A u \, d\rho = 0$, quindi $u = 0$ $\rho$-quasi ovunque su $A$ (@prop:lint-zero-ae). Poiché $u > 0$ su $A \setminus S$, quest'insieme ha misura $\rho$ nulla, dunque misura $\nu$ nulla, e $\nu_a(A) = 0$. Quindi $\nu_a \ll \mu$.

Per l'unicità, sia $\nu = \lambda_a + \lambda_s$ un'altra somma di questo tipo, con $\mu(S') = 0$ e $\lambda_s(X \setminus S') = 0$. Poniamo $T = S \cup S'$, quindi $\mu(T) = 0$. Per $A \in \mathcal{A}$, $\nu_a(A \cap T) = \lambda_a(A \cap T) = 0$ e $\nu_s(A \setminus T) = \lambda_s(A \setminus T) = 0$. Quindi $\nu_s(A) = \nu(A \cap T) = \lambda_s(A)$ e $\nu_a(A) = \nu(A \setminus T) = \lambda_a(A)$.
:::

La coppia $(\nu_a, \nu_s)$ è la **decomposizione di Lebesgue** di $\nu$ rispetto a $\mu$. Per il @thm:radn-radon-nikodym, $\nu_a = g \cdot \mu$ per una certa $g \ge 0$, quindi
$$ \nu(A) = \int_A g \, d\mu + \nu_s(A) . $$ {#eq:radn-lebesgue-decomposition}

Sulla retta reale, con $\mu = m$, la parte singolare si divide ancora in due. Una **misura singolare continua** su $\mathbb{R}$ è una misura di Borel $\lambda$ tale che $\lambda \perp m$ e $\lambda(\{x\}) = 0$ per ogni punto $x$. Se è finita sugli insiemi limitati, la sua funzione di ripartizione è continua. La misura di Cantor è un esempio (@ex:radn-lebesgue-dirac-cantor).

::: proposition prop:radn-line-decomposition (Tre parti di una misura sulla retta)
Sia $\nu$ una misura di Borel su $\mathbb{R}$ finita sugli insiemi limitati. Allora $\nu = \nu_{ac} + \nu_{sc} + \nu_d$, dove $\nu_{ac} \ll m$, $\nu_{sc}$ è singolare continua e $\nu_d = \sum_{x \in D} \nu(\{x\}) \delta_x$ per l'insieme numerabile $D = \{x : \nu(\{x\}) > 0\}$. Le tre parti sono uniche.
:::

::: proof
La misura $\nu$ è σ-finita, poiché $\nu([-k, k]) < \infty$. L'insieme $D \cap [-k, k]$ ha al più $j \nu([-k, k])$ punti di massa almeno $\frac1j$, quindi $D$ è numerabile. Consideriamo la decomposizione di Lebesgue $\nu = \nu_a + \nu_s$ rispetto a $m$ e poniamo $\nu_{ac} = \nu_a$. Poiché $\nu_a$ non assegna massa ai punti, gli atomi di $\nu_s$ sono quelli di $\nu$. Quindi $\nu_d(A) = \nu_s(A \cap D)$ e $\nu_{sc}(A) = \nu_s(A \setminus D)$ è singolare continua. Per l'unicità, $\nu_{sc} + \nu_d \perp m$, quindi $\nu_{ac} = \nu_a$ per il @thm:radn-lebesgue-decomposition, e $\nu_d$ è determinata dalle masse dei punti.
:::

La @fig:radn-decomposition rappresenta le tre parti di una misura di probabilità su $[0, 1]$ tramite le loro funzioni di ripartizione. I salti di $F$ danno $\nu_d$, la scala di Cantor dà $\nu_{sc}$ e la parte liscia dà $\nu_{ac}$.

::: figure fig:radn-decomposition {fig=n6-radn-decomposition width=0.95}
La funzione di ripartizione $F(x) = 0.4 x^2 + 0.35 c(x) + 0.15 \cdot \mathbf{1}_{[0.5, 1]}(x) + 0.1 \cdot \mathbf{1}_{[0.8, 1]}(x)$ su $[0, 1]$, dove $c$ è la funzione di Cantor, e le sue tre parti. La parte assolutamente continua ha densità $0.8 x$. La parte singolare continua è $0.35 \mu_c$. La parte atomica ha le masse $0.15$ in $0.5$ e $0.1$ in $0.8$.
:::

::: check chk:radn-lebesgue-decomposition
1. Trova la decomposizione di Lebesgue di $\nu = \delta_0 + \delta_1$ rispetto a $\mu = \delta_0 + m$.
2. Per la misura della @fig:radn-decomposition, trova $\nu_{ac}([0, \frac12])$, $\nu_{sc}([0, \frac12])$ e $\nu_d([0, \frac12])$.
3. Nella dimostrazione del teorema, perché ogni insieme di misura $\rho$ nulla ha anche misura $\nu$ nulla?
:::
