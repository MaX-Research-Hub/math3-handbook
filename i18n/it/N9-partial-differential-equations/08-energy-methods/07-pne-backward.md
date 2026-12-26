---
title: Indietro nel tempo
source: content/N9-partial-differential-equations/08-energy-methods/07-pne-backward.md
source_hash: "df3065a0"
translator: agent
reviewed_by: ""
---

Trovi un corpo con temperatura $0$ ovunque. La sua superficie è sempre stata tenuta a $0$. Un'ora fa il corpo poteva essere caldo? Il passato di un flusso di calore non dipende in modo continuo dal presente (@ex:pht-backward). Piccoli errori adesso sono grandi errori allora. Ma la domanda riguarda l'unicità, e qui la risposta è favorevole.

::: definition def:pne-backward (Unicità all'indietro)
Un problema di evoluzione ha **unicità all'indietro** se due sue soluzioni su $[0, T]$ che coincidono al tempo $T$ coincidono a tutti i tempi $0 \le t \le T$.
:::

::: lean def:pne-backward
:::

::: theorem thm:pne-backward (Unicità all'indietro per il calore) {lean="none: needs the log-convexity of the L2 norm along the heat flow on a bounded domain with the Green identity, which Mathlib does not have"}
Sia $U$ un insieme limitato con bordo regolare, sia $T > 0$ e siano $u_1$ e $u_2$ di classe $C^2$ su $\bar U \times [0, T]$. Sia $\partial_t u_1 - \Delta u_1 = \partial_t u_2 - \Delta u_2$ in $U \times [0, T]$ e sia $u_1 = u_2$ su $\partial U \times [0, T]$. Se $u_1 = u_2$ per $t = T$, allora $u_1 = u_2$ su $\bar U \times [0, T]$.
:::

::: proof
Il piano: per la differenza $w = u_1 - u_2$ poniamo $y(t) = \int_U w(x, t)^2 \, dx$. Mostriamo che $\log y$ è convessa dove $y > 0$. Una funzione convessa non può scendere a $-\infty$ in tempo finito.

*Passo 1: due derivate.* Vale $w_t = \Delta w$ in $U$ e $w = 0$ su $\partial U$ per ogni $t$, quindi anche $w_t = 0$ su $\partial U$. Per l'@eq:pne-heat-energy
$$ y' = 2 \int_U w \, \Delta w \, dx = -2 \int_U |\nabla w|^2 \, dx . $$ {#eq:pne-first-derivative}
La funzione $w$ è di classe $C^2$ su $\bar U \times [0, T]$, quindi l'ultimo integrale ha una derivata continua, e per l'@eq:pne-by-ut vale
$$ y'' = 4 \int_U w_t \, \Delta w \, dx = 4 \int_U (\Delta w)^2 \, dx . $$ {#eq:pne-second-derivative}

*Passo 2: convessità.* Per la prima espressione di $y'$ e per la disuguaglianza di Cauchy-Schwarz,
$$ (y')^2 = 4 \Big( \int_U w \, \Delta w \, dx \Big)^2 \le 4 \int_U w^2 \, dx \int_U (\Delta w)^2 \, dx = y \, y'' . $$ {#eq:pne-log-convex}
Quindi su ogni intervallo dove $y > 0$ la funzione $L = \log y$ ha $L'' = \frac{y y'' - (y')^2}{y^2} \ge 0$.

*Passo 3: il primo zero.* Supponi che $y(t_1) > 0$ per qualche $t_1 \in [0, T)$. L'insieme degli zeri di $y$ in $[t_1, T]$ è chiuso e contiene $T$. Sia $t_2 > t_1$ il suo elemento più piccolo. Su $[t_1, t_2)$ vale $y > 0$, quindi lì $L$ è convessa e sta sopra la propria tangente in $t_1$:
$$ \log y(t) \ge \log y(t_1) + \frac{y'(t_1)}{y(t_1)} (t - t_1) , \qquad t_1 \le t < t_2 . $$ {#eq:pne-tangent}
Per $t \to t_2$ il secondo membro ha un limite finito. Ma $y(t) \to y(t_2) = 0$, quindi il primo membro tende a $-\infty$. Questo è assurdo. Quindi $y = 0$ su $[0, T]$ e $w = 0$.
:::

La dimostrazione usa $\partial_\nu w$ sul bordo e $\nabla w_t$ in $U$, e per questo chiediamo la classe $C^2$ fino a $\partial U$ e fino a $t = 0$. Se la classe è data solo per $t > 0$, con continuità in $t = 0$, applica il teorema su $[\varepsilon, T]$.

La tangente dell'@eq:pne-tangent dice di più dell'unicità. Per l'@eq:pne-first-derivative la sua pendenza in $t_1 = 0$ è $-2Q$, dove $Q = D(w) / \lVert w \rVert^2$ è il quoziente di Rayleigh del dato iniziale. Quindi un flusso di calore non decade più in fretta di $e^{-Qt}$:
$$ e^{-Qt} \, \lVert w(\cdot, 0) \rVert \le \lVert w(\cdot, t) \rVert \le e^{-\lambda_1 t} \, \lVert w(\cdot, 0) \rVert . $$ {#eq:pne-two-sided}
Poiché $L' = -2 D(w)/\lVert w \rVert^2$ cresce, il quoziente di Rayleigh decresce nel tempo (@fig:pne-log-convex).

::: figure fig:pne-log-convex {fig=n9-pne-log-convex width=0.8}
Il logaritmo di $\lVert u(\cdot, t) \rVert$ per tre soluzioni dell'equazione del calore su $(0, 1)$ con valori $0$ agli estremi. Ogni dato iniziale ha norma $1$: $\sqrt2 \sin \pi x$, $\sqrt2 \sin 3\pi x$ e la miscela $\sqrt2 \, (0.1 \sin \pi x + \sqrt{0.99} \sin 3\pi x)$. Le pendenze delle rette sono $-\pi^2$ e $-9\pi^2$.
:::

La convessità mette anche $L$ sotto la sua corda da $t = 0$ a $t = T$, cioè
$$ \lVert w(\cdot, t) \rVert \le \lVert w(\cdot, 0) \rVert^{1 - t/T} \, \lVert w(\cdot, T) \rVert^{t/T} . $$ {#eq:pne-interpolation}
Supponi di conoscere una maggiorazione $\lVert w(\cdot, 0) \rVert \le M$ e di misurare il presente con un errore $\lVert w(\cdot, T) \rVert \le \delta$. Allora il passato al tempo $t > 0$ è noto con un errore al più $M^{1 - t/T} \delta^{t/T}$. Questa quantità tende a $0$ con $\delta$, ma lentamente per $t$ piccolo, e in $t = 0$ non dà niente. Quindi il problema all'indietro diventa stabile, in un senso debole, appena si sa quanto poteva essere caldo il corpo. Questo non contraddice l'@ex:pht-backward: un'onda corta che ora è piccola e allora era enorme viola la maggiorazione con $M$.

::: check chk:pne-backward
1. Sia $w = e^{-\pi^2 t} \sin \pi x$ su $(0, 1)$. Calcola $y$, $y'$ e $y''$, e verifica l'@eq:pne-log-convex.
2. La dimostrazione funziona con $\partial_\nu u_1 = \partial_\nu u_2$ al posto di $u_1 = u_2$ su $\partial U$?
3. Sia $M = 1$, $T = 1$ e $\delta = 10^{-6}$. Con quale precisione è noto il passato in $t = \frac12$ e in $t = \frac{1}{10}$?
:::
