---
title: Il teorema della convergenza monotona
source: content/N6-measure/06-convergence-theorems/02-mct-monotone.md
source_hash: "c29d3b5e"
translator: agent
reviewed_by: ""
---

Cominciamo con un esempio in cui le funzioni crescono. Sia $f(x) = x^{-1/2}$ su $(0, 1]$ e troncala all'altezza $n$: $f_n = \min(f, n)$. La @fig:mct-monotone mostra $f_1, \dots, f_4$ che salgono riempiendo l'area sotto $f$.

::: figure fig:mct-monotone {fig=n6-mct-monotone width=0.8}
La funzione $f(x) = x^{-1/2}$ su $(0, 1]$ (tratteggiata) e i suoi troncamenti $f_n = \min(f, n)$ per $n = 1, 2, 3, 4$. Il troncamento $f_n$ ha la parte piatta di valore $n$ su $(0, n^{-2})$ e coincide con $f$ su $[n^{-2}, 1]$. La sua area è $2 - \frac1n$ e le aree crescono verso $2$, l'area sotto $f$.
:::

La parte piatta di $f_n$ ha area $n \cdot n^{-2} = \frac1n$, e il resto ha area $\int_{n^{-2}}^{1} x^{-1/2} \, dx = 2 - \frac2n$. Quindi $\int f_n = 2 - \frac1n$. Il limite $2$ è l'integrale improprio di Riemann di $f$, e il teorema seguente dice che è anche $\int f \, dm$.

## Il teorema

