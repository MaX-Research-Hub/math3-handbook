---
title: Area
source: content/G2-classical-geometry/07-spherical-geometry/04-sph-area.md
source_hash: "d7071fd0"
translator: agent
reviewed_by: ""
---

L'area di un triangolo sferico dipende solo dai suoi angoli. Prendiamo dall'analisi tre fatti sull'area:

- la sfera intera ha area $4\pi$, come dimostrò Archimede [@heath1897];
- l'area è additiva: se due regioni si incontrano solo lungo archi, l'area della loro unione è la somma delle loro aree, e un arco ha area $0$;
- un'isometria conserva l'area.

Dall'additività, una regione contenuta in un'altra ha area minore o uguale.

## Fusi

Due circonferenze massime per un punto $x$ si incontrano anche in $-x$, e dividono la sfera in quattro fusi, come nella @fig:sph-lune.

::: definition def:sph-lune (Fuso)
Un **fuso** è la regione compresa tra due semicirconferenze massime da un punto $x$ al suo antipodo $-x$. Il suo angolo è l'angolo $\theta$ tra le due semicirconferenze in $x$, con $0 < \theta < 2\pi$.
:::

::: lean def:sph-lune
:::

::: figure fig:sph-lune {fig=g2-sph-lune width=0.38}
Un fuso con angolo $\theta$ tra il polo nord $N$ e il polo sud $-N$. La sua area è $2\theta$.
:::

