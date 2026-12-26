---
title: Esercizi
source: content/N5-complex-analysis/02-complex-power-series/exercises.md
source_hash: "bbaea82c"
translator: agent
reviewed_by: ""
---

::: exercise exr:cps-radii {level=1}
Trova il raggio di convergenza di ciascuna serie.

1. $\sum_{n \ge 1} \dfrac{(1 + i)^n}{n} z^n$.
2. $\sum_{n \ge 1} \dfrac{n!}{n^n} z^n$.
3. $\sum_{n \ge 0} 2^n z^{3n}$.
4. $\sum_{n \ge 0} \dfrac{z^n}{2^n + i^n}$.
:::

::: exercise exr:cps-values {level=1}
Scrivi ogni numero nella forma $x + iy$, esattamente e con tre decimali.

1. $e^{-1 + 3\pi i/4}$ e $e^{i\pi/2} e^{-i\pi/6}$.
2. $\sin(i)$, $\cos(\pi + i)$ e $\sin(\frac{\pi}{2} + i \ln 2)$.
3. $\operatorname{Log}(1 - i)$ e $\operatorname{Log}(-3 - 4i)$.
:::

::: exercise exr:cps-all-values {level=1}
1. Trova tutti i valori di $i^i$ e dimostra che sono tutti reali.
2. Trova tutti i valori di $(-1)^{1/3}$ e indica il valore principale.
3. Trova il valore principale di $(1 + i)^{1 + i}$ con tre decimali.
:::

::: exercise exr:cps-modulus-exp {level=2}
1. Dimostra che $|e^z| = e^{\operatorname{Re} z}$ e $\overline{e^z} = e^{\bar z}$.
2. Dimostra che $|e^{z}| \le e^{|z|}$, con uguaglianza esattamente quando $z \ge 0$ è reale.
3. Trova tutti gli $z$ con $|e^{iz}| > 1$, e tutti gli $z$ con $|e^{z^2}| = 1$.
:::

::: exercise exr:cps-cos-zeros {level=2}
1. Dimostra dalla forma esponenziale che $\cos z = 0$ esattamente quando $z = \frac{\pi}{2} + k\pi$, $k \in \mathbb{Z}$.
2. Dimostra che $|\cos(x + iy)|^2 = \cos^2 x + \sinh^2 y$.
3. Risolvi $\cos z = -2$.
:::

::: exercise exr:cps-log-series {level=2}
1. Dimostra che $\sum_{n \ge 1} (-1)^{n-1} z^n/n$ ha raggio $1$ e converge sulla circonferenza unitaria tranne che in $z = -1$.
2. Dimostra che $\operatorname{Log} \frac{1 + z}{1 - z} = 2 \sum_{k \ge 0} \frac{z^{2k+1}}{2k + 1}$ per $|z| < 1$.
3. Usa il punto 2 con $z = 1/3$ per calcolare $\ln 2$ con sei decimali. Di quanti termini hai bisogno?
:::

::: exercise exr:cps-pythagoras {level=2}
1. Usa la serie @eq:cps-sin-cos e il @thm:cauchy-product per dimostrare che il coefficiente di $z^{2m}$ in $\cos^2 z + \sin^2 z$ è $\frac{(-1)^m}{(2m)!} \sum_{j=0}^{2m} (-1)^j \binom{2m}{j}$ per $m \ge 1$.
2. Deduci che $\cos^2 z + \sin^2 z = 1$ per ogni $z \in \mathbb{C}$.
3. Dai una seconda dimostrazione a partire dall'@eq:cps-sin-cos-exp.
:::

::: exercise exr:cps-sqrt-continuity {level=2}
1. Dimostra che la radice quadrata principale è continua su $\mathbb{C} \setminus (-\infty, 0)$, incluso $0$.
2. Dimostra che non è continua in alcun punto di $(-\infty, 0)$.
3. Dimostra che la potenza principale $z \mapsto z^{1/2}$ non è olomorfa in $0$.
:::

::: exercise exr:cps-exp-compute {level=2 compute=true}
1. Con `examples/N5/series` o con un tuo programma, calcola $e^z$ per $z = 10i$, $100i$, $1000i$, $20 + 20i$ e $-30$ usando @alg:cps-exp. Riporta il numero di dimezzamenti, il numero di termini, la stima dell'errore e l'errore relativo effettivo.
2. Somma la serie diretta $\sum z^n/n!$ in virgola mobile per $z = 30i$, $100i$ e $-30$, e confronta.
3. Spiega perché la stima cresce come $|z|$.
:::

::: exercise exr:cps-lean {level=2 lean=true}
1. In Lean con Mathlib, enuncia e dimostra che $e^{z + 2\pi i n} = e^z$ per ogni intero $n$, a partire da `Complex.exp_periodic` e `Function.Periodic.int_mul`.
2. Trova l'enunciato di `Complex.exp_eq_one_iff` e confrontalo con il @thm:cps-exp-periodic.
3. Trova l'enunciato di `Complex.log_exp`. Quale ipotesi corrisponde alla striscia della @prop:cps-exp-strip?
:::

::: lean exr:cps-lean
:::

::: exercise exr:cps-holomorphic-recentering {level=3}
Una seconda dimostrazione del @thm:cps-holomorphic, a partire dal @thm:cps-recentering.

