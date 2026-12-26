---
title: Il teorema di rappresentazione di Riesz
source: content/N3-real-analysis/12-bounded-variation/07-bv-riesz.md
source_hash: "4a5e6677"
translator: agent
reviewed_by: ""
---

Per l'@eq:bv-functional, ogni $\alpha \in BV[a, b]$ definisce un funzionale lineare limitato $\Lambda_\alpha(f) = \int_a^b f \, d\alpha$ su $C[a, b]$, con $\lVert \Lambda_\alpha \rVert \le V_a^b(\alpha)$. Frigyes Riesz dimostrò nel 1909 che non esistono altri funzionali lineari limitati [@riesz1909]. In questa sezione dimostriamo il suo teorema. Un funzionale lineare è un'applicazione lineare da $C[a, b]$ a $\mathbb{R}$, ed è limitato nel senso della @def:nsp-bounded-operator.

## Due esempi

La valutazione $\Lambda(f) = f(c)$ in un punto $c \in (a, b)$ è lineare, e $|f(c)| \le \lVert f \rVert_\infty$. L'integratore a gradini $\alpha = \mathbb{1}_{[c, b]}$ ha un solo salto, di ampiezza $1$ in $c$, quindi la @prop:bv-step-integrator dà $\int_a^b f \, d\alpha = f(c)$. Il funzionale che integra rispetto a un peso continuo $g$, $\Lambda(f) = \int_a^b f g \, dx$, deriva dall'integratore $\alpha(t) = \int_a^t g \, dx$, per la @prop:bv-smooth-integrator. In entrambi i casi possiamo ricavare $\alpha$ da $\Lambda$: il valore $\alpha(t)$ è il valore di $\Lambda$ applicato alla funzione indicatrice di $[a, t]$. Questa indicatrice non è continua, quindi nella dimostrazione che segue la approssimiamo dall'alto con funzioni continue.

## Funzionali positivi

Un funzionale lineare $\Lambda$ su $C[a, b]$ è un [funzionale positivo]{.idx} se $\Lambda(f) \ge 0$ per ogni $f \ge 0$. Allora da $f \le g$ segue $\Lambda(f) \le \Lambda(g)$. Poiché $-\lVert f \rVert_\infty \le f \le \lVert f \rVert_\infty$, si ottiene $|\Lambda(f)| \le \Lambda(1) \lVert f \rVert_\infty$, quindi $\Lambda$ è limitato con $\lVert \Lambda \rVert = \Lambda(1)$.

