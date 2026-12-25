---
title: Soluzioni
source: content/N4-ordinary-differential-equations/02-linear-systems/solutions.md
source_hash: "744d3f6f"
translator: agent
reviewed_by: ""
---

## Verifica se hai capito

::: answer chk:lsys-systems
1. Con $x_1 = y$ e $x_2 = y'$: $x_1' = x_2$ e $x_2' = x_1 - tx_2 + \sin t$. Il sistema è lineare, con matrice $\begin{bmatrix} 0 & 1 \\ 1 & -t \end{bmatrix}$ e termine noto $(0, \sin t)$. La matrice dipende da $t$, quindi i coefficienti non sono costanti.
2. L'equazione è $y''' = 2y'' - y$, quindi $a_2 = -2$, $a_1 = 0$, $a_0 = 1$ e $C = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ -1 & 0 & 2 \end{bmatrix}$.
3. Le masse si muovono in opposizione quando $u = x_1 + x_2 = 0$ per ogni $t$, cioè quando $x_2(0) = -x_1(0)$ e $x_2'(0) = -x_1'(0)$.
:::

::: answer chk:lsys-exponential
1. Qui $A^2 = 0$, quindi $e^{tA} = I + tA = \begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$. La sua derivata è $\begin{bmatrix} 0 & 1 \\ 0 & 0 \end{bmatrix} = A$, e $Ae^{tA} = A + tA^2 = A$.
2. Per l'@eq:lsys-group e l'@eq:lsys-exp-bound, $\lVert \mathbf{x}_0 \rVert = \lVert e^{-tA}e^{tA}\mathbf{x}_0 \rVert \le e^{|t|\lVert A \rVert}\lVert e^{tA}\mathbf{x}_0 \rVert$. Quindi una soluzione con $\mathbf{x}_0 \ne \mathbf{0}$ non è mai $\mathbf{0}$. Ciò segue anche dall'unicità, poiché $\mathbf{0}$ è una soluzione.
3. $\det e^{tA} = e^{t \operatorname{tr} A} = 1$.
:::

::: answer chk:lsys-computing
1. Qui $\tau = 0$ e $q = -1$, quindi $w = 1$, $c = \cos t$, $s = \sin t$, e $e^{tA} = (\cos t)I + (\sin t)A = \begin{bmatrix} \cos t & \sin t \\ -\sin t & \cos t \end{bmatrix}$.
2. $P_1 = A - \lambda_1 I = 0$ esattamente quando $A = \lambda_1 I$. Allora tutti i $P_k$ con $k \ge 1$ sono nulli, e la formula dà $e^{tA} = r_1(t)I = e^{\lambda_1 t}I$.
3. La forma di Jordan è un unico blocco di dimensione $3$ con $\lambda = -1$, quindi per l'@eq:lsys-jordan-exp gli elementi sono combinazioni di $e^{-t}$, $te^{-t}$ e $t^2e^{-t}$.
:::

::: answer chk:lsys-planar
1. La prima matrice ha $T = 5$ e $D = -2 < 0$: un punto di sella. La seconda ha $T = -2$ e $D = 5 > T^2/4 = 1$: un fuoco stabile con autovalori $-1 \pm 2i$, con rotazione oraria poiché $a_{21} = -2 < 0$.
2. La matrice $\begin{bmatrix} 0 & 1 \\ -1 & -c \end{bmatrix}$ ha $T = -c$ e $D = 1$. È un centro per $c = 0$, un fuoco stabile per $0 < c < 2$, un nodo degenere per $c = 2$ e un nodo stabile per $c > 2$.
3. Lungo la retta degli autovettori dell'autovalore $2$, la direzione instabile.
:::

