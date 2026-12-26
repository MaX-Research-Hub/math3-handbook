---
title: Soluzioni
source: content/N2-multivariable-calculus/13-green/solutions.md
source_hash: "3c95408e"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:green-rectangle
1. $\operatorname{curl} \mathbf{F} = 2x - x = x$, quindi l'integrale è $\int_0^3 \int_0^1 x \, dx \, dy = 3 \cdot \tfrac{1}{2} = \tfrac{3}{2}$.
2. Da $(-1, 0)$ a $(1, 0)$, da $(1, 0)$ a $(1, 2)$, da $(1, 2)$ a $(-1, 2)$ e da $(-1, 2)$ a $(-1, 0)$.
:::

::: answer chk:green-elementary
1. Come regione sull'asse $x$: $-2 \le x \le 2$ e $-\sqrt{4 - x^2} \le y \le \sqrt{4 - x^2}$. Come regione sull'asse $y$: $-2 \le y \le 2$ e $-\sqrt{4 - y^2} \le x \le \sqrt{4 - y^2}$.
2. $\operatorname{curl} \mathbf{F} = -3x^2 - 3y^2$. In coordinate polari l'integrale doppio è $\int_0^{2\pi} \int_0^1 (-3r^2) \, r \, dr \, d\theta = -\tfrac{3}{4} \cdot 2\pi = -\tfrac{3\pi}{2}$.
:::

::: answer chk:green-pieces
1. I rettangoli $[-2, 2] \times [1, 2]$, $[-2, 2] \times [-2, -1]$, $[-2, -1] \times [-1, 1]$ e $[1, 2] \times [-1, 1]$. Il quadrato esterno è percorso in senso antiorario e quello interno in senso orario.
2. Il campo è di classe $C^1$ su un insieme aperto che contiene la corona circolare $1 \le \lVert \mathbf{x} \rVert \le 5$, che si può dividere in quattro quarti elementari come nella @sec:green-pieces. Per la @prop:green-pieces, $\int_{C_5} \mathbf{F} \cdot d\mathbf{r} - \int_{C_1} \mathbf{F} \cdot d\mathbf{r} = \iint 0 \, dA = 0$.
:::

::: answer chk:green-general
1. L'origine si trova all'esterno del primo quadrato, quindi l'integrale è 0. Si trova all'interno di $[-1, 1]^2$, quindi l'integrale è $2\pi$ per la @prop:green-angle-field.
2. L'origine si trova all'interno dell'ellisse. Percorrendola in senso antiorario l'integrale è $2\pi$, quindi in senso orario è $-2\pi$.
:::

::: answer chk:green-area
1. I termini sono $1 \cdot 2 - 4 \cdot 1 = -2$, $4 \cdot 5 - 2 \cdot 2 = 16$ e $2 \cdot 1 - 1 \cdot 5 = -3$. La loro somma è 11, quindi l'area è $11/2$.
2. Per $t = 0$ la curva si trova in $(1, 0)$ e si muove verso l'alto, quindi è percorsa in senso antiorario. Con $\int x \, dy$ e $dy = 2\cos 2t \, dt$, l'area è $\int_{-\pi/2}^{\pi/2} 2 \cos t \cos 2t \, dt = \int_{-\pi/2}^{\pi/2} (\cos 3t + \cos t) \, dt = -\tfrac{2}{3} + 2 = \tfrac{4}{3}$.
:::

::: answer chk:green-flux
1. $\operatorname{div} \mathbf{F} = 2x + x = 3x$ e $\operatorname{curl} \mathbf{F} = y - (-1) = y + 1$.
2. $\operatorname{div} \mathbf{F} = 3x^2 + 3y^2$, e $\int_0^1 \int_0^1 (3x^2 + 3y^2) \, dx \, dy = 1 + 1 = 2$.
:::

## Esercizi

::: solution exr:green-verify-rectangle
Sul lato inferiore $y = 0$, quindi $P = 0$ e $dy = 0$, e il lato dà 0. Il lato destro è $(1, t)$ per $0 \le t \le 2$ e dà $\int_0^2 t^2 \, dt = 8/3$. Il lato superiore è percorso da $(1, 2)$ a $(0, 2)$, e $P(x, 2) = 2x^2$, quindi dà $\int_1^0 2x^2 \, dx = -2/3$. Sul lato sinistro $x = 0$, quindi $Q = 0$ e $dx = 0$. L'integrale di linea è $8/3 - 2/3 = 2$.

