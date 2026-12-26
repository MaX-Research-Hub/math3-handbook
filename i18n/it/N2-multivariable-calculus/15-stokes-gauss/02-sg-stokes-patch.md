---
title: Il teorema di Stokes per un pezzo di superficie
source: content/N2-multivariable-calculus/15-stokes-gauss/02-sg-stokes-patch.md
source_hash: "d0fb4424"
translator: agent
reviewed_by: ""
---

Sia $R = [a, b] \times [c, d]$ un rettangolo nel piano $uv$ e sia $\mathbf{r}$ un'applicazione che manda $R$ nello spazio. Il bordo positivamente orientato $\partial R$ della @def:positively-oriented-boundary percorre uno dopo l'altro i quattro lati di $R$. La sua immagine è una curva chiusa nello spazio,
$$ \mathbf{r}(\partial R) : \quad \text{le quattro curve } \mathbf{r}(u, c), \ \mathbf{r}(b, v), \ \mathbf{r}(u, d), \ \mathbf{r}(a, v) , $$
con $u$ crescente sulla prima, $v$ crescente sulla seconda, $u$ decrescente sulla terza e $v$ decrescente sulla quarta. La chiamiamo [curva di bordo]{.idx} del pezzo di superficie. La @fig:sg-stokes-patch mostra un pezzo di superficie, la sua curva di bordo e la sua normale $\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$. Se cammini lungo la curva di bordo con la testa nella direzione di $\mathbf{N}$, la superficie è alla tua sinistra. Questa è la [regola della mano destra]{.idx}: quando le dita della tua mano destra si curvano lungo la curva di bordo, il pollice punta nella direzione di $\mathbf{N}$.

::: figure fig:sg-stokes-patch {fig=n2-stokes-patch width=0.95}
(a) Il rettangolo $R = [0, 1] \times [0, 1]$ e il suo bordo positivamente orientato. (b) La sua immagine tramite l'applicazione $\mathbf{r}(u, v) = (u, v, 0.3 + 0.4 \sin(2.5u) \cos(2v))$, la curva di bordo $\mathbf{r}(\partial R)$ con le frecce che vengono da $\partial R$, e la normale $\mathbf{N} = \mathbf{r}_u \times \mathbf{r}_v$ nel punto $\mathbf{r}(0.5, 0.5)$. Le orientazioni coincidono per la regola della mano destra.
:::

## Il teorema

::: lemma lem:sg-curl-antisymmetric (Il rotore e la derivata)
Sia $\mathbf{F}$ di classe $C^1$ su un aperto $U \subseteq \mathbb{R}^3$, sia $J = D\mathbf{F}(\mathbf{x})$ la sua matrice jacobiana in un punto $\mathbf{x}$ di $U$ e sia $\mathbf{c} = \operatorname{curl} \mathbf{F}(\mathbf{x})$. Allora per tutti i vettori $\mathbf{w}$, $\mathbf{v}$ e $\mathbf{u}$ di $\mathbb{R}^3$,
$$ (J - J^{\mathsf{T}}) \mathbf{w} = \mathbf{c} \times \mathbf{w} , \qquad \mathbf{v} \cdot J \mathbf{u} - \mathbf{u} \cdot J \mathbf{v} = \mathbf{c} \cdot (\mathbf{u} \times \mathbf{v}) . $$
:::

::: proof
La matrice $J$ ha l'elemento $\partial F_i / \partial x_j$ nella riga $i$ e nella colonna $j$. La prima coordinata di $(J - J^{\mathsf{T}}) \mathbf{w}$ è
$$ (P_y - Q_x) w_2 + (P_z - R_x) w_3 = c_2 w_3 - c_3 w_2 , $$
cioè la prima coordinata di $\mathbf{c} \times \mathbf{w}$. Le altre due coordinate si ottengono con lo stesso calcolo spostando le lettere in modo ciclico. Per la seconda formula, $\mathbf{v} \cdot J\mathbf{u} - \mathbf{u} \cdot J\mathbf{v} = \mathbf{v} \cdot J\mathbf{u} - \mathbf{v} \cdot J^{\mathsf{T}}\mathbf{u} = \mathbf{v} \cdot (\mathbf{c} \times \mathbf{u})$. Per la regola del prodotto misto di A1 (@prop:triple-product) questo è $\mathbf{c} \cdot (\mathbf{u} \times \mathbf{v})$.
:::

::: lean lem:sg-curl-antisymmetric
:::