::: answer chk:lsys-forced
1. Con $A = -1$, $b = 1$, $t_0 = 0$ e $x_0 = 0$: $x(t) = \int_0^t e^{-(t - s)} \, ds = 1 - e^{-t}$. Questa è la soluzione che dà la formula per le equazioni lineari del Capitolo 1.
2. L'equilibrio $-A^{-1}\mathbf{b}$, per l'@eq:lsys-step.
3. Se $i\omega$ è un autovalore, $i\omega I - A$ non è invertibile e l'equazione per $\mathbf{p}$ non ha soluzione per un certo $\mathbf{c}$. Esempio: $y'' + y = \cos t$, il sistema con $A = \begin{bmatrix} 0 & 1 \\ -1 & 0 \end{bmatrix}$ e $\omega = 1$. Le sue soluzioni sono $\frac12 t\sin t$ più funzioni periodiche, per l'@ex:lsys-undetermined, e nessuna di esse è periodica.
:::

::: answer chk:lsys-order-n
1. Le radici di $\lambda^3 = 1$ sono $1$ e $-\frac12 \pm \frac{\sqrt 3}{2}i$, quindi una base è $e^t$, $e^{-t/2}\cos\frac{\sqrt 3}{2}t$ e $e^{-t/2}\sin\frac{\sqrt 3}{2}t$.
2. Il numero $1$ è una radice doppia di $(x - 1)^2$, quindi $y = t^2(a + bt)e^t$. Allora $D^2(at^2 + bt^3) = 2a + 6bt = t$ dà $y = \frac16 t^3 e^t$.
3. Qui $\omega_0 = 2$, e la @prop:lsys-resonance dà un picco esattamente quando $0 < c < 2\sqrt 2$.
:::

::: answer chk:lsys-laplace
1. Per la regola di traslazione, $\dfrac{s + 1}{(s + 1)^2 + 4}$.
2. $sY + Y = 1/s$, quindi $Y = \dfrac{1}{s(s + 1)} = \dfrac1s - \dfrac{1}{s + 1}$ e $y = 1 - e^{-t}$.
3. $H(s) = \dfrac{1}{s^2 + 4}$, e $h(t) = \frac12 \sin 2t$.
:::

## Esercizi

