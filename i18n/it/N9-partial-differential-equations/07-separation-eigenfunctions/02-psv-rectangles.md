---
title: Rettangoli
source: content/N9-partial-differential-equations/07-separation-eigenfunctions/02-psv-rectangles.md
source_hash: "5b360aa2"
translator: agent
reviewed_by: ""
---

## Prodotti di seni

Sia $Q = (0, a_1) \times \dots \times (0, a_n)$ un parallelepipedo in $\mathbb{R}^n$. Un prodotto $X_1(x_1) \cdots X_n(x_n)$ risolve $-\Delta u = \lambda u$ se $-X_i'' = \lambda_i X_i$ e $\lambda = \lambda_1 + \dots + \lambda_n$. Con il valore $0$ sui lati ottieni, per $m = (m_1, \dots, m_n)$ con interi $m_i \ge 1$,
$$ s_m(x) = \prod_{i=1}^n \sin \frac{m_i \pi x_i}{a_i} , \qquad \lambda_m = \pi^2 \sum_{i=1}^n \frac{m_i^2}{a_i^2} . $$ {#eq:psv-box}
Ce ne sono abbastanza? La @sec:psv-weyl ha bisogno anche dei coseni, quindi dimostriamo qualcosa di più. Per ogni variabile scegli uno di due elenchi: tutti i $\sin \frac{m_i \pi x_i}{a_i}$ con $m_i \ge 1$, oppure tutti i $\cos \frac{m_i \pi x_i}{a_i}$ con $m_i \ge 0$.

::: proposition prop:psv-rectangle (Prodotti su un parallelepipedo) {lean="none: Mathlib has no completeness of products of sine functions in L2 of a box"}
Scegli uno dei due elenchi per ogni variabile $x_i$. I prodotti con una funzione da ogni elenco sono ortogonali in $L^2(Q)$ e nessuno di loro è $0$. Se $f \in L^2(Q)$ è ortogonale a tutti loro, allora $f = 0$ quasi ovunque. Dopo la divisione per le loro norme, formano quindi un sistema ortonormale completo di $L^2(Q)$. Ogni prodotto soddisfa $-\Delta u = \lambda_m u$ con i $\lambda_m$ dell'@eq:psv-box.
:::

::: proof
L'integrale di un prodotto di due di queste funzioni è un prodotto di $n$ integrali sugli intervalli $(0, a_i)$. Su un intervallo seni diversi sono ortogonali, e lo sono anche coseni diversi.

*Una variabile.* Sia $f \in L^2(0, a)$ ortogonale a tutti i seni. Il suo prolungamento dispari a $(-a, a)$ è ortogonale a tutti i coseni perché è dispari, e a tutti i seni per ipotesi. Quindi tutti i suoi coefficienti di Fourier sono $0$, e $f = 0$ quasi ovunque per il @thm:hilb-trig-complete, adattato da $[-\pi, \pi]$ a $[-a, a]$. Per i coseni usa il prolungamento pari.

*Da $n - 1$ a $n$ variabili.* Scrivi $x = (x', x_n)$. Sia $f$ ortogonale a tutti i prodotti $p(x') q(x_n)$. Per ogni $p$ sia $F_p(x_n) = \int f(x', x_n) p(x') \, dx'$. Per il teorema di Fubini e la disuguaglianza di Cauchy-Schwarz, $F_p$ è definito per quasi ogni $x_n$ e appartiene a $L^2(0, a_n)$. È ortogonale a tutte le $q$, quindi $F_p = 0$ quasi ovunque per il caso di una variabile. Le funzioni $p$ sono un'infinità numerabile. Quindi per quasi ogni $x_n$ tutti i numeri $F_p(x_n)$ sono $0$ e $f(\cdot, x_n)$ è a quadrato integrabile. Per il caso di $n - 1$ variabili, $f(\cdot, x_n) = 0$ quasi ovunque. Quindi $f = 0$ quasi ovunque su $Q$.
:::

Con seni in tutte le variabili, ogni prodotto si annulla su $\partial Q$. Con coseni in tutte le variabili, la derivata nella direzione normale è $0$ su ogni lato.

::: example ex:psv-square (La membrana quadrata)
Sia $Q = (0, \pi)^2$. Gli autovalori sono $m^2 + k^2$, in ordine $2, 5, 5, 8, 10, 10, 13, 13, \dots$. Il valore $5$ è doppio: $\sin x \sin 2y$ e $\sin 2x \sin y$ sono autofunzioni, e lo è ogni loro combinazione. Poiché $\sin 2x = 2 \sin x \cos x$,
$$ \cos\alpha \, \sin x \sin 2y + \sin\alpha \, \sin 2x \sin y = 2 \sin x \sin y \, ( \cos\alpha \cos y + \sin\alpha \cos x ) . $$ {#eq:psv-five}
I primi due fattori sono positivi all'interno. Quindi la membrana resta ferma dove $\cos\alpha \cos y = -\sin\alpha \cos x$. Questa è la retta $y = \frac\pi2$ per $\alpha = 0$, la diagonale $x + y = \pi$ per $\alpha = \frac\pi4$, la diagonale $y = x$ per $\alpha = \frac{3\pi}{4}$, e una curva per gli altri angoli.
:::

::: definition def:psv-nodal (Insieme nodale)
L'**insieme nodale** di una funzione continua $u$ su un aperto $U$ è l'insieme dei punti $x \in U$ con $u(x) = 0$.
:::

::: lean def:psv-nodal
:::

La @fig:psv-square-modes mostra quattro membri della famiglia. Tutti producono lo stesso suono, quindi il suono non determina l'insieme nodale. La sabbia su una piastra che vibra si raccoglie lungo linee di questo tipo.

::: figure fig:psv-square-modes {fig=n9-psv-square-modes width=0.95}
Insiemi nodali sul quadrato $(0, \pi)^2$ per l'autovalore $5$: la funzione dell'@eq:psv-five con $\alpha = 0$, $\frac\pi8$, $\frac\pi4$ e $\frac{3\pi}{4}$. È positiva nella parte scura e negativa nella parte chiara.
:::

## Una piastra con un lato caldo

Sia $Q = (0, a) \times (0, b)$. Cerchiamo $u$ con $\Delta u = 0$ su $Q$, con i valori assegnati $g(x)$ sul lato $y = b$ e $0$ sugli altri tre lati. Sia $g$ di classe $C^1$ su $[0, a]$ con $g(0) = g(a) = 0$, e siano $b_k$ i suoi coefficienti dei seni. I prodotti della @sec:psv-rod che si annullano per $x = 0$, $x = a$ e $y = 0$ danno
$$ u(x, y) = \sum_{k=1}^\infty b_k \, \frac{\sinh(k\pi y/a)}{\sinh(k\pi b/a)} \, \sin \frac{k\pi x}{a} . $$ {#eq:psv-plate}
Il quoziente sta tra $0$ e $1$ per $0 \le y \le b$. La derivata $g'$ ha come coefficienti dei coseni $\frac{k\pi}{a} b_k$, e la somma dei loro quadrati è finita. Per la disuguaglianza di Cauchy-Schwarz con $\sum k^{-2}$, $\sum |b_k|$ è finita. Quindi la serie converge uniformemente su $\overline Q$, dove la somma è continua, e assume i valori giusti su tutti e quattro i lati. Per $y \le b - \delta$ il quoziente è al più $2 e^{-k\pi\delta/a}$ per ogni $k$ abbastanza grande. Quindi si può derivare termine per termine, e $u$ è armonica. Per dati su tutti e quattro i lati che si annullano agli angoli, somma quattro soluzioni analoghe.

La costante $g = 1$ non si annulla agli angoli. I suoi coefficienti sono $\frac{4}{k\pi}$ per $k$ dispari e la serie converge comunque per $y < b$. Al centro di un quadrato dà
$$ \sum_{k \ \text{dispari}} \frac{4}{k\pi} \, (-1)^{(k-1)/2} \, \frac{1}{2 \cosh(k\pi/2)} = 0.253716 - 0.003812 + 0.000099 - \cdots = 0.2500 . $$
Il Capitolo 3 ha trovato il valore esatto $\frac14$ ruotando il quadrato (@ex:plp-hot-side).

::: check chk:psv-rectangles
1. Qual è il più piccolo autovalore del quadrato $(0, \pi)^2$ con tre autofunzioni linearmente indipendenti?
2. Trova $\lambda_1$, $\lambda_2$ e $\lambda_3$ per il rettangolo $(0, 2) \times (0, 1)$ con il valore $0$ sui lati.
3. In quale punto della dimostrazione della @prop:psv-rectangle si usa che i prodotti $p$ formano un insieme numerabile?
:::
