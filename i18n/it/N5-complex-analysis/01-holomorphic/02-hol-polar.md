---
title: Forma polare e radici
source: content/N5-complex-analysis/01-holomorphic/02-hol-polar.md
source_hash: "935096ce"
translator: agent
reviewed_by: ""
---

Un numero complesso non nullo $z$ ha il modulo $|z|$ e una direzione $z/|z|$ sulla circonferenza unitaria. N1 descrive ogni punto della circonferenza unitaria mediante un angolo (@prop:elem-circle). Con un angolo il prodotto dei numeri complessi acquista un'interpretazione: i moduli si moltiplicano e gli angoli si sommano.

## L'argomento

::: definition def:hol-argument (Argomento)
Sia $z \neq 0$. Un numero reale $\theta$ tale che
$$ z = |z| (\cos\theta + i \sin\theta) $$ {#eq:hol-polar}
si dice **argomento di un numero complesso** $z$. Scriviamo $\arg z$ per l'insieme di tutti gli argomenti di $z$. La forma @eq:hol-polar è la forma polare di $z$.
:::

::: lean def:hol-argument
:::

Per la @prop:elem-circle il punto $z/|z|$ della circonferenza unitaria è $\cos\theta + i \sin\theta$ per esattamente un $\theta \in [0, 2\pi)$. Poiché il seno e il coseno hanno periodo $2\pi$ e nessun periodo più piccolo, l'insieme $\arg z$ è $\theta + 2\pi\mathbb{Z}$. Dunque l'argomento è un insieme di angoli, non un singolo angolo. Il numero $0$ non ha argomento. Nelle [[polar-coordinates|coordinate polari]] di N2, $|z|$ è il raggio $r$ e ogni argomento è un angolo $\theta$ con $z = (r\cos\theta, r\sin\theta)$.

::: definition def:hol-principal-arg (Argomento principale)
L'**argomento principale** $\operatorname{Arg} z$ di $z \neq 0$ è l'argomento di $z$ nell'intervallo $(-\pi, \pi]$.
:::

::: lean def:hol-principal-arg
:::

Per esempio $\operatorname{Arg} i = \pi/2$, $\operatorname{Arg}(-1) = \pi$ e $\operatorname{Arg}(1 - i) = -\pi/4$, e $\arg(1 - i) = -\pi/4 + 2\pi\mathbb{Z}$.

## Prodotti e potenze

::: proposition prop:hol-polar-product (Prodotti in forma polare)
Siano $z = |z|(\cos\theta + i\sin\theta)$ e $w = |w|(\cos\varphi + i\sin\varphi)$. Allora
$$ zw = |z||w| \big( \cos(\theta + \varphi) + i \sin(\theta + \varphi) \big) . $$
Dunque $\theta + \varphi$ è un argomento di $zw$, e $\arg(zw) = \arg z + \arg w$ come insiemi.
:::

::: proof
Sviluppa con l'@eq:hol-product. La parte reale di $(\cos\theta + i\sin\theta)(\cos\varphi + i\sin\varphi)$ è $\cos\theta\cos\varphi - \sin\theta\sin\varphi = \cos(\theta + \varphi)$, e la parte immaginaria è $\sin\theta\cos\varphi + \cos\theta\sin\varphi = \sin(\theta + \varphi)$, per le formule di addizione (@prop:elem-addition).
:::

::: lean prop:hol-polar-product
:::

La moltiplicazione per un fissato $w \neq 0$ è un'applicazione del piano. Per la @prop:hol-polar-product essa ruota ogni punto attorno a $0$ di un argomento di $w$ e scala la sua distanza da $0$ di un fattore $|w|$. La @fig:hol-multiplication mostra l'applicazione per $w = 1 + i$. Nel linguaggio di A1, la moltiplicazione per $w = c + di$ è l'applicazione lineare di $\mathbb{R}^2$ con matrice
$$ \begin{pmatrix} c & -d \\ d & c \end{pmatrix} = |w| \begin{pmatrix} \cos\varphi & -\sin\varphi \\ \sin\varphi & \cos\varphi \end{pmatrix} , $$ {#eq:hol-rotation-matrix}
cioè una rotazione seguita da una dilatazione. Queste matrici tornano nella @sec:hol-cauchy-riemann.

::: figure fig:hol-multiplication {fig=n5-hol-multiplication width=0.45}
La moltiplicazione per $w = 1 + i$ ruota il piano di $\pi/4$ attorno a $0$ e lo dilata di un fattore $|w| = \sqrt2$. Il triangolo con vertici $0$, $1$ e $z = 0.5 + 0.75i$ va nel triangolo con vertici $0$, $w$ e $wz = -0.25 + 1.25i$. Ogni lato è moltiplicato per $\sqrt 2$.
:::

Per induzione su $n$ nella @prop:hol-polar-product si ottiene la formula di de Moivre: per ogni intero $n \ge 0$,
$$ (\cos\theta + i \sin\theta)^n = \cos n\theta + i \sin n\theta . $$ {#eq:hol-de-moivre}
La formula vale anche per $n$ negativo, poiché $(\cos\theta + i\sin\theta)^{-1} = \cos\theta - i\sin\theta$ per l'@eq:hol-inverse.

## Radici

::: proposition prop:hol-roots (Radici $n$-esime)
Sia $w = |w|(\cos\varphi + i\sin\varphi) \neq 0$ e $n \ge 1$. L'equazione $z^n = w$ ha esattamente $n$ soluzioni,
$$ z_k = |w|^{1/n} \Big( \cos\frac{\varphi + 2\pi k}{n} + i \sin\frac{\varphi + 2\pi k}{n} \Big), \qquad k = 0, 1, \dots, n - 1 . $$ {#eq:hol-roots}
:::

::: proof
Ogni $z_k$ risolve l'equazione per l'@eq:hol-de-moivre. Gli argomenti $(\varphi + 2\pi k)/n$ per $k = 0, \dots, n - 1$ differiscono meno di $2\pi$, quindi gli $z_k$ sono distinti. Viceversa, sia $z^n = w$ e scrivi $z = |z|(\cos\theta + i\sin\theta)$. Allora $|z|^n = |w|$, e $n\theta$ è un argomento di $w$, dunque $n\theta = \varphi + 2\pi m$ per un intero $m$. Scrivi $m = qn + k$ con $0 \le k < n$. Allora $\theta$ e $(\varphi + 2\pi k)/n$ differiscono di $2\pi q$, e $z = z_k$.
:::

::: lean prop:hol-roots
:::

Le radici stanno sulla circonferenza di raggio $|w|^{1/n}$ centrata in $0$, nei vertici di un poligono regolare di $n$ lati. La @fig:hol-roots mostra le radici quinte di $1 + i$. Per $w = 1$ le radici $e_k = \cos(2\pi k/n) + i\sin(2\pi k/n)$ sono le radici $n$-esime dell'unità, e le radici di un generico $w$ sono $z_0 e_k$.

::: figure fig:hol-roots {fig=n5-hol-roots width=0.4}
Le cinque radici quinte $z_0, \dots, z_4$ di $1 + i$. Stanno sulla circonferenza di raggio $2^{1/10} = 1.072$, agli angoli $\pi/20 + 2\pi k/5$, e formano un pentagono regolare. Il numero $1 + i$ ha argomento $\pi/4 = 5 \cdot \pi/20$.
:::

## Il salto dell'argomento principale

L'argomento principale sceglie un argomento per ogni $z \neq 0$, ma paga per questa scelta con un salto. La @fig:hol-principal-arg mostra due punti $z = -1 + 0.25i$ e $\bar z$ vicini all'asse reale negativo. Sono vicini tra loro, ma $\operatorname{Arg} z$ è vicino a $\pi$ e $\operatorname{Arg} \bar z$ è vicino a $-\pi$.

::: figure fig:hol-principal-arg {fig=n5-hol-principal-arg width=0.45}
L'argomento principale salta sull'asse reale negativo, disegnato in grassetto. Per $z = -1 + 0.25i$ si ha $\operatorname{Arg} z = \pi - \arctan\tfrac14 = 2.897$, e $\operatorname{Arg} \bar z = -2.897$. Gli archi vanno dall'asse reale positivo ai due punti.
:::

::: proposition prop:hol-arg-continuous (Dove l'argomento principale è continuo)
La funzione $\operatorname{Arg}$ è continua su $\mathbb{C} \setminus (-\infty, 0]$. Non è continua in alcun punto di $(-\infty, 0)$, e nessuna funzione continua $\theta$ su $\mathbb{C} \setminus \{0\}$ soddisfa $\theta(z) \in \arg z$ per ogni $z$.
:::

::: proof
Nel semipiano destro $\operatorname{Re} z > 0$ si ha $\operatorname{Arg} z = \arctan(\operatorname{Im} z / \operatorname{Re} z)$, una funzione continua. Nel semipiano superiore $\operatorname{Im} z > 0$ si ha $\operatorname{Arg} z = \arccos(\operatorname{Re} z / |z|)$, poiché questo numero appartiene a $(0, \pi)$ e ha il coseno giusto e un seno positivo. Nel semipiano inferiore $\operatorname{Arg} z = -\arccos(\operatorname{Re} z / |z|)$. Questi tre insiemi aperti coprono $\mathbb{C} \setminus (-\infty, 0]$, quindi $\operatorname{Arg}$ è continua lì. Per $x < 0$, i punti $x + i/n$ hanno $\operatorname{Arg} \to \pi$ e i punti $x - i/n$ hanno $\operatorname{Arg} \to -\pi$.

Supponiamo che $\theta$ sia continua su $\mathbb{C} \setminus \{0\}$ con $\theta(z) \in \arg z$. La funzione $g(t) = (\theta(\cos t + i \sin t) - t)/2\pi$ su $[0, 2\pi]$ è continua e assume solo valori interi, quindi è costante per il teorema dei valori intermedi. Ma $\cos t + i\sin t$ è lo stesso punto per $t = 0$ e $t = 2\pi$, quindi $g(2\pi) = g(0) - 1$, il che è una contraddizione.
:::

::: lean prop:hol-arg-continuous
:::

La seconda parte della dimostrazione è il numero di avvolgimento di N2 in una nuova veste: un angolo che segue un punto un giro completo attorno a $0$ cresce di $2\pi$ (@def:winding-number). Il Capitolo 2 incontra lo stesso ostacolo per il logaritmo, e il Capitolo 3 lo trasforma in un integrale.

::: check chk:hol-polar
1. Trova la forma polare e l'argomento principale di $-\sqrt3 + i$, $-2i$ e $-1 - i$.
2. Trova le tre radici cubiche di $-8$.
3. Dimostra che la somma delle radici $n$-esime dell'unità è $0$ per $n \ge 2$.
:::
