---
title: Variazioni
source: content/C8-classical-mechanics/03-variational-principles/02-varp-first-variation.md
source_hash: "12aca439"
translator: agent
reviewed_by: ""
---

Una funzione su $\mathbb{R}^n$ ha derivate direzionali. Un funzionale ha come argomento una curva, e una direzione è allora un campo vettoriale lungo la curva. Questa sezione calcola questa derivata [@arnold1989, §12], [@gelfandfomin1963, Capitolo 1].

## Funzionali

::: definition def:varp-functional (Funzionale di una lagrangiana)
Sia $W \subseteq \mathbb{R}^n \times \mathbb{R}^n \times \mathbb{R}$ aperto. Sia $L(q, v, t)$ una funzione continua su $W$ con derivate parziali continue $L_{q^i}$ e $L_{v^i}$. Per una curva di classe $C^1$ $q \colon [a, b] \to \mathbb{R}^n$ con $(q(t), q'(t), t) \in W$ per ogni $t$, sia
$$ S(q) = \int_a^b L(q(t), q'(t), t) \, dt . $$ {#eq:varp-functional}
Chiamiamo $S$ il [funzionale]{.idx} della lagrangiana $L$, e chiamiamo ammissibili queste curve.
:::

::: lean def:varp-functional
:::

Scrivi $L_q = (L_{q^1}, \dots, L_{q^n})$ e $L_v = (L_{v^1}, \dots, L_{v^n})$, e $L_q \cdot h = \sum_i L_{q^i} h^i$. Come nel Capitolo 2, $q$ e $v$ sono variabili indipendenti di $L$. Prima calcola le derivate parziali, poi poni $v = q'(t)$.

L'insieme $W$ conta. Per la lunghezza di una curva nel piano, $L = \lvert v \rvert$. Questa funzione non è derivabile in $v = 0$, quindi $W$ è l'insieme $v \ne 0$ e le curve ammissibili sono quelle regolari. Per il tempo di discesa $W$ richiede inoltre $y > 0$, quindi il punto di partenza della perlina è fuori da questo insieme. Dobbiamo trattare quel punto a parte.

::: definition def:varp-variation (Variazione con estremi fissi)
Sia $q \colon [a, b] \to \mathbb{R}^n$ una curva di classe $C^1$. Una variazione di $q$ è una famiglia di curve $q_s$, per $\lvert s \rvert < \varepsilon$, con $q_0 = q$, tale che $Q(s, t) = q_s(t)$ abbia derivate parziali continue $\partial_s Q$, $\partial_t Q$ e $\partial_s\partial_t Q$. Il suo campo di variazione è $h(t) = \partial_s Q(0, t)$. È una **variazione con estremi fissi** se $q_s(a) = q(a)$ e $q_s(b) = q(b)$ per ogni $s$. Allora $h(a) = h(b) = 0$.
:::

::: lean def:varp-variation
:::

Nella @fig:varp-variation le curve di una variazione condividono tutti e due gli estremi.

::: figure fig:varp-variation {fig=c8-varp-variation width=0.75}
Una curva $q$ (linea spessa) e una variazione $q_s$ con estremi fissi. Le frecce sono il campo di variazione $h$, che si annulla agli estremi.
:::

Per ogni campo di classe $C^1$ $h$ con $h(a) = h(b) = 0$, la famiglia $q_s = q + sh$ è una variazione, con campo di variazione $h$. Per una famiglia generale, il @lem:li-differentiate-under dà
$$ \partial_s Q(s, t) = \partial_s Q(s, a) + \int_a^t \partial_s\partial_\tau Q(s, \tau) \, d\tau , $$ {#eq:varp-mixed}
Quindi $h$ è $C^1$ e $h'(t) = \partial_s\partial_t Q(0, t)$.

## La prima variazione

::: theorem thm:varp-first-variation (Prima variazione)
Sia $q_s$ una variazione di una curva ammissibile $q$ con campo di variazione $h$, non necessariamente con estremi fissi. Per $\lvert s \rvert$ piccolo le curve $q_s$ sono ammissibili, $S(q_s)$ è derivabile in $s = 0$, e la sua derivata in quel punto è
$$ \delta S(q)[h] = \int_a^b \big( L_q \cdot h + L_v \cdot h' \big) \, dt , $$ {#eq:varp-first-variation}
con $L_q$ e $L_v$ valutate in $(q(t), q'(t), t)$. Se $t \mapsto L_v(q(t), q'(t), t)$ è $C^1$, allora
$$ \delta S(q)[h] = \int_a^b \Big( L_q - \frac{d}{dt} L_v \Big) \cdot h \, dt + \big[ L_v \cdot h \big]_a^b . $$ {#eq:varp-first-variation-parts}
:::

::: proof
L'insieme dei punti $(q(t), q'(t), t)$, $a \le t \le b$, è compatto nell'aperto $W$. Poiché $Q$ e $\partial_t Q$ sono continue, e uniformemente su $[-\varepsilon/2, \varepsilon/2] \times [a, b]$, esiste un $\varepsilon_1 > 0$ tale che $(q_s(t), q_s'(t), t) \in W$ per $\lvert s \rvert < \varepsilon_1$. Lì la funzione $\varphi(s, t) = L(q_s(t), q_s'(t), t)$ è continua. Per la regola della catena ha la derivata parziale continua
$$ \partial_s \varphi = L_q \cdot \partial_s Q + L_v \cdot \partial_s\partial_t Q . $$
Poni $t = a + (b - a)\tau$ e usa il @lem:li-differentiate-under per $0 \le \tau \le 1$. Quindi $S(q_s)$ è derivabile, con derivata $\int_a^b \partial_s\varphi \, dt$. In $s = 0$ si ha $\partial_s Q = h$ e $\partial_s\partial_t Q = h'$, e questo dà l'@eq:varp-first-variation. Quando $L_v$ è $C^1$ lungo $q$, integra $L_v \cdot h'$ per parti (@thm:integration-by-parts).
:::

::: lean thm:varp-first-variation
:::

La derivata dipende dalla famiglia solo attraverso $h$. È lineare in $h$, e la chiamiamo prima variazione di $S$ in $q$.

::: definition def:varp-stationary (Curva stazionaria)
Una curva ammissibile $q$ è una **curva stazionaria** di $S$ se $\delta S(q)[h] = 0$ per ogni campo di classe $C^1$ $h$ con $h(a) = h(b) = 0$. Equivalentemente, la derivata di $S(q_s)$ in $s = 0$ è $0$ per ogni variazione con estremi fissi.
:::

::: lean def:varp-stationary
:::

Un nome più antico è estremale. Se $S(q)$ è il valore minimo di $S$ tra le curve ammissibili con gli estremi di $q$, allora $S(q_s)$ ha un minimo in $s = 0$, e $q$ è stazionaria. Il viceversa è falso, come mostra la @sec:varp-hamilton.

::: example ex:varp-not-stationary (Un percorso rettilineo che non è stazionario)
Sia $S(q) = \frac12\int_0^1 (q'^2 - q^2) \, dt$, sia $q(t) = t$ e sia $h(t) = t(1 - t)$ (che non si annulla agli estremi). Per l'@eq:varp-first-variation, $\delta S(q)[h] = \int_0^1 (h' - th) \, dt = -\frac1{12}$. Quindi $q$ non è stazionaria. In generale,
$$ S(q + sh) = \tfrac13 - \tfrac1{12} s + \tfrac{3}{20} s^2 , $$
con valore minimo $\frac13 - \frac{5}{432} = 0.321759$ in $s = \frac{5}{18}$. La curva stazionaria con gli stessi estremi è $\sin t/\sin 1$ (@sec:varp-hamilton), con valore $\frac12\cot 1 = 0.321046$.
:::

::: pitfall pit:varp-regular (Lunghezza in un punto dove la velocità è nulla)
Sia $q$ una curva costante nel piano, e sia $q_s = q + sh$ con $h \ne 0$ e $h(a) = h(b) = 0$. La lunghezza di $q_s$ è $\lvert s \rvert \int_a^b \lvert h' \rvert \, dt$. Non ha derivata in $s = 0$, benché $q$ abbia la lunghezza minima. La formula @eq:varp-first-variation richiede $v \ne 0$ lungo tutta la curva.
:::

## Il lemma fondamentale

Una curva stazionaria dà $\int (L_q - \frac{d}{dt}L_v) \cdot h \, dt = 0$ per molti campi $h$. Il lemma successivo elimina l'integrale.

::: lemma lem:varp-fundamental (Lemma fondamentale)
Sia $f \colon [a, b] \to \mathbb{R}^n$ continua, con $\int_a^b f \cdot h \, dt = 0$ per ogni $h \colon [a, b] \to \mathbb{R}^n$ liscia che si annulla vicino ad $a$ e vicino a $b$. Allora $f = 0$.
:::

::: lean lem:varp-fundamental
:::

L'idea è scegliere come $h$ una funzione a gobba vicino a un punto, come nella @fig:varp-bump.

::: figure fig:varp-bump {fig=c8-varp-bump width=0.7}
La dimostrazione del lemma fondamentale. Vicino a un punto $t_0$ con $f(t_0) > 0$, la funzione $f$ resta sopra $\frac12 f(t_0)$. Una gobba liscia $\beta$ concentrata lì rende $\int f\beta \, dt$ positivo.
:::

La dimostrazione con questa gobba è l'@exr:varp-fundamental. Il lemma richiede solo $h$ lisci. Quindi una curva è già stazionaria quando $\delta S(q)[h] = 0$ per i campi lisci che si annullano vicino agli estremi, se $L_v$ è $C^1$ lungo $q$.

::: check chk:varp-first-variation
1. Calcola $\delta S(q)[h]$ per $S(q) = \int_0^1 q'^2 \, dt$ in $q(t) = t$, e dimostra che $q$ è stazionaria.
2. Dimostra che $S(q) = \int_0^1 q \, dt$ non ha curve stazionarie.
3. Dimostra che ogni curva di classe $C^1$ è stazionaria per $S(q) = \int_a^b q\,q' \, dt$, in due modi.
:::
