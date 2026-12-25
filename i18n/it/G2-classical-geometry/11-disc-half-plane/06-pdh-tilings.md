---
title: orocicli e tassellazioni
source: content/G2-classical-geometry/11-disc-half-plane/06-pdh-tilings.md
source_hash: "ab2ac421"
translator: agent
reviewed_by: ""
---

Nel piano euclideo le circonferenze di raggio grande sembrano rette, e le curve a distanza fissa da una retta sono rette. Nel piano iperbolico nessuna delle due affermazioni è vera. Da ciascuna nasce una nuova specie di curva, che nei modelli è una circonferenza euclidea.

## orocicli e curve equidistanti

::: definition def:pdh-horocycle (Orociclo) {lean="none: the definition uses connected curves that meet lines at right angles, which this library has not defined yet"}
Sia $p$ un punto ideale. Un **orociclo** con centro $p$ è una curva connessa che incontra ogni retta con estremo $p$ ad angolo retto.
:::

In $\mathbb{U}$ con $p = \infty$, le rette con estremo $p$ sono le semirette verticali, quindi un orociclo ha tangente orizzontale in ogni punto ed è una retta $\operatorname{Im} z = c$. Un'isometria di Möbius che porta $\infty$ in un punto reale $p$ manda questa retta in una circonferenza per $p$ che tocca l'asse reale in quel punto. In $\mathbb{D}$ gli orocicli sono le circonferenze interne a $\mathbb{D}$ che toccano la circonferenza unitaria, come nella @fig:pdh-horocycles. La circonferenza con punto più basso $i$ e raggio euclideo $\rho$ è una circonferenza iperbolica, e quando $\rho$ cresce tende all'orociclo $\operatorname{Im} z = 1$. Quindi un orociclo è una circonferenza il cui centro è all'infinito. Le isometrie paraboliche $z \mapsto z + t$ (@def:hyb-parabolic) spostano ciascun orociclo $\operatorname{Im} z = c$ lungo sé stesso, come le rotazioni attorno a un punto spostano ciascuna circonferenza attorno a quel punto lungo sé stessa. L'arco di $\operatorname{Im} z = c$ da $x_1 + ic$ a $x_2 + ic$ ha lunghezza $|x_2 - x_1|/c$, quindi due rette con estremo $\infty$ si avvicinano salendo, e la loro distanza tende a $0$, come nella @def:hyb-limiting-parallel.

::: definition def:pdh-equidistant (Curva equidistante) {lean="none: the definition uses the distance from a point to a line, which this library has not defined yet"}
Sia $\ell$ una retta e $h > 0$. Una **curva equidistante** di $\ell$ è l'insieme dei punti che stanno da una parte di $\ell$ la cui distanza da $\ell$ è $h$. La distanza da $z$ a $\ell$ è la minima distanza da $z$ a un punto di $\ell$.
:::

Prendiamo come $\ell$ l'asse immaginario di $\mathbb{U}$, e $z = s e^{i\varphi}$ con $0 < \varphi < \pi/2$. L'isometria $z \mapsto z/s$ lascia invariata $\ell$, quindi possiamo prendere $s = 1$. Per un punto $iy$ di $\ell$,
$$\cosh d(e^{i\varphi}, iy) = 1 + \frac{\cos^2 \varphi + (y - \sin \varphi)^2}{2 y \sin \varphi} = \frac{1 + y^2}{2 y \sin \varphi} \ \ge\ \frac{1}{\sin \varphi},$$
con uguaglianza per $y = 1$. Quindi la distanza da $s e^{i\varphi}$ a $\ell$ è $h$ con $\cosh h = 1/\sin \varphi$, e le curve equidistanti di $\ell$ sono le semirette $\arg z = \varphi$ da $0$. Hanno gli stessi estremi di $\ell$, ma non sono rette, poiché non incontrano l'asse reale ad angolo retto. In $\mathbb{D}$ le curve equidistanti di un diametro sono archi di circonferenze per i suoi due estremi.

::: figure fig:pdh-horocycles {fig=g2-pdh-horocycles width=0.5}
orocicli con centro $1$ (circonferenze che toccano la circonferenza unitaria in $1$) e curve equidistanti del diametro da $-i$ a $i$ (in evidenza), che sono archi per $\pm i$.
:::

## Triangoli ideali

