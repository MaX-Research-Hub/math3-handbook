---
title: Esercizi
source: content/N4-ordinary-differential-equations/10-lyapunov/exercises.md
source_hash: "23ba5cf1"
translator: agent
reviewed_by: ""
---

::: exercise exr:lyap-scalar {level=1}
Per ciascuna equazione calcola $\dot V$ con $V = x^2$. Trova un intorno di $0$ su cui $V$ è una funzione di Ljapunov stretta, e indica che cosa dicono il @thm:lyap-asymptotic e la @prop:lyap-sublevel.

1. $x' = -x^3$.
2. $x' = -x + x^3$.
3. $x' = -\sin x$.
:::

::: exercise exr:lyap-vdot {level=1}
Calcola $\dot V$ con $V = x_1^2 + x_2^2$ lungo ciascun campo, e stabilisci che cosa dicono i teoremi delle sezioni 10.2 e 10.3 sull'origine.

1. $x_1' = -x_1 + x_2$, $x_2' = -x_1 - x_2$.
2. $x_1' = x_2$, $x_2' = -x_1$.
3. $x_1' = -x_1^3 + x_2$, $x_2' = -x_1 - x_2^3$.
:::

::: exercise exr:lyap-equation-practice {level=1}
Sia $A = \begin{pmatrix} -1 & 1 \\ 0 & -2 \end{pmatrix}$.

1. Risolvi $A^{\mathsf T} P + PA = -I$ per una matrice simmetrica $P$ confrontando gli elementi.
2. Verifica che $P$ sia definita positiva.
3. Calcola $\dot V$ con $V = \mathbf{x}^{\mathsf T} P \mathbf{x}$ lungo $\mathbf{x}' = A\mathbf{x}$, e verifica che sia uguale a $-\lVert \mathbf{x} \rVert^2$.
:::

::: exercise exr:lyap-gradient-check {level=1}
Un campo $(f_1, f_2)$ di classe $C^1$ su $\mathbb{R}^2$ è un campo gradiente esattamente quando $\partial f_1 / \partial x_2 = \partial f_2 / \partial x_1$.

1. Dimostra che $x_1' = -2 x_1 - x_2$, $x_2' = -x_1 - 2 x_2$ è un sistema gradiente, e trova $V$.
2. Dimostra che $x_1' = -x_1 + x_2$, $x_2' = -x_1 - x_2$ non è un sistema gradiente.
3. Trova un'hamiltoniana $H$ per il punto di sella $x_1' = x_1$, $x_2' = -x_2$. Perché la @prop:lyap-hamiltonian non rende stabile l'origine?
:::

::: exercise exr:lyap-cubic-friction {level=2}
Considera $x_1' = x_2$, $x_2' = -x_1 - x_2^3$ dall'@ex:lyap-center-cubic, con $V = x_1^2 + x_2^2$ e $\dot V = -2 x_2^4$.

1. Usa il @cor:lyap-lasalle-asymptotic per dimostrare che $\mathbf{0}$ è asintoticamente stabile.
2. Usa il @thm:lyap-lasalle con i dischi $V \le c$ per dimostrare che ogni soluzione tende a $\mathbf{0}$.
3. Fai lo stesso per $x_1' = x_2$, $x_2' = -x_1^3 - x_2$ con $V = \frac12 x_1^4 + x_2^2$.
:::

::: exercise exr:lyap-basin-open {level=2}
Sia $\mathbf{p}$ asintoticamente stabile, con ogni soluzione da $B_\eta$ che tende a $\mathbf{p}$.

1. Sia $\boldsymbol{\xi} \in \mathcal{A}(\mathbf{p})$. Dimostra che $\varphi_T(\boldsymbol{\xi}) \in B_\eta$ per un certo $T \ge 0$, e usa la @prop:dep-flow-continuous per dimostrare che un intorno di $\boldsymbol{\xi}$ appartiene a $\mathcal{A}(\mathbf{p})$.
2. Dimostra che $\mathcal{A}(\mathbf{p})$ è connesso per archi.
3. Dimostra che $\mathcal{A}(\mathbf{p})$ non è tutto $\mathbb{R}$ per $x' = x - x^3$ e $\mathbf{p} = 1$, e determinalo.
:::

