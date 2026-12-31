---
title: Soluzioni
source: content/G4-manifolds/11-frobenius/solutions.md
source_hash: "f82c72b3"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:frb-plane-fields
1. Per l'@eq:frb-kernel-frame, $\partial/\partial x$ e $\partial/\partial y + x \, \partial/\partial z$.
2. $(dz - y \, dx)(\partial/\partial z) = 1$. Un vettore verticale $c \, \partial/\partial z$ dà $c$, quindi solo il vettore nullo appartiene al piano.
3. Per la @prop:vbd-ts3-trivial, $q$, $X_1(q)$, $X_2(q)$, $X_3(q)$ sono ortonormali.
:::

::: answer chk:frb-involutive
1. No. $[\partial/\partial x, \partial/\partial y + x \, \partial/\partial z] = \partial/\partial z$, e una combinazione $a \, \partial/\partial x + b(\partial/\partial y + x \, \partial/\partial z)$ non è uguale a $\partial/\partial z$ per nessun valore di $a$, $b$.
2. $d\theta = -dx \wedge dy$, quindi $\theta \wedge d\theta = -dz \wedge dx \wedge dy = -dx \wedge dy \wedge dz$, una forma di contatto.
3. $d\theta = df \wedge dz$, quindi $\theta \wedge d\theta = f \, dz \wedge df \wedge dz = 0$. Senza calcolare: $\ker\theta = \ker dz$, i piani orizzontali, che sono integrabili.
:::

::: answer chk:frb-frobenius
1. $w = z - x^2$ ha $dw = dz - 2x \, dx$. Nella carta $(x, y, w)$ i piani sono $\ker dw$, generati da $\partial/\partial x$ e $\partial/\partial y$.
2. Poiché $x > 0$, $X$ e $Y$ generano gli stessi piani di $\partial/\partial x$ e $\partial/\partial y$, che sono $\ker dz$ e involutivi. Ma $[X, Y] = \partial/\partial y \ne 0$, mentre i campi coordinati commutano. Il riferimento $\partial/\partial x$, $\partial/\partial y$ commuta.
3. Tutti e due i campi sono lineari, $X_1 = I\mathbf{x}$ e $X_2 = J\mathbf{x}$ dove $J$ è la rotazione di un angolo retto, quindi $[X_1, X_2] = (JI - IJ)\mathbf{x} = 0$. L'applicazione $\psi(t_1, t_2) = e^{t_1}(\cos t_2, \sin t_2)$ della dimostrazione dà la carta con $x^1 = \log r$ e con $x^2$ l'angolo polare.
:::

::: answer chk:frb-foliations
1. I piani $z = c$ per $c \ne 0$, e il piano $z = 0$ privato dell'origine, che è connesso.
2. Con $\alpha = 1/2$, la @prop:vff-kronecker dà il periodo $4\pi$. La foglia compie due giri nella direzione di $u$ e uno nella direzione di $v$.
3. Su $r = 1$, $\theta = -2(x \, dx + y \, dy)$. Dà $-2(-xy + yx) = 0$ sul primo campo e $0$ su $\partial/\partial z$.
:::

::: answer chk:frb-pde
1. No. Con $f = u$ e $g = x$, i due membri dell'@eq:frb-compatibility sono $x$ e $1$.
2. $u(p) = \int_0^1 \omega_{tp}(p) \, dt = \int_0^1 (2t x^2 + 2t y^2) \, dt = x^2 + y^2$.
3. Lungo l'asse $x$, $u' = u$ dà $u(x, 0) = 2e^x$. Lungo $y$ l'equazione $u' = 0$ lascia invariato il valore, quindi $u = 2e^x$, che soddisfa le due equazioni.
:::

