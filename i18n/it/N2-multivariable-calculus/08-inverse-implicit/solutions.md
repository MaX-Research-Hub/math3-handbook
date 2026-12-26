---
title: Soluzioni
source: content/N2-multivariable-calculus/08-inverse-implicit/solutions.md
source_hash: "918935b2"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:inv-local
1. $D\mathbf{f}(x, y) = \begin{bmatrix} 1 & 1 \\ y & x \end{bmatrix}$, con determinante $x - y$. Esso è nullo esattamente sulla retta $y = x$. Poiché $x + y$ e $xy$ non cambiano quando si scambiano $x$ e $y$, si ha $\mathbf{f}(x, y) = \mathbf{f}(y, x)$. Ogni intorno di un punto $(c, c)$ contiene i due punti $(c + t, c - t)$ e $(c - t, c + t)$ per $t > 0$ piccolo, e $\mathbf{f}$ manda entrambi nello stesso punto. Quindi $\mathbf{f}$ non è iniettiva vicino a $(c, c)$.
2. Per la @prop:inverse-derivative-rn, $D\mathbf{g}(\mathbf{f}(\mathbf{a})) = \begin{bmatrix} 1 & 2 \\ 3 & 4 \end{bmatrix}^{-1} = -\frac12 \begin{bmatrix} 4 & -2 \\ -3 & 1 \end{bmatrix} = \begin{bmatrix} -2 & 1 \\ 1.5 & -0.5 \end{bmatrix}$.
:::

::: answer chk:inv-contraction
1. Per la @prop:operator-norm-bound, $\lVert A \rVert \le (0.09 + 0.16 + 0.09)^{1/2} = \sqrt{0.34} \approx 0.583 < 1$. Quindi $\mathbf{g}$ è una contrazione di $\mathbb{R}^2$, poiché $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert = \lVert A(\mathbf{x} - \mathbf{y}) \rVert$. Il punto fisso risolve $(I - A)\mathbf{x} = \mathbf{b}$, cioè $0.7x - 0.4y = 1$ e $0.7y = 1$. Quindi $y = \tfrac{10}{7}$ e $x = \tfrac{110}{49}$.
2. La stima è $0.5^k \cdot 2/0.5 = 4 \cdot 2^{-k}$. È inferiore a $10^{-3}$ quando $2^k > 4000$, quindi per $k \ge 12$.
:::

::: answer chk:inv-inverse
1. $D\mathbf{f}(x, y) = \begin{bmatrix} 1 & 2y \\ 2x & 1 \end{bmatrix}$ è la matrice identità nell'origine. Per il @thm:inverse-function esiste un'inversa locale $\mathbf{g}$ vicino a $(0, 0)$, e $D\mathbf{g}(0, 0) = I$. Quindi $\mathbf{g}(0.01, 0.02) \approx (0.01, 0.02)$. Una correzione dalle equazioni $x = 0.01 - y^2$ e $y = 0.02 - x^2$ dà $(0.0096, 0.0199)$.
2. L'insieme $V$ deve essere aperto e $\mathbf{f}$ deve mandare $V$ su $W$. Definiamo $V$ all'interno della palla aperta e per questo ci serve che ogni soluzione $\mathbf{x}$ con $\mathbf{f}(\mathbf{x})$ in $W$ appartenga alla palla aperta. Una soluzione sulla sfera $\lVert \mathbf{x} - \mathbf{a} \rVert = r$ sarebbe esclusa.
:::

::: answer chk:inv-implicit-two
1. Per $F(x, y) = y^5 + y - x$, si ha $F_y = 5y^4 + 1 > 0$. Per ogni $x$ la funzione $y \mapsto y^5 + y$ è strettamente crescente con limiti $\pm\infty$, quindi assume il valore $x$ una sola volta, in $y = \varphi(x)$. Attorno a ogni punto della curva, il @thm:implicit-function-two-variables fornisce una funzione di classe $C^1$ il cui grafico è la curva, e questa funzione coincide con $\varphi$. Dunque $\varphi$ è di classe $C^1$ su $\mathbb{R}$ e $\varphi'(2) = -F_x/F_y = 1/(5 + 1) = \tfrac16$.
2. Per $F(x, y) = e^y + xy - 1$, si ha $F_x = y = 0$ e $F_y = e^y + x = 1$ in $(0, 0)$. La pendenza è $-0/1 = 0$.
:::

::: answer chk:inv-implicit
1. Per $F = xyz + \sin(x + y + z)$, si ha $F_z = xy + \cos(x + y + z) = 1 \ne 0$ nell'origine, quindi $z$ è una funzione di classe $C^1$ di $(x, y)$ in un suo intorno. Inoltre nell'origine vale $F_x = yz + \cos(x + y + z) = 1$ e $F_y = 1$. Perciò $\partial z / \partial x = -1$ e $\partial z / \partial y = -1$.
2. Due incognite sono libere e tre sono funzioni di esse: $n - m = 5 - 3 = 2$.
:::

