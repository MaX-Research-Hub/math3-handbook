---
title: Campi da simmetria e punti focali
source: content/G8-riemannian-geometry/05-jacobi-fields/08-jac-killing.md
source_hash: "96b2842d"
translator: agent
reviewed_by: ""
---

## Campi di Killing

::: proposition prop:jac-killing (I campi di Killing sono campi di Jacobi)
Sia $X$ un campo di Killing su $M$ e sia $\gamma \colon I \to M$ una geodetica. Allora $J(t) = X_{\gamma(t)}$ è un campo di Jacobi lungo $\gamma$, con $J' = \nabla_{\gamma'} X$.
:::

::: proof
Sia $[a, b] \subseteq I$ e sia $\psi_s$ il flusso di $X$. Il suo dominio è aperto (@thm:vff-fundamental-flows) e contiene il compatto $\{0\} \times \gamma([a, b])$. Quindi $f(s, t) = \psi_s(\gamma(t))$ è definito e liscio per $t \in [a, b]$ e $|s|$ piccolo. Le applicazioni $\psi_s$ sono isometrie locali, poiché $\mathcal{L}_X g = 0$. Quindi ogni curva $t \mapsto f(s, t)$ è una geodetica. Per il @thm:jac-equation, $\partial_s f(0, t) = X_{\gamma(t)}$ è un campo di Jacobi su $[a, b]$. La sua derivata è $\nabla_{\gamma'} X$ per il @thm:lcc-along-curve.
:::

Quindi con abbastanza isometrie si trovano tutti i campi di Jacobi senza bisogno di curvatura.

::: example ex:jac-cpn (Punti coniugati in $\mathbb{C}P^n$)
Prendi la metrica della @def:rmet-fubini-study, con $K$ da $1$ a $4$. Sia $\pi \colon S^{2n+1} \to \mathbb{C}P^n$ la proiezione e
$$ \gamma(t) = \pi(c(t)) , \qquad c(t) = \cos t \, z + \sin t \, w , \qquad |z| = |w| = 1 , \quad \langle z, w \rangle_{\mathbb{C}} = 0 , $$
una geodetica di velocità unitaria (@ex:rgeo-cpn). Le applicazioni unitarie di $\mathbb{C}^{n+1}$ agiscono su $\mathbb{C}P^n$ come isometrie. Usiamo quelle che fissano $z$.

*Ruota $w$ di una fase.* L'applicazione con $w \mapsto e^{is} w$ che fissa $w^\perp$ porta $c$ in $\cos t \, z + \sin t \, e^{is} w$. La derivata in $s = 0$ è $\sin t \, iw$. Serve la sua parte orizzontale, quindi sottrai la parte lungo il versore $ic = \cos t \, iz + \sin t \, iw$ della fibra:
$$ \sin t \, iw - \sin^2 t \, (\cos t \, iz + \sin t \, iw) = \sin t \cos t \, (\cos t \, iw - \sin t \, iz) . $$ {#eq:jac-cpn-phase}
L'ultima parentesi è un versore. Quindi questo campo di Jacobi ha lunghezza $|\sin t \cos t| = \frac{1}{2} |\sin 2t|$.

*Ruota $w$ verso $u$.* Sia $u$ un versore con $\langle z, u \rangle_{\mathbb{C}} = \langle w, u \rangle_{\mathbb{C}} = 0$. L'applicazione che ruota la coppia $(w, u)$ dell'angolo $s$ dà $\cos t \, z + \sin t (\cos s \, w + \sin s \, u)$. La derivata è $\sin t \, u$, che è orizzontale, di lunghezza $|\sin t|$. I vettori $u$ riempiono uno spazio reale di dimensione $2(n + 1) - 4 = 2n - 2$.

*Questi sono tutti.* Tutti e due i tipi si annullano in $t = 0$. Le loro derivate lì sono $iw$ e $u$. Lo spazio orizzontale in $z$ ha dimensione reale $2n$, e i vettori ortogonali a $w$ in esso sono generati da $iw$ e dagli $u$. Quindi si ha una base dello spazio di dimensione $2n - 1$ di tutti i campi di Jacobi con $J(0) = 0$ e $J \perp \gamma'$. Per $J'(0) = a \, iw + b \, u$ con $|u| = 1$
$$ |J(t)|^2 = \tfrac{1}{4} a^2 \sin^2 2t + b^2 \sin^2 t , \qquad \theta(t) = \tfrac{1}{2} \sin 2t \, \sin^{2n-2} t = \sin^{2n-1} t \cos t . $$ {#eq:jac-cpn}
Questi sono i due fattori della @fig:jac-cpn. Un campo con $b \ne 0$ si annulla solo nei multipli di $\pi$. Quindi i punti coniugati per $0 < t \le \pi$ sono $\gamma(\frac{\pi}{2}) = [w]$ con molteplicità $1$ e $\gamma(\pi) = [z]$ con molteplicità $2n - 1$. In $\mathbb{C}P^2$ una direzione ha $\frac{1}{2} \sin 2t$ e due hanno $\sin t$.

Questo concorda con il @cor:rcur-cpn: $K = 4$ per il piano di $w, iw$, e $\mathrm{sn}_4(t) = \frac{1}{2} \sin 2t$, mentre $K = 1$ per i piani di $w, u$. Per $n = 1$ non esiste $u$, e tutti e due i punti coniugati hanno molteplicità $1$. Questa è la sfera di raggio $\frac{1}{2}$.
:::

::: figure fig:jac-cpn {fig=g8-jac-cpn width=1.0}
Sfere di raggio $r$ in $\mathbb{C}P^2$. (a) I fattori con cui l'applicazione $\xi \mapsto \exp_p(r\xi)$ dilata la direzione $iw$ della fase, $\frac{1}{2} |\sin 2r|$, e le direzioni $u$, $\sin r$. (b) L'immagine di una piccola circonferenza nel piano di $u$ (orizzontale) e $iw$ (verticale), per $r = \frac{\pi}{8}, \frac{\pi}{4}, \frac{3\pi}{8}, \frac{\pi}{2}$. In $\frac{\pi}{2}$ è un segmento.
:::

Per $r = \frac{\pi}{2}$ la sfera si è ridotta lungo le circonferenze della fase all'insieme di tutti i $[w]$ con $w \perp z$, un $\mathbb{C}P^{n-1}$. Questo è il luogo coniugato di $[z]$.

## Punti focali

Ora sostituisci il primo punto con una sottovarietà $S \subset M$, e prendi le geodetiche che partono ortogonalmente a $S$. Sia $p \in S$, sia $\nu$ un vettore normale a $S$ in $p$ con $\nu \ne 0$, e sia $\gamma(t) = \exp_p(t\nu)$ per $0 \le t \le b$. Sia $S_\nu$ l'applicazione simmetrica di $T_pS$ definita da $\langle S_\nu X, Y \rangle = \langle \mathrm{II}(X, Y), \nu \rangle$.

::: definition def:jac-focal (Punto focale)
Un campo $S$-Jacobi lungo $\gamma$ è un campo di Jacobi $J$ tale che
$$ J(0) \in T_pS , \qquad J'(0) + S_\nu J(0) \perp T_pS . $$ {#eq:jac-focal}
Per $0 < t_0 \le b$, il punto $\gamma(t_0)$ è un **punto focale di una sottovarietà** $S$ lungo $\gamma$ se qualche campo $S$-Jacobi $J \ne 0$ soddisfa $J(t_0) = 0$. La dimensione dello spazio di questi campi è la sua molteplicità.
:::

::: proposition prop:jac-focal (Famiglie di geodetiche normali)
I campi $S$-Jacobi lungo $\gamma$ sono i campi $\partial_s f(0, t)$ delle famiglie $f(s, t) = \exp(t \, \nu(s))$, dove $\nu(s)$ è un campo normale liscio di $S$ lungo una curva $\sigma(s)$ in $S$ con $\sigma(0) = p$ e $\nu(0) = \nu$. Formano uno spazio di dimensione $n$.
:::

::: proof
Sia $f$ una famiglia di questo tipo. Come nella dimostrazione del @thm:jac-equation esiste su $[0, b]$ per $|s|$ piccolo, e $J = \partial_s f(0, t)$ è un campo di Jacobi. Allora $J(0) = \sigma'(0) \in T_pS$ e $J'(0) = D_s \nu(0)$. Per un campo tangente $Y(s)$ di $S$ lungo $\sigma$ si ha $\langle \nu, Y \rangle = 0$. Quindi $\langle D_s \nu, Y \rangle = -\langle \nu, D_s Y \rangle = -\langle \nu, \mathrm{II}(\sigma', Y) \rangle = -\langle S_\nu \sigma', Y \rangle$ in $s = 0$. Questa è l'@eq:jac-focal.

Viceversa, $J$ soddisfi l'@eq:jac-focal. Prendi una curva $\sigma$ in $S$ con $\sigma'(0) = J(0)$. Sia $W(s)$ il trasporto parallelo in $M$ di $\nu + sJ'(0)$ lungo $\sigma$, e sia $\nu(s)$ la parte di $W(s)$ normale a $S$. Per un campo normale $\eta(s)$ lungo $\sigma$, $\langle W - \nu(s), \eta \rangle = 0$. La derivata in $s = 0$, dove $W - \nu(s) = 0$, è $\langle J'(0) - D_s \nu(0), \eta \rangle = 0$. Quindi $D_s \nu(0)$ e $J'(0)$ hanno la stessa parte normale. Per la prima parte della dimostrazione e l'@eq:jac-focal hanno la stessa parte tangenziale $-S_\nu J(0)$. Quindi la famiglia di $\nu(s)$ ha il campo $J$.

Un campo $S$-Jacobi è determinato da $J(0) \in T_pS$ e dalla parte normale di $J'(0)$, che si possono scegliere liberamente. La somma delle dimensioni è $n$.
:::

Se $S$ è un punto, la condizione è $J(0) = 0$, e un punto focale è un punto coniugato. In generale $t\gamma'$ è un campo $S$-Jacobi senza zeri per $t > 0$, quindi la molteplicità è al più $n - 1$.

::: example ex:jac-centres (Centri di curvatura)
Sia $S \subset \mathbb{R}^n$ un'ipersuperficie con la normale unitaria $\nu$ in $p$, e siano $e_i$ gli autovettori di $S_\nu$ con autovalori $\kappa_i$. In $\mathbb{R}^n$ i campi di Jacobi sono lineari in $t$. Quindi i campi $S$-Jacobi sono somme di $t\nu$ e
$$ J_i(t) = (1 - t\kappa_i) \, e_i . $$ {#eq:jac-centres}
I punti focali lungo $p + t\nu$ sono i punti $p + \frac{1}{\kappa_i} \nu$ con $\kappa_i > 0$. Sono i centri di curvatura su questo lato. Un $\kappa_i$ positivo significa che $S$ si piega verso $\nu$.

Per la circonferenza di raggio $r$ nel piano e la normale interna $\nu = -x/r$ si ha $\kappa = \frac{1}{r}$ (confronta l'@ex:rcur-hypersurface, dove $\nu$ è orientata verso l'esterno). Quindi il centro è l'unico punto focale. Per la normale esterna $\kappa = -\frac{1}{r}$, e non c'è punto focale.
:::

Per una curva piana i punti focali formano la sua evoluta (@prop:scv-evolute-centres), l'inviluppo delle normali (@fig:jac-focal). Come nell'@eq:jac-envelope, con $\rho = \frac{1}{\kappa}$ l'evoluta ha velocità $\rho' \nu$, e cuspidi dove $\rho'$ cambia segno.

::: figure fig:jac-focal {fig=g8-jac-focal width=0.8}
Le normali dell'ellisse con semiassi $2$ e $1.4$, disegnate dal lato interno fino al punto focale. I punti focali formano la curva spessa, l'evoluta dell'ellisse. Ha quattro cuspidi, che corrispondono ai quattro vertici.
:::

::: check chk:jac-killing
1. Quale campo di Jacobi lungo l'equatore di $S^2$ deriva dalla rotazione attorno all'asse per i poli? Quale deriva da una rotazione attorno a un punto dell'equatore?
2. Trova i punti coniugati su una geodetica di $\mathbb{C}P^3$ di lunghezza $2\pi$, con le loro molteplicità.
3. Trova i punti focali di una circonferenza di raggio $r$ in $\mathbb{R}^3$, per una normale unitaria $\nu$ che forma un angolo $\beta$ con la direzione del centro.
:::