::: theorem thm:mct-monotone (Teorema della convergenza monotona)
Siano $f_1, f_2, \dots$ funzioni misurabili $X \to [0, \infty]$ con $f_1 \le f_2 \le \cdots$, e sia $f = \lim_n f_n$. Allora
$$ \int f \, d\mu = \lim_{n \to \infty} \int f_n \, d\mu . $$ {#eq:mct-monotone}
:::

Questo è il **teorema della convergenza monotona**. Il limite $f$ esiste in ogni punto, come limite di una successione crescente in $[0, \infty]$, ed è misurabile per il @thm:mfn-limits. Entrambi i membri dell'@eq:mct-monotone possono essere $\infty$.

::: proof
Poiché $f_n \le f_{n + 1} \le f$, gli integrali $\int f_n$ crescono e sono al più $\int f$. Quindi $L = \lim_n \int f_n$ esiste in $[0, \infty]$ e $L \le \int f$.

Per la disuguaglianza opposta costruiamo funzioni semplici sotto le $f_n$. Per il @thm:mfn-simple-approx, ogni $f_n$ ha le sue scale $\varphi_{n, 1} \le \varphi_{n, 2} \le \cdots$, funzioni semplici con $0 \le \varphi_{n, k} \le f_n$ e $\varphi_{n, k} \to f_n$ per $k \to \infty$. Poni
$$ \psi_k = \max(\varphi_{1, k}, \varphi_{2, k}, \dots, \varphi_{k, k}). $$
Ogni $\psi_k$ è una funzione semplice, e $\psi_k \le \psi_{k + 1}$, poiché ogni $\varphi_{n, k} \le \varphi_{n, k + 1}$. Per $n \le k$ si ha $\varphi_{n, k} \le f_n \le f_k$, quindi $\psi_k \le f_k \le f$. Ora fissa $n$. Per $k \ge n$ si ha $\psi_k \ge \varphi_{n, k}$, quindi $\lim_k \psi_k \ge f_n$. Questo vale per ogni $n$, quindi $\lim_k \psi_k \ge f$, e con $\psi_k \le f$ si ottiene $\psi_k \to f$.

Quindi le funzioni semplici $\psi_k$ crescono verso $f$. Per il @thm:lint-simple-increasing, $\int \psi_k \to \int f$. Poiché $\int \psi_k \le \int f_k \le L$, si ottiene $\int f \le L$.
:::

Il teorema richiede soltanto che le $f_n$ crescano, non importa di quanto. Se le $f_n$ crescono soltanto quasi ovunque, ponile tutte uguali a $0$ sull'insieme di misura nulla dove l'ordine non vale. Per la @prop:lint-zero-ae nessun integrale cambia, quindi l'@eq:mct-monotone vale ancora per ogni $f$ misurabile con $f = \lim_n f_n$ quasi ovunque.

Le successioni della @sec:mct-escape non crescono, e il teorema non vi si applica. Una successione decrescente può perdere massa: $\mathbf{1}_{[n, \infty)}$ decresce a $0$, ma ogni integrale è $\infty$ (@exr:mct-decreasing).

## Serie di funzioni non negative

Le somme parziali di una serie a termini non negativi crescono, quindi il teorema permette di integrarle termine a termine.

::: proposition prop:mct-series
Siano $g_1, g_2, \dots$ funzioni misurabili $X \to [0, \infty]$. Allora
$$ \int \sum_{k=1}^{\infty} g_k \, d\mu = \sum_{k=1}^{\infty} \int g_k \, d\mu . $$ {#eq:mct-series}
:::

::: proof
Le somme parziali $S_n = g_1 + \dots + g_n$ sono misurabili e crescono verso $\sum_k g_k$. Per il @thm:lint-additive, $\int S_n = \sum_{k \le n} \int g_k$. Fai tendere $n$ a $\infty$ e usa il @thm:mct-monotone.
:::

::: example ex:mct-series-geometric
Su $[0, 1)$, $\sum_{k=0}^{\infty} x^k = \frac{1}{1 - x}$. I termini sono non negativi e $\int_0^1 x^k \, dx = \frac1{k + 1}$, quindi l'@eq:mct-series dà $\int_{[0, 1)} \frac{dx}{1 - x} = \sum_k \frac1{k + 1} = \infty$. Il teorema calcola anche integrali infiniti.
:::

## Misure con una densità

::: proposition prop:mct-density-measure
Sia $g : X \to [0, \infty]$ misurabile e poni
$$ \nu(A) = \int_A g \, d\mu \qquad (A \in \mathcal{A}). $$
Allora $\nu$ è una misura su $\mathcal{A}$, con $\nu(A) = 0$ ogni volta che $\mu(A) = 0$, e per ogni $f : X \to [0, \infty]$ misurabile
$$ \int f \, d\nu = \int f g \, d\mu . $$ {#eq:mct-density}
:::

::: proof
$\nu(\varnothing) = 0$. Se $A_1, A_2, \dots$ sono disgiunti con unione $A$, allora $g \mathbf{1}_A = \sum_k g \mathbf{1}_{A_k}$, e la @prop:mct-series dà $\nu(A) = \sum_k \nu(A_k)$. Se $\mu(A) = 0$, allora $g \mathbf{1}_A = 0$ quasi ovunque, quindi $\nu(A) = 0$ per la @prop:lint-zero-ae.

Per $f = \mathbf{1}_A$ l'@eq:mct-density è la definizione di $\nu$. Entrambi i membri sono lineari in $f$ (@thm:lint-additive), quindi l'uguaglianza vale per le funzioni semplici $f \ge 0$. Per una $f$ generale, prendi le sue scale $\varphi_k \uparrow f$. Allora $\varphi_k g \uparrow f g$, e il @thm:mct-monotone applicato a entrambi i membri dà l'@eq:mct-density.
:::

 Diciamo che $\nu$ è la **misura con densità** $g$ rispetto a $\mu$ e scriviamo $\nu = g \cdot \mu$. Per esempio, $g(x) = e^{-x}$ su $[0, \infty)$ dà la legge esponenziale di P1, e $\nu([0, t]) = 1 - e^{-t}$. Il Capitolo 9 si chiede quali misure hanno una densità, e la risposta è il teorema di Radon-Nikodym.

::: check chk:mct-monotone
1. Trova $\int_0^1 \min(x^{-1/3}, n) \, dx$ e il suo limite.
2. In quale punto della dimostrazione del @thm:mct-monotone si usa che ogni $\varphi_{n, k} \le \varphi_{n, k + 1}$?
3. Sia $\nu = g \cdot m$ con $g = 2 \cdot \mathbf{1}_{[0, 1]}$. Trova $\nu([\frac12, 3])$ e $\int x \, d\nu$.
:::