Il rotore scalare è $y^2 - x^2$, e $\int_0^1 \int_0^2 (y^2 - x^2) \, dy \, dx = \int_0^1 (8/3 - 2x^2) \, dx = 8/3 - 2/3 = 2$.
:::

::: solution exr:green-compute
1. $\operatorname{curl} = 2 - 1 = 1$, quindi l'integrale è l'area $1/2$ del triangolo.
2. $\operatorname{curl} = 7 - 3 = 4$, quindi l'integrale è $4 \cdot 4\pi = 16\pi$. I termini $e^{\sin x}$ e $\sqrt{y^4 + 1}$ non hanno nessun effetto.
3. $\operatorname{curl} = 2x - x = x$, e $\int_0^2 \int_0^2 x \, dx \, dy = 2 \cdot 2 = 4$.
:::

::: solution exr:green-curl-div
1. $\operatorname{curl} \mathbf{F} = 1 - (-1) = 2$ e $\operatorname{div} \mathbf{F} = 1 + 1 = 2$.
2. $\operatorname{curl} \mathbf{F} = -e^x \sin y - (-e^x \sin y) = 0$ e $\operatorname{div} \mathbf{F} = e^x \cos y - e^x \cos y = 0$.
3. $\nabla f = (2xy, \ x^2 - y^2)$. Allora $\operatorname{curl} \mathbf{F} = 2x - 2x = 0$, come per ogni campo gradiente, e $\operatorname{div} \mathbf{F} = 2y - 2y = 0$.
:::

::: solution exr:green-orientation
1. Il bordo del quadrato è percorso in senso antiorario, e la circonferenza unitaria è percorsa in senso orario.
2. La circonferenza di raggio 4 è percorsa in senso antiorario, e le due circonferenze piccole sono percorse in senso orario.
3. Una curva chiusa: il segmento da $(-1, 0)$ a $(1, 0)$, poi la semicirconferenza superiore da $(1, 0)$ a $(-1, 0)$.
:::

::: solution exr:green-cycloid-area
1. Con $x = 3\cos t$ e $dy = 2\cos t \, dt$ si ottiene $\int_0^{2\pi} 6\cos^2 t \, dt = 6\pi$. Con $y = 2\sin t$ e $dx = -3\sin t \, dt$ si ottiene $-\int_0^{2\pi} (-6\sin^2 t) \, dt = 6\pi$.
2. Il bordo con orientazione positiva è percorso lungo l'asse $x$ da $(0, 0)$ a $(2\pi, 0)$, e poi all'indietro lungo l'arco, da $t = 2\pi$ a $t = 0$. Usiamo $-\int y \, dx$. Sull'asse $y = 0$, quindi dà 0. Sull'arco $dx = (1 - \cos t) \, dt$, e l'arco è percorso in senso inverso, quindi
$$ \operatorname{area} = -\int_{2\pi}^{0} (1 - \cos t)^2 \, dt = \int_0^{2\pi} \big( 1 - 2\cos t + \cos^2 t \big) \, dt = 2\pi + \pi = 3\pi . $$
:::

::: solution exr:green-astroid
Si ha $dx = -3\cos^2 t \sin t \, dt$ e $dy = 3\sin^2 t \cos t \, dt$, quindi
$$ x \, dy - y \, dx = 3\cos^4 t \sin^2 t + 3\sin^4 t \cos^2 t = 3\sin^2 t \cos^2 t = \tfrac{3}{4} \sin^2 2t $$
volte $dt$. Per l'@eq:green-area l'area è $\tfrac{1}{2} \int_0^{2\pi} \tfrac{3}{4} \sin^2 2t \, dt = \tfrac{3}{8} \pi$.
:::

::: solution exr:green-shoelace-practice
1. I termini sono $1 \cdot 1 - 5 \cdot 0 = 1$, $5 \cdot 4 - 4 \cdot 1 = 16$, $4 \cdot 3 - 0 \cdot 4 = 12$ e $0 \cdot 0 - 1 \cdot 3 = -3$. La loro somma è 26, quindi l'area è 13.
2. La diagonale da $(1, 0)$ a $(4, 4)$ divide il quadrilatero in due triangoli. Il primo ha come lati i vettori $(4, 1)$ e $(3, 4)$ a partire da $(1, 0)$, con determinante $16 - 3 = 13$. Il secondo ha come lati i vettori $(3, 4)$ e $(-1, 3)$, con determinante $9 + 4 = 13$. Ogni triangolo ha area $13/2$, quindi il totale è 13.
3. I termini sono $4$, $-16$, $15$ e $-3$, con somma 0. Il poligono è una farfalla i cui lati da $(1, 0)$ a $(4, 4)$ e da $(5, 1)$ a $(0, 3)$ si intersecano in $(2.5, 2)$. I suoi due lobi sono triangoli di area $3.25$ ciascuno. Uno è percorso in senso antiorario e l'altro in senso orario, quindi la formula dà $3.25 - 3.25 = 0$.
:::

