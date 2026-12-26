---
title: Superfici parametrizzate
source: content/N2-multivariable-calculus/14-surfaces/01-surf-parametrized.md
source_hash: "09bf5565"
translator: agent
reviewed_by: ""
---

Una curva ha un parametro $t$, che percorre un intervallo. Una superficie ha due parametri $u$ e $v$, che percorrono una regione $D$ del piano. In questo capitolo una regione è come nel Capitolo 10: un insieme chiuso e limitato di Jordan misurabile (@def:jordan-measurable), così che le funzioni continue su di essa abbiano un integrale. Rettangoli, dischi e le regioni comprese tra due grafici sono di questo tipo.

::: definition def:parametrized-surface (Superficie parametrizzata)
Sia $D \subseteq \mathbb{R}^2$ un insieme chiuso, limitato e di Jordan misurabile. Una **superficie parametrizzata** con dominio dei parametri $D$ è un'applicazione $\mathbf{r} \colon U \to \mathbb{R}^3$ di classe $C^1$ su un aperto $U$ che contiene $D$, della quale usiamo i valori su $D$. Scriviamo
$$ \mathbf{r}(u, v) = \big( x(u, v), \ y(u, v), \ z(u, v) \big) , $$
e chiamiamo immagine $S = \mathbf{r}(D)$ la superficie che $\mathbf{r}$ parametrizza.
:::

::: lean def:parametrized-surface
:::

Una superficie parametrizzata si chiama anche [pezzo di superficie]{.idx}, poiché la sua immagine è spesso un pezzo di una superficie più grande.

Richiediamo un aperto $U$ intorno a $D$ per lo stesso motivo del Capitolo 13. Così le derivate parziali $\mathbf{r}_u = \partial \mathbf{r} / \partial u$ e $\mathbf{r}_v = \partial \mathbf{r} / \partial v$ esistono anche sul bordo di $D$, e sono continue su $D$. Ciascuna coordinata di $\mathbf{r}_u$ è la derivata parziale della coordinata di $\mathbf{r}$, quindi $\mathbf{r}_u = (x_u, y_u, z_u)$.

Se fissiamo $v = v_0$, l'applicazione $u \mapsto \mathbf{r}(u, v_0)$ è una curva sulla superficie, e la sua velocità è $\mathbf{r}_u(u, v_0)$. Se fissiamo $u = u_0$, otteniamo una seconda curva, con velocità $\mathbf{r}_v(u_0, v)$. Queste sono le **curve coordinate** della parametrizzazione. Una griglia di linee su $D$ diventa una griglia di curve coordinate su $S$, come mostra la @fig:surf-patch per una parte di una sfera.

::: figure fig:surf-patch {fig=n2-surface-patch width=0.95}
Una superficie parametrizzata. A sinistra, il dominio dei parametri $D = [\pi/6, \pi/2] \times [0, \pi/2]$ nel piano $(\varphi, \theta)$ con una griglia di linee. A destra, la sua immagine tramite $\mathbf{r}(\varphi, \theta) = (\sin\varphi \cos\theta, \sin\varphi \sin\theta, \cos\varphi)$, un pezzo della sfera unitaria. Ogni linea verticale della griglia diventa una circonferenza di latitudine e ogni linea orizzontale diventa un meridiano. Il punto $\mathbf{r}(\varphi_0, \theta_0)$ è l'immagine del punto segnato $(\varphi_0, \theta_0)$.
:::

In questo capitolo una [superficie]{.idx} è l'immagine di una superficie parametrizzata, oppure un'unione di un numero finito di tali immagini, come le sei facce quadrate di un cubo. Ci servono le unioni perché alcune superfici, come il bordo di un cubo, non sono l'immagine di un'unica applicazione di classe $C^1$ senza spigoli.

## Grafici