::: exercise exr:lyap-exponential {level=2}
Nel contesto del @cor:lyap-linearization, siano $0 < \mu \le \nu$ l'autovalore minimo e quello massimo di $P$, così che $\mu \lVert \mathbf{y} \rVert^2 \le V \le \nu \lVert \mathbf{y} \rVert^2$.

1. Scegli $c > 0$ con $\{ V \le c \} \subseteq B_\rho$. Dimostra che una soluzione che parte da $\{ V \le c \}$ vi resta.
2. Usa $\dot V \le -\frac12 \lVert \mathbf{y} \rVert^2$ per dimostrare $V(\mathbf{x}(t)) \le V(\boldsymbol{\xi}) e^{-t / (2\nu)}$.
3. Deduci $\lVert \mathbf{x}(t) - \mathbf{p} \rVert \le \sqrt{\nu / \mu} \, \lVert \boldsymbol{\xi} - \mathbf{p} \rVert \, e^{-t / (4\nu)}$.
4. Calcola il tasso $1/(4\nu)$ per il pendolo dell'@ex:lyap-pendulum-quadratic, e confrontalo con la parte reale degli autovalori.
:::

::: exercise exr:lyap-pendulum-level {level=2}
Dimostra una parte del calcolo dell'@ex:lyap-pendulum-quadratic. Scrivi $\mathbf{f}(\mathbf{x}) = A\mathbf{x} + \mathbf{g}(\mathbf{x})$ con $\mathbf{g}(\mathbf{x}) = (0, x_1 - \sin x_1)$.

1. Mostra che $\dot V = -\lVert \mathbf{x} \rVert^2 + (x_1 + 4 x_2)(x_1 - \sin x_1)$.
2. Usa $|x_1 - \sin x_1| \le |x_1|^3 / 6$ per mostrare che $\dot V \le -\lVert \mathbf{x} \rVert^2 \big( 1 - \frac56 \lVert \mathbf{x} \rVert^2 \big)$.
3. L'autovalore minore di $P$ è circa $1.6096$. Dimostra che ogni ellisse $V \le c$ con $c < 1.93$ è contenuta nel bacino di attrazione di $\mathbf{0}$.
:::

::: exercise exr:lyap-circle-outside {level=2}
Completa l'@ex:lyap-lasalle-circle per un punto $\boldsymbol{\xi}$ con $r^2 = \xi_1^2 + \xi_2^2 \ge 2$.

1. Dimostra che $r^2$ non cresce lungo la soluzione e resta almeno $1$.
2. Sia $c = V(\boldsymbol{\xi})$. Dimostra che $\Omega = \{ V \le c \}$ è un disco chiuso, e determina $E$ e $M$ per esso.
3. Concludi che la soluzione tende alla circonferenza goniometrica.
:::

::: exercise exr:lyap-source {level=2}
Sia $\mathbf{p}$ un equilibrio, e supponiamo che ogni autovalore di $A = D\mathbf{f}(\mathbf{p})$ abbia parte reale positiva.

1. Applica il @thm:lyap-equation a $-A$ per trovare una matrice $P$ definita positiva con $A^{\mathsf T} P + PA = I$.
2. Come nella dimostrazione del @cor:lyap-linearization, mostra che $V = (\mathbf{x} - \mathbf{p})^{\mathsf T} P (\mathbf{x} - \mathbf{p})$ soddisfa $\dot V \ge \frac12 \lVert \mathbf{x} - \mathbf{p} \rVert^2$ in un intorno di $\mathbf{p}$.
3. Concludi con il @thm:lyap-chetaev che $\mathbf{p}$ è instabile.
4. Applica questo risultato all'origine dell'equazione di van der Pol $x_1' = x_2$, $x_2' = -x_1 + (1 - x_1^2) x_2$.
:::

::: exercise exr:lyap-compute {level=2 compute=true}
Il sistema di van der Pol invertito è $x_1' = -x_2$, $x_2' = x_1 + (x_1^2 - 1) x_2$. Usa il pacchetto Go `lyapunov` o i tuoi programmi.