Per $t \in [a, b]$ e $n \ge 1$, poniamo
$$ h_{t, n}(x) = \min\big(1, \max(0, 1 - n (x - t))\big) , \qquad x \in [a, b] . $$ {#eq:bv-riesz-ramp}
Questa funzione vale $1$ su $[a, t]$, vale $0$ per $x \ge t + 1/n$, ed è lineare nell'intervallo intermedio. Decresce al crescere di $n$, cresce al crescere di $t$, e tende alla funzione indicatrice di $[a, t]$ per $n \to \infty$.

::: proposition prop:bv-riesz-positive (Funzionali positivi)
Sia $\Lambda$ un funzionale lineare positivo su $C[a, b]$. Poniamo $\alpha(a) = 0$, $\alpha(b) = \Lambda(1)$, e
$$ \alpha(t) = \lim_{n \to \infty} \Lambda(h_{t, n}) , \qquad a < t < b . $$
Allora $\alpha$ è crescente, $V_a^b(\alpha) = \Lambda(1) = \lVert \Lambda \rVert$, e $\Lambda(f) = \int_a^b f \, d\alpha$ per ogni $f \in C[a, b]$.
:::

::: proof
I numeri $\Lambda(h_{t, n})$ decrescono al crescere di $n$ e appartengono a $[0, \Lambda(1)]$, quindi il limite esiste e appartiene a $[0, \Lambda(1)]$. Per $s < t$ si ha $h_{s, n} \le h_{t, n}$, dunque $\alpha(s) \le \alpha(t)$. Con $\alpha(a) = 0$ e $\alpha(b) = \Lambda(1)$, la funzione $\alpha$ è crescente su $[a, b]$, e $V_a^b(\alpha) = \alpha(b) - \alpha(a) = \Lambda(1)$.

Sia $f \in C[a, b]$ e sia $\omega(\delta) = \sup \{ |f(x) - f(y)| : |x - y| \le \delta \}$. Per il @thm:mcont-heine-cantor, $\omega(\delta) \to 0$ per $\delta \to 0$. Consideriamo una partizione $P = \{x_0, \dots, x_m\}$ di $[a, b]$ con maglia $\delta$ e punti scelti $t_i \in [x_{i-1}, x_i]$. Fissiamo $n$ con $1/n \le \delta$ e poniamo $H_0 = 0$, $H_m = 1$ e $H_i = h_{x_i, n}$ per $0 < i < m$. Le funzioni $\varphi_i = H_i - H_{i-1}$ per $i = 1, \dots, m$ sono continue e non negative, e la loro somma è $H_m - H_0 = 1$. Per $i > 1$ sia $H_i$ sia $H_{i-1}$ valgono $1$ su $[a, x_{i-1}]$, e per $i < m$ valgono entrambe $0$ su $[x_i + 1/n, b]$. Quindi $\varphi_i(x) = 0$ per $x$ fuori da $[x_{i-1}, x_i + 1/n]$, e ogni punto di questo intervallo dista da $t_i$ al più $2 \delta$. Dunque $|f(x) - f(t_i)| \le \omega(2 \delta)$ dove $\varphi_i(x) > 0$, e
$$ \Big| f - \sum_{i = 1}^{m} f(t_i) \varphi_i \Big| = \Big| \sum_{i = 1}^{m} \big( f - f(t_i) \big) \varphi_i \Big| \le \omega(2 \delta) \sum_{i = 1}^{m} \varphi_i = \omega(2 \delta) . $$
Applichiamo il funzionale positivo $\Lambda$ ai due membri di questa disuguaglianza, usando che $\Lambda$ conserva l'ordine:
$$ \Big| \Lambda(f) - \sum_{i = 1}^{m} f(t_i) \big( \Lambda(H_i) - \Lambda(H_{i-1}) \big) \Big| \le \omega(2 \delta) \Lambda(1) . $$
Ora facciamo tendere $n$ a $\infty$, con $P$ e i punti $t_i$ fissati. Allora $\Lambda(H_i) \to \alpha(x_i)$ per $0 < i < m$, e $\Lambda(H_0) = 0 = \alpha(a)$ e $\Lambda(H_m) = \Lambda(1) = \alpha(b)$. Quindi $|\Lambda(f) - S(f, \alpha, P, t)| \le \omega(2 \delta) \Lambda(1)$. L'integrale $\int_a^b f \, d\alpha$ esiste per il @thm:bv-rs-exists, e le somme tendono a questo integrale per $\delta \to 0$. La maggiorazione tende a $0$, quindi $\Lambda(f) = \int_a^b f \, d\alpha$.
:::

Per la valutazione in $c \in (a, b)$, la proposizione dà $\alpha(t) = \lim_n h_{t, n}(c)$, che vale $1$ per $t \ge c$ e $0$ per $t < c$. Questo è l'integratore $\mathbb{1}_{[c, b]}$ del primo esempio.

## Il caso generale

Un funzionale limitato non è sempre positivo. La dimostrazione del teorema di Riesz lo scompone nella differenza di due funzionali positivi, come il @thm:bv-jordan scompone una funzione a variazione limitata.

::: theorem thm:bv-riesz (Teorema di rappresentazione di Riesz)
Sia $\Lambda$ un funzionale lineare limitato su $C[a, b]$. Esiste allora $\alpha \in BV[a, b]$ con $V_a^b(\alpha) = \lVert \Lambda \rVert$ e
$$ \Lambda(f) = \int_a^b f \, d\alpha \qquad \text{per ogni } f \in C[a, b] . $$ {#eq:bv-riesz}
:::

::: proof
Per $f \ge 0$ poniamo $\Lambda^+(f) = \sup \{ \Lambda(g) : g \in C[a, b], \ 0 \le g \le f \}$. La scelta $g = 0$ e la stima $\Lambda(g) \le \lVert \Lambda \rVert \lVert f \rVert_\infty$ danno $0 \le \Lambda^+(f) \le \lVert \Lambda \rVert \lVert f \rVert_\infty$, e $\Lambda^+(f) \ge \Lambda(f)$. Inoltre $\Lambda^+(c f) = c \Lambda^+(f)$ per $c \ge 0$.

Mostriamo che $\Lambda^+(f_1 + f_2) = \Lambda^+(f_1) + \Lambda^+(f_2)$ per $f_1, f_2 \ge 0$. Se $0 \le g_1 \le f_1$ e $0 \le g_2 \le f_2$, allora $0 \le g_1 + g_2 \le f_1 + f_2$, e questo dà la disuguaglianza $\ge$. Per la disuguaglianza $\le$, sia $0 \le g \le f_1 + f_2$, e poniamo $g_1 = \min(g, f_1)$ e $g_2 = g - g_1$. Entrambe sono continue, $0 \le g_1 \le f_1$ e $0 \le g_2 \le f_2$. Quindi $\Lambda(g) = \Lambda(g_1) + \Lambda(g_2) \le \Lambda^+(f_1) + \Lambda^+(f_2)$.

Per un generico $f \in C[a, b]$, scegliamo una costante $c$ tale che $f + c \ge 0$, e poniamo $\Lambda^+(f) = \Lambda^+(f + c) - c \Lambda^+(1)$. L'additività mostra che questa definizione non dipende da $c$, e che $\Lambda^+$ è un funzionale lineare. È positivo. Lo è anche $\Lambda^- = \Lambda^+ - \Lambda$, poiché $\Lambda^+(f) \ge \Lambda(f)$ per $f \ge 0$.

Per la @prop:bv-riesz-positive esistono funzioni crescenti $\alpha^+$ e $\alpha^-$ che rappresentano $\Lambda^+$ e $\Lambda^-$. Allora $\alpha = \alpha^+ - \alpha^-$ soddisfa l'@eq:bv-riesz, per la linearità dell'integrale rispetto all'integratore. La sua variazione è al più $\Lambda^+(1) + \Lambda^-(1) = 2 \Lambda^+(1) - \Lambda(1)$. Per $0 \le g \le 1$ si ha $\lVert 2 g - 1 \rVert_\infty \le 1$, quindi
$$ 2 \Lambda^+(1) - \Lambda(1) = \sup_{0 \le g \le 1} \Lambda(2 g - 1) \le \lVert \Lambda \rVert . $$
Quindi $V_a^b(\alpha) \le \lVert \Lambda \rVert$. La disuguaglianza opposta è il punto 1 della @prop:bv-rs-bound.
:::

I funzionali lineari limitati su $C[a, b]$ formano uno spazio normato con la norma della @def:nsp-operator-norm, lo [spazio duale]{.idx} di $C[a, b]$. Il teorema lo identifica con $BV[a, b]$ munito della norma data dalla variazione, una volta tolta la libertà di scelta di $\alpha$. L'integrale non cambia se si aggiunge una costante ad $\alpha$, né se si cambia il valore di $\alpha$ in un salto interno. L'@exr:bv-riesz mostra che $\alpha$ è unica se si richiede $\alpha(a) = 0$ e la continuità a destra su $(a, b)$.

::: check chk:bv-riesz
1. Trova un integratore per il funzionale $\Lambda(f) = f(0) - 2 f(1) + \int_0^2 f \, dx$ su $C[0, 2]$, e calcola $\lVert \Lambda \rVert$.
2. Sia $\Lambda(f) = f(a)$. Calcola $\alpha$ per la @prop:bv-riesz-positive.
3. Dimostra che $\Lambda(f) = f'(0)$ è lineare sulle funzioni con derivata continua su $[-1, 1]$, ma non è limitato rispetto alla norma del sup.
:::
