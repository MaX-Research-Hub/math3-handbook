---
title: Dipendenza dai dati
source: content/N3-real-analysis/08-contractions/05-cmap-parameters.md
source_hash: "337b0057"
translator: agent
reviewed_by: ""
---

I dati di un'equazione sono raramente noti esattamente, quindi un teorema di esistenza utile deve dire anche che una piccola variazione dei dati cambia poco la soluzione. Per una contrazione questo segue quasi gratis dalla stima a posteriori.

::: proposition prop:cmap-parameter (Punti fissi che dipendono da un parametro)
Sia $X$ uno spazio metrico completo non vuoto, sia $P$ uno spazio metrico e sia $f \colon X \times P \to X$. Sia $0 \le L < 1$ e supponiamo:

1. $d(f(x, \mu), f(y, \mu)) \le L \, d(x, y)$ per ogni $x, y \in X$ e $\mu \in P$;
2. per ogni $x \in X$ l'applicazione $\mu \mapsto f(x, \mu)$ è continua.

Per ogni $\mu \in P$ sia $p(\mu)$ il punto fisso di $f(\cdot, \mu)$. Allora
$$ d(p(\mu), p(\nu)) \le \frac{d \big( f(p(\nu), \mu), f(p(\nu), \nu) \big)}{1 - L} , $$ {#eq:cmap-parameter}
e l'applicazione $\mu \mapsto p(\mu)$ è continua. Se $d(f(x, \mu), f(x, \nu)) \le M \, d(\mu, \nu)$ per ogni $x$, allora $p$ è un'applicazione lipschitziana con costante $M/(1 - L)$.
:::

::: proof
Il punto fisso $p(\mu)$ esiste per il @thm:cmap-banach. Applichiamo l'@eq:cmap-distance-bound alla contrazione $f(\cdot, \mu)$ nel punto $x = p(\nu)$. Poiché $p(\nu) = f(p(\nu), \nu)$, la distanza $d(x, f(x, \mu))$ è il numeratore dell'@eq:cmap-parameter. Per $\mu \to \nu$ questo numeratore tende a $0$ per la condizione 2, quindi $p(\mu) \to p(\nu)$. L'ultima affermazione segue dall'@eq:cmap-parameter.
:::

::: lean prop:cmap-parameter
:::

Senza una stessa costante $L$ per tutti i parametri, il punto fisso può saltare. Su $[0, 1]$, l'applicazione $x \mapsto \mu x$ ha il punto fisso $0$ per $0 \le \mu < 1$, e ogni punto è fisso per $\mu = 1$.

## Valori iniziali e secondi membri

Per il problema di Cauchy i dati sono il valore iniziale e il secondo membro. Siano $f$ e $g$ continue su $[a, b] \times \mathbb{R}^n$, e $f$ soddisfi la condizione di Lipschitz dell'@eq:cmap-lipschitz con costante $L$. Sia $y$ soluzione di $y' = f(t, y)$, $y(a) = y_0$, e sia $z$ soluzione di $z' = g(t, z)$, $z(a) = z_0$.

La norma pesata e la @prop:cmap-parameter confrontano $y$ e $z$ in un colpo solo. L'operatore di Picard di $f$ con il valore iniziale $y_0$ è una contrazione rispetto a $\lVert \cdot \rVert_{2L}$ con costante $\tfrac12$. Sposta $z$ di al più $|y_0 - z_0| + (b - a) \varepsilon$ nella norma del massimo, dove $\varepsilon = \max |f - g|$. Quindi l'@eq:cmap-distance-bound dà $\lVert y - z \rVert_{2L} \le 2 \big( |y_0 - z_0| + (b - a) \varepsilon \big)$. La disuguaglianza di Grönwall di N1 dà una stima più stretta, con $e^{L(t - a)}$ al posto di $2 e^{2L(t - a)}$.

::: theorem thm:cmap-dependence (Dipendenza continua dai dati)
Siano $f$, $g$, $y$ e $z$ come sopra, con $|f(t, x) - g(t, x)| \le \varepsilon$ per ogni $(t, x)$. Allora
$$ |y(t) - z(t)| \le \big( |y_0 - z_0| + \varepsilon (t - a) \big) e^{L(t - a)} \qquad (a \le t \le b) . $$
:::

::: proof
Fissiamo $c \in (a, b]$ e poniamo $u(t) = |y(t) - z(t)|$. Per l'@eq:cmap-ivp-integral applicata a $y$ e a $z$,
$$ y(t) - z(t) = y_0 - z_0 + \int_a^t \big( f(s, y(s)) - f(s, z(s)) \big) \, ds + \int_a^t \big( f(s, z(s)) - g(s, z(s)) \big) \, ds . $$
La prima funzione integranda ha modulo al più $L u(s)$, e il secondo ha modulo al più $\varepsilon$. Quindi per $a \le t \le c$,
$$ u(t) \le |y_0 - z_0| + \varepsilon (c - a) + L \int_a^t u(s) \, ds . $$
La funzione $u$ è continua e $u \ge 0$, quindi il @thm:gronwall dà $u(t) \le \big( |y_0 - z_0| + \varepsilon (c - a) \big) e^{L(t - a)}$ per $a \le t \le c$. Poniamo $t = c$.
:::

La stima è ottimale. Per $y' = y$, le soluzioni con $y(0) = 1$ e $z(0) = 1 + \delta$ sono $e^t$ e $(1 + \delta) e^t$, con differenza $\delta e^t$. Questa è la stima con $L = 1$ e $\varepsilon = 0$. Un errore nel valore iniziale può crescere del fattore $e^{L(t - a)}$, e nessun metodo di calcolo evita questa crescita.

Il teorema controlla anche un parametro nell'equazione. Sia $f(t, y, \mu)$ continua su $[a, b] \times \mathbb{R}^n \times P$, dove $P$ è uno spazio metrico compatto di parametri, con un'unica costante di Lipschitz $L$ rispetto a $y$. Su un insieme compatto $f$ è uniformemente continua, e il teorema con $g = f(\cdot, \cdot, \nu)$ mostra che la soluzione dipende continuamente da $\mu$ (@exr:cmap-ode-dependence). La derivata della soluzione rispetto a un parametro richiede una derivata di $f$. Grönwall dimostrò la sua disuguaglianza proprio per questa questione [@gronwall1919], e N4 la tratta.

::: check chk:cmap-parameters
1. Sia $p(\mu)$ il punto fisso di $x \mapsto \tfrac12 \cos x + \mu$ su $\mathbb{R}$. Dimostra che $|p(\mu) - p(\nu)| \le 2 |\mu - \nu|$.
2. Confronta su $[0, 5]$ le soluzioni di $y' = \sin y$ con $y(0) = 0$ e con $y(0) = 10^{-3}$. Stima la loro differenza.
3. Perché la @prop:cmap-parameter non vale per $f(x, \mu) = \mu x$ su $[0, 1]$ con $P = [0, 1]$?
:::
