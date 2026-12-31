---
title: Varietà complete
source: content/G8-riemannian-geometry/06-hopf-rinow-theorem/02-hori-complete.md
source_hash: "8a118ada"
translator: agent
reviewed_by: ""
---

Per $v \in T_pM$ sia $\gamma_v$ la geodetica con $\gamma_v'(0) = v$ sul suo intervallo più grande (@thm:rgeo-geodesic-flow).

::: definition def:hori-complete (Varietà geodeticamente completa)
Una **varietà geodeticamente completa** è una varietà riemanniana $M$ sulla quale ogni geodetica è definita per tutti i tempi: per ogni $v \in TM$ la curva $\gamma_v$ è definita su $\mathbb{R}$. In questo caso diciamo anche che $M$, o la sua metrica, è completa.
:::

Equivalentemente, $\exp_p$ è definita su tutto $T_pM$ per ogni $p \in M$. Non chiediamo che $M$ sia connessa. È completa esattamente quando ognuna delle sue componenti lo è.

Gli spazi $\mathbb{R}^n$, $S^n$ e $\mathbb{H}^n$ sono completi, poiché la @prop:rgeo-model-geodesics dà tutte le loro geodetiche. Ogni varietà riemanniana compatta è completa per il @thm:rgeo-geodesic-flow.

L'aggettivo completo riguarda la metrica, non la varietà.

::: example ex:hori-powers (Le metriche con una potenza di $y$)
Su $H = \{(x, y) \in \mathbb{R}^2 : y > 0\}$ prendi $g_a = (dx^2 + dy^2)/y^{2a}$ con $a \in \mathbb{R}$. Affermiamo che $g_a$ è completa esattamente per $a = 1$.

Per $a = 1$ questo è il piano iperbolico, che è completo. Sia $a \ne 1$. La riflessione $x \mapsto 2x_0 - x$ è un'isometria e fissa la retta $x = x_0$. Per la @prop:rgeo-fixed-set questa retta è una geodetica quando il suo parametro ha velocità costante. La sua lunghezza dall'altezza $y_1$ a $y_2 > y_1$ è
$$ \int_{y_1}^{y_2} \frac{dy}{y^a} = \frac{y_2^{1 - a} - y_1^{1 - a}}{1 - a} . $$ {#eq:hori-power-length}
Se $a < 1$, questo ha un limite finito per $y_1 \to 0$. La geodetica di velocità unitaria che scende raggiunge l'estremo $y = 0$ dopo un tempo finito e lì si ferma. Se $a > 1$, c'è un limite finito per $y_2 \to \infty$, e la geodetica che sale si ferma dopo un tempo finito. In tutti e due i casi $g_a$ non è completa.

Per $a = 1$ la lunghezza è $\log(y_2/y_1)$ e tutti e due i limiti sono infiniti.
:::

L'esempio successivo è un cono. Per l'@ex:rmet-cone la metrica $dr^2 + a^2 r^2 \, d\theta^2$ con $0 < a < 1$ e $r > 0$ è la metrica piatta di un cono in $\mathbb{R}^3$ privato del vertice. Le rette sul cono sono geodetiche e raggiungono il vertice dopo un tempo finito.

Il piano privato di un punto è un sottoinsieme aperto del piano. Potresti pensare che ogni varietà incompleta sia una parte di una varietà più grande. Il cono mostra che questo è sbagliato.

::: proposition prop:hori-extension (Varietà complete e varietà più grandi)
1. Sia $M$ completa e non vuota. Allora $M$ non è isometrica a un sottoinsieme aperto $U \ne N$ di una varietà riemanniana connessa $N$.
2. Nemmeno il cono privato del vertice, $0 < a < 1$, è isometrico a un sottoinsieme di questo tipo, benché non sia completo.
:::

::: proof
Per 1, supponi che $M = U$ sia aperto in $N$ e $U \ne N$. Poiché $N$ è connessa, esiste un punto $q \in N \setminus U$ nella chiusura di $U$. Per il @lem:rgeo-uniformly-normal esiste un punto $x \in U$ vicino a $q$ e una geodetica $c \colon [0, 1] \to N$ da $x$ a $q$. In $M$ la geodetica con velocità $c'(0)$ è definita per tutti i tempi. Per l'unicità coincide con $c$, quindi $c(1) = q \in U$. Questa è una contraddizione.

Per 2, sia $M$ il cono, aperto in una varietà connessa $N \ne M$. Come prima esiste una geodetica $c \colon [0, 1] \to N$ da un punto di $M$ a un punto fuori da $M$. Sia $t_1$ il primo istante tale che $q = c(t_1) \notin M$. Su $[0, t_1)$ la curva ha lunghezza finita, e $|dr(c')| \le |c'|$. Quindi $r(c(t))$ ha un limite $r_1 \ge 0$ per $t \to t_1$. Se $r_1 > 0$, allora $c(t)$ resta in un compatto $\{r_1/2 \le r \le 2r_1\}$ di $M$, quindi $q \in M$, una contraddizione. Quindi $r_1 = 0$.

La circonferenza per $c(t)$ attorno al vertice ha lunghezza $2\pi a \, r(c(t)) \to 0$. Quindi per $t \to t_1$ questi lacci stanno in una carta di $N$ attorno a $q$, e le loro lunghezze tendono a $0$. L'equazione del trasporto parallelo in questa carta mostra che il trasporto attorno ai lacci tende all'identità. Ma sul cono il trasporto attorno a ogni circonferenza è una rotazione di angolo $2\pi a$, come mostra la @fig:lcc-cone per $a = \frac{1}{2}$. Non dipende da $r$ e non è l'identità per $0 < a < 1$. Questa è una contraddizione.
:::

::: check chk:hori-complete
1. Il disco aperto con la metrica del piano è completo? E con la metrica del modello del disco di $\mathbb{H}^2$?
2. Per quali $a$ la metrica $dr^2 + a^2 r^2 \, d\theta^2$ su $r > 0$ dà una superficie isometrica a un sottoinsieme aperto proprio del piano?
3. Sia $M$ completa e togli un punto da $M$. Il resto può essere completo con la stessa metrica?
:::