::: answer chk:frb-holonomy
1. I quattro flussi danno $(x + t, y, z + yt)$, $(x + t, y + t, z + yt)$, $(x, y + t, z - t^2)$ e $(x, y, z - t^2)$. Lo scarto è esattamente $(0, 0, -t^2) = t^2 [X, Y]$.
2. L'altezza varia di $\oint y \, dx = \int_0^{2\pi} \sin s \, (-\sin s) \, ds = -\pi$, quindi la curva termina in $(1, 0, -\pi)$.
3. Con $E = [V, S] = (\sin\varphi, -\cos\varphi, 0)$: $[S, E] = \partial E / \partial\varphi = (\cos\varphi, \sin\varphi, 0) = V$. In $[V, E] = DE \, V - DV \, E$ i due termini sono $0$: $E$ e $V$ dipendono solo da $\varphi$, e nessuno dei due ha una componente lungo $\partial/\partial\varphi$. Quindi $[V, [V, S]] = 0$.
:::

## Esercizi

::: solution exr:frb-contact-forms
Per la prima, $d\theta = -dx \wedge dy + dy \wedge dx = -2 \, dx \wedge dy$ e $\theta \wedge d\theta = -2 \, dx \wedge dy \wedge dz$. Per la seconda, $d\theta = -dx \wedge dy$ e $\theta \wedge d\theta = -dx \wedge dy \wedge dz$. Tutte e due sono forme di contatto. In coordinate polari $x \, dy - y \, dx = r^2 \, d\varphi$, e una rotazione attorno all'asse $z$ aggiunge una costante a $\varphi$ e lascia invariati $r$ e $z$. Quindi non cambia la seconda forma.
:::

::: solution exr:frb-sphere-rank
$\mathcal{D} = \ker(x_1 dx_1 + \dots + x_n dx_n)$ ha rango $n - 1$. Dove $x_n \ne 0$, l'@eq:frb-kernel-frame dà il riferimento $\partial/\partial x_i - (x_i / x_n) \, \partial/\partial x_n$, $i < n$.
:::

::: solution exr:frb-which-involutive
$\ker dz$ è involutiva, con le superfici $z = c$. Poiché $dz + x \, dx = d(z + x^2/2)$, la seconda è involutiva, con le superfici $z + x^2/2 = c$. Per $\theta = dz + x \, dy$, $d\theta = dx \wedge dy$ e $\theta \wedge d\theta = dx \wedge dy \wedge dz \ne 0$, quindi non è involutiva.
:::

::: solution exr:frb-graph-frame
1. $X$ e $Y$ sono i vettori tangenti al grafico lungo $x$ e $y$, e sono indipendenti. Le uniche componenti non costanti sono lungo $\partial/\partial z$, quindi $[X, Y] = (X h_y - Y h_x) \, \partial/\partial z = (h_{yx} - h_{xy}) \, \partial/\partial z = 0$.
2. Le sfere sono varietà integrali, quindi i piani sono involutivi per il @thm:frb-integrable-involutive. Quindi la parentesi di due qualsiasi campi nei piani sta nei piani: qui $[L_x, L_y] = -L_z$ per l'@eq:vff-rotation-brackets, sebbene non sia $0$.
:::

::: solution exr:frb-radial-planes
1. I piani sono $\ker\theta$ con $\theta = x \, dx + y \, dy + z \, dz = d(r^2/2)$. Allora $d\theta = 0$, quindi $\theta \wedge d\theta = 0$.
2. I piani sono $\ker\theta$ con $\theta = -y \, dx + x \, dy + dz$. Allora $d\theta = 2 \, dx \wedge dy$ e $\theta \wedge d\theta = 2 \, dx \wedge dy \wedge dz \ne 0$. Non sono involutivi; formano una struttura di contatto.
:::