1. Risolvi l'equazione di Ljapunov della linearizzazione in $\mathbf{0}$ con $Q = I$.
2. Trova il livello massimo $c$ tale che $\dot V < 0$ sulle ellissi $V = c'$ per $0 < c' < c$, e calcola l'area dell'ellisse $V \le c$.
3. Stima il bacino di attrazione di $\mathbf{0}$ con l'@alg:lyap-basin su una griglia di $121 \times 121$ punti in $[-3, 3]^2$, e stima la sua area.
4. Traccia i punti della griglia che vengono attratti. Com'è fatto il bordo del bacino?
:::

::: exercise exr:lyap-lean {level=2 lean=true}
Siano $x, y \colon \mathbb{R} \to \mathbb{R}$ soluzioni di $x' = -x$, $y' = -y$, date come `HasDerivAt x (-x t) t` e `HasDerivAt y (-y t) t` per ogni `t`. Dimostra in Lean che $V(t) = x(t)^2 + y(t)^2$ ha derivata $-2 V(t)$, e che $V$ è antitona, cioè non cresce.
:::

::: lean exr:lyap-lean
:::

::: exercise exr:lyap-basin-exact {level=3}
Considera il sistema @eq:lyap-basin-system, $x_1' = -x_1 + x_1^2 x_2$, $x_2' = -x_2$, dall'@ex:lyap-basin.

1. Sia $\xi_1 \ne 0$. Dimostra che $u = 1/x_1$ soddisfa $u' = u - \xi_2 e^{-t}$ finché $x_1 \ne 0$, e che $u(t) = C e^t + \frac12 \xi_2 e^{-t}$ con $C = 1/\xi_1 - \frac12 \xi_2$.
2. Dimostra che $x_1(t) \to 0$ quando $\xi_1 \xi_2 < 2$.
3. Sia $\xi_1 \xi_2 > 2$. Dimostra che $x_1$ esplode nell'istante $\frac12 \ln \frac{\xi_1 \xi_2}{\xi_1 \xi_2 - 2}$.
4. Sia $\xi_1 \xi_2 = 2$. Trova la soluzione, e dimostra che l'iperbole $x_1 x_2 = 2$ è composta da due orbite.
5. Concludi che $\mathcal{A}(\mathbf{0}) = \{ x_1 x_2 < 2 \}$, e verifica che la regione $\Omega_{c^*}$ dell'@ex:lyap-basin vi appartiene.
:::

::: exercise exr:lyap-sylvester {level=3}
Sia $L(P) = A^{\mathsf T} P + PA$ sulle matrici $n \times n$.

1. Per $A = \begin{pmatrix} 0 & 1 \\ -1 & 0 \end{pmatrix}$, calcola $L(P)$ per una matrice simmetrica $P$. Dimostra che $L(P) = 0$ esattamente per i multipli di $I$, e che $L(P) = -I$ non ha soluzione.
2. Sia $A^{\mathsf T} \mathbf{u} = \lambda \mathbf{u}$ e $A^{\mathsf T} \mathbf{w} = \mu \mathbf{w}$, con vettori complessi $\mathbf{u}, \mathbf{w} \ne \mathbf{0}$. Dimostra che $L(\mathbf{u} \mathbf{w}^{\mathsf T}) = (\lambda + \mu) \mathbf{u} \mathbf{w}^{\mathsf T}$.
3. Deduci che $L$ non è invertibile quando $A$ ha due autovalori con somma $0$, per esempio $\pm i\omega$ oppure $\pm 1$.
4. Sia $A$ diagonalizzabile. Dimostra che gli autovalori di $L$ sono le somme $\lambda_i + \lambda_j$ degli autovalori di $A$, e che $L$ è invertibile quando nessuna di queste somme è $0$.
:::

::: exercise exr:lyap-cubic-blowup {level=3}
Considera $x_1' = -x_2 + x_1^3$, $x_2' = x_1 + x_2^3$ dall'@ex:lyap-cubic-unstable, con $V = x_1^2 + x_2^2$ e $V(\boldsymbol{\xi}) = v_0 > 0$.