::: solution exr:green-flux-practice
1. Sulla circonferenza $\mathbf{F} = (\cos^3 t, \sin^3 t)$ e $ds = dt$, quindi il flusso è $\int_0^{2\pi} (\cos^4 t + \sin^4 t) \, dt = \tfrac{3\pi}{4} + \tfrac{3\pi}{4} = \tfrac{3\pi}{2}$.
2. $\operatorname{div} \mathbf{F} = 3x^2 + 3y^2$, e $\int_0^{2\pi} \int_0^1 3r^2 \cdot r \, dr \, d\theta = 2\pi \cdot \tfrac{3}{4} = \tfrac{3\pi}{2}$.
:::

::: solution exr:green-annulus-zero
1. $\operatorname{curl} \mathbf{F} = 0 - \partial_y \ln(x^2 + y^2) = -2y/(x^2 + y^2)$. Questa funzione è dispari in $y$, e la corona circolare è simmetrico rispetto a $(x, y) \mapsto (x, -y)$, quindi l'integrale doppio è 0.
2. Sulla circonferenza $(r\cos t, r\sin t)$ il campo è $(\ln r^2, 0)$, costante, e $dx = -r\sin t \, dt$. Quindi l'integrale di linea è $-r \ln r^2 \int_0^{2\pi} \sin t \, dt = 0$ per ogni $r$. Il primo membro dell'@eq:green-annulus è $0 - 0$, il che è coerente.
:::

::: solution exr:green-shoelace-compute
1. Il programma dà le aree $5.6568542495$, $6.1229349178$, $6.2428903045$ e $6.2730969811$ per $m = 8, 16, 32, 64$, con gli errori $6.3 \cdot 10^{-1}$, $1.6 \cdot 10^{-1}$, $4.0 \cdot 10^{-2}$ e $1.0 \cdot 10^{-2}$.
2. L'applicazione $(x, y) \mapsto (2x, y)$ manda l'$m$-agono regolare inscritto nella circonferenza unitaria in questo poligono e raddoppia tutte le aree. Quindi l'area è $2 \cdot \tfrac{m}{2}\sin(2\pi/m) = m \sin(2\pi/m)$. Per lo sviluppo di Taylor del seno, $m\sin(2\pi/m) = 2\pi - \tfrac{4\pi^3}{3m^2} + \dots$, quindi l'errore è circa $4\pi^3/(3m^2)$ e diminuisce di un fattore circa 4 quando $m$ raddoppia.
:::

::: solution exr:green-angle-field
1. La rotazione di un quarto di giro manda il quadrato in se stesso, manda ogni lato nel lato successivo e manda $\mathbf{A}$ in se stesso. Quindi i quattro lati danno tutti lo stesso integrale. Il lato destro è $(1, t)$ per $-1 \le t \le 1$, dove $\mathbf{A} \cdot d\mathbf{r} = \tfrac{1}{1 + t^2} \, dt$. Dà $\int_{-1}^{1} \tfrac{dt}{1 + t^2} = 2\arctan 1 = \tfrac{\pi}{2}$. Il totale è $4 \cdot \tfrac{\pi}{2} = 2\pi$.
2. Il teorema di Green richiede un campo di classe $C^1$ su un insieme aperto che contenga tutto il quadrato. Il campo $\mathbf{A}$ non è definito nell'origine, che si trova nel quadrato, quindi il teorema non si applica.
3. Il quadrato $[1, 2] \times [-1, 1]$ non contiene l'origine, e $\mathbf{A}$ è di classe $C^1$ sul semipiano aperto $x > 0$ che lo contiene. Per il teorema di Green l'integrale è $\iint 0 \, dA = 0$.
:::

