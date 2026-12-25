---
title: Cambio di tempo e primi integrali
source: content/N4-ordinary-differential-equations/03-existence-uniqueness/07-exu-time-change.md
source_hash: "8de521ae"
translator: agent
reviewed_by: ""
---

Un'orbita è una curva in $W$, e il tempo è un parametro su di essa. Questa sezione separa le due nozioni. Moltiplicare il campo per una funzione positiva cambia la velocità e mantiene le orbite. Una funzione che è costante lungo le soluzioni descrive le orbite senza tempo. Insieme, queste due idee permettono spesso di trovare le orbite di un sistema piano senza risolverlo.

## Cambio di velocità

::: proposition prop:exu-time-change (Un fattore positivo mantiene le orbite)
Siano $\mathbf{f} \colon W \to \mathbb{R}^n$ e $g \colon W \to (0, \infty)$ localmente lipschitziane e sia $\varphi$ il flusso di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$. Sia $\mathbf{y}$ la soluzione massimale di
$$ \mathbf{y}' = g(\mathbf{y}) \, \mathbf{f}(\mathbf{y}) , \qquad \mathbf{y}(0) = \boldsymbol{\xi} , $$ {#eq:exu-time-changed}
sull'intervallo $J_g$, e sia $s(t) = \int_0^t g(\mathbf{y}(r)) \, dr$. Allora $s$ è una biiezione crescente di $J_g$ su $J(\boldsymbol{\xi})$, e $\mathbf{y}(t) = \varphi_{s(t)}(\boldsymbol{\xi})$ per ogni $t \in J_g$. Quindi i due sistemi hanno le stesse orbite, con la stessa direzione di moto.
:::

::: proof
Il prodotto $g\mathbf{f}$ è localmente lipschitziano, poiché su un insieme compatto entrambi i fattori sono limitati e lipschitziani, quindi la soluzione massimale $\mathbf{y}$ esiste. La funzione $s$ è di classe $C^1$ con $s' = g(\mathbf{y}) > 0$, quindi è strettamente crescente, e trasforma $J_g$ in un intervallo aperto $I$ che contiene $0$. Sia $\tau \colon I \to J_g$ la sua inversa, con $\tau'(\sigma) = 1/g(\mathbf{y}(\tau(\sigma)))$. La funzione $\mathbf{z}(\sigma) = \mathbf{y}(\tau(\sigma))$ ha, per la regola della catena,
$$ \mathbf{z}'(\sigma) = \mathbf{y}'(\tau(\sigma)) \, \tau'(\sigma) = g(\mathbf{z}) \, \mathbf{f}(\mathbf{z}) \cdot \frac{1}{g(\mathbf{z})} = \mathbf{f}(\mathbf{z}(\sigma)) , $$
e $\mathbf{z}(0) = \boldsymbol{\xi}$. Per il @thm:exu-maximal, $I \subseteq J(\boldsymbol{\xi})$ e $\mathbf{z}(\sigma) = \varphi_\sigma(\boldsymbol{\xi})$. Con $\sigma = s(t)$ si ottiene $\mathbf{y}(t) = \varphi_{s(t)}(\boldsymbol{\xi})$.

Per l'inclusione inversa, partiamo dalla soluzione $\sigma \mapsto \varphi_\sigma(\boldsymbol{\xi})$ su $J(\boldsymbol{\xi})$ e cambiamo il tempo con il fattore $1/g$. Lo stesso calcolo fornisce una soluzione dell'@eq:exu-time-changed per $\boldsymbol{\xi}$ su un intervallo $I'$. Fornisce anche una biiezione crescente $\sigma \mapsto t(\sigma)$ di $J(\boldsymbol{\xi})$ su $I'$ tale che questa soluzione in $t(\sigma)$ sia $\varphi_\sigma(\boldsymbol{\xi})$. Per il @thm:exu-maximal, $I' \subseteq J_g$, e la soluzione è $\mathbf{y}$ lì. Allora $\frac{d}{d\sigma} s(t(\sigma)) = g(\varphi_\sigma(\boldsymbol{\xi})) \cdot 1/g(\varphi_\sigma(\boldsymbol{\xi})) = 1$, quindi $s(t(\sigma)) = \sigma$ e $\sigma \in I$. Quindi $I = J(\boldsymbol{\xi})$.
:::

