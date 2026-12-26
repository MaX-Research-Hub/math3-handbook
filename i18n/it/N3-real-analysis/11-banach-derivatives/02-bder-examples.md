---
title: Derivate di integrali e di operatori di sovrapposizione
source: content/N3-real-analysis/11-banach-derivatives/02-bder-examples.md
source_hash: "331dde0e"
translator: agent
reviewed_by: ""
---

Le applicazioni dell'analisi spesso trasformano funzioni in numeri o in funzioni. In questa sezione deriviamo tre applicazioni di questo tipo su spazi di funzioni continue: un integrale di un quadrato, l'applicazione $f \mapsto g \circ f$ e l'energia di una curva. Ogni volta indoviniamo la derivata da uno sviluppo formale, e poi stimiamo il resto.

## Un integrale di un quadrato

::: example ex:bder-square-integral (L'integrale di un quadrato)
Sia $F(f) = \int_0^1 f(x)^2 \, dx$ su $C[0, 1]$ con la norma del sup. Sviluppiamo il quadrato:
$$ F(f + h) - F(f) = 2 \int_0^1 f h \, dx + \int_0^1 h^2 \, dx . $$
L'applicazione $A h = 2 \int_0^1 f h$ è lineare, e $|A h| \le 2 \lVert f \rVert_\infty \lVert h \rVert_\infty$. Il resto è $\int_0^1 h^2 \le \lVert h \rVert_\infty^2$, che è $o(\lVert h \rVert_\infty)$. Quindi $DF(f) h = 2 \int_0^1 f h$.
:::

Lo stesso calcolo vale con la norma $L^2$, cioè $\lVert h \rVert_2 = (\int_0^1 h^2)^{1/2}$, su $C[0, 1]$. Allora $|A h| \le 2 \lVert f \rVert_2 \lVert h \rVert_2$ per la disuguaglianza di Cauchy-Schwarz, e il resto è $\lVert h \rVert_2^2$.

## Operatori di sovrapposizione

Sia $g \colon \mathbb{R} \to \mathbb{R}$ una funzione. L'[operatore di sovrapposizione]{.idx} $N$ di $g$ manda una funzione $f$ in $N(f) = g \circ f$. Per $g(t) = t^2$ si ha il quadrato $f \mapsto f^2$ dell'@ex:bder-linear-bilinear, e per $g = \sin$ si ha $f \mapsto \sin \circ f$. Il candidato formale per la derivata è la moltiplicazione per $g' \circ f$.

::: proposition prop:bder-superposition (Sovrapposizione su funzioni continue)
Sia $g \colon \mathbb{R} \to \mathbb{R}$ con derivata continua. Allora $N(f) = g \circ f$ è differenziabile su $C[a, b]$ con la norma del sup, e
$$ DN(f) h = (g' \circ f) \, h . $$ {#eq:bder-superposition}
:::

::: proof
Fissiamo $f$ e sia $R = \lVert f \rVert_\infty + 1$. La funzione $g'$ è uniformemente continua su $[-R, R]$ per il @thm:mcont-heine-cantor. Quindi per $\varepsilon > 0$ esiste $\delta \in (0, 1)$ tale che $|g'(s) - g'(t)| \le \varepsilon$ per $s, t \in [-R, R]$ con $|s - t| \le \delta$. Sia $\lVert h \rVert_\infty \le \delta$, e fissiamo $x \in [a, b]$. Per il @thm:mean-value esiste $\xi$ tra $f(x)$ e $f(x) + h(x)$ con
$$ g(f(x) + h(x)) - g(f(x)) - g'(f(x)) h(x) = \big( g'(\xi) - g'(f(x)) \big) h(x) . $$
Sia $\xi$ sia $f(x)$ appartengono a $[-R, R]$, e $|\xi - f(x)| \le \delta$. Quindi il primo membro ha valore assoluto al più $\varepsilon \lVert h \rVert_\infty$. Questa stima vale per ogni $x$, quindi il resto ha norma del sup al più $\varepsilon \lVert h \rVert_\infty$. L'applicazione $h \mapsto (g' \circ f) h$ è lineare, con norma al più $\lVert g' \circ f \rVert_\infty$.
:::

La dimostrazione richiede la norma del sup. In ogni punto si stima il resto con $\varepsilon \lvert h(x) \rvert$ solo quando $\lvert h(x) \rvert \le \delta$ in ogni punto, e una norma $L^1$ piccola non garantisce questo.

::: pitfall
Con la norma $L^1$, cioè $\lVert h \rVert_1 = \int_0^1 |h|$, su $C[0, 1]$, l'applicazione $f \mapsto \sin \circ f$ non è differenziabile in $f = 0$. Una tenda stretta e alta $h$ di altezza $\pi$ ha norma $L^1$ piccola, ma $\sin \circ h - h$ non è piccolo rispetto a $h$. I dettagli sono nell'@exr:bder-superposition-l1. Un operatore di sovrapposizione su $L^1$ è differenziabile solo quando $g$ è affine.
:::

## L'energia di una curva

Sia $C^1([0, 1], \mathbb{R}^n)$ lo spazio delle curve $\gamma$ con derivata continua, con la norma $\lVert \gamma \rVert_{C^1} = \lVert \gamma \rVert_\infty + \lVert \gamma' \rVert_\infty$. Qui $\lVert \gamma \rVert_\infty = \max_t |\gamma(t)|$ con la norma euclidea su $\mathbb{R}^n$. Lo spazio è completo per la @prop:nsp-derivative-limit, applicata a ogni coordinata.

::: example ex:bder-energy (Energia di una curva)
L'energia di una curva è $E(\gamma) = \frac12 \int_0^1 |\gamma'(t)|^2 \, dt$. Sviluppiamo il quadrato:
$$ E(\gamma + h) - E(\gamma) = \int_0^1 \gamma' \cdot h' \, dt + \frac12 \int_0^1 |h'|^2 \, dt . $$
Il primo termine è lineare in $h$ e ha valore assoluto al più $\lVert \gamma' \rVert_\infty \lVert h \rVert_{C^1}$. Il secondo è al più $\frac12 \lVert h \rVert_{C^1}^2$. Quindi $DE(\gamma) h = \int_0^1 \gamma' \cdot h' \, dt$.
:::

L'energia non è differenziabile su $C([0, 1], \mathbb{R}^n)$ con la norma del sup, poiché non vi è definita. La scelta dello spazio fa parte del problema. Un punto in cui la derivata è nulla è un [punto critico]{.idx}. Per le curve con estremi fissi, la derivata agisce sulle direzioni $h$ con $h(0) = h(1) = 0$, poiché $\gamma + h$ deve avere gli stessi estremi.

::: proposition prop:bder-energy-critical (Le curve critiche sono segmenti)
Sia $\gamma \in C^1([0, 1], \mathbb{R}^n)$ tale che $\int_0^1 \gamma' \cdot h' \, dt = 0$ per ogni $h \in C^1([0, 1], \mathbb{R}^n)$ con $h(0) = h(1) = 0$. Allora $\gamma'$ è costante, e $\gamma$ è il segmento $\gamma(t) = \gamma(0) + t (\gamma(1) - \gamma(0))$.
:::

::: proof
Sia $c = \int_0^1 \gamma' \, dt = \gamma(1) - \gamma(0)$, e sia $h(t) = \int_0^t (\gamma'(s) - c) \, ds$. Allora $h$ è di classe $C^1$, $h(0) = 0$ e $h(1) = c - c = 0$. Per ipotesi,
$$ 0 = \int_0^1 \gamma' \cdot (\gamma' - c) \, dt = \int_0^1 |\gamma' - c|^2 \, dt + c \cdot \int_0^1 (\gamma' - c) \, dt = \int_0^1 |\gamma' - c|^2 \, dt . $$
La funzione integranda è continua e non negativa, quindi è nulla, e $\gamma' = c$ su $[0, 1]$.
:::

Questo è il primo esempio del calcolo delle variazioni. Il segmento ha anche l'energia minima tra le curve con gli stessi estremi: la disuguaglianza di Cauchy-Schwarz dà $|\gamma(1) - \gamma(0)|^2 \le \int_0^1 |\gamma'|^2$, con uguaglianza per il segmento.

::: check chk:bder-examples
1. Trova la derivata di $F(f) = \int_0^1 f(x)^3 \, dx$ su $C[0, 1]$.
2. Sia $N(f) = e^f$ su $C[0, 1]$. Scrivi $DN(0)$.
3. Dimostra che l'energia $E$ è un'applicazione quadratica: $E(\gamma) = q(\gamma, \gamma)$ per un'applicazione bilineare limitata $q$. Usa l'@eq:bder-bilinear per trovare di nuovo $DE$.
:::