::: solution exr:frb-steering
Poni $\sigma = 1/\cos^2\psi$. Poiché $S$ è costante, $[V, S] = -\partial V / \partial\psi = -(\sigma / \ell) \, \partial/\partial\varphi$. Chiama questo campo $E$. Dipende solo da $\psi$, e $V$ non ha componente lungo $\partial/\partial\psi$, quindi $DE \, V = 0$ e
$$ [V, E] = -DV \, E = \frac{\sigma}{\ell} \frac{\partial V}{\partial \varphi} = \frac{\sigma}{\ell} \Big( -\sin\varphi \, \frac{\partial}{\partial x} + \cos\varphi \, \frac{\partial}{\partial y} \Big) . $$
$S$ dà la direzione di $\psi$, e $E$ quella di $\varphi$. Le parti di $V$ e di $[V, E]$ lungo $x$, $y$ hanno determinante $\sigma / \ell \ne 0$. Quindi i quattro campi generano lo spazio. Per il @thm:frb-chow l'auto raggiunge ogni configurazione: può parcheggiare.
:::

::: solution exr:frb-compat-exp
Con $f = g = u$ i due membri dell'@eq:frb-compatibility sono $u$. Lungo $x$, $u(x, 0) = c e^x$, e lungo $y$, $u = c e^{x + y}$. Per $g = 2u$ i due membri sono $2u$, quindi è compatibile, con $u = c e^{x + 2y}$.
:::

::: solution exr:frb-rank-two
1. Prendi un riferimento $X_1, X_2$ e raddrizza $X_1$. Allora $Y = X_2 - (X_2 y^1) X_1$ non ha componente lungo $\partial/\partial y^1$, e $(a, b) \ne 0$ poiché $Y$ e $X_1$ sono indipendenti.
2. $[\partial/\partial y^1, Y] = a_1 \, \partial/\partial y^2 + b_1 \, \partial/\partial y^3$, con l'indice $1$ per $\partial/\partial y^1$. Appartiene a $\mathcal{D}$ e non ha componente lungo $\partial/\partial y^1$, quindi è $\lambda Y$. Allora $(a, b)_1 = \lambda (a, b)$, quindi $(a, b)(y^1, u) = e^{\Lambda}(a, b)(0, u)$ con $\Lambda = \int_0^{y^1} \lambda$. La retta non cambia.
3. Per il @thm:vff-flow-box esistono coordinate $(z^2, z^3)$ del piano in cui $a(0, u) \, \partial/\partial y^2 + b(0, u) \, \partial/\partial y^3 = \partial/\partial z^2$. Nella carta $(y^1, z^2, z^3)$ i piani sono generati da $\partial/\partial y^1$ e $Y$, un multiplo di $\partial/\partial z^2$. La carta è piatta.
:::

::: solution exr:frb-two-forms
Per $X$, $Y$ in $\mathcal{D}$, l'@eq:dfm-invariant-formula dà $d\theta^a(X, Y) = -\theta^a([X, Y])$. Quindi $\mathcal{D}$ è involutiva se e solo se ogni $d\theta^a$ si annulla su $\mathcal{D}_p$ in ogni $p$. Prendi una base di $T_pM$ la cui base duale ha $e^{n-1} = \theta^1_p$ e $e^n = \theta^2_p$. Scrivi $d\theta^a_p = \sum_{i < j < n-1} c^a_{ij} \, e^i \wedge e^j + \rho^a$, dove ogni termine di $\rho^a$ contiene $e^{n-1}$ o $e^n$. Allora $d\theta^a$ si annulla su $\mathcal{D}_p$ se e solo se tutti i $c^a_{ij} = 0$. Inoltre $d\theta^a \wedge \theta^1 \wedge \theta^2 = \sum c^a_{ij} \, e^i \wedge e^j \wedge e^{n-1} \wedge e^n$, poiché ogni termine di $\rho^a$ si annulla nel prodotto. I $4$-covettori $e^i \wedge e^j \wedge e^{n-1} \wedge e^n$ con $i < j < n - 1$ sono indipendenti, quindi questa somma è $0$ esattamente quando tutti i $c^a_{ij} = 0$. Quindi le due condizioni dell'esercizio dicono la stessa cosa. Quando vale, $d\theta^a = \rho^a = \beta^a_1 \wedge \theta^1 + \beta^a_2 \wedge \theta^2$, che è l'@eq:frb-differential-ideal.
:::