::: example ex:surf-graph (Il grafico di una funzione)
Sia $f$ una funzione di classe $C^1$ su un aperto che contiene una regione $D$. L'applicazione
$$ \mathbf{r}(x, y) = \big( x, \ y, \ f(x, y) \big) , \quad (x, y) \in D , $$
parametrizza il grafico di $f$ sopra $D$. Qui i parametri sono le coordinate $x$ e $y$ stesse. Le derivate parziali sono $\mathbf{r}_x = (1, 0, f_x)$ e $\mathbf{r}_y = (0, 1, f_y)$. Le curve coordinate sono le sezioni del grafico per i piani $y = y_0$ e $x = x_0$, che abbiamo usato nel Capitolo 4 per definire le derivate parziali.
:::

Un piano è un grafico se non è verticale. Possiamo anche parametrizzare il piano passante per un punto $\mathbf{p}$ con due vettori $\mathbf{a}$ e $\mathbf{b}$ non paralleli tramite $\mathbf{r}(u, v) = \mathbf{p} + u\mathbf{a} + v\mathbf{b}$, come in A1. Allora $\mathbf{r}_u = \mathbf{a}$ e $\mathbf{r}_v = \mathbf{b}$ in ogni punto.

## Sfere, cilindri e coni

::: example ex:surf-sphere (La sfera)
Le coordinate sferiche (@def:spherical-map) con un raggio fisso $a > 0$ danno l'applicazione
$$ \mathbf{r}(\varphi, \theta) = \big( a \sin\varphi \cos\theta, \ a \sin\varphi \sin\theta, \ a \cos\varphi \big) , \quad (\varphi, \theta) \in [0, \pi] \times [0, 2\pi] . $$
La sua immagine è la sfera $x^2 + y^2 + z^2 = a^2$, poiché $a^2 \sin^2\varphi (\cos^2\theta + \sin^2\theta) + a^2 \cos^2\varphi = a^2$. L'angolo $\varphi$ è misurato dall'asse $z$ positivo, come nel Capitolo 5, e $\theta$ è l'angolo nel piano $xy$. Le curve coordinate sono le circonferenze di latitudine, dove $\varphi$ è costante, e i meridiani, dove $\theta$ è costante. La @fig:surf-sphere-parametrization mostra entrambi gli angoli.
:::

::: figure fig:surf-sphere-parametrization {fig=n2-sphere-parametrization width=0.55}
La sfera di raggio $a$ in coordinate sferiche. Il punto $\mathbf{r}(\varphi, \theta)$ ha l'angolo $\varphi$ dall'asse $z$ positivo e l'angolo $\theta$ dall'asse $x$ positivo, misurato nel piano $xy$. Per questo punto passano una circonferenza di latitudine, dove $\varphi$ è costante, e un meridiano, dove $\theta$ è costante.
:::

L'applicazione non è iniettiva sui bordi del rettangolo. Tutto il lato $\varphi = 0$ va al polo nord $(0, 0, a)$, il lato $\varphi = \pi$ va al polo sud, e i lati $\theta = 0$ e $\theta = 2\pi$ vanno entrambi alla stessa semicirconferenza. Nell'interno del rettangolo l'applicazione è iniettiva. Vediamo nella @sec:surf-normal che questi bordi non creano problemi, perché hanno area 0.

::: example ex:surf-cylinder-cone (Un cilindro e un cono)
Le coordinate cilindriche con un raggio fisso $a$ danno il cilindro $x^2 + y^2 = a^2$ tra le quote $0$ e $h$:
$$ \mathbf{r}(\theta, z) = (a \cos\theta, \ a \sin\theta, \ z) , \quad (\theta, z) \in [0, 2\pi] \times [0, h] . $$
Il cono $z = \sqrt{x^2 + y^2}$ con $0 \le z \le h$ ha la parametrizzazione
$$ \mathbf{r}(s, \theta) = (s \cos\theta, \ s \sin\theta, \ s) , \quad (s, \theta) \in [0, h] \times [0, 2\pi] , $$
in cui $s$ è sia la quota sia la distanza dall'asse $z$. Tutto il lato $s = 0$ va alla punta $\mathbf{0}$ del cono. Il cono è anche il grafico di $f(x, y) = \sqrt{x^2 + y^2}$ sopra il disco di raggio $h$. Ma $f$ non ha derivate parziali nell'origine, quindi questo grafico non è una superficie parametrizzata nel senso della @def:parametrized-surface.
:::

