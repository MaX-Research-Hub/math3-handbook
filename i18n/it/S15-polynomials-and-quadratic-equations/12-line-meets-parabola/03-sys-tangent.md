---
title: "Rette tangenti"
source: content/S15-polynomials-and-quadratic-equations/12-line-meets-parabola/03-sys-tangent.md
source_hash: "560bc830"
translator: agent
reviewed_by: ""
---

Nella Sezione 2 la retta $y = 2x - 4$ incontrava la parabola $y = x^2 - 4x + 5$ in un punto solo e non la attraversava: la toccava. Anche una retta verticale incontra la parabola in un punto solo, ma la attraversa. In questa sezione diamo un nome al primo tipo di retta e troviamo tutte queste rette.

## La definizione

L'asse della parabola $y = ax^2 + bx + c$ è una retta verticale (@def:par-vertex). Le rette parallele all'asse sono le rette verticali e, per la @prop:sys-vertical, ciascuna incontra la parabola in un punto. Queste le escludiamo. La @fig:sys-vertical confronta una retta di questo tipo con una retta del tipo che ci interessa.

::: definition def:sys-tangent (Tangente)
Sia $a \ne 0$. Una **tangente** alla parabola $y = ax^2 + bx + c$ è una retta non verticale che ha esattamente un punto in comune con la parabola. Il punto comune è il punto di contatto, e diciamo che la retta tocca la parabola in questo punto.
:::

Per il @thm:sys-line-parabola, la retta $y = mx + n$ è tangente esattamente quando l'equazione risolvente $ax^2 + (b - m)x + (c - n) = 0$ ha discriminante 0. Allora la radice è una radice doppia (@def:qf-double-root) ed è l'ascissa del punto di contatto.

::: figure fig:sys-vertical {fig=s15-sys-vertical width=1}
(a) La retta verticale $x = 1$ incontra la parabola $y = x^2$ solo in $(1, 1)$, ma la attraversa: non è una tangente. (b) Anche la retta $y = 2x - 1$ incontra la parabola solo in $(1, 1)$. La parabola sta sopra la retta, che è la tangente in $(1, 1)$.
:::

## La tangente di y = x²

::: proposition prop:sys-tangent-slope (La tangente di $y = x^2$)
Sia $t$ un numero. La parabola $y = x^2$ ha esattamente una tangente con punto di contatto $(t, t^2)$. La sua pendenza è $2t$ e la sua equazione è
$$ y = 2tx - t^2. $$
:::

::: proof
Una retta non verticale per $(t, t^2)$ ha equazione $y = k(x - t) + t^2$ per una certa pendenza $k$. I suoi punti in comune con $y = x^2$ si ottengono dall'equazione $x^2 = k(x - t) + t^2$, cioè
$$ x^2 - t^2 - k(x - t) = 0, \qquad (x - t)(x + t - k) = 0. $$
Per la legge di annullamento del prodotto (@thm:zp-zero-product), le radici sono $x = t$ e $x = k - t$. La retta ha esattamente un punto in comune con la parabola quando le due radici sono uguali, cioè quando $k - t = t$, ovvero $k = 2t$. Per ogni altra pendenza $k$ la retta ha un secondo punto in comune, quello con $x = k - t$. Quindi l'unica tangente in $(t, t^2)$ ha pendenza $2t$ e la sua equazione è $y = 2t(x - t) + t^2 = 2tx - t^2$.
:::

La pendenza $2t$ cresce con $t$. Nel vertice $(0, 0)$ la tangente è la retta orizzontale $y = 0$. Andando verso destra le tangenti diventano sempre più ripide; a sinistra del vertice scendono, con pendenza negativa (@fig:sys-tangents).

::: figure fig:sys-tangents {fig=s15-sys-tangents width=0.8}
La parabola $y = x^2$ con le sue tangenti nei punti con $t = -1$, $0$, $1$ e $2$. Le loro pendenze sono $-2$, $0$, $2$ e $4$. Ogni tangente incontra l'asse $y$ all'altezza $-t^2$.
:::

La tangente $y = 2tx - t^2$ incontra l'asse $y$ nel punto $(0, -t^2)$. Questo punto sta sotto l'origine tanto quanto il punto di contatto sta sopra l'asse $x$. Quindi puoi tracciare la tangente in $(t, t^2)$ con il solo righello: unisci il punto di contatto con il punto $(0, -t^2)$. Per $t = 2$, unisci $(2, 4)$ con $(0, -4)$.

::: example ex:sys-tangent-at
Trova la tangente di $y = x^2$ nel punto $(3, 9)$ e verifica con il discriminante.

Qui $t = 3$, quindi la tangente è $y = 6x - 9$. Verifica: l'equazione risolvente è $x^2 - 6x + 9 = 0$, con $D = 36 - 36 = 0$. È $(x - 3)^2 = 0$, quindi l'unico punto in comune ha $x = 3$.
:::

## Ogni parabola

