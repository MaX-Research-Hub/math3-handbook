---
title: Esercizi
source: content/N9-partial-differential-equations/06-wave-equation/exercises.md
source_hash: "5a37edaa"
translator: agent
reviewed_by: ""
---

::: exercise exr:pwv-sine {level=1}
Risolvi $u_{tt} = c^2 u_{xx}$ su $\mathbb{R}$ con $u(x, 0) = \sin x$ e $u_t(x, 0) = 0$. Scrivi il risultato come prodotto. Quali punti non si muovono mai?
:::

::: exercise exr:pwv-cosine {level=1}
Risolvi $u_{tt} = c^2 u_{xx}$ su $\mathbb{R}$ con $u(x, 0) = 0$ e $u_t(x, 0) = \cos x$.
:::

::: exercise exr:pwv-domain {level=1}
Sia $c = 1$ sulla retta. Trova il dominio di dipendenza di $(3, 2)$. Su quale intervallo i dati determinano $u$ nel triangolo di vertici $(0, 0)$, $(6, 0)$ e $(3, 3)$? Per quali istanti $t$ i dati su $[0, 1]$ possono cambiare $u(4, t)$?
:::

::: exercise exr:pwv-spherical-waves {level=1}
Sia $F \in C^2(\mathbb{R})$ e $r = |x|$ per $x \in \mathbb{R}^3$.

1. Dimostra che $u = \frac{F(r - t)}{r}$ risolve $u_{tt} = \Delta u$ per $x \ne 0$.
2. Per quali $F$ la funzione $u$ è limitata vicino a $x = 0$ per ogni $t \in \mathbb{R}$?
3. È $\frac{F(r - t)}{r}$ una soluzione per $x \ne 0$ in $\mathbb{R}^2$, per ogni $F$?
:::

::: exercise exr:pwv-parallelogram {level=2}
Dimostra la @prop:pwv-parallelogram. Usa le variabili $\xi = x + ct$ e $\eta = x - ct$ e integra su un rettangolo.
:::

::: exercise exr:pwv-free-end {level=2}
Una corda su $[0, \infty)$ parte da ferma con forma $g \in C^2([0, \infty))$, e il suo estremo è libero: $u_x(0, t) = 0$ per $t \ge 0$.

1. Quale condizione su $g$ è necessaria per una soluzione di classe $C^2$? Dimostra che è sufficiente, e trova la soluzione per $x \ge ct$ e per $x \le ct$. È unica?
2. Un impulso di altezza $1$ si propaga verso l'estremo libero. Di quanto si solleva l'estremo?
:::

::: exercise exr:pwv-right-wave {level=2}
Sia $g \in C^2(\mathbb{R})$ e $h \in C^1(\mathbb{R})$. Per quali dati la soluzione su $\mathbb{R}$ ha la forma $u(x, t) = G(x - ct)$, un'onda verso destra senza un'onda verso sinistra?
:::

::: exercise exr:pwv-period {level=2}
Sia $u$ di classe $C^2$ su $[0, \pi] \times [0, \infty)$ con $u_{tt} = u_{xx}$ e $u(0, t) = u(\pi, t) = 0$. Dimostra che $u(x, t + \pi) = -u(\pi - x, t)$, e che $u$ ha periodo $2\pi$ in $t$. Dai una soluzione di periodo minore $\pi$.
:::

::: exercise exr:pwv-duration {level=2}
In $\mathbb{R}^3$ con velocità $c$, siano $g$ e $h$ nulli all'esterno di una palla di raggio $a$. Un ascoltatore si trova alla distanza $d > a$ dal suo centro.

1. Tra quali istanti l'ascoltatore può sentire qualcosa, e per quanto tempo? Come dipende questo intervallo da $d$?
2. La velocità del suono è $340 \, \mathrm{m/s}$. Trova gli istanti per $a = 1 \, \mathrm{m}$ e $d = 100 \, \mathrm{m}$.
:::