::: answer chk:inv-level-sets
1. $\nabla F = (3x^2 - 3, \ -2y)$ è nulla in $(\pm 1, 0)$, dove $F(1, 0) = -2$ e $F(-1, 0) = 2$. I valori critici sono $\pm 2$. Per $c \ne \pm 2$ il valore è regolare e l'insieme di livello è una curva liscia in ogni suo punto.
2. $D\mathbf{F} = \begin{bmatrix} 2x & 2y & -2z \\ 0 & 0 & 1 \end{bmatrix}$ ha rango $2$ a meno che $x = y = 0$. Un punto con $x = y = 0$ e $\mathbf{F} = (0, \sqrt2)$ avrebbe $z = \sqrt2$ e $-z^2 = 0$, il che è impossibile. Quindi $(0, \sqrt2)$ è un valore regolare. In $(1, 1, \sqrt2)$ il nucleo è dato da $2v_1 + 2v_2 - 2\sqrt2 v_3 = 0$ e $v_3 = 0$. Lo spazio tangente è la retta generata da $(1, -1, 0)$. L'insieme di livello è la circonferenza $x^2 + y^2 = 2$ nel piano $z = \sqrt2$.
:::

::: answer chk:inv-newton
1. $\mathbf{F}(1, 0) = (-3, -1)$ e $D\mathbf{F}(1, 0) = \begin{bmatrix} 2 & 0 \\ 0 & 1 \end{bmatrix}$. Il passo risolve $2s_1 = 3$, $s_2 = 1$, quindi $\mathbf{x}_1 = (2.5, 1)$.
2. Un passo. L'approssimazione affine di $A\mathbf{x} - \mathbf{b}$ è l'applicazione stessa, quindi il primo passo cade sulla soluzione $A^{-1}\mathbf{b}$.
:::

## Esercizi

::: solution exr:inv-exp-map
1. $D\mathbf{f}(x, y) = \begin{bmatrix} e^x \cos y & -e^x \sin y \\ e^x \sin y & e^x \cos y \end{bmatrix}$, e $\det D\mathbf{f} = e^{2x}(\cos^2 y + \sin^2 y) = e^{2x} > 0$. Per il @thm:inverse-function, $\mathbf{f}$ è un diffeomorfismo locale in ogni punto.
2. $\mathbf{f}(x, y + 2\pi) = \mathbf{f}(x, y)$.
3. $D\mathbf{f}(0, \pi/2) = \begin{bmatrix} 0 & -1 \\ 1 & 0 \end{bmatrix}$, quindi $D\mathbf{g}(0, 1) = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$. Come verifica, intorno a $(0, 1)$ l'inversa è $\mathbf{g}(u, v) = (\ln \sqrt{u^2 + v^2}, \theta)$ con l'angolo polare $\theta$ vicino a $\pi/2$, e le sue derivate parziali in $(0, 1)$ coincidono.
:::

::: solution exr:inv-implicit-apply
1. $F_x = 3x^2 - 3y = \tfrac{27}{4} - \tfrac92 = \tfrac94$ e $F_y = 3y^2 - 3x = \tfrac94$. Poiché $F_y \ne 0$, il teorema si applica e $\varphi'(\tfrac32) = -1$.
2. $F_x = F_y = 0$ nell'origine, quindi il teorema non dice nulla. Infatti la curva, la foglia di Cartesio, incrocia se stessa nell'origine. Vicino all'origine ha un ramo vicino a $y = x^2/3$ e uno vicino a $x = y^2/3$. Quindi sopra un piccolo $x > 0$ ha tre punti vicini all'origine e non è grafico di una funzione di $x$.
3. $F = xe^y + y$ ha $F_y = xe^y + 1 = 1$ e $F_x = e^y = 1$ in $(0, 0)$. Quindi $\varphi'(0) = -1$.
:::

::: solution exr:inv-regular-values
1. $\nabla F = (2x, -2y)$ è nulla solo nell'origine, l'unico punto critico. L'unico valore critico è $F(0, 0) = 0$ e ogni $c \ne 0$ è un valore regolare.
2. $F = 1$ è un'iperbole con due rami, aperti a sinistra e a destra. $F = -1$ è un'iperbole aperta in alto e in basso. $F = 0$ è la coppia di rette $y = \pm x$. I livelli $\pm 1$ sono curve lisce in ogni punto. Il livello $0$ non è liscio nell'origine, dove le due rette si intersecano.
3. $\nabla F(\sqrt2, 1) = (2\sqrt2, -2)$, quindi lo spazio tangente è $\{\mathbf{v} : 2\sqrt2 v_1 - 2v_2 = 0\}$, la retta generata da $(1, \sqrt2)$. La retta tangente è $(\sqrt2, 1) + t(1, \sqrt2)$.
:::

