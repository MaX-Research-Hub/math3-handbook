---
title: Esercizi
source: content/N2-multivariable-calculus/08-inverse-implicit/exercises.md
source_hash: "ff2cb6e5"
translator: agent
reviewed_by: ""
---

::: exercise exr:inv-exp-map {level=1}
Sia $\mathbf{f}(x, y) = (e^x \cos y, \ e^x \sin y)$, l'esponenziale complesso $z \mapsto e^z$ scritto in coordinate reali.

1. Calcola $D\mathbf{f}(x, y)$ e dimostra che $\det D\mathbf{f}(x, y) = e^{2x}$, quindi $\mathbf{f}$ è un diffeomorfismo locale in ogni punto del piano.
2. Dimostra che $\mathbf{f}$ non è iniettiva su $\mathbb{R}^2$.
3. Sia $\mathbf{g}$ l'inversa locale di $\mathbf{f}$ vicino a $\mathbf{f}(0, \pi/2) = (0, 1)$ con $\mathbf{g}(0, 1) = (0, \pi/2)$. Trova $D\mathbf{g}(0, 1)$.
:::

::: exercise exr:inv-implicit-apply {level=1}
Per ciascuna equazione e punto, stabilisci se il teorema delle funzioni implicite definisce $y$ come funzione $\varphi$ di classe $C^1$ di $x$ vicino al punto. In caso affermativo, trova $\varphi'$ nel punto.

1. $x^3 + y^3 - 3xy = 0$ in $(\tfrac32, \tfrac32)$.
2. $x^3 + y^3 - 3xy = 0$ in $(0, 0)$.
3. $x e^y + y = 0$ in $(0, 0)$.
:::

::: exercise exr:inv-regular-values {level=1}
Sia $F(x, y) = x^2 - y^2$.

1. Trova i punti critici e i valori critici di $F$. Quali valori sono regolari?
2. Disegna gli insiemi di livello $F = 1$, $F = 0$ e $F = -1$. Quale di essi è una curva liscia in ogni suo punto?
3. Trova lo spazio tangente all'insieme di livello $F = 1$ in $(\sqrt2, 1)$.
:::

::: exercise exr:inv-contraction-practice {level=1}
Sia $\mathbf{g}(x, y) = \big(\tfrac14(1 + \cos y), \ \tfrac14 \sin x + \tfrac12\big)$.

1. Dimostra che $\lVert D\mathbf{g}(x, y) \rVert \le \tfrac14$ in ogni punto, quindi $\mathbf{g}$ è una contrazione di $\mathbb{R}^2$.
2. Calcola $\mathbf{x}_1$ e $\mathbf{x}_2$ a partire da $\mathbf{x}_0 = (0, 0)$.
3. Quante iterazioni richiede l'@eq:inv-contraction-error per un errore inferiore a $10^{-6}$?
:::

::: exercise exr:inv-newton-one-step {level=1}
Per il sistema $x^2 + y^2 = 4$, $xy = 1$ dell'@ex:inv-newton-circle:

1. Esegui un passo del metodo di Newton partendo da $(2, 0)$.
2. Spiega perché il metodo di Newton non può partire da $(1, 1)$. Come si intersecano le circonferenze $x^2 + y^2 = r^2$ e le iperboli $xy = c$ sulla retta $y = x$?
:::

::: exercise exr:inv-second-derivative {level=2}
Sia $F$ di classe $C^2$, con $F(a, b) = 0$ e $F_y(a, b) \ne 0$, e sia $\varphi$ la funzione implicita del @thm:implicit-function-two-variables.

1. Dimostra che $\varphi$ è di classe $C^2$, e che
$$ \varphi'' = -\frac{F_{xx} F_y^2 - 2F_{xy} F_x F_y + F_{yy} F_x^2}{F_y^3} , $$
con le derivate parziali valutate in $(x, \varphi(x))$.
2. Verifica la formula per la circonferenza $x^2 + y^2 = 1$ in $(0.6, 0.8)$.
:::

::: exercise exr:inv-not-c1 {level=2}
Sia $f(x) = x + 2x^2 \sin(1/x)$ per $x \ne 0$ e $f(0) = 0$.

1. Dimostra che $f$ è derivabile su $\mathbb{R}$ e che $f'(0) = 1$.
2. Dimostra che $f'(1/(2\pi k)) = -1$ e $f'(1/((2k + 1)\pi)) = 3$ per ogni intero positivo $k$.
3. Dimostra che $f$ non è iniettiva su alcun intervallo $(-\delta, \delta)$. Quale ipotesi del @thm:inverse-function non è soddisfatta?
:::

::: exercise exr:inv-polar-inverse {level=2}
Sia $\mathbf{P}(r, \theta) = (r\cos\theta, r\sin\theta)$ l'applicazione polare (@def:polar-map).

1. Usa la @prop:inverse-derivative-rn per trovare le derivate parziali di $r$ e $\theta$ rispetto a $x$ e $y$, in termini di $x$, $y$ e $r$.
2. Verifica $\partial r/\partial x$ derivando $r = \sqrt{x^2 + y^2}$.
3. Dimostra che $\partial \theta / \partial x$ non è $1/(\partial x / \partial \theta)$, e spiega perché.
:::

