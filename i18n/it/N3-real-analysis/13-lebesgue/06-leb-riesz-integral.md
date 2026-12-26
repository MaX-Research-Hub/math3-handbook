---
title: L'integrale di Lebesgue con il metodo di Riesz
source: content/N3-real-analysis/13-lebesgue/06-leb-riesz-integral.md
source_hash: "8a1f9c56"
translator: agent
reviewed_by: ""
---

L'integrale di Riemann nasce dalle funzioni a gradini superiori e inferiori che stringono una funzione. L'integrale di questa sezione usa solo un lato: successioni crescenti di funzioni a gradini, con limiti presi quasi ovunque. È il metodo di Frigyes Riesz. Richiede due lemmi sulle funzioni a gradini, ed entrambi si basano sulla compattezza di $[a, b]$. In questa sezione tutte le funzioni sono definite su un intervallo fisso $[a, b]$, e $\varphi_n \uparrow f$ q.o. significa che $\varphi_1 \le \varphi_2 \le \dots$ in ogni punto e che $\varphi_n(x) \to f(x)$ per quasi ogni $x$.

## Due lemmi sulle funzioni a gradini

::: theorem thm:leb-monotone-lemmas (Successioni monotone di funzioni a gradini)
Sia $(\varphi_n)$ una successione di funzioni a gradini su $[a, b]$.

1. Se $\varphi_1 \ge \varphi_2 \ge \dots \ge 0$ e $\varphi_n \to 0$ quasi ovunque, allora $\int_a^b \varphi_n \to 0$.
2. Se $\varphi_1 \le \varphi_2 \le \dots$ e gli integrali $\int_a^b \varphi_n$ sono limitati superiormente, allora $(\varphi_n(x))$ converge a un numero reale per quasi ogni $x$.
:::

::: proof
Per il punto 1, sia $B = \sup \varphi_1$, così che $0 \le \varphi_n \le B$ per ogni $n$. Sia $E$ l'insieme dei punti in cui $\varphi_n(x) \not\to 0$, insieme ai punti delle partizioni di tutte le $\varphi_n$. È l'unione di un insieme di misura nulla e di un insieme numerabile, quindi ha misura nulla. Sia $\varepsilon > 0$ e copriamo $E$ con intervalli aperti $I_1, I_2, \dots$ di lunghezza totale minore di $\varepsilon$.

Sia $x \in [a, b] \setminus E$. Esiste un $n_x$ tale che $\varphi_{n_x}(x) < \varepsilon$. Il punto $x$ sta all'interno di un pezzo aperto della partizione di $\varphi_{n_x}$, quindi $\varphi_{n_x} < \varepsilon$ su un intervallo aperto $J_x$ attorno a $x$. La successione decresce, quindi $\varphi_n < \varepsilon$ su $J_x$ per ogni $n \ge n_x$. Gli intervalli $I_j$ e $J_x$ formano un ricoprimento aperto di $[a, b]$. Per il @thm:cpt-heine-borel, un numero finito di essi ricopre $[a, b]$, diciamo $I_1, \dots, I_p$ e $J_{x_1}, \dots, J_{x_q}$. Sia $N$ il massimo tra $n_{x_1}, \dots, n_{x_q}$, e sia $G = I_1 \cup \dots \cup I_p$. Per $n \ge N$ si ha $\varphi_n < \varepsilon$ fuori da $G$ e $\varphi_n \le B$ su $G$. Quindi $\varphi_n \le \varepsilon + B \mathbf 1_G$, e
$$ \int_a^b \varphi_n \le \varepsilon (b - a) + B \varepsilon . $$
Ciò vale per ogni $n \ge N$, quindi $\int_a^b \varphi_n \to 0$.

