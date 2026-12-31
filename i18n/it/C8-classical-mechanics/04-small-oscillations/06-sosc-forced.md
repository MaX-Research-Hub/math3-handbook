---
title: Oscillazioni forzate
source: content/C8-classical-mechanics/04-small-oscillations/06-sosc-forced.md
source_hash: "fb1e3ea7"
translator: agent
reviewed_by: ""
---

Nelle coordinate normali ogni modo risponde a una forza periodica come una singola molla.

## Una forza, molti oscillatori

Supponi che una forza agisca sul sistema linearizzato con pulsazione $\Omega > 0$, con una colonna costante $f$ che indica quanto intensamente agisce su ogni coordinata. L'attrito ha la forma più semplice, $-\gamma T_0q'$ con $\gamma \ge 0$. L'equazione è
$$ T_0q'' + \gamma T_0q' + U_0q = \cos(\Omega t)\,f . $$ {#eq:sosc-forced}
Poni $q = \sum_k y_ks_k$ e moltiplica per $s_k$. Per l'@eq:sosc-orthogonal l'equazione si separa:
$$ y_k'' + \gamma y_k' + \lambda_ky_k = f_k\cos\Omega t , \qquad f_k = s_k \cdot f . $$ {#eq:sosc-forced-modes}
Una forza applicata in un punto dove il modo $k$ è fermo ha $f_k = 0$ e non eccita questo modo.

::: proposition prop:sosc-forced (La risposta a una forza periodica)
1. Sia $\gamma = 0$ e sia $\Omega^2 \ne \lambda_k$ per ogni $k$ con $f_k \ne 0$. Allora
$$ q(t) = \cos(\Omega t)\sum_{f_k \ne 0}\frac{f_k}{\lambda_k - \Omega^2}\,s_k $$ {#eq:sosc-response}
è una soluzione dell'@eq:sosc-forced con il periodo della forza.
2. Sia $\gamma = 0$ e sia $\Omega^2 = \lambda_k$ per qualche $k$ con $f_k \ne 0$. Allora ogni soluzione dell'@eq:sosc-forced è illimitata e nessuna è periodica.
3. Sia $\gamma > 0$ e sia $U_0$ definita positiva. Allora esiste esattamente una soluzione di periodo $2\pi/\Omega$ e ogni soluzione le tende per $t \to \infty$. In essa $y_k$ è un'oscillazione con ampiezza
$$ \frac{\lvert f_k\rvert}{\sqrt{(\nu_k^2 - \Omega^2)^2 + \gamma^2\Omega^2}} . $$ {#eq:sosc-amplitude}
Se $f_k \ne 0$ e $\gamma^2 < 2\nu_k^2$, questa è massima per $\Omega = \sqrt{\nu_k^2 - \gamma^2/2}$.
:::

::: proof
1. La funzione $y_k = f_k\cos(\Omega t)/(\lambda_k - \Omega^2)$ risolve l'@eq:sosc-forced-modes per $f_k \ne 0$, e $y_k = 0$ la risolve per $f_k = 0$.

2. Per la @prop:lsys-resonance una soluzione dell'equazione per questo $k$ è $f_kt\sin(\Omega t)/(2\Omega)$. Ogni altra soluzione differisce da essa per $A\cos(\Omega t - \delta)$, che è limitata. Quindi $y_k$ è illimitata per ogni soluzione, e anche $q$ lo è. Una funzione periodica continua è limitata.

3. Per ogni $k$ l'equazione @eq:sosc-forced-modes ha una soluzione periodica con l'ampiezza @eq:sosc-amplitude, dalla formula @eq:lsys-amplitude moltiplicata per $\lvert f_k\rvert$. Due soluzioni differiscono per una soluzione di $y'' + \gamma y' + \nu_k^2y = 0$. Le sue radici caratteristiche hanno parte reale negativa, poiché $\gamma > 0$ e $\nu_k^2 > 0$, quindi la differenza tende a $0$. Una funzione periodica che tende a $0$ è la funzione $0$, quindi esiste una sola soluzione periodica. Il punto di massimo fa parte della @prop:lsys-resonance.
:::

::: lean prop:sosc-forced
:::

In risonanza senza attrito la soluzione cresce come $t$. In un sistema reale l'attrito o i termini non lineari fermano la crescita.

## Due masse

::: example ex:sosc-resonance (Una forza su una di due masse)
Prendi la catena dell'@eq:sosc-chain con $n = 2$ e $k/m = 1$, e supponi che la forza $\cos\Omega t$ agisca sulla prima massa. I modi hanno $\lambda_1 = 1$ con $s_1 = \frac{1}{\sqrt2}(1, 1)$ e $\lambda_2 = 3$ con $s_2 = \frac{1}{\sqrt2}(1, -1)$. Quindi $f_1 = f_2 = \frac{1}{\sqrt2}$, e l'@eq:sosc-response dà
$$ q_1 = \frac{2 - \Omega^2}{(1 - \Omega^2)(3 - \Omega^2)}\cos\Omega t , \qquad q_2 = \frac{1}{(1 - \Omega^2)(3 - \Omega^2)}\cos\Omega t . $$ {#eq:sosc-two-masses}
Le ampiezze crescono senza limite quando $\Omega$ tende a $1$ o $\sqrt3$. Con attrito i due picchi sono finiti (@fig:sosc-resonance). Per $\Omega = \sqrt2$ la prima massa, quella che spingi, resta ferma. La seconda massa si muove come $-\cos\sqrt2t$, e la molla tra loro annulla la forza a ogni istante. Il numero $\sqrt2$ è la pulsazione della seconda massa quando la prima è bloccata. Per la @prop:sosc-interlace è compreso tra $1$ e $\sqrt3$.
:::

::: figure fig:sosc-resonance {fig=c8-sosc-resonance width=0.85}
L'ampiezza della prima massa nell'@ex:sosc-resonance in funzione della pulsazione $\Omega$ della forza, senza attrito e con $\gamma = 0.1$. Le linee tratteggiate indicano le pulsazioni proprie $1$ e $\sqrt3$. Senza attrito l'ampiezza è illimitata vicino a queste pulsazioni ed è $0$ per $\Omega = \sqrt2$.
:::

::: pitfall pit:sosc-resonance (In risonanza non esiste risposta periodica)
La formula @eq:sosc-response ha un denominatore nullo per $\Omega^2 = \lambda_k$. Questo non significa un moto periodico di ampiezza infinita, poiché non esiste nessuna soluzione periodica. Il moto $t\sin(\Omega t)/(2\Omega)$ parte da fermo ed è finito a ogni istante, ma cresce con $t$.
:::

::: check chk:sosc-forced
1. La forza nell'@ex:sosc-resonance agisce allo stesso modo su tutte e due le masse, $f = (1, 1)$. Per quali valori di $\Omega$ c'è risonanza?
2. La molecola dell'@ex:sosc-co2 subisce una forza $\cos(\Omega t)\,(1, 0, 0)$ lungo la retta, senza attrito. Che cosa fa il modo nullo?
3. Per $y'' + 0.1y' + y = \cos\Omega t$, trova l'ampiezza per $\Omega = 1$ e confrontala con $\Omega$ vicino a $0$.
:::
