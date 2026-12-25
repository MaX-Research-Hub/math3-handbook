---
title: Sistemi conservativi
source: content/N4-ordinary-differential-equations/11-phase-plane/03-phpl-conservative.md
source_hash: "b5797218"
translator: agent
reviewed_by: ""
---

Una particella su una retta sente una forza che dipende solo dalla sua posizione. La legge di Newton dà $x'' = F(x)$, e un'equazione di questo tipo ha un primo integrale, la sua energia. Le curve di livello dell'energia sono le orbite, quindi l'intero ritratto segue dal grafico di una funzione di una variabile.

::: definition def:phpl-conservative (Sistema conservativo)
Siano $I$ un intervallo aperto e $V \colon I \to \mathbb{R}$ di classe $C^2$. L'equazione $x'' = -V'(x)$, o il sistema
$$ x' = y , \qquad y' = -V'(x) $$ {#eq:phpl-conservative}
su $W = I \times \mathbb{R}$, è un **sistema conservativo**, e $V$ è la sua **energia potenziale**. La funzione $E(x, y) = \tfrac12 y^2 + V(x)$ è la sua energia.
:::

::: lean def:phpl-conservative
:::

Ogni forza continua $F$ su $I$ ha un potenziale, $V(x) = -\int_{x_0}^x F(s) \, ds$, quindi ogni equazione $x'' = F(x)$ con $F$ di classe $C^1$ è conservativa. Il pendolo $x'' = -\sin x$ ha $V = -\cos x$, e la molla $x'' = -x - x^3$ ha $V = \tfrac12 x^2 + \tfrac14 x^4$.

