---
title: Il teorema di Levi-Civita
source: content/G8-riemannian-geometry/02-levi-civita-connection/07-lcc-levi-civita.md
source_hash: "57eda2b6"
translator: agent
reviewed_by: ""
---

Sul fibrato tangente c'è un'ulteriore condizione, perché i campi vettoriali hanno le parentesi di Lie.

## Torsione

::: definition def:lcc-torsion (Torsione)
La **torsione di una connessione** $\nabla$ su $TM$ è
$$ T(X, Y) = \nabla_X Y - \nabla_Y X - [X, Y] . $$ {#eq:lcc-torsion}
La connessione è priva di torsione se $T = 0$.
:::

In $T(fX, Y)$ i due termini con $Yf$ si cancellano, e $T$ è antisimmetrico. Quindi $T$ è un tensore. In una carta $T(\partial_i, \partial_j) = (\Gamma^k_{ij} - \Gamma^k_{ji}) \partial_k$. Quindi una connessione è priva di torsione esattamente quando $\Gamma^k_{ij} = \Gamma^k_{ji}$ in ogni carta. Per un'applicazione $f(s, t)$ in $M$ questa simmetria dà
$$ D_s \, \partial_t f = D_t \, \partial_s f , $$ {#eq:lcc-symmetry}
perché nell'@eq:lcc-along-chart tutti e due i membri sono $(\partial_s \partial_t f^k + \Gamma^k_{ij} \, \partial_s f^i \, \partial_t f^j) \partial_k$.

## Una connessione per ogni metrica

::: theorem thm:lcc-levi-civita (Levi-Civita)
Sia $M$ una varietà riemanniana. Esiste esattamente una connessione su $TM$ che è metrica e priva di torsione.
:::

È la **connessione di Levi-Civita** di $M$. La dimostrazione trova una formula per $\langle \nabla_X Y, Z \rangle$ e poi la usa come definizione.

::: proof
*Unicità.* Sia $\nabla$ una connessione che soddisfa tutte e due le condizioni. Scrivi la condizione metrica @eq:lcc-metric per $X \langle Y, Z \rangle$, per $Y \langle Z, X \rangle$ e per $Z \langle X, Y \rangle$. Somma le prime due equazioni e sottrai la terza. Sostituisci $\nabla_Y X$ con $\nabla_X Y - [X, Y]$, e usa $\nabla_Y Z - \nabla_Z Y = [Y, Z]$ e $\nabla_X Z - \nabla_Z X = -[Z, X]$. Il risultato è
$$ \begin{aligned} 2 \langle \nabla_X Y, Z \rangle = {} & X \langle Y, Z \rangle + Y \langle Z, X \rangle - Z \langle X, Y \rangle \\ & + \langle [X, Y], Z \rangle - \langle [Y, Z], X \rangle + \langle [Z, X], Y \rangle . \end{aligned} $$ {#eq:lcc-koszul}
Il secondo membro non contiene $\nabla$, e $\langle \cdot, \cdot \rangle$ non è degenere. Quindi $\nabla_X Y$ è determinato.

*Esistenza.* Sia $C(X, Y, Z)$ il secondo membro dell'@eq:lcc-koszul. È additivo in ogni argomento. Con $fZ$ al posto di $Z$ i termini aggiuntivi $(Xf) \langle Y, Z \rangle + (Yf) \langle Z, X \rangle - (Yf) \langle Z, X \rangle - (Xf) \langle Z, Y \rangle$ si cancellano. Quindi $C(X, Y, \cdot)$ è lineare rispetto alle funzioni. È una $1$-forma, ed esiste esattamente un campo vettoriale $\nabla_X Y$ tale che $2 \langle \nabla_X Y, Z \rangle = C(X, Y, Z)$ per ogni $Z$. Verifichiamo le regole.

- *Lineare in $X$.* Per $fX$ i termini aggiuntivi sono $(Yf) \langle Z, X \rangle - (Zf) \langle X, Y \rangle - (Yf) \langle X, Z \rangle + (Zf) \langle X, Y \rangle = 0$.
- *Regola del prodotto.* Per $fY$ essi sono $(Xf) \langle Y, Z \rangle - (Zf) \langle X, Y \rangle + (Xf) \langle Y, Z \rangle + (Zf) \langle Y, X \rangle = 2 (Xf) \langle Y, Z \rangle$.
- *Torsione nulla.* Scambiando $X$ e $Y$, nell'espressione della somma cambia solo il termine $\langle [X, Y], Z \rangle$. Quindi $C(X, Y, Z) - C(Y, X, Z) = 2 \langle [X, Y], Z \rangle$.
- *Metrica.* In $C(X, Y, Z) + C(X, Z, Y)$ tutti i termini si cancellano tranne $2 X \langle Y, Z \rangle$.
:::

L'@eq:lcc-koszul è la **formula di Koszul**.

::: remark rem:lcc-nondegenerate (Che cosa ha usato la dimostrazione)
La dimostrazione ha usato che $\langle \cdot, \cdot \rangle$ è simmetrica, liscia e non degenere. Non ha usato che $\langle v, v \rangle$ è positiva. Quindi il teorema vale per una metrica di segnatura $(n - 1, 1)$, come nella teoria della relatività, che il Capitolo 15 tratta.
:::

## I simboli di Christoffel

Poni $X = \partial_i$, $Y = \partial_j$ e $Z = \partial_l$ nell'@eq:lcc-koszul. Le parentesi di Lie si annullano e, con la matrice inversa $(g^{kl})$ di $(g_{kl})$,
$$ \Gamma^k_{ij} = \tfrac{1}{2} \, g^{kl} \big( \partial_i g_{jl} + \partial_j g_{il} - \partial_l g_{ij} \big) . $$ {#eq:lcc-christoffel}

::: example ex:lcc-warped (Metriche rotazionali)
Sia $g = dr^2 + f(r)^2 d\theta^2$. L'unica derivata di un coefficiente diversa da $0$ è $\partial_r g_{\theta\theta} = 2ff'$. Quindi
$$ \Gamma^r_{\theta\theta} = -f f' , \qquad \Gamma^\theta_{r\theta} = \Gamma^\theta_{\theta r} = \frac{f'}{f} , $$ {#eq:lcc-warped-gamma}
e gli altri simboli sono $0$. Per $f = \sin r$ questa è la sfera, e $\nabla_{\partial_\theta} \partial_\theta = -\sin r \cos r \, \partial_r$ concorda con l'@eq:lcc-opening.
:::

::: example ex:lcc-half-plane (Il semipiano)
Sia $g = (dx^2 + dy^2)/y^2$ con $y > 0$. Allora $\partial_y g_{xx} = \partial_y g_{yy} = -2/y^3$, e l'@eq:lcc-christoffel dà
$$ \Gamma^x_{xy} = \Gamma^x_{yx} = -\frac{1}{y} , \qquad \Gamma^y_{xx} = \frac{1}{y} , \qquad \Gamma^y_{yy} = -\frac{1}{y} . $$ {#eq:lcc-half-plane-gamma}
Trasporta il vettore $V = \partial_y$ da $(0, b)$ lungo la retta orizzontale $c(t) = (t, b)$. Le equazioni sono $\dot{V}^x = V^y/b$ e $\dot{V}^y = -V^x/b$. Quindi $V(t) = \sin(t/b) \, \partial_x + \cos(t/b) \, \partial_y$. Il vettore ruota in senso orario, e l'angolo è la lunghezza iperbolica $t/b$ del cammino.
:::

## Isometrie e sottovarietà

La costruzione usa solo la metrica. Quindi un'isometria $\varphi \colon M \to N$ trasforma la connessione di $M$ in quella di $N$. Lo stesso vale per le isometrie locali, poiché le connessioni sono locali. Quindi le isometrie locali commutano con il trasporto parallelo.

::: proposition prop:lcc-submanifold (Sottovarietà)
Sia $N$ una varietà riemanniana con la connessione $\bar{\nabla}$, e sia $M \subseteq N$ una sottovarietà con la metrica indotta. Allora la connessione di Levi-Civita di $M$ è la componente tangenziale $\nabla_X Y = (\bar{\nabla}_X Y)^\top$.
:::

::: proof
Il campo $Y$ è una sezione di $TN|_M$, il pullback di $TN$ con l'inclusione. Per la @prop:lcc-induced questo fibrato ha una connessione $\bar{\nabla}$. Quindi il secondo membro ha senso. È una connessione su $TM$ come nell'@ex:lcc-projection, ed è metrica come nell'@ex:lcc-subbundle. Per la torsione, estendi $X$ e $Y$ a campi $\bar{X}$ e $\bar{Y}$ su un insieme aperto di $N$. Allora $\bar{\nabla}_{\bar{X}} \bar{Y} - \bar{\nabla}_{\bar{Y}} \bar{X} = [\bar{X}, \bar{Y}]$. Nei punti di $M$ questa parentesi è $[X, Y]$, che è tangente a $M$. Quindi le componenti tangenziali danno $T = 0$. Per il @thm:lcc-levi-civita questa è la connessione di Levi-Civita.
:::

Per $N = \mathbb{R}^m$ la connessione $\bar{\nabla}$ è la derivata ordinaria. Quindi la connessione per proiezione è la connessione di Levi-Civita. Per una superficie in $\mathbb{R}^3$ i simboli @eq:lcc-christoffel sono quelli della @def:egr-christoffel.

## Un cambio conforme della metrica della metrica

Sia $g' = e^{2u} g$. Nell'@eq:lcc-koszul le derivate del fattore $e^{2u}$ producono tre termini aggiuntivi, e
$$ \nabla'_X Y = \nabla_X Y + (Xu) Y + (Yu) X - \langle X, Y \rangle \operatorname{grad} u . $$ {#eq:lcc-conformal}
Qui il prodotto scalare e il gradiente appartengono a $g$. L'@exr:lcc-conformal chiede i dettagli.

::: example ex:lcc-conformal-half-plane (Il semipiano dalla metrica piatta)
Sia $g = dx^2 + dy^2$ con $y > 0$ e $u = -\log y$, quindi $g' = (dx^2 + dy^2)/y^2$. Allora $\nabla_{\partial_i} \partial_j = 0$, $\partial_x u = 0$, $\partial_y u = -1/y$ e $\operatorname{grad} u = -\frac{1}{y} \partial_y$. Quindi l'@eq:lcc-conformal dà
$$ \nabla'_{\partial_x} \partial_x = \frac{1}{y} \partial_y , \qquad \nabla'_{\partial_x} \partial_y = -\frac{1}{y} \partial_x , \qquad \nabla'_{\partial_y} \partial_y = -\frac{2}{y} \partial_y + \frac{1}{y} \partial_y = -\frac{1}{y} \partial_y . $$
Questi sono i simboli @eq:lcc-half-plane-gamma.
:::

::: pitfall pit:lcc-torsion-frame
In un riferimento che non deriva da una carta, torsione nulla non significa simboli simmetrici. Per un riferimento ortonormale $\nabla_{e_i} e_j - \nabla_{e_j} e_i = [e_i, e_j]$, e la parentesi di Lie non deve annullarsi. Usa l'@eq:lcc-christoffel solo per campi coordinati.
:::

::: check chk:lcc-levi-civita
1. Su $\mathbb{R}^3$ con la connessione banale $\nabla$ poni $\nabla'_X Y = \nabla_X Y + X \times Y$ con il prodotto vettoriale. È metrica? Qual è la sua torsione?
2. Quale connessione appartiene alla metrica $c^2 g$, con $c > 0$ costante?
3. Calcola i simboli di Christoffel di $dr^2 + r^2 d\theta^2$ dall'@eq:lcc-warped-gamma, e confronta con la terza domanda della Sezione 2.2.
:::