::: solution exr:frb-leaf-space
1. Sia $\alpha = a/b$ ridotta ai minimi termini. La funzione $h(u, v) = bv - au$ è definita modulo $2\pi$, ed è costante sulle foglie. Ogni suo insieme di livello è una curva chiusa, poiché $a$ e $b$ non hanno fattori comuni, quindi è una foglia. L'applicazione indotta $T^2/\mathcal{D} \to S^1$ è una biiezione continua. È aperta, poiché $h$ è una submersione e quindi un'applicazione aperta. Quindi è un omeomorfismo.
2. Sia $U \subseteq T^2/\mathcal{D}$ aperto e non vuoto. La sua controimmagine è aperta, non vuota ed è unione di foglie, e il suo complementare $C$ è chiuso ed è unione di foglie. Se $C$ fosse non vuoto, conterrebbe una foglia, che è densa, quindi $C = T^2$ e $U$ sarebbe vuoto. Quindi $C = \emptyset$, e $U$ è tutto lo spazio.
3. Una funzione di questo tipo è continua e costante su una foglia densa, quindi è costante.
:::

::: solution exr:frb-frobenius1877
1. $d\theta = dg \wedge dh$, quindi $\theta \wedge d\theta = g \, dh \wedge dg \wedge dh = 0$.
2. Per la @prop:frb-form-criterion e il @thm:frb-frobenius esiste una carta piatta con $\ker\theta = \ker dx^n$. Due $1$-forme con lo stesso nucleo differiscono per un fattore mai nullo, quindi $\theta = g \, dx^n$.
3. $\theta \wedge d\theta = dx \wedge dy \wedge dz \ne 0$, quindi la parte 1 esclude $g \, dh$. Con $h_1 = z$, $h_2 = y$, $h_3 = x$ la forma è $dh_1 - h_2 \, dh_3$. Frobenius dimostrò in generale che il numero di funzioni necessarie è un invariante puntuale di $\theta$ e $d\theta$, la sua classe.
:::

::: solution exr:frb-deahna1840
1. $d\theta = (c_y - b_z) \, dy \wedge dz + (a_z - c_x) \, dz \wedge dx + (b_x - a_y) \, dx \wedge dy$, e $\theta \wedge d\theta = \big( a(c_y - b_z) + b(a_z - c_x) + c(b_x - a_y) \big) \, dx \wedge dy \wedge dz$. Il coefficiente è $F \cdot \operatorname{curl} F$.
2. $\operatorname{curl} F = (3x - 2x, \, y - 3y, \, 2z - z) = (x, -2y, z)$, e $F \cdot \operatorname{curl} F = xyz - 4xyz + 3xyz = 0$. Con $\mu = 1/(xyz)$, $\mu\theta = dx/x + 2 \, dy/y + 3 \, dz/z = d \log\lvert x y^2 z^3 \rvert$. Le superfici integrali sono pezzi delle superfici $x y^2 z^3 = c$.
3. Per l'@exr:frb-frobenius1877, $\theta = g \, dh$ vicino a ogni punto, e $\mu = 1/g$ rende $\mu\theta = dh$ esatta.
:::

::: solution exr:frb-reeb1952
1. La foglia con la costante $c$ è l'immagine del disco aperto con $(x, y) \mapsto \big( x, y, 1/(1 - r^2) + c \bmod 1 \big)$. Questa applicazione è un'immersione iniettiva, poiché è un grafico seguito dal rivestimento $\mathbb{R} \to S^1$, e la composizione è iniettiva sul grafico. Per $r \to 1$ lungo un raggio, l'altezza assume ogni valore modulo $1$ infinite volte, quindi ogni punto del toro di bordo è limite di punti della foglia.
2. La foglia per $(x_0, 0, 0)$ ha $c = -1/(1 - x_0^2)$. Incontra di nuovo l'arco dove $1/(1 - x_1^2) = 1/(1 - x_0^2) + 1$, cioè in $x_1 = 1/\sqrt{2 - x_0^2}$. Poiché $(1 - x_0^2)^2 > 0$, $x_1 > x_0$, e i ritorni crescono verso $1$: la foglia si avvolge e si avvicina al toro.
3. Il gruppo fondamentale del toro è $\mathbb{Z}^2$, che è infinito, quindi il teorema non si applica. Infatti le foglie vicine sono piani, che non sono compatti.
:::

