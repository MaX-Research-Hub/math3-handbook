---
title: Soluzioni
source: content/N2-multivariable-calculus/14-surfaces/solutions.md
source_hash: "3a52acd7"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:surf-parametrized
1. $\mathbf{r}(x, y) = (x, \ y, \ 1 - x - y)$ sul triangolo $x \ge 0$, $y \ge 0$, $x + y \le 1$.
2. La curva generatrice è $g(t) = t$ e $h(t) = t^2$ per $0 \le t \le 2$, quindi $\mathbf{r}(t, \theta) = (t \cos\theta, \ t \sin\theta, \ t^2)$ su $[0, 2] \times [0, 2\pi]$.
:::

::: answer chk:surf-normal
1. $\mathbf{r}_u = (1, 0, 2u)$ e $\mathbf{r}_v = (0, 1, -2v)$, quindi $\mathbf{N} = (-2u, 2v, 1)$, che in $(1, 1)$ è $(-2, 2, 1)$. Il punto è $(1, 1, 0)$ e il piano tangente è $-2(x - 1) + 2(y - 1) + z = 0$, cioè $z = 2x - 2y$.
2. $\mathbf{r}_\theta = (-a \sin\theta, a \cos\theta, 0)$ e $\mathbf{r}_z = (0, 0, 1)$ danno $\mathbf{N} = (a \cos\theta, a \sin\theta, 0)$. È il vettore posizione del punto privato della coordinata $z$, quindi punta verso l'esterno del cilindro.
:::

::: answer chk:surf-area
1. Il piano è il grafico di $1 - x - y$, con $\sqrt{1 + 1 + 1} = \sqrt{3}$. Il triangolo sottostante ha area $1/2$, quindi l'area è $\sqrt{3}/2$.
2. $A(4, 1) = 8 \sin(\pi/4) \sqrt{1 + (1 - \cos(\pi/4))^2} \approx 5.6569 \cdot 1.0420 \approx 5.8945$. Questo è minore di $2\pi \approx 6.2832$. Una lanterna grossolana è minore del cilindro, come un poligono inscritto è più corto di una circonferenza.
:::

::: answer chk:surf-integral
1. Per simmetria $\iint_S x^2 \, dS = \iint_S y^2 \, dS = 4\pi a^4/3$, quindi l'integrale è $8\pi a^4/3$.
2. Sulla superficie laterale, $dS = d\theta \, dz$ e $\int_0^{2\pi} \int_0^2 z \, dz \, d\theta = 4\pi$. Il disco superiore ha $z = 2$ e area $\pi$, quindi contribuisce con $2\pi$. Il disco inferiore ha $z = 0$. Il totale è $6\pi$.
:::

::: answer chk:surf-flux
1. Sulla sfera $\mathbf{F} \cdot \mathbf{n} = z \cdot z/a$, quindi il flusso è $\frac{1}{a} \iint_S z^2 \, dS = \frac{1}{a} \cdot \frac{4\pi a^4}{3} = \frac{4\pi a^3}{3}$.
2. $\mathbf{F} \cdot \mathbf{x} = yx - xy = 0$, quindi $\mathbf{F}$ è tangente alla sfera in ogni punto e il flusso è 0. Il campo ruota attorno all'asse $z$ e nessun fluido attraversa la sfera.
:::

::: answer chk:surf-reparametrization
1. $\tilde{\mathbf{r}}(r, \theta) = (r\cos\theta, \ r\sin\theta, \ r^2)$, quindi $\tilde{\mathbf{r}}_r = (\cos\theta, \sin\theta, 2r)$ e $\tilde{\mathbf{r}}_\theta = (-r\sin\theta, r\cos\theta, 0)$. Il loro prodotto vettoriale è $(-2r^2 \cos\theta, \ -2r^2 \sin\theta, \ r)$. La parametrizzazione del grafico ha $\mathbf{N} = (-2x, -2y, 1)$, che in $(r\cos\theta, r\sin\theta)$ è $(-2r\cos\theta, -2r\sin\theta, 1)$. Il prodotto con $\det D\boldsymbol{\phi} = r$ dà lo stesso vettore.
2. La terza coordinata $r$ è positiva per $r > 0$, quindi $\tilde{\mathbf{r}}$ induce l'orientazione verso l'alto.
:::

