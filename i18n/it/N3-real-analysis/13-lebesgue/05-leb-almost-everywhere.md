---
title: Quasi ovunque e la distanza $L^1$
source: content/N3-real-analysis/13-lebesgue/05-leb-almost-everywhere.md
source_hash: "805e97d6"
translator: agent
reviewed_by: ""
---

Il criterio di Lebesgue dice che una funzione integrabile è continua tranne che su un insieme di misura nulla. Gli insiemi di misura nulla non cambiano gli integrali, quindi conviene avere un nome breve per le proprietà che non valgono solo su un insieme di questo tipo. Con questo nome possiamo anche dire che cosa non va con i limiti di funzioni a gradini.

## Proprietà che valgono quasi ovunque

::: definition def:leb-almost-everywhere (Quasi ovunque)
Una proprietà dei punti $x$ di $[a, b]$ vale **quasi ovunque**, scritto q.o., se l'insieme dei punti in cui non vale ha misura nulla.
:::

::: lean def:leb-almost-everywhere
:::

Per esempio, la funzione di Dirichlet e la funzione di Thomae sono entrambe uguali a $0$ quasi ovunque, perché i razionali hanno misura nulla. Due funzioni $f$ e $g$ sono uguali quasi ovunque se $\{x : f(x) \ne g(x)\}$ ha misura nulla. Con questo linguaggio, il @thm:leb-criterion dice che una funzione limitata su $[a, b]$ è integrabile secondo Riemann se e solo se è continua quasi ovunque.

::: pitfall pit:leb-ae-continuity
Dire che $f$ è continua quasi ovunque non è lo stesso che dire che $f$ è uguale quasi ovunque a una funzione continua. La funzione di Dirichlet è uguale quasi ovunque alla funzione $0$, ma non è continua in nessun punto. La funzione a gradini $\mathbf 1_{[1/2, 1]}$ su $[0, 1]$ è continua in ogni punto tranne che in $\frac12$, ma nessuna funzione continua le è uguale quasi ovunque.
:::

::: proposition prop:leb-ae-zero-integral (Variazioni su un insieme di misura nulla)
Sia $f$ integrabile secondo Riemann su $[a, b]$ e sia $f = 0$ quasi ovunque. Allora $\int_a^b f = 0$. Quindi due funzioni integrabili uguali quasi ovunque hanno lo stesso integrale.
:::

::: proof
Sia $P$ una partizione. Ogni pezzo di $P$ ha lunghezza positiva, quindi non ha misura nulla (@thm:leb-interval-not-null). Contiene quindi un punto in cui $f = 0$, e l'estremo inferiore e l'estremo superiore di $f$ sul pezzo soddisfano $m_i \le 0 \le M_i$. Allora $L(f, P) \le 0 \le U(f, P)$ per ogni $P$, e l'integrale, che sta tra tutte le somme inferiori e tutte le somme superiori, è $0$. Per la seconda affermazione applichiamo la prima a $f - g$.
:::

::: lean prop:leb-ae-zero-integral
:::

L'ipotesi che $f$ sia integrabile non si può eliminare: la funzione di Dirichlet è $0$ quasi ovunque, ma non ha integrale di Riemann. L'integrale di Riemann «vede» gli insiemi di misura nulla nell'integrabilità della funzione, anche se li ignora nel valore.

## Funzioni a gradini e la distanza $L^1$

Le funzioni da cui è costruito l'integrale di Lebesgue sono le funzioni a gradini di N1 (@exr:ri-step-functions).

::: definition def:leb-step-function (Funzione a gradini su un intervallo)
Una **funzione a gradini su un intervallo** $[a, b]$ è una funzione $\varphi \colon [a, b] \to \mathbb{R}$ per cui esiste una partizione $a = x_0 < \dots < x_m = b$ e numeri $c_1, \dots, c_m$ tali che $\varphi(x) = c_i$ per ogni $x$ nel pezzo aperto $(x_{i-1}, x_i)$. I valori $\varphi(x_i)$ sono arbitrari.
:::

::: lean def:leb-step-function
:::

Una funzione a gradini è integrabile, con $\int_a^b \varphi = \sum_i c_i (x_i - x_{i-1})$. Le somme, i prodotti, il massimo $\varphi \vee \psi$ e il minimo $\varphi \wedge \psi$ di due funzioni a gradini sono funzioni a gradini: si usa un raffinamento comune delle due partizioni. Due funzioni a gradini uguali quasi ovunque differiscono solo in un numero finito di punti, poiché un insieme di misura nulla non contiene intervalli aperti.

