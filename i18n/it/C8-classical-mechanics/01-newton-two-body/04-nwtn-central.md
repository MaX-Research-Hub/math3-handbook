---
title: Momento angolare e forze centrali
source: content/C8-classical-mechanics/01-newton-two-body/04-nwtn-central.md
source_hash: "a8860bb1"
translator: agent
reviewed_by: ""
---

Il sole attira un pianeta lungo la retta che li congiunge. Una forza di questo tipo non ha momento rispetto al centro, e ne segue una nuova costante: il momento angolare. Mantiene il moto in un piano e dà la seconda legge di Keplero. A quel punto l'energia riduce il moto a un solo grado di libertà [@arnold1989, §§7-8].

## Momento angolare e campi centrali

::: definition def:nwtn-angular-momentum (Momento angolare)
Il **momento angolare** rispetto all'origine di un punto di massa $m$ in $\mathbf{x}$ è $\mathbf{M} = m \, \mathbf{x} \times \mathbf{x}'$, con il [[cross-product|prodotto vettoriale]] della @def:cross-product. Il momento di una forza $\mathbf{F}$ in $\mathbf{x}$ è $\mathbf{x} \times \mathbf{F}$.
:::

::: lean def:nwtn-angular-momentum
:::

Ogni componente di $\mathbf{x} \times \mathbf{x}'$ è una somma di prodotti, quindi vale la regola di derivazione del prodotto. Se $m\mathbf{x}'' = \mathbf{F}$, allora, poiché $\mathbf{x}' \times \mathbf{x}' = \mathbf{0}$ per la @prop:cross-rules,
$$ \mathbf{M}' = m \, \mathbf{x}' \times \mathbf{x}' + m \, \mathbf{x} \times \mathbf{x}'' = \mathbf{x} \times \mathbf{F} . $$ {#eq:nwtn-torque}

::: definition def:nwtn-central-force (Forza centrale)
Una **forza centrale** è un campo $\mathbf{F}(\mathbf{x}) = f(\lvert \mathbf{x} \rvert) \, \mathbf{x}/\lvert \mathbf{x} \rvert$ su $\mathbb{R}^3 \setminus \{\mathbf{0}\}$, con $f$ di classe $C^1$ su $(0, \infty)$.
:::

::: lean def:nwtn-central-force
:::

Una forza centrale è conservativa: con $U(r) = -\int_1^r f(s) \, ds$ e $r = \lvert \mathbf{x} \rvert$ ottieni $-\nabla U(r) = -U'(r) \, \mathbf{x}/r = \mathbf{F}$. Viceversa, ogni energia potenziale $U(\lvert \mathbf{x} \rvert)$ di classe $C^2$ dà una forza centrale con $f = -U'$.

::: proposition prop:nwtn-central-planar (Il moto in un campo centrale è piano)
Sia un punto in moto in un campo centrale. Allora:

1. il suo momento angolare $\mathbf{M}$ è costante;
2. se $\mathbf{M} \ne \mathbf{0}$, il moto avviene nel piano passante per $\mathbf{0}$ e ortogonale a $\mathbf{M}$;
3. se $\mathbf{M} = \mathbf{0}$, il moto avviene su una retta passante per $\mathbf{0}$.
:::

::: proof
1. La forza è $c\mathbf{x}$ con $c = f(r)/r$, e $\mathbf{x} \times (c\mathbf{x}) = c(\mathbf{x} \times \mathbf{x}) = \mathbf{0}$. Quindi $\mathbf{M}' = \mathbf{0}$ per l'@eq:nwtn-torque.

