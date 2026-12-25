---
title: Composizione e coniugio
source: content/G2-classical-geometry/02-plane-isometries/05-ipl-composition.md
source_hash: "e5afd1ba"
translator: agent
reviewed_by: ""
---

La libertà della @prop:ipl-two-reflections trasforma i prodotti di isometrie in un gioco con le rette. Il primo esempio è il prodotto di due rotazioni attorno a punti diversi.

::: proposition prop:ipl-rotation-product (Prodotto di due rotazioni) {lean="none: the proof is long and is left to a later pass"}
Sia $P \ne Q$ e siano $\alpha$ e $\beta$ angoli strettamente compresi tra $0$ e $2\pi$.

1. Se $\alpha + \beta$ non è $2\pi$, allora $\rho_{Q, \beta} \rho_{P, \alpha}$ è la rotazione di $\alpha + \beta$ attorno a un punto $R$. Se $\alpha + \beta < 2\pi$, allora $R$ è il terzo vertice di un triangolo $PQR$ i cui angoli in $P$ e in $Q$ sono $\alpha/2$ e $\beta/2$.
2. Se $\alpha + \beta = 2\pi$, allora $\rho_{Q, \beta} \rho_{P, \alpha}$ è una traslazione.
:::

::: proof
Sia $\ell$ la retta $PQ$. Per la @prop:ipl-two-reflections possiamo scrivere $\rho_{P, \alpha} = \sigma_\ell \sigma_m$, dove $m$ passa per $P$ e l'angolo da $m$ a $\ell$ è $\alpha/2$. Allo stesso modo $\rho_{Q, \beta} = \sigma_n \sigma_\ell$, dove $n$ passa per $Q$ e l'angolo da $\ell$ a $n$ è $\beta/2$. Allora
$$\rho_{Q, \beta} \rho_{P, \alpha} = \sigma_n \sigma_\ell \sigma_\ell \sigma_m = \sigma_n \sigma_m.$$
Le rette $m$ e $n$ formano gli angoli $\alpha/2$ e $\beta/2$ con $\ell$, come nella @fig:ipl-rotations. Sono parallele esattamente quando $\alpha/2 + \beta/2 = \pi$, e allora il prodotto è una traslazione. Altrimenti si incontrano in un punto $R$, e l'angolo da $m$ a $n$ è $\alpha/2 + \beta/2$. Quindi il prodotto è la rotazione attorno a $R$ di $\alpha + \beta$.
:::

::: figure fig:ipl-rotations {fig=g2-ipl-rotations width=0.6}
Il prodotto di due rotazioni. La retta $m$ per $P$ forma l'angolo $\alpha/2$ con la retta $PQ$, e la retta $n$ per $Q$ forma l'angolo $\beta/2$. La rotazione $\rho_{P, \alpha}$ è $\sigma_\ell \sigma_m$, e $\rho_{Q, \beta}$ è $\sigma_n \sigma_\ell$. Il loro prodotto $\sigma_n \sigma_m$ è la rotazione attorno a $R$ di $\alpha + \beta$.
:::

Ora coniughiamo. In un gruppo, il coniugato di $h$ per $g$ è $g h g^{-1}$. Per le isometrie è l'applicazione $h$ vista attraverso $g$: essa fa in $g(P)$ ciò che $h$ fa in $P$.

::: proposition prop:ipl-conjugation (Coniugati di isometrie) {lean="none: this library has not stated it yet"}
Sia $g(x) = Ax + b$ un'isometria.

1. $g \tau_{\mathbf{v}} g^{-1} = \tau_{A\mathbf{v}}$.
2. $g \sigma_\ell g^{-1} = \sigma_{g(\ell)}$.
3. $g \rho_{P, \theta} g^{-1} = \rho_{g(P), \theta}$ se $g$ è diretta, e $\rho_{g(P), -\theta}$ se $g$ è opposta.
4. Il coniugato di una glissoriflessione con asse $\ell$ e vettore $\mathbf{v}$ è una glissoriflessione con asse $g(\ell)$ e vettore $A\mathbf{v}$.
:::

::: proof
(1) L'inversa è $g^{-1}(x) = A^{-1}(x - b)$, quindi $g \tau_{\mathbf{v}} g^{-1}(x) = A(A^{-1}(x - b) + \mathbf{v}) + b = x + A\mathbf{v}$.

(2) L'applicazione $h = g \sigma_\ell g^{-1}$ è opposta, dai determinanti. Essa fissa ogni punto $g(X)$ con $X$ su $\ell$. Questi punti formano la retta $g(\ell)$, per il @lem:ipl-lines-to-lines e poiché $g$ è una biiezione. Un'isometria opposta con una retta di punti fissi è una riflessione, per il @thm:ipl-chasles, quindi $h = \sigma_{g(\ell)}$.

(3) L'applicazione $h = g \rho_{P, \theta} g^{-1}$ è diretta e fissa $g(P)$, quindi è una rotazione attorno a $g(P)$. La sua parte lineare è $A R_\theta A^{-1}$. Questa coincide con $R_\theta$ se $A$ è una matrice di rotazione, poiché le matrici di rotazione commutano. È $R_{-\theta}$ se $A$ è una matrice di riflessione, poiché $S_\varphi R_\theta S_\varphi = R_{-\theta}$ per la formula $S_\beta S_\alpha = R_{2(\beta - \alpha)}$.