::: exercise exr:inv-space-curve {level=2}
Le superfici $x^2 + y^2 + z^2 = 3$ e $x^2 - y^2 + z = 1$ si intersecano in una curva passante per $(1, 1, 1)$.

1. Dimostra che $(1, 1, 1)$ è un punto regolare di $\mathbf{F}(x, y, z) = (x^2 + y^2 + z^2, \ x^2 - y^2 + z)$.
2. Trova la retta tangente alla curva in $(1, 1, 1)$.
3. Quali variabili possono fare da parametro della curva vicino a $(1, 1, 1)$? Trova $dy/dx$ e $dz/dx$ in quel punto.
:::

::: exercise exr:inv-one-variable {level=2}
Sia $f \colon \mathbb{R} \to \mathbb{R}$ di classe $C^1$ con $f'(x) \ne 0$ per ogni $x$. Dimostra che $f$ è iniettiva, che $f(\mathbb{R})$ è un intervallo aperto $J$, e che $f$ è un diffeomorfismo di $\mathbb{R}$ su $J$. Confronta con l'@exr:inv-exp-map: perché il ragionamento non funziona nel piano?
:::

::: exercise exr:inv-cusp {level=2}
Sia $\mathbf{f}(x, y) = (x, \ y^3 + xy)$.

1. Trova l'insieme dove $\det D\mathbf{f} = 0$. Disegnalo.
2. Per $t > 0$, trova tre punti con immagine $(-t^2, 0)$. Concludi che $\mathbf{f}$ non è iniettiva su alcun disco attorno all'origine.
3. Dimostra che $\mathbf{f}$ è iniettiva sul semipiano $x > 0$.
:::

::: exercise exr:inv-perturbation {level=2}
Sia $A$ una matrice invertibile $n \times n$, e sia $N$ una matrice $n \times n$ con $\lVert A^{-1} \rVert \, \lVert N - A \rVert \le \theta < 1$.

1. Dimostra che $N$ è invertibile e che $\lVert N^{-1} \rVert \le \lVert A^{-1} \rVert / (1 - \theta)$.
2. Dimostra che $\lVert N^{-1} - A^{-1} \rVert \le \lVert A^{-1} \rVert^2 \, \lVert N - A \rVert / (1 - \theta)$. Concludi che l'applicazione $M \mapsto M^{-1}$ è continua sulle matrici invertibili.
:::

::: exercise exr:inv-newton-compute {level=2}
Usa la funzione Go `Solve` della @sec:inv-newton, oppure un programma tuo, per il sistema
$$ x^2 + y^2 + z^2 = 6, \qquad x + y + z = 4, \qquad x = z^3 . $$

1. Esegui il metodo di Newton partendo da $(2, 2, 0)$ e da $(2, 1, 1)$. Dimostra che i due punti di partenza conducono a due soluzioni diverse, e verifica che $(1, 2, 1)$ è una di esse.
2. Stampa gli errori $e_k = \lVert \mathbf{x}_k - \mathbf{p} \rVert$, traccia $\log_{10} e_k$ in funzione di $k$, e verifica che verso la fine l'errore diventa circa il quadrato del precedente a ogni passo.
3. Spiega perché il punto di partenza $(1.5, 1.5, 1.5)$ non funziona.
:::

::: exercise exr:inv-from-implicit {level=3}
La @sec:inv-implicit deduce il teorema delle funzioni implicite dal teorema della funzione inversa. Dimostra il viceversa: deduci il @thm:inverse-function dal @thm:implicit-function. Sia $\mathbf{f} \colon U \to \mathbb{R}^n$ di classe $C^1$ con $D\mathbf{f}(\mathbf{a})$ invertibile, e applica il teorema delle funzioni implicite a $\mathbf{F}(\mathbf{y}, \mathbf{x}) = \mathbf{f}(\mathbf{x}) - \mathbf{y}$ su $\mathbb{R}^n \times U$, risolvendo rispetto a $\mathbf{x}$. Costruisci gli insiemi aperti $V$ e $W$ del teorema della funzione inversa, e dimostra che $\mathbf{f}$ manda $V$ in modo biunivoco su $W$ con inversa di classe $C^1$.
:::

::: exercise exr:inv-system-near {level=3}
Il sistema
$$ x + y + z + u^2 = 0, \qquad x - y + z + u + z^3 = 0 $$
è soddisfatto nell'origine di $\mathbb{R}^4$.

1. Dimostra che vicino all'origine il sistema definisce $x$ e $y$ come funzioni di classe $C^1$ di $(z, u)$, e trova le loro quattro derivate parziali nell'origine.
2. Usale per stimare la soluzione con $z = 0.1$ e $u = 0.2$, e confronta con la soluzione esatta.
3. Per quali coppie di variabili il teorema è applicabile nell'origine? Dimostra che il sistema non definisce $x$ e $z$ come funzioni di classe $C^1$ di $(y, u)$ vicino all'origine.
:::