## Esercizi

::: solution exr:surf-normal-compute
1. $\mathbf{r}_u = (1, 0, 2)$ e $\mathbf{r}_v = (0, 1, 3)$, quindi $\mathbf{N} = (-2, -3, 1)$ e $\lVert \mathbf{N} \rVert = \sqrt{14}$. Il piano è il grafico di $2x + 3y$ e il risultato è coerente con l'@eq:surf-graph-normal.
2. $\mathbf{r}_u = (\cos v, \sin v, 2u)$ e $\mathbf{r}_v = (-u \sin v, u \cos v, 0)$, quindi $\mathbf{N} = (-2u^2 \cos v, \ -2u^2 \sin v, \ u)$ e $\lVert \mathbf{N} \rVert = |u| \sqrt{1 + 4u^2}$.
3. $\mathbf{r}_u = (\cos v, \sin v, 0)$ e $\mathbf{r}_v = (-u \sin v, u \cos v, 1)$, quindi $\mathbf{N} = (\sin v, \ -\cos v, \ u)$ e $\lVert \mathbf{N} \rVert = \sqrt{1 + u^2}$.
:::

::: solution exr:surf-cone-area
1. Per l'@ex:surf-revolution-normal, $\lVert \mathbf{N} \rVert = \sqrt{2} \, s$, quindi l'area è $\int_0^{2\pi} \int_0^h \sqrt{2} \, s \, ds \, d\theta = \sqrt{2} \pi h^2$.
2. Il settore ha raggio $\ell$ e lunghezza d'arco $2\pi\rho$, cioè la lunghezza della circonferenza di base. Un settore di un disco ha area pari a $\tfrac{1}{2}$ volte il raggio per la lunghezza dell'arco, quindi l'area è $\pi\rho\ell$. Per il cono del punto 1, $\rho = h$ e $\ell = \sqrt{2} h$, il che dà di nuovo $\sqrt{2}\pi h^2$.
3. La curva generatrice $g(t) = a \sin t$, $h(t) = a \cos t$ ha $\sqrt{g'^2 + h'^2} = a$, quindi l'area è $2\pi \int_0^\pi a \sin t \cdot a \, dt = 4\pi a^2$.
:::

::: solution exr:surf-graph-area
1. $\sqrt{1 + 4 + 4} = 3$ e il quadrato ha area 1, quindi l'area è 3.
2. $\sqrt{1 + y^2 + x^2}$ e in coordinate polari $\int_0^{2\pi} \int_0^1 \sqrt{1 + r^2} \, r \, dr \, d\theta = 2\pi \cdot \tfrac{1}{3} \big( 2^{3/2} - 1 \big) = \tfrac{2\pi}{3} \big( 2\sqrt{2} - 1 \big) \approx 3.829$.
3. $f_x = \sqrt{x}$ e $f_y = \sqrt{y}$, quindi l'area è $\int_0^1 \int_0^1 \sqrt{1 + x + y} \, dx \, dy$. L'integrale interno è $\tfrac{2}{3} \big( (2 + y)^{3/2} - (1 + y)^{3/2} \big)$ e l'integrale esterno dà
$$ \tfrac{2}{3} \cdot \tfrac{2}{5} \Big( \big( 3^{5/2} - 2^{5/2} \big) - \big( 2^{5/2} - 1 \big) \Big) = \tfrac{4}{15} \big( 9\sqrt{3} - 8\sqrt{2} + 1 \big) \approx 1.4066 . $$
:::