::: solution exr:inv-contraction-practice
1. $D\mathbf{g}(x, y) = \tfrac14 \begin{bmatrix} 0 & -\sin y \\ \cos x & 0 \end{bmatrix}$. Per $\mathbf{h} = (h_1, h_2)$, $\lVert D\mathbf{g}\,\mathbf{h} \rVert^2 = \tfrac{1}{16}(h_2^2 \sin^2 y + h_1^2 \cos^2 x) \le \tfrac{1}{16} \lVert \mathbf{h} \rVert^2$. Quindi $\lVert D\mathbf{g} \rVert \le \tfrac14$ e per la disuguaglianza del valor medio sull'insieme convesso $\mathbb{R}^2$, $\mathbf{g}$ è una contrazione con $L = \tfrac14$.
2. $\mathbf{x}_1 = \mathbf{g}(0, 0) = (\tfrac12, \tfrac12)$ e $\mathbf{x}_2 = \big(\tfrac14(1 + \cos 0.5), \ \tfrac14 \sin 0.5 + \tfrac12\big) \approx (0.46940, 0.61986)$. Il punto fisso è circa $(0.45493, 0.60985)$.
3. $\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = \sqrt2/2$, quindi la stima è $4^{-k} (\sqrt2/2)/(3/4) \approx 0.9428 \cdot 4^{-k}$. Essa è inferiore a $10^{-6}$ quando $4^k > 942809$, cioè per $k \ge 10$.
:::

::: solution exr:inv-newton-one-step
1. $\mathbf{F}(2, 0) = (0, -1)$ e $D\mathbf{F}(2, 0) = \begin{bmatrix} 4 & 0 \\ 0 & 2 \end{bmatrix}$, quindi $\mathbf{s} = (0, 0.5)$ e $\mathbf{x}_1 = (2, 0.5)$, lo stesso punto ottenuto da $(2, 1)$ nell'@ex:inv-newton-circle.
2. $D\mathbf{F}(1, 1) = \begin{bmatrix} 2 & 2 \\ 1 & 1 \end{bmatrix}$ è singolare, quindi il sistema lineare dell'@alg:newton-rn non ha soluzione unica. Sulla retta $y = x$ i gradienti $(2x, 2y)$ e $(y, x)$ delle due componenti sono paralleli. Perciò in ogni punto di questa retta la circonferenza $x^2 + y^2 = r^2$ e l'iperbole $xy = c$ passanti per il punto sono tangenti tra loro, e le rette zero delle due approssimazioni affini sono parallele. O non si incontrano in nessun punto, o si incontrano in tutti. La circonferenza di raggio $2$ e l'iperbole $xy = 1$ incontrano la retta $y = x$ nei punti distinti $(\sqrt2, \sqrt2)$ e $(1, 1)$, e i loro quattro punti comuni stanno fuori dalla retta, a coppie simmetriche rispetto ad essa.
:::

::: solution exr:inv-second-derivative
1. Per l'@eq:inv-implicit-derivative, $\varphi'(x) = -F_x(x, \varphi(x))/F_y(x, \varphi(x))$. Poiché $F$ è di classe $C^2$ e $\varphi$ di classe $C^1$, il secondo membro è di classe $C^1$ per la regola della catena, quindi $\varphi$ è di classe $C^2$. Le derivate di $x \mapsto F_x(x, \varphi(x))$ e $x \mapsto F_y(x, \varphi(x))$ sono $F_{xx} + F_{xy}\varphi'$ e $F_{xy} + F_{yy}\varphi'$. La regola del quoziente dà
$$ \varphi'' = -\frac{(F_{xx} + F_{xy}\varphi') F_y - F_x (F_{xy} + F_{yy}\varphi')}{F_y^2} . $$
Poniamo $\varphi' = -F_x/F_y$: il numeratore diventa $(F_{xx}F_y^2 - 2F_{xy}F_xF_y + F_{yy}F_x^2)/F_y$ e la formula segue.
2. In $(0.6, 0.8)$: $F_x = 1.2$, $F_y = 1.6$, $F_{xx} = F_{yy} = 2$, $F_{xy} = 0$. La formula dà $-(2 \cdot 2.56 + 2 \cdot 1.44)/4.096 = -8/4.096 = -1.953125$. Da $\varphi(x) = \sqrt{1 - x^2}$, $\varphi''(x) = -(1 - x^2)^{-3/2}$, e $\varphi''(0.6) = -1/0.512 = -1.953125$.
:::

::: solution exr:inv-not-c1
1. Per $x \ne 0$, $f$ è derivabile per la regola del prodotto e la regola della catena. In $0$, $\big(f(h) - f(0)\big)/h = 1 + 2h\sin(1/h)$ e $|2h \sin(1/h)| \le 2|h| \to 0$. Quindi $f'(0) = 1$.
2. Per $x \ne 0$, $f'(x) = 1 + 4x\sin(1/x) - 2\cos(1/x)$. In $x = 1/(2\pi k)$, $\sin(1/x) = 0$ e $\cos(1/x) = 1$, quindi $f'(x) = -1$. In $x = 1/((2k + 1)\pi)$, $\cos(1/x) = -1$, quindi $f'(x) = 3$.
3. Supponiamo che $f$ sia iniettiva su $(-\delta, \delta)$. È continua, quindi è strettamente monotona lì (@prop:int-injective-monotone). Se è crescente, allora $f' \ge 0$ in ogni punto dell'intervallo, ma $f'(1/(2\pi k)) = -1$ per ogni $k$ con $1/(2\pi k) < \delta$. Se è decrescente, allora $f'(0) \le 0$, ma $f'(0) = 1$. Quindi $f$ non è iniettiva. L'ipotesi che non è soddisfatta è la classe $C^1$: $f'$ assume il valore $-1$ in punti arbitrariamente vicini a $0$, quindi non è continua in $0$.
:::

