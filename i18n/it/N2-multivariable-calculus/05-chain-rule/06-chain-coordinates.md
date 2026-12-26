---
title: Coordinate polari, cilindriche e sferiche
source: content/N2-multivariable-calculus/05-chain-rule/06-chain-coordinates.md
source_hash: "32ef2620"
translator: agent
reviewed_by: ""
---

Uno schermo radar dà la posizione di un aereo mediante la distanza $r$ e l'azimut $\theta$, non mediante $x$ e $y$. Le due descrizioni sono collegate da un'applicazione, e la regola della catena trasforma le derivate in una descrizione nelle derivate nell'altra.

::: definition def:polar-map (Coordinate polari)
L'applicazione polare è $\mathbf{P} \colon (0, \infty) \times \mathbb{R} \to \mathbb{R}^2$,
$$ \mathbf{P}(r, \theta) = (r \cos\theta, \ r \sin\theta) . $$
I numeri $r$ e $\theta$ con $(x, y) = \mathbf{P}(r, \theta)$ sono le **coordinate polari** del punto $(x, y)$.
:::

::: lean def:polar-map
:::

Ogni punto diverso dall'origine ha coordinate polari $r = \sqrt{x^2 + y^2}$ e un angolo $\theta$, unico a meno di un multiplo di $2\pi$. Sulla striscia $(0, \infty) \times (-\pi, \pi)$ l'applicazione $\mathbf{P}$ è una biiezione sul piano privato della semiretta $\{(x, 0) : x \le 0\}$. La sua matrice jacobiana e il suo determinante sono
$$ J_{\mathbf{P}}(r, \theta) = \begin{bmatrix} \cos\theta & -r \sin\theta \\ \sin\theta & r \cos\theta \end{bmatrix}, \qquad \det J_{\mathbf{P}}(r, \theta) = r \cos^2\theta + r \sin^2\theta = r . $$ {#eq:chain-polar-jacobian}
Le colonne sono le velocità delle curve coordinate: la prima colonna, $(\cos\theta, \sin\theta)$, è il versore lungo la semiretta, e la seconda, $r(-\sin\theta, \cos\theta)$, è la velocità lungo la circonferenza di raggio $r$. Le due colonne sono ortogonali, di lunghezze 1 e $r$. Quindi $\mathbf{P}$ trasforma un piccolo rettangolo con lati $\Delta r$ e $\Delta\theta$ in un pezzo di corona circolare che è vicino a un rettangolo con lati $\Delta r$ e $r \, \Delta\theta$. La sua area è circa $r \, \Delta r \, \Delta\theta$, come mostra la @fig:chain-polar-grid. Il Capitolo 11 costruisce il cambio di variabili negli integrali doppi da questo fattore $r$.

::: figure fig:chain-polar-grid {fig=n2-polar-grid width=0.95}
L'applicazione polare. (a) Una griglia del rettangolo $0.5 \le r \le 2$, $0 \le \theta \le \pi/2$ nel piano $(r, \theta)$, con una cella piccola in ombra. (b) La sua immagine mediante $\mathbf{P}$: semirette e quarti di circonferenza. La cella in ombra va in un pezzo di corona circolare con lati $\Delta r$ e circa $r \, \Delta\theta$, quindi le celle lontane dall'origine hanno immagini più grandi. Il fattore è $\det J_{\mathbf{P}} = r$.
:::

## Derivate in coordinate polari

Sia $u(x, y)$ differenziabile e sia $v(r, \theta) = u(r\cos\theta, r\sin\theta)$ la stessa funzione in coordinate polari. Per l'@eq:chain-classical,
$$ \frac{\partial v}{\partial r} = \cos\theta \, \frac{\partial u}{\partial x} + \sin\theta \, \frac{\partial u}{\partial y}, \qquad \frac{\partial v}{\partial \theta} = -r\sin\theta \, \frac{\partial u}{\partial x} + r\cos\theta \, \frac{\partial u}{\partial y} . $$ {#eq:chain-polar-partials}
In forma matriciale, ciò è $\begin{bmatrix} v_r & v_\theta \end{bmatrix} = \begin{bmatrix} u_x & u_y \end{bmatrix} J_{\mathbf{P}}$. La prima formula dice che $\partial v / \partial r$ è la derivata di $u$ nella direzione unitaria $(\cos\theta, \sin\theta)$ lungo la semiretta. La seconda dice che $\frac{1}{r} \partial v / \partial \theta$ è la derivata di $u$ nella direzione unitaria ortogonale $(-\sin\theta, \cos\theta)$. Questi due versori formano una base ortonormale, quindi i quadrati delle due componenti di $\nabla u$ danno come somma il quadrato della sua lunghezza:
$$ \lVert \nabla u \rVert^2 = \Big( \frac{\partial v}{\partial r} \Big)^2 + \frac{1}{r^2} \Big( \frac{\partial v}{\partial \theta} \Big)^2 . $$ {#eq:chain-polar-gradient}
Per $u = x^2 + y^2$ si ottiene $v = r^2$, $v_r = 2r$, $v_\theta = 0$, e $\lVert \nabla u \rVert^2 = 4r^2 = 4(x^2 + y^2)$, come conferma il calcolo diretto. Per $u = y/x$ con $x > 0$ si ottiene $v = \tan\theta$, che dipende solo da $\theta$, e $\lVert \nabla u \rVert^2 = \sec^4\theta / r^2$.

## Coordinate cilindriche

Nello spazio, si mantiene $z$ e si usano le coordinate polari nel piano $(x, y)$. L'applicazione cilindrica è
$$ \mathbf{C}(r, \theta, z) = (r\cos\theta, \ r\sin\theta, \ z), \qquad J_{\mathbf{C}} = \begin{bmatrix} \cos\theta & -r\sin\theta & 0 \\ \sin\theta & r\cos\theta & 0 \\ 0 & 0 & 1 \end{bmatrix}, \qquad \det J_{\mathbf{C}} = r . $$ {#eq:chain-cylindrical}
I numeri $(r, \theta, z)$ sono le **coordinate cilindriche** del punto. Gli insiemi $r = \text{cost}$ sono cilindri attorno all'asse $z$, da cui il nome; vedi la @fig:chain-cylindrical-coordinates.

::: figure fig:chain-cylindrical-coordinates {fig=n2-cylindrical-coordinates width=0.6}
Coordinate cilindriche di un punto $\mathbf{p}$ nello spazio. Il punto sta sul cilindro di raggio $r$ attorno all'asse $z$, all'altezza $z$, e la sua proiezione nel piano $(x, y)$ ha l'angolo polare $\theta$.
:::

## Coordinate sferiche

Un punto della Terra è individuato dalla latitudine e dalla longitudine. In matematica si misura l'angolo dal polo nord invece che dall'equatore.

::: definition def:spherical-map (Coordinate sferiche)
L'applicazione sferica è $\mathbf{S} \colon (0, \infty) \times (0, \pi) \times \mathbb{R} \to \mathbb{R}^3$,
$$ \mathbf{S}(\rho, \varphi, \theta) = (\rho \sin\varphi \cos\theta, \ \rho \sin\varphi \sin\theta, \ \rho \cos\varphi) . $$
I numeri $(\rho, \varphi, \theta)$ sono le **coordinate sferiche** del punto $\mathbf{S}(\rho, \varphi, \theta)$: $\rho$ è la sua distanza dall'origine e $\varphi$ è il suo angolo rispetto all'asse $z$ positivo. L'angolo $\theta$ è l'angolo polare della sua proiezione nel piano $(x, y)$.
:::

::: lean def:spherical-map
:::

La @fig:chain-spherical-coordinates mostra le tre coordinate. I libri di fisica spesso scambiano i nomi $\varphi$ e $\theta$, quindi controlla la convenzione di ogni libro. La matrice jacobiana di $\mathbf{S}$ è
$$ J_{\mathbf{S}} = \begin{bmatrix} \sin\varphi\cos\theta & \rho\cos\varphi\cos\theta & -\rho\sin\varphi\sin\theta \\ \sin\varphi\sin\theta & \rho\cos\varphi\sin\theta & \rho\sin\varphi\cos\theta \\ \cos\varphi & -\rho\sin\varphi & 0 \end{bmatrix} . $$

::: figure fig:chain-spherical-coordinates {fig=n2-spherical-coordinates width=0.6}
Coordinate sferiche di un punto $\mathbf{p}$. Il segmento dall'origine a $\mathbf{p}$ ha lunghezza $\rho$ e forma l'angolo $\varphi$ con l'asse $z$. La sua proiezione nel piano $(x, y)$ ha lunghezza $\rho\sin\varphi$ e angolo polare $\theta$, e l'altezza di $\mathbf{p}$ è $\rho\cos\varphi$.
:::

Potremmo sviluppare il determinante di $J_{\mathbf{S}}$ rispetto all'ultima riga. La regola della catena dà un modo più breve. Il punto $\mathbf{S}(\rho, \varphi, \theta)$ ha coordinate cilindriche $r = \rho\sin\varphi$, lo stesso $\theta$, e $z = \rho\cos\varphi$. Quindi $\mathbf{S} = \mathbf{C} \circ \mathbf{Q}$, dove $\mathbf{Q}(\rho, \varphi, \theta) = (\rho\sin\varphi, \ \theta, \ \rho\cos\varphi)$ nell'ordine $(r, \theta, z)$.

::: proposition prop:chain-spherical-determinant (Il determinante dell'applicazione sferica)
$\det J_{\mathbf{S}}(\rho, \varphi, \theta) = \rho^2 \sin\varphi$.
:::

::: proof
La matrice jacobiana di $\mathbf{Q}$ è
$$ J_{\mathbf{Q}} = \begin{bmatrix} \sin\varphi & \rho\cos\varphi & 0 \\ 0 & 0 & 1 \\ \cos\varphi & -\rho\sin\varphi & 0 \end{bmatrix} . $$
Sviluppiamo rispetto alla seconda riga: l'unico elemento non nullo è l'1 in seconda riga e terza colonna, con segno $(-1)^{2+3} = -1$, quindi
$$ \det J_{\mathbf{Q}} = -\det \begin{bmatrix} \sin\varphi & \rho\cos\varphi \\ \cos\varphi & -\rho\sin\varphi \end{bmatrix} = -(-\rho\sin^2\varphi - \rho\cos^2\varphi) = \rho . $$
Per l'@eq:chain-det e l'@eq:chain-cylindrical, $\det J_{\mathbf{S}} = \det J_{\mathbf{C}}(\mathbf{Q}) \cdot \det J_{\mathbf{Q}} = \rho\sin\varphi \cdot \rho$.
:::

::: lean prop:chain-spherical-determinant
:::

Il fattore $\rho^2\sin\varphi$ si può vedere in una figura. Una piccola scatola con lati $\Delta\rho$, $\Delta\varphi$ e $\Delta\theta$ va in un pezzo di guscio sferico con lati circa $\Delta\rho$, $\rho\,\Delta\varphi$ lungo un meridiano, e $\rho\sin\varphi\,\Delta\theta$ lungo un parallelo. Quella circonferenza ha raggio $\rho\sin\varphi$. Il prodotto dei tre lati è $\rho^2\sin\varphi \, \Delta\rho \, \Delta\varphi \, \Delta\theta$.

::: check chk:chain-coordinates
1. Trova le coordinate polari di $(-1, \sqrt 3)$ e le coordinate sferiche di $(0, 1, 1)$.
2. Sia $u(x, y) = x$. Trova $v(r, \theta)$ e verifica l'@eq:chain-polar-gradient.
:::