::: theorem thm:phpl-energy (L'energia si conserva)
Per il sistema conservativo @eq:phpl-conservative:

1. l'energia $E$ è un primo integrale, quindi ogni orbita sta in un insieme di livello di $E$;
2. se $(x(t), y(t))$ è una soluzione, allora anche $(x(-t), -y(-t))$ lo è, quindi il ritratto è simmetrico rispetto all'asse $x$ con il tempo invertito;
3. gli equilibri sono i punti $(c, 0)$ con $V'(c) = 0$, e se $V''(c) < 0$, allora $(c, 0)$ è un punto di sella con gli autovalori $\pm\sqrt{-V''(c)}$.
:::

::: proof
1. Lungo una soluzione, $\frac{d}{dt} E = y y' + V'(x) x' = -y V'(x) + V'(x) y = 0$. Quindi $E$ è costante lungo ogni soluzione (@def:exu-first-integral).

2. Siano $u(t) = x(-t)$ e $v(t) = -y(-t)$. Allora $u'(t) = -x'(-t) = -y(-t) = v(t)$ e $v'(t) = y'(-t) = -V'(x(-t)) = -V'(u(t))$.

3. Il campo si annulla dove $y = 0$ e $V'(x) = 0$. La matrice jacobiana in $(c, 0)$ è $\begin{pmatrix} 0 & 1 \\ -V''(c) & 0 \end{pmatrix}$, con polinomio caratteristico $\lambda^2 + V''(c)$. Se $V''(c) < 0$, le sue radici sono reali e di segno opposto.
:::

::: lean thm:phpl-energy
:::

In un punto $c$ con $V''(c) > 0$ il sistema lineare è un centro, e il tipo lineare non decide nulla (punto 2 della procedura nella @sec:phpl-portraits). Decide l'energia. Un insieme di livello $E = e$ è l'insieme dei punti $y = \pm\sqrt{2(e - V(x))}$ per gli $x$ con $V(x) \le e$. Pensa a una pallina che rotola sul grafico di $V$ con energia totale $e$. Si muove dove $V(x) \le e$ e torna indietro dove $V(x) = e$.

::: proposition prop:phpl-period (Moto in una buca)
Siano $a < b$ punti di $I$ con $V(a) = V(b) = e$, $V(x) < e$ per $a < x < b$, e $V'(a) < 0 < V'(b)$. Allora l'insieme
$$ C = \{ (x, y) : a \le x \le b , \ y^2 = 2(e - V(x)) \} $$
è una curva chiusa senza equilibri, è un'unica orbita, e le soluzioni su di essa sono periodiche con periodo
$$ T = 2 \int_a^b \frac{dx}{\sqrt{2(e - V(x))}} . $$ {#eq:phpl-period}
:::

::: proof
L'insieme $C$ è l'unione dei grafici di $\pm\sqrt{2(e - V(x))}$ su $[a, b]$, che si incontrano in $(a, 0)$ e $(b, 0)$. Su $C$ si ha $y = 0$ solo in questi due punti, e lì $V' \ne 0$. Quindi $C$ non contiene equilibri. L'integrale converge: vicino ad $a$ si ha $e - V(x) \ge \frac12 |V'(a)| (x - a)$, poiché $V'(a) < 0$, e quindi la funzione integranda è al massimo una costante per $(x - a)^{-1/2}$. Lo stesso vale vicino a $b$. Sia $\tau = \int_a^b dx / \sqrt{2(e - V(x))}$.

Poiché $V'(a) < 0 < V'(b)$, si ha $V > e$ subito a sinistra di $a$ e subito a destra di $b$. Quindi esiste un $\eta > 0$ tale che l'insieme di livello $E = e$ interseca la striscia $(a - \eta, b + \eta) \times \mathbb{R}$ esattamente in $C$. Una soluzione che parte da $C$ resta nell'insieme di livello, e per continuità non può saltare da $C$ a un'altra sua parte. Quindi $C$ è invariante, e poiché $C$ è compatto, il @thm:exu-blowup mostra che la soluzione con $(x(0), y(0)) = (a, 0)$ esiste per ogni istante. In $t = 0$ si ha $y' = -V'(a) > 0$, quindi $y > 0$ su un intervallo $(0, t^*)$, che prendiamo massimo. Su di esso $x$ cresce, e $x' = \sqrt{2(e - V(x))}$. La separazione delle variabili dà $t = \int_a^{x(t)} ds / \sqrt{2(e - V(s))} \le \tau$ per $0 < t < t^*$. Quindi $t^*$ è finito, $y(t^*) = 0$, e $x(t^*) = b$ poiché $x$ è cresciuto da $a$. Allora $t^* = \tau$. In $(b, 0)$ la forza $-V'(b)$ è negativa, e lo stesso ragionamento sulla metà inferiore di $C$ riporta la soluzione in $(a, 0)$ all'istante $2\tau$. Quindi la soluzione torna al punto di partenza, è periodica con periodo $2\tau$ per l'@exr:exu-periodic, e la sua orbita passa per ogni punto di entrambe le metà di $C$.
:::

Questo dimostra l'affermazione del Capitolo 3 per le curve di livello chiuse di un sistema conservativo, e la @sec:phpl-index la dimostra per ogni primo integrale. Un minimo stretto di $V$ dà un'intera famiglia di curve di questo tipo.

::: corollary cor:phpl-minimum (Un minimo del potenziale è un centro)
Sia $V'(c) = 0$ e $V''(c) > 0$. Allora $(c, 0)$ ha un intorno in cui ogni orbita diversa da $(c, 0)$ è un'orbita chiusa attorno a $(c, 0)$.
:::

::: proof
Scegliamo $\delta > 0$ con $V'' > 0$ su $[c - \delta, c + \delta]$. Allora $V'$ cresce, quindi $V' < 0$ su $[c - \delta, c)$ e $V' > 0$ su $(c, c + \delta]$. Sia $m = \min \{ V(c - \delta), V(c + \delta) \} > V(c)$. Per $V(c) < e < m$ il teorema dei valori intermedi dà un punto $a \in (c - \delta, c)$ e un $b \in (c, c + \delta)$ con $V(a) = V(b) = e$, e la @prop:phpl-period si applica. L'insieme $\{ E < m \} \cap ((c - \delta, c + \delta) \times \mathbb{R})$ è un intorno di $(c, 0)$, e ciascuno dei suoi punti diversi da $(c, 0)$ sta su una di queste curve.
:::

## Il pendolo e una doppia buca

Per il pendolo $V = -\cos x$ e $V''(0) = 1$. L'orbita con ampiezza $a \in (0, \pi)$ ha $e = -\cos a$ e si inverte in $\pm a$. La sostituzione $\sin(x/2) = k \sin\varphi$ con $k = \sin(a/2)$ trasforma l'@eq:phpl-period in
$$ T(a) = 4 \int_0^{\pi/2} \frac{d\varphi}{\sqrt{1 - k^2 \sin^2\varphi}} , $$ {#eq:phpl-pendulum-period}
un integrale ellittico completo di prima specie. Per $a$ piccolo la funzione integranda è vicina a $1 + \frac12 k^2 \sin^2\varphi$, e $T(a) \approx 2\pi(1 + a^2/16)$. Per $a \to \pi$ si ha $k \to 1$ e $T(a) \to \infty$, poiché l'orbita si avvicina al punto di sella $(\pi, 0)$ e lì si muove lentamente. La @fig:phpl-period mostra il grafico.

::: figure fig:phpl-period {fig=n4-phpl-period width=0.9}
Il periodo $T(a)$ del pendolo con ampiezza $a$, calcolato dall'@eq:phpl-pendulum-period (linea spessa), e l'approssimazione $2\pi(1 + a^2/16)$ (tratteggiata). La retta $T = 2\pi$ è il periodo dell'equazione lineare $x'' = -x$. Per $a = \pi/2$ il periodo è $7.416$, e per $a = 3$ è $16.16$.
:::

::: pitfall pit:phpl-isochronous (Il pendolo non è un orologio perfetto)
L'equazione lineare $x'' = -x$ ha periodo $2\pi$ per ogni ampiezza, e viene la tentazione di dire lo stesso del pendolo. Per l'ampiezza $\pi/3$, cioè $60$ gradi, il periodo è $6.743$, il $7$ per cento in più di $2\pi$. Un orologio a pendolo segna l'ora giusta solo se la sua ampiezza resta fissa.
:::

::: example ex:phpl-double-well (Un potenziale con due buche)
Sia $V(x) = \frac14 x^4 - \frac13 x^3 - x^2$, così che $V'(x) = x(x - 2)(x + 1)$ e $V''(x) = 3x^2 - 2x - 2$. Le buche sono in $-1$, con $V = -\frac{5}{12}$ e $V'' = 3$, e in $2$, con $V = -\frac83$ e $V'' = 6$. In mezzo c'è la gobba in $0$, con $V = 0$ e $V'' = -2$. Quindi $(-1, 0)$ e $(2, 0)$ sono centri per il @cor:phpl-minimum, e $(0, 0)$ è un punto di sella con autovalori $\pm\sqrt2$.

Il livello $E = 0$ del punto di sella incontra l'asse nelle radici $-1.4415$ e $2.7749$ di $3x^2 - 4x - 12$. È una figura a otto: due cappi, ciascuno dei quali lascia il punto di sella e vi ritorna. Queste sono le separatrici del punto di sella. Le orbite con $V(-1) < E < 0$ girano attorno alla buca sinistra, quelle con $-\frac83 < E < 0$ dentro il cappio destro girano attorno alla buca destra, e quelle con $E > 0$ girano attorno a entrambe. La @fig:phpl-potential disegna il potenziale sopra il ritratto. I periodi, calcolati dall'@eq:phpl-period, raccontano la stessa storia. Nella buca sinistra crescono dal valore lineare $2\pi/\sqrt3 = 3.628$ a $3.707$, $4.118$ e $5.226$ per le orbite per $(-0.8, 0)$, $(-0.5, 0)$ e $(-0.2, 0)$. Nella buca destra crescono da $2\pi/\sqrt6 = 2.565$ a $2.586$, $3.057$ e $3.887$ per $(1.8, 0)$, $(1, 0)$ e $(0.5, 0)$. Fuori dalla figura a otto scendono di nuovo: $5.454$ per $(2.9, 0)$ e $3.750$ per $(3.2, 0)$.
:::

::: figure fig:phpl-potential {fig=n4-phpl-potential panels=2 width=1.0}
(a) Il potenziale $V(x) = \frac14 x^4 - \frac13 x^3 - x^2$ con i livelli di energia delle orbite sotto. (b) Il ritratto di $x'' = -V'(x)$: curve di livello di $E = \frac12 y^2 + V(x)$ attorno ai centri $(-1, 0)$ e $(2, 0)$ (punti) e attorno a entrambi. La figura a otto $E = 0$ (linea spessa) passa per il punto di sella $(0, 0)$ e incontra l'asse in $-1.4415$ e $2.7749$.
:::

Vicino a una separatrice il periodo cresce senza limite. Vicino al punto di sella $V(x) \approx -x^2$, e la parte dell'@eq:phpl-period vicino a $x = 0$ si comporta come $\int dx / \sqrt{2(e + x^2)}$, che cresce come $\log(1/|e|)$ per $e \to 0$.

::: check chk:phpl-conservative
1. Trova il potenziale, gli equilibri e il loro tipo per $x'' = -x + x^3$.
2. Perché un equilibrio di un sistema conservativo non può mai essere un fuoco stabile?
3. Qual è il periodo delle piccole oscillazioni di $x'' = -4x - x^3$ attorno a $0$?
:::
