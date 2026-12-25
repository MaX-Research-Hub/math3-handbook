---
title: Il semipiano
source: content/G2-classical-geometry/11-disc-half-plane/04-pdh-half-plane.md
source_hash: "82bef605"
translator: agent
reviewed_by: ""
---

Un'applicazione di Möbius che manda la circonferenza unitaria in una retta manda il disco in un semipiano. Otteniamo così una seconda immagine del piano iperbolico, in cui le isometrie sono le matrici reali.

::: definition def:pdh-half-plane (Modello del semipiano)
Sia $\mathbb{U} = \{ z \in \mathbb{C} : \operatorname{Im} z > 0 \}$ e sia $\psi(z) = i (1 + z)/(1 - z)$. Il **modello del semipiano** è $\mathbb{U}$ con la distanza $d(\psi z, \psi w) = d(z, w)$ di $\mathbb{D}$ e con le immagini delle rette di $\mathbb{D}$ come sue rette.
:::

::: lean def:pdh-half-plane
:::

Chiamiamo $\psi$ l'applicazione di Cayley. I punti ideali di $\mathbb{U}$ sono i numeri reali e il punto $\infty$.

::: proposition prop:pdh-cayley-map (L'applicazione di Cayley) {lean="none: this library has not stated it yet"}
L'applicazione $\psi$ è un'applicazione di Möbius, e per $z$ e $w$ in $\mathbb{C} \setminus \{ 1 \}$
$$\operatorname{Im} \psi(z) = \frac{1 - |z|^2}{|1 - z|^2}, \qquad \psi(z) - \psi(w) = \frac{2 i (z - w)}{(1 - z)(1 - w)}.$$
Quindi $\psi$ manda $\mathbb{D}$ su $\mathbb{U}$ e la circonferenza unitaria sulla retta reale con $\infty$. Manda $0$, $1$, $-1$ in $i$, $\infty$, $0$.
:::

::: proof
Moltiplichiamo $\psi(z) = i(1 + z)/(1 - z)$ per $(1 - \overline{z})/(1 - \overline{z})$. Il numeratore diventa $i(1 + z - \overline{z} - |z|^2)$, la cui parte immaginaria è $1 - |z|^2$, e il denominatore diventa $|1 - z|^2$. Per la seconda formula, $(1 + z)(1 - w) - (1 + w)(1 - z) = 2(z - w)$. Quindi $\operatorname{Im} \psi(z) > 0$ esattamente quando $|z| < 1$, e $\psi$ manda $\mathbb{D}$ in $\mathbb{U}$. La sua inversa $w \mapsto (w - i)/(w + i)$ manda $\mathbb{U}$ in $\mathbb{D}$, poiché $|w - i| < |w + i|$ quando $\operatorname{Im} w > 0$.
:::

## Distanza e rette

::: theorem thm:pdh-distance-half-plane (Distanza nel semipiano)
Per $z$ e $w$ in $\mathbb{U}$,
$$\cosh d(z, w) = 1 + \frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w}.$$
:::

::: proof
Siano $z = \psi(\zeta)$ e $w = \psi(\omega)$. Per la @prop:pdh-cayley-map,
$$\frac{|z - w|^2}{2 \operatorname{Im} z \operatorname{Im} w} = \frac{4 |\zeta - \omega|^2}{|1 - \zeta|^2 |1 - \omega|^2} \cdot \frac{|1 - \zeta|^2 |1 - \omega|^2}{2 (1 - |\zeta|^2)(1 - |\omega|^2)} = \frac{2 |\zeta - \omega|^2}{(1 - |\zeta|^2)(1 - |\omega|^2)},$$
che è $\cosh d(\zeta, \omega) - 1$ per la @prop:pdh-distance-disc.
:::

::: lean thm:pdh-distance-half-plane
:::

Per due punti $i a$ e $i b$ sull'asse immaginario, con $0 < a < b$, la formula dà $\cosh d = (a^2 + b^2)/(2ab) = \cosh \ln(b/a)$, quindi
$$d(i a, i b) = \ln \frac{b}{a}.$$
In particolare $d(i, 2i) = \ln 2$, e l'asse reale è infinitamente lontano da ogni punto. L'applicazione $\psi$ è un'applicazione di Möbius, quindi conserva gli angoli e trasforma le circonferenze generalizzate in circonferenze generalizzate. Le rette di $\mathbb{D}$ incontrano la circonferenza unitaria ad angolo retto, quindi le rette di $\mathbb{U}$ sono le parti in $\mathbb{U}$ delle circonferenze generalizzate che incontrano la retta reale ad angolo retto. Sono le semirette verticali e le semicirconferenze con il centro sulla retta reale, come nella @fig:pdh-half-plane.

::: figure fig:pdh-half-plane {fig=g2-pdh-half-plane width=0.9}
A sinistra: le rette di $\mathbb{D}$, con il diametro da $-1$ a $1$ (in evidenza). A destra: le loro immagini tramite l'applicazione di Cayley $\psi$. Il diametro in evidenza diventa l'asse immaginario, e le rette con estremo $1$ diventano semirette verticali.
:::

## Le isometrie

