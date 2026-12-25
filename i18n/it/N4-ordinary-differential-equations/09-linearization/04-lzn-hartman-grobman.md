---
title: Il teorema di Hartman-Grobman
source: content/N4-ordinary-differential-equations/09-linearization/04-lzn-hartman-grobman.md
source_hash: "8c6790c4"
translator: agent
reviewed_by: ""
---

Il @thm:lzn-attracting riguarda gli equilibri i cui autovalori hanno tutti parte reale negativa. Il teorema di Hartman-Grobman riguarda ogni equilibrio privo di autovalori sull'asse immaginario. Vicino a un equilibrio di questo tipo il flusso non lineare è una deformazione continua del flusso lineare. La deformazione manda le orbite nelle orbite e conserva il verso del tempo, ma può non essere liscia.

## Equilibri iperbolici

::: definition def:lzn-hyperbolic (Equilibrio iperbolico)
Un equilibrio $\mathbf{p}$ dell'@eq:lzn-system è un **equilibrio iperbolico** se nessun autovalore di $D\mathbf{f}(\mathbf{p})$ ha parte reale $0$.
:::

::: lean def:lzn-hyperbolic
:::

Quindi nel piano i punti di sella, i nodi e i fuochi sono iperbolici, mentre i centri e gli equilibri con un autovalore nullo non lo sono. Sia $A = D\mathbf{f}(\mathbf{p})$ iperbolico. Lo *spazio stabile* $E^s$ è la somma degli spazi generalizzati degli autovalori (@def:jor-generalized-eigenspace) di parte reale negativa, e lo *spazio instabile* $E^u$ è la somma di quelli di parte reale positiva. Per una coppia di autovalori complessi si prendono le parti reale e immaginaria degli autovettori generalizzati, così entrambi sono sottospazi reali. Per il @thm:jor-decomposition sono invarianti per $A$, e
$$ \mathbb{R}^n = E^s \oplus E^u . $$
Su $E^s$ tutti gli autovalori di $A$ hanno parte reale negativa, quindi $e^{tA}\mathbf{y} \to \mathbf{0}$ per $t \to \infty$ se $\mathbf{y} \in E^s$. Su $E^u$ tutti hanno parte reale positiva, e $e^{tA}\mathbf{y} \to \mathbf{0}$ per $t \to -\infty$. Ogni altra soluzione di $\mathbf{y}' = A\mathbf{y}$ è non limitata in entrambe le direzioni del tempo. In un punto di sella del piano, $E^s$ ed $E^u$ sono le due rette degli autovettori.

## Coniugazione topologica

La nozione giusta di «somiglia a» confronta due flussi vicino a due equilibri, a meno di un cambio continuo di coordinate.