Per funzioni integrabili $f$ e $g$ su $[a, b]$, poniamo
$$ d_1(f, g) = \int_a^b |f - g| . $$ {#eq:leb-d1}
Questa è la distanza della @prop:cmpl-l1-incomplete, ora sull'insieme $\mathcal R[a, b]$ di tutte le funzioni integrabili secondo Riemann. È simmetrica e soddisfa la disuguaglianza triangolare, ma $d_1(f, g) = 0$ non comporta $f = g$. Per la @prop:leb-ae-zero-integral, $d_1(f, g) = 0$ quando $f = g$ quasi ovunque. Vale anche il viceversa (@exr:leb-zero-integral). Quindi $d_1$ è una metrica sulle classi di funzioni uguali quasi ovunque.

Lo spazio $C[0, 1]$ non è completo rispetto a $d_1$. I suoi limiti escono da $C[0, 1]$, ma il limite nella dimostrazione della @prop:cmpl-l1-incomplete è una funzione a gradini, che è comunque integrabile. L'insieme di Cantor grasso mostra che nemmeno lo spazio delle funzioni integrabili è completo.

::: proposition prop:leb-l1-not-complete (Lo spazio delle funzioni integrabili secondo Riemann non è completo)
Sia $\varphi_k = \mathbf 1_{S_k}$, dove gli $S_k$ sono gli stadi dell'insieme di Cantor grasso. Allora $(\varphi_k)$ è una successione di Cauchy rispetto a $d_1$ su $[0, 1]$, e non esiste alcuna funzione $g$ integrabile secondo Riemann tale che $d_1(\varphi_k, g) \to 0$.
:::

::: proof
Per $l > k$ si ha $\varphi_l \le \varphi_k$, quindi per l'@eq:leb-fat-length
$$ d_1(\varphi_k, \varphi_l) = \int_0^1 (\varphi_k - \varphi_l) = 2^{-k-1} - 2^{-l-1} < 2^{-k-1} . $$
Quindi la successione è di Cauchy.

Supponiamo che $g$ sia integrabile e che $d_1(\varphi_k, g) \to 0$. Sia $I$ uno degli intervalli aperti rimossi nella costruzione di $S$, e sia $[c, d] \subseteq I$. Per $k$ abbastanza grande la funzione $\varphi_k$ è $0$ su $I$, quindi $\int_c^d |g| \le d_1(\varphi_k, g) \to 0$. Allora $g = 0$ in ogni punto di $(c, d)$ dove $g$ è continua: se $g(x) \ne 0$ in un punto di questo tipo, allora $|g| > |g(x)|/2$ su un intorno di $x$, e $\int_c^d |g| > 0$. Quindi $g = 0$ in ogni punto di $[0, 1] \setminus S$ dove $g$ è continua.

Ora sia $x \in S$ un punto in cui $g$ è continua. Ogni intorno di $x$ incontra un intervallo rimosso, perché $S$ non contiene intervalli. Un intervallo rimosso non ha misura nulla, quindi contiene punti in cui $g$ è continua, e in quei punti $g = 0$. Quindi $g(x)$ è limite di zeri, e $g(x) = 0$.

Dunque $g = 0$ in ogni punto in cui $g$ è continua, cioè quasi ovunque per il @thm:leb-criterion. La funzione $|g|$ è integrabile e $0$ quasi ovunque, quindi $\int_0^1 |g| = 0$ per la @prop:leb-ae-zero-integral. Allora
$$ d_1(\varphi_k, g) \ge \int_0^1 \varphi_k - \int_0^1 |g| = \frac12 + 2^{-k-1} \ge \frac12 $$
per ogni $k$, il che contraddice $d_1(\varphi_k, g) \to 0$.
:::

La @fig:leb-l1-not-complete mostra la successione. Il limite naturale è $\mathbf 1_S$, e il suo integrale dovrebbe essere $\lim \int \varphi_k = \frac12$. Questa funzione non è integrabile secondo Riemann (@prop:leb-fat-cantor). L'integrale di Lebesgue della sezione successiva aggiunge questi limiti, come i numeri reali aggiungono i limiti delle successioni di Cauchy di razionali.

::: figure fig:leb-l1-not-complete {fig=n3-leb-l1-not-complete width=0.85}
(a) La funzione a gradini $\varphi_2 = \mathbf 1_{S_2}$ e, colorata, la regione tra $\varphi_2$ e $\varphi_3$. La sua area $d_1(\varphi_2, \varphi_3) = 2^{-3} - 2^{-4}$ è la lunghezza tolta allo stadio $3$. (b) Gli integrali $\int_0^1 \varphi_k = \frac12 + 2^{-k-1}$ per $k = 0, \dots, 8$. Decrescono verso $\frac12$, ma nessuna funzione integrabile secondo Riemann è il limite della successione rispetto alla distanza $d_1$.
:::

::: check chk:leb-almost-everywhere
1. La funzione $x \mapsto \sin(1/x)$, con valore $0$ in $0$, è uguale quasi ovunque a una funzione continua su $[0, 1]$?
2. Sia $\varphi$ una funzione a gradini con $\varphi \ge 0$ e $\int_a^b \varphi = 0$. Dimostra che $\varphi = 0$ tranne che in un numero finito di punti.
3. Calcola $d_1(\varphi_0, \varphi_k)$ per la successione della @prop:leb-l1-not-complete.
:::