::: exercise exr:pwv-epd {level=3}
1. Chiudi il libro e dimostra l'@eq:pwv-darboux per $w \in C^2(\mathbb{R}^n)$ e $r > 0$, usando il teorema della divergenza nella palla unitaria. Poi dimostra l'@eq:pwv-epd.
2. Dimostra il viceversa. Sia $u$ di classe $C^2$ su $\mathbb{R}^n \times (0, T)$, e supponi che per ogni $x$ la media $M_u(x, r, t)$ soddisfi la prima equazione dell'@eq:pwv-epd per $r > 0$. Allora $u_{tt} = \Delta u$.
:::

::: exercise exr:pwv-decay {level=3}
Dimostra la @prop:pwv-decay.

1. Sia $S$ la parte di $\partial B(x, t)$ contenuta in $B(0, a)$. Dimostra che la sua area è al più $4\pi a^2$. Tratta $S$ come una calotta di ampiezza $\theta_0$ vista da $x$, distinguendo i casi $\theta_0 \le \frac\pi2$ e $\theta_0 > \frac\pi2$.
2. Deduci la maggiorazione per $t \ge a$ e per $t < a$.
3. Dimostra l'ultima affermazione con l'@eq:pwv-radial.
:::

::: exercise exr:pwv-telegraph {level=3}
La tensione $u$ in un cavo lungo obbedisce all'equazione del telegrafo $u_{tt} + 2u_t + u = u_{xx}$, quando il tempo e la lunghezza sono misurati in unità opportune e il cavo è bilanciato.

1. Dimostra che $v = e^t u$ risolve l'equazione delle onde, e trova $u$ con $u(x, 0) = g(x) \in C^2(\mathbb{R})$ e $u_t(x, 0) = h(x) \in C^1(\mathbb{R})$.
2. Siano $g$ e $h$ uguali a $0$ fuori da un intervallo limitato. Per quali $h$ la funzione $e^t u$ è somma di due impulsi che si allontanano, ciascuno uguale a $0$ fuori da un intervallo limitato? Per quali $h$ ciascuno vale $\frac12 g$ per $t = 0$? Che effetto ha lo smorzamento su un messaggio?
:::

::: exercise exr:pwv-five {level=3}
Sia $u$ una soluzione di $u_{tt} = \Delta u$ in $\mathbb{R}^5$, di classe $C^3$ su $\mathbb{R}^5 \times [0, \infty)$, con dati $g$ e $h$.

