---
title: Punti coniugati
source: content/G8-riemannian-geometry/05-jacobi-fields/04-jac-conjugate.md
source_hash: "a7ebf635"
translator: agent
reviewed_by: ""
---

::: definition def:jac-conjugate (Punto coniugato)
Sia $\gamma \colon [0, b] \to M$ una geodetica non costante, siano $p = \gamma(0)$ e $0 < t_0 \le b$. Il punto $\gamma(t_0)$ è un **punto coniugato lungo una geodetica**, coniugato a $p$ lungo $\gamma$, se esiste un campo di Jacobi $J \ne 0$ lungo $\gamma$ con $J(0) = 0$ e $J(t_0) = 0$. La dimensione dello spazio di questi campi è la sua molteplicità. Il **luogo coniugato** di $p$ è l'insieme dei primi punti coniugati su tutte le geodetiche da $p$.
:::

*La molteplicità è al più $n - 1$.* I campi di Jacobi con $J(0) = 0$ formano uno spazio di dimensione $n$, per la scelta di $J'(0)$. Il campo $t\gamma'(t)$ è uno di questi e si annulla solo in $0$. Quindi i campi che si annullano anche in $t_0$ formano un sottospazio proprio. Per l'@exr:jac-two-zeros sono ortogonali a $\gamma'$.

::: example ex:jac-sphere (Sfere e gli altri spazi modello)
Su $S^n$, $n \ge 2$, i campi con $J(0) = 0$ e $J \perp \gamma'$ sono $\sin t \, E(t)$ con $E$ parallelo. Tutti si annullano in $t = \pi$, e nessuno prima. Quindi il primo punto coniugato è $-p$, con molteplicità $n - 1$, la massima possibile. Il luogo coniugato di $p$ è un punto. In $\mathbb{R}^n$ e $\mathbb{H}^n$ le funzioni $t$ e $\sinh t$ non hanno zeri dopo $0$, e non ci sono punti coniugati.
:::

## Valori critici dell'applicazione esponenziale

::: theorem thm:jac-conjugate-critical (Punti coniugati)
1. Sia $v \in \mathcal{E}_p$ con $v \ne 0$ e $\gamma(t) = \exp_p(tv)$. Il punto $\gamma(1)$ è coniugato a $p$ lungo $\gamma$ se e solo se $d(\exp_p)_v$ non è invertibile. La sua molteplicità è $\dim \ker d(\exp_p)_v$. Quindi i punti coniugati a $p$, lungo tutte le geodetiche da $p$, sono i valori critici di $\exp_p$.
2. Lungo una geodetica $\gamma \colon [0, b] \to M$ ci sono solo un numero finito di punti coniugati di $\gamma(0)$.
:::

::: proof
1. Per la @prop:jac-dexp si ha $w \in \ker d(\exp_p)_v$ esattamente quando il campo di Jacobi con $J(0) = 0$ e $J'(0) = w$ soddisfa $J(1) = 0$. Quindi l'applicazione $w \mapsto J$ è un isomorfismo dal nucleo allo spazio della @def:jac-conjugate. In $v = 0$ la derivata è l'identità, quindi $0$ non è un punto critico.

