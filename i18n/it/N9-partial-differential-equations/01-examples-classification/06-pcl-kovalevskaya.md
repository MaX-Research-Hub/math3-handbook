---
title: Dati analitici
source: content/N9-partial-differential-equations/01-examples-classification/06-pcl-kovalevskaya.md
source_hash: "6d0db2aa"
translator: agent
reviewed_by: ""
---

Per un'equazione ordinaria a coefficienti analitici il dato iniziale determina la serie di potenze della soluzione. Il teorema di Cauchy-Kovalevskaya fa lo stesso su una superficie non caratteristica.

## Funzioni di più variabili complesse

Sia $\Omega \subseteq \mathbb{C}^n$ aperto. Diciamo che $v \colon \Omega \to \mathbb{C}$ è olomorfa se è continua ed è una [[holomorphic-function|funzione olomorfa]] in ogni variabile $x_j$ quando le altre sono fissate. Una funzione analitica reale in un intorno di $0$ in $\mathbb{R}^n$ si prolunga a una funzione olomorfa in un intorno di $0$ in $\mathbb{C}^n$, poiché lì la sua serie di potenze converge. Per $r > 0$ sia
$$ P_r = \{ x \in \mathbb{C}^n : |x_j| < r \text{ per } j = 1, \dots, n \} , \qquad \lVert v \rVert_r = \sup_{x \in P_r} \max_i |v_i(x)| $$
per $v \colon P_r \to \mathbb{C}^N$. Per una funzione $A$ a valori nelle matrici $N \times N$ sia $\lVert A \rVert_r = \sup_{x \in P_r} \max_i \sum_l |A_{il}(x)|$. Allora $\lVert Av \rVert_r \le \lVert A \rVert_r \lVert v \rVert_r$.

::: lemma lem:pcl-loss (Una derivata costa una parte del raggio)
Sia $v \colon P_r \to \mathbb{C}^N$ olomorfa e sia $0 < \varepsilon < r$. Allora ogni $v_{x_j}$ è olomorfa su $P_r$. Se $\lVert v \rVert_r < \infty$, allora $\lVert v_{x_j} \rVert_{r - \varepsilon} \le \frac{1}{\varepsilon} \lVert v \rVert_r$.
:::

::: proof
Dimostriamo prima la maggiorazione. Siano $\lVert v \rVert_r < \infty$, $x \in P_{r - \varepsilon}$ e $0 < \rho < \varepsilon$. Come funzione della sola variabile $x_j$, ogni componente $v_i$ è olomorfa su un aperto che contiene il disco chiuso di raggio $\rho$ centrato in $x_j$. La stima di Cauchy (@thm:cif-estimates) dà $|\partial_{x_j} v_i(x)| \le \lVert v \rVert_r / \rho$. Passa al limite per $\rho \to \varepsilon$. Per la prima affermazione, sia $x$ vicino a un punto $x^0 \in P_r$. Per il @thm:cif-derivative-formula, con una piccola circonferenza fissata $\Gamma$ centrata in $x^0_j$,
$$ v_{x_j}(x) = \frac{1}{2\pi i} \oint_\Gamma \frac{v(x_1, \dots, \zeta, \dots, x_n)}{(\zeta - x_j)^2} \, d\zeta , $$
con $\zeta$ al posto della coordinata $j$. La funzione integranda è continua in $(\zeta, x)$ e olomorfa in ogni $x_l$. Quindi l'integrale è continuo in $x$ ed è olomorfo in ogni $x_l$ per la @prop:cif-integral-holomorphic.
:::

::: lean lem:pcl-loss
:::

## Il teorema