::: solution exr:inv-polar-inverse
1. $D\mathbf{P}(r, \theta) = \begin{bmatrix} \cos\theta & -r\sin\theta \\ \sin\theta & r\cos\theta \end{bmatrix}$ con determinante $r$. La matrice jacobiana dell'inversa locale $(x, y) \mapsto (r, \theta)$ è la sua inversa:
$$ \begin{bmatrix} \partial r/\partial x & \partial r/\partial y \\ \partial \theta/\partial x & \partial \theta/\partial y \end{bmatrix} = \begin{bmatrix} \cos\theta & \sin\theta \\ -\sin\theta/r & \cos\theta/r \end{bmatrix} = \begin{bmatrix} x/r & y/r \\ -y/r^2 & x/r^2 \end{bmatrix} . $$
2. $\partial \sqrt{x^2 + y^2}/\partial x = x/\sqrt{x^2 + y^2} = x/r$.
3. $\partial x/\partial \theta = -r\sin\theta = -y$, quindi $1/(\partial x/\partial \theta) = -1/y$, mentre $\partial \theta/\partial x = -y/r^2$. I due coincidono solo quando $y^2 = r^2$, cioè $x = 0$. Le due derivate parziali tengono fissa ciascuna una variabile diversa: $\partial \theta/\partial x$ tiene fissa $y$, e $\partial x/\partial \theta$ tiene fisso $r$. La regola dell'inversa vale per l'intera matrice jacobiana, non per le singogli elementi.
:::

::: solution exr:inv-space-curve
1. $D\mathbf{F}(1, 1, 1) = \begin{bmatrix} 2 & 2 & 2 \\ 2 & -2 & 1 \end{bmatrix}$. Le righe non sono proporzionali, quindi il rango è $2$.
2. Il nucleo è generato dal prodotto vettoriale delle righe, $(2, 2, 2) \times (2, -2, 1) = (6, 2, -8)$, oppure da $(3, 1, -4)$. La retta tangente è $(1, 1, 1) + t(3, 1, -4)$.
3. I minori $2 \times 2$ delle colonne $(y, z)$, $(x, z)$, $(x, y)$ sono $6$, $-2$ e $-8$, tutti non nulli. Quindi ciascuna delle variabili $x$, $y$, $z$ può fare da parametro. Lungo la direzione tangente $(3, 1, -4)$, $dy/dx = \tfrac13$ e $dz/dx = -\tfrac43$. La formula $-B^{-1}A$ con $A = \begin{bmatrix} 2 \\ 2 \end{bmatrix}$ e $B = \begin{bmatrix} 2 & 2 \\ -2 & 1 \end{bmatrix}$ dà lo stesso risultato.
:::

::: solution exr:inv-one-variable
La derivata $f'$ è continua e non si annulla mai, quindi per il teorema dei valori intermedi ha segno costante. Supponiamo $f' > 0$. Per il teorema di Lagrange $f$ è strettamente crescente, quindi è iniettiva. La sua immagine $J$ è un intervallo (@cor:int-image-interval). Non ha massimo, poiché $f(x + 1) > f(x)$, né minimo, quindi $J$ è aperto. L'inversa $g \colon J \to \mathbb{R}$ è continua (@thm:continuous-inverse) e derivabile con $g'(y) = 1/f'(g(y))$ (@thm:inverse-derivative), che è continua. Dunque $f$ è un diffeomorfismo di $\mathbb{R}$ su $J$.

Nel piano il ragionamento non ha nulla su cui appoggiarsi. Il segno di $f'$ indica in quale direzione $f$ si muove lungo la retta, e il teorema di Lagrange trasforma ciò in un enunciato globale. Il segno di $\det D\mathbf{f}$ dice solo che $\mathbf{f}$ conserva l'orientazione vicino a ogni punto. L'applicazione esponenziale ha $\det D\mathbf{f} > 0$ ovunque, e avvolge ogni retta verticale attorno all'origine infinite volte.
:::

::: solution exr:inv-cusp
1. $D\mathbf{f}(x, y) = \begin{bmatrix} 1 & 0 \\ y & 3y^2 + x \end{bmatrix}$, quindi $\det D\mathbf{f} = 3y^2 + x$. Esso è nullo sulla parabola $x = -3y^2$, che si apre verso sinistra.
2. $\mathbf{f}(-t^2, y) = (-t^2, \ y(y - t)(y + t))$, quindi i tre punti $(-t^2, 0)$ e $(-t^2, \pm t)$ hanno immagine $(-t^2, 0)$. Essi tendono all'origine quando $t \to 0$, quindi ogni intorno dell'origine contiene tre punti con un'unica immagine.
3. Se $\mathbf{f}(x, y) = \mathbf{f}(x', y')$, allora $x = x'$ e $y^3 + xy = y'^3 + xy'$. Per $x > 0$ la funzione $y \mapsto y^3 + xy$ ha derivata $3y^2 + x > 0$, quindi è strettamente crescente, e $y = y'$.
:::

