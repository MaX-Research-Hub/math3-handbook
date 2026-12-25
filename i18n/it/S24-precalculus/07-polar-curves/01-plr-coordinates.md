---
title: "Distanza e direzione"
source: content/S24-precalculus/07-polar-curves/01-plr-coordinates.md
source_hash: "06e8127c"
translator: agent
reviewed_by: ""
---

Uno schermo radar in un porto mostra una nave a 5 km, nella direzione $20^\circ$ a nord dell'est. Lo schermo non dà le due coordinate cartesiane della nave. Dà una distanza e una direzione, perché è questo che misura il raggio di un radar che ruota. S19 ha trovato le coordinate cartesiane di un punto così nella @prop:uci-point, e S23 ha descritto un numero complesso con il suo modulo e il suo argomento. Questa sezione fa della distanza e della direzione un sistema di coordinate tutto suo.

## Coordinate polari

::: definition def:plr-coordinates (Coordinate polari)
Fissa l'origine $O$, chiamata polo, e il semiasse $x$ positivo, chiamato asse polare. Un punto $P \neq O$ ha le **coordinate polari** $(r, \theta)$ se $r = OP$ e $\theta$ è un angolo, in radianti, il cui secondo lato è la semiretta $OP$. Il polo ha le coordinate polari $(0, \theta)$ per ogni $\theta$.
:::

L'angolo si misura a partire dall'asse polare, in senso antiorario, come in S19; un angolo negativo va in senso orario. Sulla carta disegniamo una griglia polare invece di una griglia quadrata: circonferenze centrate in $O$ per i valori di $r$, e semirette da $O$ per i valori di $\theta$. La @fig:plr-grid ne mostra una, con tre punti.

::: figure fig:plr-grid {fig=s24-plr-grid width=0.45}
Una griglia polare: circonferenze di raggio da 1 a 5 centrate nel polo $O$, e semirette nei multipli di $\frac{\pi}{6}$. Il punto $A$ ha coordinate polari $\left(4, \frac{2\pi}{3}\right)$, il punto $B = (-3, 4)$ ha $r = 5$ e $\theta \approx 2.21$, e $C = (0, -2)$ ha $r = 2$ e $\theta = -\frac{\pi}{2}$.
:::

I due tipi di coordinate sono collegati dal seno e dal coseno.

::: proposition prop:plr-convert (Dalle coordinate polari a quelle cartesiane e viceversa)
Se $P$ ha le coordinate polari $(r, \theta)$, allora le sue coordinate cartesiane sono
$$ x = r\cos\theta, \qquad y = r\sin\theta. $$
Viceversa, se $P = (x, y) \neq O$, allora $r = \sqrt{x^2 + y^2}$, e $\theta$ è un qualsiasi numero tale che $\cos\theta = \frac{x}{r}$ e $\sin\theta = \frac{y}{r}$. Uno di questi numeri è l'argomento principale del numero complesso $x + iy$.
:::

::: proof
Per $P \neq O$ il primo enunciato è la @prop:uci-point. Per $P = O$ si ha $r = 0$, ed entrambi i membri sono 0 per ogni $\theta$. Per il viceversa, la @prop:uci-point dà $r = \sqrt{x^2 + y^2}$ e le due condizioni su $\theta$. Per la @def:polar-argument, i numeri $\theta$ con $\cos\theta = \frac{x}{r}$ e $\sin\theta = \frac{y}{r}$ sono esattamente gli argomenti di $z = x + iy$, poiché $|z| = r$. L'argomento principale è uno di essi.
:::

Quindi le coordinate polari di $P$ sono il modulo e un argomento di $x + iy$. Per trovare $\theta$, usa la @prop:polar-arg-formula: trova prima il quadrante, poi l'arcotangente.

