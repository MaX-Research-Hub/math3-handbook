---
title: Il piano ellittico
source: content/G2-classical-geometry/07-spherical-geometry/06-sph-elliptic.md
source_hash: "8a6021a1"
translator: agent
reviewed_by: ""
---

Sulla sfera, due punti antipodali appartengono a infinite circonferenze massime, quindi l'assioma di incidenza I1 non vale. Rimediamo identificando ogni punto con il suo antipodo. Felix Klein lo chiamò piano ellittico nel 1871 [@klein1871].

::: definition def:sph-elliptic-plane (Piano ellittico)
Il **piano ellittico** ha come punti le coppie $\{ x, -x \}$ di punti antipodali di $S^2$. Le sue rette sono le circonferenze massime, ciascuna vista come l'insieme delle coppie che contiene. La distanza dei punti $\{ x, -x \}$ e $\{ y, -y \}$ è $\arccos |\langle x, y \rangle|$.
:::

::: lean def:sph-elliptic-plane
:::

La distanza è il minore tra $d(x, y)$ e $d(x, -y)$, quindi appartiene a $[0, \pi/2]$ e non dipende dalla scelta di $x$ e $y$ nelle loro coppie. Ogni coppia individua una retta per $0$, quindi il piano ellittico è l'insieme delle rette per $0$ in $\mathbb{R}^3$, e le sue rette sono i piani per $0$. La @fig:sph-elliptic mostra due modelli. Il Capitolo 8 studia questo insieme come piano proiettivo reale, senza distanza.

::: proposition prop:sph-elliptic-lines (Rette del piano ellittico) {lean="none: this library has not stated it yet"}
1. Due punti distinti del piano ellittico appartengono a esattamente una retta.
2. Due rette distinte del piano ellittico si incontrano in esattamente un punto.
3. Il piano ellittico è una geometria di incidenza senza rette parallele.
:::

::: proof
(1) Due punti distinti sono le coppie $\{ x, -x \}$ e $\{ y, -y \}$ con $y \ne \pm x$. Per la @prop:sph-great-circles-meet, esattamente una circonferenza massima contiene $x$ e $y$, e contiene anche $-x$ e $-y$.

(2) Per la @prop:sph-great-circles-meet, due circonferenze massime distinte si incontrano nei due punti $\pm u$, che formano un solo punto del piano ellittico.

(3) Il punto (1) è l'assioma I1. Ogni retta ha infiniti punti, quindi vale I2. Le coppie di $e_1$, $e_2$ e $e_3$ non appartengono a una sola retta, poiché $e_1$, $e_2$, $e_3$ non appartengono a un solo piano, quindi vale I3. Per il punto (2), nessuna coppia di rette è parallela.
:::

::: figure fig:sph-elliptic {fig=g2-sph-elliptic width=1}
(a) Un punto del piano ellittico è una coppia $x$, $-x$, qui unita da un segmento tratteggiato per $0$. Due circonferenze massime si incontrano in $u$ e $-u$, che formano un solo punto. (b) Ogni coppia ha un rappresentante nell'emisfero superiore chiuso, visto qui dall'alto come un disco. I punti opposti sul bordo, come $P$ e $P'$, formano un solo punto. Ogni retta è metà di una circonferenza massima, da un punto del bordo al punto opposto, e due rette si incontrano una volta.
:::

## Non è un piano di Hilbert

Il piano ellittico non ha parallele, quindi l'assioma di Playfair vale. Ma non è un piano di Hilbert, poiché in ogni piano di Hilbert la costruzione con gli angoli alterni dà una parallela per ogni punto fuori da una retta (@prop:hax-alternate-angles).

Non valgono infatti gli assiomi dell'ordine. Per il @thm:hax-plane-separation, una retta di un piano di Hilbert divide il piano in due lati, ma una retta del piano ellittico no. Sia $\ell$ la circonferenza massima di polo $n$, e siano $P$ e $Q$ punti non su $\ell$. Scegliamo i rappresentanti $x$ di $P$ e $y$ di $Q$ con $\langle x, n \rangle > 0$ e $\langle y, n \rangle > 0$. L'arco $xy$ è formato dai versori $(\lambda x + \mu y)/|\lambda x + \mu y|$ con $\lambda, \mu \ge 0$, quindi resta nell'emisfero aperto $\langle \cdot, n \rangle > 0$. Quindi $P$ e $Q$ sono uniti da un cammino che non incontra $\ell$, e i due lati non esistono.

I punti vicini a $\ell$ vengono dalla fascia $|\langle x, n \rangle| < \sin \varepsilon$ sulla sfera, con $x$ identificato a $-x$. Tagliamo la fascia in due punti antipodali e teniamone una metà. L'applicazione antipodale incolla i suoi due estremi e cambia il segno di $\langle x, n \rangle$, quindi si incolla con un mezzo giro. Quindi il piano ellittico contiene un nastro di Möbius e non è orientabile.

## Aree e triangoli

Un triangolo piccolo nel piano ellittico viene da due triangoli antipodali sulla sfera con gli stessi angoli. Il piano ellittico ha area $2\pi$, e il teorema di Girard vale così com'è. Quindi la somma degli angoli di ogni triangolo è maggiore di $\pi$. I Capitoli 10 e 11 costruiscono il piano iperbolico, dove è minore di $\pi$.

::: check chk:sph-elliptic
1. Calcola la distanza ellittica dei punti dati da $(1, 0, 0)$ e $(-1, 1, 0)/\sqrt{2}$.
2. Trova il punto in cui si incontrano le rette $x_1 = 0$ e $x_2 = x_3$ del piano ellittico.
3. Qual è la distanza massima tra due punti del piano ellittico?
:::