::: solution exr:surf-regular
1. $\mathbf{r}_u = (1, 1, v)$ e $\mathbf{r}_v = (1, -1, u)$ danno $\mathbf{N} = (u + v, \ v - u, \ -2)$, che non è mai $\mathbf{0}$. Le prime due coordinate $u + v$ e $u - v$ determinano $u$ e $v$, quindi l'applicazione è iniettiva. È una parametrizzazione regolare.
2. $\mathbf{N} = (\cos u, \sin u, 0) \ne \mathbf{0}$, ma l'applicazione non è iniettiva nel dominio: $\mathbf{r}(\pi/2, 1/2) = \mathbf{r}(5\pi/2, 1/2)$. Copre il cilindro due volte.
3. $\mathbf{r}_u = (2u, 0, 0)$ e $\mathbf{r}_v = (0, 1, 0)$ danno $\mathbf{N} = (0, 0, 2u)$, che è $\mathbf{0}$ sul segmento $u = 0$ interno al dominio. L'applicazione non è nemmeno iniettiva, poiché $\mathbf{r}(u, v) = \mathbf{r}(-u, v)$.
:::

::: solution exr:surf-torus-area
Per l'@ex:surf-torus-normal la metà esterna ha area
$$ \int_0^{2\pi} \int_{-\pi/2}^{\pi/2} a (R + a \cos v) \, dv \, du = 2\pi a (\pi R + 2a) , $$
e la metà interna ha area $2\pi a (\pi R - 2a)$, poiché $\int_{\pi/2}^{3\pi/2} \cos v \, dv = -2$. La metà esterna è più grande di $8\pi a^2$. I suoi punti sono più lontani dall'asse, quindi le circonferenze attorno all'asse che li contengono sono più lunghe. La somma è $4\pi^2 a R$.
:::

::: solution exr:surf-radial-flux
1. Sulla sfera, $\mathbf{F} \cdot \mathbf{n} = (\mathbf{x}/a^p) \cdot (\mathbf{x}/a) = a^{1 - p}$, quindi il flusso è $a^{1 - p} \cdot 4\pi a^2 = 4\pi a^{3 - p}$. Non dipende da $a$ esattamente quando $p = 3$, il campo inversamente proporzionale al quadrato della distanza dell'@ex:surf-inverse-square.
2. Sulla superficie laterale $\mathbf{n} = (x, y, 0)/a$ e $\mathbf{F} \cdot \mathbf{n} = a$, quindi la superficie laterale contribuisce con $a \cdot 2\pi a h = 2\pi a^2 h$. Sulla base superiore $\mathbf{n} = \mathbf{e}_3$ e $\mathbf{F} \cdot \mathbf{n} = h$, il che dà $\pi a^2 h$. Sulla base inferiore $\mathbf{n} = -\mathbf{e}_3$ e $\mathbf{F} \cdot \mathbf{n} = -z = 0$. Il totale è $3\pi a^2 h$, tre volte il volume, come per il cubo dell'@ex:surf-cube-flux.
:::

::: solution exr:surf-integral-practice
1. $x^2 + y^2 = a^2 \sin^2\varphi$, quindi l'integrale è $\int_0^{2\pi} \int_0^\pi a^2 \sin^2\varphi \cdot a^2 \sin\varphi \, d\varphi \, d\theta = 2\pi a^4 \cdot \tfrac{4}{3} = \tfrac{8\pi a^4}{3}$, come nel @chk:surf-integral.
2. Con la parametrizzazione dell'@ex:surf-cylinder-cone, $z = s$ e $dS = \sqrt{2} \, s \, ds \, d\theta$, quindi l'integrale è $2\pi \sqrt{2} \int_0^1 s^2 \, ds = \tfrac{2\sqrt{2}\pi}{3}$.
3. $\sqrt{x^2 + y^2} = u$ e $dS = \sqrt{1 + u^2} \, du \, dv$, quindi l'integrale è $2\pi \int_0^1 u \sqrt{1 + u^2} \, du = \tfrac{2\pi}{3} \big( 2\sqrt{2} - 1 \big)$.
:::

