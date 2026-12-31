---
title: La forma canonica locale
source: content/G3-curves-and-surfaces/01-space-curves/02-scv-canonical.md
source_hash: "b14a6a0e"
translator: agent
reviewed_by: ""
---

Che aspetto ha una curva vicino a un suo punto? Per questa domanda gli assi naturali sono quelli del triedro di Frenet nel punto, e a rispondere è lo sviluppo di Taylor della curva in questi assi. La risposta ha tre parti, una per ogni piano coordinato del triedro, e la cubica sghemba della @fig:scv-twisted-cubic ha già mostrato tutte e tre.

## I tre piani

::: definition def:scv-osculating-plane (I piani del triedro)
Sia $\boldsymbol{\beta}$ una curva parametrizzata per lunghezza d'arco con $\kappa(s) > 0$, e siano $\mathbf{T}, \mathbf{N}, \mathbf{B}$ il suo triedro in $s$. Il piano per $\boldsymbol{\beta}(s)$ generato da $\mathbf{T}$ e $\mathbf{N}$ è il **piano osculatore** della curva in $s$. Il piano per $\boldsymbol{\beta}(s)$ generato da $\mathbf{N}$ e $\mathbf{B}$ è il suo **piano normale**, e il piano per $\boldsymbol{\beta}(s)$ generato da $\mathbf{T}$ e $\mathbf{B}$ è il suo **piano rettificatore**.
:::

::: lean def:scv-osculating-plane
:::

Quindi il piano osculatore è l'insieme dei punti $\mathbf{x}$ con $(\mathbf{x} - \boldsymbol{\beta}(s)) \cdot \mathbf{B} = 0$, il piano normale ha vettore normale $\mathbf{T}$ e il piano rettificatore ha vettore normale $\mathbf{N}$. La circonferenza osculatrice di N2 (@def:osculating-circle) sta nel piano osculatore. Per una curva con un parametro qualsiasi, l'@eq:scv-frame-any mostra che il piano osculatore in $t$ è il piano per $\boldsymbol{\gamma}(t)$ generato da $\boldsymbol{\gamma}'(t)$ e $\boldsymbol{\gamma}''(t)$, con vettore normale $\boldsymbol{\gamma}' \times \boldsymbol{\gamma}''$.

## Lo sviluppo