Il nuovo tempo $s$ misura quanto la soluzione si è spostata lungo l'orbita del vecchio sistema. Dove $g$ è grande, il nuovo sistema corre velocemente, e dove $g$ è piccolo, corre lentamente. Gli intervalli massimali cambiano, ma le orbite no.

::: example ex:exu-bounded-speed (Ogni orbita appartiene a un flusso globale)
Sia $\mathbf{f} \colon \mathbb{R}^n \to \mathbb{R}^n$ localmente lipschitziana e sia $g = 1/(1 + \lVert \mathbf{f} \rVert)$. Allora $g$ è positiva e localmente lipschitziana, e $\lVert g\mathbf{f} \rVert < 1$. Per la @prop:exu-linear-growth con $a = 1$ e $b = 0$, tutte le soluzioni di $\mathbf{y}' = g(\mathbf{y})\mathbf{f}(\mathbf{y})$ esistono per ogni $t \in \mathbb{R}$. Per la proposizione, le orbite sono quelle di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$. Per $x' = x^2$ il nuovo campo è $x^2/(1 + x^2)$. La sua soluzione con $x(0) = 1$ si muove lungo l'orbita $(0, \infty)$ per ogni tempo, mentre la vecchia soluzione percorre la stessa orbita prima di $t = 1$.
:::

Quindi una domanda sulle orbite, per esempio se un'orbita è chiusa o dove porta, non dipende dalla velocità. Una domanda sul tempo, come il tempo di esplosione o il periodo, invece sì. I Capitoli 11 e 12 usano questa libertà per semplificare il campo prima di studiarne le orbite.

## Primi integrali