2. Possiamo supporre $|\gamma'| = 1$. Siano $E_1, \dots, E_{n-1}$ campi paralleli lungo $\gamma$ che formano una base ortonormale di $\gamma'^\perp$ in ogni $t$. Sia $J_c$ il campo di Jacobi con $J_c(0) = 0$ e $J_c'(0) = E_c(0)$, e scriviamo
$$ J_c(t) = \sum_a A_{ac}(t) \, E_a(t) . $$ {#eq:jac-matrix}
La matrice $(n-1) \times (n-1)$ $A$ soddisfa $A'' + rA = 0$, $A(0) = 0$ e $A'(0) = 1$, con la matrice simmetrica $r = (\langle R_\gamma E_b, E_a \rangle)$. Per $w \in \mathbb{R}^{n-1}$ il vettore $A(t)w$ contiene le componenti del campo con $J'(0) = \sum_c w_c E_c(0)$. Quindi $\gamma(t_0)$ è coniugato a $p$ esattamente quando $\det A(t_0) = 0$, e la molteplicità è $m = \dim \ker A(t_0)$.

*Un'identità.* Per il @lem:jac-wronskian gli elementi di $A'^{\mathsf{T}} A - A^{\mathsf{T}} A'$ sono costanti, e in $t = 0$ si annullano. Quindi
$$ A'^{\mathsf{T}} A = A^{\mathsf{T}} A' . $$ {#eq:jac-lagrange}

*Intorno a un punto coniugato.* Sia $N = \ker A(t_0)$ e $w \in N$. Per ogni $u$, l'@eq:jac-lagrange dà $\langle A'(t_0) w, A(t_0) u \rangle = \langle A(t_0) w, A'(t_0) u \rangle = 0$. Quindi $A'(t_0)$ manda $N$ nel complementare ortogonale dell'immagine di $A(t_0)$. È iniettiva su $N$, perché $A(t_0)w = 0$ e $A'(t_0)w = 0$ rendono il campo nullo. Tutti e due gli spazi hanno dimensione $m$, quindi $A'(t_0)$ manda $N$ su tutto il complementare.

Scegli una base $w_1, \dots, w_{n-1}$ di $\mathbb{R}^{n-1}$ con $w_1, \dots, w_m \in N$. Per $t \to t_0$ i vettori $\frac{1}{t - t_0} A(t) w_i$ con $i \le m$ hanno come limite $A'(t_0) w_i$, e $A(t) w_i$ con $i > m$ hanno come limite $A(t_0) w_i$. I limiti sono linearmente indipendenti. Quindi
$$ \det A(t) = (t - t_0)^m h(t) , \qquad \lim_{t \to t_0} h(t) \ne 0 , $$ {#eq:jac-order}
e $\det A$ non ha altri zeri vicino a $t_0$. Intorno a $0$ si ha $A(t) = t(1 + O(t))$, quindi non ci sono zeri per $t > 0$ piccolo. Gli zeri di $\det A$ nell'intervallo compatto $[0, b]$ non hanno punto di accumulazione, quindi sono finiti.
:::

## Punti coniugati e curve minime

Il Capitolo 3 ha mostrato che le geodetiche corte sono minime. Il Capitolo 7 dimostrerà che una geodetica smette di essere minima dopo il suo primo punto coniugato. Ma una geodetica può smettere di essere minima anche dove non ci sono punti coniugati.

::: example ex:jac-cylinder (Il cilindro)
Il cilindro $S^1 \times \mathbb{R}$ è piatto. Quindi i suoi campi di Jacobi sono lineari in un riferimento parallelo, e non ci sono punti coniugati. Sia $\gamma$ una geodetica che avvolge il cilindro formando un angolo $\alpha$ con le circonferenze, con $|\alpha| < \frac{\pi}{2}$. Dopo mezzo giro, alla lunghezza $\pi/\cos\alpha$, incontra la geodetica con angolo $\alpha$ che avvolge nel verso opposto (@fig:jac-cylinder). Tutte e due hanno la stessa lunghezza. Dopo questo punto $\gamma$ non è più minima: segui l'altra geodetica fino al punto d'incontro e poi $\gamma$. Questo cammino ha un angolo, quindi per la parte 2 del @cor:rgeo-shortest-is-geodesic ne esiste una più breve.
:::

::: figure fig:jac-cylinder {fig=g8-jac-cylinder width=0.8}
Due curve minime da $p$ a $q$ sul cilindro di raggio $1$. Il punto $q$ sta sulla generatrice opposta, più in alto di $1.6$. Ogni curva ha lunghezza $\sqrt{\pi^2 + 1.6^2} = 3.526$. Le geodetiche vicine a una delle due non si incontrano in $q$, quindi $q$ non è coniugato a $p$.
:::

::: example ex:jac-spheroid (L'equatore di uno sferoide)
Sullo sferoide con semiassi $1, 1, c$ l'equatore è una geodetica di lunghezza $2\pi$, e $K = 1/c^2$ lungo l'equatore (@ex:rcur-spheroid). L'equazione $f'' + f/c^2 = 0$ ha soluzione $c \sin(t/c)$. Quindi il primo punto coniugato si trova alla lunghezza $c\pi$. Per $c = \frac{1}{2}$ questo è un quarto dell'equatore. Per $c = 2$ è un giro completo, ma dopo mezzo giro l'altra metà dell'equatore è lunga uguale.
:::

## L'inviluppo in dimensione 2

Sia $n = 2$ e sia $\gamma_\alpha$ la geodetica di velocità unitaria da $p$ con angolo $\alpha$ rispetto a una direzione fissata. Allora $J_\alpha = \partial_\alpha \gamma_\alpha(t)$ è un campo di Jacobi con $J_\alpha(0) = 0$ e $|J_\alpha'(0)| = 1$. Supponi che il suo primo zero $\rho(\alpha) > 0$ esista per ogni $\alpha$. In uno zero si ha $J_\alpha' \ne 0$, quindi $\rho$ è liscia per il teorema delle funzioni implicite. Il luogo coniugato è la curva $c(\alpha) = \gamma_\alpha(\rho(\alpha))$, e
$$ c'(\alpha) = J_\alpha(\rho(\alpha)) + \rho'(\alpha) \, \gamma_\alpha'(\rho(\alpha)) = \rho'(\alpha) \, \gamma_\alpha'(\rho(\alpha)) . $$ {#eq:jac-envelope}
Quindi il luogo coniugato è tangente a ogni geodetica $\gamma_\alpha$: è l'inviluppo delle geodetiche da $p$ (@fig:jac-conjugate). Dove $\rho'$ cambia segno, $c$ inverte la direzione e ha una cuspide. Quindi le cuspidi corrispondono alle direzioni in cui $\rho$ ha un massimo o un minimo stretto.

::: figure fig:jac-conjugate {fig=g8-jac-conjugate width=1.0}
Geodetiche da un punto dell'ellissoide con semiassi $1$, $1.2$ e $1.5$, viste dal lato opposto. (a) Ogni geodetica è disegnata fino al suo primo punto coniugato. La curva spessa è il luogo coniugato, con quattro cuspidi. (b) La lunghezza $\rho(\alpha)$ fino al punto coniugato. Ha due massimi e due minimi.
:::

Su un ellissoide con tre assi diversi il luogo coniugato di ogni punto non ombelico ha esattamente quattro cuspidi. Lo hanno dimostrato Itoh e Kiyohara [@itohkiyohara2004]. L'@exr:jac-four-cusps lo verifica.

::: check chk:jac-conjugate
1. Trova i punti coniugati di $p$ lungo una circonferenza massima di $S^n$ di lunghezza $5\pi$, con le loro molteplicità.
2. Sia $\exp_p$ un diffeomorfismo da $B_\rho(0)$ alla sua immagine. Un punto di questa palla può essere coniugato a $p$ lungo una semiretta della palla?
3. In dimensione $2$, qual è il luogo coniugato se $\rho(\alpha)$ è costante?
:::