::: proposition prop:scv-canonical-form (La forma canonica locale)
Sia $\boldsymbol{\beta}$ una curva di classe $C^3$ parametrizzata per lunghezza d'arco con $\kappa(0) > 0$, e siano $\kappa, \kappa', \tau$ e $\mathbf{T}, \mathbf{N}, \mathbf{B}$ i valori in $s = 0$. Allora
$$ \boldsymbol{\beta}(s) - \boldsymbol{\beta}(0) = \Big(s - \frac{\kappa^2 s^3}{6}\Big)\mathbf{T} + \Big(\frac{\kappa s^2}{2} + \frac{\kappa' s^3}{6}\Big)\mathbf{N} + \frac{\kappa\tau s^3}{6}\,\mathbf{B} + \mathbf{R}(s) , $$ {#eq:scv-canonical}
con $\lVert \mathbf{R}(s) \rVert / |s|^3 \to 0$ per $s \to 0$.
:::

::: proof
Poiché $\boldsymbol{\beta}$ è di classe $C^3$, il teorema di Taylor in ogni coordinata dà $\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0) = s\boldsymbol{\beta}'(0) + \frac{s^2}{2}\boldsymbol{\beta}''(0) + \frac{s^3}{6}\boldsymbol{\beta}'''(0) + \mathbf{R}(s)$ con $\lVert \mathbf{R}(s) \rVert/|s|^3 \to 0$. Qui $\boldsymbol{\beta}' = \mathbf{T}$ e $\boldsymbol{\beta}'' = \mathbf{T}' = \kappa\mathbf{N}$. Vicino a $0$ la curvatura $\kappa = \lVert \mathbf{T}' \rVert$ è positiva e di classe $C^1$, quindi $\mathbf{N} = \mathbf{T}'/\kappa$ è di classe $C^1$, e le equazioni di Frenet danno
$$ \boldsymbol{\beta}''' = (\kappa\mathbf{N})' = \kappa'\mathbf{N} + \kappa(-\kappa\mathbf{T} + \tau\mathbf{B}) = -\kappa^2\mathbf{T} + \kappa'\mathbf{N} + \kappa\tau\mathbf{B} . $$
Sostituiamo queste tre derivate in $s = 0$ nello sviluppo e raccogliamo i termini lungo $\mathbf{T}$, $\mathbf{N}$ e $\mathbf{B}$.
:::

Siano $x, y, z$ le coordinate di $\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)$ nella base $\mathbf{T}, \mathbf{N}, \mathbf{B}$. A meno di termini di ordine superiore, l'@eq:scv-canonical dice
$$ x \approx s , \qquad y \approx \frac{\kappa}{2}s^2 , \qquad z \approx \frac{\kappa\tau}{6}s^3 . $$
Queste tre funzioni descrivono le proiezioni della curva sui tre piani del triedro, come nella @fig:scv-canonical.

- Sul piano osculatore, la proiezione è vicina alla parabola $y = \kappa x^2/2$. La curva si piega verso $\mathbf{N}$, e la circonferenza osculatrice, con $y = \kappa x^2/2 + O(x^4)$, la segue ancora meglio.
- Sul piano rettificatore, la proiezione è vicina alla cubica $z = \kappa\tau x^3/6$. Se $\tau \ne 0$, ha un flesso nell'origine.
- Sul piano normale, $y \approx \kappa s^2/2$ e $z \approx \kappa\tau s^3/6$, quindi $z^2 \approx \frac{2\tau^2}{9\kappa}y^3$. La proiezione ha una cuspide, una punta acuta, con il vertice nell'origine e i due rami lungo $\mathbf{N}$.

::: figure fig:scv-canonical {fig=g3-scv-canonical width=1.0}
L'elica $(\cos(s/\sqrt2), \sin(s/\sqrt2), s/\sqrt2)$, con $\kappa = \tau = 1/2$, vicino a $s = 0$ nel suo triedro di Frenet: le proiezioni sui piani osculatore, rettificatore e normale (linee continue) e le curve della forma canonica (linee tratteggiate). L'asse verticale del riquadro centrale e tutti e due gli assi del riquadro destro sono dilatati.
:::

Per la cubica sghemba in $t = 0$ queste approssimazioni sono esatte. Lì il triedro è la base standard, $s'(0) = 1$, $\kappa = 2$ e $\tau = 3$, e le ombre della @fig:scv-twisted-cubic sono $y = x^2 = \frac{\kappa}{2}x^2$, $z = x^3 = \frac{\kappa\tau}{6}x^3$ e $z^2 = y^3 = \frac{2\tau^2}{9\kappa}y^3$.

## Attraversare il piano osculatore

La coordinata $z$ è la distanza con segno di $\boldsymbol{\beta}(s)$ dal piano osculatore in $\boldsymbol{\beta}(0)$. Lo sviluppo permette di confrontare questo piano con tutti gli altri piani per il punto.

::: proposition prop:scv-osculating-contact (Il piano osculatore ha il contatto più stretto)
Sia $\boldsymbol{\beta}$ una curva di classe $C^3$ parametrizzata per lunghezza d'arco con $\kappa(0) > 0$, e sia $P$ un piano per $\boldsymbol{\beta}(0)$ con normale unitaria $\mathbf{u}$. La distanza $d(s) = |(\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{u}|$ soddisfa $d(s)/s^2 \to 0$ per $s \to 0$ se e solo se $P$ è il piano osculatore. In tal caso
$$ (\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{B} = \frac{\kappa\tau}{6}s^3 + o(s^3) , $$
quindi se $\tau(0) \ne 0$, la curva attraversa il suo piano osculatore in $\boldsymbol{\beta}(0)$: sta dal lato di $\tau(0)\mathbf{B}$ per $s > 0$ piccolo e dal lato opposto per $s < 0$ piccolo.
:::

::: proof
Per l'@eq:scv-canonical, $(\boldsymbol{\beta}(s) - \boldsymbol{\beta}(0)) \cdot \mathbf{u} = s(\mathbf{T} \cdot \mathbf{u}) + \frac{\kappa}{2}s^2(\mathbf{N} \cdot \mathbf{u}) + O(s^3)$. Diviso per $s^2$, questo tende a $0$ se e solo se $\mathbf{T} \cdot \mathbf{u} = 0$ e $\kappa\,\mathbf{N} \cdot \mathbf{u} = 0$. Poiché $\kappa > 0$, questo significa $\mathbf{u} = \pm\mathbf{B}$, quindi $P$ è il piano osculatore. Per $\mathbf{u} = \mathbf{B}$ lo sviluppo dà la formula, e il suo termine principale $\kappa\tau s^3/6$ ha il segno di $\tau s$.
:::

Quindi una retta tangente tocca la curva al primo ordine. Ogni piano per la retta tangente la tocca al secondo ordine da un lato, e solo il piano osculatore la tocca al secondo ordine e la attraversa. La @fig:scv-osculating-cross mostra un'elica che attraversa il suo piano osculatore. Una curva con $\tau = 0$ vicino a un punto resta dentro il suo piano osculatore, per la @prop:cur-torsion-zero-planar.

::: figure fig:scv-osculating-cross {fig=g3-scv-osculating-cross width=0.6}
L'elica $(\cos t, \sin t, t/2)$ e il suo piano osculatore in $(1, 0, 0)$. La curva arriva dal lato di $-\mathbf{B}$ (tratteggiata, dietro il piano), tocca il piano lungo $\mathbf{T}$ e se ne allontana dal lato di $\mathbf{B}$, poiché $\tau > 0$.
:::

Ora possiamo vedere il segno della torsione. Se $\tau > 0$, la curva attraversa il suo piano osculatore nella direzione di $\mathbf{B}$, quindi si avvolge come una vite comune. Se $\tau < 0$ lo attraversa nel verso opposto.

::: check chk:scv-canonical
1. Trova l'equazione del piano normale e del piano osculatore dell'elica $(\cos t, \sin t, t)$ in $t = 0$.
2. Una curva ha $\tau(0) < 0$. Da quale lato del suo piano osculatore in $\boldsymbol{\beta}(0)$ si trova $\boldsymbol{\beta}(s)$ per $s > 0$ piccolo?
3. Usa l'@eq:scv-canonical per dimostrare che la distanza di $\boldsymbol{\beta}(s)$ dalla retta tangente in $\boldsymbol{\beta}(0)$ è $\frac{\kappa}{2}s^2 + O(s^3)$.
:::
