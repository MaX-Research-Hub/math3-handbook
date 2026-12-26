---
title: Perché le derivate parziali non bastano
source: content/N2-multivariable-calculus/04-total-derivative/02-tot-not-enough.md
source_hash: "ebd325b1"
translator: agent
reviewed_by: ""
---

In N1 una funzione derivabile in un punto è continua in quel punto (@thm:differentiable-continuous) e il suo grafico ha una retta tangente in quel punto. Vorremmo la stessa cosa per una derivata in $\mathbb{R}^n$. Le derivate parziali non superano questo test.

::: example ex:tot-bad-function (Derivate parziali senza continuità)
Sia
$$ f(x, y) = \frac{xy}{x^2 + y^2} \quad \text{per } (x, y) \ne (0, 0) , \qquad f(0, 0) = 0 . $$ {#eq:tot-bad-function}
Su entrambi gli assi $f$ è nulla, quindi i rapporti incrementali dell'@eq:tot-partial nell'origine sono tutti nulli. Dunque $f_x(0, 0) = f_y(0, 0) = 0$.

Ora scriviamo un punto diverso dall'origine come $(r\cos\theta, r\sin\theta)$ con $r > 0$. Allora
$$ f(r\cos\theta, r\sin\theta) = \cos\theta \sin\theta = \tfrac{1}{2}\sin 2\theta . $$
Quindi $f$ è costante su ogni semiretta dall'origine e il suo valore dipende dall'angolo della semiretta. Sulla retta $y = x$ vale $1/2$, dunque $f(t, t) \to 1/2 \ne f(0, 0)$ quando $t \to 0$, e $f$ non è continua nell'origine. La @fig:tot-bad-function mostra il grafico.

Per un versore $\mathbf{u} = (\cos\theta, \sin\theta)$ e $t \ne 0$, il rapporto incrementale è $f(t\mathbf{u})/t = \sin(2\theta)/(2t)$. Non ha limite quando $\sin 2\theta \ne 0$. Quindi $f$ ha una derivata direzionale nell'origine solo lungo gli assi.
:::

::: figure fig:tot-bad-function {fig=n2-bad-function width=0.75}
Il grafico di $f(x, y) = xy/(x^2 + y^2)$ sul disco di raggio 1, disegnato con segmenti lungo 32 semirette dall'origine e con la curva sopra la circonferenza unitaria. Lungo ogni semiretta dall'origine il grafico è un segmento orizzontale all'altezza $\tfrac{1}{2}\sin 2\theta$. Le altezze variano da $-1/2$ a $1/2$, quindi vicino all'origine $f$ assume tutti i valori in $[-1/2, 1/2]$. Lungo gli assi l'altezza è 0, il che dà le derivate parziali 0.
:::

Le derivate parziali guardano $f$ solo lungo due rette per l'origine. Lungo rette diverse da queste $f$ può comportarsi in qualsiasi modo. È quindi naturale chiedere le derivate direzionali lungo tutte le rette. L'esempio successivo mostra che questo non basta ancora.

::: example ex:tot-all-directions (Tutte le derivate direzionali senza continuità)
Sia
$$ g(x, y) = \frac{x^2 y}{x^4 + y^2} \quad \text{per } (x, y) \ne (0, 0) , \qquad g(0, 0) = 0 . $$ {#eq:tot-all-directions}
Sia $\mathbf{u} = (u_1, u_2)$ un vettore. Se $u_2 = 0$, allora $g(t\mathbf{u}) = 0$ per ogni $t$, quindi $D_{\mathbf{u}} g(0, 0) = 0$. Se $u_2 \ne 0$, allora per $t \ne 0$
$$ \frac{g(t\mathbf{u}) - g(0, 0)}{t} = \frac{t^3 u_1^2 u_2}{t \, (t^4 u_1^4 + t^2 u_2^2)} = \frac{u_1^2 u_2}{t^2 u_1^4 + u_2^2} \to \frac{u_1^2}{u_2} \quad (t \to 0) . $$
Quindi $g$ ha una derivata direzionale nell'origine lungo ogni vettore. Su ogni retta per l'origine, $g$ è una funzione derivabile di una variabile.

Ma sulla parabola $y = x^2$ con $x \ne 0$ si ottiene $g(x, x^2) = x^4/(2x^4) = 1/2$. La parabola passa per l'origine, quindi $g$ non è continua lì. La parabola incontra ogni retta per l'origine nell'origine e al più in un altro punto, quindi nessuna retta si accorge del salto.
:::

L'applicazione $\mathbf{u} \mapsto D_{\mathbf{u}} g(0, 0)$ ha anch'essa un difetto. È $u_1^2/u_2$ per $u_2 \ne 0$, e questa non è una funzione lineare di $\mathbf{u}$. Per esempio, $D_{(1, 1)} g = 1$ e $D_{(0, 1)} g = 0$, mentre $D_{(1, 2)} g = 1/2$. Nella @sec:tot-derivative vedremo che una buona derivata fornisce una funzione lineare della direzione.

::: pitfall pit:tot-partials-not-enough (Le derivate parziali non danno la continuità)
Non concludere dall'esistenza delle derivate parziali in $\mathbf{a}$ che $f$ sia continua in $\mathbf{a}$. Non concludere nemmeno che $f(\mathbf{a} + \mathbf{h}) \approx f(\mathbf{a}) + \sum_i \partial_i f(\mathbf{a}) h_i$ per $\mathbf{h}$ piccolo. Per la funzione $f$ dell'@ex:tot-bad-function il secondo membro è 0 per ogni $\mathbf{h}$, mentre $f(t, t) = 1/2$ per ogni $t \ne 0$.
:::

Che cosa manca? Ogni derivata direzionale fornisce un'approssimazione lungo una sola retta, e la qualità dell'approssimazione può peggiorare su ogni nuova retta. Abbiamo bisogno di un'unica approssimazione che sia buona per tutti i vettori $\mathbf{h}$ piccoli contemporaneamente, qualunque sia la loro direzione.È la derivata totale della sezione successiva.

::: check chk:tot-not-enough
Per la funzione $g$ dell'@ex:tot-all-directions, calcola $D_{\mathbf{u}} g(0, 0)$ per $\mathbf{u} = (1, -1)$ e per $\mathbf{u} = (2, 1)$. La funzione $g$ è continua sulla retta $y = 0$?
:::
