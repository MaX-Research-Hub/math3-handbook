---
title: Esercizi
source: content/N4-ordinary-differential-equations/09-linearization/exercises.md
source_hash: "eac89a3a"
translator: agent
reviewed_by: ""
---

::: exercise exr:lzn-jacobians {level=1}
Trova tutti gli equilibri di ciascun sistema, la matrice jacobiana in ciascuno di essi e il tipo della linearizzazione (@thm:lsys-classification).

1. $x' = y$, $y' = x - x^3$.
2. $x' = x(2 - x - y)$, $y' = y(x - 1)$.
3. $x' = y - x^2$, $y' = x - y$.
:::

::: exercise exr:lzn-damped-pendulum {level=1}
Per il pendolo @eq:lzn-pendulum con $c \ge 0$, trova la linearizzazione in ogni equilibrio $(k\pi, 0)$, $k \in \mathbb{Z}$, e il suo tipo per $c = 0$, $0 < c < 2$, $c = 2$ e $c > 2$. Quali equilibri sono iperbolici?
:::

::: exercise exr:lzn-hyperbolic {level=1}
L'origine è un equilibrio iperbolico? In caso affermativo, che cosa ne dice il @thm:lzn-hartman-grobman?

1. $x' = -x + y^2$, $y' = -2y + x^2$.
2. $x' = y$, $y' = -x^3 - y$.
3. $x' = x(1 - y)$, $y' = y(x - 1)$, nell'equilibrio $(1, 1)$ al posto dell'origine.
4. $x' = \sin(x + y)$, $y' = e^x - 1$.
:::

::: exercise exr:lzn-lotka-volterra {level=1}
Il sistema predatore-preda di Lotka e Volterra con costanti positive $a$, $b$, $c$, $d$ è $x' = x(a - b y)$, $y' = y(-c + d x)$.

1. Trova i due equilibri nel quadrante chiuso e le loro linearizzazioni.
2. Dimostra che l'equilibrio interno al quadrante non è iperbolico.
3. Dimostra che $H(x, y) = d x - c \ln x + b y - a \ln y$ è costante lungo le soluzioni nel quadrante aperto. Il Capitolo 11 usa $H$ per dimostrare che lì le orbite sono curve chiuse.
:::

::: exercise exr:lzn-competition-rates {level=2}
Due specie competono secondo $x' = x(1 - x - a y)$, $y' = y(1 - b x - y)$ con $a, b > 0$ e $ab \ne 1$.

1. Trova gli equilibri sugli assi e i loro tipi.
2. Dimostra che esiste un equilibrio $(x^*, y^*)$ interno al quadrante esattamente quando $1 - a$ e $1 - b$ hanno lo stesso segno di $1 - ab$, e trovalo.
3. Dimostra che la sua matrice jacobiana ha traccia $-(x^* + y^*)$ e determinante $x^* y^* (1 - ab)$.
4. Classificalo per $a = b = \frac12$ e per $a = b = 2$. In quale caso le due specie possono convivere?
:::

::: exercise exr:lzn-sir-threshold {level=2}
Considera il modello SIR @eq:lzn-sir con $\rho = \gamma / \beta$ e la condizione iniziale $(S_0, I_0)$ con $S_0, I_0 > 0$.

1. Dimostra che se $S_0 > \rho$, il valore massimo di $I$ è $I_{\max} = I_0 + S_0 - \rho \ln S_0 - \rho + \rho \ln \rho$.
2. Dimostra che $I(t) \to 0$ e che $S(t)$ tende a un limite $S_\infty > 0$, che soddisfa $S_\infty - \rho \ln S_\infty = I_0 + S_0 - \rho \ln S_0$.
3. Per $\beta = 0.5$, $\gamma = 0.2$, $S_0 = 0.99$ e $I_0 = 0.01$, calcola $I_{\max}$ e $S_\infty$, quest'ultimo con il metodo di Newton.
:::

::: exercise exr:lzn-stable-manifold {level=2}
Considera $x' = x$, $y' = -y + x^2$.

1. Risolvi il sistema con $(x(0), y(0)) = (x_0, y_0)$.
2. Trova l'insieme stabile e l'insieme instabile dell'origine, e verifica che sono tangenti alle rette degli autovettori.
3. Trova una coniugazione della forma $\mathbf{h}(x, y) = (x, y + c x^2)$ tra il sistema e la sua linearizzazione.
:::

::: exercise exr:lzn-hopf-polar {level=2}
1. Risolvi $r' = \mu r - r^3$ con $r(0) = r_0 > 0$ per $\mu > 0$. Suggerimento: $w = r^{-2}$ soddisfa un'equazione lineare. Dimostra che $r(t) \to \sqrt\mu$.
2. Per il sistema sottocritico $r' = \mu r + r^3$, $\theta' = 1$ con $\mu < 0$, trova l'orbita periodica e dimostra che le soluzioni interne tendono a $\mathbf{0}$ mentre quelle esterne sono illimitate.
3. Che cosa succede nel sistema sottocritico per $\mu > 0$?
:::