::: solution exr:surf-flux-graph
1. Qui $f_x = -2x$ e $f_y = -2y$, quindi $-P f_x - Q f_y + R = 2x^2 + 2y^2 + (1 - x^2 - y^2) = 1 + x^2 + y^2$. Sul disco unitario, $\int_0^{2\pi} \int_0^1 (1 + r^2) \, r \, dr \, d\theta = 2\pi \big( \tfrac{1}{2} + \tfrac{1}{4} \big) = \tfrac{3\pi}{2}$.
2. Sul disco $\mathbf{n} = -\mathbf{e}_3$ e $\mathbf{F} \cdot \mathbf{n} = -z = 0$, quindi il flusso è 0.
3. Il flusso uscente totale è $3\pi/2$, tre volte il volume $\pi/2$ del solido.
:::

::: solution exr:surf-helicoid-area
Per l'@exr:surf-normal-compute, $\lVert \mathbf{N} \rVert = \sqrt{1 + u^2}$, quindi l'area è
$$ 2\pi \int_0^1 \sqrt{1 + u^2} \, du = \pi \big( \sqrt{2} + \ln(1 + \sqrt{2}) \big) \approx 7.2118 . $$
:::

::: solution exr:surf-area-compute
1. Il test di `Area` stampa gli errori $2.09 \cdot 10^{-1}$, $5.18 \cdot 10^{-2}$, $1.29 \cdot 10^{-2}$ e $3.23 \cdot 10^{-3}$ per $m = 10, 20, 40, 80$. Ogni raddoppio di $m$ divide l'errore per circa 4, quindi l'errore è vicino a $21/m^2$.
2. La funzione $\sqrt{1 + \cos^2 x \sin^2 y + \sin^2 x \cos^2 y}$ su $[0, \pi]^2$ dà l'area $12.045$, con tre cifre decimali, con qualche centinaio di celle per lato. Il quadrato ha area $\pi^2 \approx 9.870$.
:::

::: hint exr:surf-schwarz-lantern
1. Usa $\sqrt{1 + k^2} \ge k$. Per $n = m^3$, scrivi $1 - \cos(\pi/m) = 2 \sin^2(\pi/(2m))$. Allora $m^2 (1 - \cos(\pi/m)) \to \pi^2/2$, quindi $n (1 - \cos(\pi/m))$ è vicino a $\pi^2 m/2$, che tende a $\infty$, mentre $2m \sin(\pi/m) \to 2\pi$.
2. $n_m / m^2 \to c$, quindi $n_m (1 - \cos(\pi/m)) \to c \pi^2/2$. La funzione $c \mapsto 2\pi\sqrt{1 + c^2\pi^4/4}$ è continua e crescente su $[0, \infty)$, con valore $2\pi$ in $c = 0$, e tende a $\infty$. Per il valore $2\pi$ stesso, prendi $n = m$.
3. Nella dimostrazione della @prop:schwarz-lantern la base ha direzione orizzontale $\mathbf{t}$ e il vettore altezza è $(1 - \cos(\pi/m)) \mathbf{e} + \tfrac{1}{n} \mathbf{e}_3$, dove $\mathbf{e}$ è il versore orizzontale dall'asse al punto medio della base. La normale della faccia è un multiplo di $\tfrac{1}{n} \mathbf{e} - (1 - \cos(\pi/m)) \mathbf{e}_3$, e la normale del cilindro in quel punto è $\mathbf{e}$. Quindi $\cos\alpha_m = 1 / \sqrt{1 + n^2 (1 - \cos(\pi/m))^2}$, che tende a 0 per $n = m^3$.
:::

::: hint exr:surf-pappus
1. Per l'@eq:surf-revolution-area l'area è $2\pi \int_c^d g \sqrt{g'^2 + h'^2} \, dt = 2\pi \ell \bar{g}$.
2. La circonferenza di raggio $a$ centrata in $(R, 0)$ ha lunghezza $2\pi a$ e per simmetria il suo centro dista $\bar{g} = R$ dall'asse. L'area è $2\pi R \cdot 2\pi a$.
3. La curva generatrice è un segmento di lunghezza $\ell$ il cui punto medio dista $(\rho_1 + \rho_2)/2$ dall'asse. L'area è $\pi (\rho_1 + \rho_2) \ell$.
:::