1. Sia $M = M_u(x, r, t)$ e $v = 3rM + r^2 M_r$. Dimostra che $v = \frac1r \partial_r (r^3 M)$ e $v_{tt} = v_{rr}$.
2. Deduci che per $t > 0$
$$ u(x, t) = \frac13 \, \partial_t \Big( \frac1t \, \partial_t \big( t^3 M_g(x, t) \big) \Big) + \frac13 \cdot \frac1t \, \partial_t \big( t^3 M_h(x, t) \big) . $$ {#eq:pwv-five}
3. Quali derivate di $g$ e $h$ compaiono? Vale il principio di Huygens? Verifica la formula con $g = 0$, $h(x) = |x|^2$.
:::

::: exercise exr:pwv-wall {level=3}
L'aria riempie il semispazio $x_3 > 0$ di $\mathbb{R}^3$, con $c = 1$. Sia $g \in C^3(\mathbb{R}^3)$ e $h \in C^2(\mathbb{R}^3)$ uguali a $0$ all'esterno della palla $B(p, a)$ con $p = (0, 0, b)$ e $b > a$.

1. Trova la soluzione per $x_3 \ge 0$ con questi dati e $u = 0$ sulla parete $x_3 = 0$. Dimostra che è l'unica soluzione di classe $C^2$ fino alla parete.
2. Fai lo stesso con $\partial u / \partial x_3 = 0$ sulla parete. Non serve dimostrare l'unicità.
3. Un ascoltatore si trova in $x$. Quando inizia l'eco? Per quali $x$ c'è silenzio tra il suono e l'eco?
:::

::: exercise exr:pwv-functions {level=4 source=dalembert1747}
D'Alembert trovò le due onde nel 1747. Pretese che $F$ e $G$ fossero date da un'unica formula. Eulero voleva ammettere ogni curva che una mano può tracciare, come una corda pizzicata.

1. Sia $u$ continua su $\mathbb{R}^2$ e soddisfi la regola del parallelogramma dell'@eq:pwv-parallelogram. Dimostra che $u(x, t) = F(x + ct) + G(x - ct)$ con $F$ e $G$ continue.
2. Dimostra che una funzione di questa forma è limite uniforme, su ogni insieme limitato, di soluzioni di classe $C^2$.
3. Dimostra il viceversa: se soluzioni di classe $C^2$ su $\mathbb{R}^2$ tendono a $u$ uniformemente sugli insiemi limitati, allora $u$ è continua e soddisfa la regola.
4. Chi aveva ragione sulla corda pizzicata?
:::

::: exercise exr:pwv-light-rays {level=4 source=kirchhoff1883}
Nel suo articolo sui raggi di luce, Kirchhoff trova la luce in un punto a partire dalla luce su una superficie chiusa che lo circonda. Sia $U \subseteq \mathbb{R}^3$ limitato e aperto con bordo regolare, $x \in U$, e sia $u$ una soluzione di $u_{tt} = \Delta u$ di classe $C^2$ su $\mathbb{R}^3 \times \mathbb{R}$. Sia $\varrho(y) = |y - x|$, e per una funzione $\varphi(y, t)$ sia $[\varphi](y) = \varphi(y, t - \varrho(y))$. Dimostra
$$ u(x, t) = \frac{1}{4\pi} \int_{\partial U} \Big( \frac{[\partial_\nu u]}{\varrho} - [u] \, \partial_\nu \frac1\varrho + \frac{[u_t]}{\varrho} \, \partial_\nu \varrho \Big) dS . $$ {#eq:pwv-light-rays}

1. Dimostra che il campo $\frac1\varrho [\nabla u] - [u] \nabla \frac1\varrho + \frac1\varrho [u_t] \nabla\varrho$ ha divergenza $0$ per $y \ne x$.
2. Togli una piccola palla attorno a $x$ e completa la dimostrazione.
3. Quale formula di questo capitolo corrisponde al caso $U = B(x, t)$?
:::

::: exercise exr:pwv-order {level=2 compute=true}
Usa l'@alg:pwv-leapfrog con $c = 1$.

1. La funzione $u = \sin \pi x \cos \pi t + \frac12 \sin 3\pi x \cos 3\pi t$ risolve l'equazione su $[0, 1]$ con estremi fissi. Prendi $\delta = \frac1N$ con $N = 20, 40, 80, 160$, e calcola fino a $t = \frac34$. Trova l'errore massimo a questo istante per $\lambda = \frac12$ e per $\lambda = 1$, e l'ordine.
2. Per $\lambda = 1.05$ parti con $U_j^0 = U_j^1 = 1$ al centro di una riga con $N = 400$ e $0$ altrove. Calcola $\lVert U^{k+1} \rVert / \lVert U^k \rVert$ per $k = 50$, $100$ e $150$, e confronta con $q$.
:::

::: exercise exr:pwv-lean {level=2 lean=true}
In Lean con Mathlib, siano $F, G \colon \mathbb{R} \to \mathbb{R}$ due volte derivabili. Dimostra che $u(x, t) = F(x - t) + G(x + t)$ soddisfa $u_{tt} = u_{xx}$ in ogni punto. Usa `deriv_comp_const_sub` oppure `HasDerivAt`.
:::

## Approfondimenti

- Perché in una stanza con pareti nude si capisce male chi parla, anche se un suono in $\mathbb{R}^3$ abbia una fine netta?
- L'equazione del calore rende regolari i dati, mentre l'equazione delle onde no. Da quale proprietà delle formule risolutive si vede?
- Una persona ti dice che la frusta schiocca per un fuoco, un'altra perché si assottiglia verso l'estremità. Quali fatti di questo capitolo aiuterebbero a decidere?
- Progetto: registra un battito di mani in una sala grande o davanti a una parete. Trova l'intervallo di tempo tra il battito e la prima eco nella registrazione, e calcola la distanza della parete. Poi rappresenta la sala come un parallelepipedo e trova le immagini speculari della sorgente fino a tre riflessioni. Confronta gli intervalli con la registrazione.