1. Dimostra che $V^2 \le 2(x_1^4 + x_2^4) \le 2V^2$, quindi $V^2 \le \dot V \le 2 V^2$ lungo le soluzioni.
2. Dimostra che $\frac{d}{dt} \frac{1}{V} \le -1$, e deduci che la soluzione non può esistere per $t \ge 1/v_0$.
3. Dimostra nello stesso modo che esiste per $0 \le t < 1/(2 v_0)$.
4. Concludi con il @thm:exu-blowup che $\lVert \mathbf{x}(t) \rVert \to \infty$ in un istante compreso tra $1/(2 v_0)$ e $1/v_0$.
:::

::: exercise exr:lyap-krasovskii {level=3}
Sia $\mathbf{f}$ di classe $C^1$ su $\mathbb{R}^n$ con $\mathbf{f}(\mathbf{0}) = \mathbf{0}$, e supponiamo che $D\mathbf{f}(\mathbf{x}) + D\mathbf{f}(\mathbf{x})^{\mathsf T} + I$ sia semidefinita negativa per ogni $\mathbf{x}$.

1. Dimostra che $\mathbf{x}^{\mathsf T} \mathbf{f}(\mathbf{x}) = \int_0^1 \mathbf{x}^{\mathsf T} D\mathbf{f}(s\mathbf{x}) \mathbf{x} \, ds \le -\frac12 \lVert \mathbf{x} \rVert^2$, e deduci $\lVert \mathbf{f}(\mathbf{x}) \rVert \ge \frac12 \lVert \mathbf{x} \rVert$.
2. Sia $V = \lVert \mathbf{f} \rVert^2$. Dimostra che $\dot V = \mathbf{f}^{\mathsf T} \big( D\mathbf{f} + D\mathbf{f}^{\mathsf T} \big) \mathbf{f} \le -V$.
3. Usa la @prop:lyap-sublevel per dimostrare che $\mathbf{0}$ è globalmente asintoticamente stabile.
4. Verifica la condizione per $x_1' = -2 x_1 + x_2 - x_1^3$, $x_2' = x_1 - 2 x_2 - x_2^3$.
:::

::: exercise exr:lyap-lyapunov-paper {level=4 source=lyapunov1992}
La tesi di Ljapunov [@lyapunov1992] contiene due metodi. Il secondo metodo usa funzioni $V$ delle deviazioni $x_1, \dots, x_n$ da un moto.

1. Trova la sua definizione di moto stabile, e confrontala con la @def:lyap-stable. Che cosa ha il ruolo di $\mathbf{p}$, e che cos'è il suo «moto perturbato»?
2. Trova il suo teorema sulla stabilità con una funzione $V$ la cui derivata ha segno opposto o si annulla, e il suo teorema sulla stabilità asintotica. Confronta le loro ipotesi con il @thm:lyap-stability e il @thm:lyap-asymptotic.
3. Trova il suo primo teorema sull'instabilità, e confrontalo con il caso più semplice del @thm:lyap-chetaev.
4. Trova il suo risultato sui sistemi lineari a coefficienti costanti e una forma quadratica $V$. Confrontalo con il @thm:lyap-equation.
:::

::: exercise exr:lyap-lasalle-paper {level=4 source=lasalle1960}
LaSalle [@lasalle1960] dimostra che una soluzione limitata lungo la quale $V$ non cresce tende al più grande insieme invariante contenuto nell'insieme dove $\dot V = 0$.

1. Trova questo teorema, e scrivi le sue ipotesi nella notazione del @thm:lyap-lasalle.
2. Supponiamo che la soluzione per $\boldsymbol{\xi}$ resti per $t \ge 0$ in un compatto $K \subseteq U$ su cui $\dot V \le 0$. Dimostra che la chiusura $\Omega$ di $\{ \varphi_t(\boldsymbol{\xi}) : t \ge 0 \}$ è compatta e positivamente invariante, e deduci la conclusione di LaSalle dal @thm:lyap-lasalle.
3. Spiega come LaSalle usa il teorema per stimare un bacino di attrazione, e confronta con la @prop:lyap-sublevel.
4. Prendiamo $x_1' = x_2$, $x_2' = -x_1 + x_1^3 - x_2$ con $E = \frac12 x_2^2 + \frac12 x_1^2 - \frac14 x_1^4$. Dimostra che ogni soluzione con $|x_1| < 1$ e $E < \frac14$ tende a $\mathbf{0}$.
:::