::: theorem thm:stokes-patch (Teorema di Stokes per un pezzo di superficie) {lean="none: the proof needs the line integral pulled back to the rectangle and the symmetry of the second derivatives of r, and it is long"}
Sia $R = [a, b] \times [c, d]$ e sia $\mathbf{r}$ un'applicazione di classe $C^2$ da un aperto che contiene $R$ a $\mathbb{R}^3$. Sia $\mathbf{F}$ un campo vettoriale di classe $C^1$ su un aperto $U$ che contiene $\mathbf{r}(R)$. Allora
$$ \oint_{\mathbf{r}(\partial R)} \mathbf{F} \cdot d\mathbf{r} = \iint_R \operatorname{curl} \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \big( \mathbf{r}_u \times \mathbf{r}_v \big) \, du \, dv . $$ {#eq:sg-stokes-patch}
Se $\mathbf{r}$ è una parametrizzazione regolare su $R$ con immagine $S$, il secondo membro è il flusso $\iint_S \operatorname{curl} \mathbf{F} \cdot d\mathbf{S}$ della @def:flux-integral.
:::

La formula dell'@eq:sg-stokes-patch è il **teorema di Stokes**. La dimostrazione riporta l'integrale di linea al rettangolo, applica lì il teorema di Green e calcola il rotore scalare che compare con la regola della catena.

::: proof
Definiamo due funzioni su un aperto che contiene $R$:
$$ p(u, v) = \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \mathbf{r}_u(u, v) , \qquad q(u, v) = \mathbf{F}\big( \mathbf{r}(u, v) \big) \cdot \mathbf{r}_v(u, v) . $$
Sono di classe $C^1$, perché $\mathbf{F}$ è di classe $C^1$ e $\mathbf{r}$ è di classe $C^2$.

Per prima cosa riportiamo l'integrale di linea al rettangolo. Sia $t \mapsto (u(t), v(t))$ un cammino lungo un lato di $\partial R$. La sua immagine $t \mapsto \mathbf{r}(u(t), v(t))$ ha velocità $\mathbf{r}_u u' + \mathbf{r}_v v'$ per la regola della catena (@thm:chain-rule-rn). Quindi
$$ \mathbf{F}(\mathbf{r}) \cdot \frac{d}{dt} \mathbf{r}\big( u(t), v(t) \big) = p \, u' + q \, v' , $$
e l'integrale di linea di $\mathbf{F}$ lungo l'immagine del lato coincide con l'integrale di linea del campo piano $(p, q)$ lungo il lato. Sommando i quattro lati si ottiene
$$ \oint_{\mathbf{r}(\partial R)} \mathbf{F} \cdot d\mathbf{r} = \int_{\partial R} p \, du + q \, dv . $$

Poi il teorema di Green per il rettangolo (@thm:green-rectangle) trasforma questo in $\iint_R (q_u - p_v) \, du \, dv$. Calcoliamo l'integrando. Scriviamo $J = D\mathbf{F}(\mathbf{r}(u, v))$. Per la regola della catena e la regola del prodotto per il prodotto scalare,
$$ q_u = J\mathbf{r}_u \cdot \mathbf{r}_v + \mathbf{F}(\mathbf{r}) \cdot \mathbf{r}_{vu} , \qquad p_v = J\mathbf{r}_v \cdot \mathbf{r}_u + \mathbf{F}(\mathbf{r}) \cdot \mathbf{r}_{uv} . $$
L'applicazione $\mathbf{r}$ è di classe $C^2$, quindi $\mathbf{r}_{uv} = \mathbf{r}_{vu}$ per il teorema di Schwarz (@thm:schwarz), e i secondi termini si annullano a vicenda. Per il @lem:sg-curl-antisymmetric con $\mathbf{u} = \mathbf{r}_u$ e $\mathbf{v} = \mathbf{r}_v$,
$$ q_u - p_v = \mathbf{r}_v \cdot J\mathbf{r}_u - \mathbf{r}_u \cdot J\mathbf{r}_v = \operatorname{curl} \mathbf{F}(\mathbf{r}) \cdot (\mathbf{r}_u \times \mathbf{r}_v) . $$
Questo è l'integrando dell'@eq:sg-stokes-patch. L'ultima frase del teorema è la @def:flux-integral con $D = R$.
:::

Il teorema non richiede che $\mathbf{r}$ sia iniettiva, né che $\mathbf{N} \ne \mathbf{0}$. Questo lo rende utile per superfici come dischi ed emisferi, le cui applicazioni naturali su un rettangolo non sono iniettive sul bordo. Quando un lato di $R$ viene mandato in un solo punto, la sua immagine contribuisce con 0 all'integrale di linea. Quando due lati vengono mandati sulla stessa curva in versi opposti, i loro contributi si annullano a vicenda. In entrambi i casi la curva di bordo si riduce al bordo che vediamo.

::: example ex:sg-stokes-paraboloid (Un paraboloide)
Sia $\mathbf{F} = (z, x, y)$ e sia $S$ la parte del paraboloide $z = 1 - x^2 - y^2$ sopra il piano $xy$. Usiamo l'applicazione $\mathbf{r}(s, \theta) = (s \cos\theta, \ s \sin\theta, \ 1 - s^2)$ su $R = [0, 1] \times [0, 2\pi]$. Il lato $s = 0$ va nel punto più alto $(0, 0, 1)$. I lati $\theta = 0$ e $\theta = 2\pi$ vanno sulla stessa curva in versi opposti. Il lato $s = 1$ va sulla circonferenza unitaria nel piano $xy$, in senso antiorario. Quindi l'integrale di linea è la circolazione attorno alla circonferenza unitaria. Con $\mathbf{r} = (\cos\theta, \sin\theta, 0)$ si ottiene $\mathbf{F} = (0, \cos\theta, \sin\theta)$ e
$$ \oint \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} (0, \cos\theta, \sin\theta) \cdot (-\sin\theta, \cos\theta, 0) \, d\theta = \int_0^{2\pi} \cos^2\theta \, d\theta = \pi . $$
Dall'altra parte, $\operatorname{curl} \mathbf{F} = (1 - 0, \ 1 - 0, \ 1 - 0) = (1, 1, 1)$ e
$$ \mathbf{r}_s \times \mathbf{r}_\theta = (\cos\theta, \sin\theta, -2s) \times (-s \sin\theta, s \cos\theta, 0) = (2s^2 \cos\theta, \ 2s^2 \sin\theta, \ s) . $$
I termini con $\cos\theta$ e $\sin\theta$ hanno integrale nullo su $[0, 2\pi]$, quindi il flusso è $\int_0^{2\pi} \int_0^1 s \, ds \, d\theta = \pi$. I due membri coincidono. La normale ha terza coordinata positiva, quindi punta verso l'alto, e la circonferenza è percorsa in senso antiorario vista dall'alto, come dice la regola della mano destra.
:::