::: definition def:pdh-ideal-triangle (Triangolo ideale)
Un **triangolo ideale** ha tre punti ideali come vertici e le tre rette che li uniscono come lati. La @fig:pdh-ideal ne mostra uno in $\mathbb{U}$.
:::

::: lean def:pdh-ideal-triangle
:::

::: proposition prop:pdh-ideal-area (Triangoli ideali) {lean="none: the proof needs the area of a triangle as its defect, which this library has not stated yet"}
Tutti i triangoli ideali sono congruenti, e ciascuno ha area $\pi$.
:::

::: proof
Siano $p$, $q$, $r$ i vertici in $\mathbb{U}$. L'applicazione $T(z) = (z, q; p, r)$ della dimostrazione della @prop:pdh-three-points manda $p$, $q$, $r$ in $0$, $1$, $\infty$, e per il @lem:pmap-cross-ratio-coordinates ha la forma $z \mapsto (az + b)/(cz + d)$ con $a$, $b$, $c$, $d$ reali. Se $ad - bc > 0$, $T$ è un'isometria. Se $ad - bc < 0$, l'applicazione $z \mapsto T(\overline{z})$ è un'isometria (@thm:pdh-half-plane-isometries), e coincide con $T$ sulla retta reale. In entrambi i casi un'isometria manda il triangolo nel triangolo ideale con vertici $0$, $1$, $\infty$. La sua area è $\pi$ per il @thm:pdh-area-defect.
:::

::: figure fig:pdh-ideal {fig=g2-pdh-ideal width=0.62}
Il triangolo ideale con vertici $-1$, $1$ e $\infty$ in $\mathbb{U}$ (in evidenza). Si estende all'infinito, ma la sua area è $\int_{-1}^{1} dx / \sqrt{1 - x^2} = \pi$.
:::

Gli angoli di un triangolo ideale non si possono rimpicciolire, quindi $\pi$ è l'area massima di un triangolo.

## Tassellazioni regolari

::: definition def:pdh-regular-tiling (Tassellazione regolare) {lean="none: the definition uses convex polygons that tile the hyperbolic plane, which this library has not defined yet"}
Una **tassellazione regolare** $\{p, q\}$ del piano iperbolico è una famiglia di poligoni convessi congruenti che ricoprono il piano. Ciascuno ha $p$ lati uguali e $p$ angoli uguali, due di essi si incontrano solo in un vertice comune o in un lato comune, e $q$ di essi si incontrano in ogni vertice.
:::

::: theorem thm:pdh-tilings (Le tassellazioni regolari) {lean="none: the statement uses regular tilings, which this library has not defined yet"}
Per $p, q \ge 3$ esiste una tassellazione regolare $\{p, q\}$ del piano iperbolico esattamente quando
$$\frac{1}{p} + \frac{1}{q} < \frac{1}{2}.$$
Le sue piastrelle hanno area $(p - 2)\pi - 2\pi p / q$, e la distanza $R$ dal centro di una piastrella ai suoi vertici soddisfa $\cosh R = \cot(\pi/p) \cot(\pi/q)$.
:::

::: proof
I $q$ angoli in un vertice sono uguali e hanno somma $2\pi$, quindi ogni angolo di una piastrella è $2\pi/q$. Dividiamo una piastrella in $p - 2$ triangoli con le diagonali uscenti da un vertice. Gli angoli dei triangoli formano gli angoli della piastrella, quindi per il @thm:pdh-area-defect
$$\operatorname{area} = (p - 2)\pi - p \cdot \frac{2\pi}{q},$$
e questo numero è positivo esattamente quando $1/p + 1/q < 1/2$.