Per il punto 2, sostituiamo $\varphi_n$ con $\varphi_n - \varphi_1$. Allora $\varphi_n \ge 0$, e $\int_a^b \varphi_n \le M$ per un certo $M > 0$ e per ogni $n$. La successione $(\varphi_n(x))$ è crescente, quindi converge oppure tende a $\infty$. Sia $E$ l'insieme dei punti in cui tende a $\infty$, e sia $\varepsilon > 0$. Sia $E_n$ l'insieme dove $\varphi_n > M / \varepsilon$. È unione di un numero finito di intervalli, alcuni dei quali punti singoli, e la sua lunghezza totale $|E_n|$ soddisfa
$$ \frac{M}{\varepsilon} |E_n| \le \int_a^b \varphi_n \le M , $$ {#eq:leb-chebyshev}
quindi $|E_n| \le \varepsilon$. Gli insiemi $E_n$ crescono con $n$, e $E$ è contenuto nella loro unione. L'unione è l'unione di $E_1$ e delle differenze $E_{n+1} \setminus E_n$. Ciascuna di queste è a sua volta unione di un numero finito di intervalli, e la somma delle lunghezze di tutti questi intervalli è $\lim |E_n| \le \varepsilon$. Allunghiamo di $\varepsilon / 2^j$ il $j$-esimo di questi intervalli, in modo da ottenere un intervallo aperto che lo contiene. Questi intervalli aperti ricoprono $E$, con lunghezza totale al più $2 \varepsilon$. Quindi $E$ ha misura nulla.
:::

La disuguaglianza dell'@eq:leb-chebyshev è la disuguaglianza di Chebyshev per le funzioni a gradini: una funzione non negativa con integrale piccolo è grande solo su un insieme di lunghezza piccola.

## Funzioni superiori

::: definition def:leb-upper-function (Funzione superiore)
Una funzione $f \colon [a, b] \to \mathbb{R}$ è una **funzione superiore** se esistono funzioni a gradini $\varphi_n$ con $\varphi_n \uparrow f$ quasi ovunque e con integrali limitati $\int_a^b \varphi_n$. Il suo integrale è
$$ \int_a^b f = \lim_{n \to \infty} \int_a^b \varphi_n . $$ {#eq:leb-upper-integral}
:::

Gli integrali $\int_a^b \varphi_n$ crescono e sono limitati, quindi il limite esiste. Per il punto 2 del @thm:leb-monotone-lemmas, una successione crescente di funzioni a gradini con integrali limitati ha sempre un limite quasi ovunque, quindi le funzioni superiori sono molte. Ogni funzione a gradini è una funzione superiore, con la successione costante. Ogni funzione uguale a $0$ quasi ovunque è una funzione superiore con integrale $0$, con $\varphi_n = 0$.

::: theorem thm:leb-well-defined (L'integrale di una funzione superiore è ben definito)
Siano $\varphi_n \uparrow f$ e $\psi_n \uparrow g$ quasi ovunque, con funzioni a gradini $\varphi_n$ e $\psi_n$ dagli integrali limitati. Se $f \le g$ quasi ovunque, allora $\lim \int_a^b \varphi_n \le \lim \int_a^b \psi_n$. In particolare, l'integrale dell'@eq:leb-upper-integral non dipende dalla scelta della successione $(\varphi_n)$.
:::

::: proof
Fissiamo $k$. Per ogni $n$ sia $\chi_n = \max(\varphi_k - \psi_n, 0)$. Questa è una funzione a gradini, $\chi_n \ge 0$, e $\chi_n$ decresce al crescere di $n$. Quasi ovunque si ha $\varphi_k \le f \le g$ e $\psi_n \to g$, quindi $\chi_n \to \max(\varphi_k - g, 0) = 0$ quasi ovunque. Per il punto 1 del @thm:leb-monotone-lemmas, $\int_a^b \chi_n \to 0$. Poiché $\varphi_k \le \psi_n + \chi_n$,
$$ \int_a^b \varphi_k \le \int_a^b \psi_n + \int_a^b \chi_n \le \lim_{m \to \infty} \int_a^b \psi_m + \int_a^b \chi_n , $$
e per $n \to \infty$ si ottiene $\int_a^b \varphi_k \le \lim_m \int_a^b \psi_m$. Ora facciamo tendere $k$ a $\infty$. Se $f$ e $g$ sono la stessa funzione superiore, la disuguaglianza vale in entrambi i versi, quindi i due limiti sono uguali.
:::

Se $f$ e $g$ sono funzioni superiori, lo sono anche $f + g$, $c f$ per una costante $c \ge 0$, $\max(f, g)$ e $\min(f, g)$: si applica la stessa operazione alle funzioni a gradini. L'integrale è additivo, e $f \le g$ quasi ovunque dà $\int_a^b f \le \int_a^b g$. Ma $-f$ non è sempre una funzione superiore (@exr:leb-upper-not-symmetric). Le funzioni superiori sono chiuse per somma ma non per differenza, e per questo prendiamo le differenze.

## Funzioni integrabili secondo Lebesgue

::: definition def:leb-integrable (Funzione integrabile secondo Lebesgue)
Una funzione $f \colon [a, b] \to \mathbb{R}$ è **integrabile secondo Lebesgue** se esistono funzioni superiori $u$ e $v$ con $f = u - v$ quasi ovunque.
:::

::: definition def:leb-integral (Integrale di Lebesgue)
L'**integrale di Lebesgue** di una funzione integrabile secondo Lebesgue $f = u - v$ è $\int_a^b f = \int_a^b u - \int_a^b v$.
:::

Il valore non dipende da $u$ e $v$. Se $u - v = u' - v'$ quasi ovunque, allora $u + v' = u' + v$ quasi ovunque, e queste sono funzioni superiori con integrali uguali per il @thm:leb-well-defined. L'additività dell'integrale delle funzioni superiori dà allora $\int u - \int v = \int u' - \int v'$. Allo stesso modo, le funzioni integrabili secondo Lebesgue formano uno spazio vettoriale, l'integrale è lineare, e $f \ge 0$ quasi ovunque dà $\int_a^b f \ge 0$. Con $f = u - v$, la funzione $|f|$ è uguale quasi ovunque a $\max(u, v) - \min(u, v)$, quindi anche $|f|$ è integrabile secondo Lebesgue. Due funzioni uguali quasi ovunque hanno lo stesso integrale di Lebesgue.

::: theorem thm:leb-riemann-agree (I due integrali coincidono)
Ogni funzione integrabile secondo Riemann $f$ su $[a, b]$ è una funzione superiore, e quindi è integrabile secondo Lebesgue. Il suo integrale di Lebesgue coincide con il suo integrale di Riemann.
:::

::: proof
Sia $P_n$ la partizione di $[a, b]$ in $2^n$ pezzi uguali. Ogni $P_{n+1}$ è un raffinamento di $P_n$. Sia $s_n(x)$ l'estremo inferiore di $f$ sul pezzo di $P_n$ il cui interno contiene $x$, e sia $s_n(x) = f(x)$ nei punti di $P_n$. Allora $s_n$ è una funzione a gradini con $s_n \le f$ e $\int_a^b s_n = L(f, P_n)$. Un pezzo di $P_{n+1}$ sta dentro un pezzo di $P_n$, e l'estremo inferiore su un insieme più piccolo è maggiore. Quindi $s_n \le s_{n+1}$, anche nei punti delle partizioni.

Sia $x$ un punto in cui $f$ è continua e che non è punto di nessuna $P_n$. Sia $\varepsilon > 0$ e scegliamo $\delta > 0$ con $f(y) > f(x) - \varepsilon$ per $|y - x| < \delta$. Quando $(b - a)/2^n < \delta$, il pezzo di $P_n$ che contiene $x$ sta dentro $(x - \delta, x + \delta)$, quindi $f(x) - \varepsilon \le s_n(x) \le f(x)$. Quindi $s_n(x) \to f(x)$. Per il @thm:leb-criterion, i punti in cui questo può non valere formano l'unione di un insieme di misura nulla e di un insieme numerabile. Quindi $s_n \uparrow f$ quasi ovunque.

Gli integrali $L(f, P_n)$ sono limitati da $U(f, P_0)$, quindi $f$ è una funzione superiore. La maglia di $P_n$ tende a $0$, quindi $U(f, P_n) - L(f, P_n) \to 0$ per il @thm:riemann-sums-converge, e il @cor:ri-sequence-of-partitions dà $L(f, P_n) \to \int_a^b f$. Questo limite è l'integrale di Lebesgue di $f$ per l'@eq:leb-upper-integral.
:::

Quindi la notazione $\int_a^b f$ non è ambigua: quando entrambi gli integrali esistono, sono uguali. Il nuovo integrale si applica a più funzioni.

::: example ex:leb-unbounded (Una funzione non limitata)
Sia $f(x) = x^{-1/2}$ per $0 < x \le 1$ e $f(0) = 0$. Non è limitata, quindi non ha integrale di Riemann su $[0, 1]$. Sia $s_n$ la funzione a gradini uguale all'estremo inferiore $(k/2^n)^{-1/2}$ di $f$ sul pezzo $((k-1)/2^n, k/2^n)$ per $k = 1, \dots, 2^n$, e uguale a $f(x)$ nei punti $x = k/2^n$ e in $x = 0$. Come nella dimostrazione del @thm:leb-riemann-agree, $s_n \le s_{n+1}$. Inoltre $s_n(x) \to f(x)$ per ogni $x > 0$, perché $f$ è continua su $(0, 1]$. Gli integrali sono
$$ \int_0^1 s_n = 2^{-n/2} \sum_{k=1}^{2^n} k^{-1/2} . $$
Per $n = 1, \dots, 6$ valgono $1.2071$, $1.3922$, $1.5455$, $1.6660$, $1.7574$ e $1.8253$. Da $k^{-1/2} \le \int_{k-1}^{k} t^{-1/2} \, dt$ e $k^{-1/2} \ge \int_{k}^{k+1} t^{-1/2} \, dt$ si ottiene
$$ 2 \big( \sqrt{1 + 2^{-n}} - 2^{-n/2} \big) \le \int_0^1 s_n \le 2 . $$
Quindi $f$ è una funzione superiore, e il suo integrale di Lebesgue è $2$. Questo è anche il valore dell'integrale di Riemann improprio di N1.
:::

La @fig:leb-upper-functions mostra le prime funzioni a gradini di questo esempio. L'insieme di Cantor grasso dà un secondo esempio. Sia $G = [0, 1] \setminus S$ l'unione degli intervalli aperti rimossi, e sia $G_k$ l'unione di quelli rimossi nei primi $k$ stadi. Le funzioni a gradini $\mathbf 1_{G_k}$ crescono verso $\mathbf 1_G$ in ogni punto, con integrali $\frac12 - 2^{-k-1}$. Quindi $\mathbf 1_G$ è una funzione superiore con integrale $\frac12$. Allora $\mathbf 1_S = 1 - \mathbf 1_G$ è integrabile secondo Lebesgue, con integrale $\frac12$. Questo è il valore richiesto dalla @prop:leb-l1-not-complete, ed è il limite degli integrali delle $\mathbf 1_{S_k}$. La funzione di Dirichlet è $0$ quasi ovunque, quindi il suo integrale di Lebesgue è $0$.

::: figure fig:leb-upper-functions {fig=n3-leb-upper-functions width=0.85}
La funzione $x^{-1/2}$ su $(0, 1]$ e le funzioni a gradini $s_2$ e $s_3$ sotto di essa, con $4$ e $8$ pezzi. Crescono verso la funzione, e i loro integrali $1.3922$ e $1.5455$ crescono verso $2$. Vicino a $0$ i gradini crescono senza limite, ma l'area sotto di essi resta inferiore a $2$.
:::

::: check chk:leb-riesz-integral
1. Dimostra che la funzione indicatrice dei razionali in $[0, 1]$ è una funzione superiore. Quanto vale il suo integrale?
2. Sia $f$ una funzione superiore e $\varphi$ una funzione a gradini. Anche $f - \varphi$ è una funzione superiore?
3. Nell'@ex:leb-unbounded, la funzione a gradini $s_n$ assume il valore $f(x)$ nei punti $x = k/2^n$. Che cosa succede alla disuguaglianza $s_n \le s_{n+1}$ se in questi punti vale $0$?
:::