::: exercise exr:inv-global-lipschitz {level=3}
Sia $\mathbf{g} \colon \mathbb{R}^n \to \mathbb{R}^n$ tale che $\lVert \mathbf{g}(\mathbf{x}) - \mathbf{g}(\mathbf{y}) \rVert \le L \lVert \mathbf{x} - \mathbf{y} \rVert$ con $L < 1$, e sia $\mathbf{f}(\mathbf{x}) = \mathbf{x} + \mathbf{g}(\mathbf{x})$.

1. Dimostra che $\mathbf{f}$ è una biiezione di $\mathbb{R}^n$ su $\mathbb{R}^n$, e che la sua inversa soddisfa $\lVert \mathbf{f}^{-1}(\mathbf{y}) - \mathbf{f}^{-1}(\mathbf{y}') \rVert \le \lVert \mathbf{y} - \mathbf{y}' \rVert/(1 - L)$.
2. Sia $\mathbf{g}$ inoltre di classe $C^1$. Dimostra che $\lVert D\mathbf{g}(\mathbf{x}) \rVert \le L$, e concludi che $\mathbf{f}$ è un diffeomorfismo di $\mathbb{R}^n$ su $\mathbb{R}^n$.
:::

::: exercise exr:inv-open-map {level=3}
Sia $U \subseteq \mathbb{R}^n$ aperto, e sia $\mathbf{F} \colon U \to \mathbb{R}^m$ di classe $C^1$ con $m \le n$. Supponi che ogni punto di $U$ sia un punto regolare di $\mathbf{F}$. Dimostra che $\mathbf{F}(O)$ è aperto per ogni insieme aperto $O \subseteq U$. Suggerimento: vicino a un punto, scrivi $\mathbf{F}$ come l'applicazione $\mathbf{G}$ della dimostrazione del @thm:implicit-function seguita da una proiezione.
:::

::: exercise exr:inv-kantorovich {level=4 source=ortega2000}
Questo esercizio dimostra il teorema di Kantorovich. A differenza del @thm:newton-rn, non suppone l'esistenza di una soluzione: verifica condizioni nel punto iniziale $\mathbf{x}_0$ e conclude che una soluzione esiste. Sia $U \subseteq \mathbb{R}^n$ aperto, sia $\mathbf{F} \colon U \to \mathbb{R}^n$ differenziabile, e sia $\mathbf{x}_0 \in U$ con $D\mathbf{F}(\mathbf{x}_0)$ invertibile. Siano $\beta$, $\gamma$ ed $\eta$ numeri positivi con
$$ \lVert D\mathbf{F}(\mathbf{x}_0)^{-1} \rVert \le \beta, \qquad \lVert D\mathbf{F}(\mathbf{x}_0)^{-1} \mathbf{F}(\mathbf{x}_0) \rVert \le \eta, \qquad K = \beta\gamma, \qquad h = K\eta \le \tfrac12 , $$
sia $t^* = (1 - \sqrt{1 - 2h})/K$, e supponi che la palla chiusa $\bar B = \bar B(\mathbf{x}_0, t^*)$ sia contenuta in $U$ e che $\lVert D\mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{y}) \rVert \le \gamma \lVert \mathbf{x} - \mathbf{y} \rVert$ su $\bar B$.

1. Dimostra che $\lVert \mathbf{F}(\mathbf{y}) - \mathbf{F}(\mathbf{x}) - D\mathbf{F}(\mathbf{x})(\mathbf{y} - \mathbf{x}) \rVert \le \tfrac{\gamma}{2} \lVert \mathbf{y} - \mathbf{x} \rVert^2$ per $\mathbf{x}, \mathbf{y}$ in $\bar B$. Suggerimento: per un versore $\mathbf{w}$, applica il teorema fondamentale del calcolo a $\psi(t) = \mathbf{w} \cdot \big(\mathbf{F}(\mathbf{x} + t(\mathbf{y} - \mathbf{x})) - t \, D\mathbf{F}(\mathbf{x})(\mathbf{y} - \mathbf{x})\big)$.
2. Sia $\mathbf{x} \in \bar B$ con $\lVert \mathbf{x} - \mathbf{x}_0 \rVert \le t < 1/K$. Dimostra che $D\mathbf{F}(\mathbf{x})$ è invertibile con $\lVert D\mathbf{F}(\mathbf{x})^{-1} \rVert \le \beta/(1 - Kt)$. Usa l'@exr:inv-perturbation.
3. Sia $p(t) = \tfrac{K}{2} t^2 - t + \eta$, la cui radice minore è $t^*$. Dimostra che il metodo di Newton per $p$ da $t_0 = 0$ produce una successione crescente $t_k < t^*$ che converge a $t^*$.
4. Dimostra per induzione che le iterate di Newton $\mathbf{x}_k$ per $\mathbf{F}$ sono ben definite e che $\lVert \mathbf{x}_{k+1} - \mathbf{x}_k \rVert \le t_{k+1} - t_k$ e $\lVert \mathbf{x}_k - \mathbf{x}_0 \rVert \le t_k$ per ogni $k$.
5. Concludi che le iterate convergono a un punto $\mathbf{p}$ di $\bar B$ con $\mathbf{F}(\mathbf{p}) = \mathbf{0}$.
:::
