---
title: Geodetiche da simmetrie
source: content/G8-riemannian-geometry/03-geodesics-exponential-map/07-rgeo-symmetry.md
source_hash: "10d27fcc"
translator: agent
reviewed_by: ""
---

L'equazione geodetica è non lineare e la maggior parte delle metriche non ha una formula per le sue soluzioni. Una simmetria aiuta in due modi: dà una quantità che rimane costante lungo ogni geodetica, oppure dà direttamente le geodetiche stesse.

::: proposition prop:rgeo-killing-clairaut (Quantità conservate)
Sia $X$ un campo di Killing su $M$ e sia $\gamma$ una geodetica. Allora $\langle X, \gamma' \rangle$ è costante lungo $\gamma$.
:::

::: proof
Per la @prop:lcc-killing, l'applicazione $v \mapsto \nabla_v X$ è antisimmetrica. Quindi
$$ \frac{d}{dt} \langle X, \gamma' \rangle = \langle \nabla_{\gamma'} X, \gamma' \rangle + \langle X, D_t \gamma' \rangle = 0 + 0 . $$
:::

::: example ex:rgeo-revolution (Metriche rotazionali)
La metrica $dr^2 + f(r)^2 d\theta^2$ con $f > 0$ ha il campo di Killing $\partial_\theta$. Quindi una geodetica $(r(t), \theta(t))$ ha la costante
$$ c = f(r)^2 \, \theta' . $$ {#eq:rgeo-clairaut}
Sia la velocità $1$ e sia $\psi$ l'angolo da $\partial_r$ a $\gamma'$. Allora $f \theta' = \sin \psi$, quindi $c = f \sin \psi$. Questa è la relazione di Clairaut (per il @thm:geo-clairaut). La velocità dà
$$ r'^2 = 1 - \frac{c^2}{f(r)^2} . $$ {#eq:rgeo-turning}
Quindi la geodetica resta dove $f \ge |c|$. Supponi che $f(r) = |c| > 0$ in un qualche istante. Allora in quell'istante $r' = 0$. La prima equazione dell'@eq:rgeo-geodesic è $r'' = f f' \theta'^2$ per l'@eq:lcc-warped-gamma. Se $f' \ne 0$, allora $r'' \ne 0$, quindi $r$ ha un massimo o un minimo stretto e la geodetica torna indietro. Se $f' = 0$, allora la circonferenza $r = \text{cost}$ è una geodetica con la stessa velocità, quindi $\gamma$ è questa circonferenza.
:::

Il toro di rotazione con raggi $2$ e $1$ ha $f(r) = 2 + \cos r$, con valori da $1$ a $3$. Una geodetica di velocità unitaria dall'equatore esterno con angolo $\psi$ rispetto al meridiano ha $c = 3 \sin \psi$. Per $|c| < 1$ attraversa il foro. Per $|c| = 1$ si avvicina sempre più all'equatore interno senza mai raggiungerlo. Per $1 < |c| < 3$ resta in una fascia attorno all'equatore esterno, come mostra la @fig:rgeo-clairaut. Per $|c| = 3$ è l'equatore esterno.

::: figure fig:rgeo-clairaut {fig=g8-rgeo-clairaut width=1.0}
Geodetiche di velocità unitaria sul toro di rotazione con raggi $2$ e $1$, a partire da un punto dell'equatore esterno, per $c = 0$, $0.8$, $1.5$ e $2.5$. (a) Le parti visibili sul toro. (b) Nelle coordinate $\theta$ e $r$. Le curve per $c = 0$ e $c = 0.8$ avvolgono il tubo. Le altre due tornano indietro a $r = \pm\frac{2\pi}{3}$ e $r = \pm\frac{\pi}{3}$, dove $2 + \cos r = c$.
:::

## Gruppi di Lie

Sia $G$ un gruppo di Lie con una metrica biinvariante. Per $X$ nell'algebra di Lie $\mathfrak{g}$, sia $\exp(tX)$ il sottogruppo a un parametro di G4 (@thm:lgp-exponential).

::: proposition prop:rgeo-lie-group (Geodetiche di una metrica biinvariante)
La geodetica con $\gamma(0) = g$ e $\gamma'(0) = dL_g X$ è $\gamma(t) = g \exp(tX)$, per ogni $t \in \mathbb{R}$. Quindi l'applicazione esponenziale riemanniana in $e$ è l'applicazione esponenziale del gruppo.
:::

::: proof
La curva $\gamma(t) = g \exp(tX)$ è una curva integrale del campo invariante a sinistra $X^L$. Per la @prop:lcc-biinvariant, $\nabla_{X^L} X^L = \frac12 [X^L, X^L] = 0$. Quindi $D_t \gamma' = \nabla_{X^L} X^L = 0$ lungo $\gamma$.
:::

L'@exr:rgeo-one-parameter dà una seconda dimostrazione. Usa solo il fatto che le traslazioni a sinistra e a destra sono isometrie, senza alcuna formula per $\nabla$. Per una metrica solo invariante a sinistra la proposizione è in generale falsa (@exr:rgeo-euler).

::: example ex:rgeo-so3 (Rotazioni)
Il gruppo $\mathrm{SO}(3)$ ha la metrica biinvariante $\langle A, B \rangle = \frac12 \operatorname{tr}(A^\top B)$ sulle matrici antisimmetriche. Una matrice antisimmetrica $A$ con $|A| = 1$ è della forma $x \mapsto n \times x$ per un versore $n$, e $\exp(tA)$ è la rotazione attorno a $n$ dell'angolo $t$. Quindi la geodetica da $g$ è $g \exp(tA)$: la rotazione $g$ seguita da una rotazione attorno a un asse fisso con velocità angolare costante $1$. Si chiude dopo il tempo $2\pi$. Quindi tutte le geodetiche di $\mathrm{SO}(3)$ sono chiuse e quelle di velocità unitaria hanno periodo $2\pi$.
:::

::: check chk:rgeo-symmetry
1. Quali quantità conservate una geodetica di $\mathbb{R}^n$ ottiene dalle traslazioni e dalle rotazioni?
2. Sul toro con raggi $2$ e $1$, una geodetica parte dall'equatore esterno con $\psi = 30^\circ$. Dove torna indietro?
3. Quali sono le geodetiche di un toro $\mathbb{R}^n/\mathbb{Z}^n$ come gruppo di Lie?
:::