::: solution exr:frb-chow1939
1. Lungo il segmento $t \mapsto (ta, tb)$ l'altezza cresce di $\int_0^1 tb \cdot a \, dt = ab/2$. In $(a, b)$ aggiungi una circonferenza di raggio $\rho$ passante per $(a, b)$. In senso orario cambia l'altezza di $+\pi\rho^2$, e in senso antiorario di $-\pi\rho^2$. Scegli il verso e $\pi\rho^2 = \lvert c - ab/2 \rvert$.
2. Sia $\gamma$ tangente a $\mathcal{D}$ con $\gamma(0) = p$, e sia $T$ l'insieme dei $t$ tali che $\gamma(t)$ appartiene alla foglia $L$ per $p$. In una carta piatta in $\gamma(t)$, $\gamma$ resta in una fetta per tempi vicini a $t$, poiché le sue ultime $n - k$ coordinate hanno derivata $0$. Quella fetta è una varietà integrale connessa. Se incontra $L$, allora è contenuta in $L$. Quindi $T$ è aperto e chiuso, e $T$ è l'intervallo intero.
3. Sia $\phi(x) = e^{-1/x}$ per $x > 0$ e $\phi(x) = 0$ per $x \le 0$, e prendi lo spazio generato da $\partial/\partial x$ e $\partial/\partial y + \phi \, \partial/\partial z$. La parentesi è $\phi' \, \partial/\partial z$. Per $x > 0$ il riferimento e la parentesi generano tutto lo spazio. Per $x < 0$ i piani sono orizzontali, e tutte le parentesi stanno nei piani.
:::

::: solution exr:frb-compute-surface
1. Con $200$ passi su ogni tratto i due ordini coincidono con $e^{ab}$ a meno di circa $10^{-11}$ sulla griglia di passo $0.25$. Quando il numero di passi raddoppia, l'errore cala di un fattore circa $16$, come per un metodo di ordine $4$, finché subentrano gli arrotondamenti.
2. `SolveXY` dà $0$ e `SolveYX` dà $ab$, esatti a meno degli arrotondamenti, poiché le pendenze sono polinomi di basso grado nel tempo. La differenza è $-ab$ e il difetto in $0$ è $1$.
3. Prima lungo $x$, $u(a, 0) = u_0 e^a$ e poi $u(a, b) = u_0 e^a + ab$. Prima lungo $y$, $u(0, b) = u_0$ e poi $u(a, b) = u_0 e^a$. La differenza è $ab$. Il difetto è $x - 1$, che vale $-1$ in $0$, quindi la differenza è $-ab$ volte il difetto.
:::

::: solution exr:frb-lean
```lean
open VectorField

example {E : Type*} [NormedAddCommGroup E] [NormedSpace ℝ E] {U V W : E → E} {x : E}
    (hU : ContDiffAt ℝ 2 U x) (hV : ContDiffAt ℝ 2 V x) (hW : ContDiffAt ℝ 2 W x) :
    lieBracket ℝ U (lieBracket ℝ V W) x =
      lieBracket ℝ (lieBracket ℝ U V) W x + lieBracket ℝ V (lieBracket ℝ U W) x := by
  exact leibniz_identity_lieBracket (by rw [minSmoothness_of_isRCLikeNormedField]) hU hV hW
```
Il lemma richiede che la liscezza $n$ dei campi sia almeno `minSmoothness ℝ 2`. Su un campo come $\mathbb{R}$ questa vale $2$, per `minSmoothness_of_isRCLikeNormedField`, e l'obiettivo $2 \le 2$ è dimostrato. Il lemma usa la convenzione $[V, W] = DW \, V - DV \, W$ dell'@eq:vff-bracket-coordinates. Il file è stato verificato con Mathlib.
:::
