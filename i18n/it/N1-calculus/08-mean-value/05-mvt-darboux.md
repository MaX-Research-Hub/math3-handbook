---
title: Le derivate non possono avere salti
source: content/N1-calculus/08-mean-value/05-mvt-darboux.md
source_hash: "31bd3fd0"
translator: agent
reviewed_by: ""
---

Una derivata può non essere continua. Per $k(x) = x^2 \sin(1/x)$ con $k(0) = 0$, nel Capitolo 7 si è trovato $k'(0) = 0$, e l'@exr:der-x2-sin mostra che $k'$ non ha limite in 0. Una derivata ha però la proprietà dei valori intermedi, come le funzioni continue. Darboux dimostrò questo risultato nel 1875 [@darboux1875].

::: proposition prop:darboux (Teorema di Darboux)
Sia $f$ derivabile su $[a, b]$, con derivate laterali in $a$ e $b$, e sia $k$ un numero strettamente compreso tra $f'(a)$ e $f'(b)$. Allora esiste un $c \in (a, b)$ tale che $f'(c) = k$.
:::

::: proof
Sia $f'(a) < k < f'(b)$; l'altro caso si ottiene applicando questo a $-f$ e $-k$. Sia $g(x) = f(x) - kx$. Allora $g$ è continua su $[a, b]$, con $g'(a) = f'(a) - k < 0$ e $g'(b) = f'(b) - k > 0$. Per il @thm:extreme-value, $g$ ha un minimo su $[a, b]$ in un certo punto $c$. Il minimo non è in $a$. Infatti il rapporto $\big(g(a + h) - g(a)\big)/h$ tende a $g'(a) < 0$ per $h \to 0^+$, quindi è negativo per ogni $h > 0$ abbastanza piccolo, e allora $g(a + h) < g(a)$. Allo stesso modo il rapporto $\big(g(b - h) - g(b)\big)/(-h)$ tende a $g'(b) > 0$, quindi $g(b - h) < g(b)$ per ogni $h > 0$ abbastanza piccolo, e il minimo non è in $b$. Quindi $c \in (a, b)$ e per il @thm:fermat-extremum si ha $g'(c) = 0$, cioè $f'(c) = k$.
:::

::: lean prop:darboux
:::

La dimostrazione non usa la continuità di $f'$, che può mancare. Usa solo il teorema di Weierstrass per $g$, che è continua per il @thm:differentiable-continuous. Il teorema dei valori intermedi per le funzioni continue ha una dimostrazione per bisezione; qui la dimostrazione è diversa.

Un secondo fatto sulle derivate viene dal teorema di Lagrange. È un criterio per la derivata in un singolo punto, spesso più comodo del rapporto incrementale.

::: proposition prop:mvt-derivative-limit (Il limite della derivata)
Sia $f$ continua su $[c, c + \delta)$ e derivabile su $(c, c + \delta)$. Se $f'(x) \to L$ per $x \to c^+$, allora la derivata destra $f'_+(c)$ esiste ed è uguale a $L$. Lo stesso vale da sinistra.
:::

::: proof
Per $0 < h < \delta$, il @thm:mean-value su $[c, c + h]$ fornisce un punto $\xi_h \in (c, c + h)$ tale che
$$ \frac{f(c + h) - f(c)}{h} = f'(\xi_h) . $$
Sia $\varepsilon > 0$, e scegliamo $\eta \in (0, \delta)$ tale che $|f'(x) - L| < \varepsilon$ per $c < x < c + \eta$. Per $0 < h < \eta$ il punto $\xi_h$ appartiene a $(c, c + \eta)$, quindi il rapporto differisce da $L$ per meno di $\varepsilon$. Il rapporto tende dunque a $L$ per $h \to 0^+$.
:::

Ad esempio, sia $f(x) = x^2$ per $x \le 1$ e $f(x) = 2x - 1$ per $x > 1$. Questa $f$ è continua in 1, e $f'(x)$ tende a 2 da entrambi i lati. Quindi $f'(1) = 2$, senza calcolare il rapporto incrementale. Le due proposizioni insieme dicono quali discontinuità può avere una derivata.

::: corollary cor:mvt-no-jump (Le derivate non hanno salti)
Sia $f$ derivabile su un intervallo aperto $I$ e sia $c \in I$. Se $f'$ ha limite $L$ da destra in $c$, allora $L = f'(c)$, e lo stesso vale da sinistra. Quindi $f'$ non ha salti né discontinuità eliminabili in $I$.
:::

::: proof
Per la @prop:mvt-derivative-limit la derivata destra di $f$ in $c$ è $L$. Poiché $f$ è derivabile in $c$, la sua derivata destra è $f'(c)$. Quindi $L = f'(c)$.
:::

Quindi la funzione gradino $H$ del Capitolo 5 non è la derivata di alcuna funzione su $\mathbb{R}$: $H$ ha un salto in 0. Le uniche discontinuità di una derivata sono quelle in cui non esiste un limite unilaterale, come per $k'$ in 0. Per $k$, il Capitolo 16 dà $k'(x) = 2x \sin(1/x) - \cos(1/x)$ per $x \ne 0$, che oscilla tra valori vicini a $-1$ e $1$ per $x \to 0$. Per il teorema di Darboux, $k'$ assume ogni valore compreso tra $-1$ e $1$ in ogni intervallo $(0, \delta)$.

::: check chk:mvt-darboux
1. Esiste una funzione $f$ su $\mathbb{R}$ tale che $f'(x) = 0$ per $x < 0$ e $f'(x) = 1$ per $x \ge 0$?
2. Sia $f(x) = |x|^3$. Usa la @prop:mvt-derivative-limit per trovare $f'(0)$.
3. Sia $f$ derivabile su $\mathbb{R}$ con $f'(0) = -1$ e $f'(2) = 3$. Dimostra che esiste un $c \in (0, 2)$ tale che $f'(c) = 0$.
:::