1. Sia $f(z) = \sum_k b_k (z - b)^k$ per $|z - b| < \rho$. Dimostra che $|f(z) - b_0 - b_1(z - b)| \le C |z - b|^2$ per $|z - b| \le \rho/2$, con una costante $C$.
2. Deduci che $f$ è derivabile in senso complesso in $b$ con $f'(b) = b_1$.
3. Usa l'@eq:cps-recentering per $k = 1$ per dimostrare che $f'(b) = \sum_n n a_n (b - c)^{n-1}$.
:::

::: exercise exr:cps-periods-subgroup {level=3}
Una seconda dimostrazione della seconda affermazione del @thm:cps-exp-periodic. Sia $P = \{ w \in \mathbb{C} : e^{z + w} = e^z \text{ per ogni } z \}$.

1. Dimostra che $P = \{ w : e^w = 1 \}$ e che $P$ è un sottogruppo di $(\mathbb{C}, +)$.
2. Dimostra che $|e^w - 1| \ge |w|/2$ per $|w| \le 1/2$ e deduci che $P \cap D(0, 1/2) = \{0\}$.
3. Dimostra che $P \subseteq i\mathbb{R}$ e che un sottogruppo di $i\mathbb{R}$ il cui unico punto in $D(0, 1/2)$ è $0$ ha la forma $i t \mathbb{Z}$ con $t \ge 0$. Trova $t$.
:::

::: exercise exr:cps-no-sqrt {level=3}
1. Supponi che $g$ sia continua sulla circonferenza unitaria $|z| = 1$ con $g(z)^2 = z$. Dimostra che $h(t) = g(e^{it}) e^{-it/2}$ è continua su $[0, 2\pi]$ a valori in $\{1, -1\}$.
2. Deduci che $h$ è costante e ricava una contraddizione da $h(0)$ e $h(2\pi)$.
3. Dimostra che un ramo $L$ del logaritmo su un insieme aperto fornisce la radice quadrata $e^{L/2}$. Quindi il punto 2 dà una seconda dimostrazione della @prop:cps-no-global-log.
:::

::: exercise exr:cps-recentering-radius {level=3}
1. Trova la serie di $f(z) = 1/(1 - z)$ attorno a un punto $b$ con $|b| < 1$ e dimostra che il suo raggio è $|1 - b|$. Per quali valori di $b$ coincide con il raggio $1 - |b|$ che promette il @thm:cps-recentering?
2. Sia $f(z) = \sum_{n \ge 0} z^{2^n}$ e sia $\eta = e^{2\pi i j/2^m}$. Dimostra che $f(t\eta) \to \infty$ per $t \to 1$ da sinistra e che la serie di $f$ attorno a $b = r\eta$, $0 \le r < 1$, ha raggio $1 - r$.
3. Trova il raggio della serie di $\operatorname{Log}$ attorno a $c$ per $c \in \mathbb{C}^-$ e dimostra che la serie differisce da $\operatorname{Log}$ al di sotto del taglio quando $\operatorname{Re} c < 0$.
:::

::: exercise exr:cps-fejer {level=4 source=landau1929}
Costruiamo una serie di potenze con raggio $1$ che converge sulla circonferenza unitaria, ma non uniformemente. Poniamo $L_n(w) = \sum_{k=1}^{n} w^k / k$ e $V_n(w) = (1 - w^n) L_n(w)$, un polinomio di grado $2n$.

1. Dimostra che $\left| \sum_{k=1}^{p} w^k/k \right| \le 2/|1 - w|$ per $|w| = 1$, $w \ne 1$, e per ogni $p$. Usa l'@ex:cps-boundary.
2. Scrivi $V_n(w) = \sum_{m=1}^{2n} v_m w^m$. Dimostra che per $|w| = 1$, $w \ne 1$, ogni somma parziale $\sum_{m \le p} v_m w^m$ ha modulo al più $\min(2 H_n, 4/|1 - w|)$, con $H_n = \sum_{k \le n} 1/k$.
3. Poniamo $\varepsilon_j = 1/j^2$, $n_j = \lceil e^{j^2} \rceil$ e $\alpha_j = j^{-1/2}$. Sia $m_1 = 0$, $m_{j+1} = m_j + 2n_j$, e sia $\sum c_m z^m$ la somma degli $\varepsilon_j z^{m_j} V_{n_j}(z e^{-i \alpha_j})$, con intervalli di gradi disgiunti. Dimostra che la serie ha raggio $1$ e converge in ogni punto della circonferenza.
4. Dimostra che la convergenza non è uniforme sulla circonferenza, valutando una somma parziale in $z = e^{i \alpha_j}$.
:::

::: exercise exr:cps-exp-unique {level=4 source=steinshakarchi2003}
1. Sia $f$ olomorfa su $\mathbb{C}$ con $f' = f$ e $f(0) = 1$. Dimostra che $f(z) = e^z$ derivando $f(z) e^{-z}$.
2. Dimostra che $p_n(z) = \sum_{k=0}^{n} z^k / k!$ soddisfa $|e^z - p_n(z)| \le \frac{|z|^{n+1}}{(n+1)!} e^{|z|}$.
3. Dimostra che $p_n$ è l'unico polinomio $p$ di grado al più $n$ tale che $|e^z - p(z)| \le C |z|^{n+1}$ per $|z|$ piccolo.
4. Sia $g$ olomorfa su $\mathbb{C}$ con $g(z + w) = g(z) g(w)$ e $g'(0) = a$, e $g$ non identicamente nulla. Dimostra che $g(z) = e^{az}$.
:::