::: definition def:exu-first-integral (Primo integrale)
Una funzione $H \colon W \to \mathbb{R}$ di classe $C^1$ è un **primo integrale** di $\mathbf{x}' = \mathbf{f}(\mathbf{x})$ se
$$ \nabla H(\mathbf{x}) \cdot \mathbf{f}(\mathbf{x}) = 0 \qquad \text{for all } \mathbf{x} \in W . $$ {#eq:exu-first-integral}
:::

::: lean def:exu-first-integral
:::

Per una soluzione $\mathbf{x}$, la regola della catena dà $\frac{d}{dt} H(\mathbf{x}(t)) = \nabla H(\mathbf{x}(t)) \cdot \mathbf{x}'(t) = 0$. Quindi $H$ è costante lungo ogni soluzione, e ogni orbita sta in un insieme di livello di $H$. Una funzione costante è un primo integrale, ma non dice nulla. I primi integrali utili sono quelli i cui insiemi di livello sono curve nel piano, o ipersuperfici in $\mathbb{R}^n$. Il Capitolo 1 ha incontrato questa idea nella @sec:foe-exact: un'equazione esatta ha un potenziale i cui insiemi di livello sono le soluzioni. In meccanica il primo integrale è spesso l'energia.

La definizione non cambia sotto un cambio di tempo: se $H$ è un primo integrale di $\mathbf{f}$, lo è anche di $g\mathbf{f}$ per ogni funzione $g$. Quindi si può cercare un primo integrale dopo un cambio di tempo che semplifichi il campo.

::: example ex:exu-pendulum-energy (L'energia del pendolo)
Per il pendolo @eq:exu-pendulum sia $H(x_1, x_2) = \tfrac12 x_2^2 - \cos x_1$, l'energia cinetica più l'energia potenziale. Allora $\nabla H \cdot \mathbf{f} = (\sin x_1) x_2 + x_2(-\sin x_1) = 0$. L'insieme di livello $H = c$ è l'insieme dei punti con $x_2 = \pm\sqrt{2(c + \cos x_1)}$. La @fig:exu-orbits mostra i tre tipi di insiemi di livello. Per $-1 < c < 1$ l'insieme di livello è formato da curve chiuse attorno agli equilibri $(2k\pi, 0)$: il pendolo oscilla avanti e indietro. Per $c > 1$ è formato da due curve sopra e sotto l'asse, lungo le quali $x_1$ cresce o decresce per ogni tempo: il pendolo compie un giro completo. Il livello $c = 1$ contiene gli equilibri $(\pm\pi, 0)$ in alto e le curve $x_2 = \pm 2\cos(x_1/2)$ che le collegano.
:::

::: figure fig:exu-orbits {fig=n4-exu-orbits width=0.9}
Orbite del pendolo $x_1' = x_2$, $x_2' = -\sin x_1$ come insiemi di livello di $H = \tfrac12 x_2^2 - \cos x_1$. Le orbite chiuse per i livelli $c = -0.8, -0.4, 0.2, 0.7$ circondano gli equilibri $(0, 0)$ e $(\pm 2\pi, 0)$ (punti). Il livello $c = 1$ (in colore) unisce gli equilibri $(\pm\pi, 0)$ (cerchietti vuoti). I livelli $c = 1.6$ e $c = 3$ sono le rotazioni sopra e sotto. Le frecce indicano la direzione del tempo: verso destra nel semipiano superiore.
:::

Una curva chiusa in un insieme di livello non dà ancora una soluzione periodica. L'orbita sta nella curva, ma potrebbe fermarsi prima di compiere un giro completo. Quando la curva non contiene equilibri, il Capitolo 11 dimostra che l'orbita è tutta la curva. Allora la soluzione torna al punto di partenza, e l'@exr:exu-periodic mostra che una soluzione che torna è periodica.

::: example ex:exu-lotka-volterra-time-change (Un cambio di tempo trova un primo integrale)
Il sistema $x' = x(1 - y)$, $y' = y(x - 1)$ nel quadrante aperto $W = \{ x > 0, \, y > 0 \}$ è un modello di una preda $x$ e di un predatore $y$, che il Capitolo 11 studia. Dividiamo il campo per $xy > 0$, un cambio di tempo con $g = 1/(xy)$:
$$ x' = \frac{1}{y} - 1 , \qquad y' = 1 - \frac{1}{x} . $$
Il nuovo campo è $(-\partial H/\partial y, \, \partial H/\partial x)$ con
$$ H(x, y) = x - \log x + y - \log y , $$
quindi $\nabla H \cdot (g\mathbf{f}) = -H_x H_y + H_y H_x = 0$. Per l'osservazione sopra, $H$ è un primo integrale anche del sistema originale. La funzione $u - \log u$ ha il suo minimo $1$ in $u = 1$ e tende a $\infty$ quando $u \to 0$ e quando $u \to \infty$. Quindi gli insiemi di livello $H = c$ con $c > 2$ sono curve chiuse attorno all'equilibrio $(1, 1)$. La @fig:exu-time-change mostra un'orbita con entrambe le velocità.
:::

::: figure fig:exu-time-change {fig=n4-exu-time-change panels=2 cols=2 width=1.0}
L'orbita di $(3, 1)$ per il sistema predatore-preda. (a) La soluzione di $x' = x(1 - y)$, $y' = y(x - 1)$, con un punto ogni $0.25$ unità di tempo: corre velocemente in alto a destra e lentamente vicino agli assi. (b) La soluzione del sistema con cambio di tempo $x' = 1/y - 1$, $y' = 1 - 1/x$, con un punto ogni $0.25$ unità del suo tempo: corre lentamente in alto a destra e velocemente vicino agli assi. L'orbita è la stessa curva chiusa, un insieme di livello di $H$, ma i punti sono distribuiti in modo diverso.
:::

Un primo integrale con insiemi di livello compatti dà immediatamente l'esistenza globale. Se ogni insieme di livello di $H$ in $W$ è compatto, allora l'orbita di ogni punto resta in un insieme compatto, l'insieme di livello per quel punto. Per il @thm:exu-blowup, applicato agli insiemi compatti $[t_0, T] \times \{ H = c \}$, ogni soluzione esiste per ogni tempo. L'energia $H = \tfrac12 y^2 + \tfrac12 x^2 + \tfrac14 x^4$ della molla $x'' = -x - x^3$ è un esempio (@exr:exu-hard-spring). Lo stesso ragionamento funziona quando $H$ decresce lungo le soluzioni invece di essere costante, e il Capitolo 10 costruisce su di esso la teoria della stabilità.

::: check chk:exu-time-change
1. Dimostra che $H = x^2 + y^2$ è un primo integrale di $x' = -y(1 + x^2)$, $y' = x(1 + x^2)$, e descrivi le orbite.
2. I sistemi $x' = 1$ e $x' = e^{x}$ su $\mathbb{R}$ hanno le stesse orbite. Quale di essi ha tutte le soluzioni definite per ogni tempo?
3. Dimostra che l'insieme di livello $H = 2$ della funzione $H$ dell'@ex:exu-lotka-volterra-time-change è il singolo punto $(1, 1)$.
:::