::: hint exr:surf-level-set-normal
1. Per la regola della catena, la derivata di $G(x, y, f(x, y))$ rispetto a $x$ è $G_x + G_z f_x = 0$.
2. Per il punto 1, $(-f_x, -f_y, 1) = (G_x, G_y, G_z)/G_z$. La sua lunghezza è $\lVert \nabla G \rVert / |G_z|$ e la @prop:graph-surface-area dà l'elemento d'area.
3. $\nabla G = 2(x, y, z)$ ha lunghezza $2a$ e $G_z = 2z$. Quindi $dS = (a/z) \, dx \, dy = a / \sqrt{a^2 - x^2 - y^2} \, dx \, dy$ sull'emisfero superiore, come nell'@ex:surf-hemisphere-graph.
:::

::: hint exr:surf-full-twist
1. $\cos 2\pi = 1$ e $\sin 2\pi = 0$.
2. In $v = 0$, $\mathbf{r}_u = (-2\sin u, 2\cos u, 0)$ e $\mathbf{r}_v = (\cos^2 u, \ \cos u \sin u, \ \sin u)$. Allora $\mathbf{N}(u, 0) = 2 \big( \sin u \cos u, \ \sin^2 u, \ -\cos u \big)$, che è $(0, 0, -2)$ per $u = 0$ e per $u = 2\pi$.
3. La formula di $\mathbf{r}$ ha periodo $2\pi$ in $u$, e lo hanno anche le sue derivate parziali. Quindi $\mathbf{N}(2\pi, v) = \mathbf{N}(0, v)$ e i due punti parametrici della giunzione danno lo stesso versore normale. Nella dimostrazione della @prop:mobius-not-orientable il passo $\mathbf{N}(2\pi, 0) = -\mathbf{N}(0, 0)$ non vale.
:::

::: hint exr:surf-cross-lean
Per il punto 1, `cross_anticomm u v` afferma `-(u ⨯₃ v) = v ⨯₃ u`; usa la sua forma simmetrica. `dot_self_cross` dà il secondo enunciato così com'è. Per il punto 2, `cross_dot_cross u v u v` dà $(\mathbf{u} \cdot \mathbf{u})(\mathbf{v} \cdot \mathbf{v}) - (\mathbf{u} \cdot \mathbf{v})(\mathbf{v} \cdot \mathbf{u})$; riscrivi $\mathbf{v} \cdot \mathbf{u}$ con `dotProduct_comm` e concludi con `ring`. Il punto 3 è `crossProduct_ne_zero_iff_linearIndependent` sul campo `ℝ`, dove i due vettori formano la famiglia `![u, v]`.
:::

::: hint exr:surf-hat-box
Parametrizza la sfera privata dei poli con l'angolo $\theta$ e l'altezza $z$: $\mathbf{r}(\theta, z) = \big( \sqrt{a^2 - z^2} \cos\theta, \ \sqrt{a^2 - z^2} \sin\theta, \ z \big)$ per $-a < z < a$. Questa è una superficie di rotazione con $g(z) = \sqrt{a^2 - z^2}$ e $h(z) = z$. Per l'@eq:surf-revolution-normal, $\lVert \mathbf{N} \rVert = g \sqrt{g'^2 + 1} = a$. Anche il cilindro, con la parametrizzazione $(a\cos\theta, a\sin\theta, z)$, ha $\lVert \mathbf{N} \rVert = a$, e $T$ manda il punto con parametri $(\theta, z)$ sulla sfera nel punto con gli stessi parametri su $Z$. Quindi una regione della sfera con insieme dei parametri $E$ e la sua immagine hanno entrambe area $\iint_E a \, dA$. Per la fascia, $E = [0, 2\pi] \times [c, d]$. Quando $c = -a$ oppure $d = a$, la parametrizzazione non è di classe $C^1$ nei poli e si prende un limite come nell'@ex:surf-hemisphere-graph.
:::