::: proposition prop:sph-lune-area (L'area di un fuso) {lean="none: the proof needs the area measure on the sphere, and it is long"}
Un fuso con angolo $\theta$ ha area $2\theta$.
:::

::: proof
Le rotazioni mandano ogni fuso in ogni altro fuso con lo stesso angolo, quindi la sua area è una funzione $f(\theta)$ del suo angolo.

Due fusi con angoli $\theta$ e $\varphi$ posti uno accanto all'altro formano un fuso con angolo $\theta + \varphi$, quindi $f(\theta + \varphi) = f(\theta) + f(\varphi)$ quando $\theta + \varphi < 2\pi$. I fusi con angolo $2\pi/n$ tra $n$ meridiani, agli angoli $2\pi k/n$, coprono la sfera e si incontrano lungo archi, quindi $n f(2\pi/n) = 4\pi$. L'additività dà allora $f(2\pi k/n) = 4\pi k/n$ per $0 < k < n$.

La funzione $f$ cresce, perché un fuso contiene ogni fuso con un angolo minore che ha lo stesso vertice e un lato comune. Per ogni $\theta$ e ogni $n$, scegliamo $k$ con $2\pi k/n \le \theta < 2\pi (k + 1)/n$. Allora $4\pi k/n \le f(\theta) \le 4\pi(k + 1)/n$. I due estremi distano al più $4\pi/n$ da $2\theta$, e $n$ è arbitrario, quindi $f(\theta) = 2\theta$.
:::

## Teorema di Girard

Un triangolo sferico $ABC$ delimita la regione $T$ dei punti che, per ogni lato, stanno dalla stessa parte del vertice opposto. Con il triangolo polare della @def:sph-polar-triangle,
$$T = \{ x \in S^2 : \langle x, A' \rangle \ge 0, \ \langle x, B' \rangle \ge 0, \ \langle x, C' \rangle \ge 0 \}.$$
L'area del triangolo è l'area di $T$.

::: definition def:sph-excess (Eccesso sferico)
L'**eccesso sferico** di un triangolo con angoli $A$, $B$, $C$ è $A + B + C - \pi$.
:::

::: lean def:sph-excess
:::

::: theorem thm:sph-girard (Teorema di Girard) {lean="none: the proof needs the area of a lune, which this library has not stated yet"}
L'area di un triangolo sferico è il suo eccesso sferico:
$$\operatorname{area}(T) = A + B + C - \pi.$$
:::

Questo enunciato è il **teorema di Girard**. La @fig:sph-girard mostra la dimostrazione.

::: proof
Le tre circonferenze massime dei lati dividono la sfera in otto triangoli. Ogni punto $x$ che non appartiene a nessuna delle circonferenze dà i tre segni di $\langle x, A' \rangle$, $\langle x, B' \rangle$, $\langle x, C' \rangle$, e a ogni regione corrisponde uno schema di segni. Il triangolo $T$ ha lo schema $(+, +, +)$. Siano $T_A$, $T_B$, $T_C$ le regioni con gli schemi $(-, +, +)$, $(+, -, +)$, $(+, +, -)$. L'applicazione antipodale cambia tutti e tre i segni, quindi le altre quattro regioni sono $-T$, $-T_A$, $-T_B$, $-T_C$.

La regione dove $\langle x, B' \rangle \ge 0$ e $\langle x, C' \rangle \ge 0$ è il fuso in $A$ tra le semicirconferenze per $B$ e per $C$, con angolo $A$. È l'unione di $T$ e $T_A$. Per la @prop:sph-lune-area, applicata anche in $B$ e $C$,
$$\operatorname{area}(T) + \operatorname{area}(T_A) = 2A, \quad \operatorname{area}(T) + \operatorname{area}(T_B) = 2B, \quad \operatorname{area}(T) + \operatorname{area}(T_C) = 2C.$$
Le otto regioni coprono la sfera, e l'applicazione antipodale è un'isometria, quindi
$$2 \bigl( \operatorname{area}(T) + \operatorname{area}(T_A) + \operatorname{area}(T_B) + \operatorname{area}(T_C) \bigr) = 4\pi.$$
Sommiamo le tre equazioni dei fusi e usiamo l'ultima equazione: $2 \operatorname{area}(T) + 2\pi = 2(A + B + C)$.
:::

::: figure fig:sph-girard {fig=g2-sph-girard width=0.5}
Le tre circonferenze massime dei lati di un triangolo $T$ dividono la sfera in $T$, i tre vicini $T_A$, $T_B$, $T_C$, e gli antipodi di questi quattro. Il fuso in $A$, in ombra chiara, è l'unione di $T$ e $T_A$.
:::

Ogni triangolo sferico ha somma degli angoli maggiore di $\pi$, poiché la sua area è positiva, e un triangolo piccolo ha somma degli angoli vicina a $\pi$. Su una sfera di raggio $R$ l'area è $R^2(A + B + C - \pi)$.

## Nessun triangolo simile

::: corollary cor:sph-no-similar (Angoli uguali danno triangoli congruenti) {lean="none: the proof needs the dual law of cosines, which this library has not stated yet"}
Se due triangoli sferici $ABC$ e $A_1 B_1 C_1$ hanno angoli uguali nei vertici corrispondenti, allora un'isometria della sfera manda $A$, $B$, $C$ in $A_1$, $B_1$, $C_1$.
:::

::: proof
Per il @thm:sph-dual-law-cosines, $\cos a = (\cos A + \cos B \cos C)/(\sin B \sin C)$, e lo stesso vale per $b$ e $c$. Quindi i due triangoli hanno lati uguali. Siano $N$ e $N_1$ le matrici con colonne $A, B, C$ e $A_1, B_1, C_1$. La matrice $N^{\mathsf{T}} N$ ha elementi $1$ sulla diagonale e i coseni dei lati altrove, quindi $N^{\mathsf{T}} N = N_1^{\mathsf{T}} N_1$. Sia $Q = N_1 N^{-1}$. Allora
$$Q^{\mathsf{T}} Q = N^{-\mathsf{T}} N_1^{\mathsf{T}} N_1 N^{-1} = N^{-\mathsf{T}} N^{\mathsf{T}} N N^{-1} = I,$$
quindi $Q$ è ortogonale, e manda $A$, $B$, $C$ in $A_1$, $B_1$, $C_1$.
:::

Confronta il @thm:hax-parallel-equivalents: la sfera non ha rette parallele e non ha triangoli simili di dimensioni diverse.

## Formula di Eulero

Adrien-Marie Legendre usò il teorema di Girard nel 1794 per dimostrare la formula di Eulero per i poliedri [@legendre1794]. Un poligono convesso sulla sfera con $n$ lati contenuto in un emisfero si divide in $n - 2$ triangoli con gli archi che escono da un vertice. Le somme dei loro angoli danno la somma degli angoli del poligono. Quindi per il @thm:sph-girard, la sua area è la somma dei suoi angoli meno $(n - 2)\pi$.

::: theorem thm:sph-legendre-euler (Formula di Eulero) {lean="none: the statement uses the vertices, edges and faces of a convex polyhedron, which this library has not defined yet"}
Un poliedro convesso con $V$ vertici, $E$ spigoli e $F$ facce soddisfa $V - E + F = 2$.
:::

::: proof
Spostiamo il poliedro in modo che $0$ sia al suo interno. L'applicazione $x \mapsto x / |x|$ manda il suo bordo biunivocamente sulla sfera. Uno spigolo e il punto $0$ determinano un piano per $0$, quindi ogni spigolo va in un arco di una circonferenza massima. Ogni faccia con $n$ lati va in un poligono sferico convesso con $n$ lati. Le immagini delle facce coprono la sfera e si incontrano solo lungo archi. Sommiamo le aree di tutte le facce:
$$4\pi = \sum_{\text{facce}} \bigl( \text{somma degli angoli} - (n - 2)\pi \bigr).$$
In ogni vertice gli angoli delle facce hanno somma $2\pi$, poiché le immagini delle facce riempiono un intorno dell'immagine del vertice. Quindi le somme degli angoli danno $2\pi V$. Ogni spigolo appartiene a due facce, quindi i numeri $n$ hanno somma $2E$, e i termini $2\pi$ hanno somma $2\pi F$. Quindi $4\pi = 2\pi V - 2\pi E + 2\pi F$. Dividiamo per $2\pi$.
:::

Eulero enunciò la formula nel 1758 [@euler1758]. La dimostrazione mostra che è un fatto sulla sfera e non sulle facce piane.

::: check chk:sph-area
1. Un fuso ha angolo $\pi/3$. Quale frazione della sfera copre?
2. Un triangolo sferico ha angoli $\pi/2$, $\pi/3$ e $\pi/4$. Trova la sua area.
3. Un triangolo sferico può avere angoli $\pi/2$, $\pi/4$ e $\pi/4$?
:::