(4) Scriviamo la glissoriflessione come $\tau_{\mathbf{v}} \sigma_\ell$, e usiamo $g \tau_{\mathbf{v}} \sigma_\ell g^{-1} = (g \tau_{\mathbf{v}} g^{-1})(g \sigma_\ell g^{-1})$ con (1) e (2). Il vettore $A\mathbf{v}$ è parallelo a $g(\ell)$.
:::

La proposizione dà le [[conjugacy-class|classi di coniugio]] di $E(2)$. Ogni retta è $g(\ell)$ per una certa isometria $g$, quindi tutte le riflessioni sono coniugate. Due traslazioni sono coniugate esattamente quando i loro vettori hanno la stessa lunghezza. Due rotazioni di angoli $\theta$ e $\theta'$, con $\theta$ non multiplo di $2\pi$, sono coniugate esattamente quando $\theta' = \pm\theta$ a meno di un multiplo di $2\pi$. Due glissoriflessioni sono coniugate esattamente quando i loro vettori hanno la stessa lunghezza. In ogni caso la quantità che la classe conserva è una distanza o un angolo. Questa è la prima traccia di un principio del Capitolo 12: gli invarianti di una geometria sono le quantità che il suo gruppo conserva.

Ora troviamo i sottogruppi finiti di $E(2)$. Una figura limitata, come un fiore o la pianta di un edificio, ha un gruppo di simmetrie che non contiene traslazioni, e spesso il gruppo è finito. Ogni punto è il baricentro di un numero finito di punti, e le isometrie conservano i baricentri, perché sono affini: per pesi $\lambda_i$ con somma $1$,
$$g\Big(\sum_i \lambda_i x_i\Big) = A \sum_i \lambda_i x_i + b = \sum_i \lambda_i (A x_i + b) = \sum_i \lambda_i\, g(x_i).$$

::: theorem thm:ipl-leonardo (Gruppi finiti di isometrie) {lean="none: the proof is long and is left to a later pass"}
Sia $G$ un sottogruppo finito di $E(2)$ con $n$ elementi. Allora tutti gli elementi di $G$ fissano un punto $c$, e vale una di queste condizioni:

1. $G$ è il gruppo ciclico delle rotazioni attorno a $c$ di multipli di $2\pi/n$;
2. $n = 2k$, e $G$ è un [[dihedral-group|gruppo diedrale]] $D_k$: esso ha le $k$ rotazioni attorno a $c$ di multipli di $2\pi/k$ e le riflessioni rispetto a $k$ rette per $c$.
:::

::: proof
Scegliamo un punto $x_0$, e sia $c$ il baricentro delle sue immagini: $c = \frac{1}{n} \sum_{h \in G} h(x_0)$. Per $g$ in $G$, la regola del baricentro dà $g(c) = \frac{1}{n} \sum_{h} gh(x_0) = c$, poiché $h \mapsto gh$ è una biiezione di $G$. Portiamo $c$ in $O$ con una traslazione; questo coniuga $G$, e per la @prop:ipl-conjugation le rotazioni restano rotazioni e le riflessioni restano riflessioni. Quindi possiamo supporre che $G$ fissi $O$. Allora $G$ è un sottogruppo di $O(2)$.

Le rotazioni di $G$ formano un sottogruppo $H$ con $m$ elementi. Se $m = 1$, poniamo $\theta = 2\pi$. Altrimenti sia $\theta$ l'angolo minore in $(0, 2\pi)$ di una rotazione $R_\theta$ in $H$. Per ogni $R_\psi$ in $H$, scriviamo $\psi = q\theta + r$ con $0 \le r < \theta$. Allora $R_r = R_\psi R_\theta^{-q}$ è in $H$, quindi $r = 0$ per la scelta di $\theta$. Quindi $H$ è il gruppo ciclico generato da $R_\theta$, e $\theta = 2\pi/m$.

Se $G = H$, questo è il caso 1. Altrimenti $G$ ha una riflessione $s$. Per ogni $g$ opposta in $G$, il prodotto $s^{-1} g$ è in $H$. Quindi $G = H \cup sH$, $n = 2m$, e gli elementi di $sH$ sono isometrie opposte che fissano $O$: riflessioni rispetto a $m$ rette per $O$. La rotazione $R_\theta$ e la riflessione $s$ soddisfano $s R_\theta s = R_\theta^{-1}$ per la @prop:ipl-conjugation, quindi $G$ è il gruppo diedrale $D_m$ della @def:grp-dihedral.
:::

Il teorema porta il nome di Leonardo da Vinci (1452-1519). Hermann Weyl racconta nelle sue lezioni del 1952 sulla simmetria che Leonardo elencò le simmetrie che un edificio centrale può avere, e trovò i gruppi ciclico e diedrale [@weyl1952]. La @fig:ipl-leonardo mostra un motivo di ciascun tipo.

::: figure fig:ipl-leonardo {fig=g2-ipl-leonardo width=0.7}
(a) Un motivo il cui gruppo è ciclico di ordine $5$, le rotazioni di multipli di $72^\circ$, senza assi di simmetria. (b) Un motivo il cui gruppo è diedrale di ordine $10$, con cinque assi di simmetria per il centro.
:::

::: check chk:ipl-composition
1. Che cos'è $\rho_{P, \pi} \rho_{Q, \pi}$ per due punti $P \ne Q$?
2. Sia $g = \sigma_\ell$, dove $\ell$ è l'asse $x$. Trova $g \rho_{(0, 1), \pi/2} g^{-1}$.
3. Un gruppo finito di isometrie può contenere una traslazione $\tau_{\mathbf{v}}$ con $\mathbf{v} \ne 0$?
:::