Viceversa, supponiamo $1/p + 1/q < 1/2$. Allora $\pi/p + \pi/q < \pi/2$, quindi $\tan(\pi/p) \tan(\pi/q) < 1$, ed esiste $R > 0$ con $\cosh R = \cot(\pi/p) \cot(\pi/q)$. Consideriamo $p$ punti $V_k = \tanh(R/2) e^{2\pi i k/p}$ in $\mathbb{D}$, alla distanza $R$ da $0$, e uniamoli in ordine con segmenti. Sia $M$ il punto medio di $V_0 V_1$. La riflessione rispetto alla retta $OM$ scambia $V_0$ e $V_1$, quindi il triangolo $O M V_0$ ha un angolo retto in $M$, e il suo angolo in $O$ è $\pi/p$. Sia $\theta$ l'angolo in $V_0$. Il teorema del coseno per gli angoli (@thm:hyb-dual-law-cosines), con l'angolo retto opposto al lato $O V_0$, dà
$$0 = -\cos \frac{\pi}{p} \cos \theta + \sin \frac{\pi}{p} \sin \theta \cosh R,$$
quindi $\cot \theta = \tan(\pi/p) \cosh R = \cot(\pi/q)$, e $\theta = \pi/q$. Quindi il poligono ha angoli $2\pi/q$. Le rotazioni di centro $0$ e angolo $2\pi/p$ e le riflessioni rispetto ai suoi lati generano un gruppo di isometrie. Il teorema del poligono di Poincaré [@poincare1882; @ratcliffe2019] dimostra che le immagini del poligono con questo gruppo ricoprono $\mathbb{D}$ e si incontrano solo per lati e vertici. Qui non dimostriamo questo teorema. La @fig:pdh-opening mostra il caso $\{7, 3\}$.
:::

Per $\{7, 3\}$ la formula dà $\cosh R = \cot(\pi/7) \cot(\pi/3) \approx 1.199$, quindi $R \approx 0.621$ e i vertici stanno su $|z| = \tanh(R/2) \approx 0.301$. Ciascuna piastrella ha area $5\pi - 14\pi/3 = \pi/3$. Nel piano lo stesso conteggio degli angoli dà $1/p + 1/q = 1/2$ e tre tassellazioni $\{3, 6\}$, $\{4, 4\}$ e $\{6, 3\}$.

## La tassellazione modulare {#sec:pdh-complex link=N5}

L'analisi complessa usa il semipiano con un gruppo di applicazioni a coefficienti interi. Sia $\Delta$ il triangolo di $\mathbb{U}$ con vertici $i$, $\omega = e^{i\pi/3}$ e $\infty$. I suoi lati stanno sulle rette $\operatorname{Re} z = 0$, $\operatorname{Re} z = 1/2$ e $|z| = 1$, e i suoi angoli sono $\pi/2$ in $i$, $\pi/3$ in $\omega$ e $0$ in $\infty$. Per il @thm:pdh-area-defect la sua area è $\pi - \pi/2 - \pi/3 = \pi/6$. Le riflessioni rispetto ai suoi lati sono
$$s_1(z) = -\overline{z}, \qquad s_2(z) = 1 - \overline{z}, \qquad s_3(z) = 1/\overline{z}.$$
I prodotti $s_2 s_1(z) = z + 1$ e $s_3 s_1(z) = -1/z$ hanno matrici intere di determinante $1$, e generano l'azione del gruppo modulare della @def:ell-modular-group, che agisce su $\mathbb{U}$ mediante applicazioni di Möbius (@def:conf-mobius). Le immagini di $\Delta$ con il gruppo generato da $s_1$, $s_2$, $s_3$ tassellano $\mathbb{U}$, come nella @fig:pdh-modular. L'unione di $\Delta$ e $s_1(\Delta)$ è il dominio fondamentale della @prop:ell-fundamental-domain, di area $\pi/3$.

::: figure fig:pdh-modular {fig=g2-pdh-modular width=0.9}
La tassellazione di $\mathbb{U}$ con il triangolo $\Delta$ con angoli $\pi/2$, $\pi/3$ e $0$ (in evidenza) e le sue immagini con le riflessioni rispetto ai lati. Ciascuna piastrella ha area $\pi/6$.
:::

Le biiezioni olomorfe di $\mathbb{D}$ sono le applicazioni del @thm:conf-disc-automorphisms, che sono le isometrie del @thm:pdh-disc-isometries che conservano l'orientamento. La distanza della @def:conf-hyperbolic-distance è la nostra distanza, poiché $d(z, w) = d(0, \varphi_w(z)) = 2 \operatorname{artanh} |\varphi_w(z)|$. Il lemma di Schwarz-Pick (@thm:conf-schwarz-pick) afferma quindi che un'applicazione olomorfa di $\mathbb{D}$ in sé non aumenta la distanza iperbolica.

::: check chk:pdh-tilings
1. Trova l'orociclo di $\mathbb{U}$ con centro $0$ che passa per $i$.
2. Quali tra $\{3, 7\}$, $\{4, 4\}$, $\{5, 4\}$ e $\{3, 6\}$ sono tassellazioni iperboliche? Per ciascuna di queste calcola l'area della piastrella.
3. Dimostra che $s_3 s_2$ ha ordine $3$.
:::