::: definition def:lzn-conjugate (Coniugazione topologica)
Sia $\varphi_t$ il flusso di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ e $\psi_t$ il flusso di $\mathbf{y}' = \mathbf{g}(\mathbf{y})$, con equilibri $\mathbf{p}$ e $\mathbf{q}$. Una **coniugazione topologica** vicino a $\mathbf{p}$ e $\mathbf{q}$ è un omeomorfismo $\mathbf{h} \colon U \to V$ tra un intorno aperto $U$ di $\mathbf{p}$ e un intorno aperto $V$ di $\mathbf{q}$, con $\mathbf{h}(\mathbf{p}) = \mathbf{q}$, tale che
$$ \mathbf{h}(\varphi_t(\mathbf{x})) = \psi_t(\mathbf{h}(\mathbf{x})) $$ {#eq:lzn-conjugacy}
per ogni $\mathbf{x} \in U$ e per ogni $t$ tale che $\varphi_s(\mathbf{x}) \in U$ per ogni $s$ compreso tra $0$ e $t$. I due equilibri sono allora **topologicamente coniugati**.
:::

::: lean def:lzn-conjugate
:::

La condizione dice che $\mathbf{h}$ manda ogni pezzo di un'orbita dentro $U$ in un pezzo di un'orbita dentro $V$, con gli stessi tempi. Quindi $\mathbf{h}$ manda gli equilibri negli equilibri e le orbite periodiche nelle orbite periodiche, e una soluzione in $U$ che tende a $\mathbf{p}$ in una che tende a $\mathbf{q}$. In dimensione uno la coniugazione si scrive esplicitamente.

::: proposition prop:lzn-one-dimension (Equilibri su una retta)
Sia $f$ di classe $C^1$ su un intervallo aperto, con $f(p) = 0$ e $a = f'(p) \ne 0$. Allora $p$ è topologicamente coniugato, come equilibrio di $x' = f(x)$, a $0$ come equilibrio di $y' = a y$.
:::

::: proof
Sia $a < 0$; il caso $a > 0$ si ottiene invertendo il tempo in entrambe le equazioni. Scegliamo $\delta > 0$ tale che $f < 0$ su $(p, p + \delta]$ e $f > 0$ su $[p - \delta, p)$, e $|f(s)| \le 2|a| \, |s - p|$ su $[p - \delta, p + \delta]$. Questo è possibile poiché $f(s) = a(s - p) + o(s - p)$. Per $x \in (p, p + \delta]$ sia
$$ T(x) = \int_{p + \delta}^{x} \frac{ds}{f(s)} . $$
La funzione integranda è negativa e $x < p + \delta$, quindi $T(x) \ge 0$. La funzione $T$ è continua e strettamente decrescente, $T(p + \delta) = 0$, e $T(x) \ge \frac{1}{2|a|} \ln \frac{\delta}{x - p} \to \infty$ per $x \to p$. Per il @thm:foe-phase-line una soluzione che parte da $(p, p + \delta]$ resta in questo intervallo e decresce. Lungo di essa $\frac{d}{dt} T(x(t)) = x'(t)/f(x(t)) = 1$, quindi
$$ T(\varphi_t(x)) = T(x) + t $$
purché la soluzione resti in $(p, p + \delta]$: $T$ è il tempo necessario per passare da $p + \delta$ a $x$. Sia $h(x) = \delta e^{a T(x)}$ su $(p, p + \delta]$. Manda questo intervallo in modo continuo e crescente su $(0, \delta]$, e
$$ h(\varphi_t(x)) = \delta e^{a T(x) + a t} = e^{a t} h(x) . $$
Su $[p - \delta, p)$ definiamo $h(x) = -\delta e^{a T_-(x)}$ con $T_-(x) = \int_{p - \delta}^x ds / f(s)$ nello stesso modo, e poniamo $h(p) = 0$. Allora $h$ è una biiezione crescente da $[p - \delta, p + \delta]$ su $[-\delta, \delta]$, continua in $p$ poiché $T(x) \to \infty$, dunque un omeomorfismo. Ristretta all'intervallo aperto $U = (p - \delta, p + \delta)$, soddisfa l'@eq:lzn-conjugacy con $\psi_t(y) = e^{at} y$.
:::

## Il teorema

::: theorem thm:lzn-hartman-grobman (Teorema di Hartman-Grobman)
Sia $\mathbf{f}$ di classe $C^1$ sull'insieme aperto $W \subseteq \mathbb{R}^n$, e sia $\mathbf{p}$ un equilibrio iperbolico di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ con $A = D\mathbf{f}(\mathbf{p})$. Allora $\mathbf{p}$ è topologicamente coniugato, come equilibrio di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$, a $\mathbf{0}$ come equilibrio della linearizzazione $\mathbf{y}' = A\mathbf{y}$.
:::

Non riportiamo la dimostrazione, che sta in [@teschl2012, sezione 9.3], seguendo [@hartman1960] e [@grobman1959]. Il suo schema è questo. Scriviamo $\mathbf{f}(\mathbf{p} + \mathbf{y}) = A\mathbf{y} + \mathbf{r}(\mathbf{y})$ e sostituiamo $\mathbf{r}$ all'esterno di una palla piccola con una funzione globalmente lipschitziana con costante piccola. Il nuovo sistema coincide con quello vecchio vicino a $\mathbf{p}$ e ha un flusso globale. La sua applicazione al tempo $1$ è $e^{A} + \mathbf{F}$ con $\mathbf{F}$ limitata e con costante di Lipschitz piccola, e $e^A$ non ha autovalori di modulo $1$. Si cerca $\mathbf{h} = I + \mathbf{u}$ con $\mathbf{u}$ continua e limitata e $\mathbf{h} \circ (e^A + \mathbf{F}) = e^A \circ \mathbf{h}$. Scomponendo $\mathbf{u}$ nelle sue parti in $E^s$ e $E^u$ questa diventa un'equazione di punto fisso, che il teorema del punto fisso di Banach (@thm:cmap-banach) risolve nello spazio delle funzioni continue limitate, come nella dimostrazione della @prop:lzn-planar-saddle. Un ultimo passo, una media nel tempo, fa in modo che $\mathbf{h}$ coniughi l'intero flusso e non solo le applicazioni al tempo $1$. L'@exr:lzn-hartman-paper segue l'articolo passo per passo.

## Che cosa conserva la coniugazione

Una coniugazione manda una soluzione che tende a $\mathbf{p}$ in una soluzione che tende a $\mathbf{0}$, e una soluzione che lascia un intorno in una che lo lascia. Quindi vicino a un equilibrio iperbolico la linearizzazione decide:

1. se tutte le soluzioni vicine tendono a $\mathbf{p}$ (tutte le parti reali negative), se tutte se ne allontanano (tutte positive), oppure se alcune tendono a $\mathbf{p}$ e altre se ne allontanano (entrambi i segni), e
2. le dimensioni degli insiemi di punti le cui soluzioni tendono a $\mathbf{p}$ per $t \to \infty$ o per $t \to -\infty$. Questi sono immagini di $E^s$ e $E^u$ tramite un omeomorfismo, quindi sono varietà topologiche di dimensioni $\dim E^s$ e $\dim E^u$.

La coniugazione dimentica tutto ciò che un omeomorfismo può piegare. Un nodo stabile e un fuoco stabile sono topologicamente coniugati: l'applicazione $\mathbf{y} \mapsto R(\theta(|\mathbf{y}|))\mathbf{y}$, che ruota ogni circonferenza di un angolo che dipende dal raggio, può svolgere le spirali, e l'@exr:lzn-sinks-conjugate lo realizza. Anche i tassi di avvicinamento si perdono. In dimensione uno, $x' = -x$ e $x' = -2x$ sono coniugati tramite $h(x) = x |x|$, perché $h(e^{-t} x) = e^{-2t} h(x)$. L'inversa di $h$ non è differenziabile in $0$, e nessuna coniugazione può essere differenziabile con inversa differenziabile, perché la sua derivata in $0$ dovrebbe portare il tasso $-1$ al tasso $-2$. Due sistemi lisci possono essere coniugati solo tramite omeomorfismi che non sono diffeomorfismi, quindi in generale il teorema non si può migliorare in una coniugazione liscia.

## Un esempio

Il sistema
$$ x' = -x , \qquad y' = y + x^2 $$ {#eq:lzn-quadratic-saddle}
ha l'unico equilibrio $\mathbf{0}$, con $A = \operatorname{diag}(-1, 1)$, un punto di sella. Si può risolvere: $x = x_0 e^{-t}$, e l'equazione lineare $y' = y + x_0^2 e^{-2t}$ dà
$$ y(t) = \Big( y_0 + \frac{x_0^2}{3} \Big) e^{t} - \frac{x_0^2}{3} e^{-2t} . $$
La soluzione tende a $\mathbf{0}$ per $t \to \infty$ esattamente quando $y_0 = -x_0^2/3$, quindi sulla parabola $y = -x^2/3$. Tende a $\mathbf{0}$ per $t \to -\infty$ esattamente quando $x_0 = 0$, sull'asse $y$. L'applicazione
$$ \mathbf{h}(x, y) = \Big( x , \; y + \frac{x^2}{3} \Big) $$
è un omeomorfismo del piano, anzi è liscia con inversa liscia, e con $u = x$, $v = y + x^2/3$,
$$ u' = -x = -u , \qquad v' = y + x^2 - \frac{2x^2}{3} = v . $$
Quindi $\mathbf{h}$ trasporta il flusso dell'@eq:lzn-quadratic-saddle nel flusso della linearizzazione, su tutto il piano. Raddrizza la parabola nell'asse $u$. La @fig:lzn-conjugacy mostra il ritratto lineare e la sua immagine mediante $\mathbf{h}^{-1}$.

::: figure fig:lzn-conjugacy {fig=n4-lzn-conjugacy width=0.8}
A sinistra: il punto di sella lineare $u' = -u$, $v' = v$ con una griglia e alcune orbite. A destra: le immagini della stessa griglia e delle stesse orbite tramite $\mathbf{h}^{-1}(u, v) = (u, v - u^2/3)$, che sono le orbite dell'@eq:lzn-quadratic-saddle. L'asse $u$ diventa la parabola $y = -x^2/3$ (in colore), l'insieme dei punti le cui soluzioni tendono al punto di sella.
:::

::: check chk:lzn-hartman-grobman
1. Quali equilibri del pendolo smorzato @eq:lzn-pendulum con $c = 0$ sono iperbolici?
2. L'origine di $x' = -x$ è coniugata all'origine di $x' = -x^3$? L'origine di $x' = -x$ è coniugata all'origine di $x' = x$?
3. Trova $E^s$ ed $E^u$ per $A = \begin{pmatrix} 1 & 2 \\ 2 & 1 \end{pmatrix}$.
:::
