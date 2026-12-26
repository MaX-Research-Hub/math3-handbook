---
title: I funzionali lineari positivi
source: content/N6-measure/12-riesz-representation/03-rmk-functionals.md
source_hash: "ebc530e8"
translator: agent
reviewed_by: ""
---

L'applicazione $f \mapsto f(0)$ su $C_c(\mathbb{R})$ è lineare e assume valori non negativi sulle funzioni non negative.

::: definition def:rmk-positive-functional (Funzionale lineare positivo)
Un **funzionale lineare positivo** su $C_c(X)$ è un'applicazione lineare $\Lambda : C_c(X) \to \mathbb{R}$ con $\Lambda f \ge 0$ per ogni $f \ge 0$.
:::

Un funzionale positivo è monotono: se $f \le g$, allora $\Lambda g - \Lambda f = \Lambda(g - f) \ge 0$. Poiché $-|f| \le f \le |f|$, si ha $|\Lambda f| \le \Lambda |f|$.

::: example ex:rmk-functionals (Funzionali positivi)
1. La valutazione $\Lambda f = f(x)$ in un punto $x \in X$.
2. L'integrale $\Lambda f = \int_{\mathbb{R}^n} f \, dm_n$.
3. La somma $\Lambda f = \sum_{k \in \mathbb{Z}} f(k)$ su $C_c(\mathbb{R})$. Solo un numero finito di termini è diverso da $0$, poiché il supporto di $f$ è limitato.
4. L'integrale $\Lambda f = \int f \, d\mu$ per una misura di Borel $\mu$ finita sugli insiemi compatti. Una funzione $f \in C_c(X)$ è misurabile secondo Borel e $|f| \le M \mathbf{1}_{\operatorname{supp} f}$ con $M = \max |f|$, quindi $f$ è integrabile.
:::

Il quarto esempio comprende gli altri: i primi tre sono gli integrali rispetto a $\delta_x$, $m_n$ e alla misura di conteggio su $\mathbb{Z}$. Il teorema della sezione successiva afferma che ogni funzionale positivo è un integrale di questo tipo.

Un funzionale positivo è limitato sulle funzioni con supporto in un compatto fissato $K$. Sia $\lVert f \rVert_X$ la [[uniform-norm|norma uniforme]] di $f$, cioè l'estremo superiore di $|f|$ su $X$. Per il @thm:rmk-urysohn-lch, con $U = X$, esiste una $\varphi$ tale che $K \prec \varphi$. Se $\operatorname{supp} f \subseteq K$, allora $-\lVert f \rVert_X \varphi \le f \le \lVert f \rVert_X \varphi$, quindi
$$ |\Lambda f| \le \Lambda \varphi \, \lVert f \rVert_X . $$ {#eq:rmk-bound}
Quindi, se $f_k \to f$ uniformemente e tutti i supporti sono contenuti in $K$, allora $\Lambda f_k \to \Lambda f$.

Per $X = [a, b]$ conosciamo la risposta da N3. In quel caso $C_c([a, b])$ coincide con tutto $C[a, b]$, e la @prop:bv-riesz-positive esprime un funzionale positivo come $\Lambda f = \int_a^b f \, d\alpha$ con una funzione crescente $\alpha$. Il valore $\alpha(t)$ è il limite di $\Lambda h_{t, n}$, per funzioni a rampa $h_{t, n}$ che valgono $1$ su $[a, t]$ e $0$ dopo $t + 1/n$. Queste funzioni a rampa decrescono all'indicatrice di $[a, t]$. Quindi se $\Lambda f = \int f \, d\mu$ per una misura finita $\mu$, allora $\alpha(t) = \mu([a, t])$ per $a < t < b$, per il teorema della convergenza dominata (@thm:mct-dominated). La @fig:rmk-stieltjes mostra questo per un funzionale con una massa puntuale.

::: figure fig:rmk-stieltjes {fig=n6-rmk-stieltjes width=0.95}
Il funzionale $\Lambda f = \int_0^1 2x f(x) \, dx + \frac12 f(\frac12)$ su $C[0, 1]$. Le curve sono $t \mapsto \Lambda h_{t, n}$ per $n = 4$ e $n = 16$, e la curva spessa è $\alpha(t) = \mu([0, t])$, che vale $t^2$ per $t < \frac12$ e $t^2 + \frac12$ per $\frac12 \le t < 1$, con $\alpha(1) = \Lambda 1 = \frac32$. Il salto di $\alpha$ in $\frac12$ è la massa puntuale.
:::

Uno spazio generale $X$ non ha un ordine, quindi non esiste una funzione $\alpha$. Al suo posto valutiamo $\Lambda$ su funzioni vicine alle indicatrici di aperti e di compatti.

::: check chk:rmk-functionals
1. $\Lambda f = f(0) - f(1)$ è un funzionale positivo su $C_c(\mathbb{R})$?
2. Per il funzionale della @fig:rmk-stieltjes, calcola $\Lambda 1$ e $\Lambda g$ con $g(x) = x$.
3. Sia $\Lambda f = \sum_{k \in \mathbb{Z}} f(k)$ e $K = [0, 2]$. Trova una $\varphi$ con $K \prec \varphi$ e scrivi la stima dell'@eq:rmk-bound per questa $\varphi$.
:::