## Il significato del rotore

Ora possiamo dimostrare l'@eq:sg-curl-limit. Sia $\mathbf{n}$ un versore e scegliamo i versori $\mathbf{a}$ e $\mathbf{b}$ in modo che $\mathbf{a}$, $\mathbf{b}$, $\mathbf{n}$ siano ortonormali e $\mathbf{a} \times \mathbf{b} = \mathbf{n}$. Il disco $D_\rho$ di raggio $\rho$ attorno a $\mathbf{p}$ nel piano ortogonale a $\mathbf{n}$ è l'immagine di $[0, \rho] \times [0, 2\pi]$ tramite
$$ \mathbf{r}(s, \theta) = \mathbf{p} + s \cos\theta \, \mathbf{a} + s \sin\theta \, \mathbf{b} . $$

::: proposition prop:sg-curl-circulation (Il rotore come densità di circolazione) {lean="none: the proof needs Stokes's theorem for a patch, which this library has not stated yet"}
Sia $\mathbf{F}$ di classe $C^1$ su un aperto $U$ che contiene il punto $\mathbf{p}$, e siano $\mathbf{n}$, $D_\rho$ e $\mathbf{r}$ come sopra. Sia $C_\rho$ la circonferenza di bordo di $D_\rho$, percorsa da $\theta \mapsto \mathbf{r}(\rho, \theta)$. Allora vale l'@eq:sg-curl-limit.
:::

::: proof
Qui $\mathbf{r}_s \times \mathbf{r}_\theta = (\cos\theta \, \mathbf{a} + \sin\theta \, \mathbf{b}) \times s(-\sin\theta \, \mathbf{a} + \cos\theta \, \mathbf{b}) = s (\cos^2\theta + \sin^2\theta) \, \mathbf{a} \times \mathbf{b} = s \, \mathbf{n}$. Come nell'@ex:sg-stokes-paraboloid, la curva di bordo di $\mathbf{r}$ si riduce a $C_\rho$. Quindi il @thm:stokes-patch dà
$$ \oint_{C_\rho} \mathbf{F} \cdot d\mathbf{r} = \int_0^{2\pi} \int_0^\rho g\big( \mathbf{r}(s, \theta) \big) \, s \, ds \, d\theta , \qquad g = \mathbf{n} \cdot \operatorname{curl} \mathbf{F} . $$
Sia $\varepsilon > 0$. La funzione $g$ è continua, quindi $\lvert g(\mathbf{x}) - g(\mathbf{p}) \rvert < \varepsilon$ su $D_\rho$ quando $\rho$ è piccolo. L'integrale di $s$ su $[0, \rho] \times [0, 2\pi]$ è $\pi \rho^2$. Quindi il secondo membro differisce da $\pi \rho^2 g(\mathbf{p})$ al più di $\pi \rho^2 \varepsilon$, e dividendo per $\pi \rho^2$ si ottiene il limite.
:::

::: check chk:sg-stokes-patch
1. Verifica il @thm:stokes-patch per $\mathbf{F} = (-y, x, 0)$ e l'emisfero superiore della sfera unitaria, con l'applicazione $\mathbf{r}(\varphi, \theta)$ delle coordinate sferiche su $[0, \pi/2] \times [0, 2\pi]$. Quali lati del rettangolo contribuiscono all'integrale di linea?
2. Sia $\mathbf{r}(u, v) = (v, u, 0)$ su $[0, 1]^2$. Calcola $\mathbf{r}_u \times \mathbf{r}_v$ e il verso della curva di bordo. Controlla la regola della mano destra.
:::
