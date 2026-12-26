---
title: Distribuzioni
source: content/N7-functional-analysis/12-schwartz-distributions/05-lcvx-distributions.md
source_hash: "29beb8a8"
translator: agent
reviewed_by: ""
---

Funzioni, misure, il delta e il valore principale di $1/x$ danno tutti applicazioni lineari sulle funzioni test con una maggiorazione su ogni compatto.

::: definition def:lcvx-distribution (Distribuzione)
Una **distribuzione di Schwartz** su $\Omega$ è un funzionale lineare $u$ su $C_c^\infty(\Omega)$ con questa proprietà. Per ogni insieme compatto $K \subseteq \Omega$ esistono una costante $C$ e un intero $m \ge 0$ tali che
$$ |\langle u, \varphi \rangle| \le C \, p_m(\varphi) \qquad (\varphi \in \mathcal{D}_K) . $$ {#eq:lcvx-distribution-bound}
Qui $\langle u, \varphi \rangle$ è il valore di $u$ in $\varphi$, e $p_m$ è la norma @eq:lcvx-pm. Le distribuzioni su $\Omega$ formano lo spazio vettoriale $\mathcal{D}'(\Omega)$.
:::

::: lean def:lcvx-distribution
:::

Per la @prop:lcvx-continuity, la maggiorazione dice che $u$ è continua su ogni spazio di Fréchet $\mathcal{D}_K$. In modo equivalente, $\langle u, \varphi_j \rangle \to \langle u, \varphi \rangle$ per ogni successione $\varphi_j \to \varphi$ in $\mathcal{D}(\Omega)$. Infatti, se la maggiorazione non vale su $K$, esistono $\varphi_m \in \mathcal{D}_K$ con $|\langle u, \varphi_m \rangle| > m \, p_m(\varphi_m)$. Allora $\theta_m = \varphi_m / (m \, p_m(\varphi_m))$ soddisfa $p_k(\theta_m) \le 1/m$ per $k \le m$, quindi $\theta_m \to 0$, mentre $|\langle u, \theta_m \rangle| > 1$.

## Funzioni e misure

Sia $g \in L^1_{\mathrm{loc}}(\Omega)$, cioè $g$ è integrabile su ogni sottoinsieme compatto di $\Omega$. Allora
$$ \langle u_g, \varphi \rangle = \int_\Omega g(x) \, \varphi(x) \, dx $$
definisce una distribuzione, con $|\langle u_g, \varphi \rangle| \le \big( \int_K |g| \big) \, p_0(\varphi)$ su $\mathcal{D}_K$. Per la proposizione seguente $u_g$ determina $g$, quindi scriviamo $g$ al posto di $u_g$. Sia $K_j$ come nella dimostrazione del @thm:lcvx-mollifier-density.

::: proposition prop:lcvx-function-determined (Una distribuzione determina la funzione)
Sia $g \in L^1_{\mathrm{loc}}(\Omega)$ con $\int g \varphi \, dx = 0$ per ogni $\varphi \in C_c^\infty(\Omega)$. Allora $g = 0$ quasi ovunque. Quindi $u_{g_1} = u_{g_2}$ esattamente quando $g_1 = g_2$ quasi ovunque.
:::

::: proof
Fissa $j$, sia $G = g \, \mathbf{1}_{K_{j+1}}$, prolungata con $0$, e sia $0 < \varepsilon \le 1/(j (j + 1))$. Per $x \in K_j$, la palla $B(x, \varepsilon)$ è contenuta in $K_{j+1}$, e $y \mapsto \rho_\varepsilon(x - y)$ è una funzione test su $\Omega$. Quindi
$$ G * \rho_\varepsilon(x) = \int g(y) \, \rho_\varepsilon(x - y) \, dy = 0 . $$
Per la @prop:ldiff-approximate-identity, $G * \rho_\varepsilon(x) \to G(x) = g(x)$ per quasi ogni $x \in K_j$. Quindi $g = 0$ quasi ovunque su $K_j$, e sull'unione $\Omega$ dei $K_j$.
:::

::: lean prop:lcvx-function-determined
:::

Per $a \in \Omega$, la **distribuzione delta di Dirac** $\delta_a$ è
$$ \langle \delta_a , \varphi \rangle = \varphi(a) , $$
con $|\langle \delta_a, \varphi \rangle| \le p_0(\varphi)$. Scriviamo $\delta$ per $\delta_0$. È la misura di Dirac di N6 che agisce sulle funzioni test, e non è una funzione. Se $g \in L^1_{\mathrm{loc}}(\mathbb{R}^n)$ avesse $\int g \varphi \, dx = \varphi(0)$ per ogni $\varphi$, allora la @prop:lcvx-function-determined su $\mathbb{R}^n \setminus \{0\}$ darebbe $g = 0$ quasi ovunque, e quindi $\psi(0) = 0$, e questo è falso.

Una misura di Radon $\mu$ su $\Omega$ (@def:rmk-radon) dà $\langle \mu, \varphi \rangle = \int \varphi \, d\mu$, con $|\langle \mu, \varphi \rangle| \le \mu(K) \, p_0(\varphi)$. Due misure di Radon con la stessa distribuzione coincidono su $C_c(\Omega)$, per la parte 3 del @thm:lcvx-mollifier-density, quindi sono uguali per il @thm:rmk-riesz.

## Il valore principale di 1/x

La funzione $1/x$ non è integrabile vicino a $0$, ma, poiché è dispari, dà lo stesso una distribuzione.

::: proposition prop:lcvx-principal-value (Il valore principale di $1/x$)
Sia $\varphi \in C_c^\infty(\mathbb{R})$ con supporto in $[-R, R]$. Il limite
$$ \Big\langle \operatorname{pv} \frac{1}{x} , \varphi \Big\rangle = \lim_{\varepsilon \to 0} \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx $$ {#eq:lcvx-pv}
esiste, è uguale a $\int_0^\infty \frac{\varphi(x) - \varphi(-x)}{x} \, dx$, e il suo valore assoluto è al più $2 R \sup |\varphi'|$. Quindi l'@eq:lcvx-pv definisce una distribuzione su $\mathbb{R}$.
:::

::: proof
Il cambio di variabile $x \mapsto -x$ su $(-\infty, -\varepsilon]$ dà
$$ \int_{|x| \ge \varepsilon} \frac{\varphi(x)}{x} \, dx = \int_\varepsilon^R \frac{\varphi(x) - \varphi(-x)}{x} \, dx . $$
Per il teorema di Lagrange, $|\varphi(x) - \varphi(-x)| \le 2 x \sup |\varphi'|$. Quindi l'integrando è al più $2 \sup |\varphi'|$, e il limite esiste con la maggiorazione enunciata, che è l'@eq:lcvx-distribution-bound con $C = 2 R$ e $m = 1$.
:::

::: lean prop:lcvx-principal-value
:::

Questa distribuzione è il **valore principale di 1/x**. La @fig:lcvx-principal-value mostra l'idea: vicino all'intervallo tolto, i valori grandi sui due lati si cancellano quasi.

::: figure fig:lcvx-principal-value {fig=n7-lcvx-principal-value width=0.95}
A sinistra: il grafico di $1/x$ con l'intervallo $(-\varepsilon, \varepsilon)$ rimosso, per $\varepsilon = 0.2$. A destra: i prodotti $\varphi(x)/x$ per una funzione test $\varphi$ con $\varphi(0) \ne 0$. Le aree in ombra sui due lati dell'intervallo tolto hanno segni opposti.
:::

## L'ordine di una distribuzione

Nell'@eq:lcvx-distribution-bound l'intero $m$ può dipendere da $K$. Una distribuzione ha ordine al più $m$ se la maggiorazione vale con questo $m$ su ogni $K$, con $C$ che dipende da $K$. L'**ordine di una distribuzione** è il più piccolo $m$ di questo tipo, oppure $\infty$. Il valore principale di $1/x$ ha ordine al più $1$.

Per un compatto $K \subseteq \Omega$ e $s > 0$ con $K_{2 s} \subseteq \Omega$, la funzione $\chi = \mathbf{1}_{K_s} * \rho_s$ è una funzione test con $0 \le \chi \le 1$, $\chi = 1$ su $K$ e supporto in $K_{2 s}$, per la parte 1 del @thm:lcvx-mollifier-density. La chiamiamo funzione di taglio.

::: proposition prop:lcvx-order (Distribuzioni di ordine 0 e di ordine infinito)
1. La distribuzione di una funzione in $L^1_{\mathrm{loc}}(\Omega)$, di una misura di Radon, o di un delta $\delta_a$ ha ordine $0$.
2. La distribuzione $\langle u, \varphi \rangle = \sum_{k \ge 1} \varphi^{(k)}(k)$ su $\mathbb{R}$ ha ordine infinito.
:::

::: proof
La parte 1 segue dalle maggiorazioni già viste. Nella parte 2, se $K \subseteq [-N, N]$, allora $|\langle u, \varphi \rangle| \le N \, p_N(\varphi)$ su $\mathcal{D}_K$. Supponi che $u$ abbia ordine al più $m$, con la costante $C$ su $[k - 1, k + 1]$ per $k = m + 1$. Sia $\theta(x) = \chi(x) \, x^k / k!$ per una funzione di taglio $\chi$ con $\chi = 1$ vicino a $0$ e supporto in $(-1, 1)$. Per $0 < r \le 1$, la funzione test $\varphi_r(x) = r^k \theta((x - k)/r)$ ha supporto in $(k - 1, k + 1)$, quindi $\langle u, \varphi_r \rangle = \theta^{(k)}(0) = 1$. Le sue derivate di ordine $j \le m$ sono $r^{k - j} \theta^{(j)}((x - k)/r)$, quindi $p_m(\varphi_r) \le r \, p_m(\theta)$. Allora $1 \le C r \, p_m(\theta)$ per ogni $r$, e questo è falso.
:::

::: lean prop:lcvx-order
:::

## Il supporto di una distribuzione

Una distribuzione $u$ si annulla su un aperto $V \subseteq \Omega$ se $\langle u, \varphi \rangle = 0$ per ogni $\varphi$ con supporto in $V$. Il **supporto di una distribuzione** $u$, scritto $\operatorname{supp} u$, è l'insieme chiuso dei punti di $\Omega$ che non hanno un intorno aperto su cui $u$ si annulla.

::: lemma lem:lcvx-local (L'annullamento è locale)
Se $u \in \mathcal{D}'(\Omega)$ si annulla su ogni insieme di una famiglia di aperti, allora si annulla sulla loro unione. In particolare, $u$ si annulla su $\Omega \setminus \operatorname{supp} u$.
:::

::: proof
Sia $\varphi$ con supporto $K$ nell'unione. Ogni $x \in K$ ha una palla $B(x, 2 r)$ dentro un insieme della famiglia, e un numero finito di palle $B(x_l, r_l)$ ricopre $K$. Le funzioni test $\eta_l(y) = \psi((y - x_l)/r_l)$ hanno supporto dentro insiemi della famiglia, e $\eta = \sum_l \eta_l$ è positiva sull'unione $U$ delle palle. Sia $\varphi_l = \varphi \, \eta_l / \eta$ su $U$ e $\varphi_l = 0$ su $\Omega \setminus K$. Le formule coincidono su $U \setminus K$, quindi $\varphi_l$ è liscia. Allora $\varphi = \sum_l \varphi_l$, e $\langle u, \varphi_l \rangle = 0$.
:::

::: lean lem:lcvx-local
:::

Per $g$ continua, la @prop:lcvx-function-determined mostra che $u_g$ si annulla su $V$ esattamente quando $g = 0$ su $V$. Quindi $\operatorname{supp} u_g = \operatorname{supp} g$.

::: proposition prop:lcvx-point-support (Distribuzioni con supporto in un punto) {lean="none: the proof needs the Taylor formula in several variables with bounds for all the derivatives of the remainder, which Mathlib does not have"}
Sia $u \in \mathcal{D}'(\mathbb{R}^n)$ con $\operatorname{supp} u \subseteq \{0\}$. Allora esistono $m$ e costanti $c_\alpha$ tali che
$$ \langle u, \varphi \rangle = \sum_{|\alpha| \le m} c_\alpha \, \partial^\alpha \varphi(0) \qquad (\varphi \in C_c^\infty(\mathbb{R}^n)) . $$
:::

::: proof
Siano $C$ e $m$ le costanti dell'@eq:lcvx-distribution-bound per $K = \overline{B}(0, 1)$. Prendi una funzione di taglio $\chi$ con $\chi = 1$ su $B(0, \frac12)$ e supporto in $K$, e $\chi_r(x) = \chi(x/r)$ per $0 < r \le 1$.

Supponi prima che $\partial^\alpha \varphi(0) = 0$ per ogni $|\alpha| \le m$. Per il @lem:lcvx-local, $\langle u, (1 - \chi_r) \varphi \rangle = 0$. Dunque $|\langle u, \varphi \rangle| = |\langle u, \chi_r \varphi \rangle| \le C \, p_m(\chi_r \varphi)$. Per $|\beta| \le m$, la regola di Leibniz scrive $\partial^\beta (\chi_r \varphi)$ come somma di termini $\partial^{\beta - \gamma} \chi_r \, \partial^\gamma \varphi$, che si annullano per $|x| > r$. Qui $|\partial^{\beta - \gamma} \chi_r| \le r^{-|\beta - \gamma|} p_m(\chi)$. Le derivate di $\partial^\gamma \varphi$ di ordine al più $m - |\gamma|$ si annullano in $0$. La formula di Taylor di ordine $m - |\gamma|$ (@thm:taylor-higher-order-rn), o il teorema di Lagrange se $|\gamma| = m$, applicata alle parti reale e immaginaria, dà $|\partial^\gamma \varphi(x)| \le A |x|^{m + 1 - |\gamma|}$ per $|x| \le 1$, con $A$ che dipende da $n$, $m$ e $p_{m+1}(\varphi)$. Quindi ogni termine è al più una costante per $r^{m + 1 - |\beta|} \le r$. Dunque $p_m(\chi_r \varphi) \to 0$ per $r \to 0$, e $\langle u, \varphi \rangle = 0$.

Per una $\varphi$ qualsiasi, applica questo risultato a $\varphi - \chi \sum_{|\alpha| \le m} \partial^\alpha \varphi(0) \, x^\alpha / \alpha!$. Quindi $\langle u, \varphi \rangle = \sum_{|\alpha| \le m} c_\alpha \, \partial^\alpha \varphi(0)$ con $c_\alpha = \langle u, \chi x^\alpha \rangle / \alpha!$.
:::

## Accoppiamento al computer

Al computer calcoliamo gli accoppiamenti con formule di quadratura. Per il valore principale usiamo la forma simmetrica della @prop:lcvx-principal-value, che non ha un punto singolare.

::: algorithm alg:lcvx-pairing (Accoppiare una distribuzione con una funzione test)
1. in ingresso una funzione test $\varphi$ con supporto in $[-R, R]$, un numero $N$ di sottointervalli, e una distribuzione: una densità $g$, una massa puntuale $c \, \delta_a$, o $\operatorname{pv} \frac{1}{x}$
2. per una massa puntuale, restituisci $c \, \varphi(a)$
3. per una densità, sia $h = 2 R / N$ e $x_i = -R + (i + \frac12) h$, e restituisci $h \sum_{i < N} g(x_i) \varphi(x_i)$
4. per il valore principale, sia $h = R/N$ e $x_i = (i + \frac12) h$, e restituisci $h \sum_{i < N} (\varphi(x_i) - \varphi(-x_i)) / x_i$
:::

```go file=examples/N7/distrib/distrib.go region=pairing
switch d.Kind {
case Point:
    return d.C * phi(d.A)
case Density:
    h := 2 * r / float64(n)
    s := 0.0
    for i := range n {
        x := -r + (float64(i)+0.5)*h
        s += d.G(x) * phi(x)
    }
    return h * s
default:
    h := r / float64(n)
    s := 0.0
    for i := range n {
        x := (float64(i) + 0.5) * h
        s += (phi(x) - phi(-x)) / x
    }
    return h * s
}
```

Nel passo 4 i punti medi sono positivi, quindi il rapporto non viene mai calcolato in $x = 0$.

::: check chk:lcvx-distributions
1. L'applicazione $\varphi \mapsto \varphi'(0)^2$ è una distribuzione? E $\varphi \mapsto \int_0^1 \varphi'(x) \, dx$?
2. Trova il supporto della distribuzione $\varphi \mapsto \int_0^1 \varphi(x) \, dx + \varphi(3)$.
3. Calcola $\langle \operatorname{pv} \frac1x, \varphi \rangle$ per una funzione test pari $\varphi$.
:::
