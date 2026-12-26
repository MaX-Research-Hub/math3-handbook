---
title: Il teorema di Cauchy in un disco
source: content/N5-complex-analysis/03-cauchy-theorem/05-cint-disc.md
source_hash: "1aa7f040"
translator: agent
reviewed_by: ""
---

Il teorema di Goursat e la costruzione delle primitive nella @sec:cint-primitives si combinano. Su un insieme [[star-shaped|stellato]] rispetto a un punto, gli integrali lungo i triangoli con un vertice in tale punto si annullano, e quindi esiste una primitiva. Questo dà il teorema di Cauchy per dischi, semipiani, insiemi convessi e altri insiemi stellati.

## Il teorema

::: theorem thm:cint-cauchy-disc (Teorema di Cauchy per insiemi stellati)
Sia $U$ un insieme aperto stellato rispetto a un punto $c$, per esempio un disco o un aperto convesso. Sia $f$ olomorfa su $U$, oppure continua su $U$ e olomorfa su $U \setminus \{p\}$ per un punto $p$. Allora $f$ ammette una primitiva su $U$, e
$$ \oint_\gamma f(z) \, dz = 0 $$ {#eq:cint-cauchy}
per ogni curva chiusa liscia a tratti $\gamma$ in $U$.
:::

::: proof
Sia $T \subseteq U$ un triangolo con un vertice in $c$. Per il @thm:cint-goursat, in una delle sue due forme, $\oint_{\partial T} f = 0$. Allora il @cor:cint-primitive-star dà la primitiva $F(z) = \int_{[c, z]} f(w) \, dw$. Da qui l'@eq:cint-cauchy segue dal @thm:cint-primitive-integral.
:::

::: lean thm:cint-cauchy-disc
:::

Questo è il **teorema di Cauchy** nella sua prima forma. La @fig:cint-star mostra un insieme stellato e i segmenti dal suo centro che definiscono la primitiva. Un disco è stellato rispetto al suo centro, e un insieme convesso rispetto a ciascuno dei suoi punti.

::: figure fig:cint-star {fig=n5-cint-star width=0.45}
Un insieme stellato rispetto al punto $c$ ma non convesso. Il bordo è la curva $r = 1 + 0.35 \cos 5\theta$ rispetto a $c$, con $r$ compreso tra $0.65$ e $1.35$. Ciascun segmento da $c$ a un punto dell'insieme sta nell'insieme, e la primitiva in $z$ è l'integrale lungo $[c, z]$.
:::

Il piano tagliato $\mathbb{C} \setminus (-\infty, 0]$ è stellato rispetto a ogni numero reale positivo. Il disco privato del centro $0 < |z| < 1$ non è stellato rispetto ad alcun punto, poiché il segmento da $c$ a $-c$ passa per $0$. La funzione $1/z$ mostra che il teorema non vale lì.

::: example ex:cint-cauchy-examples (Primi usi)
La funzione $1/z$ è olomorfa sul disco $D(2, \frac32)$, che contiene la circonferenza $C(2, 1)$. Quindi $\oint_{C(2, 1)} dz/z = 0$. La funzione $f(z) = \frac{\sin z}{z}$ per $z \ne 0$, con $f(0) = 1$, è continua su $\mathbb{C}$ e olomorfa su $\mathbb{C} \setminus \{0\}$. Per la seconda forma del teorema, anche il suo integrale lungo ogni curva chiusa è $0$.
:::

## Una dimostrazione con il teorema di Green

La dimostrazione originale di Cauchy del 1846 usava il teorema di Green. Richiede una derivata continua, che alla dimostrazione di Goursat non serve. In cambio vale per ogni regione alla quale si applica il teorema di Green, stellata o no. Con le [[wirtinger-derivatives|derivate di Wirtinger]], qui $\frac{\partial f}{\partial \bar z} = \frac12 \big( \frac{\partial f}{\partial x} + i \frac{\partial f}{\partial y} \big)$ della @def:hol-wirtinger, si presenta come segue.

::: proposition prop:cint-green (Teorema di Cauchy mediante il teorema di Green)
Sia $D$ una regione limitata il cui bordo $\partial D$ consta di un numero finito di curve chiuse lisce a tratti, orientate come nel @thm:green-general. Sia $f$ con derivate parziali continue su un aperto che contiene $D$ e $\partial D$. Allora
$$ \oint_{\partial D} f(z) \, dz = 2i \iint_D \frac{\partial f}{\partial \bar z} \, dA . $$ {#eq:cint-green}
Se $f$ è olomorfa, l'integrale è $0$.
:::

::: proof
Scrivi $f = u + iv$. Per l'@eq:cint-real-parts e il teorema di Green,
$$ \oint_{\partial D} f \, dz = \iint_D \big( -v_x - u_y \big) \, dA + i \iint_D \big( u_x - v_y \big) \, dA . $$
La funzione integranda a destra è $i(u_x - v_y) - (v_x + u_y) = i \big( (u_x + i v_x) + i (u_y + i v_y) \big) = i (f_x + i f_y)$. Questo vale $2i \, \partial f / \partial \bar z$. Per una funzione olomorfa $f$ valgono le equazioni di Cauchy-Riemann $u_x = v_y$ e $u_y = -v_x$ (@thm:hol-cauchy-riemann), quindi $\partial f / \partial \bar z = 0$.
:::

::: lean prop:cint-green
:::

Per $f(z) = \bar z$ si ha $\partial f / \partial \bar z = 1$, e l'@eq:cint-green dà $\oint_{\partial D} \bar z \, dz = 2i \operatorname{area}(D)$. Per il disco unitario questo è il valore $2\pi i$ dell'@ex:cint-path-dependence.

Il Capitolo 4 dimostra che ogni funzione olomorfa ha una derivata continua, quindi alla fine l'ipotesi della @prop:cint-green non costa nulla. Ma quella dimostrazione si fonda sul @thm:cint-cauchy-disc, e quindi sul teorema di Goursat.

::: check chk:cint-disc
1. L'insieme $\{ z : |z| < 2 \} \setminus [1, 2)$ è stellato? Rispetto a quali punti?
2. Calcola $\oint_{C(0, 3)} (z^4 + e^z) \, dz$ e $\oint_{C(3, 1)} \frac{dz}{z^2 + 1}$.
3. Usa l'@eq:cint-green per calcolare $\oint_{C(0, 1)} z \bar z^2 \, dz$.
:::
