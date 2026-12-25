---
title: Circonferenze massime e distanza
source: content/G2-classical-geometry/07-spherical-geometry/01-sph-great-circles.md
source_hash: "aa936f2b"
translator: agent
reviewed_by: ""
---

La sfera unitaria è l'insieme $S^2 = \{ x \in \mathbb{R}^3 : \langle x, x \rangle = 1 \}$ dei vettori di lunghezza $1$. I suoi punti sono i punti della nostra geometria, e le sue rette vengono dai piani per $0$.

## Circonferenze massime

Un piano per $0$ taglia la sfera in una circonferenza di raggio $1$.

::: definition def:sph-great-circle (Circonferenza massima)
Un **circonferenza massima** è l'intersezione di $S^2$ con un piano per $0$. Per un versore $n$, la circonferenza massima con polo $n$ è l'insieme $C_n = \{ x \in S^2 : \langle n, x \rangle = 0 \}$.
:::

::: lean def:sph-great-circle
:::

I vettori $n$ e $-n$ danno la stessa circonferenza massima, quindi ogni circonferenza massima ha due poli. L'equatore è la circonferenza massima con poli $(0, 0, \pm 1)$, e i meridiani sono le circonferenze massime per questi due poli. Gli altri paralleli non sono circonferenze massime.

::: definition def:sph-antipodal (Punti antipodali)
I punti $x$ e $-x$ di $S^2$ sono **punti antipodali**. Il punto $-x$ è l'antipodo di $x$, e l'applicazione $x \mapsto -x$ è l'applicazione antipodale.
:::

::: lean def:sph-antipodal
:::

Se $x$ appartiene a una circonferenza massima, allora anche $-x$ le appartiene, poiché $\langle n, -x \rangle = -\langle n, x \rangle$. Quindi ogni circonferenza massima è unione di coppie antipodali.

::: proposition prop:sph-great-circles-meet (Circonferenze massime e punti) {lean="none: this library has not stated it yet"}
1. Due circonferenze massime distinte si intersecano esattamente in due punti, e questi punti sono antipodali.
2. Due punti $x$ e $y$ di $S^2$ con $y \ne \pm x$ appartengono esattamente a una circonferenza massima. Il suo polo è $(x \times y) / |x \times y|$.
3. Due punti antipodali appartengono a infinite circonferenze massime.
:::

::: proof
(1) Siano $n$ e $m$ i poli, con $m \ne \pm n$. I due piani sono distinti, quindi si intersecano in una retta per $0$. Il prodotto vettoriale $n \times m$ è ortogonale sia a $n$ sia a $m$, ed è diverso da $0$, quindi genera questa retta. La retta interseca la sfera nei due punti $\pm u$ con $u = (n \times m) / |n \times m|$.

(2) I vettori $x$ e $y$ sono linearmente indipendenti, quindi generano esattamente un piano per $0$. Il vettore $x \times y$ è ortogonale a questo piano ed è diverso da $0$.

(3) Ogni piano per la retta generata da $x$ contiene $x$ e $-x$, e questi piani sono infiniti.
:::

Per il punto (1), due rette si intersecano sempre, quindi non esistono parallele. Il punto (3) mostra che l'assioma di incidenza I1 della @def:hax-incidence-geometry non vale sulla sfera. Rimedieremo nella @sec:sph-elliptic. La @fig:sph-great-circles mostra i punti (1) e (2).

::: figure fig:sph-great-circles {fig=g2-sph-great-circles width=1}
(a) Le circonferenze massime con poli $n$ e $m$ si intersecano in $u$ e nel suo antipodo $-u$, nascosto dietro la sfera. (b) La distanza tra $x$ e $y$ è l'angolo $d$ sotto cui si vedono dal centro $0$.
:::

## Distanza sferica

::: definition def:sph-distance (Distanza sferica)
La **distanza sferica** di due punti $x$ e $y$ di $S^2$ è $d(x, y) = \arccos \langle x, y \rangle$, un numero in $[0, \pi]$.
:::

::: lean def:sph-distance
:::

La distanza è $0$ esattamente quando $x = y$, ed è $\pi$ esattamente quando $y = -x$. È anche una lunghezza. Sia $y \ne \pm x$ e sia $u$ il versore nella direzione di $y - \langle x, y \rangle x$, la parte di $y$ ortogonale a $x$. Posto $d = d(x, y)$, si ha $y = \cos d \, x + \sin d \, u$. La curva

$$\gamma(t) = \cos t \, x + \sin t \, u, \quad 0 \le t \le d,$$

percorre la circonferenza massima per $x$ e $y$ da $x$ a $y$. La sua velocità è $|\gamma'(t)| = |-\sin t \, x + \cos t \, u| = 1$, quindi la sua lunghezza è $d$. L'immagine di $\gamma$ è l'[arco]{.idx} minore $xy$ della circonferenza massima da $x$ a $y$. Sulla Terra, con raggio $6371$ km, la distanza in chilometri è $6371 \, d(x, y)$.

## Disuguaglianza triangolare

::: theorem thm:sph-triangle-inequality (Disuguaglianza triangolare)
Per tre punti qualsiasi $x$, $y$, $z$ di $S^2$,
$$d(x, z) \le d(x, y) + d(y, z).$$
Quando $d(x, y) + d(y, z) \le \pi$, l'uguaglianza vale esattamente quando $y$ appartiene all'arco $xz$.
:::

::: proof
Siano $a = d(x, y)$ e $b = d(y, z)$. Se $a + b \ge \pi$, la disuguaglianza vale perché $d(x, z) \le \pi$. Se $a = 0$ oppure $b = 0$, vale l'uguaglianza. Supponiamo quindi $0 < a$, $0 < b$ e $a + b < \pi$. Come sopra, scriviamo
$$x = \cos a \, y + \sin a \, u, \qquad z = \cos b \, y + \sin b \, v,$$
con versori $u$ e $v$ ortogonali a $y$. Allora
$$\langle x, z \rangle = \cos a \cos b + \sin a \sin b \, \langle u, v \rangle \ge \cos a \cos b - \sin a \sin b = \cos(a + b),$$
poiché $\langle u, v \rangle \ge -1$ e $\sin a \sin b > 0$. La funzione arcocoseno è decrescente su $[-1, 1]$, quindi $d(x, z) \le a + b$.

L'uguaglianza vale esattamente quando $\langle u, v \rangle = -1$, cioè quando $v = -u$. Allora $x$, $y$ e $z$ appartengono alla circonferenza massima per $y$ nel piano generato da $y$ e $u$. Il punto $x$ si trova all'angolo $a$ da una parte di $y$ e $z$ all'angolo $b$ dall'altra parte, quindi $y$ appartiene all'arco $xz$.
:::

::: lean thm:sph-triangle-inequality
:::

Quindi $(S^2, d)$ è uno spazio metrico, e gli archi delle circonferenze massime sono i suoi cammini più corti. Hanno il ruolo che nel piano hanno i segmenti.

::: check chk:sph-great-circles
1. Calcola $d(x, y)$ per $x = (1, 0, 0)$ e $y = (1, 1, 0)/\sqrt{2}$, e per $x = (0, 0, 1)$ e $y = (0, 0, -1)$.
2. Trova un polo della circonferenza massima per $(1, 0, 0)$ e $(0, 0, 1)$. Quale coordinata è $0$ su questa circonferenza?
3. Dove si intersecano le circonferenze massime $x_3 = 0$ e $x_1 = 0$?
:::