::: solution exr:inv-perturbation
1. Per ogni $\mathbf{h}$, $\mathbf{h} = A^{-1}N\mathbf{h} - A^{-1}(N - A)\mathbf{h}$, quindi $\lVert \mathbf{h} \rVert \le \lVert A^{-1} \rVert \, \lVert N\mathbf{h} \rVert + \theta \lVert \mathbf{h} \rVert$ e
$$ \lVert \mathbf{h} \rVert \le \frac{\lVert A^{-1} \rVert}{1 - \theta} \, \lVert N\mathbf{h} \rVert . $$
Se $N\mathbf{h} = \mathbf{0}$, allora $\mathbf{h} = \mathbf{0}$, quindi $N$ è invertibile (@thm:invertible-matrix). Con $\mathbf{h} = N^{-1}\mathbf{k}$ la disuguaglianza dà la limitazione per $\lVert N^{-1} \rVert$.
2. $N^{-1} - A^{-1} = N^{-1}(A - N)A^{-1}$, come si vede moltiplicando. Per la @prop:rn-operator-norm-rules e il punto 1, $\lVert N^{-1} - A^{-1} \rVert \le \lVert N^{-1} \rVert \, \lVert A - N \rVert \, \lVert A^{-1} \rVert \le \lVert A^{-1} \rVert^2 \lVert N - A \rVert/(1 - \theta)$. Se $N \to A$, il secondo membro tende a $0$, con $\theta = \tfrac12$ per $N$ vicino ad $A$. Quindi $N^{-1} \to A^{-1}$.
:::

::: solution exr:inv-newton-compute
1. Da $(2, 2, 0)$ le iterate convergono a $(1, 2, 1)$. Da $(2, 1, 1)$ convergono a circa $(1.94823, 0.80282, 1.24895)$, un'altra soluzione: la somma delle coordinate è $4$, la somma dei loro quadrati è $6$, e $1.24895^3 \approx 1.94823$.
2. Gli errori sono:

| $k$ | da $(2, 2, 0)$ | da $(2, 1, 1)$ |
| --- | --- | --- |
| 0 | $1.414$ | $3.218 \cdot 10^{-1}$ |
| 1 | $1.871$ | $1.683 \cdot 10^{-1}$ |
| 2 | $7.071 \cdot 10^{-1}$ | $1.706 \cdot 10^{-2}$ |
| 3 | $1.700 \cdot 10^{-1}$ | $1.969 \cdot 10^{-4}$ |
| 4 | $1.539 \cdot 10^{-2}$ | $2.577 \cdot 10^{-8}$ |
| 5 | $1.496 \cdot 10^{-4}$ | |
| 6 | $1.446 \cdot 10^{-8}$ | |

Da $(2, 2, 0)$ il primo passo aumenta l'errore: il punto iniziale è troppo lontano per il @thm:newton-rn. Da lì in poi l'esponente dell'errore raddoppia a ogni passo, e il grafico di $\log_{10} e_k$ si piega verso il basso come quello della @fig:inv-newton-rn-steps.
3. In $(1.5, 1.5, 1.5)$ la matrice jacobiana ha righe $(3, 3, 3)$, $(1, 1, 1)$ e $(1, 0, -6.75)$. Le prime due righe sono proporzionali, quindi la matrice è singolare e la funzione Go restituisce l'errore di un pivot nullo.
:::