La stessa dimostrazione funziona per ogni parabola, e mostra anche da quale parte della tangente si trova la parabola.

::: proposition prop:sys-tangent-general (La tangente di una parabola)
Sia $a \ne 0$, sia $f(x) = ax^2 + bx + c$ e sia $t$ un numero. La parabola $y = f(x)$ ha esattamente una tangente con punto di contatto $(t, f(t))$. La sua pendenza è $2at + b$ e la sua equazione è
$$ y = f(t) + (2at + b)(x - t). $$
Per ogni $x$, l'altezza della parabola sopra questa tangente è
$$ f(x) - \big(f(t) + (2at + b)(x - t)\big) = a(x - t)^2. $$
:::

::: proof
Una retta passante per $(t, f(t))$ con pendenza $k$ ha equazione $y = f(t) + k(x - t)$. La differenza tra la parabola e la retta è
$$ f(x) - f(t) - k(x - t) = a(x^2 - t^2) + b(x - t) - k(x - t) = (x - t)\big(a(x + t) + b - k\big). $$
La differenza è 0 per $x = t$ e per il valore di $x$ tale che $a(x + t) + b - k = 0$, cioè $x = \frac{k - b}{a} - t$. Le due radici sono uguali esattamente quando $\frac{k - b}{a} = 2t$, cioè $k = 2at + b$. Con questa pendenza il secondo fattore è $a(x + t) + b - 2at - b = a(x - t)$. Quindi la differenza è $a(x - t)^2$.
:::

Se $a > 0$, allora $a(x - t)^2 > 0$ per ogni $x \ne t$. Quindi una parabola con la concavità verso l'alto sta sopra ciascuna delle sue tangenti e tocca la tangente solo nel punto di contatto. Se $a < 0$, la parabola sta sotto ciascuna delle sue tangenti. Questa è la differenza tra una tangente e una retta verticale: la tangente non attraversa la parabola.

Nel vertice $t = -\frac{b}{2a}$ la pendenza è $2at + b = 0$. Quindi la tangente nel vertice è orizzontale, come abbiamo già visto per $y = x^2$.

::: example ex:sys-tangent-general
Trova la tangente di $y = x^2 - 4x + 5$ nel punto di ascissa $x = 3$.

Qui $a = 1$, $b = -4$ e $f(3) = 9 - 12 + 5 = 2$. La pendenza è $2 \cdot 1 \cdot 3 - 4 = 2$. La tangente è $y = 2 + 2(x - 3) = 2x - 4$. Questa è la retta dell'@ex:sys-three-lines che tocca la parabola in $(3, 2)$. L'altezza della parabola sopra la retta è $(x - 3)^2$.
:::

## Tangenti per un punto dato

Da un punto sotto la parabola $y = x^2$ si possono tracciare due tangenti. Come si trovano?

::: example ex:sys-from-point
Trova le tangenti di $y = x^2$ che passano per il punto $(0, -1)$.

Primo metodo. La tangente in $(t, t^2)$ è $y = 2tx - t^2$. Passa per $(0, -1)$ quando $-1 = 2t \cdot 0 - t^2$, cioè $t^2 = 1$. Quindi $t = 1$ oppure $t = -1$. Le tangenti sono $y = 2x - 1$ e $y = -2x - 1$, con punti di contatto $(1, 1)$ e $(-1, 1)$.

Secondo metodo. Una retta non verticale per $(0, -1)$ è $y = kx - 1$. L'equazione risolvente è $x^2 - kx + 1 = 0$. La retta è tangente quando $D = k^2 - 4 = 0$, cioè $k = 2$ oppure $k = -2$. Troviamo le stesse due rette (@fig:sys-from-point).
:::

::: figure fig:sys-from-point {fig=s15-sys-from-point width=0.8}
Dal punto $(0, -1)$ partono due tangenti alla parabola $y = x^2$. La toccano in $(1, 1)$ e $(-1, 1)$ e le loro pendenze sono $2$ e $-2$.
:::

::: pitfall pit:sys-vertical-tangent (Un solo punto in comune non basta)
La retta $x = 2$ incontra la parabola $y = x^2$ solo in $(2, 4)$. Ma non è una tangente: è verticale e attraversa la parabola. Per una parabola, «esattamente un punto in comune» definisce una tangente solo per le rette non verticali. Per altre curve queste parole non bastano a definire la tangente. La retta $y = 3x - 2$ tocca il grafico di $y = x^3$ in $(1, 1)$ e lo incontra di nuovo in $(-2, -8)$. Nei volumi successivi la tangente di queste curve si definisce in un altro modo.
:::

::: check chk:sys-tangent
1. Trova la tangente di $y = x^2$ nel punto $(-2, 4)$.
2. La retta $y = 4x - 3$ è una tangente di $y = x^2$? E la retta $y = 4x - 4$?
3. Trova la tangente di $y = 2x^2 - x$ nel punto di ascissa $x = 1$.
4. Trova le tangenti di $y = x^2$ che passano per il punto $(1, -8)$.
:::