::: solution exr:lsys-third-order
Con $\mathbf{x} = (y, y', y'')$, $C = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 1 \\ -1 & 0 & 0 \end{bmatrix}$, con polinomio caratteristico $\lambda^3 + 1$. Gli autovalori sono $-1$ e $\frac12 \pm \frac{\sqrt 3}{2}i$. Per il @thm:lsys-order-n-basis una base reale è $e^{-t}$, $e^{t/2}\cos\frac{\sqrt 3}{2}t$ e $e^{t/2}\sin\frac{\sqrt 3}{2}t$.
:::

::: solution exr:lsys-exp-simple
Per la matrice diagonale, $e^{tA} = \operatorname{diag}(e^{2t}, e^{-t}, 1)$ e $\mathbf{x}(t) = (e^{2t}, e^{-t}, 1)$.

Per la seconda matrice, $N$, $N^2$ ha un unico $1$ nell'angolo $(1, 3)$ e $N^3 = 0$. Quindi
$$ e^{tN} = I + tN + \frac{t^2}{2}N^2 = \begin{bmatrix} 1 & t & t^2/2 \\ 0 & 1 & t \\ 0 & 0 & 1 \end{bmatrix}, \qquad \mathbf{x}(t) = \Big(1 + t + \frac{t^2}{2}, \ 1 + t, \ 1\Big) . $$
:::

::: solution exr:lsys-classify-five
1. $T = 4$, $D = 3 < T^2/4 = 4$: un nodo instabile, con autovalori $1$ e $3$. Non è stabile.
2. $T = 0$, $D = 9$: un centro, autovalori $\pm 3i$, in senso antiorario poiché $a_{21} = 3 > 0$. È stabile, ma le soluzioni non tendono a $\mathbf{0}$: descrivono ellissi.
3. $T = -2$, $D = 2 > 1$: un fuoco stabile, autovalori $-1 \pm i$, in senso antiorario poiché $a_{21} = 1$. Tutte le soluzioni tendono a $\mathbf{0}$.
4. $T = 2$, $D = -3$: un punto di sella, autovalori $3$ e $-1$. Non è stabile.
5. $T = -4$, $D = 4 = T^2/4$: l'autovalore doppio $-2$, e $A \ne -2I$, quindi un nodo degenere stabile. Tutte le soluzioni tendono a $\mathbf{0}$.
:::

::: solution exr:lsys-order-n-solve
Le radici di $\lambda^2 - 3\lambda + 2$ sono $1$ e $2$, quindi $y = c_1 e^t + c_2 e^{2t}$. Le condizioni $c_1 + c_2 = 1$ e $c_1 + 2c_2 = 0$ danno $y = 2e^t - e^{2t}$.

Le radici di $\lambda^2 + 4$ sono $\pm 2i$, quindi $y = c_1 \cos 2t + c_2 \sin 2t$. Allora $c_1 = 0$ e $2c_2 = 2$, e $y = \sin 2t$.
:::

::: solution exr:lsys-putzer-compute
Qui $P_0 = I$, $P_1 = A - I = \begin{bmatrix} 0 & 1 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$ e $P_2 = (A - I)P_1 = \begin{bmatrix} 0 & 0 & 0 \\ 0 & 0 & 0 \\ 0 & 0 & 1 \end{bmatrix}$. Le funzioni sono $r_1 = e^t$; $r_2' = r_2 + e^t$ con $r_2(0) = 0$, quindi $r_2 = te^t$; e $r_3' = 2r_3 + te^t$ con $r_3(0) = 0$. Prova $r_3 = (a + bt)e^t + ce^{2t}$: i coefficienti di $te^t$ ed $e^t$ danno $b = 2b + 1$ e $a + b = 2a$, quindi $a = b = -1$, e $r_3(0) = 0$ dà $c = 1$. Quindi $r_3 = e^{2t} - (1 + t)e^t$, e
$$ e^{tA} = e^t I + te^t P_1 + \big(e^{2t} - (1 + t)e^t\big)P_2 = \begin{bmatrix} e^t & te^t & 0 \\ 0 & e^t & 0 \\ 0 & 0 & e^{2t} \end{bmatrix} . $$
La matrice è a blocchi diagonali con il blocco di Jordan $\begin{bmatrix} 1 & 1 \\ 0 & 1 \end{bmatrix}$ e il blocco $[2]$, i cui esponenziali sono $e^t\begin{bmatrix} 1 & t \\ 0 & 1 \end{bmatrix}$ ed $e^{2t}$, in accordo.
:::

::: solution exr:lsys-real-form
$T = 2$ e $D = -3 + 8 = 5$, quindi $\lambda = 1 \pm \sqrt{1 - 5} = 1 \pm 2i$. Per $\lambda = 1 + 2i$, la prima riga di $A - \lambda I$ è $(2 - 2i, -2)$, quindi $\mathbf{v} = (1, 1 - i)$, con $\mathbf{u} = (1, 1)$ e $\mathbf{w} = (0, -1)$. Verifica: $A\mathbf{u} = (1, 3) = \mathbf{u} - 2\mathbf{w}$ e $A\mathbf{w} = (2, 1) = 2\mathbf{u} + \mathbf{w}$, come afferma la @prop:lsys-real-pair con $a = 1$, $b = 2$. Con $P = \begin{bmatrix} 1 & 0 \\ 1 & -1 \end{bmatrix} = P^{-1}$, $c = \cos 2t$ e $s = \sin 2t$,
$$ e^{tA} = Pe^{tM}P^{-1} = e^t\begin{bmatrix} c + s & -s \\ 2s & c - s \end{bmatrix} . $$
L'@alg:lsys-expm2 dà $\tau = 1$, $q = -4$, $w = 2$ e $e^{tA} = e^t\big(cI + \frac{s}{2}(A - I)\big)$ con $A - I = \begin{bmatrix} 2 & -2 \\ 4 & -2 \end{bmatrix}$: la stessa matrice.
:::

::: solution exr:lsys-steady
Per l'@ex:lsys-forced-spring con $\omega_0 = 1$ e $c = 1$, il regime permanente è $a(\omega)\cos(\omega t - \varphi(\omega))$ con
$$ a(\omega) = \frac{1}{\sqrt{(1 - \omega^2)^2 + \omega^2}}, \qquad \varphi(\omega) = \arg(1 - \omega^2 + i\omega) \in (0, \pi) . $$
Per la @prop:lsys-resonance, poiché $c^2 = 1 < 2$, l'ampiezza è massima in $\omega_r = 1/\sqrt 2 \approx 0.707$, dove $a = 1/\sqrt{3/4} = 2/\sqrt 3 \approx 1.155$. Per $\omega = 1$, $1 - \omega^2 + i\omega = i$, quindi $\varphi = \pi/2$, $a = 1$, e il regime permanente è $\cos(t - \pi/2) = \sin t$: è in ritardo di un quarto di periodo rispetto alla forza.
:::

::: solution exr:lsys-laplace-tsin
Sia $|f(t)| \le Me^{\alpha t}$ e $s > \alpha$. Per $|h| < (s - \alpha)/2$,
$$ \frac{F(s + h) - F(s)}{h} + \int_0^\infty te^{-st}f(t) \, dt = \int_0^\infty e^{-st}f(t)\Big(\frac{e^{-ht} - 1}{h} + t\Big) dt . $$
Per la formula di Taylor, $|e^{-ht} - 1 + ht| \le \frac12 h^2t^2e^{|h|t}$, quindi il membro di destra è al massimo $\frac{|h|}{2}\int_0^\infty Mt^2e^{-(s - \alpha - |h|)t} \, dt = \frac{|h|M}{(s - \alpha - |h|)^3}$, che tende a $0$. Quindi $F'(s) = -\mathcal{L}\{tf\}(s)$. Allora
$$ \mathcal{L}\{t\sin t\} = -\frac{d}{ds}\frac{1}{s^2 + 1} = \frac{2s}{(s^2 + 1)^2}, \qquad \mathcal{L}\{t\cos t\} = -\frac{d}{ds}\frac{s}{s^2 + 1} = \frac{s^2 - 1}{(s^2 + 1)^2} . $$
:::

::: solution exr:lsys-undetermined-solve
Per $y'' + 2y' + y = e^{-t}$, il numero $-1$ è una radice doppia di $(x + 1)^2$. Prova $y = at^2e^{-t}$: $p(x - 1) = x^2$, e $D^2(at^2) = 2a = 1$. La soluzione generale è $y = \big(\frac12 t^2 + c_1 + c_2 t\big)e^{-t}$.

Per $y'' + y = t^2$, il numero $0$ non è una radice. Prova $y = at^2 + bt + c$: $2a + at^2 + bt + c = t^2$ dà $a = 1$, $b = 0$, $c = -2$. La soluzione generale è $y = t^2 - 2 + c_1 \cos t + c_2 \sin t$.
:::

::: solution exr:lsys-laplace-resonance
La trasformata dà $(s^2 + 1)Y = \frac{1}{s^2 + 1}$, quindi $Y = \frac{1}{(s^2 + 1)^2}$. Per l'@exr:lsys-laplace-tsin e la tavola,
$$ \mathcal{L}\{\sin t\} - \mathcal{L}\{t\cos t\} = \frac{s^2 + 1}{(s^2 + 1)^2} - \frac{s^2 - 1}{(s^2 + 1)^2} = \frac{2}{(s^2 + 1)^2} . $$
Quindi $y = \frac12(\sin t - t\cos t)$. Verifica: $y' = \frac12 t\sin t$, $y'' = \frac12(\sin t + t\cos t)$, e $y'' + y = \sin t$, con $y(0) = y'(0) = 0$. Il termine $-\frac12 t\cos t$ cresce: la forza agisce alla frequenza naturale.
:::

::: solution exr:lsys-picard-series
Per induzione su $k$: se $\mathbf{x}_k(t) = \sum_{j=0}^{k}\frac{t^jA^j}{j!}\mathbf{x}_0$, allora
$$ \mathbf{x}_{k+1}(t) = \mathbf{x}_0 + \int_0^t \sum_{j=0}^{k}\frac{s^jA^{j+1}}{j!}\mathbf{x}_0 \, ds = \mathbf{x}_0 + \sum_{j=0}^{k}\frac{t^{j+1}A^{j+1}}{(j+1)!}\mathbf{x}_0 , $$
che è la somma parziale successiva. Per $|t| \le T$ i termini sono limitati da $\frac{(T\lVert A \rVert)^j}{j!}\lVert \mathbf{x}_0 \rVert$, la cui somma converge, quindi per il criterio di Weierstrass le somme parziali convergono uniformemente su $[-T, T]$, verso $e^{tA}\mathbf{x}_0$. Un limite uniforme può essere portato dentro l'integrale, quindi il limite $\mathbf{x}$ soddisfa $\mathbf{x}(t) = \mathbf{x}_0 + \int_0^t A\mathbf{x}(s) \, ds$. L'integrando è continuo, quindi per il teorema fondamentale del calcolo $\mathbf{x}' = A\mathbf{x}$, con $\mathbf{x}(0) = \mathbf{x}_0$. Ciò dimostra l'esistenza senza la @prop:lsys-exp-derivative.
:::

::: solution exr:lsys-node-proof
Nelle coordinate $\mathbf{x} = y_1\mathbf{v}_1 + y_2\mathbf{v}_2$ la soluzione è $c_1e^{\lambda_1 t}\mathbf{v}_1 + c_2e^{\lambda_2 t}\mathbf{v}_2$. Se $c_2 = 0$, l'orbita è una semiretta della retta di $\mathbf{v}_1$ oppure il punto $\mathbf{0}$. Supponi $c_2 \ne 0$. Quando $t \to \infty$, $e^{-\lambda_2 t}\mathbf{x}(t) = c_1e^{(\lambda_1 - \lambda_2)t}\mathbf{v}_1 + c_2\mathbf{v}_2 \to c_2\mathbf{v}_2$, poiché $\lambda_1 - \lambda_2 < 0$. Quindi $\mathbf{x}(t) \to \mathbf{0}$ e il versore $\mathbf{x}(t)/\lVert \mathbf{x}(t) \rVert$ tende a $c_2\mathbf{v}_2/\lVert c_2\mathbf{v}_2 \rVert$: l'orbita entra tangente alla retta di $\mathbf{v}_2$. Quando $t \to -\infty$ con $c_1 \ne 0$, $e^{-\lambda_1 t}\mathbf{x}(t) = c_1\mathbf{v}_1 + c_2e^{(\lambda_2 - \lambda_1)t}\mathbf{v}_2 \to c_1\mathbf{v}_1$, poiché ora $(\lambda_2 - \lambda_1)t \to -\infty$. Quindi $\lVert \mathbf{x}(t) \rVert \to \infty$ e la direzione tende a quella di $c_1\mathbf{v}_1$. Se $c_1 = 0$, l'orbita è una semiretta della retta di $\mathbf{v}_2$, che è parallela a $\mathbf{v}_2$ a ogni istante. Lo stesso calcolo per $\mathbf{x}'(t) = c_1\lambda_1e^{\lambda_1 t}\mathbf{v}_1 + c_2\lambda_2e^{\lambda_2 t}\mathbf{v}_2$ mostra che la tangente all'orbita tende anch'essa alla direzione di $\mathbf{v}_2$ quando $t \to \infty$ e a quella di $\mathbf{v}_1$ quando $t \to -\infty$.
:::

::: solution exr:lsys-companion
Per induzione su $n$. Per $n = 1$, $C = [-a_0]$ e $\det(x + a_0) = x + a_0$. Per $n > 1$, sviluppa $\det(xI - C)$ lungo la prima colonna, che ha $x$ in cima, $a_0$ in fondo e zeri in mezzo. Il minore di $x$ è $xI - C'$ per la matrice compagna $C'$ di $x^{n-1} + a_{n-1}x^{n-2} + \dots + a_1$, quindi contribuisce con $x(x^{n-1} + \dots + a_1)$. Il minore di $a_0$ è triangolare inferiore con $-1$ sulla diagonale, con determinante $(-1)^{n-1}$, e il suo segno nello sviluppo è $(-1)^{n+1}$. Quindi contribuisce con $a_0$, e la somma è $p(x)$.

Se $C\mathbf{v} = \lambda\mathbf{v}$, le prime $n - 1$ righe danno $v_{k+1} = \lambda v_k$, quindi $\mathbf{v} = v_1(1, \lambda, \dots, \lambda^{n-1})$. Ogni autospazio ha dimensione $1$. Una matrice è diagonalizzabile esattamente quando le dimensioni dei suoi autospazi hanno somma $n$, il che qui significa $n$ autovalori distinti, cioè $n$ radici distinte di $p$.
:::

::: solution exr:lsys-bounded
Sia $A = PJP^{-1}$ con la forma di Jordan complessa $J$. Le soluzioni reali sono limitate su $[0, \infty)$ esattamente quando lo è $e^{tA}$, poiché le sue colonne sono soluzioni e ogni soluzione è $e^{tA}\mathbf{x}_0$. Le matrici $P$ e $P^{-1}$ sono fissate, quindi ciò vale esattamente quando $e^{tJ}$ è limitata, cioè quando lo è l'esponenziale di ogni blocco. Per un blocco di dimensione $m$ con autovalore $\lambda$, l'@eq:lsys-jordan-exp ha elementi $e^{\lambda t}t^k/k!$ per $0 \le k < m$, con valori assoluti $e^{t\operatorname{Re}\lambda}t^k/k!$. Se $\operatorname{Re}\lambda < 0$ tendono a $0$. Se $\operatorname{Re}\lambda > 0$ non sono limitate. Se $\operatorname{Re}\lambda = 0$ sono $t^k/k!$, limitate esattamente quando $m = 1$.
:::

::: solution exr:lsys-putzer-general
Sia $g_k$ la somma a destra. Allora $g_1 = e^{\lambda_1 t}$. Per $k \ge 2$, $g_k(0) = \sum_j 1/\prod_{i \ne j}(\lambda_j - \lambda_i) = 0$: questa somma è il coefficiente direttore del polinomio di grado inferiore a $k$ che interpola la costante $1$ nei punti $\lambda_1, \dots, \lambda_k$ in forma di Lagrange, e tale polinomio è la costante $1$. Inoltre,
$$ g_k' - \lambda_k g_k = \sum_{j=1}^{k}\frac{(\lambda_j - \lambda_k)e^{\lambda_j t}}{\prod_{i \le k, i \ne j}(\lambda_j - \lambda_i)} = \sum_{j=1}^{k-1}\frac{e^{\lambda_j t}}{\prod_{i \le k-1, i \ne j}(\lambda_j - \lambda_i)} = g_{k-1} , $$
poiché il termine $j = k$ è nullo e il fattore $\lambda_j - \lambda_k$ si semplifica. Quindi $g_k$ soddisfa la stessa equazione lineare del primo ordine di $r_k$, con la stessa condizione iniziale, e $g_k = r_k$ per unicità. Quando i punti coincidono, la differenza divisa diventa confluente, con derivate al posto delle differenze: per esempio $r_2 = te^{\lambda_1 t} = \frac{\partial}{\partial\lambda}e^{\lambda t}$ in $\lambda = \lambda_1 = \lambda_2$. Le funzioni $r_k$ dipendono continuamente dai $\lambda_j$, come mostrano le soluzioni esplicite dell'@eq:lsys-putzer-system, quindi il caso confluente è il limite del caso con punti distinti.
:::

::: solution exr:lsys-dubious
$T = -18$ e $D = -1519 + 1536 = 17$, quindi gli autovalori sono $-1$ e $-17$, con autovettori $(1, 2)$ e $(3, 4)$. Con $P = \begin{bmatrix} 1 & 3 \\ 2 & 4 \end{bmatrix}$ e $P^{-1} = \begin{bmatrix} -2 & 3/2 \\ 1 & -1/2 \end{bmatrix}$,
$$ e^A = \begin{bmatrix} -2e^{-1} + 3e^{-17} & \frac32(e^{-1} - e^{-17}) \\ -4e^{-1} + 4e^{-17} & 3e^{-1} - 2e^{-17} \end{bmatrix} \approx \begin{bmatrix} -0.7358 & 0.5518 \\ -1.4715 & 1.1036 \end{bmatrix} . $$
I termini sono $A^k/k! = P\operatorname{diag}((-1)^k, (-17)^k)P^{-1}/k!$, e la parte con $17^k/k!$ è massima vicino a $k = 16$, dove $17^{16}/16! \approx 2.3 \cdot 10^6$; moltiplicata per gli elementi di $(3, 4)^T(1, -\frac12)$ dà termini di grandezza circa $9 \cdot 10^6$. I termini si alternano di segno e si cancellano fino a elementi di grandezza circa $1$. Ogni termine porta un errore di arrotondamento di circa $10^{-16}$ volte la sua grandezza, quindi la somma ha un errore di circa $10^{-9}$, e solo circa $9$ delle $16$ cifre sono corrette. Un programma conferma un errore relativo di $2.7 \cdot 10^{-9}$. Il metodo di scalare ed elevare al quadrato divide $A$ per $2^8$, per portare la norma sotto $\frac12$. Allora i termini della serie decrescono fin dall'inizio e non si verifica alcuna cancellazione, e gli otto elevamenti al quadrato perdono solo poche cifre: lo stesso programma dà un errore relativo di $1.8 \cdot 10^{-13}$.
:::

::: solution exr:lsys-atlas
Un programma sorteggia i quattro elementi, calcola $T$ e $D$ e chiama `Classify` con una piccola tolleranza come $10^{-12}$. In esecuzioni con molte matrici, circa la metà sono punti di sella, circa il $32$ per cento sono fuochi e circa il $18$ per cento sono nodi. La metà relativa ai punti di sella segue da una simmetria: scambiare le due righe di una matrice mantiene la distribuzione e cambia il segno di $D$. I centri, i nodi stellari e degeneri e le matrici con $D = 0$ non compaiono mai, perché si trovano sull'asse $T = 0$, sulla parabola $D = T^2/4$ o sulla retta $D = 0$. Questi sono insiemi di probabilità zero, e una matrice casuale li manca. Questo è il lato quantitativo dell'osservazione dopo il @thm:lsys-classification: i tipi limite sono fragili rispetto a piccole perturbazioni.
:::

::: solution exr:lsys-lean
`NormedSpace.exp_zero` afferma che l'esponenziale di $0$ è $1$, e `Matrix.exp_diagonal` afferma che l'esponenziale di una matrice diagonale è la diagonale degli esponenziali. Per l'ultimo enunciato, `Pi.exp_def` calcola l'esponenziale di un vettore elemento per elemento, `Real.exp_eq_exp_ℝ` identifica `Real.exp` con `NormedSpace.exp`, e `fin_cases` verifica i due elementi.

```lean
open NormedSpace

example : NormedSpace.exp (0 : Matrix (Fin 2) (Fin 2) ℝ) = 1 :=
  NormedSpace.exp_zero

example (v : Fin 2 → ℝ) :
    NormedSpace.exp (Matrix.diagonal v) = Matrix.diagonal (NormedSpace.exp v) :=
  Matrix.exp_diagonal v

example (a b : ℝ) :
    NormedSpace.exp (Matrix.diagonal ![a, b]) =
      Matrix.diagonal ![Real.exp a, Real.exp b] := by
  rw [Matrix.exp_diagonal, Pi.exp_def, Real.exp_eq_exp_ℝ]
  congr 1
  funext i
  fin_cases i <;> rfl
```
:::