::: solution exr:inv-from-implicit
Sia $\mathbf{b} = \mathbf{f}(\mathbf{a})$. L'applicazione $\mathbf{F}(\mathbf{y}, \mathbf{x}) = \mathbf{f}(\mathbf{x}) - \mathbf{y}$ è di classe $C^1$ sull'insieme aperto $\mathbb{R}^n \times U$ di $\mathbb{R}^{2n}$, con $\mathbf{F}(\mathbf{b}, \mathbf{a}) = \mathbf{0}$, e la sua matrice jacobiana è $\begin{bmatrix} -I & D\mathbf{f}(\mathbf{x}) \end{bmatrix}$. Il blocco in $\mathbf{x}$ in $(\mathbf{b}, \mathbf{a})$ è $D\mathbf{f}(\mathbf{a})$, che è invertibile. Per il @thm:implicit-function esistono un insieme aperto $V'$ di $\mathbb{R}^n$ con $\mathbf{b} \in V'$, un insieme aperto $W'$ con $(\mathbf{b}, \mathbf{a}) \in W'$, e un'applicazione $\boldsymbol{\varphi} \colon V' \to \mathbb{R}^n$ di classe $C^1$ tale che
$$ \{ (\mathbf{y}, \mathbf{x}) \in W' : \mathbf{f}(\mathbf{x}) = \mathbf{y} \} = \{ (\mathbf{y}, \boldsymbol{\varphi}(\mathbf{y})) : \mathbf{y} \in V' \} . $$
Sia $V = \{\mathbf{x} \in U : (\mathbf{f}(\mathbf{x}), \mathbf{x}) \in W'\}$ e $W = V'$. L'insieme $V$ è aperto, come controimmagine di $W'$ tramite l'applicazione continua $\mathbf{x} \mapsto (\mathbf{f}(\mathbf{x}), \mathbf{x})$ su $U$, e contiene $\mathbf{a}$.

Per $\mathbf{x}$ in $V$, il punto $(\mathbf{f}(\mathbf{x}), \mathbf{x})$ appartiene al primo insieme, quindi $\mathbf{f}(\mathbf{x}) \in V'$ e $\mathbf{x} = \boldsymbol{\varphi}(\mathbf{f}(\mathbf{x}))$. Dunque $\mathbf{f}$ è iniettiva su $V$, e $\mathbf{f}(V) \subseteq W$. Per $\mathbf{y}$ in $W$, il punto $(\mathbf{y}, \boldsymbol{\varphi}(\mathbf{y}))$ appartiene a $W'$ e $\mathbf{f}(\boldsymbol{\varphi}(\mathbf{y})) = \mathbf{y}$. Quindi $\boldsymbol{\varphi}(\mathbf{y})$ appartiene a $V$, e $\mathbf{y} = \mathbf{f}(\boldsymbol{\varphi}(\mathbf{y}))$ appartiene a $\mathbf{f}(V)$. Così $\mathbf{f}$ manda $V$ in modo biunivoco su $W$, con inversa $\boldsymbol{\varphi}$ di classe $C^1$. La formula dell'@eq:inv-implicit-jacobian dà $D\boldsymbol{\varphi}(\mathbf{y}) = -D\mathbf{f}(\mathbf{x})^{-1}(-I) = D\mathbf{f}(\mathbf{x})^{-1}$ con $\mathbf{x} = \boldsymbol{\varphi}(\mathbf{y})$, come nell'@eq:inv-ift-derivative. I due teoremi sono quindi equivalenti: ciascuno segue dall'altro.
:::

::: solution exr:inv-system-near
1. Nell'ordine $(x, y, z, u)$ la matrice jacobiana nell'origine è $\begin{bmatrix} 1 & 1 & 1 & 0 \\ 1 & -1 & 1 & 1 \end{bmatrix}$. Il blocco di $(x, y)$ è $B = \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$ con $\det B = -2$, e il blocco di $(z, u)$ è $A = \begin{bmatrix} 1 & 0 \\ 1 & 1 \end{bmatrix}$. Con $B^{-1} = \tfrac12 \begin{bmatrix} 1 & 1 \\ 1 & -1 \end{bmatrix}$,
$$ -B^{-1}A = -\frac12 \begin{bmatrix} 2 & 1 \\ 0 & -1 \end{bmatrix} = \begin{bmatrix} -1 & -\tfrac12 \\ 0 & \tfrac12 \end{bmatrix} . $$
Quindi $\partial x/\partial z = -1$, $\partial x/\partial u = -\tfrac12$, $\partial y/\partial z = 0$ e $\partial y/\partial u = \tfrac12$.
2. La stima è $x \approx -0.1 - 0.1 = -0.2$ e $y \approx 0.1$. Il sistema è lineare in $x$ e $y$: la somma e la differenza delle equazioni danno $x = -\tfrac12(2z + u + u^2 + z^3) = -0.2205$ e $y = \tfrac12(u - u^2 + z^3) = 0.0805$.
3. Le colonne sono $(1, 1)$ per $x$, $(1, -1)$ per $y$, $(1, 1)$ per $z$ e $(0, 1)$ per $u$. Ogni coppia di colonne forma una matrice invertibile tranne la coppia di $x$ e $z$, che sono uguali. Quindi il teorema si applica a tutte le coppie tranne $(x, z)$. Supponiamo che $x = \psi_1(y, u)$ e $z = \psi_2(y, u)$ siano di classe $C^1$ nell'intorno dell'origine, con $\psi_1(0, 0) = \psi_2(0, 0) = 0$, e risolvano il sistema. Deriviamo entrambe le equazioni rispetto a $y$ nell'origine, dove $z = 0$:
$$ \partial_y \psi_1 + 1 + \partial_y \psi_2 = 0, \qquad \partial_y \psi_1 - 1 + \partial_y \psi_2 = 0 . $$
Sottraendo si ottiene $2 = 0$, una contraddizione. Quindi non esistono tali funzioni.
:::

::: solution exr:inv-global-lipschitz
1. Fissiamo $\mathbf{y}$. L'equazione $\mathbf{f}(\mathbf{x}) = \mathbf{y}$ significa $\mathbf{x} = \mathbf{y} - \mathbf{g}(\mathbf{x})$. L'applicazione $\mathbf{x} \mapsto \mathbf{y} - \mathbf{g}(\mathbf{x})$ è una contrazione dell'insieme chiuso $\mathbb{R}^n$ con costante $L$, quindi per il @thm:contraction-rn essa ha esattamente un punto fisso. Dunque $\mathbf{f}$ è una biiezione. Per ogni $\mathbf{x}, \mathbf{x}'$,
$$ \lVert \mathbf{x} - \mathbf{x}' \rVert \le \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert + \lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{x}') \rVert \le \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert + L \lVert \mathbf{x} - \mathbf{x}' \rVert , $$
si ha quindi $\lVert \mathbf{x} - \mathbf{x}' \rVert \le \lVert \mathbf{f}(\mathbf{x}) - \mathbf{f}(\mathbf{x}') \rVert/(1 - L)$. Ponendo $\mathbf{x} = \mathbf{f}^{-1}(\mathbf{y})$ e $\mathbf{x}' = \mathbf{f}^{-1}(\mathbf{y}')$ si ottiene la tesi.
2. Per ogni $\mathbf{h}$, $D\mathbf{g}(\mathbf{x})\mathbf{h}$ è il limite di $\big(\mathbf{g}(\mathbf{x} + t\mathbf{h}) - \mathbf{g}(\mathbf{x})\big)/t$ per $t \to 0^+$, e tali quozienti hanno norma al più $L\lVert \mathbf{h} \rVert$. Dunque $\lVert D\mathbf{g}(\mathbf{x}) \rVert \le L$. Se $D\mathbf{f}(\mathbf{x})\mathbf{h} = \mathbf{h} + D\mathbf{g}(\mathbf{x})\mathbf{h} = \mathbf{0}$, allora $\lVert \mathbf{h} \rVert \le L\lVert \mathbf{h} \rVert$, quindi $\mathbf{h} = \mathbf{0}$ e $D\mathbf{f}(\mathbf{x})$ è invertibile. Per il @thm:inverse-function, ogni punto $\mathbf{x}$ ammette un intorno aperto $V$ che $\mathbf{f}$ manda su un aperto $W$ con un'inversa di classe $C^1$. Poiché $\mathbf{f}$ è iniettiva su $\mathbb{R}^n$, questa inversa locale è la restrizione di $\mathbf{f}^{-1}$ a $W$. Dunque $\mathbf{f}^{-1}$ ha derivate parziali continue in un intorno di ogni punto, e $\mathbf{f}$ è un diffeomorfismo di $\mathbb{R}^n$ su $\mathbb{R}^n$.
:::

