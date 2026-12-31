---
title: Soluzioni
source: content/C8-classical-mechanics/09-hamilton-jacobi/solutions.md
source_hash: "0f4aef31"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:hjac-opening
1. $p = 2P$ e $Q = 2q$, quindi l'applicazione è $(q, p) \mapsto (2q, \frac12p)$.
2. $p = Pq$ e $Q = \frac12q^2$. Quindi l'applicazione è $(q, p) \mapsto (\frac12q^2, p/q)$, e $dQ \wedge dP = q\,dq \wedge \bigl( \frac1qdp - \frac p{q^2}dq \bigr) = dq \wedge dp$. È il sollevamento cotangente di $h(q) = \frac12q^2$.
3. $Q^i - q^i = \varepsilon\,\partial G/\partial P_i$ e $p_i - P_i = \varepsilon\,\partial G/\partial q^i$. Al primo ordine possiamo valutare $G$ in $(q, p)$. Quindi $Q - q = \varepsilon\,\partial G/\partial p$ e $P - p = -\varepsilon\,\partial G/\partial q$. Questo è un passo di lunghezza $\varepsilon$ lungo il campo $X_G$, cioè le equazioni di Hamilton per $G$.
:::

::: answer chk:hjac-equation
1. $\frac12\bigl( (\partial_xS)^2 + (\partial_yS)^2 \bigr) - 1/\sqrt{x^2 + y^2} = E$.
2. No. Risolve l'equazione con $K = P_1^2$ per una massa unitaria, ma non dipende da $P_2$. La matrice delle derivate miste ha una colonna di zeri.
3. Per $K = P$ serve $\frac12(S')^2 = P$, quindi $S = \pm\sqrt{2P}\,q$ con $P > 0$. Allora $Q = \pm q/\sqrt{2P}$. La sua derivata è $K'(P) = 1$, quindi $Q$ è il tempo trascorso dal punto quando si trovava in $0$. Per $K = \frac12P^2$ prendi $S = qP$. Allora $Q = q$ è la posizione e la sua derivata è la velocità $P$. Si può aggiungere una funzione di $P$ a $S$. Questo sposta solo $Q$ di una costante lungo ogni moto.
:::

::: answer chk:hjac-principal
1. La velocità è $(q - q_0)/(t - t_0)$, quindi $\mathcal{S} = m\lvert q - q_0 \rvert^2/(2(t - t_0))$. Allora $\frac1{2m}\lvert \partial\mathcal{S}/\partial q \rvert^2 = m\lvert q - q_0 \rvert^2/(2(t - t_0)^2) = -\partial\mathcal{S}/\partial t$.
2. $\partial\mathcal{S}/\partial q = \nu(q\cos\nu t - q_0)/\sin\nu t$. Il moto è $q(s) = q_0\cos\nu s + \frac{p_0}\nu\sin\nu s$ con $p_0 = \nu(q - q_0\cos\nu t)/\sin\nu t$. Il suo momento finale è $-\nu q_0\sin\nu t + p_0\cos\nu t = \nu\bigl( q\cos\nu t - q_0(\cos^2\nu t + \sin^2\nu t) \bigr)/\sin\nu t$, lo stesso valore.
3. Esattamente uno per ogni $q$, poiché $\sin\frac{3\pi}2 = -1$ e quindi $p_0 = -q$. I moti si incrociano a $t = \pi$, ma in seguito si separano di nuovo. Il momento iniziale è una funzione liscia di $(q, t)$ anche per $\pi < t < 2\pi$ e lì $\mathcal{S}$ è definita dalla stessa formula. Ma l'azione non ha un minimo in questi moti.
:::

::: answer chk:hjac-separation
1. Prendi come $P_j$ l'energia dell'oscillatore $j$. Allora $w_j = \pm\sqrt{2P_j - \nu_j^2(q^j)^2}$ e $K = P_1 + P_2$.
2. $w_x = P_1$ e $w_y = \pm\sqrt{2(E - by) - P_1^2}$. Per $b \ne 0$ e con il segno superiore, $S = P_1x - \frac1{3b}\bigl( 2(E - by) - P_1^2 \bigr)^{3/2}$, con i parametri $(P_1, E)$ e $K = E$.
3. Il teorema della funzione implicita serve per risolvere rispetto a $w_j$. In un punto di inversione $\partial H/\partial p_r = p_r/m = 0$. Lì le due soluzioni $\pm\sqrt{\dots}$ si incontrano e nessuna delle due è una funzione liscia di $r$ e dei parametri.
:::

::: answer chk:hjac-kepler
1. Per un'orbita circolare $a = r_0$. Quindi $\Lambda = \sqrt{r_0}$ e $\ell' = r_0^{-3/2}$. I momenti $\Lambda = M$ e $M_3$ esistono, e $h$ esiste se $\lvert M_3 \rvert < M$. Gli angoli $\ell$ e $g$ non esistono.
2. $M^2 = mka(1 - e^2) = \Lambda^2(1 - e^2)$, quindi $e = \sqrt{1 - M^2/\Lambda^2}$.
3. $M_3 = 0$ significa che $\mathbf{M}$ è ortogonale all'asse $x_3$, quindi il piano dell'orbita contiene questo asse. La forma è una qualsiasi conica con fuoco $\mathbf{0}$. Le ellissi con $0 < e < 1$ appartengono a $\mathcal{D}$, poiché $0 < M$. Le coordinate $\vartheta$, $\varphi$ non funzionano dove un'orbita di questo tipo interseca l'asse, ma le variabili di Delaunay sì.
:::

::: answer chk:hjac-two-centers
1. Da fermo in $(0, y)$ tutti e due i termini dell'@eq:hjac-two-centers-f sono $0$, quindi $F = 0$. Sull'asse $x$ vale $xp_y - yp_x = 0$, quindi $F = \frac12c^2p_x^2 + cx\bigl( \frac{k_1}{x + c} - \frac{k_2}{x - c} \bigr)$.
2. $H = (p_\xi^2 + p_\eta^2)/(2c^2(\cosh^2\xi - \cos^2\eta))$ è la particella libera in coordinate ellittiche, e $F = \frac12\bigl( (xp_y - yp_x)^2 + c^2p_x^2 \bigr)$. Il momento angolare e $p_x$ qui sono tutti e due costanti.
3. Sul segmento $\xi = 0$, quindi $\cosh\xi = 1$. Invece lungo il moto $\cosh\xi \ge 1.926074$.
:::

::: answer chk:hjac-fronts
1. I fronti sono circonferenze centrate in $0$. I raggi risolvono $q' = \sqrt{2E}\,q/\lvert q \rvert$, quindi sono le semirette uscenti da $0$, percorse verso l'esterno con velocità $\sqrt{2E}$.
2. Il raggio usuale è $0.1/\sqrt{2(1 - y)}$. Questo vale $0.070711$ per $y = 0$ e $0.1$ per $y = \frac12$.
3. $S$ è liscia sulla sfera senza i due poli. Con $U = 0$ ed $E = \frac12$ la metrica di Jacobi coincide con la metrica usuale. La Parte 3 afferma che un arco di meridiano tra due punti è più corto di ogni altra curva in $V$ che li congiunge. Per due punti su meridiani diversi dà solo la minorazione $S(q_1) - S(q_0)$ per la lunghezza.
:::

## Esercizi

::: solution exr:hjac-identity
$p_i = \partial S/\partial q^i = P_i$ e $Q^i = \partial S/\partial P_i = q^i$. Per la seconda funzione $p = P$ e $Q = q + a$, una traslazione delle posizioni.
:::

::: solution exr:hjac-swap
Dalla @prop:hjac-types, $p = \partial S_1/\partial q = Q$ e $P = -\partial S_1/\partial Q = -q$. Per questa applicazione $\partial Q/\partial p = 1$, $\partial P/\partial p = 0$, $\partial Q/\partial q = 0$ e $\partial P/\partial q = -1$. Quindi ha i tipi $S_1$ e $S_4$. Non esiste alcuna funzione $S_2(q, P)$ né $S_3(p, Q)$, poiché $P = -q$ e $Q = p$: queste coppie non sono coordinate. La funzione $S_4(p, P) = pP$ dà $q = -P$ e $Q = p$.
:::

::: solution exr:hjac-free
L'equazione è $\frac{\partial S}{\partial t} + \frac1{2m}\bigl\lvert \frac{\partial S}{\partial q} \bigr\rvert^2 = 0$. Qui $\frac{\partial S}{\partial t} = -m\lvert q - P \rvert^2/(2t^2)$ e $\frac{\partial S}{\partial q} = m(q - P)/t$, quindi l'equazione è soddisfatta. La matrice delle derivate miste è $-\frac mtI$, che è invertibile. Inoltre $Q = \partial S/\partial P = -m(q - P)/t$. Quindi $q(t) = P - \frac1mQt$: il parametro $P$ è la posizione a $t = 0$ e $-Q$ è il momento. Questa $S$ è la funzione principale con condizione iniziale $q_0 = P$.
:::

::: solution exr:hjac-generating
1. Sia $A = (\partial^2S/\partial q^i\,\partial P_j)$. La derivata di $\alpha(q, P) = (q, \partial S/\partial q)$ ha determinante $\det A$, e la derivata di $\beta(q, P) = (\partial S/\partial P, P)$ ha determinante $\det A^{\mathsf T}$. Tutti e due sono diversi da $0$. Per il @thm:inverse-function tutte e due le applicazioni sono diffeomorfismi da un intorno di $(q_0, P_0)$ su insiemi aperti. Quindi $\Phi = \beta \circ \alpha^{-1}$ è un diffeomorfismo da un intorno di $(q_0, p_0)$ su un intorno di $(Q_0, P_0)$, e l'@eq:hjac-generating dice esattamente che $\Phi(\alpha(q, P)) = \beta(q, P)$. L'@eq:hjac-ds è la definizione di $dS$. La sua derivata dà $\alpha^*\bigl( \sum dq^i \wedge dp_i \bigr) = \beta^*\bigl( \sum dQ^i \wedge dP_i \bigr)$. Poiché $\alpha$ è un diffeomorfismo, $\Phi$ è canonica.
2. Ora $\alpha$ è iniettiva su $D$. È un diffeomorfismo locale, quindi $\alpha(D)$ è aperto e $\alpha^{-1}$ è liscia su di esso. Allora $\Phi = \beta \circ \alpha^{-1}$ è definita su tutto $\alpha(D)$ ed è canonica con lo stesso calcolo. (È iniettiva solo se lo è anche $\beta$.)
3. La derivata di $(q, p) \mapsto (q, P(q, p))$ ha determinante $\det(\partial P/\partial p) \ne 0$. Quindi $(q, P)$ sono coordinate vicino al punto. In esse la forma $\theta = p\,dq + Q\,dP$ ha $d\theta = -\sum dq^i \wedge dp_i + \sum dQ^i \wedge dP_i = 0$. Su una palla intorno a $(q_0, P_0)$ esiste una $S$ tale che $dS = \theta$ per il @thm:drc-poincare-lemma, e questa è l'@eq:hjac-generating. La sua matrice è $\partial p/\partial P$ a $q$ fisso, l'inversa di $\partial P/\partial p$, quindi è invertibile. Due funzioni di questo tipo hanno lo stesso differenziale, quindi su una palla differiscono per una costante.
:::

::: solution exr:hjac-oscillator
Poni $E = \nu I$. Allora per $\lvert q \rvert < \sqrt{2I/\nu}$
$$ S(q, I) = \int_0^q\sqrt{2\nu I - \nu^2s^2}\,ds , \qquad Q = \frac{\partial S}{\partial I} = \int_0^q\frac{\nu\,ds}{\sqrt{2\nu I - \nu^2s^2}} = \arcsin\Bigl( q\sqrt{\frac{\nu}{2I}} \Bigr) , \qquad K(I) = \nu I . $$
Con $\varphi = Q$ ottieni $q = \sqrt{2I/\nu}\sin\varphi$ e $p = \sqrt{2\nu I - \nu^2q^2} = \sqrt{2\nu I}\cos\varphi$. Le nuove equazioni sono $I' = 0$ e $\varphi' = \nu$. Per $\nu = 1$ queste sono le formule dell'@ex:cano-polar. La funzione generatrice dà solo la parte $\lvert\varphi\rvert < \frac\pi2$ dove $p > 0$. Le formule per $q$ e $p$ sono canoniche per ogni $\varphi$.
:::

::: solution exr:hjac-falling
L'equazione è $\frac12\bigl( (\partial_xS)^2 + (\partial_yS)^2 \bigr) + by = E$. Sull'insieme $2(E - by) > P_1^2$, per la parte ascendente del moto,
$$ S = P_1x - \frac1{3b}\bigl( 2(E - by) - P_1^2 \bigr)^{3/2} . $$
Sia $w = \sqrt{2(E - by) - P_1^2}$. Allora $\partial S/\partial y = w$ e la matrice delle derivate di $(P_1, w)$ rispetto a $(P_1, E)$ ha determinante $1/w \ne 0$. Qui $K = E$. Per il @thm:hjac-jacobi
$$ \frac{\partial S}{\partial E} = -\frac wb = t - t_0 , \qquad \frac{\partial S}{\partial P_1} = x + \frac{P_1w}b = Q^1 . $$
Quindi $x = Q^1 + P_1(t - t_0)$. Da $w^2 = b^2(t - t_0)^2$ si ricava $y = \frac1b\bigl( E - \frac12P_1^2 \bigr) - \frac b2(t - t_0)^2$. Per $P_1 \ne 0$ poni $t - t_0 = (x - Q^1)/P_1$. L'orbita è la parabola $y = \frac1b\bigl( E - \frac12P_1^2 \bigr) - \frac b{2P_1^2}(x - Q^1)^2$. La parte discendente, con $-w$, dà l'altra metà.
:::

::: solution exr:hjac-central
1. Dove $w_r > 0$, $r$ cresce in $t$, quindi possiamo usare $r$ come variabile del moto. Allora $\dfrac{d\theta}{dr} = \dfrac{\theta'}{r'} = \dfrac{M}{mr^2}\cdot\dfrac m{w_r} = \dfrac M{r^2w_r}$. Integra in $r$.
2. Vale $M_3 = M\cos\iota$ e $\sin^2\vartheta = 1 - \sin^2\iota\sin^2\psi$. Quindi $\sin^2\vartheta - \cos^2\iota = \sin^2\iota\cos^2\psi$, e la radice è
$$ \sqrt{M^2 - \frac{M_3^2}{\sin^2\vartheta}} = \frac{M\sin\iota\cos\psi}{\sin\vartheta} . $$
Da $-\sin\vartheta\,d\vartheta = \sin\iota\cos\psi\,d\psi$ ottieni $-d\vartheta/\text{radice} = d\psi/M$. I limiti $s = \vartheta$ e $s = \frac\pi2$ corrispondono a $\psi$ e $0$. Quindi la derivata rispetto a $M$ è
$$ \int_\vartheta^{\pi/2}\frac{M\,ds}{\sqrt{M^2 - M_3^2/\sin^2s}} = \int_0^\psi d\psi' = \psi , $$
e la derivata rispetto a $M_3$ è $-\int_0^\psi\dfrac{\cos\iota}{\sin^2\vartheta}\,d\psi'$. Lungo il moto $mr^2\sin^2\vartheta\,\varphi' = M_3$ e $mr^2\psi' = M$. Quindi $d\varphi/d\psi = \cos\iota/\sin^2\vartheta$. Questo è un fatto che riguarda la circonferenza massima e non dipende da come il corpo la percorre. Al nodo $\varphi = h$ e $\psi = 0$. Quindi l'integrale è $-(\varphi - h)$.
:::

::: solution exr:hjac-running
$E = \frac12 \cdot 1.44 - 1 = -0.28$ e $a = 1/0.56 = 25/14 = 1.785714$. Quindi $\Lambda = \sqrt a = 1.336306$ e $\ell' = \Lambda^{-3} = 0.419066$. Il corpo parte dal punto più vicino, poiché $\mathbf{x} \cdot \mathbf{p} = 0$ e $1 < a$. Quindi $\ell = \pi/2$ a $t = T/4 = 3.748330$. A questo istante $u - 0.44\sin u = \pi/2$, quindi $u > \pi/2$. Il corpo è più vicino al punto più lontano: la sua coordinata $a(\cos u - e)$ lungo l'asse è negativa (@sec:nwtn-kepler-equation), quindi $f > \pi/2$. Ha percorso più di un quarto dell'orbita attorno al centro.
:::

::: solution exr:hjac-compute
| $N$ | $2t - T$ | $2\theta - 2\pi$ |
| --- | --- | --- |
| 1 | $0$ | $2.62 \cdot 10^{-3}$ |
| 2 | $0$ | $-7.60 \cdot 10^{-4}$ |
| 4 | $0$ | $-2.35 \cdot 10^{-6}$ |
| 8 | $0$ | $-2 \cdot 10^{-11}$ |

Qui $0$ significa minore di $10^{-12}$. Per $U = -1/r$ la variabile $s$ è l'anomalia eccentrica, e $dt/ds = \sqrt a\,r = \sqrt a\,a(1 - e\cos s)$. I punti di Gauss di tutte le parti insieme si dispongono in modo simmetrico rispetto a $s = \pi/2$, dove $\cos s$ è dispari. Così il coseno dà $0$ e la costante viene integrata esattamente. Questo accade solo per $s_1 = \pi$. Per l'angolo, $d\theta/ds$ è una costante per $1/(1 - e\cos s)$, e l'errore decresce rapidamente con $N$, ma non è $0$. La funzione nel pacchetto è `Quadrature` in `examples/C8/hamjac`.
:::

::: solution exr:hjac-lean
Il lemma richiede tre fatti: $f$ è integrabile sull'intervallo, $f$ è misurabile vicino a $x$ e $f$ è continua in $x$. Tutti vengono dalla continuità di $f$.

```lean
example (f : ℝ → ℝ) (hf : Continuous f) (x : ℝ) :
    HasDerivAt (fun u => ∫ s in (0 : ℝ)..u, f s) (f x) x :=
  intervalIntegral.integral_hasDerivAt_right (hf.intervalIntegrable 0 x)
    (hf.stronglyMeasurableAtFilter _ _) hf.continuousAt
```
:::

::: solution exr:hjac-time
Usa $(q, P, t)$ come coordinate dello spazio degli stati e dei tempi. Questo è possibile vicino a ogni punto del dominio, per l'@eq:hjac-mixed. Allora $dS = p\,dq + Q\,dP + \frac{\partial S}{\partial t}dt$. Applica $d$ a tutti e due i membri, e usa $d\frac{\partial S}{\partial t} = dK - dH$. Il risultato è
$$ \sum_i dq^i \wedge dp_i + dH \wedge dt = \sum_i dQ^i \wedge dP_i + dK \wedge dt . $$
Chiama questa forma $\Omega_H$. Una curva $(q(t), p(t), t)$ con vettore tangente $V$ risolve le equazioni di Hamilton per $H$ esattamente quando $i_V\Omega_H = 0$. Infatti $V$ ha componenti $q'$, $p'$ e $1$, quindi
$$ i_V\Omega_H = \sum_i \Bigl( q'^i - \frac{\partial H}{\partial p_i} \Bigr) dp_i - \sum_i \Bigl( p_i' + \frac{\partial H}{\partial q^i} \Bigr) dq^i + c\,dt $$
con un certo numero $c$. Se $i_V\Omega_H = 0$, allora tutte le parentesi sono $0$. Se le parentesi sono $0$, allora $c = i_V\Omega_H(V) = \Omega_H(V, V) = 0$, e quindi $i_V\Omega_H = 0$. Il secondo membro della prima equazione ha la stessa forma in $(Q, P)$ e $K$. Quindi la stessa condizione sulla stessa curva dice che $(Q(t), P(t))$ risolve le equazioni di Hamilton per $K$.
:::

::: solution exr:hjac-jacobi
Tutte le derivate di $S$ sono calcolate in $(q(t), P, t)$ e quelle di $H$ in $(q(t), p(t), t)$.

1. Deriva l'@eq:hjac-jacobi rispetto a $t$ e l'@eq:hjac-time rispetto a $P_i$:
$$ \sum_j\frac{\partial^2S}{\partial P_i\,\partial q^j}q'^j + \frac{\partial^2S}{\partial P_i\,\partial t} = 0 , \qquad \frac{\partial^2S}{\partial P_i\,\partial t} + \sum_j\frac{\partial H}{\partial p_j}\frac{\partial^2S}{\partial P_i\,\partial q^j} = 0 . $$
Sottrai. Allora $\sum_j\frac{\partial^2S}{\partial P_i\,\partial q^j}\bigl( q'^j - \frac{\partial H}{\partial p_j} \bigr) = 0$ per ogni $i$. La matrice è invertibile, quindi $q'^j = \partial H/\partial p_j$. Deriva poi $p_i(t) = \partial S/\partial q^i$ rispetto a $t$ e l'@eq:hjac-time rispetto a $q^i$:
$$ p_i' = \sum_j\frac{\partial^2S}{\partial q^i\,\partial q^j}q'^j + \frac{\partial^2S}{\partial q^i\,\partial t} , \qquad \frac{\partial^2S}{\partial q^i\,\partial t} + \frac{\partial H}{\partial q^i} + \sum_j\frac{\partial H}{\partial p_j}\frac{\partial^2S}{\partial q^i\,\partial q^j} = 0 . $$
Con $q'^j = \partial H/\partial p_j$ le due danno $p_i' = -\partial H/\partial q^i$.
2. Poni $Q^i = \frac{\partial S}{\partial P_i}(q_0, P, t_0)$. Per l'@eq:hjac-complete e il @thm:implicit-function le equazioni @eq:hjac-jacobi ammettono una soluzione liscia $\tilde{q}(t)$ vicina a $t_0$ con $\tilde{q}(t_0) = q_0$. Per la parte 1, $\tilde{q}(t)$ e $\tilde{p}(t) = \frac{\partial S}{\partial q}(\tilde{q}(t), P, t)$ risolvono le equazioni di Hamilton. Hanno come condizioni iniziali $q_0$ e $p_0$. Una soluzione è determinata dalle sue condizioni iniziali, quindi questo è il moto.
3. Nelle nuove coordinate $H$ è $K(P)$ per l'@eq:hjac-kp. L'applicazione non dipende da $t$, quindi per la @prop:hjac-time i moti risolvono le equazioni di Hamilton per $K$. Sono $P_i' = -\partial K/\partial Q^i = 0$ e $Q'^i = \partial K/\partial P_i$. Il secondo membro è costante, poiché $P$ è costante. Quindi $Q^i(t) = Q^i(0) + \frac{\partial K}{\partial P_i}t$, e $Q^i = \frac{\partial S}{\partial P_i}(q(t), P)$.
:::

::: solution exr:hjac-principal-function
La soluzione delle equazioni di Hamilton dipende in modo liscio da $s$ e dal primo momento, e questa è una funzione liscia di $(q, t)$. Quindi $\gamma_{q, t}(s)$ è liscia in $(q, t, s)$ e $\mathcal{S}$ è liscia.

*La derivata rispetto a $q$.* Fissa $t$ e varia $q^i$ di $\varepsilon$. Le curve $\gamma_{q + \varepsilon e_i, t}$ costituiscono una variazione di $\gamma = \gamma_{q, t}$ su $[t_0, t]$. Il suo campo $h = \partial_\varepsilon\gamma$ soddisfa $h(t_0) = 0$ e $h(t) = e_i$, poiché gli estremi sono $q_0$ e $q + \varepsilon e_i$. Per il @thm:varp-first-variation la derivata dell'azione è il termine $L_v \cdot h$ all'estremo $t$ meno quello in $t_0$, più un integrale che è $0$ per un moto. Quindi $\partial\mathcal{S}/\partial q^i = p_i$.

*La derivata rispetto a $t$.* Fissa $q$ e poni $h(s) = \partial_t\gamma_{q, t}(s)$. Ancora una volta $h(t_0) = 0$. Deriva $\gamma_{q, t}(t) = q$ rispetto a $t$. Si ottiene $\gamma_{q, t}'(t) + h(t) = 0$, quindi $h(t) = -v$, dove $v$ è l'ultima velocità. Nell'@eq:hjac-principal sia il limite superiore sia la curva dipendono da $t$. Quindi
$$ \frac{\partial\mathcal{S}}{\partial t} = L(q, v, t) + p \cdot h(t) = L - p \cdot v = -H(q, p, t) . $$
Le due formule insieme danno l'@eq:hjac-dprincipal. Sostituisci $p = \partial\mathcal{S}/\partial q$ nell'ultima formula. Il risultato è l'@eq:hjac-time.
:::

::: solution exr:hjac-turning
Per il @lem:li-differentiate-under, $g(s, P) = (s - \rho)\,h(s, P)$ con la funzione liscia $h = \int_0^1\frac{\partial g}{\partial r}(\rho + \tau(s - \rho), P)\,d\tau$. Vale $h > 0$ in $s = \rho$, dove $h = \partial g/\partial r$, e per $\rho < s < R$, dove $g > 0$. Poni $s = \rho + y^2$. Allora $F = G(\sqrt{r - \rho(P)}, P)$ con
$$ G(x, P) = \int_0^x2y^2\sqrt{h(\rho + y^2, P)}\,dy . $$
$G$ è liscia, quindi $F$ è liscia per $r > \rho$. Sia $r_1$ compreso tra $\rho(P)$ e $r$. Su $[r_1, r]$ possiamo derivare sotto il segno di integrale, quindi $\partial_{P_j}F(r, P) - \partial_{P_j}F(r_1, P)$ è l'integrale di $\frac{\partial g/\partial P_j}{2\sqrt g}$ da $r_1$ a $r$. Sia $r_1 \to \rho(P)$ e poni $x = \sqrt{r_1 - \rho}$. Allora
$$ \partial_{P_j}F(r_1, P) = \partial_{P_j}G - \frac{\partial_{P_j}\rho}{2x}\,\partial_xG \to 0 , $$
poiché $\partial_{P_j}G = O(x^3)$ e $\partial_xG = O(x^2)$. L'integrale converge in $\rho$, perché la funzione integranda è al più una costante per $1/\sqrt{s - \rho}$.
:::

::: solution exr:hjac-two-centers
1. La formula $\cosh(\xi + i\eta) = \cosh\xi\cos\eta + i\sinh\xi\sin\eta$ dà $x + iy = c\cosh(\xi + i\eta)$. La sua derivata è $c\sinh(\xi + i\eta)$, con quadrato del valore assoluto $D = c^2(\cosh^2\xi - \cos^2\eta)$. Quindi $dx^2 + dy^2 = D(d\xi^2 + d\eta^2)$ e l'energia cinetica è $(p_\xi^2 + p_\eta^2)/(2D)$. Per l'@eq:hjac-elliptic-distances si ha $D = r_1r_2$. Quindi
$$ -\frac{k_1}{r_1} - \frac{k_2}{r_2} = -\frac{k_1r_2 + k_2r_1}D = \frac{-c(k_1 + k_2)\cosh\xi + c(k_1 - k_2)\cos\eta}D . $$
2. Questo è il caso 2 della @prop:hjac-separation con
$$ \begin{gathered} A_1 = \tfrac12p_\xi^2 - c(k_1 + k_2)\cosh\xi , \quad A_2 = \tfrac12p_\eta^2 + c(k_1 - k_2)\cos\eta , \\ B_1 = c^2\cosh^2\xi , \quad B_2 = -c^2\cos^2\eta . \end{gathered} $$
Con $\beta = -F$ le equazioni dell'@eq:hjac-quotient sono quelle dell'@eq:hjac-two-centers-momenta.
3. Fuori dal segmento sia $F = -(A_1 - HB_1) = A_2 - HB_2$. Le funzioni $A_1$ e $B_1$ dipendono solo da $(\xi, p_\xi)$, mentre $A_2$ e $B_2$ solo da $(\eta, p_\eta)$. Quindi $\{A_1, HD\} = \{A_1, A_1 + A_2\} = 0$ e $\{B_1, HD\} = \{B_1, A_1\}$, dove $HD = A_1 + A_2$ e $D = B_1 + B_2$. Per la regola del prodotto
$$ D\{A_1, H\} = -H\{A_1, B_1\} , \qquad D\{B_1, H\} = \{B_1, A_1\} . $$
Quindi $D\{A_1 - HB_1, H\} = -H\{A_1, B_1\} - H\{B_1, A_1\} = 0$, e $F$ è costante lungo ogni moto.

Ora calcola $F = \frac12p_\eta^2 + c(k_1 - k_2)\cos\eta + Hc^2\cos^2\eta$ in $x$, $y$. Da $p_\eta = -c\cosh\xi\sin\eta\,p_x + c\sinh\xi\cos\eta\,p_y$ e dall'@eq:hjac-elliptic si ottiene, moltiplicando,
$$ p_\eta^2 + c^2\cos^2\eta\,(p_x^2 + p_y^2) - (xp_y - yp_x)^2 = c^2p_x^2\bigl( \cos^2\eta + \cosh^2\xi\sin^2\eta - \sinh^2\xi\sin^2\eta \bigr) = c^2p_x^2 . $$
Il resto è $c\cos\eta\bigl( k_1(1 - \frac{c\cos\eta}{r_1}) - k_2(1 + \frac{c\cos\eta}{r_2}) \bigr)$. Poiché $r_1 - c\cos\eta = r_2 + c\cos\eta = c\cosh\xi$, si ha $c\cos\eta \cdot c\cosh\xi\,(k_1/r_1 - k_2/r_2) = cx(k_1/r_1 - k_2/r_2)$. Questa è l'@eq:hjac-two-centers-f. La formula è liscia lontano dai due centri, e lo è anche $\{F, H\}$. Questa parentesi è $0$ in tutti gli stati esterni al segmento. Questi stati sono densi, quindi è $0$ anche sul segmento.
:::

::: solution exr:hjac-parabolic
Qui $x + iy = \frac12(\sigma + i\tau)^2$, quindi $dx^2 + dy^2 = (\sigma^2 + \tau^2)(d\sigma^2 + d\tau^2)$. Con $x = \frac12(\sigma^4 - \tau^4)/(\sigma^2 + \tau^2)$ e $1/r = 2/(\sigma^2 + \tau^2)$,
$$ H = \frac{\frac12p_\sigma^2 + \frac12p_\tau^2 - 2k + \frac b2(\sigma^4 - \tau^4)}{\sigma^2 + \tau^2} . $$
Questo è il caso 2 della @prop:hjac-separation. Mettiamo metà di $-2k$ in ognuna delle due parti. I momenti sono
$$ \tfrac12p_\sigma^2 = E\sigma^2 + k - \tfrac b2\sigma^4 + \beta , \qquad \tfrac12p_\tau^2 = E\tau^2 + k + \tfrac b2\tau^4 - \beta . $$
Come nell'@exr:hjac-two-centers, $\beta$ è costante lungo il moto. Moltiplica la prima equazione per $\tau^2$ e la seconda per $\sigma^2$, e sottrai, per eliminare $E$:
$$ (\sigma^2 + \tau^2)\beta = \tfrac12(\tau^2p_\sigma^2 - \sigma^2p_\tau^2) + k(\sigma^2 - \tau^2) + \tfrac b2\sigma^2\tau^2(\sigma^2 + \tau^2) . $$
Da $p_\sigma = \sigma p_x + \tau p_y$ e $p_\tau = -\tau p_x + \sigma p_y$ ottieni $\tau p_\sigma + \sigma p_\tau = (\sigma^2 + \tau^2)p_y$ e $\tau p_\sigma - \sigma p_\tau = 2\sigma\tau p_x - (\sigma^2 - \tau^2)p_y = -2M$. Quindi $\beta = -p_yM + kx/r + \frac12by^2$. Quindi $p_yM - kx/r - \frac12by^2 = -\beta$ è costante. Per $b = 0$ è la prima componente del vettore di Runge-Lenz per una massa unitaria. Le coordinate non sono definite nel centro $\sigma = \tau = 0$.
:::

::: solution exr:hjac-optics
1. Nella prima variazione si muove anche il punto iniziale, e si ottiene il termine finale $-p_0 \cdot h(t_0)$. Quindi la funzione principale per tutti e due gli estremi ha $d\mathcal{S} = p\,dq - p_0\,dq_0 - E\,dt$. Con $W = \mathcal{S} + Et$ ottieni $dW = p\,dq - p_0\,dq_0 + t\,dE$. L'energia in tutti e due gli estremi è $E$, quindi
$$ \frac1{2m}\Bigl\lvert \frac{\partial W}{\partial q} \Bigr\rvert^2 + U(q) = E , \qquad \frac1{2m}\Bigl\lvert \frac{\partial W}{\partial q_0} \Bigr\rvert^2 + U(q_0) = E . $$
2. La lunghezza nella metrica di Jacobi è $\int\sqrt{2m(E - U)}\,d\lvert q \rvert$. Per il @thm:varp-jacobi-metric i moti di energia $E$, dove $U < E$, sono le sue curve stazionarie a meno del parametro. Quindi $\mathsf{n} = \sqrt{2m(E - U)}$. Un multiplo costante di $\mathsf{n}$ ha gli stessi raggi.
3. Sia $A = \sqrt{s + b\rho}$, $B = \sqrt{s - b\rho}$, sia $e$ il versore dell'asse $y$ e $n = (q - q_0)/\rho$. Allora $\partial s/\partial q = -be$ e $\partial\rho/\partial q = n$, quindi
$$ \frac{\partial W}{\partial q} = \tfrac12A(n - e) + \tfrac12B(n + e) . $$
Ora $(n - e) \cdot (n + e) = 0$, $\lvert n - e \rvert^2 = 2 - 2n \cdot e$ e $\lvert n + e \rvert^2 = 2 + 2n \cdot e$. Quindi
$$ \Bigl\lvert \frac{\partial W}{\partial q} \Bigr\rvert^2 = \tfrac12(A^2 + B^2) - \tfrac12(A^2 - B^2)\,n \cdot e = s - b\rho\,n \cdot e = s - b(y - y_0) = 2(E - by) . $$
La formula per $W$ non cambia quando si scambiano $q$ e $q_0$. Quindi vale anche la seconda equazione.
:::

::: solution exr:hjac-ellipsoid
1. Sia $\phi(\mu) = \sum x_i^2/(a_i - \mu) - 1$. È crescente su ogni intervallo tra i poli e passa da $-\infty$ a $+\infty$ su $(a_3, a_2)$ e su $(a_2, a_1)$. Ognuno di questi intervalli ha esattamente una radice. Su $(-\infty, a_3)$ cresce da $-1$ a $+\infty$ e la sua radice è $0$, poiché il punto appartiene all'ellissoide. Il numeratore ha grado $3$, quindi non ci sono altre radici, e
$$ 1 - \sum_i\frac{x_i^2}{a_i - \mu} = \frac{\mu(\mu - \mu_1)(\mu - \mu_2)}{\prod_i(\mu - a_i)} , \qquad x_i^2 = \frac{a_i(a_i - \mu_1)(a_i - \mu_2)}{\prod_{j \ne i}(a_i - a_j)} . $$
La seconda formula si ottiene confrontando i residui in $\mu = a_i$.
2. Il logaritmo della formula per $x_i^2$ dà $\partial x_i/\partial\mu_k = -\frac12x_i/(a_i - \mu_k)$. Quindi
$$ \begin{gathered} \frac{\partial x}{\partial\mu_1} \cdot \frac{\partial x}{\partial\mu_2} = \frac14\sum_i\frac{x_i^2}{(a_i - \mu_1)(a_i - \mu_2)} = \frac{\phi(\mu_1) - \phi(\mu_2)}{4(\mu_1 - \mu_2)} = 0 , \\ \Bigl\lvert \frac{\partial x}{\partial\mu_k} \Bigr\rvert^2 = \tfrac14\sum_i\frac{x_i^2}{(a_i - \mu_k)^2} = \tfrac14\phi'(\mu_k) . \end{gathered} $$
Deriva la prima formula della parte 1 nei suoi zeri: $\phi'(\mu_1) = -\mu_1(\mu_1 - \mu_2)/\prod_i(\mu_1 - a_i) = -\mu_1(\mu_2 - \mu_1)/\prod_i(a_i - \mu_1)$. Quindi $\lvert\partial x/\partial\mu_1\rvert^2 = (\mu_2 - \mu_1)/A(\mu_1)$. Allo stesso modo $\lvert\partial x/\partial\mu_2\rvert^2 = -(\mu_2 - \mu_1)/A(\mu_2)$. Tutti e due sono positivi, poiché $A(\mu_1) > 0 > A(\mu_2)$. Le coordinate sono ortogonali, quindi $H$ è metà della somma dei $p_k^2$ divisa per questi quadrati, che dà la formula indicata.
3. Questo è il caso 2 della @prop:hjac-separation con $B_1 = -\mu_1$ e $B_2 = \mu_2$. Tutte e due le parti danno la stessa equazione $\frac12A(\mu)p^2 + E\mu = \beta$, per $(\mu_1, p_1)$ e per $(\mu_2, p_2)$. Quindi
$$ S = \sum_{k = 1}^2\int\sqrt{\frac{2(\beta - E\mu_k)}{A(\mu_k)}}\,d\mu_k = \sum_{k = 1}^2\int\sqrt{\frac{\mu_k(E\mu_k - \beta)}{2\prod_i(a_i - \mu_k)}}\,d\mu_k , $$
con un segno per ogni radice. Le geodetiche sono date da $\partial S/\partial\beta = \text{const}$, e $\partial S/\partial E = t + \text{const}$ dà il tempo. Gli integrali contengono la radice quadrata di un polinomio di grado $5$ in $\mu$.
:::
