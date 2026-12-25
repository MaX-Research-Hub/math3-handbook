---
title: Continuità uniforme
source: content/N1-calculus/06-intervals/04-int-uniform.md
source_hash: "26deb301"
translator: agent
reviewed_by: ""
---

Nell'@ex:cont-sqrt il $\delta$ per la continuità di $\sqrt x$ in $a$ era $\varepsilon \sqrt a$, che diventa piccolo vicino a 0. Con $x^2$ su $[0, 1]$ questo non succede. Per $x, a \in [0, 1]$,
$$ |x^2 - a^2| = |x + a|\,|x - a| \le 2|x - a| , $$
quindi $\delta = \varepsilon/2$ funziona per tutti i punti $a$ di $[0, 1]$ insieme. Per $1/x$ su $(0, 1]$ la situazione è diversa. Con $\varepsilon = 0.5$, il più grande $\delta$ che funziona in $a$ è $\varepsilon a^2/(1 + \varepsilon a)$: è $0.1$ in $a = 0.5$ e $0.039$ in $a = 0.3$, e tende a 0 per $a \to 0$. La @fig:int-uniform rappresenta i due casi con i rettangoli della definizione di continuità, collocati in vari punti del grafico.

::: figure fig:int-uniform {fig=n1-uniform-continuity width=1}
Rettangoli di altezza $2\varepsilon$ e larghezza $2\delta$ centrati in punti di un grafico. (a) $x^2$ su $[0, 1]$ con $\varepsilon = 0.25$: lo stesso $\delta = 0.125$ funziona in $a = 0.2$, $0.55$ e $0.9$, e il grafico esce da ogni rettangolo dai lati verticali. (b) $1/x$ su $(0, 1]$ con $\varepsilon = 0.5$: il più grande $\delta$ che funziona è $0.254$ in $a = 0.85$, $0.1$ in $a = 0.5$ e $0.039$ in $a = 0.3$, e nessun $\delta$ funziona in tutti i punti.
:::

La differenza sta nell'ordine dei quantificatori. La continuità su $D$ dice: per ogni $a \in D$ e ogni $\varepsilon > 0$ esiste un $\delta > 0$, quindi $\delta$ può dipendere da $a$. La prossima definizione richiede che $\delta$ sia scelto prima del punto.

::: definition def:uniformly-continuous (Continuità uniforme)
Una funzione $f : D \to \mathbb{R}$ è **uniformemente continua** su $D$ quando per ogni $\varepsilon > 0$ esiste un $\delta > 0$ tale che
$$ |f(x) - f(y)| < \varepsilon \quad\text{per ogni } x, y \in D \text{ con } |x - y| < \delta . $$
:::

Una funzione uniformemente continua è continua in ogni punto: poni $y = a$. I primi esempi vengono da stime della forma $|f(x) - f(y)| \le K|x - y|$, come nell'@exr:cont-lipschitz; allora $\delta = \varepsilon/K$ funziona.

::: example ex:int-uniform (Funzioni uniformemente continue)
1. $x^2$ su $[0, 1]$, con $\delta = \varepsilon/2$, come sopra. Su $[-R, R]$ lo stesso ragionamento dà $|x^2 - y^2| \le 2R|x - y|$ e $\delta = \varepsilon/(2R)$.
2. $|x|$ su $\mathbb{R}$, con $\delta = \varepsilon$, poiché $\big||x| - |y|\big| \le |x - y|$.
3. $1/x$ su $[1, \infty)$. Per $x, y \ge 1$, $\left|\dfrac1x - \dfrac1y\right| = \dfrac{|x - y|}{xy} \le |x - y|$, quindi $\delta = \varepsilon$ funziona.
:::

Per dimostrare che una funzione non è uniformemente continua si nega la definizione. Esiste un $\varepsilon > 0$ per il quale nessun $\delta > 0$ funziona: certi $x, y \in D$ soddisfano $|x - y| < \delta$ e $|f(x) - f(y)| \ge \varepsilon$. Con $\delta = 1/n$ si ottiene un criterio con due successioni.

::: proposition prop:int-not-uniform (Due successioni per escludere la continuità uniforme)
Una funzione $f : D \to \mathbb{R}$ non è uniformemente continua su $D$ se e solo se esistono un $\varepsilon > 0$ e successioni $(x_n)$ e $(y_n)$ in $D$ con $x_n - y_n \to 0$ e $|f(x_n) - f(y_n)| \ge \varepsilon$ per ogni $n$.
:::