## Il toro

Prendiamo la circonferenza di raggio $a$ con centro $(R, 0, 0)$ nel piano $xz$, dove $0 < a < R$, e facciamola ruotare attorno all'asse $z$. La superficie che la circonferenza spazza è un **toro**, la superficie di un anello. Un punto della circonferenza ha coordinate $x = R + a \cos v$ e $z = a \sin v$. Quando lo ruotiamo dell'angolo $u$ attorno all'asse $z$, il punto va in
$$ \mathbf{r}(u, v) = \big( (R + a \cos v) \cos u, \ (R + a \cos v) \sin u, \ a \sin v \big) , \quad (u, v) \in [0, 2\pi] \times [0, 2\pi] . $$ {#eq:surf-torus}
Le curve coordinate con $v$ fisso sono circonferenze orizzontali attorno all'asse $z$, di raggio $R + a \cos v$. Le curve coordinate con $u$ fisso sono copie della prima circonferenza, di raggio $a$. La @fig:surf-torus mostra entrambe. L'applicazione è iniettiva nell'interno del quadrato, e sul bordo incolla i lati opposti: $\mathbf{r}(0, v) = \mathbf{r}(2\pi, v)$ e $\mathbf{r}(u, 0) = \mathbf{r}(u, 2\pi)$.

::: figure fig:surf-torus {fig=n2-torus width=0.7}
Il toro dell'@eq:surf-torus con $R = 2$ e $a = 0.7$. La circonferenza orizzontale in colore ha $v = 0$; è l'equatore esterno, di raggio $R + a$. La circonferenza piccola in colore ha $u = 0$; è la circonferenza di raggio $a$ che facciamo ruotare attorno all'asse $z$.
:::

## Superfici di rotazione

La sfera, il cilindro, il cono e il toro derivano tutti da una curva nel piano $xz$ che facciamo ruotare attorno all'asse $z$. Sia $t \mapsto (g(t), h(t))$ per $c \le t \le d$ una curva di classe $C^1$ con $g(t) \ge 0$. Far ruotare il punto $(g(t), 0, h(t))$ dell'angolo $\theta$ attorno all'asse $z$ dà la **superficie di rotazione**
$$ \mathbf{r}(t, \theta) = \big( g(t) \cos\theta, \ g(t) \sin\theta, \ h(t) \big) , \quad (t, \theta) \in [c, d] \times [0, 2\pi] . $$ {#eq:surf-revolution}
La curva $(g, h)$ è la **curva generatrice** della superficie, e $g(t)$ è la distanza del punto dall'asse. Le curve coordinate con $t$ fisso sono le circonferenze di raggio $g(t)$ alla quota $h(t)$, e le curve coordinate con $\theta$ fisso sono copie della curva generatrice, come mostra la @fig:surf-revolution.

::: figure fig:surf-revolution {fig=n2-surface-of-revolution width=0.85}
Una superficie di rotazione. A sinistra, la curva generatrice $(g(t), h(t))$ nel piano $xz$, con $g(t) = 1 + 0.4 \sin(2t)$ e $h(t) = t$ per $0 \le t \le 3$. A destra, la superficie che la curva spazza ruotando attorno all'asse $z$. La circonferenza in colore ha raggio $g(t)$ alla quota $h(t)$ per $t = 2$.
:::

La sfera di raggio $a$ ha la curva generatrice $g(t) = a \sin t$, $h(t) = a \cos t$ per $0 \le t \le \pi$. Il cilindro ha $g = a$ e $h(t) = t$, il cono ha $g(t) = h(t) = t$, e il toro ha $g(v) = R + a \cos v$ e $h(v) = a \sin v$.

::: check chk:surf-parametrized
1. Parametrizza la parte del piano $x + y + z = 1$ con $x \ge 0$, $y \ge 0$ e $z \ge 0$ come grafico sopra una regione del piano $xy$.
2. Parametrizza il paraboloide $z = x^2 + y^2$ con $z \le 4$ come superficie di rotazione. Quanto valgono $g$ e $h$?
:::
