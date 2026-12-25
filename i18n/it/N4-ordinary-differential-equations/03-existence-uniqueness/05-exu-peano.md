---
title: Quando l'unicità fallisce
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/05-exu-peano.md
source_hash: "ee0938f2"
translator: agent
reviewed_by: ""
---

La condizione di Lipschitz dava insieme esistenza e unicità. Le due parti richiedono condizioni diverse. Il teorema di Peano di N3 dà una soluzione per ogni secondo membro continuo, e questa sezione mostra che la continuità non garantisce l'unicità. Poi dimostriamo il teorema di Osgood, che dà l'unicità sotto una condizione più debole di quella di Lipschitz.

## Esistenza senza condizione di Lipschitz

In N3 il teorema di Peano dava una soluzione di $y' = f(t, y)$, $y(a) = y_0$ su $[a, a + h]$ per ogni $f$ continua su un rettangolo, con $h = \min(\alpha, r/M)$ come nel teorema di Picard e Lindelöf (@thm:asc-peano). La dimostrazione prendeva un limite di poligoni di Eulero per il teorema di Arzelà e Ascoli. Funziona senza modifiche per sistemi su un rettangolo $[a, a + \alpha] \times \bar B(\mathbf{x}_0, r)$. I poligoni hanno velocità al massimo $M$, formano una famiglia limitata ed equicontinua di applicazioni in $\mathbb{R}^n$, e una sottosuccessione converge uniformemente a una soluzione. La riflessione del @thm:exu-picard-lindelof dà il lato sinistro. Quindi per $\mathbf{f}$ continua su un insieme aperto $U$ c'è una soluzione per ogni punto di $U$.

Il teorema non dice quali poligoni convergono, solo che lo fa una certa sottosuccessione. Quando ci sono più soluzioni, sottosuccessioni diverse possono scegliere soluzioni diverse.

## Molte soluzioni

::: example ex:exu-cube-root (L'equazione $y' = 3y^{2/3}$)
Il secondo membro $f(t, y) = 3y^{2/3} = 3 (y^2)^{1/3}$ è continuo su $\mathbb{R}^2$, ed è localmente lipschitziano su ciascuno dei semipiani $y > 0$ e $y < 0$, per la @prop:exu-c1-lipschitz. Non è localmente lipschitziano vicino a $y = 0$. Per il punto $(0, 0)$ passano le soluzioni $y = 0$ e $y = t^3$. Per ogni $a \le 0 \le b$ la funzione
$$ y(t) = \begin{cases} (t - a)^3 & t < a , \\ 0 & a \le t \le b , \\ (t - b)^3 & t > b \end{cases} $$
è anch'essa una soluzione su $\mathbb{R}$: su ciascuna delle tre parti risolve l'equazione, e in $a$ e $b$ le parti si incontrano con valore $0$ e derivata $0$. I casi $a = -\infty$ e $b = \infty$, con una parte mancante, danno ancora più soluzioni. Quindi ci sono infinite soluzioni per $(0, 0)$, ciascuna su tutto $\mathbb{R}$.
:::

La @fig:exu-nonunique mostra le soluzioni per $(0, 0)$. Riempiono la regione tra l'asse $y = 0$ e la cubica $y = t^3$: ogni punto di questa regione sta su una di esse. Un punto $(t_1, y_1)$ con $y_1 \ne 0$ ha una soluzione unica vicino a $t_1$, per il @thm:exu-picard-lindelof su un semipiano. L'unicità fallisce solo dove le soluzioni toccano la retta $y = 0$, e lì possono attendere qualsiasi tempo prima di lasciarla.

::: figure fig:exu-nonunique {fig=n4-exu-nonunique width=0.75}
Soluzioni di $y' = 3y^{2/3}$ per $(0, 0)$. Ognuna resta sull'asse $y = 0$ per un tratto, su un intervallo $[a, b]$ con $a \le 0 \le b$, e lo abbandona lungo una cubica traslata $(t - b)^3$ a destra e $(t - a)^3$ a sinistra. La curva in evidenza è $y = t^3$, con $a = b = 0$. Ciascun punto della regione colorata tra l'asse e la cubica appartiene a una soluzione per l'origine.
:::