::: exercise exr:lzn-saddle-node {level=2}
Considera l'@eq:lzn-saddle-node per $r = 0$, cioè $x' = -x^2$, $y' = -y$.

1. Risolvi il sistema.
2. Trova l'insieme stabile di $\mathbf{0}$ e dimostra che alcune soluzioni che partono arbitrariamente vicine a $\mathbf{0}$ sono illimitate.
3. Disegna il ritratto di fase e confrontalo con i ritratti per $r < 0$ e $r > 0$.
:::

::: exercise exr:lzn-flow-derivative {level=2}
Per l'@eq:lzn-quadratic-saddle, calcola $D\varphi_t(\boldsymbol{\xi})$ per ogni $\boldsymbol{\xi} = (x_0, y_0)$ dalla formula della soluzione. Verifica che è $e^{tA}$ in $\boldsymbol{\xi} = \mathbf{0}$ e che in $\boldsymbol{\xi} = (1, 0)$ soddisfa l'equazione variazionale $X' = D\mathbf{f}(\varphi_t(\boldsymbol{\xi})) X$ con $X(0) = I$.
:::

::: exercise exr:lzn-compute {level=2 compute=true}
Programma l'@alg:lzn-unstable-manifold, oppure usa il pacchetto Go `manifold`, per l'equazione di Duffing con smorzamento $x' = y$, $y' = x - x^3 - \delta y$ con $\delta = 0.1$.

1. Trova gli autovalori e gli autovettori unitari nel punto di sella $\mathbf{0}$.
2. Calcola il ramo della varietà instabile che esce verso destra. Trova i suoi primi due punti di inversione in $x$ e il valore di $H = \frac12 y^2 - \frac12 x^2 + \frac14 x^4$ nel primo, e il suo punto finale.
3. Calcola il ramo della varietà stabile che entra dal lato sinistro, partendo da $-\varepsilon \mathbf{v}_s$ e integrando all'indietro. Trova i suoi primi tre incroci con l'asse $y = 0$.
4. Verifica il tuo programma con $\delta = 0$, dove il ramo instabile destro raggiunge $x = \sqrt 2$.
:::

::: exercise exr:lzn-lean {level=2 lean=true}
Il campo del pendolo senza smorzamento è $\mathbf{f}(x_1, x_2) = (x_2, -\sin x_1)$. Dimostra in Lean, con `HasFDerivAt` e `fderiv`, che la sua derivata in $(0, 0)$ è l'applicazione lineare $(y_1, y_2) \mapsto (y_2, -y_1)$, l'applicazione di matrice $\begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$.
:::

::: lean exr:lzn-lean
:::

::: exercise exr:lzn-quadratic-form {level=3}
Sia $A$ una matrice reale i cui autovalori hanno tutti parte reale negativa.

1. Dimostra che $P = \int_0^\infty e^{t A^\mathsf{T}} e^{tA} \, dt$ converge ed è simmetrica e definita positiva, e che $A^\mathsf{T} P + P A = -I$.
2. Sia $\mathbf{f}(\mathbf{p} + \mathbf{y}) = A\mathbf{y} + \mathbf{r}(\mathbf{y})$ come nell'@eq:lzn-remainder, e $V(\mathbf{y}) = \mathbf{y}^\mathsf{T} P \mathbf{y}$. Dimostra che $\frac{d}{dt} V(\mathbf{y}(t)) \le -\frac12 |\mathbf{y}(t)|^2$ lungo le soluzioni con $|\mathbf{y}|$ piccolo, e deduci il @thm:lzn-attracting con un opportuno tasso $\mu > 0$.
3. Trova $P$ per $A = \begin{pmatrix} -1 & 4 \\ 0 & -1 \end{pmatrix}$ risolvendo $A^\mathsf{T} P + P A = -I$.
:::

::: exercise exr:lzn-unstable-not-stable {level=3}
Sia $\mathbf{p}$ un equilibrio e sia $A = D\mathbf{f}(\mathbf{p})$ con un autovalore di parte reale positiva. Dimostra che esiste un $\delta > 0$ tale che ogni intorno di $\mathbf{p}$ contiene un punto la cui soluzione lascia la palla di raggio $\delta$ centrata in $\mathbf{p}$. Suggerimento: scrivi $\mathbb{R}^n = E_+ \oplus E_-$, dove $E_+$ corrisponde agli autovalori di parte reale positiva (@thm:jor-decomposition), usa prodotti interni adattati su entrambe le parti e studia $V = |\mathbf{u}|_*^2 - |\mathbf{v}|_*^2$ per $\mathbf{y} = \mathbf{u} + \mathbf{v}$.
:::