::: example ex:plr-convert (Tre conversioni)
(a) Il punto $A$ con $r = 4$ e $\theta = \frac{2\pi}{3}$ ha
$$ x = 4\cos\frac{2\pi}{3} = 4 \cdot \left(-\frac{1}{2}\right) = -2, \qquad y = 4\sin\frac{2\pi}{3} = 4 \cdot \frac{\sqrt{3}}{2} = 2\sqrt{3}. $$
(b) Il punto $B = (-3, 4)$ ha $r = \sqrt{9 + 16} = 5$. Si trova nel secondo quadrante, quindi $\theta = \arctan\left(-\frac{4}{3}\right) + \pi \approx -0.927 + 3.142 = 2.214$, circa $126.9^\circ$.

(c) Il punto $C = (0, -2)$ si trova sull'asse $y$ negativo, quindi $r = 2$ e $\theta = -\frac{\pi}{2}$. Va bene anche l'angolo $\frac{3\pi}{2}$.
:::

::: pitfall pit:plr-arctan (L'arcotangente può dare la metà sbagliata)
L'arcotangente dà solo angoli compresi tra $-\frac{\pi}{2}$ e $\frac{\pi}{2}$, quindi $\theta = \arctan\frac{y}{x}$ è corretto solo per i punti a destra dell'asse $y$. Per $B = (-3, 4)$ dà $\theta \approx -0.927$, e il punto con $r = 5$ e $\theta = -0.927$ è $(3, -4)$, il simmetrico di $B$ rispetto a $O$. Disegna sempre il punto e trova prima il suo quadrante.
:::

## Distanze

Il punto medio di due punti non ha una formula semplice in $r$ e $\theta$, ma la loro distanza ce l'ha.

::: proposition prop:plr-distance (Distanza in coordinate polari)
I punti $P_1$ e $P_2$ con le coordinate polari $(r_1, \theta_1)$ e $(r_2, \theta_2)$ distano $d$, con
$$ d^2 = r_1^2 + r_2^2 - 2r_1r_2\cos(\theta_1 - \theta_2). $$
:::

::: proof
Per la @prop:plr-convert e la formula della distanza,
$$ d^2 = (r_1\cos\theta_1 - r_2\cos\theta_2)^2 + (r_1\sin\theta_1 - r_2\sin\theta_2)^2. $$
Svolgi i prodotti. I quadrati danno $r_1^2(\cos^2\theta_1 + \sin^2\theta_1) = r_1^2$ e $r_2^2$ nello stesso modo. Gli altri termini danno $-2r_1r_2(\cos\theta_1\cos\theta_2 + \sin\theta_1\sin\theta_2)$, e la parentesi è $\cos(\theta_1 - \theta_2)$ per la formula di addizione.
:::

Quando $O$, $P_1$ e $P_2$ formano un triangolo, questo è il suo [[law-of-cosines|teorema del coseno]].

::: example ex:plr-radar (Due navi su un radar)
Un radar mostra una nave a $r = 5$ km, $\theta = \frac{\pi}{9}$ (cioè $20^\circ$), e un'altra a $r = 3$ km, $\theta = \frac{4\pi}{9}$. L'angolo tra le due direzioni è $\frac{3\pi}{9} = \frac{\pi}{3}$, quindi
$$ d^2 = 25 + 9 - 2 \cdot 5 \cdot 3 \cdot \cos\frac{\pi}{3} = 34 - 15 = 19, $$
e le navi distano $\sqrt{19} \approx 4.36$ km.
:::

::: check chk:plr-coordinates
1. Trova le coordinate cartesiane dei punti con le coordinate polari $\left(2, \frac{\pi}{6}\right)$, $(3, \pi)$ e $\left(\sqrt{2}, -\frac{3\pi}{4}\right)$.
2. Trova le coordinate polari, con $-\pi < \theta \le \pi$, dei punti $(1, -1)$, $(-\sqrt{3}, 1)$ e $(0, 5)$.
3. Trova la distanza tra i punti con le coordinate polari $\left(2, \frac{\pi}{6}\right)$ e $\left(2, \frac{5\pi}{6}\right)$.
:::