2. Per la @prop:cross-orthogonal, $\mathbf{x} \cdot (\mathbf{x} \times \mathbf{x}') = 0$, quindi $\mathbf{x}(t) \cdot \mathbf{M} = 0$ a ogni istante.

3. Questa parte è l'@exr:nwtn-central-planar.
:::

::: lean prop:nwtn-central-planar
:::

L'@exr:nwtn-lean-torque verifica in Lean il passaggio $\mathbf{x} \times (c\mathbf{x}) = \mathbf{0}$. D'ora in poi sia $\mathbf{M} = M\mathbf{e}_3$ con $M > 0$. Il moto avviene nel piano $x_3 = 0$, e $\mathbf{x} \ne \mathbf{0}$, poiché $\mathbf{x} \times \mathbf{x}' \ne \mathbf{0}$. Esistono quindi coordinate polari $r(t) > 0$ e $\theta(t)$ di classe $C^2$ con $\mathbf{x} = r\mathbf{e}_r$, dove $\mathbf{e}_r = (\cos\theta, \sin\theta, 0)$ e $\mathbf{e}_\theta = (-\sin\theta, \cos\theta, 0)$. Allora
$$ \mathbf{x}' = r' \mathbf{e}_r + r\theta' \mathbf{e}_\theta , \qquad \mathbf{x}'' = (r'' - r\theta'^2) \mathbf{e}_r + (2r'\theta' + r\theta'') \mathbf{e}_\theta , $$ {#eq:nwtn-polar-velocity}
e $\mathbf{x} \times \mathbf{x}' = r^2\theta' \mathbf{e}_3$. Quindi
$$ M = m r^2 \theta' . $$ {#eq:nwtn-m-polar}
L'angolo cresce, e cresce in fretta dove $r$ è piccolo.

## La seconda legge di Keplero

L'angolo $\theta$ cresce, quindi $r$ è funzione di $\theta$. Tra gli istanti $t_0 < t_1$, se l'angolo cresce al più di $2\pi$, il segmento da $\mathbf{0}$ a $\mathbf{x}$ spazza una regione la cui area è, per il @thm:polar-integral con $f = 1$,
$$ S = \int_{\theta(t_0)}^{\theta(t_1)} \frac12 r^2 \, d\theta = \int_{t_0}^{t_1} \frac12 r^2 \theta' \, dt . $$

::: corollary cor:nwtn-areal (Seconda legge di Keplero)
In un campo centrale il segmento dal centro al punto spazza aree uguali in tempi uguali: la velocità areolare è costante e vale $S' = M/(2m)$.
:::

::: proof
Per l'@eq:nwtn-m-polar, $\frac12 r^2 \theta' = M/(2m)$ è costante. Un intervallo di tempo in cui l'angolo cresce più di $2\pi$ è una somma di intervalli più brevi.
:::

::: lean cor:nwtn-areal
:::

La legge vale in ogni campo centrale. La @fig:nwtn-areal la mostra sull'orbita di esempio della @fig:nwtn-opening, con $m = 1$, $\mathbf{M} = \mathbf{x}_0 \times \mathbf{v}_0 = (0, 0, 1.2)$ e velocità areolare $0.6$.

::: figure fig:nwtn-areal {fig=c8-nwtn-areal width=0.8}
Seconda legge di Keplero sull'orbita di esempio. Ogni settore colorato è spazzato nel tempo $T/12$, dove $T = 14.993321$ è il periodo. Vicino al fuoco i settori sono corti e larghi, lontano da esso lunghi e stretti. Tutti e sei hanno area $MT/24 = 0.749666$ a meno di $10^{-6}$.
:::

## Potenziale efficace

::: definition def:nwtn-effective-potential (Potenziale efficace)
Per un punto di massa $m$ in un campo centrale con energia potenziale $U(r)$ e momento angolare $M > 0$, il **potenziale efficace** è $U_{\mathrm{eff}}(r) = U(r) + M^2/(2mr^2)$.
:::

::: lean def:nwtn-effective-potential
:::

Il nuovo termine è l'energia cinetica $\frac12 m r^2\theta'^2$ del moto angolare, espressa con l'@eq:nwtn-m-polar come funzione di $r$.

::: proposition prop:nwtn-effective-potential (Riduzione a un grado di libertà)
La distanza $r(t)$ soddisfa
$$ m r'' = -U_{\mathrm{eff}}'(r) , $$ {#eq:nwtn-radial}
l'energia è $E = \frac12 m r'^2 + U_{\mathrm{eff}}(r)$, e l'angolo segue da $\theta' = M/(mr^2)$. Il moto resta dove $U_{\mathrm{eff}}(r) \le E$.
:::

::: proof
Per l'@eq:nwtn-polar-velocity, la componente lungo $\mathbf{e}_r$ di $m\mathbf{x}'' = -U'(r)\mathbf{e}_r$ dà $m(r'' - r\theta'^2) = -U'(r)$; per l'@eq:nwtn-m-polar, $m r\theta'^2 = M^2/(mr^3)$, quindi $m r'' = -U'(r) + M^2/(mr^3) = -U_{\mathrm{eff}}'(r)$. Inoltre $\lvert \mathbf{x}' \rvert^2 = r'^2 + r^2\theta'^2$, da cui $E = \frac12 m r'^2 + M^2/(2mr^2) + U(r)$.
:::

::: lean prop:nwtn-effective-potential
:::

Quindi la @sec:nwtn-one-degree si applica a $r$. Se $U_{\mathrm{eff}} = E$ in $r_{\min} < r_{\max}$, con $U_{\mathrm{eff}} < E$ fra essi e $U_{\mathrm{eff}}'(r_{\min}) < 0 < U_{\mathrm{eff}}'(r_{\max})$, allora per la @prop:nwtn-period $r$ oscilla tra i punti di inversione $r_{\min}$ e $r_{\max}$.

::: example ex:nwtn-running-effective (L'orbita di esempio)
L'orbita di esempio ha $m = 1$, la forza $-\mathbf{x}/\lvert\mathbf{x}\rvert^3$, quindi $U = -1/r$, e $M = 1.2$. Quindi $U_{\mathrm{eff}} = -1/r + 0.72/r^2$ ed $E = 0.72 - 1 = -0.28$. I punti di inversione risolvono $0.28 r^2 - r + 0.72 = 0$, quindi $r = (1 \pm 0.44)/0.56$: $r_{\min} = 1$ e $r_{\max} = 18/7 = 2.571429$. Il minimo di $U_{\mathrm{eff}}$ è in $r = 1.44$, con valore $-0.347222$. La @fig:nwtn-effective-potential mostra il grafico.
:::

::: figure fig:nwtn-effective-potential {fig=c8-nwtn-effective-potential width=0.85}
Il potenziale efficace $-1/r + 0.72/r^2$ dell'orbita di esempio (in colore) sopra $U = -1/r$ (tratteggiata). Il livello $E = -0.28$ la interseca nei punti di inversione $r = 1$ e $r = 2.571429$.
:::

::: example ex:nwtn-circular (Un'orbita circolare)
Un'orbita circolare di raggio $r_0$ ha $r$ costante, quindi $U_{\mathrm{eff}}'(r_0) = 0$. Per $U = -k/r$ questo significa $k/r_0^2 = M^2/(m r_0^3)$. La velocità $v = r_0\theta' = M/(m r_0)$ è allora
$$ v = \sqrt{\frac{k}{m r_0}} = \sqrt{\frac{G m_0}{r_0}} $$
per un centro di massa $m_0$, con $k = G m_0 m$. Nelle unità dell'orbita di esempio la velocità circolare in $r_0 = 1$ è $1$. L'orbita di esempio parte con una velocità maggiore, quindi si allontana dal centro.
:::

::: pitfall pit:nwtn-m-zero (Momento angolare nullo)
Con $\mathbf{M} = \mathbf{0}$ il punto si muove lungo una retta passante per il centro. In un campo attrattivo può cadere nel centro, dove la forza non è definita, e la soluzione cessa di esistere. Le coordinate polari di questa sezione richiedono $M > 0$.
:::

::: check chk:nwtn-central
1. Una massa unitaria in $(2, 0, 0)$ ha velocità $(0, 0.5, 0.5)$. Trova $\mathbf{M}$ e il piano del suo moto in un campo centrale.
2. Quanto tempo impiega l'orbita di esempio a spazzare tutta la sua ellisse, di area $\pi ab$ con $a = 25/14$ e $b = 1.603567$?
3. Per $U = -1/r$, $m = 1$ e $M = 1$, dov'è il minimo di $U_{\mathrm{eff}}$ e qual è l'energia dell'orbita circolare in quel punto?
:::
