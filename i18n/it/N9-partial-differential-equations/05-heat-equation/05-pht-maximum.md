---
title: Il principio del massimo
source: content/N9-partial-differential-equations/05-heat-equation/05-pht-maximum.md
source_hash: "1a47f49f"
translator: agent
reviewed_by: ""
---

## Dove si trova il valore massimo

Una piastra ha forma $U$. Sul bordo e all'istante iniziale la sua temperatura è al più $M$, e non c'è una sorgente di calore. Un punto interno può diventare più caldo di $M$? No: in un punto interno di temperatura massima, $\Delta u \le 0$, quindi la temperatura non cresce lì. Per rendere preciso questo ragionamento, bisogna distinguere la parte del bordo in cui i dati sono assegnati, nello spazio e nel tempo.

::: definition def:pht-cylinder (Cilindro spazio-temporale)
Sia $U \subset \mathbb{R}^n$ aperto e limitato, e sia $T > 0$. Il **cilindro spazio-temporale** su $U$ è l'insieme $U_T = U \times (0, T]$. La sua chiusura è $\overline U \times [0, T]$.
:::

::: lean def:pht-cylinder
:::

::: definition def:pht-parabolic-boundary (Bordo parabolico)
Il **bordo parabolico** di $U_T$ è
$$ \Gamma_T = \overline{U_T} \setminus U_T = \big( \overline U \times \{0\} \big) \cup \big( \partial U \times [0, T] \big) . $$ {#eq:pht-parabolic-boundary}
:::

::: lean def:pht-parabolic-boundary
:::

La faccia superiore $U \times \{T\}$ appartiene a $U_T$: all'ultimo istante l'equazione vale ancora (@fig:pht-boundary).

::: figure fig:pht-boundary {fig=n9-pht-boundary width=0.7}
Il cilindro spazio-temporale $U_T$ sull'intervallo $U = (0, 1)$, con $T = 1$. Il bordo parabolico $\Gamma_T$ è la linea spessa: il fondo e i due lati. La faccia superiore aperta, tratteggiata, appartiene a $U_T$. In un punto di valore massimo $P$ interno al cilindro vale $u_t = 0$, mentre in un punto di valore massimo $Q$ sulla faccia superiore vale $u_t \ge 0$.
:::

::: theorem thm:pht-maximum (Principio del massimo debole) {lean="none: Mathlib has no weak maximum principle for the heat equation on a cylinder"}
Sia $U$ limitato e aperto, e sia $u$ continua su $\overline{U_T}$. Supponi che $u_t$, $u_{x_i}$ e $u_{x_i x_j}$ esistano e siano continue su $U_T$, dove $u_t$ sulla faccia superiore $t = T$ è la derivata a sinistra. Se $u_t \le \Delta u$ su $U_T$, allora
$$ \max_{\overline{U_T}} u = \max_{\Gamma_T} u . $$ {#eq:pht-maximum}
Se $u_t \ge \Delta u$, vale lo stesso con il minimo al posto del massimo.
:::

::: proof
Entrambi i massimi esistono, poiché $\overline{U_T}$ e $\Gamma_T$ sono compatti. Il piano: rendere stretta la disuguaglianza con una piccola modifica di $u$, guardare un punto di massimo e annullare la modifica.

Sia $\varepsilon > 0$ e $v(x, t) = u(x, t) - \varepsilon t$. Allora $v_t - \Delta v = u_t - \Delta u - \varepsilon < 0$ su $U_T$. Supponi che $v$ raggiunga il suo massimo su $\overline{U_T}$ in un punto $(x_0, t_0) \in U_T$. La funzione $v(\cdot, t_0)$ ha un massimo sull'aperto $U$ in $x_0$, quindi ogni $v_{x_i x_i}(x_0, t_0) \le 0$ e $\Delta v(x_0, t_0) \le 0$. Per $t < t_0$ vale $v(x_0, t) \le v(x_0, t_0)$, quindi i rapporti incrementali a sinistra sono $\ge 0$ e $v_t(x_0, t_0) \ge 0$. Insieme, in questo punto $v_t - \Delta v \ge 0$, e questo è assurdo.

Quindi $v$ raggiunge il suo massimo su $\Gamma_T$. Su $\overline{U_T}$ ottieni $u \le v + \varepsilon T \le \max_{\Gamma_T} v + \varepsilon T \le \max_{\Gamma_T} u + \varepsilon T$. Passando al limite per $\varepsilon \to 0$ si ottiene la disuguaglianza $\le$ nell'@eq:pht-maximum, mentre $\ge$ è ovvia. Per il minimo usa $-u$.
:::

::: corollary cor:pht-uniqueness-bounded (Unicità e stabilità su un insieme limitato) {lean="none: needs the weak maximum principle for the heat equation, which Mathlib does not have"}
Siano $u_1, u_2$ con la regolarità del @thm:pht-maximum. Supponi che $\partial_t u_i = \Delta u_i + f_i$ su $U_T$ e che $u_i = g_i$ su $\Gamma_T$, con $|f_1 - f_2| \le F$.

1. $\displaystyle \max_{\overline{U_T}} |u_1 - u_2| \le \max_{\Gamma_T} |g_1 - g_2| + T F$.
2. Se $f_1 = f_2$ e $g_1 = g_2$, allora $u_1 = u_2$.
3. Se $f_1 \le f_2$ e $g_1 \le g_2$, allora $u_1 \le u_2$.
:::

::: proof
Sia $w = u_1 - u_2$, quindi $w_t - \Delta w = f_1 - f_2$. La funzione $w - Ft$ soddisfa $(w - Ft)_t - \Delta (w - Ft) \le 0$. Per il teorema $w - Ft \le \max_{\Gamma_T} (w - Ft) \le \max_{\Gamma_T} |g_1 - g_2|$, quindi $w \le \max_{\Gamma_T} |g_1 - g_2| + TF$. Lo stesso vale per $-w$, e questo dà la parte 1. La parte 2 è il caso $F = 0$ con dati uguali. Nella parte 3, $w_t \le \Delta w$ e $w \le 0$ su $\Gamma_T$, quindi $w \le 0$ ovunque.
:::

L'esistenza di una soluzione per un $U$ generale richiede altri strumenti, che arrivano nel Capitolo 7. Grazie alla parte 3 possiamo confrontare una soluzione ignota con una che conosciamo.

::: example ex:pht-rod (Una barra con due estremità fredde)
Una barra $0 < x < 1$ ha dato iniziale $g$ con $0 \le g \le M$ e $g(0) = g(1) = 0$, e le sue estremità restano a $0$. Quanto rapidamente si raffredda? La funzione
$$ w(x, t) = \sqrt2 \, M e^{-\pi^2 t/4} \cos\Big( \frac\pi2 \Big( x - \frac12 \Big) \Big) $$
risolve $w_t = w_{xx}$. Su $[0, 1]$ l'angolo è al più $\frac\pi4$, quindi il coseno è almeno $\frac{1}{\sqrt2}$. Quindi $w \ge M \ge g$ per $t = 0$, e $w \ge 0$ alle estremità. Per la parte 3, $0 \le u \le w \le \sqrt2 \, M e^{-\pi^2 t/4}$ per ogni soluzione $u$. Con $M = 1$, la barra è più fredda di $0.01$ ovunque per $t \ge 2.01$, e non abbiamo dovuto risolvere l'equazione.

Il raffreddamento vero è più rapido. Il dato iniziale $\sin \pi x$ dà $e^{-\pi^2 t} \sin \pi x$, con l'esponente $\pi^2$ al posto di $\frac{\pi^2}{4}$. Una funzione di confronto più lenta è stato il prezzo da pagare per un valore positivo alle estremità.
:::

## La forma forte

La forma forte dice che cosa succede quando il valore massimo viene raggiunto anche all'interno. Lo enunciamo senza dimostrazione. Una dimostrazione si trova in [@evans2010, Sezione 2.3], insieme alla proprietà del valor medio dell'@exr:pht-mean-value.

*Principio del massimo forte.* Sia $U$ limitato, aperto e connesso, sia $u$ come nel @thm:pht-maximum e sia $u_t = \Delta u$ su $U_T$. Se $u$ raggiunge il suo massimo su $\overline{U_T}$ in un punto $(x_0, t_0) \in U_T$, allora $u$ è costante su $\overline U \times [0, t_0]$.

Una funzione armonica con un massimo interno è costante (@thm:plp-strong-maximum). Qui $u$ è costante solo fino al tempo $t_0$, poiché la temperatura sul bordo può diminuire in seguito. Louis Nirenberg dimostrò l'enunciato nel 1953 per una classe ampia di equazioni paraboliche [@nirenberg1953].

::: check chk:pht-maximum
1. La funzione $u(x, t) = 1 - x^2 - 2t$ risolve $u_t = u_{xx}$. Trova il suo massimo e il suo minimo su $[-1, 1] \times [0, 1]$, e i punti di $\Gamma_T$ in cui vengono raggiunti.
2. Supponi che $u$ sia continua su $\overline{U_T}$, ma che $u_t = \Delta u$ valga solo per $0 < t < T$. L'@eq:pht-maximum è ancora vera?
3. Sia $u_t = u_{xx} + 1$ su $(0, 1) \times (0, T]$ con $u = 0$ su $\Gamma_T$. Dimostra che $u \le \frac{x(1 - x)}{2}$ per ogni $t$.
:::