::: exercise exr:lzn-sinks-conjugate {level=3}
Sia $B = \begin{pmatrix} -1 & -4 \\ 4 & -1 \end{pmatrix}$ e sia $R(\theta)$ la rotazione di angolo $\theta$.

1. Dimostra che $e^{tB} = e^{-t} R(4t)$.
2. Dimostra che $\mathbf{h}(\mathbf{y}) = R(-4 \ln |\mathbf{y}|) \mathbf{y}$ per $\mathbf{y} \ne \mathbf{0}$, $\mathbf{h}(\mathbf{0}) = \mathbf{0}$, è un omeomorfismo di $\mathbb{R}^2$ con $\mathbf{h}(e^{-t}\mathbf{y}) = e^{tB} \mathbf{h}(\mathbf{y})$. Quindi il nodo stabile $\mathbf{y}' = -\mathbf{y}$ e il fuoco stabile $\mathbf{y}' = B\mathbf{y}$ sono topologicamente coniugati.
3. Dimostra che $\mathbf{h}$ non è differenziabile in $\mathbf{0}$.
:::

::: exercise exr:lzn-unstable-manifold {level=3}
Considera $x' = -x + y^2$, $y' = y$.

1. Trova l'insieme instabile e l'insieme stabile dell'origine.
2. Inverti il tempo e scambia i nomi di $x$ e $y$. Dimostra che il nuovo sistema ha la forma @eq:lzn-planar-saddle e che il suo insieme stabile è l'insieme instabile del precedente con le coordinate scambiate. Perché la @prop:lzn-planar-saddle non si applica direttamente, e quale taglio la rende applicabile?
3. Trova una coniugazione liscia con la linearizzazione.
:::

::: exercise exr:lzn-hartman-paper {level=4 source=hartman1960}
L'articolo di Hartman [@hartman1960] dimostra il teorema che ora porta il suo nome insieme a quello di Grobman. Prima dimostra un lemma sulle applicazioni $\mathbf{x} \mapsto A\mathbf{x} + \mathbf{F}(\mathbf{x})$ di $\mathbb{R}^n$, con una matrice $A$ priva di autovalori di modulo $1$ e una perturbazione $\mathbf{F}$ con costante di Lipschitz piccola, e poi passa alle equazioni differenziali.

1. Leggi il lemma ed elenca le sue ipotesi su $A$ e $\mathbf{F}$. Dimostra che se $\mathbf{y}' = A\mathbf{y}$ è iperbolico, allora $e^{A}$ non ha autovalori di modulo $1$.
2. Spiega come un taglio come quello della @sec:lzn-stable-manifold trasforma l'applicazione al tempo $1$ di $\mathbf{x}' = A\mathbf{x} + \mathbf{r}(\mathbf{x})$ in un'applicazione alla quale si applica il lemma.
3. Sia $\varphi_t$ un flusso su $\mathbb{R}^n$ e sia $\mathbf{h}$ un omeomorfismo tale che $\mathbf{h} \circ \varphi_1 = e^{A} \circ \mathbf{h}$. Dimostra che $\mathbf{H}(\mathbf{x}) = \int_0^1 e^{-sA} \mathbf{h}(\varphi_s(\mathbf{x})) \, ds$ soddisfa $\mathbf{H} \circ \varphi_t = e^{tA} \circ \mathbf{H}$ per ogni $t$. Se la coniugazione della forma $I + \mathbf{u}$ con $\mathbf{u}$ continua e limitata è unica, dimostra che $\mathbf{H} = \mathbf{h}$.
4. La coniugazione dell'@eq:lzn-quadratic-saddle con la sua linearizzazione è liscia, quella dell'@exr:lzn-sinks-conjugate no. Si può sostituire quest'ultima con una coniugazione liscia?
:::

::: exercise exr:lzn-kermack-paper {level=4 source=kermack1927}
Kermack e McKendrick [@kermack1927] indicano con $x$, $y$ e $z$ il numero di suscettibili, infetti e rimossi, con tasso di infezione $\kappa$ e tasso di rimozione $l$.

1. Trova le loro equazioni per $\frac{dx}{dt}$, $\frac{dy}{dt}$ e $\frac{dz}{dt}$ nel caso di tassi costanti e mettile in relazione con l'@eq:lzn-sir. Qual è la loro densità di soglia, nella notazione $\rho$ dell'@ex:lzn-sir?
2. Gli autori mostrano che se la densità iniziale supera la soglia di una piccola quantità $n$, l'epidemia la riduce a circa la stessa quantità sotto la soglia. Deduci questo dall'equazione per $S_\infty$ nell'@exr:lzn-sir-threshold, per $I_0 \to 0$ e $n = S_0 - \rho$ piccolo.
3. Descrivono i decessi settimanali della peste di Bombay del 1905-06 con $\frac{dz}{dt} = 890 \operatorname{sech}^2(0.2 t - 3.4)$. Calcola il numero totale di decessi previsto a partire da $t = 0$.
:::