::: solution exr:inv-open-map
Sia $O \subseteq U$ aperto e $\mathbf{a} \in O$, con $\mathbf{c} = \mathbf{F}(\mathbf{a})$. Troviamo una palla attorno a $\mathbf{c}$ contenuta in $\mathbf{F}(O)$. Se $m = n$, la matrice $D\mathbf{F}(\mathbf{a})$ è invertibile e il @thm:inverse-function applicato a $\mathbf{F}$ su $O$ fornisce un insieme aperto $W \subseteq \mathbf{F}(O)$ che contiene $\mathbf{c}$.

Sia $m < n$. Rinumeriamo le coordinate in modo che le ultime $m$ colonne di $D\mathbf{F}(\mathbf{a})$ formino una matrice invertibile, e scriviamo $\mathbf{a} = (\mathbf{b}, \mathbf{a}_2)$. Come nella dimostrazione del @thm:implicit-function, l'applicazione $\mathbf{G}(\mathbf{u}, \mathbf{w}) = (\mathbf{u}, \mathbf{F}(\mathbf{u}, \mathbf{w}))$ su $O$ ha una matrice jacobiana invertibile in $\mathbf{a}$. Essa quindi manda un insieme aperto $W_0 \subseteq O$ con $\mathbf{a} \in W_0$ su un insieme aperto $W'$ che contiene $(\mathbf{b}, \mathbf{c})$. Scegliamo $\varepsilon > 0$ tale che $B((\mathbf{b}, \mathbf{c}), \varepsilon) \subseteq W'$. Per $\mathbf{z}$ in $\mathbb{R}^m$ con $\lVert \mathbf{z} - \mathbf{c} \rVert < \varepsilon$, il punto $(\mathbf{b}, \mathbf{z})$ appartiene a questa palla, quindi $(\mathbf{b}, \mathbf{z}) = \mathbf{G}(\mathbf{x})$ per un qualche $\mathbf{x}$ in $W_0$, e allora $\mathbf{z} = \mathbf{F}(\mathbf{x})$. Dunque la palla $B(\mathbf{c}, \varepsilon)$ è contenuta in $\mathbf{F}(O)$. Poiché $\mathbf{a}$ era un punto qualsiasi di $O$, l'insieme $\mathbf{F}(O)$ è aperto.
:::