::: proof
Se $f$ non è uniformemente continua, prendiamo l'$\varepsilon$ della negazione e, per $\delta = 1/n$, prendiamo $x_n, y_n$ con $|x_n - y_n| < 1/n$ e $|f(x_n) - f(y_n)| \ge \varepsilon$. Viceversa, date tali successioni e qualsiasi $\delta > 0$, esiste un $n$ tale che $|x_n - y_n| < \delta$ e $|f(x_n) - f(y_n)| \ge \varepsilon$, quindi questo $\delta$ non funziona.
:::

::: lean prop:int-not-uniform
:::

::: example ex:int-not-uniform (Funzioni che non sono uniformemente continue)
1. $1/x$ su $(0, 1]$. Prendi $x_n = 1/n$ e $y_n = 1/(n + 1)$. Allora $x_n - y_n \to 0$ e $|f(x_n) - f(y_n)| = 1$ per ogni $n$.
2. $x^2$ su $\mathbb{R}$. Prendi $x_n = n + 1/n$ e $y_n = n$. Allora $x_n - y_n = 1/n \to 0$ e $x_n^2 - y_n^2 = 2 + 1/n^2 \ge 2$. Il grafico diventa sempre più ripido, quindi un $\delta$ fisso non funziona in lontananza.
:::

In entrambi i casi la causa è il dominio. Il primo dominio non è chiuso e il secondo non è limitato. Su un intervallo chiuso e limitato, la continuità basta.

::: theorem thm:heine-cantor (Teorema di Heine-Cantor)
Sia $f$ continua su $[a, b]$. Allora $f$ è uniformemente continua su $[a, b]$.
:::

::: proof
Supponiamo il contrario. Per la @prop:int-not-uniform esistono un $\varepsilon > 0$ e successioni $(x_n)$, $(y_n)$ in $[a, b]$ con $x_n - y_n \to 0$ e $|f(x_n) - f(y_n)| \ge \varepsilon$. Per il @thm:bolzano-weierstrass una sottosuccessiona $(x_{n_k})$ ha un limite $c$, e $c \in [a, b]$ per la @prop:limit-preserves-le. Allora $y_{n_k} = x_{n_k} - (x_{n_k} - y_{n_k}) \to c - 0 = c$. Per il @cor:cont-sequential sia $f(x_{n_k})$ che $f(y_{n_k})$ tendono a $f(c)$, quindi la loro differenza tende a 0. Ciò contraddice $|f(x_{n_k}) - f(y_{n_k})| \ge \varepsilon$.
:::

Ad esempio, $\sqrt x$ è uniformemente continua su $[0, 1]$, benché il $\delta = \varepsilon\sqrt a$ dell'@ex:cont-sqrt faccia pensare il contrario. Quel $\delta$ era una scelta possibile, non la più grande; vicino a 0 la scelta $\delta = \varepsilon^2$ funziona per tutti i punti (@exr:int-sqrt-uniform). Il teorema non dà una formula per $\delta$, ma dà una garanzia. Se $f$ è continua su $[a, b]$ e abbiamo una tabella dei suoi valori su una griglia di passo $\delta$, allora ogni valore di $f$ dista meno di $\varepsilon$ dal valore nel punto della griglia più vicino. Il Capitolo 10 usa questa garanzia per dimostrare che le funzioni continue sono integrabili.

::: pitfall pit:int-uniform-pieces
Attenzione: la continuità uniforme su ogni pezzo di un dominio non dà la continuità uniforme sull'unione di infiniti pezzi. La funzione $x^2$ è uniformemente continua su ogni $[-R, R]$, ma non su $\mathbb{R}$, che è l'unione di questi intervalli: il $\delta = \varepsilon/(2R)$ diventa sempre più piccolo al crescere di $R$. Per due pezzi l'enunciato è vero quando sono intervalli chiusi con un estremo in comune (@exr:int-uniform-pieces).
:::

::: check chk:int-uniform
1. Trova un $\delta$ che funzioni per $x^3$ su $[-1, 1]$ con $\varepsilon = 0.03$.
2. Dimostra con due successioni che $x^3$ non è uniformemente continua su $\mathbb{R}$.
3. $1/x$ è uniformemente continua su $[0.01, 1]$? Indica un motivo e un $\delta$ per $\varepsilon = 1$.
:::