::: pitfall pit:exu-numerics-nonunique (Un programma sceglie una soluzione)
Il metodo di Eulero per $y' = 3y^{2/3}$ con $y(0) = 0$ dà $y_k = 0$ per ogni $k$, poiché $f(t, 0) = 0$. Lo stesso vale per ogni metodo di Runge-Kutta. Il programma restituisce una soluzione e non dà alcun segno che ne esistano altre. Un errore di arrotondamento di $10^{-16}$ nel valore iniziale dà la soluzione $(t + 10^{-16/3})^3$, che lascia l'asse immediatamente. Un programma non può decidere una questione di unicità. Solo l'analisi di $f$ può farlo.
:::

## Condizione di Osgood

La condizione di Lipschitz limita $\lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert$ con una funzione lineare della distanza. Per $y' = 3y^{2/3}$ la maggiorazione vicino a $0$ è $3|y - z|^{2/3}$, molto più grande di una funzione lineare per distanze piccole. Osgood trovò il confine esatto tra i due casi: è una proprietà dell'integrale di $1/\omega$ vicino a $0$.

::: definition def:exu-osgood-condition (Condizione di Osgood)
Sia $\omega \colon [0, \infty) \to [0, \infty)$ continua e crescente, con $\omega(0) = 0$, $\omega(r) > 0$ per $r > 0$, e
$$ \int_0^{1} \frac{dr}{\omega(r)} = \infty . $$ {#eq:exu-osgood-integral}
L'applicazione $\mathbf{f} \colon U \to \mathbb{R}^n$ soddisfa la **condizione di Osgood** con modulo $\omega$ se
$$ \lVert \mathbf{f}(t, \mathbf{x}) - \mathbf{f}(t, \mathbf{y}) \rVert \le \omega(\lVert \mathbf{x} - \mathbf{y} \rVert) \qquad \text{for all } (t, \mathbf{x}), (t, \mathbf{y}) \in U . $$
:::

::: lean def:exu-osgood-condition
:::

La condizione di Lipschitz è il caso $\omega(r) = Lr$, dove l'integrale è $\int_0^1 dr/(Lr) = \infty$. Il modulo $\omega(r) = r \log(1/r)$ per $0 < r \le e^{-1}$, prolungato con la costante $e^{-1}$ per $r > e^{-1}$, soddisfa anch'esso l'@eq:exu-osgood-integral, poiché $\int_\varepsilon^{1/e} dr/(r \log(1/r)) = \log \log(1/\varepsilon)$. Il modulo $\omega(r) = 3r^{2/3}$ dell'esempio non lo soddisfa: $\int_0^1 dr/(3r^{2/3}) = 1$. La @fig:exu-osgood confronta i tre integrali.

::: figure fig:exu-osgood {fig=n4-exu-osgood width=0.75}
L'integrale $G(\varepsilon) = \int_\varepsilon^{1/e} dr/\omega(r)$ in funzione di $\log_{10}(1/\varepsilon)$ per tre moduli. Per $\omega(r) = r$ cresce linearmente. Per $\omega(r) = r \log(1/r)$ cresce come $\log \log (1/\varepsilon)$, lentamente ma senza limite: la curva in evidenza. Per $\omega(r) = 3r^{2/3}$ resta sotto $e^{-1/3} \approx 0.72$ (tratteggiata). I primi due moduli danno l'unicità, il terzo no.
:::

::: theorem thm:exu-osgood (Teorema di unicità di Osgood)
Sia $\mathbf{f}$ continua su $U$, e supponiamo che soddisfi la condizione di Osgood con un modulo $\omega$. Siano $\mathbf{x}$ e $\mathbf{y}$ soluzioni dell'@eq:exu-system su un intervallo $J$, con $\mathbf{x}(t_0) = \mathbf{y}(t_0)$ per un $t_0 \in J$. Allora $\mathbf{x} = \mathbf{y}$ su $J$.
:::

::: proof
Sia $u(t) = \lVert \mathbf{x}(t) - \mathbf{y}(t) \rVert$. Mostriamo che $u = 0$ per $t > t_0$; la riflessione $t \mapsto 2t_0 - t$ fornisce l'altro lato, poiché il campo riflesso soddisfa la stessa condizione. Supponiamo che $u(t_1) > 0$ per un certo $t_1 > t_0$ in $J$. Le equazioni integrali danno, per $t_0 \le t \le t_1$,
$$ u(t) \le \int_{t_0}^t \omega(u(s)) \, ds . $$
Per $\varepsilon > 0$ sia $U_\varepsilon(t) = \varepsilon + \int_{t_0}^t \omega(u(s)) \, ds$. Allora $U_\varepsilon$ è di classe $C^1$ con $U_\varepsilon \ge \varepsilon > 0$, e $u < U_\varepsilon$. Poiché $\omega$ è crescente, $U_\varepsilon' = \omega(u) \le \omega(U_\varepsilon)$.

Sia $G(r) = \int_r^1 ds/\omega(s)$ per $r > 0$. È una funzione $C^1$ decrescente con $G' = -1/\omega$, e $G(r) \to \infty$ per $r \to 0$ per l'@eq:exu-osgood-integral. Per la regola della catena,
$$ \frac{d}{dt} G(U_\varepsilon(t)) = -\frac{U_\varepsilon'(t)}{\omega(U_\varepsilon(t))} \ge -1 , $$
quindi $G(U_\varepsilon(t_1)) \ge G(\varepsilon) - (t_1 - t_0)$. Ora $U_\varepsilon(t_1) > u(t_1)$ e $G$ è decrescente, quindi $G(u(t_1)) \ge G(U_\varepsilon(t_1)) \ge G(\varepsilon) - (t_1 - t_0)$. Facciamo tendere $\varepsilon \to 0$: il membro di destra tende a $\infty$, ma quello di sinistra è un numero fisso. Questa è una contraddizione, quindi $u = 0$.
:::

La dimostrazione è quella della disuguaglianza di Grönwall con $\omega$ al posto della funzione lineare $Lu$. Per il caso di Lipschitz $\omega(r) = Lr$ la funzione $G$ è $-\log(r)/L$, e la disuguaglianza $G(U_\varepsilon(t_1)) \ge G(\varepsilon) - (t_1 - t_0)$ dice $U_\varepsilon(t_1) \le \varepsilon e^{L(t_1 - t_0)}$, che è la maggiorazione di Grönwall con $C = \varepsilon$.

La funzione $f(y) = -y \log|y|$, con $f(0) = 0$, non soddisfa alcuna condizione di Lipschitz vicino a $0$, poiché $f'(y) = -\log|y| - 1$ non è limitata. Su una striscia $|y| < \delta$ con $\delta$ piccolo soddisfa la condizione di Osgood con modulo $3r\log(1/r)$. Quindi il teorema dà l'unicità per $y' = -y\log|y|$, e l'@exr:exu-log-lipschitz dimostra la maggiorazione e trova le soluzioni.

::: check chk:exu-peano
1. Trova due soluzioni di $y' = \sqrt{|y|}$ con $y(0) = 0$.
2. $\omega(r) = r^2$ soddisfa l'@eq:exu-osgood-integral? Quali funzioni $\mathbf{f}$ soddisfano la condizione di Osgood con questo modulo?
3. Perché il metodo di Eulero e le vere soluzioni di $y' = 3y^{2/3}$, $y(0) = 1$ non mostrano il problema del @pit:exu-numerics-nonunique?
:::