Sia $R > 0$. Siano $A_1, \dots, A_n$ e $B$ matrici $N \times N$ con elementi olomorfi e limitati su $P_R$. Sia
$$ Lv = \sum_{j=1}^{n} A_j(x) v_{x_j} + B(x) v . $$ {#eq:pcl-operator}

::: theorem thm:pcl-kovalevskaya (Cauchy-Kovalevskaya, sistemi lineari) {lean="none: Mathlib has no Cauchy-Kovalevskaya theorem and no majorant method for power series in several variables"}
Sia $u_0 \colon P_R \to \mathbb{C}^N$ olomorfa e limitata, sia $0 < \delta < R$ e sia
$$ C = \sum_{j=1}^{n} \lVert A_j \rVert_R + \delta \lVert B \rVert_R , \qquad T = \frac{\delta}{eC} \quad (T = \infty \text{ se } C = 0) . $$

1. La serie
$$ u(t, x) = \sum_{k=0}^{\infty} \frac{t^k}{k!} L^k u_0(x) $$ {#eq:pcl-exponential-series}
converge per $|t| < T$, $x \in P_{R - \delta}$, e uniformemente per $|t| \le T'$ se $T' < T$. La somma è olomorfa in $(t, x)$, soddisfa $|u_i(t, x)| \le \frac{\lVert u_0 \rVert_R}{1 - |t|/T}$ e
$$ u_t = Lu , \qquad u(0, x) = u_0(x) . $$ {#eq:pcl-system}
2. Sia $w$ olomorfa per $|t| < T_1$, $x \in P_{r}$, con $r \le R - \delta$, e supponi che soddisfi l'@eq:pcl-system. Allora $w = u$ per $|t| < \min(T, T_1)$ e $x \in P_r$.
:::

Questo è il **teorema di Cauchy-Kovalevskaya**, per sistemi lineari. Per una matrice $L$ la serie è $e^{tL} u_0$ e converge sempre. Qui invece $L$ contiene derivate, e la @fig:pcl-radius mostra come la dimostrazione paga il loro costo.

::: figure fig:pcl-radius {fig=n9-pcl-radius width=0.85}
La perdita di raggio nella dimostrazione, per $k = 5$. Ogni applicazione di $L$ porta a un polidisco più piccolo. I $k$ passi hanno lunghezza $\delta/k$ e portano dal raggio $R$ al raggio $R - \delta$.
:::

::: proof
Il piano ha quattro passi. Il passo 1 stima una sola applicazione di $L$. Il passo 2 stima $L^k u_0$ ripartendo la perdita $\delta$ tra $k$ passi. Il passo 3 somma la serie e il passo 4 dimostra l'unicità.

Passo 1. Sia $v$ olomorfa e limitata su $P_r$ con $r \le R$, e sia $0 < \varepsilon < r$. Per il @lem:pcl-loss, $Lv$ è olomorfa su $P_r$, e
$$ \lVert Lv \rVert_{r - \varepsilon} \le \Big( \frac{1}{\varepsilon} \sum_j \lVert A_j \rVert_R + \lVert B \rVert_R \Big) \lVert v \rVert_r . $$

Passo 2. Fissa $k \ge 1$ e poni $\varepsilon = \delta/k$. Poiché $\varepsilon \lVert B \rVert_R \le \delta \lVert B \rVert_R$, il fattore del passo 1 è al più $C/\varepsilon = Ck/\delta$. Poni $r_i = R - i\delta/k$ per $i = 0, \dots, k$. Le funzioni $L^i u_0$ sono olomorfe su $P_R$. Il passo 1 con $v = L^i u_0$ e $r = r_i$ dà
$$ \lVert L^{i+1} u_0 \rVert_{r_{i+1}} \le \frac{Ck}{\delta} \lVert L^i u_0 \rVert_{r_i} , \qquad i = 0, \dots, k - 1 . $$
Qui $L^i u_0$ è limitata su $P_{r_i}$ per la disuguaglianza precedente. Dopo $k$ passi
$$ \lVert L^k u_0 \rVert_{R - \delta} \le \Big( \frac{Ck}{\delta} \Big)^k \lVert u_0 \rVert_R . $$ {#eq:pcl-power-bound}

Passo 3. Un termine della serie $e^k = \sum_m k^m/m!$ è $k^k/k!$, quindi $k^k \le e^k k!$. Con l'@eq:pcl-power-bound, per $x \in P_{R - \delta}$,
$$ \Big| \frac{t^k}{k!} (L^k u_0)_i(x) \Big| \le \frac{|t|^k}{k!} \cdot \frac{C^k e^k k!}{\delta^k} \lVert u_0 \rVert_R = \Big( \frac{|t|}{T} \Big)^k \lVert u_0 \rVert_R . $$ {#eq:pcl-term-bound}
Questo vale anche per $k = 0$. Per $|t| \le T' < T$ la serie è maggiorata da una serie geometrica convergente. Quindi converge uniformemente, la somma è continua e soddisfa la stima della parte 1. Per il @cor:cif-series la somma è olomorfa in $t$ e in ogni $x_j$, e si può derivare termine per termine. La derivata in $t$ è
$$ u_t = \sum_{k=1}^{\infty} \frac{t^{k-1}}{(k-1)!} L^k u_0 = \sum_{k=0}^{\infty} \frac{t^k}{k!} L (L^k u_0) = L u . $$
Nell'ultima uguaglianza abbiamo portato $L$ fuori dalla somma. Possiamo farlo, poiché $L$ contiene solo derivate prime nelle $x_j$ e prodotti con funzioni di $x$. Per $t = 0$ la somma vale $u_0$.

Passo 4. Sia $w$ come nella parte 2. Per il @lem:pcl-loss tutte le derivate di $w$ sono olomorfe, quindi sono continue e il loro ordine non conta. I coefficienti di $L$ non contengono $t$. Quindi $\partial_t (Lw) = L(\partial_t w)$ e per induzione $\partial_t^k w = L^k w$. Per $t = 0$ questo dà $\partial_t^k w(0, x) = L^k u_0(x)$. Quindi, per $x$ fissato, $w$ e $u$ come funzioni di $t$ hanno la stessa serie di Taylor in $0$, e coincidono per $|t| < \min(T, T_1)$ per il @thm:cif-analytic.
:::

Una traslazione dà il teorema vicino a un punto qualsiasi $x^0$. Se i coefficienti e $u_0$ sono reali per $x$ reale, allora lo sono anche tutte le $L^k u_0$, e $u$ è reale per $t$ reale. Quindi dati analitici reali vicino a un punto di $\mathbb{R}^n$ danno una soluzione analitica reale vicino a questo punto.

::: example ex:pcl-laplace-system (L'equazione di Laplace come sistema)
Sia $p = u_x$ e $q = u_y$ per una funzione armonica $u(x, y)$, e dai a $y$ il ruolo di $t$. Allora $p_y = q_x$ e $q_y = -p_x$. Quindi $w = (p, q)$ soddisfa $w_y = A w_x$ con $A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$. Qui $\lVert A \rVert = 1$ e $B = 0$, quindi $C = 1$ per ogni $\delta$. Se i dati sono olomorfi e limitati per $|x| < R$, la soluzione esiste per $|x| < R - \delta$ e $|y| < \delta/e$. Questo non contraddice la @prop:pcl-hadamard. La stima del teorema usa il disco $|x| < R$ in $\mathbb{C}$, e lì i dati di Hadamard sono grandi: $|\sin nx|$ è vicino a $\frac12 e^{nR}$ vicino a $x = iR$.
:::

## Equazioni più generali

::: remark rem:pcl-time-dependent (Coefficienti dipendenti da $t$ e un termine noto)
Siano i coefficienti funzioni olomorfe $A_j(t, x)$, $B(t, x)$. Aggiungi una variabile $s$ e risolvi
$$ W_t = -W_s + \sum_j A_j(s, x) W_{x_j} + B(s, x) W , \qquad W(0, s, x) = u_0(x) . $$
I suoi coefficienti non dipendono da $t$. Allora $u(t, x) = W(t, t, x)$ soddisfa $u_t = W_t + W_s = \sum_j A_j(t, x) u_{x_j} + B(t, x) u$ e $u(0, x) = u_0(x)$. Un termine noto $f(t, x)$ richiede un'incognita in più: scrivilo come $f \cdot u_{N+1}$, con l'equazione $\partial_t u_{N+1} = 0$ e il dato $u_{N+1} = 1$.
:::

::: corollary cor:pcl-second-order (Equazioni del secondo ordine) {lean="none: follows from the Cauchy-Kovalevskaya theorem, which Mathlib does not have"}
Siano $a_{ij}$, $b_i$, $e_i$, $d$, $g$ funzioni olomorfe limitate su $P_R$, e siano $u_0$, $u_1$ olomorfe su $P_R$ con $u_0$, $\nabla u_0$ e $u_1$ limitate. Allora per ogni $r < R$ esiste $T > 0$ tale che il problema
$$ u_{tt} = \sum_{i,j} a_{ij} u_{x_i x_j} + \sum_i e_i u_{t x_i} + \sum_i b_i u_{x_i} + d u_t + g u , \qquad u(0, x) = u_0 , \ u_t(0, x) = u_1 $$ {#eq:pcl-ck-second}
ha una e una sola soluzione olomorfa per $|t| < T$, $x \in P_r$.
:::

::: proof
Sia $q = u_t$ e $p_i = u_{x_i}$. Una soluzione dell'@eq:pcl-ck-second dà una soluzione del sistema
$$ u_t = q , \qquad (p_i)_t = q_{x_i} , \qquad q_t = \sum_{i,j} a_{ij} (p_i)_{x_j} + \sum_i e_i q_{x_i} + \sum_i b_i p_i + d q + g u $$ {#eq:pcl-first-order-system}
con i dati $u_0$, $\partial_{x_i} u_0$, $u_1$. Questo ha la forma dell'@eq:pcl-system con $N = n + 2$, quindi per il @thm:pcl-kovalevskaya con $\delta = R - r$ ha una e una sola soluzione olomorfa. Quindi l'@eq:pcl-ck-second ne ha al più una. Viceversa, sia $(u, p, q)$ una soluzione del sistema. Allora $(p_i - u_{x_i})_t = q_{x_i} - q_{x_i} = 0$, e $p_i = u_{x_i}$ per $t = 0$, quindi $p_i = u_{x_i}$ per ogni $t$. Sostituisci questo e $q = u_t$ nell'ultima equazione: ottieni l'@eq:pcl-ck-second.
:::

Un'equazione di ordine $2$ si può risolvere rispetto a $u_{tt}$ se e solo se il coefficiente di $u_{tt}$ non è $0$, cioè se la superficie $t = 0$ non è caratteristica. Lo stesso metodo funziona per l'ordine $m$. Una superficie analitica non caratteristica diventa un piano con un cambio di variabili analitico.

::: remark rem:pcl-nonlinear (Il teorema non lineare, enunciato)
Sia $F(t, x, u, p_1, \dots, p_n)$ analitica reale in un intorno di $(0, 0, u_0(0), \nabla u_0(0))$ e sia $u_0$ analitica reale in un intorno di $0$. Allora il sistema $u_t = F(t, x, u, u_{x_1}, \dots, u_{x_n})$ con $u(0, x) = u_0(x)$ ha una e una sola soluzione analitica reale in un intorno di $(0, 0)$. La dimostrazione confronta le serie di potenze con quelle di un problema più semplice con coefficienti più grandi. Si trova in [@evans2010, Sezione 4.6] e [@john1982, Capitolo 3], e l'@exr:pcl-majorants tratta il caso lineare.
:::

::: check chk:pcl-kovalevskaya
1. Per $u_t = 3u_x$ con $n = N = 1$ e $\delta = 1$, trova $C$ e $T$.
2. In quale punto la dimostrazione usa che $L$ contiene solo derivate di ordine $1$ in $x$?
3. Si può risolvere l'equazione del calore $u_t = u_{xx}$ in un intorno di $x = 0$ con dati analitici $u(0, t)$ e $u_x(0, t)$ sulla retta $x = 0$?
:::