::: solution exr:inv-kantorovich
1. Sia $\mathbf{d} = \mathbf{y} - \mathbf{x}$ e $\mathbf{R} = \mathbf{F}(\mathbf{y}) - \mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x})\mathbf{d}$. Se $\mathbf{R} = \mathbf{0}$ non c'è nulla da dimostrare. Altrimenti sia $\mathbf{w} = \mathbf{R}/\lVert \mathbf{R} \rVert$. Il segmento da $\mathbf{x}$ a $\mathbf{y}$ sta nell'insieme convesso $\bar B$. Per la regola della catena, $\psi'(t) = \mathbf{w} \cdot \big(D\mathbf{F}(\mathbf{x} + t\mathbf{d}) - D\mathbf{F}(\mathbf{x})\big)\mathbf{d}$, che è continua, e per la disuguaglianza di Cauchy-Schwarz $|\psi'(t)| \le \gamma t \lVert \mathbf{d} \rVert^2$. Quindi
$$ \lVert \mathbf{R} \rVert = \psi(1) - \psi(0) = \int_0^1 \psi'(t) \, dt \le \int_0^1 \gamma t \lVert \mathbf{d} \rVert^2 \, dt = \frac{\gamma}{2} \lVert \mathbf{d} \rVert^2 . $$
2. $\lVert D\mathbf{F}(\mathbf{x}_0)^{-1} \rVert \, \lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x}_0) \rVert \le \beta\gamma t = Kt < 1$. L'@exr:inv-perturbation con $A = D\mathbf{F}(\mathbf{x}_0)$ e $\theta = Kt$ dà la tesi.
3. Le radici di $p$ sono $(1 \pm \sqrt{1 - 2h})/K$, quindi $0 < t^* \le 1/K$, e $p'(t) = Kt - 1 < 0$ per $t < 1/K$. Sia $t_k < t^*$. Allora $p(t_k) > p(t^*) = 0$, poiché $p$ è decrescente su $[t_k, t^*]$, e $p'(t_k) < 0$, quindi $t_{k+1} = t_k - p(t_k)/p'(t_k) > t_k$. La retta tangente $\ell(t) = p(t_k) + p'(t_k)(t - t_k)$ soddisfa $p(t) - \ell(t) = \tfrac{K}{2}(t - t_k)^2$, quindi $\ell(t^*) < p(t^*) = 0$. Poiché $\ell$ è decrescente con $\ell(t_{k+1}) = 0$, si ottiene $t_{k+1} < t^*$. Quindi $(t_k)$ è crescente e limitata superiormente da $t^*$, e ha un limite $s \le t^*$. Da $p(t_k) = (t_{k+1} - t_k)(1 - Kt_k)$ e $t_{k+1} - t_k \to 0$ si ricava $p(s) = 0$, quindi $s = t^*$, la radice minore. Si noti inoltre l'identità $p(t_{k+1}) = p(t_{k+1}) - p(t_k) - p'(t_k)(t_{k+1} - t_k) = \tfrac{K}{2}(t_{k+1} - t_k)^2$.
4. Si ha $t_1 = \eta$ e $\lVert \mathbf{x}_1 - \mathbf{x}_0 \rVert = \lVert D\mathbf{F}(\mathbf{x}_0)^{-1}\mathbf{F}(\mathbf{x}_0) \rVert \le \eta$, quindi le affermazioni valgono per $k = 0$ e $\mathbf{x}_1$ appartiene a $\bar B$. Supponiamo che valgano fino a $\mathbf{x}_k$ con $k \ge 1$. Poiché $\lVert \mathbf{x}_k - \mathbf{x}_0 \rVert \le t_k < t^* \le 1/K$, il punto 2 garantisce che $D\mathbf{F}(\mathbf{x}_k)$ è invertibile con $\lVert D\mathbf{F}(\mathbf{x}_k)^{-1} \rVert \le \beta/(1 - Kt_k)$, quindi $\mathbf{x}_{k+1}$ è definito. Il passo di Newton da $\mathbf{x}_{k-1}$ dà $\mathbf{F}(\mathbf{x}_{k-1}) + D\mathbf{F}(\mathbf{x}_{k-1})(\mathbf{x}_k - \mathbf{x}_{k-1}) = \mathbf{0}$, quindi per il punto 1
$$ \lVert \mathbf{F}(\mathbf{x}_k) \rVert = \lVert \mathbf{F}(\mathbf{x}_k) - \mathbf{F}(\mathbf{x}_{k-1}) - D\mathbf{F}(\mathbf{x}_{k-1})(\mathbf{x}_k - \mathbf{x}_{k-1}) \rVert \le \frac{\gamma}{2}(t_k - t_{k-1})^2 . $$
Quindi, con l'identità del punto 3,
$$ \lVert \mathbf{x}_{k+1} - \mathbf{x}_k \rVert \le \frac{\beta}{1 - Kt_k} \cdot \frac{\gamma}{2} (t_k - t_{k-1})^2 = \frac{p(t_k)}{1 - Kt_k} = t_{k+1} - t_k , $$
e $\lVert \mathbf{x}_{k+1} - \mathbf{x}_0 \rVert \le \lVert \mathbf{x}_{k+1} - \mathbf{x}_k \rVert + \lVert \mathbf{x}_k - \mathbf{x}_0 \rVert \le t_{k+1}$.
5. Per $j > k$, $\lVert \mathbf{x}_j - \mathbf{x}_k \rVert \le t_j - t_k \le t^* - t_k \to 0$, quindi $(\mathbf{x}_k)$ è una successione di Cauchy. Essa converge a un punto $\mathbf{p}$ (@prop:top-cauchy-complete), che appartiene alla palla chiusa $\bar B$, con $\lVert \mathbf{p} - \mathbf{x}_k \rVert \le t^* - t_k$. Per il punto 4, $\lVert \mathbf{F}(\mathbf{x}_k) \rVert \le \tfrac{\gamma}{2}(t_k - t_{k-1})^2 \to 0$, e $\mathbf{F}$ è continua, quindi $\mathbf{F}(\mathbf{p}) = \mathbf{0}$.
:::