::: hint exr:green-curl-limit
Per il teorema di Green l'integrale di linea è $\iint_{R_h} \operatorname{curl} \mathbf{F} \, dA$, e $\operatorname{curl} \mathbf{F}(\mathbf{p}) = \tfrac{1}{h^2} \iint_{R_h} \operatorname{curl} \mathbf{F}(\mathbf{p}) \, dA$. Sottrai e maggiora l'integrando della differenza. Per il limite, usa il fatto che $\operatorname{curl} \mathbf{F}$ è continua in $\mathbf{p}$ e che ogni punto di $R_h$ si trova a distanza al più $h/\sqrt{2}$ da $\mathbf{p}$.
:::

::: hint exr:green-identities
1. Per la regola del prodotto, $\operatorname{div}(u \nabla v) = \nabla u \cdot \nabla v + u \, \Delta v$, e $(u \nabla v) \cdot \mathbf{n} = u \, \partial v / \partial n$.
2. Riscrivi la prima identità con $u$ e $v$ scambiati, e sottrai.
3. Poni $v = u$ nella prima identità. Si ottiene $\iint_D \lVert \nabla u \rVert^2 \, dA = 0$. Una funzione continua non negativa con integrale 0 è identicamente nulla, quindi $\nabla u = \mathbf{0}$ nell'interno di $D$. Allora $u$ è costante nell'interno, che è connesso per cammini, e $u = 0$ sul bordo dà la costante 0.
:::

::: hint exr:green-zero-curl
1. I due cammini formano insieme il bordo del rettangolo con vertici $(0, 0)$ e $(x, y)$, salvo l'orientazione. Applica il @thm:green-rectangle; un rettangolo con $x < 0$ o $y < 0$ si tratta nello stesso modo.
2. Con il primo cammino, $f(x, y) = \int_0^x P(t, 0) \, dt + \int_0^y Q(x, t) \, dt$, e con il secondo cammino $f(x, y) = \int_0^y Q(0, t) \, dt + \int_0^x P(t, y) \, dt$. Deriva la seconda forma rispetto a $x$ e la prima rispetto a $y$ per il teorema fondamentale del calcolo.
3. Per il campo angolare, un rettangolo con vertici $(0, 0)$ e $(x, y)$ contiene l'origine, dove il campo non è definito. Partendo da un altro punto, come $(1, 0)$, il rettangolo può comunque contenere l'origine.
:::

::: hint exr:green-planimeter
1. Un poligono con 2000 passi per lato dà $L$ volte la rotazione entro $10^{-6}$ da 1.
2. Il risultato non cambia purché il quadrato resti nella striscia $|y| < L$, poiché per il teorema di Green si ottiene $\operatorname{area}/L$ per ogni regione nella striscia.
3. Ogni giro aggiunge un integrale di linea, e il giro in senso orario dà l'opposto di un giro antiorario. Lo strumento mostra $2 - 1 = 1$ volta l'area.
:::

::: hint exr:green-rectangle-lean
Il teorema dà $\int \int (\partial_x f + \partial_y g)$ come integrale sui quattro lati $\int g(x, b_2) - \int g(x, a_2) + \int f(b_1, y) - \int f(a_1, y)$. Con $f = Q$ e $g = -P$ l'integrando è $Q_x - P_y$, e i termini sui lati sono i quattro lati del @thm:green-rectangle nella forma della sua dimostrazione. Per le ipotesi, prendi `f' x` e `g' x` uguali a `fderiv ℝ Q x` e `-fderiv ℝ P x`. Le funzioni sono continue perché derivabili. L'integrando è continuo sul rettangolo compatto, quindi è integrabile su di esso.
:::

::: hint exr:green-pick
Prendi un triangolo reticolare $T$ senza altri punti reticolari oltre ai suoi vertici. Mostra prima che il parallelogramma costruito su due dei suoi lati ricopre il piano per traslazioni reticolari, in modo che la sua area sia 1, l'area di una cella del reticolo. Allora $\operatorname{area}(T) = 1/2$, il che è coerente con $I = 0$ e $B = 3$.

Poi mostra che il secondo membro $I + B/2 - 1$ è additivo: se un poligono reticolare è diviso in due poligoni reticolari lungo un cammino di segmenti reticolari, i valori di $I + B/2 - 1$ si sommano. Conta come i punti sul taglio passano da punti di bordo a punti interni. Infine, dividi ogni poligono reticolare in triangoli reticolari, e ogni triangolo reticolare in triangoli senza altri punti reticolari.
:::
