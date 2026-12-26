---
title: Due esempi esatti
source: content/N10-dynamical-systems/13-julia-sets/02-jul-examples.md
source_hash: "d42d5c79"
translator: agent
reviewed_by: ""
---

Per due valori del parametro, $c = 0$ e $c = -2$, possiamo descrivere tutto in modo esatto. Sono i due casi estremi di quello che segue: per uno l'insieme di Julia è una curva liscia, per l'altro è un segmento, senza punti interni.

## La circonferenza

::: proposition prop:jul-circle (L'elevamento al quadrato)
Sia $c = 0$, quindi $f(z) = z^2$.

1. $K_0$ è il disco unitario chiuso e $J_0$ è la circonferenza unitaria.
2. Su $J_0$, con $z = e^{2\pi i t}$, l'applicazione è $t \mapsto 2t \bmod 1$, l'applicazione di raddoppio.
3. I punti di $J_0$ di periodo che divide $n$ sono le radici $e^{2\pi i k/(2^n - 1)}$, $0 \le k < 2^n - 1$. Sono densi in $J_0$, e su ogni ciclo di periodo $n$ la derivata di $f^n$ ha modulo $2^n$.
:::

::: proof
1. $|f^n(z)| = |z|^{2^n}$, che tende a $0$ se $|z| < 1$, resta $1$ se $|z| = 1$ e tende a $\infty$ se $|z| > 1$. Quindi $K_0 = D_1$, il cui bordo è la circonferenza unitaria.
2. $(e^{2\pi i t})^2 = e^{2\pi i \cdot 2t}$, e $e^{2\pi i s}$ dipende solo da $s \bmod 1$.
3. Un punto $z \ne 0$ soddisfa $f^n(z) = z$ se e solo se $z^{2^n - 1} = 1$. Queste radici sono equidistanti, con angoli di $k/(2^n - 1)$ di giro, che al crescere di $n$ sono densi, come nella @prop:orb-doubling-periodic. Per la regola della catena $(f^n)'(z) = 2^n z^{2^n - 1}$, che ha modulo $2^n$ su $J_0$.
:::

Quindi ogni orbita dentro la circonferenza tende al punto fisso $0$, ogni orbita fuori tende a $\infty$, e sulla circonferenza l'applicazione è l'applicazione di raddoppio, caotica nel senso della @def:chao-devaney. Sulla circonferenza si incontrano i due tipi di orbita. Basta spostare di poco $z$ dalla circonferenza per deciderne il destino, mentre i moduli $|f^n(z)|$ si separano con velocità $2^n$. La @fig:jul-circle mostra orbite dalle due parti.

L'applicazione di raddoppio ha un codice. Scrivi $t \in [0, 1)$ in binario, $t = 0.t_1 t_2 t_3 \ldots$. Allora $2t \bmod 1 = 0.t_2 t_3 \ldots$, quindi $f$ su $J_0$ cancella la prima cifra, che è lo shift della @def:symb-shift sulla successione di cifre. Il codice non è una coniugazione: gli angoli diadici hanno due sviluppi, come $0.1000\ldots = 0.0111\ldots$, e l'applicazione dalle successioni alla circonferenza incolla queste coppie. I punti periodici sono gli angoli con sviluppo periodico, come $1/7 = 0.001001\ldots$, la cui orbita $1/7, 2/7, 4/7$ appare nella @fig:jul-circle.

::: figure fig:jul-circle {fig=n10-jul-circle panels=1 width=0.7}
Orbite di $z \mapsto z^2$. Da $0.93\,e^{6\pi i/7}$ i moduli scendono a $0$ mentre gli angoli passano per $3/7$, $6/7$, $5/7$ di giro; da $1.04\,e^{0.05 i}$ i moduli crescono mentre gli angoli raddoppiano. Il triangolo unisce i punti del ciclo di angoli $1/7$, $2/7$, $4/7$.
:::

## Il segmento

Per $c = -2$ l'orbita critica è $0, -2, 2, 2, \ldots$, che arriva sul punto fisso $2$. L'applicazione $f(z) = z^2 - 2$ è l'applicazione di Chebyshev, e un cambio di variabile la trasforma nell'elevamento al quadrato.

::: theorem thm:jul-chebyshev (L'applicazione di Chebyshev)
Sia $f(z) = z^2 - 2$ e $h(w) = w + 1/w$.

1. $h$ è una biiezione da $\{ w : |w| > 1 \}$ su $\mathbb{C} \setminus [-2, 2]$, e $h(w^2) = f(h(w))$.
2. $f(2\cos t) = 2\cos 2t$, quindi $[-2, 2]$ è invariante.
3. $K_{-2} = J_{-2} = [-2, 2]$.
:::

::: proof
1. L'identità è $h(w)^2 - 2 = w^2 + 2 + w^{-2} - 2 = h(w^2)$. Fissa $z$. L'equazione $h(w) = z$ si scrive $w^2 - zw + 1 = 0$, e il prodotto delle due radici è $1$. Se $z = 2\cos t$ con $t$ reale, le radici sono $e^{\pm it}$, tutte e due di modulo $1$. Se una radice ha modulo $1$, diciamo $e^{it}$, allora $z = e^{it} + e^{-it} = 2\cos t$. Quindi per $z \notin [-2, 2]$ nessuna delle due radici ha modulo $1$ e, poiché il loro prodotto è $1$, una e una sola ha modulo maggiore di $1$. Questa è la biiezione.
2. $4\cos^2 t - 2 = 2\cos 2t$.
3. Per la parte 2 le orbite dei punti di $[-2, 2]$ restano in $[-2, 2]$. Se $z \notin [-2, 2]$, scrivi $z = h(w)$ con $|w| > 1$. Per la parte 1 e per induzione, $f^n(z) = h(w^{2^n})$, e $|h(w^{2^n})| \ge |w|^{2^n} - 1 \to \infty$. Quindi $K_{-2} = [-2, 2]$. Questo insieme non ha punti interni in $\mathbb{C}$, quindi coincide con il suo bordo.
:::

La parte 2 dà $f^n(2\cos t) = 2\cos(2^n t)$, quindi $f^n(z) = 2T_{2^n}(z/2)$ per il polinomio di Chebyshev della @def:sw-chebyshev-polynomial, e questo spiega il nome. Sul segmento l'angolo $t$ raddoppia, quindi qui $f$ è $t \mapsto 2t$ sulla circonferenza, piegata in due da $t \mapsto -t$. Fuori, $h$ è una coniugazione da $w \mapsto w^2$ su $|w| > 1$ a $f$ su $\mathbb{C} \setminus [-2, 2]$, come mostra la @fig:jul-chebyshev.

La coniugazione dà anche il tasso di fuga (@eq:jul-escape-rate). Se $z = h(w)$ con $|w| > 1$, allora $f^n(z) = w^{2^n} + w^{-2^n}$, quindi $2^{-n} \log |f^n(z)| \to \log |w|$ e $G_{-2}(z) = \log |w|$. Le curve di livello di $G_{-2}$ sono le ellissi della figura. Per $c = 0$ la coniugazione è l'identità, e $G_0(z) = \log |z|$ fuori dal disco unitario, con circonferenze come curve di livello. Nei due casi le curve di livello vicine a $K_c$ ne seguono la forma, e le figure di questo capitolo fatte con il tempo di fuga disegnano queste curve.

::: figure fig:jul-chebyshev {fig=n10-jul-chebyshev panels=2 width=1.0}
L'applicazione $h(w) = w + 1/w$. A sinistra, circonferenze $|w| = r$ e semirette fuori dalla circonferenza unitaria. A destra, le loro immagini: $h$ manda $|w| = r$ sull'ellisse con semiassi $r + 1/r$ e $r - 1/r$ e fuochi $\pm 2$, e la circonferenza unitaria su $[-2, 2]$, coperta due volte.
:::

La sostituzione $z = 2 - 4x$ dà
$$ f(2 - 4x) = 2 - 16x + 16x^2 = 2 - 4L(x), \qquad L(x) = 4x(1 - x) , $$ {#eq:jul-logistic-chebyshev}
quindi sul segmento $f$ è l'applicazione logistica con $\mu = 4$ (@def:logi-logistic-map), e il suo caos viene dalla coniugazione con l'applicazione a tenda (@prop:orb-tent-logistic). I punti fissi di $f$ sono le radici di $z^2 - z - 2 = 0$, cioè $2$ e $-1$, con derivate $f'(2) = 4$ e $f'(-1) = -2$. Corrispondono ai punti fissi $x = 0$ e $x = 3/4$ di $L$, con le stesse derivate, come deve essere per una coniugazione.

I due esempi mostrano le due forme che un insieme di Julia può assumere per $c \in M$. Per $c = 0$ l'insieme pieno ha punti interni e $J_0$ è il suo bordo. Per $c = -2$ l'insieme pieno è tutto bordo. Nei due casi $J_c$ è la chiusura dei punti periodici, l'applicazione su $J_c$ è caotica e ogni punto periodico in $J_c$ è repulsivo. La @sec:jul-basins e la @sec:jul-properties mostrano che queste proprietà valgono per ogni $c$.

::: check chk:jul-examples
1. Trova i punti di periodo $2$ di $z \mapsto z^2$ e di $z \mapsto z^2 - 2$.
2. Quale punto $w$ con $|w| > 1$ manda $h$ in $z = 3$?
3. Dimostra che $f^n(z) \to \infty$ per ogni $z$ fuori da $[-2, 2]$ quando $c = -2$, usando solo $|h(w)| \ge |w| - 1/|w|$.
:::
