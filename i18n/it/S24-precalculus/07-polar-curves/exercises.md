---
title: Esercizi
source: content/S24-precalculus/07-polar-curves/exercises.md
source_hash: "7a56ec6d"
translator: agent
reviewed_by: ""
---

::: exercise exr:plr-convert {level=1}
(a) Trova le coordinate cartesiane dei punti con coordinate polari $\left(6, \frac{5\pi}{6}\right)$, $\left(2, -\frac{\pi}{4}\right)$ e $(5, 0)$. (b) Trova le coordinate polari, con $-\pi < \theta \le \pi$, di $(-2, -2)$, $(3, -3\sqrt{3})$ e $(-4, 0)$.
:::

::: exercise exr:plr-names {level=1}
Elenca tutti i nomi $(r, \theta)$ del punto $(0, 3)$ con $-2\pi \le \theta < 2\pi$, e trova le coordinate cartesiane dei punti di nome $\left(-1, \frac{\pi}{6}\right)$ e $\left(-3, -\frac{\pi}{2}\right)$.
:::

::: exercise exr:plr-equations {level=1}
Scrivi in forma cartesiana e identifica la curva: (a) $r = 5$; (b) $\theta = \frac{\pi}{3}$; (c) $r = 6\sin\theta$; (d) $r\sin\theta = 2$. Scrivi in forma polare: (e) $x^2 + y^2 = 4x$; (f) $x = 3$; (g) $y = -x$.
:::

::: exercise exr:plr-table {level=1}
Costruisci una tabella di $r = 2 + 2\sin\theta$ per $\theta = 0, \frac{\pi}{4}, \frac{\pi}{2}, \dots, \frac{7\pi}{4}$ e disegna la curva. Quale cardioide è, e di quale angolo è stata ruotata?
:::

::: exercise exr:plr-petals {level=1}
Quanti petali hanno le rose $r = \cos 5\theta$, $r = 4\sin 4\theta$ e $r = \cos 10\theta$? Scrivi l'equazione di una rosa con 8 petali e di una rosa con 9 petali.
:::

::: exercise exr:plr-triangle {level=2}
Dimostra che il triangolo con vertici $O$, $(r_1, \theta_1)$ e $(r_2, \theta_2)$, con $r_1, r_2 > 0$, ha area $\frac{1}{2}r_1r_2|\sin(\theta_2 - \theta_1)|$. Trova i lati e l'area del triangolo con vertici $O$, $\left(4, \frac{\pi}{6}\right)$ e $\left(6, \frac{\pi}{2}\right)$.
:::

::: exercise exr:plr-circle-general {level=2}
Siano $a$ e $b$ numeri, non entrambi nulli. Dimostra che $r = 2a\cos\theta + 2b\sin\theta$ è la circonferenza di centro $(a, b)$ passante per il polo.
:::

::: exercise exr:plr-directrix-right {level=2}
Il fuoco sia nel polo e sia $e > 0$. Dimostra che la conica con direttrice $x = p$, $p > 0$, ha equazione $r = \frac{ep}{1 + e\cos\theta}$, e che la conica con direttrice $y = -p$ ha equazione $r = \frac{ep}{1 - e\sin\theta}$.
:::

::: exercise exr:plr-identify {level=2}
Per ciascuna conica trova $e$ e $p$, identifica la curva e trova i suoi vertici in coordinate cartesiane: (a) $r = \frac{8}{4 + 3\cos\theta}$; (b) $r = \frac{5}{2 - 2\cos\theta}$; (c) $r = \frac{3}{1 + 2\cos\theta}$. Usa l'@exr:plr-directrix-right dove serve.
:::

::: exercise exr:plr-cardioid-chord {level=2}
Dimostra che ogni corda della cardioide $r = a(1 + \cos\theta)$ passante per il polo ha lunghezza $2a$.
:::

::: exercise exr:plr-mercury {level=2}
Mercurio ha $a = 57.9$ milioni di km ed $e = 0.206$. Scrivi la sua orbita in forma polare e usa la seconda legge di Keplero per confrontare la sua velocità attorno al Sole nel punto più vicino e in quello più lontano.
:::

::: exercise exr:plr-lemniscate {level=3}
Sia $a > 0$, $F_1 = (-a, 0)$ e $F_2 = (a, 0)$. Dimostra che l'insieme dei punti $P$ tali che $PF_1 \cdot PF_2 = a^2$ è la curva polare $r^2 = 2a^2\cos 2\theta$, la lemniscata di Bernoulli. Quali criteri di simmetria soddisfa?
:::

::: exercise exr:plr-cardioid-area {level=3}
Dimostra che per la cardioide $r = 1 + \cos\theta$ la somma dei settori $S_N$ della @sec:plr-roses vale $\frac{3\pi}{2}$ per ogni $N \ge 3$. Qual è l'area della cardioide $r = a(1 + \cos\theta)$?
:::

::: exercise exr:plr-rose-cartesian {level=3}
Dimostra che la rosa $r = \cos 2\theta$ è l'insieme dei punti $(x, y)$ tali che $(x^2 + y^2)^3 = (x^2 - y^2)^2$.
:::

::: exercise exr:plr-asymptotes {level=4}
Sia $e > 1$ e sia $\alpha$ l'angolo con $0 < \alpha < \frac{\pi}{2}$ e $\cos\alpha = \frac{1}{e}$. Dimostra che $\tan\alpha = \sqrt{e^2 - 1}$ e che questo numero è uguale a $\frac{b}{a}$ per l'iperbole $r = \frac{ep}{1 - e\cos\theta}$, con $a$ e $b$ come nel @thm:fdx-eccentricity. Spiega perché gli asintoti dell'iperbole puntano nelle direzioni $\pm\alpha$.
:::

::: exercise exr:plr-doubling-spiral {level=4}
La spirale $r = 2^{\theta/(2\pi)}$, per ogni $\theta$ reale, è una spirale logaritmica. (a) Dimostra che su ogni semiretta uscente dal polo le distanze dei suoi punti raddoppiano da uno al successivo, e che i punti arrivano vicini al polo quanto si vuole. (b) Dimostra che ruotare la spirale di un angolo qualsiasi $\beta$ produce la stessa curva che si ottiene ingrandendola dal polo del fattore $2^{-\beta/(2\pi)}$.
:::

## Parliamone

1. Un amico dice che un punto ha un'unica coppia di coordinate polari, così come ha un'unica coppia di coordinate cartesiane. Trova argomenti a favore e contro l'uso di molti nomi e di raggi negativi.
2. Per quali problemi le coordinate polari sono migliori di quelle cartesiane, e per quali sono peggiori? Pensa a un radar, alla pianta di una città, a un bersaglio per freccette e a una scacchiera.

Progetto: Disegna le curve $r = \cos\left(\frac{p}{q}\theta\right)$ con un programma per grafici, per frazioni come $\frac{1}{2}$, $\frac{2}{3}$ e $\frac{5}{3}$. Scopri fino a quale valore deve arrivare $\theta$ perché ogni curva si chiuda, e indovina una regola in termini di $p$ e $q$. Poi prova con $\sqrt{2}$.