::: theorem thm:pdh-half-plane-isometries (Le isometrie del semipiano) {lean="none: the proof is long and is left to a later pass"}
Le isometrie di $\mathbb{U}$ sono le applicazioni
$$z \mapsto \frac{a z + b}{c z + d} \quad (ad - bc > 0) \qquad \text{e} \qquad z \mapsto \frac{a \overline{z} + b}{c \overline{z} + d} \quad (ad - bc < 0),$$
con $a$, $b$, $c$, $d$ reali. Le prime conservano l'orientamento e formano un gruppo isomorfo a $\mathrm{PSL}_2(\mathbb{R}) = \mathrm{SL}_2(\mathbb{R}) / \{ \pm I \}$.
:::

::: proof
Per $a$, $b$, $c$, $d$ reali e $T(z) = (az + b)/(cz + d)$,
$$\operatorname{Im} T(z) = \frac{(ad - bc) \operatorname{Im} z}{|cz + d|^2}, \qquad T(z) - T(w) = \frac{(ad - bc)(z - w)}{(cz + d)(cw + d)}.$$
Se $ad - bc > 0$, la prima formula mostra che $T$ manda $\mathbb{U}$ in sé, e allora i fattori si semplificano nel @thm:pdh-distance-half-plane, quindi $T$ è un'isometria. La riflessione $z \mapsto -\overline{z}$ è un'isometria, e un'applicazione del secondo tipo è questa riflessione seguita da una del primo tipo, poiché $(a \overline{z} + b)/(c \overline{z} + d) = (-a(-\overline{z}) + b)/(-c(-\overline{z}) + d)$.

Viceversa, ogni isometria è un prodotto di al massimo tre riflessioni (@thm:hyb-three-reflections), quindi basta mostrare che ogni riflessione di $\mathbb{U}$ ha la seconda forma. Una riflessione di $\mathbb{D}$ è l'inversione $\iota$ rispetto a una retta $K$ di $\mathbb{D}$ (@thm:pdh-disc-isometric). L'applicazione $\psi \iota \psi^{-1}$ è anti-Möbius, fissa ogni punto della circonferenza generalizzata $\psi(K)$, e non è l'identità. L'inversione rispetto a $\psi(K)$ ha le stesse proprietà. Il prodotto delle due è un'applicazione di Möbius che fissa tre punti di $\psi(K)$, quindi è l'identità per la @prop:pdh-three-points, e la riflessione è l'inversione rispetto a $\psi(K)$. Per la semicirconferenza con centro $x_0$ e raggio $r$ questa è
$$z \mapsto x_0 + \frac{r^2}{\overline{z} - x_0} = \frac{x_0 \overline{z} + r^2 - x_0^2}{\overline{z} - x_0},$$
con determinante $-r^2 < 0$. Per la retta verticale $\operatorname{Re} z = x_0$ è $z \mapsto 2x_0 - \overline{z}$, con determinante $-1$.

Le matrici reali agiscono come nel @thm:pdh-inversive-mobius, e un prodotto di matrici reali è reale, con il prodotto dei determinanti. Quindi le isometrie sono le applicazioni dell'elenco. Una matrice reale di determinante positivo è un multiplo positivo di una matrice in $\mathrm{SL}_2(\mathbb{R})$, e due matrici di $\mathrm{SL}_2(\mathbb{R})$ danno la stessa applicazione solo se differiscono per il fattore $\pm 1$ (@prop:pmap-pgl-kernel).
:::

I tre tipi del @thm:hyb-classification sono facili da vedere in $\mathbb{U}$. L'applicazione $z \mapsto z + 1$ fissa solo $\infty$, quindi è parabolica. L'applicazione $z \mapsto 2z$ fissa i punti ideali $0$ e $\infty$, quindi è una traslazione lungo l'asse immaginario, di $\ln 2$. L'applicazione $z \mapsto (z \cos \theta + \sin \theta)/(-z \sin \theta + \cos \theta)$ fissa $i$, quindi è ellittica. La sua derivata in $i$ è $e^{2i\theta}$, quindi è la rotazione attorno a $i$ dell'angolo $2\theta$.

## Distanza dal birapporto

::: proposition prop:pdh-distance-cross-ratio (Distanza e birapporto) {lean="none: this library has not stated it yet"}
Sia $z \ne w$ in $\mathbb{U}$, e siano $p$ e $q$ gli estremi della retta per loro. Allora
$$d(z, w) = \big| \ln (z, w; p, q) \big|,$$
con il birapporto della @def:pmap-cross-ratio per numeri complessi.
:::

::: proof
Un'isometria $T$ del primo tipo manda $p$ e $q$ in $0$ e $\infty$. Per $p$ e $q$ reali prendiamo $T(z) = \pm (z - p)/(z - q)$, con il segno che rende il determinante positivo; prendiamo $T(z) = z - p$ quando $q = \infty$, e $T(z) = -1/(z - q)$ quando $p = \infty$. Conserva la distanza e il birapporto (@thm:pmap-cross-ratio-invariant). La retta per $T z$ e $T w$ ha estremi $0$ e $\infty$, quindi è l'asse immaginario, e $T z = i a$ e $T w = i b$. Per il @lem:pmap-cross-ratio-coordinates,
$$(ia, ib; 0, \infty) = \frac{0 - ia}{0 - ib} = \frac{a}{b},$$
e $d(ia, ib) = |\ln(b/a)|$.
:::

::: check chk:pdh-half-plane
1. Calcola $d(i, 1 + i)$ in $\mathbb{U}$.
2. Trova la retta di $\mathbb{U}$ per $-1 + i$ e $1 + i$, e i suoi estremi.
3. Dimostra che $z \mapsto -1/z$ è un'isometria di $\mathbb{U}$ e trova il suo punto fisso.
:::
