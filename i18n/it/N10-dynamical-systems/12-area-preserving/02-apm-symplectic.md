---
title: Matrici simplettiche
source: content/N10-dynamical-systems/12-area-preserving/02-apm-symplectic.md
source_hash: "7bdfa1dd"
translator: agent
reviewed_by: ""
---

La derivata dell'applicazione $T_K$ dell'@eq:apm-standard è
$$ DT_K(\theta, r) = \begin{pmatrix} 1 + K\cos\theta & 1 \\ K\cos\theta & 1 \end{pmatrix} , \qquad \det DT_K = 1 , \qquad \operatorname{tr} DT_K = 2 + K\cos\theta . $$ {#eq:apm-jacobian}
Il determinante è fisso, ma la traccia varia da punto a punto. In un punto fisso la traccia decide come si muovono le orbite vicine.

::: proposition prop:apm-standard-fixed (Punti fissi dell'applicazione standard)
Sia $0 < K < 2\pi$. Sul toro $\mathbb{S} \times \mathbb{S}$ l'applicazione $T_K$ ha esattamente due punti fissi, $(0, 0)$ e $(\pi, 0)$. In questi punti la traccia di $DT_K$ è $2 + K$ e $2 - K$.
:::

::: proof
In un punto fisso $r + K\sin\theta \equiv r$ e $\theta + r + K\sin\theta \equiv \theta$ modulo $2\pi$. La seconda condizione, insieme alla prima, dà $r \equiv 0$, e allora $K\sin\theta$ è un multiplo di $2\pi$. Poiché $|K\sin\theta| < 2\pi$, questo significa $\sin\theta = 0$. Le tracce vengono dall'@eq:apm-jacobian con $\cos 0 = 1$ e $\cos\pi = -1$.
:::

La @fig:apm-trace mostra le orbite di tre applicazioni lineari di determinante $1$ che compaiono come derivate di questo tipo.

::: figure fig:apm-trace {fig=n10-apm-trace panels=3 width=1.0}
Orbite di $M = \begin{pmatrix} 0 & 1 \\ -1 & 1 \end{pmatrix}$, $\begin{pmatrix} 1 & 1 \\ 0 & 1 \end{pmatrix}$ e $\begin{pmatrix} 2 & 1 \\ 1 & 1 \end{pmatrix}$: le derivate di $T_K$ in $(\pi, 0)$ per $K = 1$, in un punto qualsiasi per $K = 0$, e in $(0, 0)$ per $K = 1$. (a)~Le orbite saltano lungo le ellissi $x^2 - xy + y^2 = c$, con sei passi per un giro completo. (b)~Si muovono lungo le rette $y = c$. (c)~Corrono lungo le iperboli $x^2 - xy - y^2 = c$: arrivano lungo un autovettore e se ne vanno lungo l'altro.
:::

::: definition def:apm-symplectic-matrix (Matrice simplettica)
Una matrice reale $M$ di ordine $2m \times 2m$ è una **matrice simplettica** se $M^{\mathsf T} J M = J$, cioè se $\omega(M\mathbf{u}, M\mathbf{w}) = \omega(\mathbf{u}, \mathbf{w})$ per ogni $\mathbf{u}$ e $\mathbf{w}$.
:::

Le matrici simplettiche formano il [gruppo simplettico]{.idx} di A2: se $M$ e $N$ conservano $\omega$, lo conservano anche $MN$ e $M^{-1}$. Per il @thm:form-symplectic-basis, ogni forma alternata non degenere ha una base in cui la sua matrice è $J$, quindi la condizione non dipende dalla scelta di $\omega$, a meno di un cambio di base. Il @lem:apm-flow-omega dice che le derivate di un flusso hamiltoniano sono simplettiche.

Nel piano la condizione riguarda solo il determinante. Per una matrice $M$ di ordine $2 \times 2$, la matrice $M^{\mathsf T} J M$ è antisimmetrica, e il suo elemento nella riga $1$ e nella colonna $2$ è $\omega(M\mathbf{e}_1, M\mathbf{e}_2) = \det M$. Quindi $M^{\mathsf T} J M = (\det M) J$, e $M$ è simplettica se e solo se $\det M = 1$. Un'applicazione iniettiva del piano conserva l'area se e solo se la sua derivata è simplettica in ogni punto. In dimensione $2m \ge 4$ la condizione è più forte di $\det M = 1$: dice che si conserva la somma delle $m$ aree orientate dell'@eq:apm-omega.

::: theorem thm:apm-eigenvalues (Autovalori delle matrici simplettiche)
Sia $M$ una matrice simplettica di ordine $2m \times 2m$.

1. $\det M = \pm 1$ e $M^{-1} = J^{-1} M^{\mathsf T} J$, quindi $M^{-1}$ è simile a $M^{\mathsf T}$.
2. Se $\lambda$ è un autovalore di $M$, lo sono anche $1/\lambda$, $\bar\lambda$ e $1/\bar\lambda$, con la stessa molteplicità.
3. Per $m = 1$ gli autovalori sono le radici di $\lambda^2 - t\lambda + 1$, con $t = \operatorname{tr} M$, e il loro prodotto è $1$.
:::

::: proof
Per $m = 1$: il polinomio caratteristico di una matrice $2 \times 2$ è $\lambda^2 - t\lambda + \det M$, e $\det M = 1$. Le sue radici $\lambda_1, \lambda_2$ soddisfano $\lambda_1 \lambda_2 = 1$, e poiché i coefficienti sono reali le radici sono reali oppure sono due numeri complessi coniugati. Il caso $m \ge 2$ è l'@exr:apm-eigenvalues-proof.
:::

Il valore di $\det M$ è in realtà $1$ per ogni $m$ [@arnold1989]; qui non ci serve.

::: definition def:apm-elliptic (Punti fissi ellittici, parabolici e iperbolici)
Sia $\mathbf{p}$ un punto fisso di un'applicazione $f$ che conserva l'area, e sia $t = \operatorname{tr} Df(\mathbf{p})$. Il punto $\mathbf{p}$ è un **punto fisso ellittico** se $|t| < 2$, un punto fisso parabolico se $|t| = 2$, e un punto fisso iperbolico se $|t| > 2$. Un punto periodico di periodo $n$ ha il tipo del punto fisso di $f^n$.
:::

I nomi vengono dalle curve invarianti dell'applicazione lineare $M = Df(\mathbf{p})$, che la @fig:apm-trace mostra.

::: proposition prop:apm-trace (La traccia determina il tipo)
Sia $M$ una matrice reale $2 \times 2$ con $\det M = 1$, e sia $t = \operatorname{tr} M$. La forma quadratica $Q(\mathbf{x}) = \omega(\mathbf{x}, M\mathbf{x})$ soddisfa $Q(M\mathbf{x}) = Q(\mathbf{x})$, e il suo discriminante è $t^2 - 4$.

1. Se $|t| < 2$, gli autovalori sono $e^{\pm i\beta}$ con $\cos\beta = t/2$ e $0 < \beta < \pi$. $Q$ è definita, e le orbite stanno sulle ellissi $Q = c$.
2. Se $|t| = 2$, l'unico autovalore è $t/2 = \pm 1$, e $Q$ è il quadrato di una forma lineare, a meno di segno, oppure $0$.
3. Se $|t| > 2$, gli autovalori sono reali, $\lambda$ e $1/\lambda$ con $|\lambda| > 1$. $Q$ è indefinita, e le orbite stanno sulle iperboli $Q = c$.
:::

::: proof
Per matrici $2 \times 2$, $\omega(M\mathbf{u}, M\mathbf{w}) = \det M \, \omega(\mathbf{u}, \mathbf{w}) = \omega(\mathbf{u}, \mathbf{w})$. Quindi $Q(M\mathbf{x}) = \omega(M\mathbf{x}, M(M\mathbf{x})) = \omega(\mathbf{x}, M\mathbf{x}) = Q(\mathbf{x})$. Con $M = \begin{pmatrix} a & b \\ c & d \end{pmatrix}$, $Q(x, y) = c x^2 + (d - a) xy - b y^2$, il cui discriminante è $(d - a)^2 + 4bc = (a + d)^2 - 4(ad - bc) = t^2 - 4$. Una forma con discriminante negativo è definita, una con discriminante positivo è un prodotto di due forme lineari indipendenti, e una con discriminante $0$ è $\pm$ un quadrato oppure $0$. Gli autovalori vengono dalla parte 3 del @thm:apm-eigenvalues.
:::

Per le tre matrici della @fig:apm-trace, $Q$ è $-(x^2 - xy + y^2)$, $-y^2$ e $x^2 - xy - y^2$. La prima ha $t = 1$ e $\beta = \pi/3$, quindi un giro completo è di sei passi. La terza ha gli autovalori $(3 \pm \sqrt5)/2$. Un punto fisso iperbolico di un'applicazione che conserva l'area è sempre una sella nel senso della @def:hgr-hyperbolic-fixed-point, mai un punto attrattivo o repulsivo. Quando $t < -2$ gli autovalori sono negativi e le orbite vicino al punto saltano da una parte all'altra.

::: pitfall pit:apm-linear-type
Il tipo riguarda solo la derivata. Un punto iperbolico resta una sella per $f$, per il @thm:hgr-hartman-grobman. Un punto ellittico è un centro per $Df(\mathbf{p})$, ma i termini di ordine superiore possono far allontanare le orbite di $f$. La @sec:apm-recurrence torna su questo punto.
:::

::: check chk:apm-symplectic
1. È $\begin{pmatrix} 3 & 2 \\ 4 & 3 \end{pmatrix}$ simplettica? Qual è il suo tipo?
2. Dimostra che una matrice simplettica $2 \times 2$ con $t = 0$ soddisfa $M^4 = I$.
3. Dimostra che $J$ stessa è simplettica, e trova i suoi autovalori per $m = 1$.
:::
